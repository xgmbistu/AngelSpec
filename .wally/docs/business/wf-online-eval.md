---
kind: workflow
scope: WF-03
status: draft
origin: generated
source_paths: [angelspec/controller/online_eval.py, angelspec/inference/engine/eval_engine.py, angelspec/controller/eval.py, angelspec/controller/loop.py, angelspec/config/train_config.py]
symbols: [setup_online_eval, maybe_run_online_eval, OnlineEvalState, ArchAdapter, EvalEngine, run_eval, generate_eval_cache]
upstream: [business/index.md, contracts/api-reference.md]
downstream: [business/domain-models/config-model.md, operations/runbook-and-observability.md]
---

# WF-03 · 在线真实投机解码评测与模拟评测

AngelSpec 有两条评测路径：**模拟评测**（复用 eval 隐藏态缓存做前向 loss，见 `angelspec/controller/eval.py`）与**在线真实评测**（拉起服务进程做真实投机解码、统计平均接受长度 τ，见 `angelspec/controller/online_eval.py`）。两者都由 [WF-01 主循环](wf-training-loop.md) 按 `eval_interval` 触发，指标上报见 [追踪契约](../integrations/downstream/tracking.md)。

## 1. 符号级端到端执行调用树（End-to-End Symbolic Call Tree）

```text
Trigger: training_loop (angelspec/controller/loop.py:277) 每 eval_interval 步
  ├─ [模拟评测] setup_eval (angelspec/controller/eval.py:384) -> EvalSetupState (:52)
  │    ├─ [if 缓存未加载] generate_eval_cache (angelspec/controller/eval.py:146)
  │    ├─ [if named_datasets] run_named_eval (angelspec/controller/eval.py:294)
  │    └─ run_eval (angelspec/controller/eval.py:221) -> train_group.run_eval (angelspec/ray/train_group.py:253)
  └─ [在线真实评测] setup_online_eval (angelspec/controller/online_eval.py:246)
       ├─ get_arch_adapter(model_arch) (angelspec/controller/online_eval.py:195) -> MTPArchAdapter (:59) 等
       ├─ maybe_run_online_eval (angelspec/controller/online_eval.py:316)
       │    ├─ _launch_async_online_eval (:371) -> 后台线程 _worker (:388)
       │    │    └─ _run_online_eval_subprocess (:538) -> _launch_serve (:587) + _wait_server_ready (:634)
       │    ├─ _drive_eval_prompts (:651) -> EvalEngine.run_eval (angelspec/inference/engine/eval_engine.py:149)
       │    └─ _parse_spec_metrics (:681) -> 平均接受长度 / 每位置接受率
       └─ drain_online_eval (:465) -> 合并指标写入日志
```

## 2. 分阶段业务规则与分支判定表（Exact Code Rules & Thresholds）

| 阶段 | 负责函数（`路径:行号`） | 精确布尔条件 / 校验规则 / 阈值常量 | 命中分支行为 | 状态或数据副作用 |
|---|---|---|---|---|
| 评测准入 | `angelspec/controller/loop.py:332` | `args.eval_only and not eval_state.eval_enabled` | `raise ValueError("training.eval_only needs an eval dataset")` | 不进入训练 |
| 缓存复用 | `angelspec/controller/loop.py:324` | `cache_eval_hidden_states and not eval_cache_loaded` 且无 named datasets | 生成 eval 隐藏态缓存，后续仅前向 | 写磁盘 shard |
| 命名评测集 | `angelspec/controller/online_eval.py:509` | `_load_named_eval_prompts` 返回多组 `(name, prompts)` | 逐组评测并聚合，键名前缀见 `EVAL_DATA_ID_PREFIX`（`angelspec/config/eval_config.py:38`） | 分组指标 |
| 采样参数 | `angelspec/controller/online_eval.py:199` | `resolve_sampling(args)` 组装 temperature / reasoning_effort | `reasoning_effort` 默认 `"no_think"`（`:242`） | 影响生成分布 |
| 架构适配 | `angelspec/controller/online_eval.py:195` | `get_arch_adapter(model_arch)` 查 `_register`（`:187`）注册表 | 未注册架构返回 `None`（`:195` 返回 Optional） | 无适配则跳过在线评测 |
| 子进程超时 | `angelspec/controller/online_eval.py:722` | `_run(..., timeout=900)` | 超时抛错终止服务进程 | `_terminate`（`:702`）回收 |
| 服务就绪 | `angelspec/controller/online_eval.py:634` | `_wait_server_ready(proc, log_path, timeout)` 轮询日志 | 超时返回 False，评测记失败 | 不写虚假指标 |
| 评测集缓存键 | `angelspec/config/eval_config.py:50` | `named_eval_cache_key` 对数据集/配置做 sha256 前 24 位 | 命中缓存直接复用，避免重算 | 写/读缓存分片 |
| 在线评测配置载体 | `angelspec/config/train_config.py:577` | `OnlineEvalConfig` 定义 `num_gpus`、`num_gpus_per_engine`、`reasoning_effort` 等 | `num_gpus` 为 0 时 factory 不创建 eval 引擎（`angelspec/inference/factory.py:138`） | 决定 PG 是否切出 eval 角色 |

