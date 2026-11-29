---
kind: downstream-contract
scope: sglang
status: draft
origin: generated
source_paths: [angelspec/inference/engine/sgl_engine.py, angelspec/inference/engine/sgl_engine_decode.py, angelspec/config/inference_config.py, angelspec/inference/factory.py, configs/default.yaml]
symbols: [SglEngine, SGLangConfig, SglDecodeEngineMixin, _prepare_sgl_engines, _configure_usp_sharded_mooncake_env]
upstream: [integrations/index.md, integrations/topology-and-mapping.md]
downstream: [integrations/downstream/mooncake.md]
---

# 下游出向接口契约：SGLang 推理引擎

SGLang（patched `sgl.Engine`）是 `inference_engine_type="sgl"` 时的推理后端，也是 `configs/default.yaml:29` 的默认取值；AngelSpec 用其 `spec_training` 模式把目标隐藏态直接写入 Mooncake，返回 `mooncake_key` 而非张量。封装位于 `angelspec/inference/engine/sgl_engine.py`，字段映射见 [参数组装与映射](../topology-and-mapping.md)，与张量存储的分工见 [Mooncake 下游契约](mooncake.md)。

## 1. 封装定位与连接契约

| 契约项 | 精确值 / 规则 | 源码锚点（`路径:行号`） |
|---|---|---|
| 本仓业务封装文件 | `SglEngine(SglDecodeEngineMixin, InferenceEngine, RayActor)` | `angelspec/inference/engine/sgl_engine.py:96` |
| 底层外部 SDK | 打了补丁的 `sgl.Engine`，用 `spec_training` 隐藏态输出 | `angelspec/inference/engine/sgl_engine.py:24`、`:99` |
| 配置载体 | `SGLangConfig`（`tp_size=8`、`mem_fraction_static=0.8`、`dist_timeout=60`、`init_timeout=300`） | `angelspec/config/inference_config.py:36`、`:45`、`:51`、`:61`、`:62` |
| 透传口袋 | `extra_args` 转发任意 `sgl.Engine` kwarg；受保护键会被过滤 | `angelspec/config/inference_config.py:68`、`angelspec/inference/engine/sgl_engine.py:47` |
| 默认 YAML 片段 | `inference.sglang.extra_args` 含 `attention_backend: flashinfer` 等 13 项 | `configs/default.yaml:30`、`:34` |
| 端口分配 | `_vllm_port` 系列函数由 factory 预分配 `dist_init_addr` / `pre_allocated_port` | `angelspec/inference/factory.py:84`、`angelspec/inference/engine/sgl_engine.py:142` |
| 公共成功判定 | `generate` 每样本产出含 `mooncake_key` 的字典 | `angelspec/inference/engine/sgl_engine.py:490` |

## 2. 本仓上游调用方反查表（Who Calls This Wrapper）

| 本仓封装方法 | 上游调用模块与函数 | 所属业务流 | 调用点锚点（`路径:行号`） |
|---|---|---|---|
| `init` | `_prepare_sgl_engines` → `_init_sgl_engines` | [隐藏态生成流程](../../business/wf-hidden-state-generation.md) | `angelspec/inference/factory.py:284`、`:426` |
| `generate` | `AsyncInferenceManager._dispatch_batch` | [训练主循环](../../business/wf-training-loop.md) | `angelspec/controller/inference_manager.py:856` |
| `generate_with_decode` | `train_with_decode=True` 的投机解码链路 | [训练主循环](../../business/wf-training-loop.md) | `angelspec/inference/engine/sgl_engine_decode.py:129` |
| `update_weights_from_disk` | 草稿权重热更新 | [训练主循环](../../business/wf-training-loop.md) | `angelspec/inference/engine/sgl_engine_decode.py:385` |

## 3. 封装方法总清单

