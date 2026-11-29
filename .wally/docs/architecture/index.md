---
kind: component
scope: architecture-index
status: draft
origin: generated
source_paths: [angelspec/train_entry.py, angelspec/controller/setup.py, angelspec/inference/factory.py, angelspec/models/draft/auto.py, angelspec/utils/env.py, angelspec/data/dataset.py, angelspec/transfer/mooncake/eagle_store.py]
symbols: [run_training, setup_async_training_with_engines, prepare_inference_engines, AutoDraftModel, get_angelspec_env_vars, load_training_dataset, DraftMooncakeStore]
upstream: [INDEX.md, overview/system-architecture.md]
downstream: [architecture/module-dep-matrix.md, operations/boundary.md]
---

# 组件技术架构总表

本页按运行时框架模型（Archetype）汇总全仓全部技术模块，并把不单独成篇的 Tier 3 工具/数据目录完整归档，确保全仓源码目录 100% 纳入路由索引（未映射源码目录为 0）。分层红线见 [系统技术架构](../overview/system-architecture.md)，依赖边见 [模块依赖矩阵](module-dep-matrix.md)。

## 1. 全量核心组件矩阵（Tier 1 & Tier 2）

| 组件标识 | 框架模型（Archetype） | 源码路径 | 核心入口符号（`路径:行号`） | 技术能力与业务边界 | 直接上游 | 直接下游 | 详情文档 |
|---|---|---|---|---|---|---|---|
| `cli-and-config` | `UI / CLI` | `angelspec/train_entry.py`、`angelspec/offline_entry.py`、`angelspec/config/`、`configs/` | `parse_config`（`angelspec/train_entry.py:119`） | YAML + 点号覆盖解析、校验、快照、CLI 子命令 | 工程师 / 调度脚本 | 控制器、工厂 | [cli-and-config.md](cli-and-config.md) |
| `controller-orchestrator` | `Async Worker` | `angelspec/controller/`、`angelspec/ray/` | `setup_async_training_with_engines`（`angelspec/controller/setup.py:39`） | 队列分派、Actor 生命周期、容错隔离、步数推导、评测/保存 | CLI | 训练组、推理引擎 | [controller-orchestrator.md](controller-orchestrator.md) |
| `inference-engine` | `API / RPC Actor` | `angelspec/inference/`、`angelspec/inference/engine/` | `prepare_inference_engines`（`angelspec/inference/factory.py:98`） | HF/SGLang/vLLM 三引擎、隐藏态写入 Mooncake、KV Connector | 控制器 | Mooncake、vLLM/SGLang | [inference-engine.md](inference-engine.md) |
| `training-core-engine` | `Core Engine` | `angelspec/training/`、`angelspec/models/` | `Trainer.train_from_queue`（`angelspec/training/trainer.py:617`） | 7 种草稿架构前向、损失、FSDP2 优化步、checkpoint | 控制器队列 | Mooncake、HuggingFace | [training-core-engine.md](training-core-engine.md) |
| `data-pipeline` | `Data & Adapter` | `angelspec/data/`、`angelspec/transfer/` | `load_training_dataset`（`angelspec/data/dataset.py:535`） | 语料解析、loss mask、离线资产、Mooncake 字典拼装 | 控制器 | HuggingFace、Mooncake | [data-pipeline.md](data-pipeline.md) |

`AutoDraftModel`（`angelspec/models/draft/auto.py:40`）是训练核心的多态分派枢纽；`get_angelspec_env_vars`（`angelspec/utils/env.py:75`）是所有 Actor 的环境注入底座；`DraftMooncakeStore`（`angelspec/transfer/mooncake/eagle_store.py:161`）是推理↔训练的唯一张量通道。

## 2. 轻量辅助模块归档表（Tier 3 Utilities — 零遗漏兜底）