## 3. 评测状态机与合法迁移约束

```mermaid
stateDiagram-v2
    [*] --> idle: setup_online_eval
    idle --> building: maybe_run_online_eval 命中 interval
    building --> serving: _launch_serve 起服务
    serving --> driving: _drive_eval_prompts
    driving --> parsing: _parse_spec_metrics
    parsing --> idle: drain_online_eval 合并指标
    building --> skipped: 无 arch adapter / 无 eval 引擎
    skipped --> idle
    serving --> failed: 子进程超时 / 服务未就绪
    failed --> idle: _terminate 回收
```

- **不可违反的业务不变量**：在线评测使用**最新 checkpoint**（`angelspec/controller/online_eval.py:355` `_make_eval_work_dir` 按 step 建目录），不得复用旧权重；`named_eval_cache_key`（`angelspec/config/eval_config.py:50`）把 28 个配置字段纳入指纹，配置漂移必须使缓存失效。

## 4. 幂等、并发互斥与异常补偿回滚表

| 边界 / 故障场景 | 源码检测条件（`路径:行号`） | 保护/回滚/降级动作 |
|---|---|---|
| 评测服务启动超时 | `angelspec/controller/online_eval.py:634` | `_terminate`（`:702`）杀进程，不记为成功 |
| 后台评测未完成 | `angelspec/controller/online_eval.py:449` `_collect_async_eval` | `block=True` 时才等待，主循环不被阻塞 |
| 训练收尾时在途评测 | `angelspec/controller/online_eval.py:465` `drain_online_eval` | 排空全部在途评测再退出 |
| 命名评测集为空 | `angelspec/config/eval_config.py:22` | `raise ValueError("dataset.eval_datasets must map...")` |
| eval 缓存命中 | `angelspec/controller/eval.py:84` `update_checkpoint_eval_meta` | 更新元数据后复用，不重复生成隐藏态 |
| 服务进程残留 | `angelspec/controller/online_eval.py:722` `_run` | 固定 `argv` 列表 + `timeout` 强杀，避免僵尸进程 |

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

1. 新增目标架构的在线评测适配器：`angelspec/controller/online_eval.py:187` `_register` → 实现 `ArchAdapter.build_served_dir`（`:55`）→ 核对 `infer_model_arch`（`:780`）返回值 → 跑 `pytest tests/test_named_eval.py`。
2. 改采样参数：`angelspec/controller/online_eval.py:199` `resolve_sampling` → `angelspec/inference/engine/eval_engine.py:172` `run_eval_datasets` 签名 → [配置字典](../contracts/configuration.md) 的 `online_eval_*` 表 → 跑 `pytest tests/test_default_flags.py`。
3. 改指标解析：`angelspec/controller/online_eval.py:681` `_parse_spec_metrics` → [追踪契约](../integrations/downstream/tracking.md) 上报字段 → 更新 [排障 Runbook](../operations/runbook-and-observability.md) 的信号表。
4. 改缓存指纹：`angelspec/config/eval_config.py:64` 的 `fields` 元组 → 同步 `named_eval_cache_key`（`:50`）的 recipe → 跑 `pytest tests/test_named_eval.py`。
