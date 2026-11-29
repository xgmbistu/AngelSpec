---
kind: workflow
scope: WF-04
status: draft
origin: generated
source_paths: [angelspec/data/offline.py, angelspec/offline_entry.py, angelspec/inference/online_dump.py, angelspec/data/dataset.py, angelspec/controller/loop.py]
symbols: [HiddenDataset, HiddenWriter, main, finalize_online_dump, online_dump_status, dump_only_loop, load_training_dataset]
upstream: [business/index.md, contracts/api-reference.md]
downstream: [business/domain-models/inference-io.md, integrations/downstream/mooncake.md]
---

# WF-04 · 在线 dump 落盘与离线蒸馏训练

本流程覆盖两条互补路径：其一，训练期把推理隐藏态经 `OnlineDumpWriter` 落盘为可校验资产（`online_dump_enabled` / `online_dump_dump_only`）；其二，配置 `offline.manifest_path` 后完全跳过推理引擎，用 `HiddenDataset` 直接读磁盘资产做训练。`offline_entry` 提供资产检查、补全与导出命令，命令字典见 [入向接口参考](../contracts/api-reference.md)。

## 1. 符号级端到端执行调用树（End-to-End Symbolic Call Tree）

```text
Path A — 在线落盘：
Trigger: run_training (angelspec/train_entry.py:1137) with online_dump_enabled
  ├─ prepare_online_dump_assets (angelspec/train_entry.py:1181) -> recipe
  ├─ _run_dump_only (angelspec/train_entry.py:1100) 或 OnlineDumpWriter 常驻
  │    ├─ [写前校验] validate_sample (angelspec/data/offline.py:251) + tensor_digest (:56)
  │    ├─ [写] HiddenWriter.write (angelspec/data/offline.py:639) -> write_safetensors (:75)
  │    └─ [原子回执] atomic_json (angelspec/data/offline.py:134) + _check_receipt (:455)
  └─ [收尾] dump_only_loop (angelspec/controller/loop.py:857) / run_dump_only_loop (:910)

Path B — 离线训练：
Trigger: run_training (angelspec/train_entry.py:1144) -> run_offline_training
  └─ HiddenDataset.__init__ (angelspec/data/offline.py:328) -> load(record) (:493)
       └─ [legacy] _load_legacy (:474) / [native] 逐层命名张量 (:331 注释)
  -> load_training_dataset (angelspec/data/dataset.py:535) -> 训练循环

Path C — 资产运维 CLI：
  ├─ offline_entry inspect/verify -> HiddenDataset (angelspec/offline_entry.py:78) -> dataset.verify (:101)
  ├─ offline_entry status        -> online_dump_status (angelspec/offline_entry.py:72)
  ├─ offline_entry finalize      -> finalize_online_dump (angelspec/offline_entry.py:70)
  └─ offline_entry export-assets -> export_target_assets (angelspec/offline_entry.py:52)
```

## 2. 分阶段业务规则与分支判定表（Exact Code Rules & Thresholds）

| 阶段 | 负责函数（`路径:行号`） | 精确布尔条件 / 校验规则 / 阈值常量 | 命中分支行为 | 状态或数据副作用 |
|---|---|---|---|---|
| 格式判别 | `angelspec/data/offline.py:351` | `manifest_format in (FORMAT, LEGACY_FORMAT)` | `self.legacy = manifest_format != FORMAT`（`:360`），legacy 走拼接布局 | 决定张量命名解析 |
| 样本校验 | `angelspec/data/offline.py:251` | `validate_sample(tensors, seq_len, recipe, layer_ids, check_finite)` | `_all_finite`（`:223`）失败即拒收 | 不写半残样本 |
| legacy 回执 | `angelspec/data/offline.py:455` | `_check_receipt(record)` 比对 digest | 不一致抛错，禁止 finalize | 阻断资产发布 |
| 在线 dump 支持面 | `angelspec/inference/online_dump.py:172` | 仅 DFlash 家族与 MTP | 其他架构 `raise ValueError("Online dump supports the DFlash family and MTP only")` | 不启用 dump |
| 后端约束 | `angelspec/inference/online_dump.py:191` | 必须 `vllm` 或 `sgl` | 否则抛错 | 阻断装配 |
| 隐藏态开关 | `angelspec/inference/online_dump.py:193` | `inference.store_last_hidden_states=true` | 否则抛错 | 阻断装配 |
| 目录隔离 | `angelspec/inference/online_dump.py:206` | dump 输出与 frozen target 目录必须分离 | 否则抛错 | 阻断装配 |
| 词表裁剪 | `angelspec/inference/online_dump.py:201` | 不允许 draft vocabulary pruning | 否则抛错 | 阻断装配 |
| verify 参数 | `angelspec/offline_entry.py:108` | legacy DFly 数据集需 `--hidden-size` 与 `--context-layers` | 缺失 `parser.error`（`:109`） | 不输出 verified 字段 |

