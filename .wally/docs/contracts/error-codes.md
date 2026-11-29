---
kind: error-dict
scope: error-codes
status: draft
origin: generated
source_paths: [angelspec/inference/factory.py, angelspec/inference/online_dump.py, angelspec/controller/inference_manager.py, angelspec/transfer/mooncake/eagle_store.py, angelspec/config/mooncake_config.py, angelspec/models/draft/auto.py]
symbols: [NoHealthyEngine, MooncakeSampleUnavailable, prepare_inference_engines, AutoDraftModelConfig, _parse_engine_output]
upstream: [contracts/api-reference.md, integrations/index.md]
downstream: [operations/runbook-and-observability.md]
---

# 错误码、异常传播与降级标识字典

本仓无 HTTP 服务，错误以 Python 异常 + 日志字面量表达，不做数字错误码编号；本页全量归档源码中真实存在的异常类型、触发条件与降级信号，只记录字面可核验的条目，严禁虚构编号。异常到排查动作的映射见 [排障 Runbook](../operations/runbook-and-observability.md)，配置校验见 [配置 Schema](api/config-schema.md)。

## 1. 异常捕获与协议状态映射规则

| 边界位置（`路径:行号`） | 捕获的内部异常类型 | 映射后的对外行为 | 是否阻断写盘或重试 |
|---|---|---|---|
| `angelspec/inference/factory.py:112` | 未知 `inference_engine_type` | `raise ValueError(f"Unknown inference_engine_type: {engine_type}")` | 阻断初始化 |
| `angelspec/inference/factory.py:576` | `dp>1 且 pp>1` | `raise NotImplementedError("vLLM data_parallel_size>1 with pp_size>1 is not supported")` | 阻断初始化 |
| `angelspec/controller/inference_manager.py:946` | 引擎输出非 dict 或缺 `mooncake_key` | 返回 `None` 丢弃样本并 `logger.debug` | 不阻断，计入失败率 |
| `angelspec/controller/inference_manager.py:110` | 全部推理副本被隔离 | `raise NoHealthyEngine(f"all {n} inference replicas quarantined")` | 阻断，触发 `_escalate_fatal` |
| `angelspec/controller/inference_manager.py:832` | 致命错误 | `_escalate_fatal(msg)` 停管理器并通知外层重启 | 阻断训练 |
| `angelspec/transfer/mooncake/eagle_store.py:60` | 样本取数失败 | `class MooncakeSampleUnavailable(RuntimeError)` | 阻断该批次，不计优化步 |
| `angelspec/inference/online_dump.py:507` | writer 线程异常 | `raise RuntimeError(f"Online dump writer failed: {error}")` | 阻断 dump |
| `angelspec/config/train_config.py:962` | 重复扁平配置键 | `raise ValueError(f"Duplicate config key '{key}'")` | 阻断启动 |

## 2. 对外接口与领域层错误全表

