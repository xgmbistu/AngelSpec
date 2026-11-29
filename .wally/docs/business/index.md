---
kind: workflow
scope: business-index
status: draft
origin: generated
source_paths: [angelspec/controller/loop.py, angelspec/controller/eval.py, angelspec/controller/online_eval.py, angelspec/train_entry.py, angelspec/data/offline.py]
symbols: [run_training_loop, training_loop, run_eval, setup_online_eval, run_training, HiddenDataset]
upstream: [INDEX.md, overview/business-architecture.md]
downstream: [business/domain-models/index.md, contracts/api-reference.md]
---

# 业务能力与核心流程总清单

AngelSpec 的业务闭环是「用目标模型隐藏态训练投机解码草稿模型」：CLI 触发 → 装配分布式 Actor → 后台持续生成隐藏态 → 同步训练 → 按间隔评测/保存 → 发布草稿权重。本页全量归档 4 条 `WF-*` 流程并建立「业务场景 ↔ 触发入口 ↔ 下游扇出 ↔ 数据模型」索引，业务域划分见 [业务架构全景](../overview/business-architecture.md)。

## 1. 全量业务流程路由总表（Complete Workflow Inventory）

| 流程 ID | 业务域 | 流程名称 | 触发入口（命令 / 条件 + `路径:行号`） | 串联模块与外部下游链 | 变更的核心实体/状态 | 专页路径 |
|---|---|---|---|---|---|---|
| `WF-01` | 训练 | 同步训练主循环 | `python3 -m angelspec.train_entry --config X`（`angelspec/train_entry.py:1350`） | CLI → 控制器 → Ray → 训练核心 → Mooncake | `flat_args`、`checkpoint`、草稿权重 | [wf-training-loop.md](wf-training-loop.md) |
| `WF-02` | 供数 | 后台隐藏态生成 | `setup_async_training_with_engines`（`angelspec/controller/setup.py:39`） | 控制器 → 推理引擎 → Mooncake → 训练队列 | `InferenceInput` → `InferenceOutput` | [wf-hidden-state-generation.md](wf-hidden-state-generation.md) |
| `WF-03` | 评测 | 在线真实评测 + 模拟评测 | `training_loop` 每 `eval_interval` 步（`angelspec/controller/loop.py:346`） | 控制器 → EvalEngine / 服务子进程 → 指标日志 | `EvalSetupState`、`OnlineEvalState` | [wf-online-eval.md](wf-online-eval.md) |
| `WF-04` | 离线 | 在线 dump 落盘 + 离线训练 | `offline_manifest_path`（`angelspec/train_entry.py:1144`）或 `online_dump_enabled` | OnlineDumpWriter → `HiddenDataset` → 训练循环 | safetensors 资产、`manifest.json` | [wf-offline-distillation.md](wf-offline-distillation.md) |

## 2. 业务域 ↔ 接口组 ↔ 错误码 ↔ 配置键交叉速查

| 业务域 | 入向接口前缀 | 调用的外部下游封装 | 专属错误码 / 降级标识前缀 | 核心控制配置键 |
|---|---|---|---|---|
| 训练 | `--config` + `training.*`（见 [api-reference.md](../contracts/api-reference.md)） | [Ray](../integrations/downstream/ray.md)、[Mooncake](../integrations/downstream/mooncake.md) | `MooncakeSampleUnavailable`、训练结果校验失败（见 [error-codes.md](../contracts/error-codes.md)） | `training.num_train_steps`、`training.save_interval` |
| 供数 | `inference.*` | [vLLM](../integrations/downstream/vllm.md)、[SGLang](../integrations/downstream/sglang.md) | `NoHealthyEngine`、quarantine 重排 | `inference.inference_buffer_threshold`、`inference_ft_enabled` |
| 评测 | `dataset.eval_*`、`online_eval.*` | [追踪](../integrations/downstream/tracking.md) | 服务未就绪 / 子进程超时 | `dataset.eval_interval`、`online_eval.num_gpus` |
| 离线 | `offline.*`、`online_dump.*` | [HuggingFace](../integrations/downstream/huggingface.md) | `Incomplete existing sample`、`Unexpected capture tensor keys` | `offline.manifest_path`、`online_dump.dump_path` |

## 3. 业务域边界与能力矩阵

| 业务域标识 | 业务域名称 | 核心业务职责 | 核心状态实体 | 归属代码模块 | 核心准入约束 |
|---|---|---|---|---|---|
| `DOM-01` | 草稿模型训练 | 以目标隐藏态为监督优化草稿权重 | `Eagle3TargetOutput`、checkpoint | `angelspec/training/`、`angelspec/models/` | `dataset_size > 0`（`angelspec/controller/loop.py:310`） |
| `DOM-02` | 隐藏态供给 | 推理引擎产出并中转目标隐藏态 | `InferenceInput`、`InferenceOutput` | `angelspec/inference/`、`angelspec/controller/` | 引擎类型在白名单内（`angelspec/inference/factory.py:111`） |
| `DOM-03` | 质量评测 | 模拟 loss + 真实投机解码接受长度 | `EvalSetupState`（`angelspec/controller/eval.py:52`）、`OnlineEvalState`（`angelspec/controller/online_eval.py:220`） | `run_eval`（`angelspec/controller/eval.py:221`）、`setup_online_eval`（`angelspec/controller/online_eval.py:246`） | 已配置 eval 数据集 |
| `DOM-04` | 离线资产 | 隐藏态落盘、校验与复用 | `HiddenDataset`（`angelspec/data/offline.py:328`）、`HiddenWriter`（`:583`） | `validate_sample`（`angelspec/data/offline.py:251`） | recipe 与存储层一致 |

## 4. 全局业务不变量（不可破坏的红线）

1. **优化步口径不变量**：`completed_steps` 与 `lr_total_steps` 同为优化步（非 dispatch 数），锚点 `angelspec/controller/loop.py:298`。
2. **张量句柄不变量**：`mooncake_key` 是跨进程唯一张量句柄，缺失即丢弃样本，锚点 `angelspec/controller/inference_manager.py:946`。
3. **教师冻结不变量**：目标模型只由推理侧读取，训练侧不加载教师权重，锚点 `angelspec/training/trainer.py:233`。
4. **凭据安全不变量**：`wandb_key` / `swanlab_key` / `HF_TOKEN` 不进日志与快照，锚点 `angelspec/utils/swanlab.py:43`、`angelspec/utils/env.py:14`。
5. **评测指纹不变量**：28 个配置字段纳入 `named_eval_cache_key`，配置漂移必须使缓存失效，锚点 `angelspec/config/eval_config.py:64`。

## 5. 流程页与领域模型互链

四条流程共享 [配置模型](domain-models/config-model.md) 与 [推理传输模型](domain-models/inference-io.md)；字段级变形统一查 [参数组装与映射](../integrations/topology-and-mapping.md)，错误信息统一查 [错误码字典](../contracts/error-codes.md)，改动前的联动检查统一查 [高危雷区](../operations/pitfalls-and-adr.md)。
