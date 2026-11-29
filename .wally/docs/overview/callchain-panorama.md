---
kind: panorama
scope: callchain-panorama
status: draft
origin: generated
source_paths: [angelspec/train_entry.py, angelspec/controller/loop.py, angelspec/controller/inference_manager.py, angelspec/transfer/mooncake/eagle_store.py, angelspec/controller/online_eval.py]
symbols: [run_training, run_training_loop, training_loop, AsyncInferenceManager, put, get, _launch_async_online_eval]
upstream: [INDEX.md]
downstream: [integrations/topology-and-mapping.md, contracts/error-codes.md]
---

# 主干调用链全景

本页提炼贯穿全仓的 3 条主干执行链路：**CC-01 启动装配与同步训练链**（driver 侧同步）、**CC-02 后台隐藏态生成链**（常驻异步协程 + Mooncake 桥接）、**CC-03 在线评测链**（后台线程 + 子进程），以符号级条件调用树与跨进程桥接表供 Agent 快速追踪执行流。业务流程索引见 [业务架构全景](business-architecture.md)。

## 1. 主干链路索引

| 链路 ID | 链路名称 | 模式 | 起点符号（`路径:行号`） | 终点落点（存储 / 下游 / 产物） | 对应业务页 |
|---|---|---|---|---|---|
| `CC-01` | 启动装配与同步训练 | driver 同步 + Actor 阻塞 | `run_training`（`angelspec/train_entry.py:1137`） | `output_dir/checkpoints`、已发布草稿权重 | [WF-01](../business/wf-training-loop.md) |
| `CC-02` | 后台隐藏态生成与供数 | 常驻 asyncio 协程 | `AsyncInferenceManager.run`（`angelspec/controller/inference_manager.py:355`） | Mooncake `{key}_ids/_hs/_tgt/_lhs` 与 train/eval 队列 | [WF-02](../business/wf-hidden-state-generation.md) |
| `CC-03` | 在线真实投机解码评测 | 后台线程 + 子进程 | `_launch_async_online_eval`（`angelspec/controller/online_eval.py:371`） | 平均接受长度指标 / 日志 | [WF-03](../business/wf-online-eval.md) |

## 2. 符号级条件调用树（Hop-by-Hop Symbolic Traces）

### `CC-01`：启动装配与同步训练

```text
python -m angelspec.train_entry -> angelspec/train_entry.py:1350 __main__
  ├─ parse_config (:119) -> load_config (:137) -> config_to_flat_args (:146)
  ├─ run_training (:1137)
  │    ├─ [guard: offline] offline_manifest_path (:1144) -> 短路到 WF-04
  │    ├─ [controller] AsyncTrainingController.remote (:1161)
  │    ├─ [infra] create_placement_groups (:1193) + launch_mooncake_master (:1194)
  │    ├─ [steps] auto_calculate_training_steps (:1211)
  │    ├─ [actors] allocate_train_group (:1232) + prepare_inference_engines (:1249)
  │    │    └─ err: GetTimeoutError (:1277) -> 分组打印 ready 计数后重抛
  │    ├─ [bind] setup_async_training_with_engines (:1321)
  │    └─ run_training_loop (:1334) -> training_loop (angelspec/controller/loop.py:277)
  │         ├─ [每步] controller.try_dispatch_batch (angelspec/controller/training_controller.py:942)
  │         ├─ [阻塞] train_group.train_from_queue (angelspec/ray/train_group.py:131)
  │         ├─ [校验] _validate_train_results (angelspec/controller/loop.py:61)
  │         ├─ [if eval_interval] run_eval (angelspec/controller/eval.py:221)
  │         ├─ [if save_interval] _is_save_interval_step (:110) -> save_model
  │         └─ [收尾] _shutdown_and_publish (:791)
  └─ [异常出口] dataset_size<=0 -> ValueError (:310) / NoHealthyEngine -> _escalate_fatal
```

### `CC-02`：后台隐藏态生成与供数

