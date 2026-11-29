---
kind: mapping
scope: inbound-to-outbound-mapping
status: draft
origin: generated
source_paths: [angelspec/controller/inference_manager.py, angelspec/controller/training_controller.py, angelspec/inference/engine/sgl_engine.py, angelspec/transfer/mooncake/eagle_store.py, angelspec/config/train_config.py]
symbols: [_prepare_engine_inputs, _parse_engine_output, push_inference_results, try_dispatch_batch, get_prompts, put, get, config_to_flat_args]
upstream: [contracts/api-reference.md, integrations/index.md]
downstream: [integrations/downstream/mooncake.md, integrations/downstream/vllm.md, integrations/downstream/sglang.md]
---

# 上下游参数组装与字段映射矩阵

本页专供「上游加字段透传/转换给推理引擎，或引擎返回字段回填给训练侧」需求：精确追踪字段在入向 `InferenceInput`、中间 `_prepare_engine_inputs` 组装字典、引擎 `generate` 返回字典与 Mooncake 物理键之间的变形规则。总拓扑见 [上下游集成总览](index.md)，入向端点见 [入向接口参考](../contracts/api-reference.md)。

## 1. 上游入口 → 下游扇出编排顺序表（Fan-Out Sequence）

| 上游入口 | 主编排函数（`路径:行号`） | 按序调用的下游封装方法链 | 短路 / 聚合规则 |
|---|---|---|---|
| `controller.get_prompts(n)` | `angelspec/controller/training_controller.py:668` | `1. _prepare_engine_inputs` → `2. engine.generate.remote` → `3. _parse_engine_output` → `4. push_inference_results` | 缺 `mooncake_key` 的输出被丢弃并计数 |
| `controller.get_eval_prompts(n)` | `angelspec/controller/training_controller.py:683` | 同上，但走 eval 引擎与 eval 队列 | `EVAL_DATA_ID_PREFIX` 前缀区分样本 |
| `try_dispatch_batch` | `angelspec/controller/training_controller.py:942` | `_partition_results` → `_dispatch_to_queues` → train_group 消费 | 队列按 DP 世界分片，不足一批则不派发 |
| packing 分派 | `angelspec/controller/training_controller.py:1033` | `pack_into_rows` → `_try_dispatch_packed` | `should_wait_for_packing_fill`（`:121`）未满足则等待 |
| 在线 dump 分流 | `angelspec/controller/training_controller.py:1006` | `drain_to_online_dump` → `OnlineDumpWriter` | 与训练队列互斥，由 `online_dump_enabled` 控制 |

## 2. 核心场景入向 → 出向字段级映射矩阵（Field-Level Mapping）

### 场景：单批推理样本生成

#### A. 上游入参字段 → 引擎请求字典键映射

| 上游入参字段路径（类型） | 转换/校验/默认值注入逻辑 | 目标下游与封装方法 | 下游请求字典精确 Key 路径（类型） | 组装源码锚点（`路径:行号`） |
|---|---|---|---|---|
| `InferenceInput.data_id` | 逐条收集成列表 | `engine.generate` | `data_ids` (`list[str]`) | `angelspec/controller/inference_manager.py:807`、`:823` |
| `InferenceInput.input_ids` | `ray.put([...])` 得 `ObjectRef`；`defer_tokenization=True` 时置 `None` | `engine.generate` | `input_ids_ref` (`ObjectRef` / `None`) | `angelspec/controller/inference_manager.py:819`、`:824` |
| `InferenceInput.packed_loss_mask` | 逐条收集；延迟分词时置 `None` | `engine.generate` | `packed_loss_mask_list` (`list[str]` / `None`) | `angelspec/controller/inference_manager.py:806`、`:825` |
| `InferenceInput.formatted_prompt` | 延迟分词时断言全部非空 | `engine.generate` | `formatted_prompts` (`list[str]` / `None`) | `angelspec/controller/inference_manager.py:814`、`:826` |
| `return_hidden_states`（manager 配置） | 布尔互斥取反 | `engine.generate` | `return_last_hidden_states` / `return_logits`（`bool`） | `angelspec/controller/inference_manager.py:827`、`:828` |
| `InferenceInput.multimodal_inputs` | `any(m is not None)` 判定，全空则置 `None` | `engine.generate` | `multimodal_inputs` (`list[dict]` / `None`) | `angelspec/controller/inference_manager.py:808`、`:829` |
| *(扁平配置隐式注入)* | `config_to_flat_args` 把 `inference.sglang.tp_size` 压成 `sglang_tp_size` | `SglEngine.init` | `engine_kwargs["tp_size"]` (`int`) | `angelspec/config/train_config.py:970`、`angelspec/inference/engine/sgl_engine.py:269` |

