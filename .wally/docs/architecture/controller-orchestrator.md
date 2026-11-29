---
kind: component
scope: controller-orchestrator
status: draft
origin: generated
source_paths: [angelspec/controller/loop.py, angelspec/controller/training_controller.py, angelspec/controller/inference_manager.py, angelspec/controller/setup.py, angelspec/ray/placement_group.py, angelspec/ray/train_group.py]
symbols: [training_loop, run_training_loop, AsyncTrainingController, AsyncInferenceManager, setup_async_training_with_engines, create_placement_groups, RayTrainGroup]
upstream: [architecture/index.md, overview/callchain-panorama.md]
downstream: [architecture/inference-engine.md, architecture/training-core-engine.md]
---

# 控制器与异步编排组件（Async Orchestration Worker）

本组件承担「同步训练 + 后台持续推理」的双速编排：driver 进程装配 Ray placement group 后，`AsyncInferenceManager` 常驻异步产出样本，`AsyncTrainingController` 按 DP 世界分派队列，`training_loop` 同步等待每个优化步；它是 [推理引擎](inference-engine.md) 与 [训练核心引擎](training-core-engine.md) 之间的调度中枢。

## 1. 后台任务类型全集（Job Registry）

| 任务标识（Kind） | 触发源 | 间隔 / 超时阈值（配置键） | 执行主函数（`路径:行号`） | 最终状态/产物落点 |
|---|---|---|---|---|
| 训练主循环 | `run_training_loop` 同步驱动 | `num_train_steps`、`eval_interval` | `training_loop`（`angelspec/controller/loop.py:277`） | checkpoint / 已发布权重 |
| 推理常驻协程 | `AsyncInferenceManager.run` 常驻 | `inference_generate_timeout_s` | `run`（`angelspec/controller/inference_manager.py:355`） | 样本入 train/eval 队列 |
| 连续补池 | 后台 refill 协程 | `inference_buffer_threshold` | `_continuous_refill`（`angelspec/controller/inference_manager.py:383`） | 维持 `max_sample_pool_size` |
| 数据集加载 | driver 早期异步投递 | 无 | `load_dataset`（`angelspec/controller/training_controller.py:454`） | 控制器内存样本池 |
| 在线 dump 写入 | `online_dump_enabled` 时挂载 | `online_dump_max_pending_bytes` | `attach_online_dump_writer`（`angelspec/controller/setup.py:115`） | 磁盘 safetensors 资产 |
| dump-only 循环 | `online_dump_dump_only` 时切换 | 无 | `dump_only_loop`（`angelspec/controller/loop.py:857`） | 仅落盘不训练 |

## 2. 执行流与并发控制调用树

```text
run_training_loop (angelspec/controller/loop.py:760)
  ├─ [装配] setup_async_training_with_engines (angelspec/controller/setup.py:39)
  │    ├─ create_inference_manager (angelspec/controller/setup.py:176) -> AsyncInferenceManager actor
  │    ├─ controller.get_train_queues (angelspec/controller/training_controller.py:735) -> Queue 列表
  │    └─ train_group.set_train_queues (angelspec/ray/train_group.py:164)
  ├─ [后台] AsyncInferenceManager.run (angelspec/controller/inference_manager.py:355)
  │    ├─ _dispatch_ready_batches (angelspec/controller/inference_manager.py:474)
  │    ├─ _dispatch_dp_waves (angelspec/controller/inference_manager.py:548)
  │    └─ _parse_engine_output (angelspec/controller/inference_manager.py:944) -> push_inference_results (angelspec/controller/training_controller.py:689)
  ├─ [同步] training_loop (angelspec/controller/loop.py:277)
  │    ├─ controller.try_dispatch_batch (angelspec/controller/training_controller.py:942)
  │    ├─ train_group.train_from_queue (angelspec/ray/train_group.py:131) -> 阻塞等待
  │    └─ [每 interval] run_eval (angelspec/controller/eval.py:221)
  └─ [收尾] _shutdown_and_publish (angelspec/controller/loop.py:791) -> 停 manager、发布权重
```

