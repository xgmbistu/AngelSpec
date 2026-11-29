---
kind: downstream-contract
scope: vllm
status: draft
origin: generated
source_paths: [angelspec/inference/engine/vllm_engine.py, angelspec/inference/factory.py, angelspec/inference/engine/vllm_runtime_patch.py, angelspec/config/inference_config.py, pyproject.toml]
symbols: [VllmEngine, VllmConfig, apply_all, _prepare_vllm_engines, _vllm_config_env_vars]
upstream: [integrations/index.md, integrations/topology-and-mapping.md]
downstream: [integrations/downstream/mooncake.md]
---

# 下游出向接口契约：vLLM 推理引擎

vLLM（要求 `>=0.18.0`）是本仓 `inference_engine_type="vllm"` 时的推理后端：AngelSpec 以 `extract_hidden_states` 投机方法 + 自定义 KV Connector 装配一个 `LLM` 实例，让 vLLM 在 prefill 时把目标隐藏态写入 Mooncake。本仓封装为 `VllmEngine`（Ray Actor），插件入口由 `pyproject.toml:41` 注册；拓扑见 [上下游集成总览](../index.md)，出向字典与 Mooncake 的衔接见 [Mooncake 下游契约](mooncake.md)。

## 1. 封装定位与连接契约

| 契约项 | 精确值 / 规则 | 源码锚点（`路径:行号`） |
|---|---|---|
| 本仓业务封装文件 | `VllmEngine.init` / `VllmEngine.generate` | `angelspec/inference/engine/vllm_engine.py:216`、`:775` |
| 底层外部 SDK | `vllm.LLM`，通过 `vllm.general_plugins` 注入补丁 | `pyproject.toml:41`、`:52` |
| 插件总入口 | `apply_all(archs=None)` 在**每个** vLLM 进程运行 | `angelspec/inference/engine/vllm_runtime_patch.py:1823` |
| 配置载体 | `VllmConfig`（`tp_size=8`、`block_size=64`、`disable_custom_all_reduce=True`） | `angelspec/config/inference_config.py:72`、`:85`、`:108`、`:103` |
| 透传口袋 | `extra_args` 原样转发给 `LLM`，`env_vars` 注入 worker 环境 | `angelspec/config/inference_config.py:127`、`:128` |
| 公共成功判定 | `output.kv_transfer_params` 非空才认为该请求已存隐藏态 | `angelspec/inference/engine/vllm_engine.py:945` |
| 插件补丁清单 | 24 个 `apply_*` 函数按序执行后按 `_EAGLE3_TARGETS` 注入 mixin | `angelspec/inference/engine/vllm_runtime_patch.py:1834`、`:1858` |

## 2. 本仓上游调用方反查表（Who Calls This Wrapper）

| 本仓封装方法 | 上游调用模块与函数 | 所属业务流 | 调用点锚点（`路径:行号`） |
|---|---|---|---|
| `init` | `_prepare_vllm_engines` → `_create_and_init_actors` | [隐藏态生成流程](../../business/wf-hidden-state-generation.md) | `angelspec/inference/factory.py:550`、`:761` |
| `generate` | `AsyncInferenceManager._dispatch_batch` | [训练主循环](../../business/wf-training-loop.md) | `angelspec/controller/inference_manager.py:856` |
| `health_check` / `get_status` | `EnginePool` 隔离与巡检 | 通用 | `angelspec/inference/engine/vllm_engine.py:1231`、`:1256` |
| `apply_all` | vLLM 插件加载器（仓外黑盒） | 进程启动 | `pyproject.toml:42` |

## 3. 封装方法总清单

| 序号 | 封装函数签名 | 下游目标 | 读写类型 | 备注 | 定义锚点（`路径:行号`） |
|---|---|---|---|---|---|
| 1 | `init(mooncake_config=None)` | `vllm.LLM(**kwargs)` | 初始化 | 装配 `speculative_config` 与 `kv_transfer_config` | `angelspec/inference/engine/vllm_engine.py:216` |
| 2 | `generate(data_id, input_ids_ref, ...)` | `LLM.generate` | 读 + 出向写 | 返回 `mooncake_key` 字典 | `angelspec/inference/engine/vllm_engine.py:775` |
| 3 | `health_check(timeout=5.0)` | 进程存活探针 | 读 | 供 `EnginePool.quarantine` | `angelspec/inference/engine/vllm_engine.py:1231` |
| 4 | `get_status()` | 状态快照 | 读 | 暴露 rank / DP 信息 | `angelspec/inference/engine/vllm_engine.py:1256` |
| 5 | `_prepare_vllm_engines(...)` | Ray Actor 创建 | 装配 | 单节点 `mp`、多节点 `ray` 后端选择 | `angelspec/inference/factory.py:550` |
| 6 | `_prepare_vllm_dp_engines(...)` | `external_launcher` DP 路径 | 装配 | `dp>1` 且 `pp>1` 在 `:576` 明确拒绝 | `angelspec/inference/factory.py:435` |

## 4. 逐方法请求字典与响应解包契约（Full Dict Schemas）

### 4.1 方法契约：`init` → `LLM(**kwargs)`（`angelspec/inference/engine/vllm_engine.py:515-540`）

#### A. 发往下游的组装字典表（Outbound Payload Dict）

