---
kind: api-contract
scope: config-schema
status: draft
origin: generated
source_paths: [angelspec/config/train_config.py, configs/default.yaml, angelspec/config/inference_config.py, angelspec/config/mooncake_config.py, angelspec/config/eval_config.py, examples/qwen3-8b-dfly/run.sh]
symbols: [Config, load_config, config_to_flat_args, _PREFIXED_SECTIONS, InferenceConfig, MooncakeConfig, named_eval_cache_key]
upstream: [contracts/api-reference.md]
downstream: [contracts/configuration.md, business/domain-models/config-model.md]
---

# 入向接口分组页：YAML 配置 Schema 与点号覆盖

YAML 配置是本仓体量最大的入向接口面：`OmegaConf.structured(Config)` 定义 9 个子节，CLI 点号覆盖可改写任意叶子键。本页展开 [入向接口契约全集](../api-reference.md) 的配置分组，精确字段字典见 [配置模型](../../business/domain-models/config-model.md)，环境变量全表见 [配置字典](../configuration.md)。

## 1. 配置节与扁平前缀规则

| 配置节 | dataclass 定义（`路径:行号`） | YAML 示例位置 | 扁平前缀 | 消费形态 |
|---|---|---|---|---|
| `model` | `ModelConfig`（`angelspec/config/train_config.py:157`） | `configs/default.yaml:1` | 无 | `target_model_path`、`draft_model_config` |
| `dataset` | `DatasetConfig`（`angelspec/config/train_config.py:35`） | `configs/default.yaml:8` | 无 | `train_data_path`、`chat_template`、`eval_interval` |
| `training` | `TrainingConfig`（`angelspec/config/train_config.py:168`） | `configs/default.yaml:15` | 无 | `micro_batch_size`、`learning_rate`、`num_epochs`、`ttt_length` |
| `debug` | `DebugConfig`（`angelspec/config/train_config.py:108`） | — | 无 | 调试开关 |
| `logging` | `LoggingConfig`（`angelspec/config/train_config.py:127`） | `configs/default.yaml:48` | 无 | `report_to`、`wandb_key`、`swanlab_key` |
| `inference` | `InferenceConfig`（`angelspec/config/inference_config.py:132`） | `configs/default.yaml:28` | 无（子节带前缀） | `inference_engine_type`、`inference_batch_size` |
| `inference.sglang` | `SGLangConfig`（`angelspec/config/inference_config.py:36`） | `configs/default.yaml:30` | `sglang_` | `sglang_tp_size`、`sglang_extra_args` |
| `inference.vllm` | `VllmConfig`（`angelspec/config/inference_config.py:72`） | — | `vllm_` | `vllm_tp_size`、`vllm_block_size`、`vllm_extra_args` |
| `mooncake` | `MooncakeConfig`（`angelspec/config/mooncake_config.py:30`） | `configs/default.yaml:55` | `mooncake_` | `mooncake_master_server_address`、`mooncake_protocol` |
| `decode` | `DecodeConfig`（`angelspec/config/train_config.py:556`） | — | `decode_` | `decode_speculative_algorithm` 等 |
| `online_eval` | `OnlineEvalConfig`（`angelspec/config/train_config.py:577`） | — | `online_eval_` | `online_eval_num_gpus`、`online_eval_reasoning_effort` |
| `offline` | `OfflineConfig`（`angelspec/config/train_config.py:634`） | — | `offline_` | `offline_manifest_path`、`offline_frozen_target_path` |
| `online_dump` | `OnlineDumpConfig`（`angelspec/config/train_config.py:646`） | — | `online_dump_` | `online_dump_dump_path`、`online_dump_max_pending_bytes` |
| 顶层键 | `Config`（`angelspec/config/train_config.py:678`） | `configs/default.yaml:69`、`:70` | 无 | `cache_dir`、`output_dir`、`model_download_dir` |

前缀集合由 `angelspec/config/train_config.py:946` 的 `_PREFIXED_SECTIONS` 定义，共 7 项；`config_to_flat_args`（`:957`）在 `:970` 处理嵌套子配置，`_add`（`:960`）对重复键直接抛 `ValueError`（`:962`）。

## 2. 逐节精确字段样例（取自 `configs/default.yaml`）

