---
kind: operations
scope: deployment-and-runtime
status: draft
origin: generated
source_paths: [scripts/ops/cluster.sh, scripts/ops/cluster.env.example, examples/qwen3-8b-dfly/run.sh, angelspec/transfer/mooncake/utils.py, angelspec/config/train_config.py, pyproject.toml]
symbols: [launch_mooncake_master, _save_config_snapshot]
upstream: [INDEX.md, contracts/configuration.md]
downstream: [operations/runbook-and-observability.md, architecture/controller-orchestrator.md]
---

# 部署产物、进程拓扑与持久化目录契约

AngelSpec 以 `pip install -e .` 安装为 Python 包（`pyproject.toml:5`、`:35`），无 Docker 镜像与常驻服务端口；运行形态是「driver 进程 + Ray 集群 Actor + Mooncake master 子进程」。本页记录启动脚本、运行期目录树与进程/网络边界，命令速查见 [构建与单测映射](dev-and-test.md)。

## 1. 构建资产清单

| 构建文件（`路径`） | 构建产物 | 注入的关键目录与运行用户约束 |
|---|---|---|
| `pyproject.toml` | `angelspec` 包（`setuptools` 后端） | `[tool.setuptools.packages.find] include = ["angelspec*"]`（`pyproject.toml:35`）；`package-data` 含 `data/eval_prompts/*.jsonl` 与 `config/*.json`（`:39`） |
| `pyproject.toml:41` | `vllm.general_plugins` 插件入口 | `angelspec_eagle3` 绑定 `apply_all`（`:42`） |
| `examples/qwen3-8b-dfly/run.sh` | 单机 8 GPU 训练启动脚本 | 4 训练 + 4 推理（`:24`、`:25`），`TORCHINDUCTOR_CACHE_DIR`（`:16`） |
| `scripts/ops/cluster.sh` | 多节点 Ray 集群启停编排 | 读取 `cluster.env`（`:5`），把 `PYTHONPATH` 注入远端（`:24`） |
| `scripts/ops/cluster.env.example` | 集群变量样例 | 需复制为 `cluster.env` 并编辑，缺文件直接 `exit 2`（`scripts/ops/cluster.sh:6`、`:8`） |
| `tools/patches/` | vLLM / SGLang 运行时补丁 | 由 `apply_all` 注入，见 [高危雷区](pitfalls-and-adr.md) |

## 2. 运行期持久化数据目录树契约（Disk Layout Contract）

> Agent 编写涉及文件读写的逻辑前，必须严格对齐以下层次；`checkpoint_dir` 由 `angelspec/config/train_config.py:994` 从 `output_dir` 推导。

```text
output_dir/
├── checkpoints/                          # 模型权重与优化器状态（save_interval 命中时写）
│   └── epoch_checkpoints/                # epoch checkpoint，按 keep_epoch_checkpoints 清理
├── config_snapshot.yaml                  # load_config(save_snapshot=True) 落盘
├── scratch_draft_model/                  # train_with_decode 时自动创建的草稿 checkpoint
├── logs/                                 # ANGELSPEC_LOG_DIR / setup_file_logging 分角色日志
├── online_dump/                          # online_dump.dump_path：safetensors + manifest.json
│   ├── manifest.json                     # 原子替换写
│   └── sample.safetensors                # HiddenWriter.write
└── eval_cache/                           # 命名评测集隐藏态缓存分片
cache_dir/                              # 默认 ./cache
└── compiled_kernels/                     # TORCHINDUCTOR_CACHE_DIR
```

目录内各文件的权威读写函数与锚点见下方表格；`checkpoint_dir` 由 `angelspec/config/train_config.py:994` 推导，`config_snapshot.yaml` 由 `angelspec/config/train_config.py:879` 写出，`compiled_kernels` 由 `examples/qwen3-8b-dfly/run.sh:16` 指定。

| 目录 / 文件 | 权威写入方（`路径:行号`） | 读取消费方 | 并发与原子性 |
|---|---|---|---|
| `checkpoints/` | `Trainer.save_model`（`angelspec/training/trainer.py:1015`） | `load_checkpoint`（`:1065`） | epoch 保留上限清理（`angelspec/controller/loop.py:184`） |
| `config_snapshot.yaml` | `_save_config_snapshot`（`angelspec/config/train_config.py:879`） | 人工复核 / 续训 | 进程启动时单次写 |
| `online_dump/manifest.json` | `atomic_json`（`angelspec/data/offline.py:134`） | `HiddenDataset`（`:328`） | `writer_lock`（`:30`）跨进程互斥 |
| `sample.safetensors` | `write_safetensors`（`angelspec/data/offline.py:75`） | `HiddenDataset.load`（`:493`） | `_check_receipt`（`:455`）校验 |