| 序号 | 封装函数签名 | 下游目标 | 读写类型 | 备注 | 定义锚点（`路径:行号`） |
|---|---|---|---|---|---|
| 1 | `init(mooncake_config, dist_init_addr, pre_allocated_port)` | `sgl.Engine(**engine_kwargs)` | 初始化 | 构造完整 kwargs 字典 | `angelspec/inference/engine/sgl_engine.py:138`、`:236` |
| 2 | `generate(...)` | `sgl.Engine.generate` | 读 + 出向写 | 返回 `mooncake_key`/shapes/dtypes 字典 | `angelspec/inference/engine/sgl_engine.py:490` |
| 3 | `_get_tensor_shapes(seq_len)` | 本地元数据计算 | 读 | `hidden_states` 形状 `(seq_len, num_aux_layers*hidden_size)` | `angelspec/inference/engine/sgl_engine.py:547` |
| 4 | `_get_tensor_dtypes()` | 本地元数据计算 | 读 | `input_ids=torch.long`，隐藏态用存储 dtype | `angelspec/inference/engine/sgl_engine.py:580` |
| 5 | `_build_decode_engine_kwargs(engine_kwargs)` | decode 模式 kwarg 改写 | 装配 | Mixin 方法 | `angelspec/inference/engine/sgl_engine_decode.py:61` |
| 6 | `_prepare_sgl_engines(...)` | Ray Actor 创建 | 装配 | 单/多节点 TP 组三种拓扑 | `angelspec/inference/factory.py:284` |

## 4. 逐方法请求字典与响应解包契约（Full Dict Schemas）

### 4.1 方法契约：`init` → `sgl.Engine(**engine_kwargs)`（`angelspec/inference/engine/sgl_engine.py:236-285`）

#### A. 发往下游的组装字典表（Outbound Payload Dict）

| 下游字典键路径 | 类型 | 必填条件 | 默认值 / 固定值 | 值来源与转换逻辑 | 组装行号 |
|---|---|---|---|---|---|
| `log_level` | `str` | 必填 | `"warning"` | 初始常量，可被 `extra_args` 覆盖 | `angelspec/inference/engine/sgl_engine.py:237` |
| `**extra_args` | `any` | `sglang_extra_args` 非空 | — | `OmegaConf.to_container` 后 `update`；`_PROTECTED_ENGINE_KEYS` 命中项被剔除并告警 | `angelspec/inference/engine/sgl_engine.py:241`、`:247`、`:254` |
| `model_path` | `str` | 必填 | `args.target_model_path` | 目标模型路径 | `angelspec/inference/engine/sgl_engine.py:263` |
| `disable_radix_cache` | `bool` | 必填 | `True` | 常量 | `angelspec/inference/engine/sgl_engine.py:264` |
| `enable_return_hidden_states` / `enable_aux_hidden_states` | `bool` | 必填 | `True` | 常量 | `angelspec/inference/engine/sgl_engine.py:265`、`:266` |
| `aux_hidden_state_layer_ids` | `list[int]` | 必填 | `self.aux_hidden_state_layer_ids` | 训练配置推导 | `angelspec/inference/engine/sgl_engine.py:267` |
| `enable_spec_training_mooncake` | `bool` | 必填 | `True` | 常量，开启隐藏态写 Mooncake | `angelspec/inference/engine/sgl_engine.py:268` |
| `tp_size` | `int` | 必填 | `nnodes * num_gpus_per_engine` | 与 `sglang_tp_size` 断言相等 | `angelspec/inference/engine/sgl_engine.py:216`、`:269` |
| `pp_size` / `base_gpu_id` / `gpu_id_step` | `int` | 必填 | `pp_size`、本地 GPU id、`1` | 由 PG 分配推导 | `angelspec/inference/engine/sgl_engine.py:270`、`:271`、`:272` |
| `mem_fraction_static` | `float` | 必填 | `0.8` | `sglang_mem_fraction_static`（`:198`） | `angelspec/inference/engine/sgl_engine.py:273` |
| `enable_multimodal` / `trust_remote_code` | `bool` | 必填 | `False` / `True` | `getattr` 带默认值 | `angelspec/inference/engine/sgl_engine.py:274`、`:275` |
| `chunked_prefill_size` / `allow_auto_truncate` | `int` / `bool` | 必填 | `-1` / `True` | 常量 | `angelspec/inference/engine/sgl_engine.py:276`、`:277` |
| `context_length` | `int` | `max_seq_length` 非空 | 不写该键 | 条件展开 | `angelspec/inference/engine/sgl_engine.py:278` |
| `spec_training_store_last_hidden_states` | `bool` | `not store_last_hidden_states` | `False` | 条件展开 | `angelspec/inference/engine/sgl_engine.py:280` |
| USP 环境注入 | `ANGELSPEC_USP_*` 5 键 | `attention_backend=="usp"` | — | `_configure_usp_sharded_mooncake_env` 写进程环境 | `angelspec/inference/engine/sgl_engine.py:76`、`:67` |

