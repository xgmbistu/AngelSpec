---
kind: workflow
scope: WF-01
status: draft
origin: generated
source_paths: [angelspec/controller/loop.py, angelspec/controller/setup.py, angelspec/training/trainer.py, angelspec/ray/train_group.py, angelspec/controller/training_controller.py]
symbols: [training_loop, run_training_loop, auto_calculate_training_steps, train_from_queue, try_dispatch_batch, _maybe_sync_draft_weights]
upstream: [business/index.md, contracts/api-reference.md]
downstream: [integrations/downstream/mooncake.md, business/domain-models/inference-io.md]
---

# WF-01 · 同步训练主循环（异步推理供数）

触发条件为 `python3 -m angelspec.train_entry --config X` 且未设 `offline_manifest_path`；训练步同步阻塞等待，推理在后台持续产出样本，最终产物为 `output_dir/checkpoints` 与已发布草稿权重。流程全景见 [业务能力总表](index.md)，取数契约见 [推理输出模型](domain-models/inference-io.md)。

## 1. 符号级端到端执行调用树（End-to-End Symbolic Call Tree）

```text
Trigger: CLI -> run_training (angelspec/train_entry.py:1137)
  ├─ [Step 1: 配置与校验] parse_config (angelspec/train_entry.py:119) -> flat_args
  │    └─ offline_manifest_path 非空 -> 短路到 WF-04 (angelspec/train_entry.py:1144)
  ├─ [Step 2: 控制器与数据] AsyncTrainingController.remote (angelspec/train_entry.py:1161)
  │    └─ load_dataset / load_eval_dataset (angelspec/controller/training_controller.py:454 / :535)
  ├─ [Step 3: 资源装配] create_placement_groups + launch_mooncake_master (angelspec/train_entry.py:1193 / :1194)
  ├─ [Step 4: 步数推导] auto_calculate_training_steps (angelspec/controller/setup.py:251)
  ├─ [Step 5: Actor 初始化] allocate_train_group + prepare_inference_engines (angelspec/train_entry.py:1232 / :1249)
  ├─ [Step 6: 队列绑定] setup_async_training_with_engines (angelspec/controller/setup.py:39)
  └─ [Step 7: 主循环] run_training_loop (angelspec/controller/loop.py:760) -> training_loop (angelspec/controller/loop.py:277)
       ├─ [每个优化步] controller.try_dispatch_batch (angelspec/controller/training_controller.py:942)
       ├─ [阻塞] train_group.train_from_queue (angelspec/ray/train_group.py:131) -> Trainer.train_from_queue (angelspec/training/trainer.py:617)
       ├─ [校验] _validate_train_results (angelspec/controller/loop.py:61)
       ├─ [每 eval_interval] run_eval (angelspec/controller/eval.py:221)
       ├─ [每 save_interval] _is_save_interval_step (angelspec/controller/loop.py:110) -> save_model
       └─ [权重同步] _maybe_sync_draft_weights (angelspec/controller/loop.py:76)
  -> [收尾] _shutdown_and_publish (angelspec/controller/loop.py:791)
```

## 2. 分阶段业务规则与分支判定表（Exact Code Rules & Thresholds）

