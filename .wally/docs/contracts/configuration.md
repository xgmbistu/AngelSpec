---
kind: config-dict
scope: configuration
status: draft
origin: generated
source_paths: [angelspec/utils/env.py, angelspec/config/mooncake_config.py, angelspec/utils/logging.py, scripts/ops/cluster.env.example, angelspec/transfer/mooncake/store.py, angelspec/inference/engine/sgl_engine.py]
symbols: [get_angelspec_env_vars, _ANGELSPEC_ENV_KEYS, MooncakeConfig, _get_logger_level, _configure_usp_sharded_mooncake_env]
upstream: [INDEX.md, overview/system-architecture.md]
downstream: [operations/deployment-and-runtime.md]
---

# 配置项、环境变量与动态开关全集

本页 100% 汇总源码中 `os.getenv` / `os.environ` 的读取点与全仓运行时开关，并记录覆盖优先级链。结构化 YAML 字段字典见 [配置 Schema](api/config-schema.md)，集群样例见 [部署与运行时](../operations/deployment-and-runtime.md)。

## 1. 配置覆盖优先级链

`单次 CLI 点号覆盖` > `进程环境变量（os.getenv / runtime_env.env_vars）` > `YAML 结构化配置 + 打包默认` > `代码硬编码默认值`。解析入口 `angelspec/config/train_config.py:893`（`load_config`）与 `:957`（`config_to_flat_args`）；`MooncakeConfig` 另有 `from_flat_args`（`angelspec/config/mooncake_config.py:117`）与 `from_env`（`:226`）两条旁路，`export_env`（`:183`）把配置回写进程环境，`from_env` 的 `MOONCAKE_*` 优先级见第 2 节。

## 2. 进程环境变量全集（100% 扫描 `getenv` / `environ`）

### 2.1 Ray Actor 转发的通用白名单（`_ANGELSPEC_ENV_KEYS`，46 项）

`angelspec/utils/env.py:7` 定义白名单，`get_angelspec_env_vars`（`:75`）在 `:92` 仅转发当前进程已存在的项。以下按用途分组，全部字面来自 `angelspec/utils/env.py:8-51`：

