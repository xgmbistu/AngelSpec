---
kind: panorama
scope: glossary
status: draft
origin: generated
source_paths: [angelspec/models/draft/auto.py, angelspec/config/train_config.py, angelspec/inference/engine/base.py, angelspec/data/template.py, angelspec/models/ops/loss.py]
symbols: [AutoDraftModel, AutoDraftModelConfig, Config, InferenceEngine, ChatTemplate, TEMPLATE_REGISTRY, opd_two_stream_kl_from_hs]
upstream: [INDEX.md]
downstream: [business/domain-models/index.md, architecture/index.md]
---

# 领域术语与代码符号精确映射表

本页消除需求话术（草稿模型、目标模型、TTT、块并行）与底层源码类名、配置键之间的命名鸿沟；Agent 拿到自然语言任务后应先把术语替换为下表精确符号再检索代码，配套定义见 [领域模型总览](../business/domain-models/index.md) 与 [组件总表](../architecture/index.md)。

## 1. 自然语言术语 ↔ 源码符号映射字典

| 需求/论文常见叫法（含别名） | 精确技术与业务定义 | 源码对应类 / 字段 / 枚举 | 权威定义位置（`路径:行号`） |
|---|---|---|---|
| 草稿模型 / Drafter / 草案模型 | 被训练的投机解码小模型，7 种架构共用一条训练管线 | `AutoDraftModel`、`AutoDraftModelConfig` | `angelspec/models/draft/auto.py:40`、`angelspec/models/draft/auto.py:104` |
| 目标模型 / Target / 教师 | 冻结权重、只产出隐藏态与 logits 的大模型 | `model.target_model_path`、`InferenceEngine.generate` | `configs/default.yaml:2`、`angelspec/inference/engine/base.py:48` |
| MTP / 多头预测 | 以目标末层隐藏态为输入的单头 TTT 草稿架构 | `MTPConfig`、`MTPDraftModel` | `angelspec/models/draft/auto.py:48` |
| DFlash / 块并行 | 锚点采样 + 并行块生成，带文档隔离打包 | `DFlashConfig`、`DFlashDraftModel` | `angelspec/models/draft/auto.py:44` |
| DFly2 / Index Share | 复用目标稀疏注意力 top-k 索引与 KV 潜变量的草稿 | `DFly2Config`、`DFly2DraftModel` | `angelspec/models/draft/auto.py:46` |
| 配置解析 / 覆盖参数 | YAML 结构化配置 + 点号 CLI 覆盖的合成结果 | `Config`、`load_config`、`config_to_flat_args` | `angelspec/config/train_config.py:678`、`angelspec/config/train_config.py:893` |
| 推理引擎 / 生成器 | 产出隐藏态并写入 Mooncake 的 Ray Actor 抽象 | `InferenceEngine` | `angelspec/inference/engine/base.py:30` |
| 对话模板 / Chat Template | 决定消息渲染与 loss mask 边界的模板对象 | `ChatTemplate`、`TEMPLATE_REGISTRY` | `angelspec/data/template.py:26`、`angelspec/data/template.py:60` |
| 隐藏态存储键 / mooncake_key | 引擎返回给控制器的张量检索主键 | `mooncake_key` | `angelspec/inference/engine/sgl_engine.py:490` |
| TTT / Test-Time Training | 多深度 on-policy rollout，训练步数 `ttt_length` | `training.ttt_length` | `configs/default.yaml:25` |
| OPD / 在线策略蒸馏 | 以目标分布为教师的双流 KL 目标 | `opd_two_stream_kl_from_hs` | `angelspec/models/ops/loss.py:512` |

## 2. 易混概念严格辨析（Disambiguation）

| 概念 A（源码符号） | 概念 B（源码符号） | 关键差异（粒度 / 读写时机 / 混用后果） | 对照源码锚点 |
|---|---|---|---|
| `AutoDraftModel`（按 config 类映射） | `AutoDraftModelConfig`（按 architectures 字符串映射） | 前者按 `type(config)` 取模型类，后者按 JSON `architectures[0]` 取配置类；DFlare 靠 `model_arch` 二次分派，漏配会静默重建成 DFlash | `angelspec/models/draft/auto.py:41` vs `angelspec/models/draft/auto.py:110` |
| 结构化 `Config`（嵌套 OmegaConf） | `flat_args`（argparse.Namespace） | 前者用于校验与快照，后者为全仓实际消费形态，子节键被加前缀；直接读 YAML 键名会取不到值 | `angelspec/config/train_config.py:678` vs `angelspec/config/train_config.py:957` |
| `InferenceEngine.generate` 抽象签名 | `_prepare_engine_inputs` 组装字典 | 抽象签名用 `data_id` 单数，真实组装键为 `data_ids` 复数；改签名必须同步字典键 | `angelspec/inference/engine/base.py:48` vs `angelspec/controller/inference_manager.py:822` |
| `MooncakeHiddenStateStore`（传输底座） | `DraftMooncakeStore`（业务字典拼装） | 底座只管连接/注册缓冲，业务层才生成 `_ids/_hs/_tgt/_lhs` 键与 shapes/dtypes；只看底座会漏掉全部张量契约 | `angelspec/transfer/mooncake/store.py:38` vs `angelspec/transfer/mooncake/eagle_store.py:382` |

## 3. 代码命名与枚举惯例

- **架构注册约定**：`angelspec/models/draft/auto.py:110` 的 `_config_mapping` 是唯一合法 `architectures` 字面量集合；新增草稿架构必须同时登记模型映射（`:41`）与配置映射（`:110`），否则 `from_dict` 在 `angelspec/models/draft/auto.py:142` 抛 `ValueError`。
- **配置扁平前缀**：`angelspec/config/train_config.py:946` 的 `_PREFIXED_SECTIONS` 规定 `offline_`、`decode_`、`online_dump_`、`online_eval_`、`mooncake_`、`sglang_`、`vllm_` 七类前缀；YAML 里写 `vllm.tp_size`，代码里读 `vllm_tp_size`。
- **引擎类型合法值**：`hf`、`sgl`、`vllm` 由 `angelspec/inference/factory.py:111` 白名单强制；注意力后端 `usp` 出现在 `angelspec/train_entry.py:185` 的默认标志推导中。
- **键后缀约定**：Mooncake 单样本四个物理键固定后缀 `_ids`、`_hs`、`_tgt`、`_lhs`，见 `angelspec/transfer/mooncake/eagle_store.py:411`；`shapes`/`dtypes` 子字典键名为 `input_ids`、`hidden_states`、`target`、`last_hidden_states`（`:428`）。

## 4. 缩写与配置键前缀速查

| 缩写 | 全称 / 含义 | 首次出现锚点 |
|---|---|---|
| OPD | On-Policy Distillation，在线策略蒸馏 | `angelspec/models/ops/loss.py:512`、`angelspec/config/train_config.py:634` |
| USP | Ulysses Sequence Parallelism，长序列并行 | `angelspec/train_entry.py:283` |
| DP / TP / PP | 数据 / 张量 / 流水并行 | `angelspec/config/inference_config.py:45`、`angelspec/config/inference_config.py:93` |
| FSDP / HSDP | 全分片 / 混合分片数据并行 | `angelspec/train_entry.py:255` |
| FT | Fault Tolerance，推理引擎故障隔离 | `angelspec/config/inference_config.py:141` |

术语变更时必须同步 [领域模型总览](../business/domain-models/index.md)、[配置字典](../contracts/configuration.md) 与 [入向接口参考](../contracts/api-reference.md) 的键名说明。