| 阶段 | 负责函数（`路径:行号`） | 精确布尔条件 / 校验规则 / 阈值常量 | 命中分支行为 | 状态或数据副作用 |
|---|---|---|---|---|
| 准入 | `angelspec/controller/loop.py:310` | `dataset_size <= 0` | `raise ValueError`，提示先调 `load_dataset()` | 无写入 |
| 步数推导 | `angelspec/controller/setup.py:275` | `steps_per_epoch = dataset_size // global_batch_size` | 为 0 时 `logger.warning` 并置 1（`:281`） | 写 `args.num_train_steps` / `lr_total_steps` |
| packing 估算 | `angelspec/controller/setup.py:270` | `packing_enabled and token_lengths` | 走 `_estimate_packed_steps_per_epoch`（`:194`）；长度退化（max<=1）回退非 packing 计数（`:212`） | 影响 epoch 长度 |
| eval-only | `angelspec/controller/loop.py:332` | `args.eval_only == True` | 需 `eval_state.eval_enabled`，否则 `raise ValueError`（`:334`） | 只跑一次 `run_eval` 后 return |
| eval 缓存 | `angelspec/controller/loop.py:324` | `cache_eval_hidden_states and not eval_cache_loaded` | 调 `generate_eval_cache`；否则每轮重新生成 | 生成/复用磁盘 shard |
| 保存闸门 | `angelspec/controller/loop.py:110` | `_is_save_interval_step(step, interval)` | 命中才 `save_model`，并 `_cleanup_old_checkpoints`（`:184`） | 写 checkpoint 目录 |
| 训练结果 | `angelspec/controller/loop.py:61` | `len(results) != expected_workers` | 抛错终止循环 | 阻断发布 |
| OPD 教师契约 | `angelspec/train_entry.py:1301` | `dflash_opd_enabled and backend=="branch_requests"` | 各引擎 `opd_teacher_contract` 不一致即 `raise RuntimeError`（`:1309`） | 阻断初始化 |

## 3. 实体状态机与合法迁移约束

```mermaid
stateDiagram-v2
    [*] --> assembling: parse_config + create_placement_groups
    assembling --> loading: controller.load_dataset
    loading --> initializing: allocate_train_group + prepare_inference_engines
    initializing --> running: setup_async_training_with_engines
    running --> evaluating: step % eval_interval == 0
    evaluating --> running: run_eval 完成
    running --> saving: step % save_interval == 0
    saving --> running: save_model 完成
    running --> syncing: _maybe_sync_draft_weights 命中
    syncing --> running: 推理引擎 reload 完成
    running --> publishing: step >= num_train_steps
    publishing --> [*]
    initializing --> failed: actor init timeout
    running --> failed: train result 校验失败 / NoHealthyEngine
```

- **不可违反的业务不变量**：`completed_steps` 以优化步计数（与 `lr_total_steps` 同口径），见 `angelspec/controller/loop.py:298`；训练结果集合必须唯一（`angelspec/train_entry.py:1300`）。

## 4. 幂等、并发互斥与异常补偿回滚表

| 边界 / 故障场景 | 源码检测条件（`路径:行号`） | 保护/回滚/降级动作 |
|---|---|---|
| Actor 初始化超时 | `angelspec/train_entry.py:1277` `GetTimeoutError` | 按 training/inference/eval/score 分组打印 ready 计数后重抛，不进入主循环 |
| 推理副本全部隔离 | `angelspec/controller/inference_manager.py:144` `NoHealthyEngine` | 管理器的 `_escalate_fatal`（`:832`）停协程并通知外层重启 |
| Mooncake 样本缺失 | `angelspec/training/trainer.py:909` `_check_mooncake_batch` | 抛 `MooncakeSampleUnavailable`，该批次不计入优化步 |
| 断点续训 | `angelspec/controller/loop.py:127` `_resume_data_position` | 从 checkpoint 记录的数据位置恢复，跳过已消费样本 |
| 旧 checkpoint 堆积 | `angelspec/controller/loop.py:184` `_cleanup_old_checkpoints` | 按 `keep_epoch_checkpoints` 保留上限清理 |
| 正常收尾 | `angelspec/controller/loop.py:791` `_shutdown_and_publish` | 停 manager、排空队列、发布权重后退出 |

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

1. 改主循环阶段：`angelspec/controller/loop.py:277` → 同步 `angelspec/controller/setup.py:251` 的步数推导与 `angelspec/train_entry.py:1334` 的调用参数。
2. 改分派/打包规则：`angelspec/controller/training_controller.py:942`、`:1033` → `angelspec/ray/train_group.py:164` 队列批次 → 跑 `pytest tests/test_packing_dp_balance.py`。
3. 改取数契约：`angelspec/training/trainer.py:617` → [Mooncake 下游契约](../integrations/downstream/mooncake.md) → 跑 `pytest tests/test_checkpoint_resume.py`。
4. 改 eval/save 间隔：`angelspec/controller/loop.py:110` → [配置字典](../contracts/configuration.md) 的 `save_interval` / `eval_interval` → 跑 `pytest tests/test_epoch_checkpoints.py`。
