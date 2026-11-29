---
kind: panorama
scope: business-architecture
status: draft
origin: generated
source_paths: [angelspec/controller/loop.py, angelspec/controller/training_controller.py, angelspec/inference/factory.py, angelspec/config/train_config.py, angelspec/data/dataset.py]
symbols: [training_loop, AsyncTrainingController, prepare_inference_engines, Config, load_training_dataset]
upstream: [INDEX.md]
downstream: [business/index.md, business/domain-models/index.md]
---

# 业务架构全景

AngelSpec 面向的触发角色是「算法工程师 / 训练平台调度脚本」，核心业务能力是「用冻结目标模型的隐藏态训练 7 种投机解码草稿架构」；端到端闭环为：配置与语料输入 → 分布式隐藏态生成 → 同步优化 → 评测/保存 → 草稿权重发布。全量流程索引见 [业务能力总表](../business/index.md)，技术分层见 [系统技术架构](system-architecture.md)。

## 1. 角色触发源与业务域拓扑

```mermaid
graph LR
    subgraph triggers ["触发源 (Actors and Triggers)"]
        User["算法工程师 / CLI"]
        Sched["训练平台调度脚本"]
        Timer["eval_interval / save_interval 周期"]
    end
    subgraph domains ["业务能力域"]
        D1["训练域 (angelspec/training/)"]
        D2["供数域 (angelspec/inference/)"]
        D3["评测域 (angelspec/controller/eval.py)"]
        D4["离线资产域 (angelspec/data/offline.py)"]
    end
    subgraph comps ["支撑底座与下游"]
        C1["Ray 与控制器 (angelspec/ray/)"]
        C2["Mooncake (angelspec/transfer/mooncake/)"]
        C3["vLLM / SGLang / HuggingFace"]
    end
    User --> D1
    Sched --> D1
    Timer --> D3
    D1 --> C1
    D2 --> C1
    D2 --> C2
    D2 --> C3
    C2 --> D1
    D4 --> D1
```

| 触发源 | 入口形态 | 首个业务符号（`路径:行号`） |
|---|---|---|
| 算法工程师 | `python3 -m angelspec.train_entry --config X` | `parse_config`（`angelspec/train_entry.py:119`） |
| 训练平台 | `examples/qwen3-8b-dfly/run.sh` / `scripts/ops/cluster.sh` | `run_training`（`angelspec/train_entry.py:1137`） |
| 周期事件 | `eval_interval` / `save_interval` | `training_loop`（`angelspec/controller/loop.py:277`）、`_is_save_interval_step`（`:110`） |

## 2. 业务域边界与能力矩阵

| 业务域标识 | 业务域名称 | 核心业务职责 | 核心状态实体 | 归属代码模块 | 核心准入/配额约束 | 关联业务清单 |
|---|---|---|---|---|---|---|
| `DOM-01` | 草稿模型训练 | 以目标隐藏态为监督优化草稿权重 | checkpoint、`Eagle3TargetOutput` | `angelspec/training/`、`angelspec/models/` | `dataset_size > 0`（`angelspec/controller/loop.py:310`） | [业务总表](../business/index.md) |
| `DOM-02` | 隐藏态供给 | 推理引擎产出并中转目标隐藏态 | `InferenceInput` / `InferenceOutput` | `angelspec/inference/`、`angelspec/controller/` | 引擎类型在白名单（`angelspec/inference/factory.py:111`） | [WF-02](../business/wf-hidden-state-generation.md) |
| `DOM-03` | 质量评测 | 模拟 loss + 真实投机解码接受长度 | `EvalSetupState`、缓存指纹 | `angelspec/controller/eval.py` | 已配置 eval 数据集（`angelspec/controller/eval.py:384`） | [WF-03](../business/wf-online-eval.md) |
| `DOM-04` | 离线资产 | 隐藏态落盘、校验与复用 | `HiddenDataset` / `manifest.json` | `angelspec/data/offline.py` | recipe 与存储层一致（`angelspec/inference/online_dump.py:113`） | [WF-04](../business/wf-offline-distillation.md) |

`load_training_dataset`（`angelspec/data/dataset.py:535`）是语料进入业务域的唯一入口；`AsyncTrainingController`（`angelspec/controller/training_controller.py:272`）持有样本池与 train/eval 队列，是四域的数据枢纽；`Config`（`angelspec/config/train_config.py:678`）是四域共享的运行参数根。

## 3. 全量业务流程主索引（`WF-*`）

| 流程 ID | 流程名称 | 触发入口（命令 / 条件） | 串联组件与下游（按执行序） | 关键状态迁移 | 流程专页 |
|---|---|---|---|---|---|
| `WF-01` | 同步训练主循环 | CLI `train_entry`（`angelspec/train_entry.py:1350`） | 控制器 → Ray → 训练核心 → Mooncake → checkpoint | `queued → running → saving → published` | [wf-training-loop.md](../business/wf-training-loop.md) |
| `WF-02` | 后台隐藏态生成 | `setup_async_training_with_engines`（`angelspec/controller/setup.py:39`） | 控制器 → 推理引擎 → Mooncake → 训练队列 | `queued → dispatched → stored → enqueued` | [wf-hidden-state-generation.md](../business/wf-hidden-state-generation.md) |
| `WF-03` | 在线真实评测 + 模拟评测 | `training_loop` 周期步（`angelspec/controller/loop.py:346`） | 控制器 → EvalEngine / 服务子进程 → 指标 | `idle → serving → parsed` | [wf-online-eval.md](../business/wf-online-eval.md) |
| `WF-04` | 在线 dump 落盘 + 离线训练 | `offline_manifest_path`（`angelspec/train_entry.py:1144`） | OnlineDumpWriter → `HiddenDataset` → 训练循环 | `staging → finalized → verified` | [wf-offline-distillation.md](../business/wf-offline-distillation.md) |

## 4. 全局业务不变量（不可破坏的业务红线）

每条附源码强制校验位置：

1. **权限与资源归属不变量**：目标模型权重只在推理侧读取，训练侧经 `init_mooncake_store`（`angelspec/training/trainer.py:233`）取隐藏态，绝不加载教师梯度。
2. **读写一致性 / 发布门禁不变量**：训练结果集合必须唯一（`angelspec/train_entry.py:1300`），`_validate_train_results`（`angelspec/controller/loop.py:61`）核对 worker 数后才允许推进优化步。
3. **幂等与防重入不变量**：`mooncake_key` 缺失的输出直接丢弃（`angelspec/controller/inference_manager.py:946`）；断点续训由 `_resume_data_position`（`angelspec/controller/loop.py:127`）跳过已消费样本。
4. **敏感凭据安全不变量**：`_SECRET_ARGS`（`angelspec/utils/swanlab.py:43`）脱敏 `wandb_key` / `swanlab_key`；`HF_TOKEN` 只经白名单转发（`angelspec/utils/env.py:14`）。
5. **评测指纹不变量**：`named_eval_cache_key`（`angelspec/config/eval_config.py:50`）把 28 个配置字段纳入指纹，配置漂移必须使缓存失效。

## 5. 上下游扇出速查

四域共用的外部下游清单见 [上下游集成总览](../integrations/index.md)；字段级变形见 [参数组装与映射](../integrations/topology-and-mapping.md)；核心实体定义见 [领域模型总览](../business/domain-models/index.md)；术语对照见 [术语表](glossary.md)。
