---
kind: component
scope: module-dep-matrix
status: draft
origin: generated
source_paths: [angelspec/controller/setup.py, angelspec/inference/factory.py, angelspec/training/trainer.py, angelspec/ray/train_group.py, angelspec/transfer/mooncake/eagle_store.py, angelspec/config/train_config.py]
symbols: [setup_async_training_with_engines, prepare_inference_engines, Trainer, RayTrainGroup, DraftMooncakeStore, config_to_flat_args]
upstream: [architecture/index.md]
downstream: [operations/pitfalls-and-adr.md, operations/boundary.md]
---

# 仓内模块依赖矩阵与影响面图谱

本页刻画仓内各模块之间的真实调用边、高扇入底座枢纽（修改即触发全局影响）与延迟导入边界，供 Agent 评估重构与改动波及范围。组件总表见 [架构总表](index.md)，跨进程桥接见 [主干调用链全景](../overview/callchain-panorama.md)。

## 1. 模块依赖拓扑图

```mermaid
graph LR
    CLI["CLI / 配置 (train_entry.py / config/)"] --> Ctrl["控制器编排 (controller/)"]
    Ctrl --> Ray["Ray 装配 (ray/)"]
    Ray --> Train["训练核心 (training/ / models/)"]
    Ray --> Infer["推理引擎 (inference/)"]
    Infer --> MC["Mooncake 封装 (transfer/mooncake/)"]
    MC --> Train
    Ctrl --> Data["数据管线 (data/)"]
    Data --> HF["HuggingFace / 离线资产"]
    Train --> Cfg["配置扁平态 (config/train_config.py)"]
    Infer --> Cfg
    Ctrl --> Cfg
```

## 2. 模块×模块真实调用边明细

| 调用方模块（Caller） | 被调方模块（Callee） | 耦合介质 | 契约符号 | 证据锚点（`路径:行号`） |
|---|---|---|---|---|
| `angelspec/train_entry.py` | `angelspec/config/train_config.py` | 同步函数调用 | `load_config` / `config_to_flat_args` | `angelspec/train_entry.py:137`、`:146` |
| `angelspec/train_entry.py` | `angelspec/ray/placement_group.py` | 同步函数调用 | `create_placement_groups` / `allocate_train_group` | `angelspec/train_entry.py:1193`、`:1232` |
| `angelspec/train_entry.py` | `angelspec/inference/factory.py` | 同步函数调用 | `prepare_inference_engines` | `angelspec/train_entry.py:1249` |
| `angelspec/train_entry.py` | `angelspec/controller/setup.py` | 同步函数调用 | `setup_async_training_with_engines` | `angelspec/train_entry.py:1321` |
| `angelspec/controller/setup.py` | `angelspec/controller/inference_manager.py` | Ray Actor 创建 | `create_inference_manager` | `angelspec/controller/setup.py:176`、`:181` |
| `angelspec/controller/setup.py` | `angelspec/ray/train_group.py` | 队列绑定 | `train_group.set_train_queues` | `angelspec/controller/setup.py:80`、`:81` |
| `angelspec/inference/factory.py` | `angelspec/inference/engine/*.py` | 字符串动态分派 | `_prepare_hf/sgl/vllm_engines` | `angelspec/inference/factory.py:116`、`:118`、`:123` |
| `angelspec/controller/inference_manager.py` | `angelspec/inference/engine/base.py` | Ray Actor `generate` | `_prepare_engine_inputs` → `generate` | `angelspec/controller/inference_manager.py:804`、`angelspec/inference/engine/base.py:48` |
| `angelspec/inference/engine/vllm_engine.py` | `angelspec/transfer/mooncake/` | KV Connector | `MooncakeHiddenStatesConnector` | `angelspec/inference/engine/vllm_engine.py:533` |
| `angelspec/inference/engine/sgl_engine.py` | `angelspec/transfer/mooncake/eagle_store.py` | 张量 put | `DraftMooncakeStore.put` | `angelspec/inference/engine/sgl_engine.py:490`、`angelspec/transfer/mooncake/eagle_store.py:382` |
| `angelspec/training/trainer.py` | `angelspec/transfer/mooncake/eagle_store.py` | 张量 get | `DraftMooncakeStore.get` | `angelspec/training/trainer.py:941`、`angelspec/transfer/mooncake/eagle_store.py:565` |
| `angelspec/training/trainer.py` | `angelspec/models/ops/loss.py` | 同步函数调用 | `mtp_loss_from_hs` | `angelspec/training/trainer.py:1135`、`angelspec/models/ops/loss.py:302` |
| `angelspec/ray/train_group.py` | `angelspec/training/trainer_actor.py` | Ray Actor 扇出 | `async_init` / `train_from_queue` | `angelspec/ray/train_group.py:121`、`:131` |
| `angelspec/controller/training_controller.py` | `angelspec/data/dataset.py` | 同步函数调用 | `load_training_dataset` | `angelspec/controller/training_controller.py:454`、`angelspec/data/dataset.py:535` |
| `angelspec/config/train_config.py` | `angelspec/config/eval_config.py` | 校验调用 | `named_eval_datasets` | `angelspec/config/train_config.py:929`、`:931` |