| 键路径 | 类型 | 默认值 | 约束 / 说明 | 锚点（`路径:行号`） |
|---|---|---|---|---|
| `model.target_model_path` | `str` | `???` | OmegaConf 强制必填 | `configs/default.yaml:2` |
| `model.trust_remote_code` | `bool` | `false` | 传给 `AutoConfig.from_pretrained` | `configs/default.yaml:3` |
| `model.embedding_key` / `lm_head_key` | `str` | `model.embed_tokens.weight` / `lm_head.weight` | 权重键名 | `configs/default.yaml:5`、`:6` |
| `dataset.chat_template` | `str` | `llama3` | 须在 `TEMPLATE_REGISTRY` 内 | `configs/default.yaml:10` |
| `dataset.eval_interval` | `int` | `50` | 主循环评测间隔 | `configs/default.yaml:12` |
| `dataset.cache_eval_hidden_states` | `bool` | `true` | 控制 eval 隐藏态缓存 | `configs/default.yaml:13` |
| `training.micro_batch_size` / `draft_accumulation_steps` | `int` | `2` / `1` | 优化步累计微批 | `configs/default.yaml:16`、`:17` |
| `training.learning_rate` / `max_grad_norm` / `warmup_ratio` | `float` | `1e-4` / `0.5` / `0.015` | 优化器参数 | `configs/default.yaml:18`、`:20`、`:26` |
| `training.save_interval` / `prefetch_depth` / `seed` | `int` | `5000` / `2` / `0` | 保存与取数 | `configs/default.yaml:23`、`:22`、`:24` |
| `inference.inference_engine_type` | `str` | `sgl` | 合法值 `hf`/`sgl`/`vllm` | `configs/default.yaml:29`、`angelspec/inference/factory.py:111` |
| `inference.sglang.extra_args.attention_backend` | `str` | `flashinfer` | 透传给 `sgl.Engine` | `configs/default.yaml:35` |
| `inference.sglang.extra_args.enable_torch_compile` | `bool` | `true` | 透传开关 | `configs/default.yaml:38` |
| `logging.report_to` | `str` | `none` | 追踪后端选择 | `configs/default.yaml:49` |
| `mooncake.global_segment_size` / `local_buffer_size` | `str` | `8GB` / `2GB` | 接受 `str` 或 `int` 字节 | `configs/default.yaml:59`、`:60` |
| `mooncake.protocol` / `max_seq_len` / `hidden_dim` | `str`/`int` | `tcp` / `8192` / `4096` | 缓冲尺寸计算输入 | `configs/default.yaml:61`、`:65`、`:66` |
| `cache_dir` / `output_dir` | `str` | `./cache` / `???` | 属 `_ALWAYS_LOCAL_PATH_KEYS` | `configs/default.yaml:69`、`:70` |

## 3. CLI 点号覆盖键合法性

| 规则 | 实现（`路径:行号`） | 违规结果 |
|---|---|---|
| 覆盖项由 `parse_known_args` 收集 | `angelspec/train_entry.py:135` | — |
| 每个覆盖项须含 `=` 且不以 `-` 开头 | `angelspec/offline_entry.py:32` | `parser.error("Configuration overrides must be section.key=value")` |
| 点号列表转配置 | `OmegaConf.from_dotlist`（`angelspec/config/train_config.py:917`） | 非法结构抛配置异常 |
| 相对路径解析 | `_resolve_relative_paths`（`angelspec/config/train_config.py:709`） | 数据路径相对 config 文件目录解析 |
| 覆盖示例 | `training.learning_rate=5e-5 training.num_train_steps=500` | `examples/qwen3-8b-dfly/run.sh:39`、`:41` |
| 脚本内拼接 | `"$@"` 追加用户覆盖 | `examples/qwen3-8b-dfly/run.sh:42` |

`run.sh` 默认注入三个覆盖键：`training.training_num_gpus_per_node`（`:39`）、`inference.inference_num_gpus`（`:40`）、`inference.inference_num_gpus_per_node`（`:41`），用户额外参数在 `:42` 追加。

## 4. 配置校验管线与错误分支

```text
load_config (angelspec/config/train_config.py:893)
  ├─ _normalize_legacy_backend (:862) -> 旧 backend 名归一
  ├─ _resolve_relative_paths (:709 / :922) -> 路径解析
  ├─ OmegaConf.merge (:921)
  ├─ _validate_vllm_config (:753) -> vLLM 并行/后端组合校验
  ├─ _validate_eval_max_seq_length (:765) -> 评测长度校验
  ├─ _validate_online_dump_config (:783) -> 在线 dump 约束
  ├─ _validate_min_seq_length (:841) / _validate_keep_epoch_checkpoints (:853)
  └─ named_eval_datasets (angelspec/config/eval_config.py:11) -> 评测集名合法性
       └─ 名称不合法 -> raise ValueError (angelspec/config/eval_config.py:30)
```

评测集名须匹配 `[\w.-]{1,64}` 且不得为 `.` / `..`（`angelspec/config/eval_config.py:27`、`:28`）；`named_eval_cache_key`（`:50`）把 28 个配置字段纳入 sha256 指纹（`:64`、`:123`），配置漂移自动使评测缓存失效。

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

1. 新增配置节：`angelspec/config/train_config.py:678` 的 `Config` 字段 → `:946` `_PREFIXED_SECTIONS` → `configs/default.yaml` 默认值 → [配置字典](../configuration.md) → 跑 `pytest tests/test_config_backend.py`。
2. 新增校验：`angelspec/config/train_config.py:924` 起的 `_validate_*` 调用序列 → 补 [错误码字典](../error-codes.md) 的 ValueError 条目 → 跑 `pytest tests/test_default_flags.py`。
3. 改 `extra_args` 透传：`angelspec/config/inference_config.py:68` / `:127` → 核对 `angelspec/inference/engine/sgl_engine.py:47` 的 `_PROTECTED_ENGINE_KEYS` → 更新 [SGLang 下游契约](../../integrations/downstream/sglang.md)。
