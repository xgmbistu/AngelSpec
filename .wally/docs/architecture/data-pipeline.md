---
kind: component
scope: data-pipeline
status: draft
origin: generated
source_paths: [angelspec/data/dataset.py, angelspec/data/parse.py, angelspec/data/template.py, angelspec/data/offline.py, angelspec/data/preprocessing.py, angelspec/data/megatron_bin.py]
symbols: [load_training_dataset, load_conversation_dataset, Parser, GeneralParser, ChatTemplate, TEMPLATE_REGISTRY, HiddenDataset, HiddenWriter]
upstream: [architecture/controller-orchestrator.md, business/wf-offline-distillation.md]
downstream: [integrations/downstream/huggingface.md, integrations/downstream/mooncake.md]
---

# 数据管线与离线资产组件（Data & Adapter）

本组件负责把原始对话语料变成训练可消费的 `input_ids` / `loss_mask` / `packed_loss_mask`，并把在线 dump 的隐藏态持久化为可校验的 safetensors 资产；顶部由 [控制器编排](controller-orchestrator.md) 调用，底部对接 [HuggingFace 下游](../integrations/downstream/huggingface.md) 与 [Mooncake 张量底座](../integrations/downstream/mooncake.md)。

## 1. 本地持久化契约（离线资产格式）

| 磁盘文件路径模式 | 权威读写函数（`路径:行号`） | 事务、锁与安全约束 |
|---|---|---|
| `manifest.json` + `records` 清单 | `HiddenDataset.__init__`（`angelspec/data/offline.py:328`）、`read_json`（`:115`） | `writer_lock`（`angelspec/data/offline.py:30`）跨进程文件锁；`atomic_json`（`:134`）原子替换防半写 |
| 单样本 safetensors | `HiddenWriter.write`（`angelspec/data/offline.py:639`）、`write_safetensors`（`:75`） | `_check_receipt`（`angelspec/data/offline.py:455`）校验回执；`validate_sample`（`:251`）检查有限值与形状 |
| legacy v1 拼接布局 | `LEGACY_FORMAT` / `LEGACY_KEYS`（`angelspec/data/offline.py:20`）、`_load_legacy`（`:474`） | `verify_native_file`（`:278`）区分 v2 逐层命名与 legacy 拼接，混读会张量错位 |
| Megatron bin 语料 | `angelspec/data/megatron_bin.py:101` 读取 `doc_count` | 二进制头按 `struct.unpack` 定长解析，doc_count 当前未参与逻辑 |

`HiddenDataset.verify`（`angelspec/data/offline.py:545`）对 native 文件按 tensor digest 逐文件扫描；legacy 与导入 dump 始终全量核验，禁止把未验证资产直接喂入 [离线蒸馏流程](../business/wf-offline-distillation.md)。

## 2. 数据解析与模板注册

| 模板 / 解析器 | 源码锚点（`路径:行号`） | 职责边界 |
|---|---|---|
| `ChatTemplate`（Pydantic 模型） | `angelspec/data/template.py:26` | 持有 `assistant_header`、`user_header`、`system_prompt`、`end_of_turn_token`、`image_layout` 等字段 |
| `TemplateRegistry` / `TEMPLATE_REGISTRY` | `angelspec/data/template.py:43`、`:60` | 全局模板注册表，`register` 在 `angelspec/data/template.py:47` 拒绝重复注册 |
| `llama3` 内置模板 | `angelspec/data/template.py:62` | 默认 `dataset.chat_template`（`configs/default.yaml:10`） |
| `Parser`（ABC） | `angelspec/data/parse.py:75` | 定义 `parse` 契约与 tokenizer 绑定 |
| `GeneralParser` | `angelspec/data/parse.py:167` | 通用 chat template 渲染；无模板时回退手工拼接（`:227`） |
| `Hy3ThinkParser` / `Hy4ThinkParser` / `Glm53Parser` / `Dsv41Parser` | `angelspec/data/parse.py:284`、`:304`、`:317`、`:354` | 按目标模型族覆盖 `_apply_chat_template` |

