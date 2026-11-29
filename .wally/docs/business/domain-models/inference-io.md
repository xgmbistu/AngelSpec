---
kind: domain-model
scope: inference-io
status: draft
origin: generated
source_paths: [angelspec/utils/types.py, angelspec/controller/inference_manager.py, angelspec/models/target/eagle3_target_model.py, angelspec/transfer/mooncake/eagle_store.py, angelspec/inference/engine/sgl_engine.py]
symbols: [InferenceInput, InferenceOutput, Eagle3TargetOutput, _prepare_engine_inputs, _parse_engine_output, put, get]
upstream: [business/index.md, business/domain-models/index.md]
downstream: [integrations/topology-and-mapping.md, business/wf-hidden-state-generation.md]
---

# 推理传输模型（`InferenceInput` / `InferenceOutput` / 张量聚合）

本页描述跨 Ray 进程边界传递的三类 DTO：`InferenceInput`（控制器→推理管理器）、`InferenceOutput`（引擎返回→控制器队列）、`Eagle3TargetOutput`（Mooncake 解包→训练批次）。字段名与转换链的权威来源是 `angelspec/utils/types.py` 与 `angelspec/controller/inference_manager.py`，端到端变形见 [参数组装与映射](../../integrations/topology-and-mapping.md)。

## 1. 实体与存储关系图

```mermaid
erDiagram
    INFERENCE_INPUT ||--o| INFERENCE_OUTPUT : "generate"
    INFERENCE_OUTPUT ||--o| EAGLE3_TARGET_OUTPUT : "get(mooncake_key)"
    EAGLE3_TARGET_OUTPUT ||--o| MOONCAKE_KEYS : "consumed -> remove_tensors"
    INFERENCE_INPUT {
        str data_id PK
        str prompt
        Tensor input_ids
        str packed_loss_mask
        str formatted_prompt
        dict metadata
        dict multimodal_inputs
    }
    INFERENCE_OUTPUT {
        str data_id PK
        str mooncake_key
        dict tensor_shapes
        dict tensor_dtypes
        str packed_loss_mask
        dict metadata
    }
    EAGLE3_TARGET_OUTPUT {
        Tensor input_ids
        Tensor hidden_states
        Tensor target
        Tensor last_hidden_states
        Tensor input_ids_cpu
    }
```

## 2. 精确字段字典（Exact Schema Dictionary）

| 字段 / 键路径 | 类型 | 必填 / 默认值 | 枚举值集合与业务约束 | 定义/校验源码锚点（`路径:行号`） |
|---|---|---|---|---|
| `InferenceInput.data_id` | `str` | 必填 | eval 样本由控制器加 `eval_` 前缀 | `angelspec/utils/types.py:34`、`angelspec/config/eval_config.py:38` |
| `InferenceInput.prompt` | `str` / `list[dict]` / `None` | `None` | 非蒸馏训练模式使用 | `angelspec/utils/types.py:35` |
| `InferenceInput.input_ids` | `Tensor` / `None` | `None` | 蒸馏训练由预处理提供；延迟分词时为 `None` | `angelspec/utils/types.py:36` |
| `InferenceInput.packed_loss_mask` | `str` / `None` | `None` | 打包序列的逐 token loss 掩码 | `angelspec/utils/types.py:37` |
| `InferenceInput.formatted_prompt` | `str` / `None` | `None` | `defer_tokenization=True` 时必非空 | `angelspec/utils/types.py:38`、`angelspec/controller/inference_manager.py:814` |
| `InferenceInput.metadata` | `dict` | `field(default_factory=dict)` | 与引擎返回 metadata 合并 | `angelspec/utils/types.py:39` |
| `InferenceInput.multimodal_inputs` | `dict` / `None` | `None` | 全空时组装字典置 `None` | `angelspec/utils/types.py:40`、`angelspec/controller/inference_manager.py:809` |
| `InferenceOutput.mooncake_key` | `str` | 必填 | 缺失即被判为无效输出 | `angelspec/utils/types.py:48`、`angelspec/controller/inference_manager.py:946` |
| `InferenceOutput.tensor_shapes` | `dict[str, tuple]` | 必填 | 键集合对应 Mooncake 物理键 | `angelspec/utils/types.py:49` |
| `InferenceOutput.tensor_dtypes` | `dict` / `None` | `None` | `get` 时缺失用存储 dtype 兜底 | `angelspec/utils/types.py:50`、`angelspec/transfer/mooncake/eagle_store.py:598` |
| `InferenceOutput.packed_loss_mask` | `str` / `None` | `None` | 缺省回填 `entry.packed_loss_mask` | `angelspec/utils/types.py:51`、`angelspec/controller/inference_manager.py:962` |
| `Eagle3TargetOutput.input_ids` | `Tensor` | 必填 | 其余字段均可 `None` | `angelspec/models/target/eagle3_target_model.py:57` |
| `Eagle3TargetOutput.hidden_states` / `target` / `last_hidden_states` | `Tensor` / `None` | `None` | 由 `shapes` 中是否存在对应键决定 | `angelspec/models/target/eagle3_target_model.py:58`、`:59`、`:60` |
| `Eagle3TargetOutput.input_ids_cpu` | `Tensor` / `None` | `None` | TCP/host-buffer 路径预拷贝，避免 GPU→CPU 往返 | `angelspec/models/target/eagle3_target_model.py:64` |