| 错误码 / 异常类型 / 关键错误前缀 | 产出函数与精确源码行（`路径:行号`） | 精确触发条件 | 调用方或排障处置动作 |
|---|---|---|---|
| `ValueError("Unknown inference_engine_type: ...")` | `angelspec/inference/factory.py:112` | `engine_type not in ("hf","sgl","vllm")` | 改 `inference.inference_engine_type` 为合法值 |
| `NotImplementedError` (vLLM dp+pp) | `angelspec/inference/factory.py:576` | `data_parallel_size>1` 且 `pp_size>1` | 关闭其一，或改单节点后端 |
| `ValueError` (vLLM 配置组合) | `angelspec/inference/factory.py:591`、`:596`、`:610` | 并行度 / 节点数与 PG 不匹配 | 核对 `vllm_*` 配置与 GPU 数 |
| `NoHealthyEngine` | `angelspec/controller/inference_manager.py:80`、`:144` | `EnginePool.pick` 时 `_quarantined` 覆盖全部副本 | 检查引擎进程与 `inference_quarantine_max_consec_failures` |
| `MooncakeSampleUnavailable` | `angelspec/transfer/mooncake/eagle_store.py:60` | `get` 取不到键或 tombstone 命中 | 确认 `flush()` 已调用、master 存活 |
| `ValueError("No architectures found in the config file")` | `angelspec/models/draft/auto.py:134` | draft config 缺 `architectures` | 补齐 `architectures` 字段 |
| `ValueError("Only one architecture is supported")` | `angelspec/models/draft/auto.py:137` | `len(architectures) != 1` | 只保留 1 个架构 |
| `ValueError(f"Architecture {architecture} not supported")` | `angelspec/models/draft/auto.py:142` | 架构名不在 `_config_mapping` | 登记新架构映射 |
| `ValueError("DFlareDraftModel requires model_arch=dflare")` | `angelspec/models/draft/auto.py:145` | DFlare 配置 `model_arch` 不符 | 改 `model_arch="dflare"` |
| `ValueError("DFlashGatedDraftModel requires fusion_type=gated_sum")` | `angelspec/models/draft/auto.py:149` | gated 变体配置不符 | 改 `fusion_type="gated_sum"` |
| `ValueError("Recipe capture order differs from its stored layers")` | `angelspec/inference/online_dump.py:113` | recipe 层序与存储层不一致 | 重新生成 recipe，勿手工编辑 |
| `ValueError("Unexpected capture tensor keys: ...")` | `angelspec/inference/online_dump.py:117` | 捕获张量键超出 recipe | 核对引擎返回 `tensor_shapes` |
| `ValueError("Native capture expects BF16 hidden states")` | `angelspec/inference/online_dump.py:123` | 隐藏态 dtype 非 BF16 | 检查目标模型 dtype 配置 |
| `ValueError("Inference returned different token IDs")` | `angelspec/inference/online_dump.py:161` | 推理 token id 与输入不一致 | 核对 tokenizer / chat template |
| `ValueError("Online dump supports the DFlash family and MTP only")` | `angelspec/inference/online_dump.py:172` | 其他草稿架构启用 dump | 关闭 dump 或换架构 |
| `ValueError("Online VL dump currently requires the vllm backend")` | `angelspec/inference/online_dump.py:182` | VL dump 用了非 vLLM 后端 | 改 `inference_engine_type=vllm` |
| `ValueError("Online dump requires inference.store_last_hidden_states=true")` | `angelspec/inference/online_dump.py:193` | 未开末层隐藏态存储 | 打开该配置 |
| `ValueError("Online dump does not support draft vocabulary pruning")` | `angelspec/inference/online_dump.py:201` | 启用词表裁剪 | 关闭 `draft_vocab_size` 裁剪 |
| `ValueError("Online dump and frozen target directories must be separate")` | `angelspec/inference/online_dump.py:206` | dump 输出与 frozen target 同目录 | 拆分目录 |
| `ValueError("Target changed while preparing online dump assets")` | `angelspec/inference/online_dump.py:293` | 目标模型在装配期变更 | 重新导出 frozen target |
| `RuntimeError("Online dump writer failed: ...")` | `angelspec/inference/online_dump.py:507`、`:518` | writer 线程异常 | 查 writer 日志，重启任务 |
| `RuntimeError("Online dump writer is closed")` | `angelspec/inference/online_dump.py:689` | 关闭后仍写入 | 检查调用时序 |
| `ValueError("Online dump contains incomplete tensor/receipt pairs; quarantine them before finalize")` | `angelspec/inference/online_dump.py:847` | finalize 前残留不完整样本 | 先 quarantine 再 finalize |

## 3. 下游错误码 → 本仓错误翻译矩阵（Downstream Error Translation）

