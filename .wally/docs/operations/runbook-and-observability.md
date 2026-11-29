---
kind: operations
scope: runbook-and-observability
status: draft
origin: generated
source_paths: [angelspec/controller/inference_manager.py, angelspec/controller/training_controller.py, angelspec/utils/logging.py, angelspec/utils/metrics.py, angelspec/controller/loop.py, angelspec/inference/online_dump.py]
symbols: [get_status, get_full_status, get_pool_status, MetricsCollector, setup_logger, _validate_train_results, _shutdown_and_publish]
upstream: [contracts/error-codes.md]
downstream: [operations/pitfalls-and-adr.md, operations/boundary.md]
---

# 可观测性信号与故障定位决策树（Agent Runbook）

AngelSpec 无 HTTP 健康端点，诊断信号来自 Ray Actor 状态快照、结构化日志、指标聚合与磁盘产物。本页把 [错误码字典](../contracts/error-codes.md) 的异常映射到确定性排查路径，配置开关见 [配置字典](../contracts/configuration.md)。

## 1. 诊断信号读取入口表

| 信号类别 | 接口 / 磁盘文件位置 | 核心诊断字段 | 源码锚点（`路径:行号`） |
|---|---|---|---|
| 控制器状态 | `AsyncTrainingController.get_status()` | 数据集/队列/步数状态 | `angelspec/controller/training_controller.py:1392` |
| 控制器全量状态 | `get_full_status()` | 汇总状态字典 | `angelspec/controller/training_controller.py:1423`、`:1429` |
| 速度指标 | `get_speeds()` | 样本吞吐 | `angelspec/controller/training_controller.py:1406` |
| 样本池大小 | `get_pool_size()` / `get_pool_bytes()` | 积压样本数与字节 | `angelspec/controller/training_controller.py:915`、`:928` |
| 推理错误 | `set_inference_error(msg)` | 致命错误文本 | `angelspec/controller/training_controller.py:938` |
| 推理管理器状态 | `AsyncInferenceManager.get_status()` / `get_pool_status()` | `quarantined_engines`、在途批次数 | `angelspec/controller/inference_manager.py:438`、`:454`、`:448` |
| 指标聚合 | `MetricsCollector.record` / `flush` | token 计数与吞吐 | `angelspec/controller/inference_manager.py:223`、`:229` |
| 日志格式 | `AngelSpec` logger | `[时间] 文件:行号 级别 消息` | `angelspec/utils/logging.py:27`、`:41` |
| 日志级别 | `ANGELSPEC_LOG_LEVEL` | 非法值回退 `WARNING` | `angelspec/utils/logging.py:32`、`:36` |
| 训练结果校验 | `_validate_train_results` | `expected_workers`、step | `angelspec/controller/loop.py:61` |
| 在线 dump writer | writer 状态 / `OnlineDumpWriter` 日志 | 线程存活、pending 字节 | `angelspec/inference/online_dump.py:507`、`:767` |
| 评测服务日志 | `_wait_server_ready` 轮询的 log_path | 服务就绪信号 | `angelspec/controller/online_eval.py:634` |

## 2. 症状 → 根因定位与修复决策树

### 症状 A：训练卡住 / 步数不推进

1. 查 `get_status()`（`angelspec/controller/training_controller.py:1392`）与 `get_pool_size()`（`:915`）：若样本池为 0，说明推理侧未供数。
2. 查 `get_pool_status()`（`angelspec/controller/inference_manager.py:454`）的 `quarantined_engines`（`:448`）：若等于引擎总数，命中 `NoHealthyEngine`（`angelspec/controller/inference_manager.py:80`）。
3. 查引擎进程日志：确认 `inference_engine_type`（`angelspec/inference/factory.py:111`）合法、Actor init 未超时（`angelspec/train_entry.py:1277`）。
4. 查 Mooncake：确认 master 存活（`angelspec/transfer/mooncake/utils.py:297`）、`MC_TCP_BIND_ADDRESS` 与 HTTP 代理配置（`angelspec/transfer/mooncake/store.py:103`、`:127`）。
5. 查 `_await_pool_capacity`（`angelspec/controller/inference_manager.py:737`）是否因 `inference_buffer_threshold` 过大长期阻塞。

