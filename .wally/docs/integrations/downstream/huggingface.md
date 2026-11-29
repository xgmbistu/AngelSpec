---
kind: downstream-contract
scope: huggingface
status: draft
origin: generated
source_paths: [angelspec/config/utils.py, angelspec/models/draft/auto.py, angelspec/utils/hf_config_registry.py, angelspec/data/dataset.py, angelspec/__init__.py, pyproject.toml]
symbols: [generate_draft_model_config, AutoDraftModel, AutoDraftModelConfig, register_extra_hf_configs, load_training_dataset]
upstream: [integrations/index.md, integrations/topology-and-mapping.md]
downstream: [business/domain-models/config-model.md]
---

# 下游出向接口契约：HuggingFace transformers / datasets / Hub

HuggingFace 生态是本仓的模型与语料来源：`transformers.AutoConfig`/`AutoTokenizer`/`AutoModelForCausalLM` 负责目标配置读取与草稿权重加载，`datasets` 负责训练语料迭代，`HF_HOME`/`HF_TOKEN` 决定本地缓存与鉴权。封装分散在 `angelspec/config/utils.py`、`angelspec/models/draft/auto.py` 与 `angelspec/utils/hf_config_registry.py`；字段流入 [配置模型](../../business/domain-models/config-model.md)，拓扑见 [上下游集成总览](../index.md)。

## 1. 封装定位与连接契约

| 契约项 | 精确值 / 规则 | 源码锚点（`路径:行号`） |
|---|---|---|
| 运行依赖 | `transformers`、`datasets`、`qwen-vl-utils`、`accelerate` | `pyproject.toml:13`、`:14`、`:19`、`:22` |
| 包发现 | `[tool.setuptools.packages.find] include = ["angelspec*"]` | `pyproject.toml:35` |
| 配置读取入口 | `AutoConfig.from_pretrained(target_model_path, cache_dir=..., trust_remote_code=True)` | `angelspec/config/utils.py:78` |
| 词表读取入口 | `AutoTokenizer.from_pretrained(...)`，用 `len(tokenizer)` 修正 `config.vocab_size` | `angelspec/config/utils.py:85`、`:88` |
| 草稿权重加载 | `AutoDraftModel.from_pretrained` 继承 `AutoModelForCausalLMBase` | `angelspec/models/draft/auto.py:78`、`:26` |
| 自定义配置注册 | `AutoConfig.register("hy_v3"/"deepseek_v41"/"hy_v4_flash"/"hy_v4_vl", ...)` | `angelspec/utils/hf_config_registry.py:18`、`:28`、`:44`、`:58` |
| 插件加载 | `register_extra_hf_configs` 先调 `load_plugins()` 再幂等注册 | `angelspec/utils/hf_config_registry.py:9`、`:6` |
| 公共成功判定 | `from_pretrained` 返回对象；`architectures` 字段必须在 `_config_mapping` 内 | `angelspec/models/draft/auto.py:141` |

## 2. 本仓上游调用方反查表（Who Calls This Wrapper）

| 本仓封装方法 | 上游调用模块与函数 | 所属业务流 | 调用点锚点（`路径:行号`） |
|---|---|---|---|
| `generate_draft_model_config` | 训练配置自动生成草稿 config | [配置模型](../../business/domain-models/config-model.md) | `angelspec/config/utils.py:61` |
| `AutoDraftModelConfig.from_file` | `_get_draft_model_config` / `offline_entry export-assets` | [训练主循环](../../business/wf-training-loop.md) | `angelspec/models/draft/auto.py:158`、`angelspec/offline_entry.py:48` |
| `AutoConfig.from_pretrained` | 目标模型配置读取 | [隐藏态生成流程](../../business/wf-hidden-state-generation.md) | `angelspec/config/utils.py:78` |
| `load_training_dataset` → `datasets` | 控制器 `load_dataset` | [训练主循环](../../business/wf-training-loop.md) | `angelspec/data/dataset.py:535`、`angelspec/controller/training_controller.py:454` |
| `register_extra_hf_configs` | vLLM 插件 `apply_all` 首段 | 进程启动 | `angelspec/inference/engine/vllm_runtime_patch.py:1836` |

## 3. 封装方法总清单

| 序号 | 封装函数签名 | 下游目标 | 读写类型 | 备注 | 定义锚点（`路径:行号`） |
|---|---|---|---|---|---|
| 1 | `generate_draft_model_config(target_model_path, template_config_path=None, cache_dir=None)` | `AutoConfig.from_pretrained` + `AutoTokenizer.from_pretrained` | 读 | 返回草稿 config 字典 | `angelspec/config/utils.py:61` |
| 2 | `AutoDraftModelConfig.from_dict(config)` | `transformers` 配置类 `from_dict` | 读 | 强制 `tie_word_embeddings=False`、补 `draft_vocab_size` | `angelspec/models/draft/auto.py:124`、`:127`、`:152` |
| 3 | `AutoDraftModelConfig.from_file(config_path)` | 本地 JSON / 打包 config 回退 | 读 | 走 `_legacy_file_aliases` | `angelspec/models/draft/auto.py:158`、`:105` |
| 4 | `AutoDraftModel.from_pretrained(...)` | `AutoModelForCausalLMBase.from_pretrained` | 读 | 临时替换 logger 过滤 embed 初始化告警 | `angelspec/models/draft/auto.py:78`、`:86` |
| 5 | `register_extra_hf_configs()` | `AutoConfig.register` | 写（注册表） | 幂等，异常静默吞掉 | `angelspec/utils/hf_config_registry.py:4`、`:19` |
| 6 | `load_conversation_dataset(args)` | `datasets` 迭代 | 读 | 产出 `data_id`/`input_ids`/`loss_mask` | `angelspec/data/dataset.py:348` |