## 3. 全库存储介质与读写归属矩阵（Writer / Reader Ownership）

| 存储载体 | 精确路径模板 | 权威写入方（Writers + `路径:行号`） | 读取消费方（Readers + `路径:行号`） | 并发与原子性机制 |
|---|---|---|---|---|
| 推理入参 DTO | Ray `ObjectRef` / 队列 | `_build_entry`（`angelspec/data/dataset.py:292`）、`get_prompts`（`angelspec/controller/training_controller.py:668`） | `_prepare_engine_inputs`（`angelspec/controller/inference_manager.py:804`） | `ray.put` 打包 `input_ids` 列表 |
| 引擎返回 DTO | Ray `ObjectRef` | `SglEngine.generate`（`angelspec/inference/engine/sgl_engine.py:490`）、`VllmEngine.generate`（`angelspec/inference/engine/vllm_engine.py:957`） | `_parse_engine_output`（`angelspec/controller/inference_manager.py:944`） | 缺 `mooncake_key` 直接丢弃 |
| Mooncake 张量 | `{key}_ids/_hs/_tgt/_lhs` | `DraftMooncakeStore.put`（`angelspec/transfer/mooncake/eagle_store.py:382`） | `get`（`:565`）/`get_into`（`:725`） | `flush()` 栅栏 + 失败 tombstone |
| 训练批次聚合 | 进程内 dataclass | `get` 返回 `Eagle3TargetOutput`（`:631`） | `Trainer._train_step`（`angelspec/training/trainer.py:1135`） | `to_tensor_dict`（`angelspec/models/target/eagle3_target_model.py:66`）序列化 |

## 4. 字段级转换链与不变量

```text
InferenceInput (angelspec/utils/types.py:27)
  -> _prepare_engine_inputs (angelspec/controller/inference_manager.py:804) 产出 7 键字典
       data_ids / input_ids_ref / packed_loss_mask_list / formatted_prompts /
       return_last_hidden_states / return_logits / multimodal_inputs
  -> engine.generate -> 返回字典（angelspec/inference/engine/sgl_engine.py:490）
       data_id / mooncake_key / tensor_shapes / tensor_dtypes / metadata(可选)
  -> _parse_engine_output (angelspec/controller/inference_manager.py:944) -> InferenceOutput
  -> DraftMooncakeStore.get (angelspec/transfer/mooncake/eagle_store.py:565)
       shapes/dtypes -> 物理键列表 -> Eagle3TargetOutput (:631)
```

- **不可违反的业务不变量**：`shapes`/`dtypes` 必须描述「实际存储后」的张量（`angelspec/transfer/mooncake/eagle_store.py:400` 注释），调用方不得自行推算；SGLang 存入的张量不带 batch 维（`angelspec/inference/engine/sgl_engine.py:569`），训练侧 collator 才补维，二者形状必须完全一致。

## 5. 字段增删改共变清单（Schema Change Playbook）

新增字段必须同步：`angelspec/utils/types.py:27` 或 `:44` 的 dataclass → `angelspec/controller/inference_manager.py:822` 组装字典与 `:957` 序列化 → 三个 `generate` 实现的返回字典（`angelspec/inference/engine/sgl_engine.py:490`、`angelspec/inference/engine/vllm_engine.py:957`）→ `angelspec/transfer/mooncake/eagle_store.py:411` 键拼装与 `:428` shapes/dtypes → [参数组装与映射](../../integrations/topology-and-mapping.md) → 跑 `pytest tests/test_inference_dispatch_overlap.py`。
