---
kind: panorama
scope: system-architecture
status: draft
origin: generated
source_paths: [angelspec/train_entry.py, angelspec/controller/setup.py, angelspec/inference/factory.py, angelspec/ray/placement_group.py, angelspec/config/train_config.py, angelspec/transfer/mooncake/utils.py]
symbols: [parse_config, run_training, setup_async_training_with_engines, prepare_inference_engines, create_placement_groups, load_config, launch_mooncake_master]
upstream: [INDEX.md]
downstream: [architecture/index.md, integrations/index.md]
---

# 系统技术架构

AngelSpec 是 torch-native 的投机解码草稿模型训练框架，运行形态为「单 driver 进程 + Ray 分布式 Actor 组 + Mooncake 张量中转」：推理 GPU 组产出目标模型隐藏态写入 Mooncake，训练 GPU 组按键取数做同步优化，两组通过分布式池解耦、可独立扩缩。技术栈为 Python 3.11+、PyTorch/FSDP2、Ray、OmegaConf，无任何常驻监听端口。

## 1. 运行时分层与依赖拓扑

```mermaid
graph TB
    CLI["CLI 与 YAML (angelspec/train_entry.py)"] --> Cfg["配置装配 (angelspec/config/)"]
    Cfg --> Ctrl["控制器编排 (angelspec/controller/)"]
    Ctrl --> PG["Ray placement group (angelspec/ray/)"]
    PG --> Infer["推理引擎组 (angelspec/inference/engine/)"]
    PG --> Train["训练引擎组 (angelspec/training/)"]
    Infer --> MC["Mooncake 张量池 (angelspec/transfer/mooncake/)"]
    MC --> Train
    Ctrl --> Eval["评测与 dump (eval.py / online_dump.py)"]
    Train --> Store["checkpoint 与日志 (output_dir)"]
```

| 架构层 | 包含目录 / 文件 | 核心职责 | 越界禁令（Agent 修改红线） |
|---|---|---|---|
| 接入与配置层 | `angelspec/train_entry.py`、`angelspec/offline_entry.py`、`angelspec/config/`、`configs/` | 参数解析、校验、快照、CLI 点号覆盖 | 禁止在此层拼装底层张量字典或硬编码端点 |
| 编排层 | `angelspec/controller/`、`angelspec/ray/` | 队列分派、Actor 生命周期、容错隔离、步数推导 | 禁止直接加载目标模型权重 |
| 推理引擎层 | `angelspec/inference/`、`angelspec/models/target/` | 目标隐藏态生成、KV Connector、插件补丁 | 禁止把教师梯度回传训练侧 |
| 训练核心层 | `angelspec/training/`、`angelspec/models/draft/`、`angelspec/models/ops/` | 草稿前向、损失、优化步、checkpoint | 禁止耦合外层 CLI 框架对象 |
| 数据与传输层 | `angelspec/data/`、`angelspec/transfer/` | 语料解析、离线资产、Mooncake 字典拼装 | 外部地址一律走配置项；字典键必须与下游契约一致 |

## 2. 进程启动装配与停机序列（Bootstrap Call Tree）