| 用途 | 环境变量名 | 默认值 / 处理 | 读取锚点（`路径:行号`） |
|---|---|---|---|
| 线程与数学库 | `MKL_NUM_THREADS`、`OMP_NUM_THREADS`、`OPENBLAS_NUM_THREADS` | 未设置时 `setdefault(..., "8")`（`:89`、`:90`）；集群样例显式设 `1` | `angelspec/utils/env.py:8`、`:9`、`:10`、`scripts/ops/cluster.env.example:28` |
| CUDA / 编译 | `CUDA_LAUNCH_BLOCKING`、`TORCHINDUCTOR_FX_GRAPH_CACHE`、`ANGELSPEC_FLASH_ATTN_OPT_LEVEL` | 原样转发；`TORCHINDUCTOR_CACHE_DIR` 被**刻意排除**（`:4` 注释，避免 NFS 跨节点缓存损坏） | `angelspec/utils/env.py:11`、`:33`、`:49` |
| 网络接口 | `GLOO_SOCKET_IFNAME`、`NCCL_SOCKET_IFNAME`、`TP_SOCKET_IFNAME`、`NCCL_IB_*`（8 项）、`NCCL_DEBUG`、`NCCL_DEBUG_SUBSYS`、`NCCL_NET_GDR_LEVEL`、`NCCL_DMABUF_ENABLE`、`NCCL_P2P_DISABLE`、`NCCL_IB_DISABLE` | 原样转发 | `angelspec/utils/env.py:12`、`:16-28`、`:47` |
| HF 凭据与缓存 | `HF_HOME`、`HF_TOKEN` | 原样转发；`HF_TOKEN` 禁止写日志/文档 | `angelspec/utils/env.py:13`、`:14` |
| Mooncake | `MC_LOG_LEVEL`、`ANGELSPEC_KV_SEGREGATE_CACHE_ONLY`、`ANGELSPEC_KV_DIAG` | 原样转发 | `angelspec/utils/env.py:15`、`:39`、`:40` |
| SGLang | `SGLANG_ALLOW_OVERWRITE_LONGER_CONTEXT_LEN`、`SGLANG_DISABLE_CUDNN_CHECK`、`SGLANG_VLM_CACHE_SIZE_MB` | 原样转发 | `angelspec/utils/env.py:29`、`:30`、`:31` |
| 心跳与分块 | `TORCH_NCCL_HEARTBEAT_TIMEOUT_SEC`、`ANGELSPEC_MTP_LOSS_CHUNK`、`ANGELSPEC_DSA_INDEXER_QUERY_CHUNK`、`ANGELSPEC_DFLASH_LOSS_CHUNK` | 原样转发 | `angelspec/utils/env.py:32`、`:36`、`:37`、`:38` |
| 日志与目录 | `ANGELSPEC_LOG_DIR`、`ANGELSPEC_LOG_LEVEL` | `ANGELSPEC_LOG_LEVEL` 默认 `"INFO"` | `angelspec/utils/env.py:35`、`:34`、`angelspec/utils/logging.py:32` |
| 宿主环境 | `LD_LIBRARY_PATH`、`LD_PRELOAD`、`PATH`、`PYTHONPATH`、`no_proxy`、`NO_PROXY`、`MODELOPT_MAX_TOKENS_PER_EXPERT`、`CUTE_DSL_CACHE_DIR`、`EP_SUPPRESS_NCCL_CHECK`、`FLASHINFER_DISABLE_VERSION_CHECK` | 原样转发；`EP_SUPPRESS_NCCL_CHECK` 与 `FLASHINFER_DISABLE_VERSION_CHECK` 又被 `:57` 强制设为 `"1"` | `angelspec/utils/env.py:16`、`:41-51`、`:57` |

### 2.2 强制默认与设备可见性（`angelspec/utils/env.py:57`、`:64`）

| 环境变量名 | 代码默认值 | 控制行为 | 锚点（`路径:行号`） |
|---|---|---|---|
| `EP_SUPPRESS_NCCL_CHECK` | `"1"` | 避免 deep_ep 导入期 `check_nccl_so()` 抛 TypeError 破坏 vLLM fused-MoE | `angelspec/utils/env.py:58`、`:54` |
| `FLASHINFER_DISABLE_VERSION_CHECK` | `"1"` | 关闭 FlashInfer 版本校验 | `angelspec/utils/env.py:59` |
| `RAY_EXPERIMENTAL_NOSET_*_VISIBLE_DEVICES`（7 项） | 全部 `"1"` | 阻止 Ray 覆写各加速器 `*_VISIBLE_DEVICES`，由 Actor 自行管理 GPU | `angelspec/utils/env.py:64`、`:88` |
| `http_proxy` / `https_proxy` / `HTTP_PROXY` / `HTTPS_PROXY` / `all_proxy` / `ALL_PROXY` | 全部置空串 | 保证 Mooncake 元数据 PUT 走内网 IP | `angelspec/utils/env.py:96`、`angelspec/transfer/mooncake/store.py:103` |

### 2.3 Mooncake 专属环境变量（`MooncakeConfig.from_env`）

`angelspec/config/mooncake_config.py:226` 的 `from_env` 起逐个 `os.getenv` 读取；`export_env`（`:183`）在 `:190-215` 把配置回写到进程环境，`apply_env_defaults`（`:217`）只补 `MC_STORE_MEMCPY` 进程默认值。