| 下游字典键路径 | 类型 | 必填条件 | 默认值 / 固定值 | 值来源与转换逻辑 | 组装行号 |
|---|---|---|---|---|---|
| `distributed_executor_backend` | `str` | 多节点时 | `None => "ray"`（nnodes>1）/ `"mp"`（单节点） | 由 `VllmConfig.distributed_executor_backend` 推导 | `angelspec/inference/engine/vllm_engine.py:515` |
| `disable_custom_all_reduce` | `bool` | `vllm_disable_custom_all_reduce=True` | `True` | 条件展开，False 时不写该键 | `angelspec/inference/engine/vllm_engine.py:517` |
| `speculative_config.method` | `str` | 必填 | `"extract_hidden_states"` | 常量；配套 `VllmConfig` 文档说明 | `angelspec/inference/engine/vllm_engine.py:522` |
| `speculative_config.num_speculative_tokens` | `int` | 必填 | `1` | 常量 | `angelspec/inference/engine/vllm_engine.py:523` |
| `speculative_config.draft_model_config.hf_config.eagle_aux_hidden_state_layer_ids` | `list[int]` | 必填 | `list(self.aux_hidden_state_layer_ids)` | 由训练配置 aux 层推导 | `angelspec/inference/engine/vllm_engine.py:526` |
| `kv_transfer_config.kv_connector` | `str` | 必填 | `"MooncakeHiddenStatesConnector"` | 常量 | `angelspec/inference/engine/vllm_engine.py:533` |
| `kv_transfer_config.kv_connector_module_path` | `str` | 必填 | `"angelspec.inference.engine.mooncake_hidden_states_connector"` | 常量 | `angelspec/inference/engine/vllm_engine.py:535` |
| `kv_transfer_config.kv_role` | `str` | 必填 | `"kv_producer"` | 常量 | `angelspec/inference/engine/vllm_engine.py:537` |
| `kv_transfer_config.kv_buffer_device` | `str` | 必填 | `"cuda"` | 常量 | `angelspec/inference/engine/vllm_engine.py:538` |
| `**vllm_extra_args` | `any` | 可选透传 | — | `VllmConfig.extra_args` 原样合并，常传 `quantization`、`max_model_len`、`trust_remote_code` | `angelspec/config/inference_config.py:127` |

#### B. `generate` 返回字典与解包规则表（Response Unpacking）

| 下游返回键路径 | 类型 | 本仓提取、判空兜底与转换规则 | 解包行号 |
|---|---|---|---|
| `output.kv_transfer_params` | `dict` | 为 `None` 时记 error 并跳过该样本 | `angelspec/inference/engine/vllm_engine.py:945` |
| `kv_transfer_params["mooncake_key"]` | `str` | `kv_params.get("mooncake_key", did)` 以 data_id 兜底 | `angelspec/inference/engine/vllm_engine.py:953` |
| `kv_transfer_params["tensor_shapes"]` | `dict` | `get(..., {})`，缺失传空字典 | `angelspec/inference/engine/vllm_engine.py:954` |
| `kv_transfer_params["tensor_dtypes"]` | `dict` | `get(..., {})`，缺失传空字典 | `angelspec/inference/engine/vllm_engine.py:955` |
| `result["data_id"]` / `["seq_len"]` | `str` / `int` | 由请求上下文回填 | `angelspec/inference/engine/vllm_engine.py:961`、`:962` |
| `result["metadata"]` | `dict` | 仅多模态 digest 存在时写入 `MULTIMODAL_SHA256_KEY` | `angelspec/inference/engine/vllm_engine.py:964` |

#### C. 下游错误码拦截与翻译

| 下游错误码 / 条件 | 下游语义 | 本仓转换后的行为 | 代码行号 |
|---|---|---|---|
| `kv_transfer_params is None` | KV Connector 未存该请求 | 记 `logger.error`，`continue` 跳过该 data_id | `angelspec/inference/engine/vllm_engine.py:947` |
| `dp>1 且 pp>1` | 不支持的并行组合 | `raise NotImplementedError` | `angelspec/inference/factory.py:576` |
| 未知 `inference_engine_type` | 配置错误 | `raise ValueError` | `angelspec/inference/factory.py:112` |
| vLLM worker 死锁 | 全部副本异常 | 由 `EnginePool` 连续失败计数触发 quarantine | `angelspec/controller/inference_manager.py:934` |

## 5. 共变耦合与修改清单（Co-Change Playbook）

- **改 `speculative_config` / `kv_transfer_config` 键**：`angelspec/inference/engine/vllm_engine.py:521`、`:532` → 核对 `angelspec/inference/engine/mooncake_hidden_states_connector.py:153` 的构造参数 → 更新 [Mooncake 下游契约](mooncake.md) 与 [参数组装与映射](../topology-and-mapping.md) → 跑 `pytest tests/test_vllm_pp_hidden_states.py`。
- **改 `generate` 返回字典**：`angelspec/inference/engine/vllm_engine.py:957` → `angelspec/controller/inference_manager.py:944` 的 `_parse_engine_output` → [入向接口参考](../../contracts/api-reference.md) → 跑 `pytest tests/test_inference_dispatch_overlap.py`。
- **改插件补丁**：`angelspec/inference/engine/vllm_runtime_patch.py:1823` 的调用顺序 → 核对 `pyproject.toml:41` 入口名 → 更新 [高危雷区](../../operations/pitfalls-and-adr.md) → 跑 `pytest tests/test_dsv41_dfly.py`。
- **版本陷阱**：`VllmConfig`（`angelspec/config/inference_config.py:79`）明确要求 `vllm>=0.18.0`；`block_size=64`（`:108`）与 MLA/DSA 稀疏后端强绑定，擅自改值会切分 KV 组并压缩容量。
