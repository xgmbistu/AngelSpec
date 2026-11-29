---
kind: workflow
scope: WF-02
status: draft
origin: generated
source_paths: [angelspec/controller/inference_manager.py, angelspec/inference/online_dump.py, angelspec/controller/training_controller.py, angelspec/inference/engine/mooncake_hidden_states_connector.py, angelspec/inference/factory.py]
symbols: [AsyncInferenceManager, run, _dispatch_ready_batches, _dispatch_dp_wave, _refill_buffer, MooncakeHiddenStatesConnector, prepare_inference_engines]
upstream: [business/index.md, contracts/api-reference.md]
downstream: [integrations/downstream/mooncake.md, business/domain-models/inference-io.md]
---

# WF-02 · 后台隐藏态生成与在线 dump 分流

触发条件为 `setup_async_training_with_engines` 成功创建 `AsyncInferenceManager` 常驻协程；它持续从控制器取提示、并发调用推理引擎、把产出的 `mooncake_key` 回填控制器队列，供 [WF-01 训练主循环](wf-training-loop.md) 消费。开启 `online_dump_enabled` 时同一批张量还会被 `OnlineDumpWriter` 落盘为离线资产（[WF-04](wf-offline-distillation.md)）。

## 1. 符号级端到端执行调用树（End-to-End Symbolic Call Tree）

```text
Trigger: create_inference_manager (angelspec/controller/setup.py:176) -> AsyncInferenceManager.run (angelspec/controller/inference_manager.py:355)
  ├─ [常驻补池] _continuous_refill (angelspec/controller/inference_manager.py:383)
  │    └─ _refill_buffer (angelspec/controller/inference_manager.py:690) -> controller.get_prompts (angelspec/controller/training_controller.py:668)
  ├─ [分派] _dispatch_ready_batches (angelspec/controller/inference_manager.py:474)
  │    ├─ _length_balanced_shards (angelspec/controller/inference_manager.py:529)
  │    └─ _dispatch_dp_waves (angelspec/controller/inference_manager.py:548) -> _dispatch_dp_wave (:596)
  ├─ [引擎调用] _dispatch_batch (angelspec/controller/inference_manager.py:856)
  │    └─ _prepare_engine_inputs (:804) -> engine.generate.remote(**kwargs)
  │         └─ [vLLM 侧] MooncakeHiddenStatesConnector.save_kv_layer (angelspec/inference/engine/mooncake_hidden_states_connector.py:408)
  │              └─ mooncake_key = _sanitize_mooncake_key(req_id) (:66 / :439)
  ├─ [收集] _collect_completed (angelspec/controller/inference_manager.py:656)
  │    └─ _parse_engine_output (:944) -> _forward_results (:966) -> controller.push_inference_results (angelspec/controller/training_controller.py:689)
  └─ [可选在线 dump] OnlineDumpWriter -> get_into (angelspec/inference/online_dump.py:148)
       └─ 校验 recipe/tensor keys (angelspec/inference/online_dump.py:113 / :117)
```

## 2. 分阶段业务规则与分支判定表（Exact Code Rules & Thresholds）

| 阶段 | 负责函数（`路径:行号`） | 精确布尔条件 / 校验规则 / 阈值常量 | 命中分支行为 | 状态或数据副作用 |
|---|---|---|---|---|
| 缓冲阈值 | `angelspec/controller/inference_manager.py:737` `_await_pool_capacity` | 池内样本数/字节达 `inference_buffer_threshold`（`angelspec/config/inference_config.py:138` 默认 `32`） | 阻塞补池，避免无限堆积 | 无写入 |
| 延迟分词 | `angelspec/controller/inference_manager.py:811` | `_defer_tokenization == True` | `input_ids_ref=None` 且断言 `formatted_prompt` 全非空，否则 `AssertionError` | 改走 prompt 字符串路径 |
| DP 分片 | `angelspec/controller/inference_manager.py:529` | `_length_balanced_shards` 按序列长度均衡切 n 份 | 不均衡会拖慢整波 | 决定每引擎批次 |
| 引擎输出校验 | `angelspec/controller/inference_manager.py:946` | `not isinstance(output, dict) or "mooncake_key" not in output` | 返回 `None`，样本被跳过并计入失败率 | 不回填队列 |
| 连续失败隔离 | `angelspec/controller/inference_manager.py:934` | `count >= inference_quarantine_max_consec_failures`（默认 `3`） | `_quarantine_and_requeue` 隔离引擎并重排样本 | 剩于副本继续服务 |
| 在线 dump 键校验 | `angelspec/inference/online_dump.py:117` | `shapes` 出现 recipe 之外的张量键 | `raise ValueError("Unexpected capture tensor keys")` | 中断 dump，不写残缺资产 |
| 在线 dump BF16 | `angelspec/inference/online_dump.py:123` | 隐藏态 dtype 非 BF16 | `raise ValueError("Native capture expects BF16 hidden states")` | 中断 dump |
| token id 一致性 | `angelspec/inference/online_dump.py:161` | 推理返回 token id 与输入不一致 | `raise ValueError("Inference returned different token IDs")` | 中断 dump |

