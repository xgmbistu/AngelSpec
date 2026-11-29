---
kind: domain-model
scope: config-model
status: draft
origin: generated
source_paths: [angelspec/config/train_config.py, angelspec/config/inference_config.py, angelspec/config/mooncake_config.py, angelspec/config/eval_config.py, configs/default.yaml]
symbols: [Config, DatasetConfig, TrainingConfig, InferenceConfig, SGLangConfig, VllmConfig, MooncakeConfig, load_config, config_to_flat_args]
upstream: [business/index.md, business/domain-models/index.md]
downstream: [contracts/configuration.md, contracts/api-reference.md]
---

# 配置模型（`Config` 与扁平化契约）

配置模型是 AngelSpec 唯一的运行参数权威来源：9 个 dataclass 经 `OmegaConf.structured` 合成 `DictConfig`，再由 `config_to_flat_args` 压成 `argparse.Namespace` 供全仓消费。字段的 YAML 键名与代码键名并不相同，映射规则见 [术语表](../../overview/glossary.md)，全量键表见 [配置字典](../../contracts/configuration.md)。

## 1. 实体与存储关系图

```mermaid
classDiagram
    class Config {
        +DatasetConfig dataset
        +TrainingConfig training
        +InferenceConfig inference
        +LoggingConfig logging
        +MooncakeConfig mooncake
        +OfflineConfig offline
        +OnlineDumpConfig online_dump
        +OnlineEvalConfig online_eval
        +DecodeConfig decode
        +str output_dir
        +str cache_dir
    }
    class InferenceConfig {
        +str inference_engine_type
        +SGLangConfig sglang
        +VllmConfig vllm
    }
    Config --> InferenceConfig
    Config --> DatasetConfig
    Config --> TrainingConfig
```

## 2. 精确字段字典（Exact Schema Dictionary）

| 字段 / 键路径 | 类型 | 默认值 | 枚举值集合与业务约束 | 定义/校验源码锚点（`路径:行号`） |
|---|---|---|---|---|
| `Config` 根（9 个子节 + 3 个顶层键） | dataclass | — | `mooncake` 为 `dict[str, Any]` 而非 dataclass | `angelspec/config/train_config.py:678`、`:688` |
| `dataset.chat_template` | `str` | `"llama3"` | 须在 `TEMPLATE_REGISTRY` 内 | `configs/default.yaml:10`、`angelspec/data/template.py:60` |
| `dataset.train_data_path` / `eval_data_path` | `str` | `???` / `null` | `???` 是 OmegaConf 强制必填标记 | `configs/default.yaml:9`、`:11` |
| `training.micro_batch_size` / `learning_rate` / `num_epochs` / `ttt_length` | `int`/`float` | `2` / `1e-4` / `10` / `7` | 见 `TrainingConfig` | `configs/default.yaml:16`、`:18`、`:21`、`:25`、`angelspec/config/train_config.py:168` |
| `inference.inference_engine_type` | `str` | `"hf"`（代码）/ `"sgl"`（YAML） | `hf` / `sgl` / `vllm` 白名单 | `angelspec/config/inference_config.py:139`、`configs/default.yaml:29`、`angelspec/inference/factory.py:111` |
| `inference.sglang.tp_size` / `mem_fraction_static` | `int` / `float` | `8` / `0.8` | `SGLangConfig`；YAML 覆盖为 `1` / `0.8` | `angelspec/config/inference_config.py:45`、`:51`、`configs/default.yaml:31`、`:32` |
| `VllmConfig.block_size` | `int` | `64` | 与 MLA/DSA 稀疏后端强绑定 | `angelspec/config/inference_config.py:108` |
| `VllmConfig.data_parallel_size` | `int` | `1` | `dp>1` 需 `external_launcher` 路径 | `angelspec/config/inference_config.py:93`、`:90` |
| `MooncakeConfig.metadata_server` | `str` | `"http://localhost:8090/metadata"` | 由 `metadata_port` 或环境变量推导 | `angelspec/config/mooncake_config.py:52`、`:131` |
| `MooncakeConfig.store_full_error_codes` | `tuple[int]` | `(-200,)` | 写满重试判定码集合 | `angelspec/config/mooncake_config.py:72` |
| `MooncakeConfig.num_aux_layers` | `int` | `3` | DFlash 捕获 5、DFlare 9，默认值仅适配 Eagle3 | `angelspec/config/mooncake_config.py:70` |
| `logging.report_to` | `str` | `"none"` | `none` / `wandb` / `swanlab` / `tensorboard` | `configs/default.yaml:49`、`angelspec/config/train_config.py:989` |
| `output_dir` / `cache_dir` | `str` | `""` / `"./cache"` | 属 `_ALWAYS_LOCAL_PATH_KEYS`，按 CWD 解析 | `angelspec/config/train_config.py:693`、`:690`、`:696` |
| `EVAL_DATA_ID_PREFIX` | `str` | `"eval_"` | 评测样本 data_id 前缀常量 | `angelspec/config/eval_config.py:38` |