| 环境变量名 | 代码默认值 | 控制行为 | 读取锚点（`路径:行号`） |
|---|---|---|---|
| `MOONCAKE_MASTER_HOST` | `"localhost"` | master 主机 | `angelspec/config/mooncake_config.py:228` |
| `MOONCAKE_MASTER_PORT` | `"50051"` | master 端口 | `angelspec/config/mooncake_config.py:229` |
| `MOONCAKE_METADATA_PORT` | `"8090"` | 元数据端口 | `angelspec/config/mooncake_config.py:230` |
| `MOONCAKE_STORE_FULL_WAIT_SECONDS` | `0.5` | 写满重试间隔 | `angelspec/config/mooncake_config.py:231` |
| `MOONCAKE_STORE_FULL_LOG_INTERVAL_SECONDS` | `5.0` | 写满日志节流 | `angelspec/config/mooncake_config.py:233` |
| `MOONCAKE_STORE_FULL_MAX_WAIT_SECONDS` | `0.0` | 写满最长等待（0 表示无限） | `angelspec/config/mooncake_config.py:236` |
| `MOONCAKE_GET_RETRY_WAIT_SECONDS` | `0.5` | get 重试间隔 | `angelspec/config/mooncake_config.py:238` |
| `MOONCAKE_GET_RETRY_LOG_INTERVAL_SECONDS` | `10.0` | get 日志节流 | `angelspec/config/mooncake_config.py:240` |
| `MOONCAKE_GET_RETRY_MAX_WAIT_SECONDS` | `60.0` | get 最长等待 | `angelspec/config/mooncake_config.py:243` |
| `MOONCAKE_MAX_SEQ_LEN` | `8192` | 缓冲尺寸计算 | `angelspec/config/mooncake_config.py:245` |
| `MOONCAKE_HIDDEN_DIM` | `4096` | 缓冲尺寸计算 | `angelspec/config/mooncake_config.py:246` |
| `MOONCAKE_NUM_AUX_LAYERS` | `3` | 辅助层数（DFlash 5 / DFlare 9） | `angelspec/config/mooncake_config.py:247` |
| `MOONCAKE_HOST_BUFFER_SIZE` / `MOONCAKE_ASYNC_PUT_POOL_SIZE` | 无默认 | 可选覆盖 | `angelspec/config/mooncake_config.py:249`、`:252` |
| `MOONCAKE_LOCAL_HOSTNAME` | `"localhost"` | 节点绑定 IP；`setup` 会按实际节点 IP 覆写 | `angelspec/config/mooncake_config.py:256`、`angelspec/transfer/mooncake/store.py:81`、`:92` |
| `MOONCAKE_METADATA_SERVER` / `MOONCAKE_MASTER_SERVER` | 由 host/port 推导 | 端点地址 | `angelspec/config/mooncake_config.py:257`、`:261` |
| `MOONCAKE_GLOBAL_SEGMENT_SIZE` | `4GB`（字节） | 贡献给分布式池的内存 | `angelspec/config/mooncake_config.py:265` |
| `MOONCAKE_LOCAL_BUFFER_SIZE` | `512MB`（字节） | 接收缓冲 | `angelspec/config/mooncake_config.py:267` |
| `MOONCAKE_PROTOCOL` / `MOONCAKE_DEVICE_NAME` | `"tcp"` / `""` | 传输协议与 RDMA 设备 | `angelspec/config/mooncake_config.py:270`、`:271` |
| `MOONCAKE_ENABLE_GPU_DIRECT` / `MOONCAKE_ENABLE_HARD_PIN` | `"0"` | GPUDirect / 硬钉住开关 | `angelspec/config/mooncake_config.py:272`、`:279` |
| `MC_TCP_BIND_ADDRESS` | 节点 IP | 固定传输引擎 RPC 套接字网卡 | `angelspec/transfer/mooncake/store.py:127` |
| `MC_STORE_MEMCPY` | `"0"`（enable_gpu_direct 时） | 关闭 store memcpy 优化 | `angelspec/config/mooncake_config.py:223` |

### 2.4 运行时注入与集群样例变量