#### B. `generate` 返回字典与解包规则表（Response Unpacking）

| 下游返回键路径 | 类型 | 判空兜底与转换规则 | 解包行号 |
|---|---|---|---|
| `output["data_id"]` | `str` | 由 `data_ids[i]` 回填 | `angelspec/inference/engine/sgl_engine.py:491` |
| `output["mooncake_key"]` | `str` | 必填，缺失即被上游判为无效输出 | `angelspec/inference/engine/sgl_engine.py:492` |
| `output["tensor_shapes"]` | `dict` | `_get_tensor_shapes(seq_len)`：隐藏态按 `num_aux_layers` 拼接且**无 batch 维** | `angelspec/inference/engine/sgl_engine.py:493`、`:572` |
| `output["tensor_dtypes"]` | `dict` | `_get_tensor_dtypes()`：`input_ids` 固定 `torch.long` | `angelspec/inference/engine/sgl_engine.py:494`、`:582` |
| `output["metadata"]` | `dict` | 仅 `attention_backend=="usp"` 时写 `{"usp_sharded": True}` | `angelspec/inference/engine/sgl_engine.py:496` |

#### C. 下游错误码拦截与翻译

| 下游错误码 / 条件 | 下游语义 | 本仓转换后的行为 | 代码行号 |
|---|---|---|---|
| `hidden_size is None` | 未先调 `init` | `raise ValueError("hidden_size not initialized")` | `angelspec/inference/engine/sgl_engine.py:560` |
| `extra_args` 命中受保护键 | 用户试图覆盖内部托管键 | `logger.warning` 后剔除，不抛错 | `angelspec/inference/engine/sgl_engine.py:249` |
| `sglang_tp_size != nnodes*gpus` | 并行度配置冲突 | `assert` 失败并给出期望值 | `angelspec/inference/engine/sgl_engine.py:219` |
| decode `finish_reason` 异常 | 生成未正常结束 | 记日志并丢弃该样本 | `angelspec/inference/engine/sgl_engine_decode.py:322`、`:331` |

## 5. 共变耦合与修改清单（Co-Change Playbook）

- **给 `engine_kwargs` 增键**：`angelspec/inference/engine/sgl_engine.py:236` 起始字典或 `:261` 受保护段 → 若属内部托管键需加入 `_PROTECTED_ENGINE_KEYS`（`:47`）→ 更新 [配置字典](../../contracts/configuration.md) 的 `sglang_*` 表 → 跑 `pytest tests/test_config_backend.py`。
- **改返回元数据**：`angelspec/inference/engine/sgl_engine.py:490` → `angelspec/controller/inference_manager.py:944` 解包 → [Mooncake 下游契约](mooncake.md) 的 shapes/dtypes 表 → 跑 `pytest tests/test_inference_manager_ft.py`。
- **改 USP 环境键**：`angelspec/inference/engine/sgl_engine.py:67` 元组 → `:76` 注入函数 → `angelspec/utils/env.py:7` Actor 转发白名单 → 跑 `pytest tests/test_usp_sequence_shard.py`。
- **特殊协议陷阱**：SGLang 存入 Mooncake 的张量**不带 batch 维**（`angelspec/inference/engine/sgl_engine.py:569` 注释），训练侧 collator 才补维；请求形状必须与存储形状完全一致，否则必然 size mismatch。