| 下游系统 | 下游原始错误码 / 条件 | 本仓拦截位置（`路径:行号`） | 翻译后的本仓错误 / 降级返回值 |
|---|---|---|---|
| Mooncake | `setup()` 返回非 0 | `angelspec/transfer/mooncake/store.py:146` | `RuntimeError("Failed to initialize Mooncake client ...")` |
| Mooncake | `store_full_error_codes=(-200,)` 写满 | `angelspec/config/mooncake_config.py:72`、`:73` | 按 `store_full_wait_seconds` 等待重试，超过 `store_full_max_wait_seconds` 才失败 |
| Mooncake | HTTP 代理污染元数据 PUT（`http=400 -> rc=-200 -> -900`） | `angelspec/transfer/mooncake/store.py:103` | unset 6 个代理环境变量后重试 |
| Mooncake | `get` 键缺失 | `angelspec/transfer/mooncake/eagle_store.py:60` | `MooncakeSampleUnavailable` |
| vLLM | `kv_transfer_params is None` | `angelspec/inference/engine/vllm_engine.py:947` | `logger.error` 并跳过该 data_id |
| SGLang | `hidden_size is None`（未 init） | `angelspec/inference/engine/sgl_engine.py:560` | `raise ValueError` |
| Ray | Actor init `GetTimeoutError` | `angelspec/train_entry.py:1277` | 分组打印 ready 计数后重抛 |
| HuggingFace | 自定义 config 注册失败 | `angelspec/utils/hf_config_registry.py:19` | `except Exception: pass` 静默降级（须人工核验实际生效类） |

## 4. 后台异步任务失败与优雅降级标识表（Fallback / Quarantine Literals）

> **诚实声明**：本仓源码中未发现 `degraded` 字符串字面量；降级语义由下列可核验的 `quarantine` / `fallback` / `reason` 字面量表达，不虚构 `degraded` 标识。

| 标识字符串字面量 | 产出位置（`路径:行号`） | 触发条件 | 系统自动兜底行为 |
|---|---|---|---|
| `"all {n} inference replicas quarantined"` | `angelspec/controller/inference_manager.py:144` | `_quarantined` 覆盖全部副本 | 抛 `NoHealthyEngine`，外层重启 |
| `quarantine(engine, reason)` | `angelspec/controller/inference_manager.py:152`、`:848` | 连续失败达阈值（`:934`） | 隔离引擎并 `_requeue`（`:838`）在途样本 |
| `"fp32 master weights come from the loaded model and optimizer state starts fresh"` | `angelspec/training/checkpoint.py:468` | 优化器 checkpoint 不可读 | `logger.warning` 后以新优化器状态续训 |
| `"Cannot read OPD optimizer checkpoint ..."` | `angelspec/training/checkpoint.py:480` | OPD 优化器目录损坏 | 抛 `RuntimeError`（`:480`）或 warning 降级（`:481`） |
| `fallback rendering`（tokenizer 无 chat_template） | `angelspec/data/parse.py:227` | tokenizer 缺模板 | 用 `user_header`/`assistant_header` 手工拼接 |
| `quarantine them before finalize` | `angelspec/inference/online_dump.py:847` | 不完整 tensor/receipt 对 | 阻断 finalize |
| `"Incomplete existing sample; quarantine it before retrying"` | `angelspec/data/offline.py:672` | 离线样本回执不全 | 抛 `ValueError` 拒绝写入 |

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

- 新增错误分支：在对应模块 `raise` 后同步本页第 2 节表格 → 更新 [排障 Runbook](../operations/runbook-and-observability.md) 的症状决策树 → 更新 [配置 Schema](api/config-schema.md) 的校验管线。
- 改 quarantine 阈值：`angelspec/config/inference_config.py:143` → `angelspec/controller/inference_manager.py:326` 读取点 → 跑 `pytest tests/test_inference_manager_ft.py`。
- 改 Mooncake 错误码集合：`angelspec/config/mooncake_config.py:72` → [Mooncake 下游契约](../integrations/downstream/mooncake.md) 的错误表 → 跑 `pytest tests/test_mooncake_put_retry.py`。