## 4. 逐方法请求字典与响应解包契约（Full Dict Schemas）

### 4.1 `generate_draft_model_config` → 草稿 config 字典（`angelspec/config/utils.py:61-150`）

#### A. 发往下游的组装参数表（Outbound Payload Dict）

| 下游调用参数 | 类型 | 必填条件 | 默认值 / 固定值 | 值来源与转换逻辑 | 组装行号 |
|---|---|---|---|---|---|
| `target_model_path` | `str` | 必填 | — | 透传给 `AutoConfig.from_pretrained` 与 `AutoTokenizer.from_pretrained` | `angelspec/config/utils.py:78`、`:85` |
| `cache_dir` | `str` / `None` | 可选 | `None` | 由调用方传入，控制 HF 缓存目录 | `angelspec/config/utils.py:62` |
| `trust_remote_code` | `bool` | 必填 | `True` | 硬编码常量（两处） | `angelspec/config/utils.py:79`、`:86` |
| `template_config_path` | `str` / `None` | 可选 | `None` | 非空则用 `json.load` 作基底 | `angelspec/config/utils.py:96`、`:98` |
| `model_type` | `str` | 必填 | `"llama"` | 无模板时硬编码覆盖 | `angelspec/config/utils.py:107`、`:110` |
| `architectures` | `list[str]` | 无模板时 | `["LlamaForCausalLMEagle3"]` | 无模板分支默认 | `angelspec/config/utils.py:107` |

#### B. 参数映射与返回字典表（Response Unpacking）

| 返回字典键路径 | 类型 | 判空兜底与转换规则 | 解包行号 |
|---|---|---|---|
| `vocab_size` 等 14 项 | `any` | `param_mappings` 逐项从 `text_config`/`target_config` 取属性，缺失跳过 | `angelspec/config/utils.py:112`、`:128` |
| `rope_scaling` | `dict` | `_normalize_rope_scaling` 为 `yarn` 补 `beta_fast=32.0` 等 4 个默认值 | `angelspec/config/utils.py:38`、`:48` |
| `torch_dtype` | `str` | `torch.dtype` 转字符串并去掉 `torch.` 前缀 | `angelspec/config/utils.py:135` |
| `num_hidden_layers` / `tie_word_embeddings` / `use_cache` | `int` / `bool` | 固定 `1` / `False` / `True` | `angelspec/config/utils.py:143`、`:144`、`:145` |
| `draft_vocab_size` | `int` | 缺省回填 `config.get("vocab_size")` | `angelspec/config/utils.py:147` |
| `config["architectures"][0]` | `str` | `from_dict` 要求恰好 1 个且必须在 `_config_mapping` 内 | `angelspec/models/draft/auto.py:131`、`:136`、`:141` |

#### C. 下游错误码拦截与翻译

| 下游错误码 / 条件 | 下游语义 | 本仓转换后的行为 | 代码行号 |
|---|---|---|---|
| `architectures is None` | 配置文件缺字段 | `raise ValueError("No architectures found in the config file")` | `angelspec/models/draft/auto.py:134` |
| `len(architectures) != 1` | 多架构 | `raise ValueError("Only one architecture is supported")` | `angelspec/models/draft/auto.py:137` |
| 未知 architecture | 未注册 | `raise ValueError(f"Architecture {architecture} not supported")` | `angelspec/models/draft/auto.py:142` |
| `DFlareDraftModel` 但 `model_arch != "dflare"` | 配置不一致 | `raise ValueError` | `angelspec/models/draft/auto.py:145` |
| tokenizer 词表大于 config | VLM 扩词表 | 用 `len(tokenizer)` 覆写并 `logger.warning` | `angelspec/config/utils.py:89`、`:90` |
| HF 自定义 config 注册失败 | transformers 版本差异 | `except Exception: pass` 静默降级 | `angelspec/utils/hf_config_registry.py:19` |

## 5. 共变耦合与修改清单（Co-Change Playbook）

- **新增目标模型族**：`angelspec/utils/hf_config_registry.py:18` 起注册 `AutoConfig` → 核对 `angelspec/models/draft/auto.py:41` 的 config 类映射 → 在 `angelspec/config/` 新增 `*draft_config.json` → 更新 [配置模型](../../business/domain-models/config-model.md) 与 `pytest tests/test_draft_model_config.py`。
- **改 `param_mappings`**：`angelspec/config/utils.py:112` → 核对 `angelspec/models/draft/auto.py:110` 的配置类接受字段 → [配置字典](../../contracts/configuration.md) 的 draft config 说明 → 跑 `pytest tests/test_release_config_names.py`。
- **改 `from_pretrained` 行为**：`angelspec/models/draft/auto.py:78` → 核对 `angelspec/__init__.py:37` 的 `__all__` 导出 → 跑 `pytest tests/test_serving_export.py`。
- **凭据安全**：`HF_TOKEN` 由 `angelspec/utils/env.py:14` 转发给 Ray Actor，禁止写入日志或配置文件；`register_extra_hf_configs` 的多处 `except Exception: pass`（`angelspec/utils/hf_config_registry.py:19`）会掩盖注册失败，排障时须结合 [Runbook](../../operations/runbook-and-observability.md) 检查实际 config 类是否加载。
