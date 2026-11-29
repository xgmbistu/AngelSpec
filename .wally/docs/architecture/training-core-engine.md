---
kind: component
scope: training-core-engine
status: draft
origin: generated
source_paths: [angelspec/models/draft/auto.py, angelspec/training/trainer.py, angelspec/models/ops/loss.py, angelspec/models/draft/path_selector.py, angelspec/__init__.py, angelspec/training/trainer_actor.py]
symbols: [AutoDraftModel, AutoDraftModelConfig, Trainer, PathSelector, mtp_loss_from_hs, train_from_queue]
upstream: [architecture/index.md, overview/system-architecture.md]
downstream: [architecture/data-pipeline.md, integrations/downstream/mooncake.md]
---

# 训练与草稿模型核心引擎（Core Engine）

本组件是 AngelSpec 的计算核心：以目标模型冻结隐藏态为监督信号，用 FSDP2/HSDP 分布式优化 7 种草稿架构；输入输出为「Mooncake 张量键 → 逐 token 损失 → 权重更新」，在线训练与推理产出严格解耦，详见 [系统技术架构](../overview/system-architecture.md) 与 [组件总表](index.md)。

## 1. 引擎核心不变量（Hard Invariants）

1. **架构注册闭合不变量**：任何草稿模型必须经 `angelspec/models/draft/auto.py:41` 的 `_model_mapping` 与 `angelspec/models/draft/auto.py:110` 的 `_config_mapping` 双重登记；`from_dict` 在 `angelspec/models/draft/auto.py:142` 对未知 `architectures` 直接抛 `ValueError`，禁止绕过注册表直接 `import` 具体模型类。
2. **教师权重冻结不变量**：目标模型仅由推理引擎读取，训练侧 `Trainer` 通过 `angelspec/training/trainer.py:233` 的 `init_mooncake_store` 取隐藏态而非加载教师梯度；权重同步方向由 `angelspec/controller/loop.py:76` 的 `_maybe_sync_draft_weights` 单向推向推理侧。
3. **优化步计数不变量**：`angelspec/training/trainer.py:617` 的 `train_from_queue` 按 `draft_accumulation_steps` 累计微批次后仅做一次优化步，`completed_steps` 与 `lr_total_steps` 口径一致（`angelspec/controller/loop.py:298`）。
4. **损失分块内存不变量**：长序列损失按 `angelspec/models/ops/loss.py:28` 的 `mtp_loss_chunk_rows` 分块，避免一次性物化全词表 logits；分块行数由环境变量控制，见 [配置字典](../contracts/configuration.md)。

## 2. 核心类型层次与职责表

```mermaid
classDiagram
    class AutoDraftModel {
        +from_config(config)
        +from_pretrained(path)
    }
    class Trainer {
        +train_from_queue(step, num_batches)
        +save_model(step)
        +load_checkpoint()
    }
    class DraftMooncakeStore {
        +get(key, shapes, dtypes)
    }
    class PathSelector {
        +forward(predecessor, hidden, candidate)
    }
    AutoDraftModel --> Trainer : builds draft
    Trainer --> DraftMooncakeStore : reads hidden states
    Trainer --> PathSelector : scores top-k candidates
```

| 核心符号（类 / 函数） | 源码锚点（`路径:行号`） | 持有的关键状态 | 职责与生命周期 |
|---|---|---|---|
| `AutoDraftModel` | `angelspec/models/draft/auto.py:40` | `_model_mapping` 7 项类映射 | 按 `type(config)` 分派草稿模型类；DFlare 由 `fusion_type`/`model_arch` 二次重定向（`:59`） |
| `AutoDraftModelConfig` | `angelspec/models/draft/auto.py:104` | `_config_mapping`、`_legacy_file_aliases` | 从 JSON 生成配置对象；`from_file` 在 `angelspec/models/draft/auto.py:158` 支持打包配置回退 |
| `Trainer`（ABC） | `angelspec/training/trainer.py:101` | 设备网格、优化器、Mooncake 客户端 | 抽象训练生命周期；`_train_step` 在 `angelspec/training/trainer.py:1135` 由各架构子类实现 |
| `PathSelector` | `angelspec/models/draft/path_selector.py:60` | 前驱/后继码本、`hidden_projection` | 对 unary top-k 候选做双线性重排；`rank>=1`、`top_k>=2` 硬校验在 `:74` 与 `:78` |
| `mtp_loss_from_hs` | `angelspec/models/ops/loss.py:302` | 分块 logits、教师分布 | CE / top-k KL / LK / TV 可组合目标主入口 |