```text
AsyncInferenceManager.run (angelspec/controller/inference_manager.py:355)
  ├─ [补池] _continuous_refill (:383) -> _refill_buffer (:690)
  │    └─ [guard] _await_pool_capacity (:737) -> 超过 inference_buffer_threshold 时阻塞
  ├─ [分派] _dispatch_ready_batches (:474) -> _dispatch_dp_waves (:548)
  │    └─ _dispatch_batch (:856) -> _prepare_engine_inputs (:804)
  │         ├─ [if defer_tokenization] input_ids_ref=None + formatted_prompts (:811-817)
  │         └─ [else] ray.put(input_ids) (:819)
  ├─ [outbound] engine.generate.remote(**kwargs)
  │    └─ [写入 Mooncake] DraftMooncakeStore.put (angelspec/transfer/mooncake/eagle_store.py:382)
  │         └─ keys = [f"{key}_ids", f"{key}_hs", f"{key}_tgt", f"{key}_lhs"] (:411-424)
  ├─ [回传] _collect_completed (:656) -> _parse_engine_output (:944)
  │    └─ [guard] 缺 "mooncake_key" -> 返回 None 丢弃 (:946)
  ├─ [入队] _forward_results (:966) -> controller.push_inference_results (angelspec/controller/training_controller.py:689)
  └─ [消费] Trainer.get (angelspec/transfer/mooncake/eagle_store.py:565) -> Eagle3TargetOutput (:631)
       └─ err: 缺键 -> MooncakeSampleUnavailable (:60)
```

### `CC-03`：在线真实评测（后台线程 + 子进程）

```text
maybe_run_online_eval (angelspec/controller/online_eval.py:316)
  └─ [thread] _launch_async_online_eval (:371) -> _worker (:388)
       ├─ [phase: building] _make_eval_work_dir (:355) + get_arch_adapter (:195)
       ├─ [phase: serving] _launch_serve (:587) -> subprocess Popen
       │    └─ _wait_server_ready (:634) [timeout] -> False 记失败
       ├─ [phase: driving] _drive_eval_prompts (:651) -> EvalEngine.run_eval
       ├─ [phase: parsing] _parse_spec_metrics (:681) -> 平均接受长度
       └─ [phase: cleanup] _terminate (:702) -> 回收进程
  -> [collect] _collect_async_eval (:449) / drain_online_eval (:465)
```

## 3. 跨线程 / 队列 / 子进程 / 协议桥接表（Static-Jump Bridges）

静态搜索在线程投递、Ray `ObjectRef`、子进程与动态分派处会断链；下表显式连接投递点与消费入口：

| 投递方符号（`路径:行号`） | 桥接机制 | 实际接收执行入口（`路径:行号`） | 载荷结构 |
|---|---|---|---|
| `controller.load_dataset.remote`（`angelspec/train_entry.py:1188`） | Ray `ObjectRef` | `AsyncTrainingController.load_dataset`（`angelspec/controller/training_controller.py:454`） | `flat_args` Namespace |
| `_prepare_engine_inputs`（`angelspec/controller/inference_manager.py:804`） | Ray `ObjectRef` / `ray.put` | `InferenceEngine.generate`（`angelspec/inference/engine/base.py:48`） | 7 键 kwargs 字典 |
| `_forward_results`（`angelspec/controller/inference_manager.py:966`） | Ray `Queue`（per DP world） | `Trainer._iter_batches_from_queue`（`angelspec/training/trainer.py:941`） | `InferenceOutput` 列表 |
| `DraftMooncakeStore.put`（`angelspec/transfer/mooncake/eagle_store.py:382`） | Mooncake `batch_put_from` + `flush`（`:447`） | `get`（`:565`） | `mooncake_key` + shapes/dtypes |
| `_launch_async_online_eval`（`angelspec/controller/online_eval.py:371`） | `threading.Thread` + `Popen` | `_worker`（`:388`）、`_run_online_eval_subprocess`（`:538`） | `OnlineEvalState` + step |
| `prepare_inference_engines`（`angelspec/inference/factory.py:98`） | 字符串动态分派（`engine_type`） | `_prepare_hf_engines`（`:246`）/ `_prepare_sgl_engines`（`:284`）/ `_prepare_vllm_engines`（`:550`） | `inference_engine_type` 字符串 |
| `AutoDraftModel.from_config`（`angelspec/models/draft/auto.py:52`） | `type(config)` 字典映射 | 7 个具体 `*_DraftModel` 类（`:41`） | `PretrainedConfig` 子类 |
| `attach_online_dump_writer`（`angelspec/controller/setup.py:115`） | Ray Actor `OnlineDumpWriter` | `HiddenWriter.write`（`angelspec/data/offline.py:639`） | `mooncake_key` + recipe |

## 4. 链路与契约互链

三条链路共用的字段级变形见 [参数组装与映射](../integrations/topology-and-mapping.md)；`CC-02` 的完整请求/返回字典契约见 [Mooncake 下游契约](../integrations/downstream/mooncake.md)；异常短路出口汇总见 [错误码字典](../contracts/error-codes.md)；症状到根因的决策树见 [排障 Runbook](../operations/runbook-and-observability.md)。
