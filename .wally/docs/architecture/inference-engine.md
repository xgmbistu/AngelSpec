---
kind: component
scope: inference-engine
status: draft
origin: generated
source_paths: [angelspec/inference/factory.py, angelspec/inference/engine/base.py, angelspec/inference/engine/vllm_engine.py, angelspec/inference/engine/sgl_engine.py, angelspec/inference/engine/vllm_runtime_patch.py, angelspec/inference/engine/mooncake_hidden_states_connector.py]
symbols: [prepare_inference_engines, InferenceEngine, VllmEngine, SglEngine, apply_all, MooncakeHiddenStatesConnector]
upstream: [architecture/index.md, overview/callchain-panorama.md]
downstream: [integrations/downstream/vllm.md, integrations/downstream/mooncake.md]
---

# 推理引擎组件（RPC Actor 服务层）

本组件是「隐藏态生产侧」：三类 Ray Actor（HF / SGLang / vLLM）按统一抽象 `InferenceEngine.generate` 接收提示与掩码，产出目标模型隐藏态写入 Mooncake，仅回传 `mooncake_key` 与张量元数据；它是 [核心训练引擎](training-core-engine.md) 的唯一上游数据源，拓扑见 [主干调用链全景](../overview/callchain-panorama.md)。

## 1. 引擎多态与工厂分派

```text
prepare_inference_engines (angelspec/inference/factory.py:98)
  ├─ [guard] engine_type in ("hf","sgl","vllm") (angelspec/inference/factory.py:111) -> 否则 raise ValueError
  ├─ [hf]    _prepare_hf_engines (angelspec/inference/factory.py:246)
  ├─ [sgl]   _prepare_sgl_engines (angelspec/inference/factory.py:284)
  └─ [vllm]  _prepare_vllm_engines (angelspec/inference/factory.py:550)
       └─ [dp>1] _prepare_vllm_dp_engines (angelspec/inference/factory.py:435)
  → _create_and_init_actors (angelspec/inference/factory.py:761) -> _wait_for_init (angelspec/inference/factory.py:827)
```

| 分组 | 工厂函数（`路径:行号`） | 引擎类 | 角色 PG | 备注 |
|---|---|---|---|---|
| 训练数据生成 | `angelspec/inference/factory.py:98` | `HFEngine` / `SglEngine` / `VllmEngine` | `inference` | 主链路，返回 `mooncake_key` |
| 在线评测 | `angelspec/inference/factory.py:130` | `EvalEngine` | `eval` | 真实投机解码 + 接受长度指标 |
| OPD 打分 | `angelspec/inference/factory.py:180` | TP 解码器 / packed-tree 编码器 | `score` | 由 `dflash_opd_backend` 选择 |

所有引擎继承 `angelspec/inference/engine/base.py:30` 的 `InferenceEngine` 抽象，且须同时继承 `RayActor`（`angelspec/inference/engine/base.py:33` 注释约定）；`generate`、`init`、`health_check`、`shutdown`、`get_status` 五个抽象方法分别锚定在 `angelspec/inference/engine/base.py:48`、`:38`、`:83`、`:87`、`:91`。

## 2. 请求处理契约（Inbound RPC Call Tree）

```text
AsyncInferenceManager._dispatch_batch -> engine.generate.remote(**kwargs)
  ├─ [入参字典] _prepare_engine_inputs (angelspec/controller/inference_manager.py:804)
  │    keys: data_ids, input_ids_ref, packed_loss_mask_list, formatted_prompts,
  │          return_last_hidden_states, return_logits, multimodal_inputs
  ├─ [执行] VllmEngine.generate (angelspec/inference/engine/vllm_engine.py:775)
  │    └─ output.kv_transfer_params -> mooncake_key (angelspec/inference/engine/vllm_engine.py:953)
  └─ [返回] result dict (angelspec/inference/engine/vllm_engine.py:957)
       keys: mooncake_key, tensor_shapes, tensor_dtypes, data_id, seq_len, metadata(可选)
```