## 3. 全库存储介质与读写归属矩阵（Writer / Reader Ownership）

| 存储载体 | 精确路径模板 | 权威写入方（Writers + `路径:行号`） | 读取消费方（Readers + `路径:行号`） | 并发与原子性机制 |
|---|---|---|---|---|
| 结构化配置 | `configs/*.yaml` | `load_config`（`angelspec/config/train_config.py:893`） | `config_to_flat_args`（`:957`） | `OmegaConf.merge`（`:921`）后不可变；重复键 `:962` 抛错 |
| CLI 点号覆盖 | 进程 argv | `OmegaConf.from_dotlist`（`angelspec/config/train_config.py:917`） | 同上 | 与 YAML 按序 merge，后者优先 |
| 配置快照 | `output_dir` 下快照文件 | `_save_config_snapshot`（`angelspec/config/train_config.py:879`） | 人工复核 / 续训 | `save_snapshot=True` 时写 |
| 扁平运行时态 | `argparse.Namespace` | `config_to_flat_args`（`:957`） | 全仓 `args.*` | 单次进程内不可变 |
| 派生别名 | `world_size`、`dynamic_loss_mask`、`use_wandb` 等 | `angelspec/config/train_config.py:986`、`:988`、`:989` | 训练/日志模块 | 由 YAML 键推导，禁止重复定义 |
| 评测缓存指纹 | `named_eval_cache_key` 的 `fields` 元组 | `angelspec/config/eval_config.py:64`、`:95` | `:123` sha256 前 24 位 | 配置漂移自动失效 |

## 4. 解析与校验管线

```text
OmegaConf.structured(Config) (angelspec/config/train_config.py:899)
  ├─ _normalize_legacy_backend (angelspec/config/train_config.py:862) -> 旧 backend 名归一
  ├─ _resolve_relative_paths (angelspec/config/train_config.py:709) -> 数据路径相对 config 目录解析
  ├─ OmegaConf.merge (angelspec/config/train_config.py:921)
  ├─ _validate_vllm_config / _validate_eval_max_seq_length / _validate_online_dump_config
  │    (angelspec/config/train_config.py:753 / :765 / :783)
  ├─ _validate_min_seq_length / _validate_keep_epoch_checkpoints (angelspec/config/train_config.py:841 / :853)
  └─ config_to_flat_args (angelspec/config/train_config.py:957) -> _PREFIXED_SECTIONS (:946) 加前缀
```

`MooncakeConfig.from_flat_args`（`angelspec/config/mooncake_config.py:117`）与 `from_env`（`:226`）是配置模型的两个旁路构造器：前者从扁平 args 读 `mooncake_*`，后者从 `MOONCAKE_*` 环境变量读，二者优先级由 [配置字典](../../contracts/configuration.md) 记录。

## 5. 字段增删改共变清单（Schema Change Playbook）

新增字段必须同步：`angelspec/config/train_config.py:678` 的 `Config` 子节声明 → `:946` `_PREFIXED_SECTIONS`（若属带前缀节）→ `:957` `config_to_flat_args` 的 `_add` 重复键校验 → `configs/default.yaml` 默认值 → `named_eval_cache_key` 的 fields 元组（`angelspec/config/eval_config.py:64`，仅影响评测缓存的字段）→ [配置字典](../../contracts/configuration.md) → 跑 `pytest tests/test_config_backend.py` 与 `pytest tests/test_default_flags.py`。
