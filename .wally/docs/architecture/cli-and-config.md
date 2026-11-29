---
kind: component
scope: cli-and-config
status: draft
origin: generated
source_paths: [angelspec/train_entry.py, angelspec/offline_entry.py, angelspec/config/train_config.py, angelspec/utils/env.py, examples/qwen3-8b-dfly/run.sh, scripts/ops/cluster.env.example]
symbols: [parse_config, run_training, main, load_config, config_to_flat_args, get_angelspec_env_vars]
upstream: [architecture/index.md, overview/system-architecture.md]
downstream: [contracts/api-reference.md, contracts/configuration.md]
---

# CLI 入口与配置装配组件（UI / CLI）

本仓无 HTTP 服务与前端 SPA，全部对外交互是「Python 模块 CLI + Bash 启动脚本 + YAML 点号覆盖」；`parse_config` 把结构化 `Config` 压成扁平 `flat_args`，再由 `run_training` 装配全部分布式 Actor。完整命令字典见 [入向接口参考](../contracts/api-reference.md)，配置键全集见 [配置字典](../contracts/configuration.md)。

## 1. 命令树与入口分发表

| 入口 / 子命令 | 挂载函数（`路径:行号`） | 核心交互闭环 | 备注 |
|---|---|---|---|
| `python3 -m angelspec.train_entry --config X` | `parse_config`（`angelspec/train_entry.py:119`）、`run_training`（`:1137`） | 解析配置 → 装配 Actor → 训练循环 → 发布 | `--config/-c` 必填（`:130`）；`--print-config-only` 只打印解析结果（`:131`） |
| `section.key=value` 点号覆盖 | `load_config(cli_args=unknown)`（`angelspec/train_entry.py:137`） | OmegaConf.from_dotlist 合并到 YAML | 未知参数不报错，全部当覆盖项 |
| `python3 -m angelspec.train_entry` 无覆盖 | `__main__`（`angelspec/train_entry.py:1350`） | 直接吃 YAML 全量配置 | `parse_config()` → `run_training(args)` |
| `python3 -m angelspec.offline_entry inspect/verify` | `main`（`angelspec/offline_entry.py:7`）、`add_subparsers`（`:9`） | 读 manifest → 输出 format/samples/layer 信息 | `verify` 额外调用 `dataset.verify()`（`:101`） |
| `offline_entry status` | `angelspec/offline_entry.py:18` | 输出在线 dump 状态 | `--verify` 开关（`:20`） |
| `offline_entry finalize` | `angelspec/offline_entry.py:21` | 补全不完整 dump 目录 | `--verify=full/header`（`:24`） |
| `offline_entry export-assets` | `angelspec/offline_entry.py:29` | 冻结目标资产导出 | 要求 `model.target_model_path` 与 `offline.frozen_target_path`（`:43`） |
| `run.sh` 启动脚本 | `python3 -m angelspec.train_entry`（`examples/qwen3-8b-dfly/run.sh:37`） | 设 GPU/日志环境 → 拼 3 个覆盖键 → 追加 `"$@"` | 默认 8 GPU：4 训练 + 4 推理（`:24`） |

## 2. 配置覆盖链与状态容器

```text
OmegaConf.structured(Config) (angelspec/config/train_config.py:899)
  ├─ [1] base_config（可选）
  ├─ [2] YAML 文件 -> _normalize_legacy_backend + _resolve_relative_paths (angelspec/config/train_config.py:908)
  ├─ [3] CLI 点号覆盖 -> OmegaConf.from_dotlist (angelspec/config/train_config.py:917)
  ├─ [4] OmegaConf.merge (angelspec/config/train_config.py:921)
  ├─ [5] 校验组：_validate_vllm_config / _validate_eval_max_seq_length / _validate_online_dump_config (angelspec/config/train_config.py:924-926)
  └─ [6] config_to_flat_args (angelspec/config/train_config.py:957) -> argparse.Namespace
```