## 3. 核心处理管线与关键阈值（Pipeline & Thresholds）

```text
train_from_queue (angelspec/training/trainer.py:617)
  ├─ [Stage 1: 取数] _iter_batches_from_queue (angelspec/training/trainer.py:941) -> Queue 内 mooncake_key 列表
  ├─ [Stage 2: 解包] DraftMooncakeStore.get (angelspec/transfer/mooncake/eagle_store.py:565) -> Eagle3TargetOutput
  │    └─ 缺键 -> _check_mooncake_batch (angelspec/training/trainer.py:909) 抛 MooncakeSampleUnavailable
  ├─ [Stage 3: 前向+损失] _train_step (angelspec/training/trainer.py:1135) -> mtp_loss_from_hs (angelspec/models/ops/loss.py:302)
  │    └─ [内存闸门] mtp_loss_chunk_rows (angelspec/models/ops/loss.py:28) 按行切块
  ├─ [Stage 4: USP 梯度] _usp_manual_grad_allreduce (angelspec/training/trainer.py:961) -> 跨分片归约
  └─ [Stage 5: 提交] _after_optimizer_step (angelspec/training/trainer.py:1163) + save_model (angelspec/training/trainer.py:1015)
```

| 关键常量 / 算法阈值 | 代码值 | 源码位置 | 业务/性能作用（修改影响） |
|---|---|---|---|
| 草稿架构数 | `7` | `angelspec/models/draft/auto.py:41` | 7 类映射任一缺失即无法加载对应 checkpoint |
| PathSelector `top_k` 下限 | `2` | `angelspec/models/draft/path_selector.py:78` | 1-way 重排的 K 路 CE 恒为 0，训练无信号 |
| `num_aux_layers` 默认 | `3` | `angelspec/config/mooncake_config.py:70` | DFlash 捕获 5 层、DFlare 9 层，默认值会低估接收缓冲 |
| 分布式环境注入 | `MASTER_ADDR/MASTER_PORT/WORLD_SIZE/RANK` | `angelspec/training/trainer_actor.py:50` | 进程组初始化前置，缺失则 FSDP 无法建组 |

## 4. 公共 SDK 导出面

`angelspec/__init__.py:23` 起集中导出 `Eagle3Model`、`DFlashModel`、`DFly2Config`、`MTPDraftModel` 等，`angelspec/__init__.py:37` 的 `__all__` 共 16 个符号；`AutoEagle3DraftModel` 是 `AutoDraftModel` 的历史别名（`angelspec/models/draft/auto.py:101`），新增架构必须同步该导出清单，否则 `from angelspec import ...` 失败。完整导出表见 [入向接口参考](../contracts/api-reference.md)。

## 5. 共变耦合与扩展清单（Agent Co-Change Playbook）

- **新增草稿架构**：登记 `angelspec/models/draft/auto.py:41` 模型映射 → `angelspec/models/draft/auto.py:110` 配置映射 → `angelspec/__init__.py:37` 导出清单 → 在 `angelspec/config/` 增对应 `*draft_config.json` → 补 `angelspec/training/` 对应 Trainer 子类 → 跑 `pytest tests/test_draft_model_config.py`。
- **修改损失目标**：改 `angelspec/models/ops/loss.py:302` 或 `:512` → 核对 `angelspec/training/trainer.py:1135` 调用签名 → 同步分块阈值 `angelspec/models/ops/loss.py:28` 与 [配置字典](../contracts/configuration.md) 的环境变量说明 → 跑 `pytest tests/test_mtp_loss_memory.py`。
- **修改取数契约**：`angelspec/training/trainer.py:941` 的批次迭代依赖 [Mooncake 下游契约](../integrations/downstream/mooncake.md) 的键后缀与 shapes/dtypes；键名变更必须同时更新 `angelspec/transfer/mooncake/eagle_store.py:411` 与推理引擎返回字典。
