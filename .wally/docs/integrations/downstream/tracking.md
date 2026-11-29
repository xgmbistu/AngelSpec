---
kind: downstream-contract
scope: experiment-tracking
status: draft
origin: generated
source_paths: [angelspec/utils/wandb.py, angelspec/utils/swanlab.py, angelspec/utils/metrics.py, angelspec/controller/inference_manager.py, configs/default.yaml, angelspec/utils/logging.py]
symbols: [init_wandb_primary, init_swanlab_primary, token_metric_totals, MetricsCollector, setup_logger, _compute_config_for_logging]
upstream: [integrations/index.md, operations/runbook-and-observability.md]
downstream: []
---

# 下游出向接口契约：W&B / SwanLab 实验追踪与日志

本仓把训练指标、吞吐与降级状态上报到 W&B、SwanLab 或 TensorBoard，三者由 `logging.report_to` 单选；本地日志经 `setup_logger` 统一格式。凭据来自配置键而非硬编码，脱敏规则集中在 `angelspec/utils/swanlab.py:43`；可观测性入口见 [排障 Runbook](../../operations/runbook-and-observability.md)，配置默认值见 [配置字典](../../contracts/configuration.md)。

## 1. 封装定位与连接契约

| 契约项 | 精确值 / 规则 | 源码锚点（`路径:行号`） |
|---|---|---|
| 上报开关 | `logging.report_to`（`none` / `wandb` / `swanlab` / `tensorboard`） | `configs/default.yaml:49`、`angelspec/config/train_config.py:989` |
| 凭据键 | `wandb_key` / `wandb_project` / `swanlab_key` / `swanlab_project` | `configs/default.yaml:50`、`:51`、`:52`、`:53` |
| W&B 登录 | `wandb.login(key=args.wandb_key, host=args.wandb_host)` | `angelspec/utils/wandb.py:80` |
| SwanLab 登录 | `swanlab.login(api_key=args.swanlab_key, host=args.swanlab_host)` | `angelspec/utils/swanlab.py:88` |
| 脱敏集合 | `_SECRET_ARGS = ("wandb_key", "swanlab_key")`，写日志前剔除 | `angelspec/utils/swanlab.py:43` |
| 离线模式 | `WANDB_MODE` / `SWANLAB_MODE` 由 `args.wandb_mode` / `args.swanlab_mode` 注入 | `angelspec/utils/wandb.py:66`、`angelspec/utils/swanlab.py:167` |
| 日志格式 | `[%(asctime)s] %(filename)s:%(lineno)d %(levelname)s %(message)s` | `angelspec/utils/logging.py:27` |
| 日志级别 | `os.getenv("ANGELSPEC_LOG_LEVEL", "INFO").upper()`，非法值回退 `WARNING` | `angelspec/utils/logging.py:32`、`:36` |
| 公共成功判定 | `is_active()` 返回 True 才执行 `log(metrics, step)` | `angelspec/utils/swanlab.py:203`、`:215` |

## 2. 本仓上游调用方反查表（Who Calls This Wrapper）

| 本仓封装方法 | 上游调用模块与函数 | 所属业务流 | 调用点锚点（`路径:行号`） |
|---|---|---|---|
| `init_tracking` → `init_wandb_primary` | `run_training` 步骤 0 | [启动装配](../../overview/system-architecture.md) | `angelspec/train_entry.py:1155` |
| `swanlab.log(metrics, step)` | 训练/评测循环写指标 | [训练主循环](../../business/wf-training-loop.md) | `angelspec/utils/swanlab.py:215` |
| `MetricsCollector.record(output)` | `AsyncInferenceManager._parse_engine_output` | [隐藏态生成流程](../../business/wf-hidden-state-generation.md) | `angelspec/controller/inference_manager.py:223`、`:952` |
| `MetricsCollector.flush()` | `_compute_perf_metrics` 汇总吞吐 | [训练主循环](../../business/wf-training-loop.md) | `angelspec/controller/inference_manager.py:229`、`:413` |
| `setup_logger` | SglEngine / 各 Actor 构造时调用 | 进程启动 | `angelspec/inference/engine/sgl_engine.py:136` |

## 3. 封装方法总清单

| 序号 | 封装函数签名 | 下游目标 | 读写类型 | 备注 | 定义锚点（`路径:行号`） |
|---|---|---|---|---|---|
| 1 | `init_wandb_primary(args)` | `wandb.init` | 写 | primary rank 上报 | `angelspec/utils/wandb.py:60` |
| 2 | `init_wandb_secondary(args, router_addr=None)` | `wandb.init` | 写 | secondary rank 上报 | `angelspec/utils/wandb.py:144` |
| 3 | `init_swanlab_primary(args)` | `swanlab.init` | 写 | primary rank 上报 | `angelspec/utils/swanlab.py:71` |
| 4 | `log(metrics, step=None)` | `swanlab.log` | 写 | 从 metrics 中提取 step | `angelspec/utils/swanlab.py:215`、`:232` |
| 5 | `token_metric_totals(...)` | 本地张量聚合 | 读 | token 加权指标归约 | `angelspec/utils/metrics.py:6` |
| 6 | `means_from_token_totals(totals)` | 本地张量聚合 | 读 | 均值换算 | `angelspec/utils/metrics.py:30` |
| 7 | `token_weighted_loss_scale(...)` | 本地张量聚合 | 读 | 损失缩放 | `angelspec/utils/metrics.py:43` |
| 8 | `MetricsCollector.flush()` | 指标汇总字典 | 读 | 供 manager 周期 flush | `angelspec/controller/inference_manager.py:229` |