```text
__main__ (angelspec/train_entry.py:1350) -> parse_config (:119)
  ├─ [1. config]  load_config (:137 / angelspec/config/train_config.py:893) -> OmegaConf.merge + _validate_*
  ├─ [2. flatten] config_to_flat_args (:146 / angelspec/config/train_config.py:957) -> flat_args
  └─ [3. defaults] _resolve_batch_size / _resolve_default_flags / _validate_usp_args / _resolve_dp_hsdp (:162-165)
run_training (angelspec/train_entry.py:1137)
  ├─ [4. controller] AsyncTrainingController.options(...).remote (:1161)
  ├─ [5. draft cfg]  _get_draft_model_config (:1168) + _validate_and_configure_* (:1171-1175)
  ├─ [6. dataset]   controller.load_dataset.remote (:1188) / load_eval_dataset.remote (:1189)
  ├─ [7. infra]     create_placement_groups (:1193 / angelspec/ray/placement_group.py:640)
  │                  + launch_mooncake_master (:1194 / angelspec/transfer/mooncake/utils.py:297)
  │                  + build_mooncake_config (:1195 / angelspec/controller/setup.py:32)
  ├─ [8. steps]     auto_calculate_training_steps (:1211 / angelspec/controller/setup.py:251)
  ├─ [9. actors]    allocate_train_group (:1232) + prepare_inference_engines (:1249 / angelspec/inference/factory.py:98)
  │                  + prepare_eval_engine (:1256) + prepare_score_engine (:1259)
  ├─ [10. wait]     timer.wait(all_init_refs, timeout=sgl_init_timeout) (:1272) -> GetTimeoutError 分支 (:1277)
  ├─ [11. bind]     setup_async_training_with_engines (:1321 / angelspec/controller/setup.py:39)
  └─ [12. loop]     run_training_loop (:1334 / angelspec/controller/loop.py:760)
                     -> _shutdown_and_publish (angelspec/controller/loop.py:791) 停机排空与发布
```

`setup_async_training_with_engines`（`angelspec/controller/setup.py:39`）是装配收口点：创建 `AsyncInferenceManager`（`:176`）、把控制器 train/eval 队列绑定到 `RayTrainGroup`（`:80`、`:85`），再返回给主循环。`prepare_inference_engines`（`angelspec/inference/factory.py:98`）按 `inference_engine_type` 白名单（`:111`）分派 hf/sgl/vllm 三条引擎初始化链。

## 3. 跨切面工程机制速查表

| 机制维度 | 核心符号与源码锚点 | 全局实现规则 |
|---|---|---|
| 认证鉴权与租户隔离 | `get_angelspec_env_vars`（`angelspec/utils/env.py:75`） | 无用户体系；凭据经 `runtime_env.env_vars` 白名单转发，`HF_TOKEN` 不明文落库 |
| 并发、锁与线程卸载 | `AsyncInferenceManager.run`（`angelspec/controller/inference_manager.py:355`）、`EnginePool`（`:84`） | 推理常驻协程 + 训练同步等待；引擎连续失败达阈值即 quarantine |
| 缓存与指纹失效 | `named_eval_cache_key`（`angelspec/config/eval_config.py:50`）、`generate_eval_cache`（`angelspec/controller/eval.py:146`） | 28 个配置字段纳入 sha256 指纹，配置漂移自动失效评测缓存 |
| 异常到协议状态映射 | `_parse_engine_output`（`angelspec/controller/inference_manager.py:944`）、`_escalate_fatal`（`:832`） | 无 HTTP 状态；缺 `mooncake_key` 丢弃样本，全副本隔离触发外层重启（全表见 [错误码字典](../contracts/error-codes.md)） |
| 外部边界与默认降级 | `MooncakeHiddenStateStore.setup`（`angelspec/transfer/mooncake/store.py:61`）、`_PROTECTED_ENGINE_KEYS`（`angelspec/inference/engine/sgl_engine.py:47`） | 未配置 master 时由 `launch_mooncake_master` 自动解析；`extra_args` 命中受保护键被剔除而非报错（详见 [上下游集成总览](../integrations/index.md)） |
| 日志与指标 | `setup_logger`（`angelspec/utils/logging.py:41`）、`MetricsCollector`（`angelspec/controller/inference_manager.py:199`） | 分角色文件日志，`ANGELSPEC_LOG_LEVEL` 控制级别 |

## 4. 分层红线与修改纪律

改任一层的契约前必须自底向上核对：配置键 → [配置字典](../contracts/configuration.md)；引擎字典 → [上下游集成总览](../integrations/index.md)；业务流程 → [业务能力总表](../business/index.md)；联动修改链 → [模块依赖矩阵](../architecture/module-dep-matrix.md)。完整启动链路另见 [主干调用链全景](callchain-panorama.md)，术语定义见 [术语表](glossary.md)。