### 症状 B：训练报 `MooncakeSampleUnavailable` 或形状不匹配

1. 确认 `put` 后调用了 `flush()`（`angelspec/transfer/mooncake/eagle_store.py:447`）再返回 `mooncake_key`。
2. 核对 `shapes`/`dtypes` 是否来自「实际存储后」的返回值（`angelspec/transfer/mooncake/eagle_store.py:428`、`:431`），而非调用方推算。
3. 核对 SGLang 存储张量无 batch 维（`angelspec/inference/engine/sgl_engine.py:569`）与 `get` 请求形状（`:587`）一致。
4. 查 tombstone 失败键：`mark_put_failed`（`angelspec/transfer/mooncake/eagle_store.py:476`）与 `pop_failed_put_keys`（`:463`）。

### 症状 C：在线 dump finalize 失败 / 资产不完整

1. 读 `angelspec/inference/online_dump.py:847` 的 quarantine 提示，先清理不完整 tensor/receipt 对。
2. 核对 recipe 捕获层顺序（`:113`）、张量键集合（`:117`）与 BF16 dtype（`:123`）。
3. 查 writer 线程异常（`:507`、`:518`）与 `writer is closed`（`:689`）。
4. 用 `offline_entry verify`（`angelspec/offline_entry.py:101`）复核资产 digest。

### 症状 D：评测指标缺失或明显偏低

1. 查 `setup_eval`（`angelspec/controller/eval.py:384`）的 `eval_enabled`，确认 `dataset.eval_data_path` 已配置。
2. 查 `named_eval_cache_key`（`angelspec/config/eval_config.py:50`）指纹是否命中陈旧缓存。
3. 查在线评测服务就绪（`angelspec/controller/online_eval.py:634`）与 `_parse_spec_metrics`（`:681`）。
4. 查追踪后端 `report_to`（`configs/default.yaml:49`）与 `is_active()`（`angelspec/utils/swanlab.py:203`）。

## 3. 日志与指标聚合链路

```text
setup_logger (angelspec/utils/logging.py:41) -> 各 Actor 分角色文件日志
MetricsCollector.record (angelspec/controller/inference_manager.py:223)
  -> flush (:229) -> _compute_perf_metrics (:413) -> get_status (:438)
token_metric_totals (angelspec/utils/metrics.py:6)
  -> means_from_token_totals (:30) / token_weighted_loss_scale (:43)
_shutdown_and_publish (angelspec/controller/loop.py:791) -> 排空队列并发布
```

`_LOG_FORMAT`（`angelspec/utils/logging.py:27`）含 `%(filename)s:%(lineno)d`，Agent 可直接从日志行反查源码位置；分角色日志由 `setup_file_logging` 在各 Actor 构造时调用（如 `angelspec/inference/engine/sgl_engine.py:136`）。

## 4. 共变耦合与修改清单（Agent Co-Change Playbook）

- 新增诊断字段：`angelspec/controller/training_controller.py:1392` 的 `get_status` → `:1423` `get_full_status` → [追踪契约](../integrations/downstream/tracking.md) 上报 → 更新本页信号表 → 跑 `pytest tests/test_inference_manager_ft.py`。
- 改日志格式：`angelspec/utils/logging.py:27` → `:41` `setup_logger` → 更新本页第 3 节日志链路。
- 改 quarantine 阈值：`angelspec/controller/inference_manager.py:326` → `:934` 判定点 → [错误码字典](../contracts/error-codes.md) → 跑 `pytest tests/test_inference_manager_ft.py`。
- 改收尾流程：`angelspec/controller/loop.py:791` → 核对 `:61` 训练结果校验与 `angelspec/controller/inference_manager.py:673` 的 `_drain` 排空，避免样本丢失。