#### B. 引擎返回字典 → 本仓对象 / Mooncake 键回填映射

| 下游返回键路径（类型） | 判空 / 兜底 / 格式转换逻辑 | 回填目标字段路径（类型） | 解包源码锚点（`路径:行号`） |
|---|---|---|---|
| `output["mooncake_key"]` (`str`) | 必填，缺失返回 `None` 丢弃样本 | `InferenceOutput.mooncake_key` | `angelspec/controller/inference_manager.py:946`、`:959` |
| `output["tensor_shapes"]` (`dict`) | `get(..., {})` 空字典兜底 | `InferenceOutput.tensor_shapes` | `angelspec/controller/inference_manager.py:960` |
| `output["tensor_dtypes"]` (`dict`) | `get(..., {})` 空字典兜底 | `InferenceOutput.tensor_dtypes` | `angelspec/controller/inference_manager.py:961` |
| `output["packed_loss_mask"]` | 缺省回填 `entry.packed_loss_mask` | `InferenceOutput.packed_loss_mask` | `angelspec/controller/inference_manager.py:962` |
| `output["metadata"]` (`dict`) | 与 `entry.metadata` 合并，后者优先被覆盖 | `InferenceOutput.metadata` | `angelspec/controller/inference_manager.py:954`、`:955` |
| `shapes["hidden_states"]` (`tuple`) | 追加 `{key}_hs` 物理键 | `DraftMooncakeStore.get` 键列表 | `angelspec/transfer/mooncake/eagle_store.py:592`、`:593` |
| `shapes["input_ids"]` (`tuple`) | 固定 `{key}_ids` 且强制 `torch.int64` | `DraftMooncakeStore.get` 首键 | `angelspec/transfer/mooncake/eagle_store.py:587`、`:589` |
| `Eagle3TargetOutput` | `tensor_map` 按名回填，缺字段为 `None` | 训练批次张量 | `angelspec/transfer/mooncake/eagle_store.py:631` |

## 3. 通用字典拼装模式与共变修改清单（Co-Change Checklist）

- **`_prepare_engine_inputs` 统一构造器**（`angelspec/controller/inference_manager.py:804`）：固定产出 7 个键的字典，`defer_tokenization` 分支会同时把 `input_ids_ref` 与 `packed_loss_mask_list` 置 `None`，改字段必须两分支同改。
- **元数据透传器**（`angelspec/controller/inference_manager.py:944`）：`_parse_engine_output` 是引擎返回字典的唯一消费者，`mooncake_key` 是其硬性准入条件。
- **队列分发器**（`angelspec/controller/training_controller.py:1226` / `:1233`）：`_partition_results` 按 DP 世界切分后由 `_dispatch_to_queues` 写入 Ray `Queue`。
- **配置扁平器**（`angelspec/config/train_config.py:957`）：`_PREFIXED_SECTIONS`（`:946`）决定下游读取的扁平键名，YAML 新增子节必须同步该表。

## 4. 新增透传字段标准改动链（Agent Checklist）

1. 入向结构新增字段：`InferenceInput` 定义与 `angelspec/controller/training_controller.py:668` 的 `get_prompts` 构造。
2. 中间转换：`angelspec/controller/inference_manager.py:822` 组装字典新增键并写默认值分支。
3. 引擎侧接收：三个 `generate` 实现（`angelspec/inference/engine/base.py:48` 抽象 + SGLang/vLLM/HF）同步签名。
4. 出向字典：若字段落 Mooncake，改 `angelspec/transfer/mooncake/eagle_store.py:411` 键拼装与 `:428` shapes/dtypes，并更新 [Mooncake 下游契约](downstream/mooncake.md)。
5. 回填与回归：`angelspec/controller/inference_manager.py:957` 序列化 → 更新下游 Mock 夹具 → 跑 `pytest tests/test_inference_dispatch_overlap.py`。
