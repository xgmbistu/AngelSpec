---
kind: integration
scope: integrations-overview
status: draft
origin: generated
source_paths: [angelspec/inference/factory.py, angelspec/transfer/mooncake/store.py, angelspec/controller/setup.py, angelspec/config/mooncake_config.py, angelspec/utils/env.py]
symbols: [prepare_inference_engines, MooncakeHiddenStateStore, setup_async_training_with_engines, MooncakeConfig, get_angelspec_env_vars]
upstream: [INDEX.md, overview/system-architecture.md]
downstream: [integrations/topology-and-mapping.md, integrations/downstream/mooncake.md]
---

# 上下游集成与调用拓扑总览

AngelSpec 是离线训练框架，不对外提供在线服务；「上游」是 CLI 与 YAML 配置，「下游」是推理引擎 SDK、分布式存储、分布式运行时与实验追踪。本页汇总全部组件「上游被谁调 ↔ 下游调了谁」的双向拓扑，并完整登记 6 类外部下游系统，逐系统字典契约见 `downstream/` 子目录，字段级映射见 [参数组装与映射](topology-and-mapping.md)。

## 1. 上下游调用拓扑图（Inbound ↔ Internal ↔ Outbound）

```mermaid
graph LR
    CLI["CLI / YAML 配置 (angelspec/train_entry.py)"] --> Ctrl["控制器编排 (angelspec/controller/)"]
    Ctrl --> Ray["Ray 分布式运行时 (angelspec/ray/)"]
    Ray --> Train["训练核心 (angelspec/training/)"]
    Ray --> Infer["推理引擎 (angelspec/inference/engine/)"]
    Infer --> MC["Mooncake 张量存储 (angelspec/transfer/mooncake/)"]
    MC --> Train
    Infer --> VLLM["vLLM"]
    Infer --> SGL["SGLang"]
    Train --> HF["HuggingFace transformers / datasets"]
    Ctrl --> Track["W&B / SwanLab / 日志"]
```

| 边界层 | 本仓边界文件 | 协议形态 |
|---|---|---|
| 入向 | `angelspec/train_entry.py:129`、`angelspec/offline_entry.py:9` | CLI argparse + OmegaConf 点号覆盖 |
| 内部编排 | `angelspec/controller/setup.py:39`、`angelspec/inference/factory.py:98` | Ray Actor `ObjectRef` / `Queue` |
| 出向 | `angelspec/transfer/mooncake/store.py:61`、`angelspec/utils/env.py:75` | Mooncake SDK / env_vars |

## 2. 仓内组件「上游有谁 ↔ 下游调谁」双向速查表

| 本仓组件 / 模块 | 源码路径 | 直接上游调用方（符号 + `路径:行号`） | 调用的仓内下游模块 | 调用的外部下游封装 | 组件架构页 |
|---|---|---|---|---|---|
| 控制器编排 | `angelspec/controller/` | `run_training`（`angelspec/train_entry.py:1137`） | `angelspec/ray/`、`angelspec/training/` | [Ray](downstream/ray.md)、[追踪](downstream/tracking.md) | [controller-orchestrator.md](../architecture/controller-orchestrator.md) |
| 推理引擎工厂 | `angelspec/inference/factory.py` | `run_training`（`angelspec/train_entry.py:1249`） | `angelspec/inference/engine/` | [vLLM](downstream/vllm.md)、[SGLang](downstream/sglang.md) | [inference-engine.md](../architecture/inference-engine.md) |
| Mooncake 封装 | `angelspec/transfer/mooncake/` | `SglEngine` / `VllmEngine` / `Trainer` | `angelspec/config/mooncake_config.py:30` | [Mooncake](downstream/mooncake.md) | [data-pipeline.md](../architecture/data-pipeline.md) |
| 训练核心 | `angelspec/training/` | `RayTrainGroup.train_from_queue`（`angelspec/ray/train_group.py:131`） | `angelspec/models/`、`angelspec/transfer/` | [HuggingFace](downstream/huggingface.md) | [training-core-engine.md](../architecture/training-core-engine.md) |
| 数据管线 | `angelspec/data/` | `AsyncTrainingController.load_dataset`（`angelspec/controller/training_controller.py:454`） | `angelspec/data/offline.py` | [HuggingFace](downstream/huggingface.md) | [data-pipeline.md](../architecture/data-pipeline.md) |

## 3. 外部下游依赖系统全量清单（Downstream Registry）

> 强制区分传输底座与业务封装层：`angelspec/transfer/mooncake/store.py:38` 只是底座，业务字典拼装在 `angelspec/transfer/mooncake/eagle_store.py:382`；推理引擎的三条 SDK 分支由 `angelspec/inference/factory.py:109` 白名单分派。

| 下游系统名 | 承担业务职责 | 协议与成功码判定 | 底层传输/SDK（`路径:行号`） | 本仓业务封装文件（组装参数层） | 出向字典契约专页 |
|---|---|---|---|---|---|
| Mooncake | 推理↔训练隐藏态中转 | `setup()` 返回 0/None；`batch_put_from` | `angelspec/transfer/mooncake/store.py:131` | `angelspec/transfer/mooncake/eagle_store.py:382` | [mooncake.md](downstream/mooncake.md) |
| vLLM | `extract_hidden_states` 推理 | `kv_transfer_params` 非空 | `angelspec/inference/engine/vllm_engine.py:216` | `angelspec/inference/engine/vllm_engine.py:521` | [vllm.md](downstream/vllm.md) |
| SGLang | `spec_training` 推理 | `mooncake_key` 存在 | `angelspec/inference/engine/sgl_engine.py:138` | `angelspec/inference/engine/sgl_engine.py:236` | [sglang.md](downstream/sglang.md) |
| HuggingFace | 模型配置/权重/语料 | `from_pretrained` 返回对象 | `angelspec/config/utils.py:78` | `angelspec/config/utils.py:112` | [huggingface.md](downstream/huggingface.md) |
| Ray | 分布式 Actor 编排 | `ray.get(init_refs)` 全部返回 | `angelspec/ray/placement_group.py:312` | `angelspec/utils/env.py:75` | [ray.md](downstream/ray.md) |
| W&B / SwanLab | 指标与日志上报 | `is_active()` | `angelspec/utils/wandb.py:60` | `angelspec/utils/swanlab.py:71` | [tracking.md](downstream/tracking.md) |

## 4. 协议、凭据与外部黑盒边界

- **零硬编码地址**：`master_server_address` / `metadata_server` 全部来自 `angelspec/config/mooncake_config.py:51`、`:53` 的配置项，禁止在源码写死内部平台地址。
- **凭据脱敏**：`HF_TOKEN`（`angelspec/utils/env.py:14`）经白名单转发给 Ray Actor；`wandb_key` / `swanlab_key` 在 `angelspec/utils/swanlab.py:43` 被列入脱敏集合，禁止回显或写日志。
- **代理清空**：Mooncake 元数据 PUT 走集群内网 IP，`angelspec/utils/env.py:96` 与 `angelspec/transfer/mooncake/store.py:103` 两处主动清空 HTTP 代理，否则返回 `http=400 -> rc=-200`。
- **仓外黑盒**：vLLM / SGLang / Mooncake master / HuggingFace Hub / Ray 集群的服务端内部实现不在本仓内，详见 [认知边界声明](../operations/boundary.md)；本仓只记录出向字典与返回解包键。