| 环境变量名 | 默认值 / 来源 | 控制行为 | 锚点（`路径:行号`） |
|---|---|---|---|
| `ANGELSPEC_USP_SHARDED_MOONCAKE` / `ANGELSPEC_USP_SP_SIZE` / `ANGELSPEC_USP_RING_SIZE` / `ANGELSPEC_USP_TTT_LENGTH` / `ANGELSPEC_USP_MAX_SEQ_LENGTH` | 仅 `attention_backend=="usp"` 时注入 | USP 分片 Mooncake 参数 | `angelspec/inference/engine/sgl_engine.py:67`、`:76`、`:80-87` |
| `MASTER_ADDR` / `MASTER_PORT` / `WORLD_SIZE` / `RANK` | 进程组初始化时写入 | 分布式训练通信 | `angelspec/training/trainer_actor.py:50`、`:51`、`:52`、`:53` |
| `LOCAL_RANK` | `setup_gpu` 写入 | 节点本地 GPU id | `angelspec/ray/ray_actor.py:88` |
| `CUDA_VISIBLE_DEVICES` | 由 PG 分配 / run.sh 设置 | 可见 GPU | `examples/qwen3-8b-dfly/run.sh:13`、`angelspec/inference/engine/vllm_engine.py:472` |
| `WANDB_MODE` / `SWANLAB_MODE` | `args.wandb_mode` / `args.swanlab_mode` | 离线追踪模式 | `angelspec/utils/wandb.py:66`、`angelspec/utils/swanlab.py:167` |
| `SGLANG_BLOCK_NONZERO_RANK_CHILDREN` | `"0"` | SGLang decode 子进程 | `angelspec/inference/engine/sgl_engine.py:319` |
| `CUBLAS_WORKSPACE_CONFIG` | `":4096:8"` | MTP OPD 确定性 | `angelspec/training/mtp_opd_trainer.py:101` |
| `ANGELSPEC_ROOT` / `ANGELSPEC_HOSTFILE` / `ANGELSPEC_PYTHON` / `ANGELSPEC_SSH_USER` / `ANGELSPEC_SSH_KEY` | 集群样例 | 集群编排路径与登录 | `scripts/ops/cluster.env.example:1`、`:2`、`:3`、`:4`、`:5` |
| `ANGELSPEC_RAY_PORT` / `ANGELSPEC_RAY_MIN_WORKER_PORT` / `ANGELSPEC_RAY_MAX_WORKER_PORT` | `6379` / `10002` / `19999` | Ray 端口区间 | `scripts/ops/cluster.env.example:6`、`:7`、`:8`、`scripts/ops/cluster.sh:18`、`:19`、`:20` |
| `ANGELSPEC_CPUS_PER_NODE` / `ANGELSPEC_GPUS_PER_NODE` / `ANGELSPEC_OBJECT_STORE_MEMORY` | `16` / `8` / `200000000000` | 集群资源 | `scripts/ops/cluster.env.example:9`、`:10`、`:11` |
| `ANGELSPEC_DEFAULT_CONFIG` | `configs/vllm_hy_v4_flash_dfly2_256k.yaml` | 默认配置 | `scripts/ops/cluster.env.example:12`、`scripts/ops/cluster.sh:24` |
| `ANGELSPEC_NUM_NODES` / `ANGELSPEC_TRAIN_NODES` / `ANGELSPEC_INFER_NODES` | `4` / `2` / `2` | 节点角色分配 | `scripts/ops/cluster.env.example:14`、`:15`、`:17` |
| `ANGELSPEC_CLUSTER_ENV` | 默认同目录 `cluster.env` | 集群 env 文件路径 | `scripts/ops/cluster.sh:5` |
| `TORCHINDUCTOR_CACHE_DIR` | `run.sh` 设为 `cache/compiled_kernels` | 编译内核缓存 | `examples/qwen3-8b-dfly/run.sh:16` |
| `PYTHONPATH` / `LD_LIBRARY_PATH` / `NCCL_SOCKET_IFNAME` / `GLOO_SOCKET_IFNAME` | 集群样例显式设置 | 库路径与网卡 | `scripts/ops/cluster.env.example:24`、`:25`、`:26`、`:27` |

