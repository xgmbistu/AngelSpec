---
kind: downstream-contract
scope: ray
status: draft
origin: generated
source_paths: [angelspec/ray/ray_actor.py, angelspec/ray/placement_group.py, angelspec/ray/train_group.py, angelspec/utils/env.py, angelspec/training/trainer_actor.py, angelspec/controller/setup.py]
symbols: [RayActor, create_placement_groups, allocate_train_group, RayTrainGroup, get_angelspec_env_vars, AsyncTrainingController]
upstream: [integrations/index.md, architecture/controller-orchestrator.md]
downstream: [architecture/inference-engine.md, architecture/training-core-engine.md]
---

# 下游出向接口契约：Ray 分布式运行时

Ray 是本仓全部进程编排的底座：所有控制器、训练 actor、推理引擎、在线 dump writer 都是 `ray.remote` Actor，通过 placement group 分配 GPU、通过 `ObjectRef` 传递张量与状态。本仓封装集中在 `angelspec/ray/` 与 `angelspec/utils/env.py`；组件拓扑见 [控制器编排](../../architecture/controller-orchestrator.md)，外部依赖清单见 [上下游集成总览](../index.md)。

## 1. 封装定位与连接契约

| 契约项 | 精确值 / 规则 | 源码锚点（`路径:行号`） |
|---|---|---|
| Actor 基类 | `RayActor`（`get_node_ip` / `find_free_port` / `setup_gpu` / `setup_master`） | `angelspec/ray/ray_actor.py:56`、`:60`、`:65`、`:74`、`:91` |
| 节点亲和 | `NodeAffinitySchedulingStrategy(node_id=..., soft=False)` | `angelspec/ray/ray_actor.py:32`、`:50` |
| PG 创建入口 | `create_placement_groups(args)` 返回按角色分组的 bundle | `angelspec/ray/placement_group.py:640` |
| 训练组创建 | `allocate_train_group` → `RayTrainGroup` | `angelspec/ray/placement_group.py:766`、`:777` |
| Ray 初始化 | `_ensure_ray_initialized` 惰性建连，`_wait_for_gpu_resources` 轮询等待 GPU | `angelspec/ray/placement_group.py:312`、`:350` |
| 运行时环境 | `runtime_env={"env_vars": get_angelspec_env_vars()}` | `angelspec/controller/setup.py:71`、`angelspec/utils/env.py:75` |
| 公共成功判定 | `ray.get(init_refs)` 全部返回且训练结果集合唯一 | `angelspec/train_entry.py:1300` |

## 2. 本仓上游调用方反查表（Who Calls This Wrapper）

| 本仓封装方法 | 上游调用模块与函数 | 所属业务流 | 调用点锚点（`路径:行号`） |
|---|---|---|---|
| `create_placement_groups` | `run_training` 步骤 3 | [启动装配](../../overview/system-architecture.md) | `angelspec/train_entry.py:1193` |
| `allocate_train_group` | `run_training` 步骤 7 | [启动装配](../../overview/system-architecture.md) | `angelspec/train_entry.py:1232` |
| `AsyncTrainingController.options(...).remote` | `run_training` 步骤 1 | [训练主循环](../../business/wf-training-loop.md) | `angelspec/train_entry.py:1161` |
| `create_inference_manager` | `setup_async_training_with_engines` | [训练主循环](../../business/wf-training-loop.md) | `angelspec/controller/setup.py:176`、`:181` |
| `ray.get_actor` / writer 挂载 | `attach_online_dump_writer` | [离线蒸馏流程](../../business/wf-offline-distillation.md) | `angelspec/controller/setup.py:121` |

## 3. 封装方法总清单

| 序号 | 封装函数签名 | 下游目标 | 读写类型 | 备注 | 定义锚点（`路径:行号`） |
|---|---|---|---|---|---|
| 1 | `RayActor.setup_gpu(base_gpu_id=None)` | `torch.cuda.set_device` + `LOCAL_RANK` | 初始化 | 物理 GPU id 转节点本地 id | `angelspec/ray/ray_actor.py:74`、`:86` |
| 2 | `RayActor.setup_master(...)` | `MASTER_ADDR`/`MASTER_PORT` | 初始化 | 端口随机取 `10000-11000` | `angelspec/ray/ray_actor.py:91`、`:102` |
| 3 | `create_placement_groups(args)` | `ray.util.placement_group` | 装配 | training/inference/eval/score 四类角色 | `angelspec/ray/placement_group.py:640` |
| 4 | `RayTrainGroup.async_init(...)` | `TrainerActor.init.remote` 扇出 | 装配 | 返回 `ObjectRef` 列表并行等待 | `angelspec/ray/train_group.py:121` |
| 5 | `RayTrainGroup.train_from_queue(step, num_batches)` | 训练 actor 同步训练 | 写 | driver 侧阻塞等待 | `angelspec/ray/train_group.py:131` |
| 6 | `get_angelspec_env_vars()` | `runtime_env.env_vars` | 装配 | 白名单转发 + 强制默认 + 清空代理 | `angelspec/utils/env.py:75`、`:88`、`:91`、`:96` |
| 7 | `placement_group_node_ips(pg, bundle_indices)` | `ray.nodes()` | 读 | 供 dump writer 定位节点 | `angelspec/ray/placement_group.py:249` |