## 3. 进程、子进程与外部网络边界

| 边界类型 | 方向与端口/协议 | 调用模块（`路径:行号`） | 安全与超时约束 |
|---|---|---|---|
| driver → Ray 集群 | Ray GCS `ANGELSPEC_RAY_PORT=6379`，worker 端口 `10002-19999` | `scripts/ops/cluster.sh:18`、`:19`、`:20` | `SSH` 使用 `ANGELSPEC_SSH_KEY`（`scripts/ops/cluster.env.example:5`），`StrictHostKeyChecking=no`（`scripts/ops/cluster.sh:42`） |
| Mooncake master 子进程 | `master_server_address`（默认 `localhost:50051`），metadata HTTP `8090` | `launch_mooncake_master`（`angelspec/transfer/mooncake/utils.py:297`）、自动选端口 `:318`、`:337` | 二进制来自 `MOONCAKE_BUILD_DIR`（`angelspec/transfer/mooncake/utils.py:44`）；找不到返回 `None`（`:309`） |
| 训练 Actor 进程组 | `MASTER_ADDR` / `MASTER_PORT` / `WORLD_SIZE` / `RANK` | `angelspec/training/trainer_actor.py:50`、`:51`、`:52`、`:53` | Actor 自行管理 GPU（`angelspec/utils/env.py:64`） |
| 推理引擎 → Mooncake | TCP / RDMA，端口由 master 分配 | `angelspec/transfer/mooncake/store.py:137` | `MC_TCP_BIND_ADDRESS` 固定网卡（`:127`），HTTP 代理必须清空（`:103`） |
| 在线评测服务子进程 | 本地 HTTP，端口由 `EvalEngine` / `_launch_serve` 分配 | `angelspec/controller/online_eval.py:587`、`:634` | `_run(..., timeout=900)`（`angelspec/controller/online_eval.py:722`）强杀 |
| 出向 HuggingFace Hub | HTTPS | `angelspec/config/utils.py:78` | `HF_TOKEN` 经白名单转发（`angelspec/utils/env.py:14`） |
| 入向 | **无监听端口** | — | 全部交互为 CLI 与 Ray 内部 RPC |

## 4. GPU 与节点分配

`create_placement_groups`（`angelspec/ray/placement_group.py:640`）按 training / inference / eval / score 四类角色切 bundle；`examples/qwen3-8b-dfly/run.sh:24`、`:25` 固定单机 `TRAIN_GPUS=4` / `INFERENCE_GPUS=4`，并通过三个点号覆盖注入（`:39`、`:40`、`:41`）。多节点时 `ANGELSPEC_NUM_NODES` / `ANGELSPEC_TRAIN_NODES` / `ANGELSPEC_INFER_NODES`（`scripts/ops/cluster.env.example:14`、`:15`、`:17`）决定角色节点数，`ANGELSPEC_GPUS_PER_NODE=8`（`:10`）。

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

1. 改目录结构：`angelspec/config/train_config.py:994` 的 `checkpoint_dir` 推导 → `angelspec/training/trainer.py:1015` 写入路径 → `angelspec/controller/loop.py:184` 清理策略 → 更新本页目录树与 [配置字典](../contracts/configuration.md)。
2. 改集群脚本：`scripts/ops/cluster.sh:5` 的 `ANGELSPEC_CLUSTER_ENV` → `scripts/ops/cluster.env.example` 变量表 → [配置字典](../contracts/configuration.md) 集群变量段 → 跑 `pytest tests/test_config_backend.py`。
3. 改 Mooncake master 启动：`angelspec/transfer/mooncake/utils.py:297` → `angelspec/train_entry.py:1194` 调用点 → [Mooncake 下游契约](../integrations/downstream/mooncake.md) 连接参数表。
4. 改 GPU 分配：`angelspec/ray/placement_group.py:640` → `examples/qwen3-8b-dfly/run.sh:39` 覆盖键 → [控制器编排](../architecture/controller-orchestrator.md) 的 PG 角色表。