- **模块核心状态变量**：`flat_args`（`argparse.Namespace`），由 `angelspec/train_entry.py:146` 生成并补 `rank`/`world_size`（`:148`），再经 `_resolve_batch_size`、`_resolve_default_flags`、`_validate_usp_args`、`_resolve_dp_hsdp`（`:162-165`）补齐派生字段。
- **前缀映射表**：`angelspec/config/train_config.py:946` 的 `_PREFIXED_SECTIONS` 把 `offline`/`decode`/`online_dump`/`online_eval`/`mooncake`/`sglang`/`vllm` 七节键加前缀；重复键在 `angelspec/config/train_config.py:962` 直接抛 `ValueError`。
- **计算别名**：`angelspec/config/train_config.py:986` 起注入 `world_size`、`dynamic_loss_mask`、`use_wandb`、`use_swanlab`、`checkpoint_dir` 等派生字段，不可在 YAML 中重复定义。

## 3. 动作 → 后端绑定矩阵

| CLI 动作 | 处理函数（`路径:行号`） | 调用的下游 | 异步反馈机制 |
|---|---|---|---|
| 训练 | `run_training`（`angelspec/train_entry.py:1137`） | `create_placement_groups`、`launch_mooncake_master`、`prepare_inference_engines`（`:1193-1259`） | driver 侧 `_InitTimer.wait` 并发等待 Actor 初始化 |
| 离线训练 | `run_offline_training`（`angelspec/train_entry.py:1145`） | `HiddenDataset` 资产 | 无推理引擎，同步读取磁盘 |
| 仅导出在线 dump | `_run_dump_only`（`angelspec/train_entry.py:1100`） | `OnlineDumpWriter` | `dump_only_loop`（`angelspec/controller/loop.py:857`） |
| 资产导出 | `export_target_assets`（`angelspec/offline_entry.py:36`） | HuggingFace `AutoConfig` | `print(json.dumps(result))`（`:59`） |

## 4. 集群环境变量注入

`angelspec/utils/env.py:75` 的 `get_angelspec_env_vars` 为所有 Ray Actor 生成 `runtime_env.env_vars`：从 `angelspec/utils/env.py:7` 的 `_ANGELSPEC_ENV_KEYS` 白名单转发（含 `HF_TOKEN`、`NCCL_*`、`ANGELSPEC_LOG_LEVEL` 等），强制开启 `angelspec/utils/env.py:57` 的 `_ANGELSPEC_ENV_DEFAULTS`，并清空全部 HTTP 代理（`:96`）以免 Mooncake 元数据 PUT 被拒。集群侧变量样例集中在 `scripts/ops/cluster.env.example:1`（`ANGELSPEC_ROOT`、`ANGELSPEC_HOSTFILE`、`ANGELSPEC_RAY_PORT`）与 `examples/qwen3-8b-dfly/run.sh:13`（`CUDA_VISIBLE_DEVICES`、`:17` `ANGELSPEC_LOG_LEVEL`）。

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

1. 新增 CLI 参数：`angelspec/train_entry.py:129` 注册 → 核对 `angelspec/config/train_config.py:678` 的 `Config` 字段是否存在（否则被当成点号覆盖合并）→ 更新 [入向接口参考](../contracts/api-reference.md) → 跑 `pytest tests/test_default_flags.py`。
2. 新增配置节：`angelspec/config/train_config.py:946` 前缀表 → `:957` 扁平化分支 → [配置字典](../contracts/configuration.md) → 跑 `pytest tests/test_config_backend.py`。
3. 改启动脚本：`examples/qwen3-8b-dfly/run.sh:37` 的模块名与覆盖键 → 同步 `configs/` 下 YAML 键名 → 核对 [部署与运行时](../operations/deployment-and-runtime.md) 的 GPU 分配表。
4. 改 Actor 环境转发：`angelspec/utils/env.py:7` 白名单 → 核对 `angelspec/transfer/mooncake/store.py:103` 的代理清空逻辑 → 更新 [配置字典](../contracts/configuration.md) 环境变量全表。