## 3. 张量键状态机与合法迁移约束

```mermaid
stateDiagram-v2
    [*] --> queued: controller.get_prompts
    queued --> dispatched: _dispatch_dp_wave
    dispatched --> stored: connector.save_kv_layer 写 Mooncake
    stored --> returned: _parse_engine_output 得 mooncake_key
    returned --> enqueued: push_inference_results 入 train/eval 队列
    enqueued --> consumed: Trainer.get 解包张量
    consumed --> [*]: remove_tensors 回收
    dispatched --> requeued: 引擎失败 / quarantine
    requeued --> queued: _requeue
    stored --> dumped: online_dump_enabled 时落盘
    dumped --> [*]
```

- **不可违反的业务不变量**：`mooncake_key` 是引擎→控制器→训练侧的唯一张量句柄（`angelspec/controller/inference_manager.py:946`）；在线 dump 的 recipe 捕获顺序必须与存储层一致（`angelspec/inference/online_dump.py:113`）。

## 4. 幂等、并发互斥与异常补偿回滚表

| 边界 / 故障场景 | 源码检测条件（`路径:行号`） | 保护/回滚/降级动作 |
|---|---|---|
| 引擎连续失败 | `angelspec/controller/inference_manager.py:934` | quarantine 该引擎并把在途样本 `_requeue`（`:838`），其余副本继续 |
| 全部副本隔离 | `angelspec/controller/inference_manager.py:110` | 抛 `NoHealthyEngine` → `_escalate_fatal`（`:832`）触发外层重启 |
| 在线 dump 不完整 | `angelspec/inference/online_dump.py:847` | `finalize` 前 quarantine 不完整的 tensor/receipt 对 |
| 控制器队列空 | `angelspec/controller/inference_manager.py:690` | `_refill_buffer` 重新拉取，不产生空批次 |
| 训练消费完 | `angelspec/controller/inference_manager.py:673` `_drain` | 排空在途结果后再退出，避免样本丢失 |
| OPD 教师契约不一致 | `angelspec/train_entry.py:1309` | `raise RuntimeError` 阻断进入生成阶段 |

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

1. 改补池/分派：`angelspec/controller/inference_manager.py:383`、`:474`、`:548` → 核对 `angelspec/controller/training_controller.py:942` 的分派批次 → 跑 `pytest tests/test_inference_dispatch_overlap.py`。
2. 改引擎输出契约：`angelspec/controller/inference_manager.py:944` → [推理引擎组件](../architecture/inference-engine.md) → [参数组装与映射](../integrations/topology-and-mapping.md) → 跑 `pytest tests/test_inference_manager_ft.py`。
3. 改在线 dump recipe：`angelspec/inference/online_dump.py:113`、`:117` → `angelspec/transfer/mooncake/eagle_store.py:411` 键拼装 → [Mooncake 下游契约](../integrations/downstream/mooncake.md) → 跑 `pytest tests/test_online_dump.py`。
4. 改引擎工厂分派：`angelspec/inference/factory.py:98` → `angelspec/controller/setup.py:176` 的 manager 构造 → 更新 [业务能力总表](index.md) 的 WF-02 串联链。
