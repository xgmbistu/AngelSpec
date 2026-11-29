---
kind: api-contract
scope: inbound-api
status: draft
origin: generated
source_paths: [angelspec/train_entry.py, angelspec/offline_entry.py, angelspec/config/train_config.py, pyproject.toml, examples/qwen3-8b-dfly/run.sh]
symbols: [parse_config, main, load_config, config_to_flat_args, apply_all]
upstream: [INDEX.md]
downstream: [integrations/topology-and-mapping.md, contracts/error-codes.md]
---

# 入向接口契约全集（CLI / 插件 / 配置 / Actor RPC）

> **完整性与拆分规则**：AngelSpec 无 HTTP/REST/RPC 服务端口，对外入向接口为 Python 模块 CLI 子命令、Bash 启动脚本、`vllm.general_plugins` 插件入口、YAML 点号覆盖配置与 Ray Actor 方法。接口总数超过 20 个，本页保留「公共协议约定 + 全量接口路由总表」，逐接口参数字典拆分到 [CLI 与插件](api/cli-and-plugins.md) 与 [配置 Schema](api/config-schema.md)，**全部接口逐条列出，无省略**。

## 1. 公共协议、鉴权与响应包络规范

| 维度 | 精确实现规则 | 源码锚点（`路径:行号`） |
|---|---|---|
| 协议形态 | `argparse` CLI + OmegaConf 点号覆盖；进程退出码由未捕获异常决定 | `angelspec/train_entry.py:129`、`angelspec/config/train_config.py:917` |
| 必填参数 | `--config/-c`（`train_entry`）、`--manifest`（`offline_entry` 多数子命令） | `angelspec/train_entry.py:130`、`angelspec/offline_entry.py:12` |
| 未知参数 | `parse_known_args` 把剩余项当 `section.key=value` 覆盖，不合规则 `parser.error` | `angelspec/train_entry.py:135`、`angelspec/offline_entry.py:32` |
| 标准成功包络 | `print(json.dumps(result, indent=2))`（offline_entry 系列） | `angelspec/offline_entry.py:59`、`:74` |
| 配置快照 | `save_snapshot=True` 时写解析后配置到 output 目录 | `angelspec/train_entry.py:138`、`angelspec/config/train_config.py:879` |
| 凭据 | 无登录鉴权；`HF_TOKEN` 等凭据经 `runtime_env.env_vars` 注入 Actor | `angelspec/utils/env.py:14`、`:75` |
| 插件注册 | `[project.entry-points."vllm.general_plugins"]` | `pyproject.toml:41`、`:42` |

## 2. 全量入向接口路由总表（Master Inbound Inventory）