| 并发机制 | 实现细节 | 源码锚点（`路径:行号`） |
|---|---|---|
| Actor 拓扑 | `create_placement_groups` 按 training/inference/eval/score 四类角色切 bundle | `angelspec/ray/placement_group.py:640` |
| GPU 分配 | `allocate_train_group` 把 PG bundle 映射到训练 actor | `angelspec/ray/placement_group.py:766` |
| 训练组门面 | `RayTrainGroup.async_init` 并发初始化全部训练 actor | `angelspec/ray/train_group.py:121`、`:33` |
| 引擎池隔离 | `EnginePool` 维护 `_quarantined` 集合，全隔离时抛 `NoHealthyEngine` | `angelspec/controller/inference_manager.py:84`、`:80` |
| 节点 IP 反查 | `placement_group_node_ips` 供 dump writer 定位节点 | `angelspec/ray/placement_group.py:249` |

## 3. 任务状态机与阶段契约

```mermaid
stateDiagram-v2
    [*] --> assembling: create_placement_groups
    assembling --> loading: controller.load_dataset
    loading --> initializing: allocate_train_group + prepare_inference_engines
    initializing --> running: setup_async_training_with_engines
    running --> evaluating: eval_interval 命中
    evaluating --> running: run_eval 完成
    running --> saving: save_interval 命中
    saving --> running: save_model 完成
    running --> publishing: num_train_steps 达成
    publishing --> [*]
    initializing --> failed: actor init timeout
    running --> failed: NoHealthyEngine / train result 校验失败
```

| 状态存储与轮询机制 | 代码实现细节 | 源码锚点（`路径:行号`） |
|---|---|---|
| 控制器全量状态 | `get_status` / `get_full_status` / `get_speeds` 三个只读快照 | `angelspec/controller/training_controller.py:1392`、`:1423`、`:1406` |
| 推理池状态 | `get_pool_status` 暴露 `quarantined_engines`、`active_count` | `angelspec/controller/inference_manager.py:454`、`:448` |
| 训练结果校验 | `_validate_train_results` 核对返回 worker 数与 step | `angelspec/controller/loop.py:61` |
| 保存闸门 | `_is_save_interval_step` 与 `_cleanup_old_checkpoints` | `angelspec/controller/loop.py:110`、`:184` |

## 4. 步骤自动推导与权重同步

`angelspec/controller/setup.py:251` 的 `auto_calculate_training_steps` 在数据集加载完成后按 `steps_per_epoch = dataset_size // global_batch_size`（或 packing 模拟）推导 `num_train_steps` 与 `lr_total_steps`；`angelspec/controller/loop.py:76` 的 `_maybe_sync_draft_weights` 在指定步把训练侧草稿权重单向同步到推理引擎，避免教师与草稿版本漂移。完整流程见 [WF 训练主循环](../business/wf-training-loop.md)。

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

- **改分派规则**：`angelspec/controller/training_controller.py:942` `try_dispatch_batch` 或 `:1033` `_try_dispatch_packed` → 同步 `angelspec/ray/train_group.py:164` 队列消费批次大小 → 更新 [训练主流程](../business/wf-training-loop.md) 与 `pytest tests/test_packing_dp_balance.py`。
- **改引擎容错**：`angelspec/controller/inference_manager.py:84` `EnginePool` 的隔离阈值 `inference_quarantine_max_consec_failures`（`angelspec/config/inference_config.py:143`）→ 核对 [配置字典](../contracts/configuration.md) → 跑 `pytest tests/test_inference_manager_ft.py`。
- **改装配顺序**：`angelspec/controller/setup.py:39` 与 `angelspec/train_entry.py:1321` 必须同步（后者是 driver 侧调用点），并复核 [启动装配调用树](../overview/system-architecture.md)。