| 源码文件路径 / 目录 | 核心导出函数 / 类 / 常量 | 调用方模块 | 具体职责说明 | 关联文档 |
|---|---|---|---|---|
| `angelspec/utils/env.py` | `get_angelspec_env_vars`、`_ANGELSPEC_ENV_KEYS` | 全部 Ray Actor | 环境变量白名单转发与代理清空 | [配置字典](../contracts/configuration.md) |
| `angelspec/utils/logging.py` | `setup_logger`、`_get_logger_level` | 各 Actor | 分角色结构化日志 | [排障 Runbook](../operations/runbook-and-observability.md) |
| `angelspec/utils/metrics.py` | `token_metric_totals`、`means_from_token_totals` | 控制器/训练 | token 加权指标归约 | [追踪契约](../integrations/downstream/tracking.md) |
| `angelspec/utils/types.py` | `InferenceInput`、`InferenceOutput` | 控制器/引擎 | 跨进程 DTO | [推理传输模型](../business/domain-models/inference-io.md) |
| `angelspec/utils/hf_config_registry.py` | `register_extra_hf_configs` | vLLM 插件 | 自定义 `AutoConfig.register` | [HuggingFace 下游契约](../integrations/downstream/huggingface.md) |
| `angelspec/utils/wandb.py`、`swanlab.py` | `init_wandb_primary`、`init_swanlab_primary` | 训练循环 | 指标上报与脱敏 | [追踪契约](../integrations/downstream/tracking.md) |
| `angelspec/utils/usp.py`、`distributed.py`、`tensor.py`、`misc.py`、`packing_balance.py` | USP/分布式/张量/杂项工具 | 训练与推理 | 长序列并行、端口、张量辅助 | [训练核心](training-core-engine.md) |
| `angelspec/plugins/` | `load_plugins` | `hf_config_registry` | 运行期插件加载 | [认知边界](../operations/boundary.md) |
| `angelspec/data/eval_prompts/`（`gsm8k`/`humaneval`/`math500`/`mbpp`/`mtbench`/`livecodebench` jsonl） | 评测提示集 | `online_eval` | 内置评测语料 | [WF-03](../business/wf-online-eval.md) |
| `angelspec/config/*.json`（30+ 份 `*draft_config.json`） | 打包草稿配置 | `AutoDraftModelConfig.from_file` | 各架构默认配置 | [配置模型](../business/domain-models/config-model.md) |
| `angelspec/models/ops/` | `loss.py`、`flex_attention.py`、`sparse_indices.py`、`ulysses.py` 等 | 训练核心 | 损失、稀疏注意力、USP 算子 | [训练核心](training-core-engine.md) |
| `angelspec/models/target/` | `eagle3_target_model.py`、`target_indexer.py`、`dsv41_target.py` 等 | 推理侧 | 目标模型适配与张量聚合 | [推理传输模型](../business/domain-models/inference-io.md) |
| `configs/draft_models/`、`configs/train_with_decode/` | 示例 YAML | 启动脚本 | 草稿/带解码训练配置样例 | [配置 Schema](../contracts/api/config-schema.md) |
| `scripts/ops/`（`cluster.sh`、`cluster.env.example`、`stage_model_local.py`、`kill_mooncake_actor.py`） | 集群运维脚本 | 训练平台 | 多节点启停与模型暂存 | [部署与运行时](../operations/deployment-and-runtime.md) |
| `scripts/hy_v4_flash_*.py`、`scripts/train_retry.sh` | 校验/重试脚本 | 工程师 | 批不变性、捕获一致性、训练重试 | [CLI 与插件](../contracts/api/cli-and-plugins.md) |
| `tools/`（24 个脚本） | `convert_to_hf.py`、`eval_accept_rate.py`、`generate_data.py` 等 | 工程师 | 权重转换、评测、数据生成 | [CLI 与插件](../contracts/api/cli-and-plugins.md) |
| `tools/patches/{vllm,sglang,custom}/` | 运行时补丁文件 | `apply_all` | 外部引擎版本适配 | [高危雷区](../operations/pitfalls-and-adr.md) |
| `examples/`（16 个 `run.sh` + `examples/data/`） | 各架构启动脚本 | 工程师 | 单机/多节点训练样例 | [CLI 与插件](../contracts/api/cli-and-plugins.md) |
| `docs/`（`concepts/`、`get_started/`、`basic_usage/`、`advanced_features/`、`_static/`） | Sphinx 文档 | 读者 | 官方用户文档（外部权威） | [认知边界](../operations/boundary.md) |
| `tests/`（71 个 `test_*.py`）、`conftest.py` | pytest 用例与 mock finder | CI | 回归验证与重依赖隔离 | [构建与单测映射](../operations/dev-and-test.md) |
| `.github/workflows/lint.yml`、`ISSUE_TEMPLATE/`、`copilot-instructions.md` | CI 配置 | GitHub Actions | pre-commit 静态检查 | [构建与单测映射](../operations/dev-and-test.md) |
| `pyproject.toml`、`Makefile`、`.pre-commit-config.yaml`、`conftest.py`、根级 `README.md` / `AGENTS.md` / `CONTRIBUTING.md` / `LICENSE` | 构建与协作约定 | 全仓 | 依赖、命令、规范 | [构建与单测映射](../operations/dev-and-test.md) |
| `.agent/`、`.agents/`、`.codebuddy/`、`.codex/`、`.windsurf/`、`.wally/` | SOP / IDE / 知识库元数据 | 工具链 | 非业务源码，属外部权威配置 | [认知边界](../operations/boundary.md) |

## 3. 源码目录零遗漏对账结论

上表逐一登记 `angelspec/` 全部 15 个二级目录、`configs/`、`scripts/`、`tools/`、`examples/`、`docs/`、`tests/`、`.github/` 及仓库根构建文件；IDE/SOP 元数据目录（`.agent`、`.agents`、`.codebuddy`、`.codex`、`.windsurf`、`.wally`）显式归入 [认知边界](../operations/boundary.md) 的「非业务源码」类。**未映射源码目录 = 0**。

## 4. 共变耦合与新增组件清单（Agent Co-Change Playbook）

1. 新增组件目录：本页第 1 节矩阵登记 → [模块依赖矩阵](module-dep-matrix.md) 补调用边 → [INDEX 反向索引](../INDEX.md) 加行 → `.wiki-meta.json` 的 `moduleTree` 与 `fileToDocs` 同步。
2. 新增 Tier 3 工具：本页第 2 节登记 → 核对 [CLI 与插件](../contracts/api/cli-and-plugins.md) 是否为可执行入口 → 更新 [构建与单测映射](../operations/dev-and-test.md) 的测试映射。
3. 新增下游系统：[上下游集成总览](../integrations/index.md) 登记 → `integrations/downstream/mooncake.md` 独立成篇 → 本页组件矩阵补「直接下游」列。