| 分组 | 协议 / 方法 | 精确路径 / 命令 | 执行模式 | Handler 符号与源码锚点 | 下游调用链落点 |
|---|---|---|---|---|---|
| 训练入口 | `python -m` | `angelspec.train_entry --config X [overrides...]` | 同步长任务 | `parse_config` / `run_training`（`angelspec/train_entry.py:119`、`:1137`） | [WF-01](../business/wf-training-loop.md) |
| 训练入口变体 | Bash | `examples/qwen3-8b-dfly/run.sh [EXTRA_ARGS]` | 同步长任务 | `python3 -m angelspec.train_entry`（`examples/qwen3-8b-dfly/run.sh:37`） | 同上 |
| 离线资产 CLI | 子命令 | `angelspec.offline_entry inspect` | 同步只读 | `main`（`angelspec/offline_entry.py:7`）、`HiddenDataset`（`:78`） | [WF-04](../business/wf-offline-distillation.md) |
| 离线资产 CLI | 子命令 | `angelspec.offline_entry verify` | 同步只读 | `dataset.verify`（`angelspec/offline_entry.py:101`） | 同上 |
| 离线资产 CLI | 子命令 | `angelspec.offline_entry status` | 同步只读 | `online_dump_status`（`angelspec/offline_entry.py:72`） | 同上 |
| 离线资产 CLI | 子命令 | `angelspec.offline_entry finalize` | 同步写 | `finalize_online_dump`（`angelspec/offline_entry.py:70`） | 同上 |
| 离线资产 CLI | 子命令 | `angelspec.offline_entry export-assets` | 同步写 | `export_target_assets`（`angelspec/offline_entry.py:52`） | 同上 |
| 调试 CLI | 子命令 | `angelspec.utils.train_dump compare` | 同步只读 | `angelspec/utils/train_dump.py:389` | 训练 dump 对比 |
| 调试 CLI | 子命令 | `angelspec.utils.train_dump show` | 同步只读 | `angelspec/utils/train_dump.py:396` | 训练 dump 查看 |
| 数据工具 CLI | 模块 | `angelspec.data.opd_subset` | 同步写 | `angelspec/data/opd_subset.py:248` | OPD 子集生成 |
| 数据工具 CLI | 模块 | `angelspec.data.opd_retruncate` | 同步写 | `angelspec/data/opd_retruncate.py:263` | OPD 截断 |
| 运维 CLI | 脚本 | `scripts/ops/stage_model_local.py --source/--destination` | 同步写 | `scripts/ops/stage_model_local.py:106` | 模型本地暂存 |
| 运维 CLI | 脚本 | `scripts/ops/kill_mooncake_actor.py` | 同步写 | `scripts/ops/kill_mooncake_actor.py:15` | Mooncake actor 清理 |
| 运维 CLI | 脚本 | `scripts/ops/cluster.sh`（读取 `cluster.env`） | 同步编排 | `scripts/ops/cluster.sh:1`、`scripts/ops/cluster.env.example:1` | 多节点 Ray 集群 |
| 工具 CLI | 模块 | `tools/convert_to_hf.py` | 同步写 | `tools/convert_to_hf.py:575` | 草稿权重转 HF |
| 工具 CLI | 模块 | `tools/convert_mtp_to_hf.py` | 同步写 | `tools/convert_mtp_to_hf.py:274` | MTP 权重转 HF |
| 工具 CLI | 模块 | `tools/eval_accept_rate.py` | 同步只读 | `tools/eval_accept_rate.py:423` | 接受率评测 |
| 工具 CLI | 模块 | `tools/assemble_hy4_mtp_served.py` | 同步写 | `tools/assemble_hy4_mtp_served.py:86` | 服务权重组装 |
| 插件入口 | vLLM 插件 | `angelspec_eagle3 = ...:apply_all` | 进程启动钩子 | `apply_all`（`angelspec/inference/engine/vllm_runtime_patch.py:1823`） | vLLM worker |
| 配置覆盖 | CLI 点号 | `training.learning_rate=5e-5` 等任意 `section.key` | 解析期 | `OmegaConf.from_dotlist`（`angelspec/config/train_config.py:917`） | 全仓 `args.*` |
| Actor RPC | Ray 方法 | `controller.load_dataset` / `get_prompts` / `push_inference_results` | 异步 | `angelspec/controller/training_controller.py:454`、`:668`、`:689` | [WF-02](../business/wf-hidden-state-generation.md) |
| Actor RPC | Ray 方法 | `engine.generate` / `health_check` / `get_status` | 异步 | `angelspec/inference/engine/base.py:48`、`:83`、`:91` | [WF-02](../business/wf-hidden-state-generation.md) |
| 打包导出 | Python SDK | `from angelspec import AutoDraftModel, ...`（16 个符号） | 库调用 | `angelspec/__init__.py:37` | [训练核心](../architecture/training-core-engine.md) |

## 3. 逐接口入参/出参精确契约（主链路）

### 主链路接口：`python -m angelspec.train_entry --config X [section.key=value ...]`

- **入口与编排链**：`angelspec/train_entry.py:119` (`parse_config`) → `:1137` (`run_training`)（关联流程：[WF-01](../business/wf-training-loop.md)）。
- **入参字典 / Schema**：

| 位置 | 字段名 | 类型 | 必填 | 默认值 / 校验约束 | 含义与透传去向 |
|---|---|---|---|---|---|
| `argv` | `--config` / `-c` | `str` | 是 | 非空 YAML 路径 | 传给 `load_config`（`:137`） |
| `argv` | `--print-config-only` | `flag` | 否 | 命中则 `sys.exit(0)`（`:144`） | 只打印解析结果 |
| `argv` | `section.key=value` | `str` | 否 | 至少含一个 `=`，不以 `-` 开头 | `OmegaConf.from_dotlist` 合并 |
| `YAML` | `model.target_model_path` | `str` | 是 | `???` 强制必填（`configs/default.yaml:2`） | 目标模型路径 |
| `YAML` | `dataset.train_data_path` | `str` | 是 | `???` 强制必填（`configs/default.yaml:9`） | 训练语料 |
| `YAML` | `output_dir` | `str` | 是 | `???`（`configs/default.yaml:70`） | checkpoint / 快照 / 日志根目录 |

- **出参结构**：无 JSON 包络；训练产物落 `output_dir/checkpoints`，成功时进程退出码 0。
- **错误分支**：`dataset_size <= 0` → `ValueError`（`angelspec/controller/loop.py:310`）；未知引擎类型 → `ValueError`（`angelspec/inference/factory.py:112`）；Actor init 超时 → `GetTimeoutError`（`angelspec/train_entry.py:1277`）。完整错误表见 [错误码字典](error-codes.md)。

## 4. 分组子页导航

- [CLI 与插件逐接口](api/cli-and-plugins.md)：`offline_entry` 5 个子命令、工具/运维脚本参数、vLLM 插件 `apply_all` 的补丁清单。
- [配置 Schema](api/config-schema.md)：9 个配置节、扁平前缀规则、CLI 覆盖键合法性。
- 字段在入向 DTO 与下游请求字典间的变形见 [参数组装与映射](../integrations/topology-and-mapping.md)。
