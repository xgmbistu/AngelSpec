---
kind: domain-model
scope: domain-models-index
status: draft
origin: generated
source_paths: [angelspec/config/train_config.py, angelspec/utils/types.py, angelspec/models/target/eagle3_target_model.py, angelspec/data/offline.py]
symbols: [Config, InferenceInput, InferenceOutput, Eagle3TargetOutput, HiddenDataset, HiddenWriter]
upstream: [business/index.md]
downstream: [business/domain-models/config-model.md, business/domain-models/inference-io.md]
---

# 核心领域与数据模型总览

AngelSpec 的持久化实体分三类：**配置模型**（`Config` 及其 9 个子 dataclass，权威来源是 YAML + CLI 覆盖）、**推理传输模型**（`InferenceInput` / `InferenceOutput` / `Eagle3TargetOutput`，进程内与 Ray 队列传递）、**离线资产模型**（`HiddenDataset` / `HiddenWriter`，磁盘 safetensors）。本页给出实体关系与读写归属，逐字段字典见 [配置模型](config-model.md) 与 [推理传输模型](inference-io.md)。

## 1. 实体与存储关系图

```mermaid
erDiagram
    CONFIG ||--o{ FLAT_ARGS : "config_to_flat_args"
    CONFIG ||--o{ DRAFT_CONFIG : "model.draft_model_config"
    FLAT_ARGS ||--o{ INFERENCE_INPUT : "load_training_dataset"
    INFERENCE_INPUT ||--o| INFERENCE_OUTPUT : "generate"
    INFERENCE_OUTPUT ||--o| EAGLE3_TARGET_OUTPUT : "get by mooncake_key"
    INFERENCE_OUTPUT ||--o| HIDDEN_DATASET : "online_dump_enabled"
    CONFIG {
        str output_dir
        str cache_dir
        str model_download_dir
    }
    INFERENCE_OUTPUT {
        str data_id PK
        str mooncake_key
        dict tensor_shapes
        dict tensor_dtypes
    }
```

| 实体 | 业务语义 | 权威定义（`路径:行号`） | 专页 |
|---|---|---|---|
| `Config` | 全仓唯一结构化配置根 | `angelspec/config/train_config.py:678` | [config-model.md](config-model.md) |
| `InferenceInput` | 待送推理的单样本 DTO | `angelspec/utils/types.py:27` | [inference-io.md](inference-io.md) |
| `InferenceOutput` | 推理返回的张量句柄 DTO | `angelspec/utils/types.py:44` | [inference-io.md](inference-io.md) |
| `Eagle3TargetOutput` | 训练侧解包后的张量聚合 | `angelspec/models/target/eagle3_target_model.py:56` | [inference-io.md](inference-io.md) |
| `HiddenDataset` / `HiddenWriter` | 离线隐藏态资产读写 | `angelspec/data/offline.py:328`、`:583` | [WF-04](../wf-offline-distillation.md) |

## 2. 精确字段字典（跨实体摘要）

| 字段 / JSON 键路径 | 类型 | 必填 / 默认值 | 枚举值集合与业务约束 | 定义/校验源码锚点（`路径:行号`） |
|---|---|---|---|---|
| `Config.output_dir` | `str` | 默认 `""`，实际由 YAML 必填 | `_ALWAYS_LOCAL_PATH_KEYS` 之一，不随配置文件目录解析 | `angelspec/config/train_config.py:693`、`:696` |
| `Config.cache_dir` | `str` | `"./cache"` | 同上 | `angelspec/config/train_config.py:690` |
| `InferenceInput.data_id` | `str` | 必填 | 样本唯一标识，eval 样本带 `eval_` 前缀 | `angelspec/utils/types.py:34`、`angelspec/config/eval_config.py:38` |
| `InferenceOutput.mooncake_key` | `str` | 必填 | 缺失即被 `_parse_engine_output` 判为无效 | `angelspec/utils/types.py:48` |
| `InferenceOutput.tensor_shapes` | `dict[str, tuple]` | 必填 | 键集合对应 Mooncake 物理键 | `angelspec/utils/types.py:49` |
| `Eagle3TargetOutput.input_ids` | `Tensor` | 必填 | 其余张量字段均可为 `None` | `angelspec/models/target/eagle3_target_model.py:57` |
| `LEGACY_FORMAT` | `str` | `"angelspec_hidden_v1"` | 与 native v2 逐层命名不兼容 | `angelspec/data/offline.py:20` |

## 3. 全库存储介质与读写归属矩阵（Writer / Reader Ownership）

| 存储载体 | 精确路径模板 | 权威写入方（Writers + `路径:行号`） | 读取消费方（Readers + `路径:行号`） | 并发与原子性机制 |
|---|---|---|---|---|
| 结构化配置 | `configs/*.yaml` + CLI 点号覆盖 | `load_config`（`angelspec/config/train_config.py:893`）、`_save_config_snapshot`（`:879`） | `config_to_flat_args`（`:957`） | `OmegaConf.merge` 不可变合成；重复键在 `:962` 抛错 |
| Ray 队列 | `controller.get_train_queues` / `get_eval_queues` | `push_inference_results`（`angelspec/controller/training_controller.py:689`） | `Trainer._iter_batches_from_queue`（`angelspec/training/trainer.py:941`） | Ray `Queue`，按 DP 世界分片 |
| Mooncake 张量池 | `{key}_ids/_hs/_tgt/_lhs` | `DraftMooncakeStore.put`（`angelspec/transfer/mooncake/eagle_store.py:382`） | `get`（`:565`）/`get_into`（`:725`） | `flush()`（`:447`）栅栏 + tombstone 失败标记 |
| 离线资产 | `manifest.json` + 单样本 safetensors | `HiddenWriter.write`（`angelspec/data/offline.py:639`） | `HiddenDataset.load`（`:493`） | `writer_lock`（`:30`） + `atomic_json`（`:134`） |
| checkpoint | `output_dir/checkpoints` | `Trainer.save_model`（`angelspec/training/trainer.py:1015`） | `load_checkpoint`（`:1065`） | epoch 保留上限清理 |

## 4. 字段增删改共变清单（Schema Change Playbook）

新增或重命名字段必须同步：`angelspec/config/train_config.py:678` 的 `Config` 字段 → `:946` `_PREFIXED_SECTIONS` 扁平前缀 → `:957` `config_to_flat_args` 计算别名 → `configs/default.yaml` 默认值 → [配置字典](../../contracts/configuration.md) → 单测 Fixture（`tests/test_config_backend.py`）。若字段进入 `named_eval_cache_key`（`angelspec/config/eval_config.py:64` 的 fields 元组），还必须让评测缓存指纹失效，详见 [WF-03](../wf-online-eval.md)。