`angelspec/data/parse.py:366` 按 `reasoning_effort == "no_think"` 注入关闭思考的模板参数；`angelspec/data/preprocessing.py:77` 把 `reasoning_content` 从消息中剥离，避免非思考训练把推理文本计入 loss。解析器族新增时必须同步 `angelspec/data/template.py:60` 的注册表条目。

## 3. 通用外部传输底座（Transport Base）与边界切分

`angelspec/transfer/mooncake/store.py:38` 的 `MooncakeHiddenStateStore` 是纯传输底座：只负责 `setup`（`:61`）、缓冲注册（`:256`）、`exists`（`:275`）与 `close`（`:332`），不组装任何业务张量字典。**真正发往 Mooncake 的请求字典键、返回 shapes/dtypes 解包字段一律在 [Mooncake 下游契约](../integrations/downstream/mooncake.md) 独立展开**，本页不代替其契约；HuggingFace 模型/数据集加载的入向参数见 [HuggingFace 下游契约](../integrations/downstream/huggingface.md)。

| 底座函数 | 默认行为 | 源码锚点 |
|---|---|---|
| `MooncakeHiddenStateStore.setup` | 连接 master/metadata、注册 RDMA 缓冲、 unset HTTP 代理 | `angelspec/transfer/mooncake/store.py:61`、`:103` |
| `_verify_force_delete` | 版本门禁，要求 `batch_remove(force=True)` | `angelspec/transfer/mooncake/store.py:283` |
| `exists` | 元数据级 `is_exist`，不下载数据 | `angelspec/transfer/mooncake/store.py:275` |

## 4. 数据集构造与精确丢弃规则

```text
load_training_dataset (angelspec/data/dataset.py:535)
  ├─ _iter_raw_samples (angelspec/data/dataset.py:320) -> 逐条原始对话
  ├─ _tokenize_single / _format_single (angelspec/data/dataset.py:160 / :268) -> 分词或延迟格式化
  ├─ _build_entry (angelspec/data/dataset.py:292) -> {data_id, input_ids, loss_mask, packed_loss_mask, metadata}
  └─ [过滤] drop_overlength / min_seq_length / 空 loss mask -> 记入 reasons (angelspec/data/dataset.py:519)
```

`load_conversation_dataset`（`angelspec/data/dataset.py:348`）是流式/物化两条分支的公共入口；`_load_materialized`（`:561`）与 `_load_streaming`（`:611`）按 `defer_tokenization` 分流。被丢弃样本的原因字面量集中在 `angelspec/data/dataset.py:519`，Agent 调大 `min_seq_length` 前必须先读该处，避免把合法样本静默剔除。

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

1. 新增 chat template：`angelspec/data/template.py:60` 注册 → 核对 `angelspec/data/parse.py:167` 渲染分支 → 更新 `configs/default.yaml:10` 默认值说明 → 跑 `pytest tests/test_vl_prompt_layout.py`。
2. 改 `_build_entry` 字段：`angelspec/data/dataset.py:292` → `angelspec/controller/inference_manager.py:822` 的 `packed_loss_mask_list` 透传 → [入向接口参考](../contracts/api-reference.md) → 跑 `pytest tests/test_offline_features.py`。
3. 改离线资产格式：`angelspec/data/offline.py:20` 的 `FORMAT`/`LEGACY_FORMAT` 常量 → `:251` 校验函数 → [离线蒸馏流程](../business/wf-offline-distillation.md) 的 manifest 说明 → 跑 `pytest tests/test_offline_assets.py`。
4. 改传输底座：`angelspec/transfer/mooncake/store.py:61` → 同步 [Mooncake 下游契约](../integrations/downstream/mooncake.md) 的连接参数表与 `angelspec/config/mooncake_config.py:30`。