## 3. 变更爆炸半径与架构审计（Blast-Radius Audit）

- **高扇入核心底座（改签名必须全仓搜索调用点并跑全量单测）**：
  1. `config_to_flat_args`（`angelspec/config/train_config.py:957`）：产出全仓唯一消费的 `flat_args`，任何扁平键改名影响 CLI、控制器、工厂、训练与推理全部模块。
  2. `DraftMooncakeStore.put` / `get`（`angelspec/transfer/mooncake/eagle_store.py:382`、`:565`）：推理写与训练读的唯一张量契约，键后缀或 shapes/dtypes 变更会同时破坏两侧。
  3. `InferenceEngine.generate`（`angelspec/inference/engine/base.py:48`）：三个引擎实现 + `_prepare_engine_inputs`（`angelspec/controller/inference_manager.py:804`）+ `_parse_engine_output`（`:944`）四处必须同改。
  4. `AutoDraftModel` / `AutoDraftModelConfig`（`angelspec/models/draft/auto.py:40`、`:104`）：7 种架构加载的唯一注册表。
- **循环依赖与函数内延迟导入（Lazy Import）记录**：
  - `angelspec/config/mooncake_config.py:125` 在 `from_flat_args` 内部 `from angelspec.ray.ray_actor import RayActor`，规避 config → ray → config 的循环。
  - `angelspec/controller/setup.py:62` 在 `setup_async_training_with_engines` 内部导入 `AsyncTrainingController`，规避 setup → controller → setup 的循环。
  - `angelspec/inference/factory.py:144` 在 `prepare_eval_engine` 内部导入 `EvalEngine`，把可选引擎的导入推迟到真正配置时。
  - `angelspec/inference/engine/vllm_runtime_patch.py:1829` 在 `apply_all` 内部导入 `deep_gemm_compat`，避免插件加载期强依赖。
  - 未发现其他为规避循环引用而写在函数体内部的导入。
- **内嵌子仓 / 跨进程边界约定**：
  - 本仓无 `vendor/` 或 `sandbox/` 内嵌子仓；`tools/patches/` 仅为外部引擎补丁文本，不参与同进程导入。
  - 跨进程边界全部经 Ray Actor 与 Mooncake 中转（见 [主干调用链全景](../overview/callchain-panorama.md) 第 3 节桥接表），静态调用图在此断链。

## 4. 跨仓依赖矩阵（`repo_deps` · 单仓工作区）

**单仓模式**：本工作区仅纳管 `repo/` 一个 Git 仓库，`repo_deps` 为空，不存在仓到仓依赖边，也无跨仓循环依赖；外部下游系统（vLLM / SGLang / Mooncake / HuggingFace / Ray / W&B）均属仓外黑盒 SDK，其出向契约见 [上下游集成总览](../integrations/index.md) 与 `integrations/downstream/` 各页，跨仓环检测结论为「不适用」。

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

1. 改高扇入底座签名：先按第 2 节表逐一核对调用点 → 更新 [参数组装与映射](../integrations/topology-and-mapping.md) → 跑 `pytest tests/ -v` 全量回归。
2. 新增模块调用边：本页第 2 节登记 → [架构总表](index.md) 补「直接上游/下游」列 → [主干调用链全景](../overview/callchain-panorama.md) 桥接表补行 → `.wiki-meta.json` 的 `moduleTree` 同步。
3. 新增延迟导入：记录到本页第 3 节并说明规避的循环，避免后续被误当成无用 import 删除。