## 3. 资产状态机与合法迁移约束

```mermaid
stateDiagram-v2
    [*] --> staging: OnlineDumpWriter 接收结果
    staging --> written: HiddenWriter.write 落 safetensors
    written --> receipted: atomic_json 写回执
    receipted --> finalized: finalize_online_dump 校验完整
    finalized --> verified: offline_entry verify 通过
    verified --> [*]: HiddenDataset 供离线训练
    staging --> quarantined: 不完整 tensor/receipt 对
    written --> quarantined: digest 校验失败
    quarantined --> [*]: 人工清理后重建
```

- **不可违反的业务不变量**：`formatter`/`recipe` 的捕获层顺序必须与存储层一致（`angelspec/inference/online_dump.py:113`）；`LEGACY_FORMAT = "angelspec_hidden_v1"`（`angelspec/data/offline.py:20`）与 native v2 的逐层命名互不兼容，混读必然张量错位。

## 4. 幂等、并发互斥与异常补偿回滚表

| 边界 / 故障场景 | 源码检测条件（`路径:行号`） | 保护/回滚/降级动作 |
|---|---|---|
| 多 writer 并发写 | `angelspec/data/offline.py:30` `writer_lock` | 文件锁串行化 manifest 更新 |
| manifest 半写 | `angelspec/data/offline.py:134` `atomic_json` | 临时文件 + 原子替换 |
| 不完整样本 | `angelspec/data/offline.py:672` | `raise ValueError("Incomplete existing sample; quarantine it before retrying")` |
| 在线 dump writer 异常 | `angelspec/inference/online_dump.py:507` | `raise RuntimeError("Online dump writer failed")` 触发外层重启 |
| writer 已关闭仍写 | `angelspec/inference/online_dump.py:689` | `raise RuntimeError("Online dump writer is closed")` |
| 目标模型运行中变更 | `angelspec/inference/online_dump.py:293` | `raise ValueError("Target changed while preparing online dump assets")` |
| finalize 残留 | `angelspec/inference/online_dump.py:847` | 要求先 quarantine 不完整 tensor/receipt 对 |

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

1. 改资产格式：`angelspec/data/offline.py:20` 的 `FORMAT`/`LEGACY_FORMAT` → `:251` `validate_sample` → `:328` `HiddenDataset` 读取分支 → [数据管线组件](../architecture/data-pipeline.md) → 跑 `pytest tests/test_offline_assets.py`。
2. 改在线 dump 约束：`angelspec/inference/online_dump.py:172`、`:191`、`:193` → `angelspec/train_entry.py:1092` `_validate_and_configure_online_dump` → [配置字典](../contracts/configuration.md) 的 `online_dump_*` 表 → 跑 `pytest tests/test_online_dump.py`。
3. 改 CLI 子命令：`angelspec/offline_entry.py:9` 的 `add_subparsers` → 核对 `:31` `export-assets` 分支的必需配置键 → 更新 [入向接口参考](../contracts/api-reference.md) → 跑 `pytest tests/test_offline_features.py`。
4. 改离线训练入口：`angelspec/train_entry.py:1144` 分流条件 → [WF-01 训练主循环](wf-training-loop.md) 的 `dataset_size` 前置校验 → 跑 `pytest tests/test_offline_packing.py`。