### 2.5 运行期注入、校验脚本与测试专属变量

下列 12 个键由引擎进程、校验脚本或单测直接读写，属 `getenv` / `environ` 扫描的补充集合，全部登记无省略：

| 环境变量名 | 默认值 / 来源 | 控制行为 | 读取锚点（`路径:行号`） |
|---|---|---|---|
| `ANGELSPEC_MTP_MOE_REFERENCE` | `"0"` | MTP MoE 回退到逐专家参考循环 | `angelspec/models/draft/mtp.py:1051` |
| `ANGELSPEC_VLLM_ENGINE_DRIVER` | `"1"`（driver 进程设置） | 标识 vLLM driver 进程，worker 侧据此跳过补丁 | `angelspec/inference/engine/vllm_engine.py:183`、`angelspec/inference/engine/vllm_runtime_patch.py:61` |
| `ANGELSPEC_VLLM_HS_CHUNK_TOKENS` | `"16384"` | 隐藏态分块 token 数 | `angelspec/inference/engine/vllm_engine.py:747`、`angelspec/inference/engine/mooncake_hidden_states_connector.py:207` |
| `MOONCAKE_BUILD_DIR` | 无默认 | 定位 mooncake_master 二进制 | `angelspec/transfer/mooncake/utils.py:43`、`:44` |
| `RAY_ADDRESS` | `"auto"` | Ray 集群地址；显式设置时禁止回退本地实例 | `angelspec/ray/placement_group.py:317`、`:328` |
| `VLLM_BATCH_INVARIANT` | 需为 `"1"` | OPD prefill/verify 的前置要求，未开抛 `ValueError` | `angelspec/inference/engine/mtp_opd_engine.py:37`、`:38`、`angelspec/inference/engine/dfly_opd_engine.py:51` |
| `VLLM_PRECISION_MODE` | `"HF"` | 评测/推理精度模式 | `angelspec/controller/online_eval.py:134`、`angelspec/inference/engine/eval_engine.py:79`、`angelspec/inference/engine/vllm_engine.py:299` |
| `VLLM_RAY_EXTRA_ENV_VARS_TO_COPY` | 逗号分隔键名 | 由 driver 注入 ray worker 的额外变量 | `angelspec/inference/engine/vllm_engine.py:203`、`:206` |
| `VLLM_ALLOW_INSECURE_SERIALIZATION` | `"1"` | 捕获一致性校验脚本启用非安全序列化 | `scripts/hy_v4_flash_capture_parity.py:210` |
| `VLLM_PLUGINS` | `""`（校验脚本清空） | 校验时禁用外部插件 | `scripts/hy_v4_flash_capture_parity.py:208` |
| `ANGELSPEC_HY4_TARGET` | 测试必填 | 指向 Hy4 checkpoint，控制导出用例是否跳过 | `tests/test_export_dfly_to_target.py:276`、`:280` |
| `VLLM_ENGINE_READY_TIMEOUT_S` | `"4800"`（测试断言值） | vLLM 引擎就绪超时（秒） | `tests/test_vllm_pp_hidden_states.py:209`、`:215` |

以上键与 2.1–2.4 节合计构成源码中 `os.getenv` / `os.environ` 读取点的 100% 收录；`ANGELSPEC_HY4_TARGET` 与 `VLLM_ENGINE_READY_TIMEOUT_S` 仅在测试代码出现，不参与训练运行态配置。

## 3. 动态运行时 / 单实例策略开关表