## 4. 逐方法请求字典与响应解包契约（Full Dict Schemas）

### 4.1 方法契约：`AsyncTrainingController.options(...).remote`（`angelspec/train_entry.py:1161-1164`）

#### A. 发往下游的组装字典表（Outbound Payload Dict）

| 下游字典键路径 | 类型 | 必填条件 | 默认值 / 固定值 | 值来源与转换逻辑 | 组装行号 |
|---|---|---|---|---|---|
| `runtime_env.env_vars` | `dict[str,str]` | 必填 | `get_angelspec_env_vars()` | 见下方 4.2 展开 | `angelspec/train_entry.py:1162` |
| `scheduling_strategy` | `NodeAffinitySchedulingStrategy` | 必填 | `node_id=driver_node_id, soft=False` | `ray.get_runtime_context().get_node_id()` | `angelspec/train_entry.py:1160`、`:1163` |
| `num_cpus` / `num_gpus` | `int` | 按角色 | 控制器 0 GPU，训练/推理按 PG bundle | 由 `angelspec/ray/placement_group.py:170` 的 `_build_custom_bundles` 决定 | `angelspec/ray/placement_group.py:215` |
| `resources["node:" + ip]` | `float` | dump writer 指定节点时 | `0.001` | 仅在线 dump writer 使用 | `angelspec/controller/setup.py:143` |

### 4.2 `get_angelspec_env_vars()` 返回的完整字典（`angelspec/utils/env.py:75-98`）

| 返回字典键 | 类型 | 默认值 / 规则 | 组装行号 |
|---|---|---|---|
| `RAY_EXPERIMENTAL_NOSET_*_VISIBLE_DEVICES`（7 项） | `str` | 全部 `"1"`，阻止 Ray 覆写设备可见性 | `angelspec/utils/env.py:64`、`:88` |
| `OMP_NUM_THREADS` / `MKL_NUM_THREADS` / `OPENBLAS_NUM_THREADS` | `str` | `setdefault(..., "8")` | `angelspec/utils/env.py:89`、`:90` |
| `EP_SUPPRESS_NCCL_CHECK` / `FLASHINFER_DISABLE_VERSION_CHECK` | `str` | `"1"` 强制开启 | `angelspec/utils/env.py:57`、`:91` |
| `_ANGELSPEC_ENV_KEYS` 白名单项（46 项） | `str` | 仅当前进程已存在才转发 | `angelspec/utils/env.py:7`、`:92` |
| `http_proxy` / `https_proxy` / `HTTP_PROXY` / `HTTPS_PROXY` / `all_proxy` / `ALL_PROXY` | `str` | 全部置空串 | `angelspec/utils/env.py:96` |

#### B. 返回解包与错误翻译

| 下游返回 / 条件 | 本仓处理 | 源码锚点 |
|---|---|---|
| `ObjectRef` | `timer.wait(...)` 统一 `ray.get`，超时抛 `ray.exceptions.GetTimeoutError` | `angelspec/train_entry.py:1277` |
| 训练 actor 初始化结果集合 | `assert len(set(train_results)) == 1` 保证各 rank 一致 | `angelspec/train_entry.py:1300` |
| Actor init 超时 | 按 training/inference/eval/score 分组打印 ready 计数后重抛 | `angelspec/train_entry.py:1284` |
| `MASTER_ADDR`/`WORLD_SIZE`/`RANK` | 训练 actor 进程组内注入 | `angelspec/training/trainer_actor.py:50`、`:52`、`:53` |

## 5. 共变耦合与修改清单（Co-Change Playbook）

- **改 Actor 环境**：`angelspec/utils/env.py:7` 白名单 → `:57` 强制默认 → `:96` 代理清空 → 核对 `angelspec/transfer/mooncake/store.py:103` 的进程级 unset → [配置字典](../../contracts/configuration.md) → 跑 `pytest tests/test_config_backend.py`。
- **改 PG 角色切分**：`angelspec/ray/placement_group.py:640` → `angelspec/inference/factory.py:98` 的引擎装配 → `angelspec/train_entry.py:1193` 调用点 → 更新 [部署与运行时](../../operations/deployment-and-runtime.md) GPU 分配表。
- **改训练组门面**：`angelspec/ray/train_group.py:121` 初始化扇出 → `angelspec/training/trainer_actor.py:50` 进程组环境变量 → 跑 `pytest tests/test_hsdp_grad_parity.py`。
- **特殊协议陷阱**：`RAY_EXPERIMENTAL_NOSET_*` 系列键（`angelspec/utils/env.py:64`）必须保持 `"1"`，否则 Ray 会接管 `CUDA_VISIBLE_DEVICES` 导致多 Actor 抢占同一张卡；`TORCHINDUCTOR_CACHE_DIR` 被刻意排除在转发白名单外（`:4` 注释），避免跨节点 NFS 上的 triton 内核缓存损坏。