| 契约维度 | 精确实现规则 | 源码锚点（`路径:行号`） |
|---|---|---|
| 抽象入参 | `data_id`、`input_ids_ref`、`packed_loss_mask_list`、`formatted_prompts`、`return_last_hidden_states`、`return_logits`、`multimodal_inputs` | `angelspec/inference/engine/base.py:48` |
| 真实组装键 | `data_ids`（复数）、`input_ids_ref`（`ray.put` 或 None）、`return_logits = not return_hidden_states` | `angelspec/controller/inference_manager.py:822` |
| 返回解包 | 缺 `mooncake_key` 的输出被 `_parse_engine_output` 判为无效并跳过 | `angelspec/controller/inference_manager.py:944` |
| 元数据透传 | `tensor_shapes` / `tensor_dtypes` / `metadata` 合并进 `InferenceOutput` | `angelspec/controller/inference_manager.py:957` |
| 健康检查 | `health_check(timeout=5.0)` 与 `get_status()` 供 EnginePool 隔离判定 | `angelspec/inference/engine/vllm_engine.py:1231`、`:1256` |

## 3. vLLM 运行时装配与 KV 连接器

`VllmEngine.init`（`angelspec/inference/engine/vllm_engine.py:216`）向 `LLM` 注入两组关键字典：`angelspec/inference/engine/vllm_engine.py:521` 的 `speculative_config`（`method="extract_hidden_states"`、`num_speculative_tokens=1`、`eagle_aux_hidden_state_layer_ids`）与 `angelspec/inference/engine/vllm_engine.py:532` 的 `kv_transfer_config`（`kv_connector="MooncakeHiddenStatesConnector"`、`kv_role="kv_producer"`、`kv_buffer_device="cuda"`）。连接器实现位于 `angelspec/inference/engine/mooncake_hidden_states_connector.py:153`，其元数据 `MooncakeConnectorMetadata.add_request`（`:138`）登记 `req_id`、`token_ids`、`block_ids`，保存时经 `_sanitize_mooncake_key`（`:66`）生成检索键（`:439`）。vLLM 进程侧补丁总入口为 `angelspec/inference/engine/vllm_runtime_patch.py:1823` 的 `apply_all`，由 `pyproject.toml:41` 的 `vllm.general_plugins` 机制触发。

## 4. 关键源码文件与符号表

| 源码文件 | 核心符号（`行号`） | 职责边界 |
|---|---|---|
| `angelspec/inference/engine/sgl_engine.py` | `generate` 返回字典（`:490`）、`_get_tensor_shapes`（`:547`）、`_get_tensor_dtypes`（`:580`） | SGLang 路径下张量形状/类型契约，隐藏态按 `num_aux_layers * hidden_size` 拼接 |
| `angelspec/inference/engine/vllm_engine.py` | `init`（`:216`）、`generate`（`:775`）、`get_status`（`:1256`） | vLLM 装配、DP/PP 后端选择、kv_transfer_params 解包 |
| `angelspec/inference/engine/mooncake_hidden_states_connector.py` | `MooncakeHiddenStatesConnector`（`:153`）、`build_connector_meta`（`:503`） | 把提取到的隐藏态直接 put 到 Mooncake |
| `angelspec/inference/factory.py` | `_vllm_config_env_vars`（`:60`）、`_vllm_port`（`:84`）、`_wait_for_init`（`:827`） | 端口分配、环境变量注入、初始化并发等待 |

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

1. 新增或修改 `generate` 入参：改 `angelspec/inference/engine/base.py:48` 抽象签名 → 同步三个引擎实现 → 更新 `angelspec/controller/inference_manager.py:822` 组装字典与 `:944` 解包逻辑。
2. 改 vLLM `speculative_config` / `kv_transfer_config` 键：`angelspec/inference/engine/vllm_engine.py:521` 与 `:532` → 核对 `angelspec/inference/engine/mooncake_hidden_states_connector.py:153` 的构造参数 → 更新 [vLLM 下游契约](../integrations/downstream/vllm.md)。
3. 改返回张量元数据：`angelspec/inference/engine/sgl_engine.py:490` → `angelspec/controller/inference_manager.py:957` → [Mooncake 下游契约](../integrations/downstream/mooncake.md) 的 shapes/dtypes 表 → 跑 `pytest tests/test_inference_manager_ft.py`。
4. 新增引擎类型：`angelspec/inference/factory.py:111` 白名单 → 新增 `_prepare_*_engines` → `angelspec/config/inference_config.py:139` 默认值说明 → 补 `tests/test_config_backend.py`。