| 所属配置域 | 配置键（Key） | 默认值 | 允许取值范围 | 生效时机与副作用 | 读写校验锚点（`路径:行号`） |
|---|---|---|---|---|---|
| `inference` | `inference_engine_type` | `"hf"`（代码）/ `"sgl"`（YAML） | `hf` / `sgl` / `vllm` | 决定 factory 分支 | `angelspec/config/inference_config.py:139`、`angelspec/inference/factory.py:111` |
| `inference` | `inference_ft_enabled` / `inference_quarantine_max_consec_failures` | `True` / `3` | bool / int | 引擎容错隔离阈值 | `angelspec/config/inference_config.py:141`、`:143` |
| `inference` | `inference_buffer_threshold` | `32` | int | 补池阻塞阈值 | `angelspec/config/inference_config.py:138` |
| `mooncake` | `enable_gpu_direct` / `enable_hard_pin` | `False` / `False` | bool | GPUDirect 与 ReplicateConfig | `angelspec/config/mooncake_config.py:59`、`:61` |
| `mooncake` | `store_full_error_codes` | `(-200,)` | tuple[int] | 写满重试判定 | `angelspec/config/mooncake_config.py:72` |
| `mooncake` | `kv_lease_ttl_s` | `5.0` | float | 仅 master lease TTL，不用于删除计时 | `angelspec/config/mooncake_config.py:79` |
| `logging` | `report_to` | `"none"` | `none` / `wandb` / `swanlab` / `tensorboard` | 追踪后端选择 | `configs/default.yaml:49` |
| `training` | `gradient_checkpointing` | 由 `_draft_is_mtp` 推导 | bool | MTP 默认开 | `angelspec/train_entry.py:194` |
| `training` | `usp_local_shard` / `sp_leader_mooncake_fetch` | 由 `_resolve_default_flags` 推导 | bool | 必须在控制器创建前定稿 | `angelspec/train_entry.py:179`、`:187`、`:192` |

## 4. 下游服务端点与凭据安全规则

| 下游目标 | 地址/模型配置来源 | 凭据存储与脱敏规则 | 未配置时的默认回退行为 | 源码锚点（`路径:行号`） |
|---|---|---|---|---|
| Mooncake master / metadata | `MooncakeConfig.master_server_address`、`metadata_server` | 无凭据；代理变量必须清空 | 默认 `localhost:50051` / `http://localhost:8090/metadata` | `angelspec/config/mooncake_config.py:52`、`:53`、`angelspec/transfer/mooncake/store.py:103` |
| HuggingFace Hub | `target_model_path` + `HF_HOME` | `HF_TOKEN` 经白名单转发，不明文落库/回显/写日志 | 使用本地缓存或匿名访问 | `angelspec/utils/env.py:13`、`:14` |
| W&B / SwanLab | `wandb_host` / `swanlab_host` | `_SECRET_ARGS` 脱敏集合 | `report_to=none` 时完全不初始化 | `angelspec/utils/swanlab.py:43`、`configs/default.yaml:49` |
| vLLM / SGLang | `extra_args` + `vllm_env_vars` | 无密钥；`vllm_env_vars` 透传到 ray worker `runtime_env` | 使用各自 SDK 默认端点 | `angelspec/inference/factory.py:60`、`angelspec/config/inference_config.py:128` |

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

1. 新增 Actor 环境变量：`angelspec/utils/env.py:7` 白名单 → `:57` 强制默认（若需） → `:96` 代理清空例外核对 → [Ray 下游契约](../integrations/downstream/ray.md) → 跑 `pytest tests/test_config_backend.py`。
2. 新增 Mooncake 环境变量：`angelspec/config/mooncake_config.py:226` 的 `from_env` → `:183` 的 `export_env` 回写 → `:217` 的 `apply_env_defaults` 默认值 → [Mooncake 下游契约](../integrations/downstream/mooncake.md) → 跑 `pytest tests/test_mooncake_put_retry.py`。
3. 改集群样例：`scripts/ops/cluster.env.example` → `scripts/ops/cluster.sh:5` 的 `ANGELSPEC_CLUSTER_ENV` 解析 → [部署与运行时](../operations/deployment-and-runtime.md) 的集群变量表。
4. 改日志级别：`angelspec/utils/logging.py:32` → 核对 `angelspec/utils/env.py:35` 白名单转发 → 更新 [排障 Runbook](../operations/runbook-and-observability.md) 的日志信号。