## 4. 逐方法请求字典与响应解包契约（Full Dict Schemas）

### 4.1 `_compute_config_for_logging` → 上报 config 字典（`angelspec/utils/wandb.py:131` / `angelspec/utils/swanlab.py:144`）

#### A. 发往下游的组装字典表（Outbound Payload Dict）

| 下游字典键路径 | 类型 | 必填条件 | 默认值 / 固定值 | 值来源与转换逻辑 | 组装行号 |
|---|---|---|---|---|---|
| `config` | `dict` | 必填 | `vars(args)` 全量扁平配置 | `_compute_config_for_logging` 转成可序列化字典 | `angelspec/utils/wandb.py:131` |
| 脱敏后键 | `dict` | 必填 | 剔除 `wandb_key` / `swanlab_key` | `_SECRET_ARGS` 过滤后再交给 SDK | `angelspec/utils/swanlab.py:43`、`:144` |
| `project` | `str` | 非离线且配置了 project | `args.wandb_project` / `args.swanlab_project` | 由 `configs/default.yaml:51` / `:53` 提供 | `configs/default.yaml:51` |
| `mode` | `str` | 可选 | `args.wandb_mode` / `args.swanlab_mode` | 写入 `WANDB_MODE` / `SWANLAB_MODE` 环境变量 | `angelspec/utils/wandb.py:66`、`angelspec/utils/swanlab.py:167` |
| `host` | `str` | 登录时 | `args.wandb_host` / `args.swanlab_host` | 传给 `login` | `angelspec/utils/wandb.py:80`、`angelspec/utils/swanlab.py:88` |

#### B. 指标字典与解包规则表

| 指标键路径 | 类型 | 判空兜底与转换规则 | 解包行号 |
|---|---|---|---|
| `output`（引擎返回） | `dict` | `MetricsCollector.record` 逐字段累计 token 计数 | `angelspec/controller/inference_manager.py:223` |
| `metrics` | `dict` | `log(metrics, step)` 从 `_extract_step(metrics)` 抽 step，缺失用 `None` | `angelspec/utils/swanlab.py:215`、`:232` |
| `totals` | `Tensor` | `means_from_token_totals(totals)` 做均值换算 | `angelspec/utils/metrics.py:30` |
| `state.phase` / `quarantined_engines` | `dict` | `get_status` / `get_pool_status` 快照字段 | `angelspec/controller/inference_manager.py:438`、`:454` |

#### C. 下游错误码拦截与翻译

| 下游错误码 / 条件 | 下游语义 | 本仓转换后的行为 | 代码行号 |
|---|---|---|---|
| `report_to == "none"` | 未启用追踪 | 不初始化任何 SDK，`use_wandb`/`use_swanlab` 为 False | `angelspec/config/train_config.py:989`、`configs/default.yaml:49` |
| 离线/禁用模式 | 不联网 | `_is_offline_mode` / `_is_disabled_mode` 短路，跳过 login | `angelspec/utils/wandb.py:30`、`angelspec/utils/swanlab.py:46`、`:58` |
| 凭据为 None | 未配置 key | 跳过 `login`，不抛异常 | `angelspec/utils/wandb.py:79`、`angelspec/utils/swanlab.py:87` |
| 非法日志级别 | 环境变量拼写错误 | `logger.warning` 后回退 `WARNING` | `angelspec/utils/logging.py:36` |

## 5. 共变耦合与修改清单（Co-Change Playbook）

- **新增上报指标**：`angelspec/controller/inference_manager.py:223` 的 `MetricsCollector.record` → `:229` `flush` 汇总字段 → `angelspec/utils/swanlab.py:215` 序列化 → [排障 Runbook](../../operations/runbook-and-observability.md) 信号表 → 跑 `pytest tests/test_inference_manager_ft.py`。
- **新增凭据键**：`configs/default.yaml:50` 附近 → `angelspec/config/train_config.py:127` 的 `LoggingConfig` → `angelspec/utils/swanlab.py:43` 的 `_SECRET_ARGS` 脱敏集合 → 核对 [配置字典](../../contracts/configuration.md) 与 [边界声明](../../operations/boundary.md)。
- **改日志格式**：`angelspec/utils/logging.py:27` → 核对 `angelspec/utils/logging.py:41` 的 `setup_logger` → 更新 [排障 Runbook](../../operations/runbook-and-observability.md) 的日志读取入口。
- **凭据安全铁律**：`wandb_key` / `swanlab_key` 一律不明文写入文档、日志或快照；`_compute_config_for_logging`（`angelspec/utils/wandb.py:131`）必须保持脱敏后再上报，违反即构成凭据泄漏。
