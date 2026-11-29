---
kind: downstream-contract
scope: mooncake
status: draft
origin: generated
source_paths: [angelspec/transfer/mooncake/eagle_store.py, angelspec/transfer/mooncake/store.py, angelspec/transfer/mooncake/helpers.py, angelspec/config/mooncake_config.py, angelspec/inference/engine/mooncake_hidden_states_connector.py]
symbols: [DraftMooncakeStore, MooncakeHiddenStateStore, calculate_hidden_state_buffer_size, MooncakeConfig, MooncakeHiddenStatesConnector]
upstream: [integrations/index.md, integrations/topology-and-mapping.md]
downstream: []
---

# 下游出向接口契约：Mooncake 分布式张量存储

Mooncake 是推理侧与训练侧之间的 RDMA/TCP 张量中转：推理引擎把目标隐藏态 `put` 进分布式池，仅把 `mooncake_key` 与张量元数据回传控制器，训练 actor 再按同一键 `get` 解包。本仓业务封装位于 `angelspec/transfer/mooncake/eagle_store.py`，传输底座位于 `angelspec/transfer/mooncake/store.py`；契约总图见 [上下游集成总览](../index.md)，字段映射见 [参数组装与映射](../topology-and-mapping.md)。

## 1. 封装定位与连接契约

| 契约项 | 精确值 / 规则 | 源码锚点（`路径:行号`） |
|---|---|---|
| 业务封装文件 | `DraftMooncakeStore`（继承传输底座） | `angelspec/transfer/mooncake/eagle_store.py:161` |
| 模块别名 | `draft_store.py` 把自身 `sys.modules` 指向 `eagle_store`，保证 patch/isinstance 一致 | `angelspec/transfer/mooncake/draft_store.py:6` |
| 底层传输类 | `MooncakeDistributedStore`（mooncake.store） | `angelspec/transfer/mooncake/store.py:26`、`:131` |
| 连接参数 | `local_hostname`、`metadata_server`、`global_segment_size`、`local_buffer_size`、`protocol`、`rdma_devices`、`master_server_addr` | `angelspec/transfer/mooncake/store.py:137` |
| 默认端点 | `metadata_server="http://localhost:8090/metadata"`、`master_server_address="localhost:50051"`、`protocol="tcp"` | `angelspec/config/mooncake_config.py:51`、`:53`、`:56` |
| 公共成功判定 | `store.setup(...)` 返回 `None` 或 `0` 视为成功，非 0 抛 `RuntimeError` | `angelspec/transfer/mooncake/store.py:146` |
| 版本门禁 | 要求 `batch_remove(force=True)`，最低 `mooncake-transfer-engine >= 0.3.10.post1` | `angelspec/transfer/mooncake/store.py:283`、`:300` |
| 缓冲尺寸 | `calculate_hidden_state_buffer_size(max_seq_len, batch_size, hidden_dim, num_aux_layers, safety_margin)` | `angelspec/transfer/mooncake/helpers.py:36` |

## 2. 本仓上游调用方反查表（Who Calls This Wrapper）

| 本仓封装方法 | 上游调用模块与函数 | 所属业务流 | 调用点锚点（`路径:行号`） |
|---|---|---|---|
| `put` | `MooncakeHiddenStatesConnector.save_kv_layer` 保存提取隐藏态 | [隐藏态生成流程](../../business/wf-hidden-state-generation.md) | `angelspec/inference/engine/mooncake_hidden_states_connector.py:465` |
| `get` | `Trainer._iter_batches_from_queue` 取训练批次 | [训练主循环](../../business/wf-training-loop.md) | `angelspec/training/trainer.py:941` |
| `get_into` | `OnlineDumpWriter` 把张量直接读入目标缓冲 | [离线蒸馏流程](../../business/wf-offline-distillation.md) | `angelspec/inference/online_dump.py:148` |
| `exists` | 控制器/训练侧元数据探活 | 通用 | `angelspec/transfer/mooncake/store.py:275` |

## 3. 封装方法总清单

| 序号 | 封装函数签名 | 下游操作 | 读写类型 | 幂等 / 重试 / 单批上限 | 定义锚点（`路径:行号`） |
|---|---|---|---|---|---|
| 1 | `put(key, hidden_states, input_ids, last_hidden_states, target=None)` | `batch_put_from` 多键写入 | 写 | 异步池 `async_put_pool_size`，失败键记 tombstone | `angelspec/transfer/mooncake/eagle_store.py:382` |
| 2 | `get(key, shapes, dtypes, device)` | `batch_get_into` / `batch_get_buffer` | 读 | GPUDirect 失败自动回退 host buffer | `angelspec/transfer/mooncake/eagle_store.py:565` |
| 3 | `get_into(key, tensors)` | 直接反序列化到调用方张量 | 读 | 供在线 dump 使用 | `angelspec/transfer/mooncake/eagle_store.py:725` |
| 4 | `put_usp_shards(...)` | USP 分片写入 | 写 | 分片键带 rank 后缀 | `angelspec/transfer/mooncake/eagle_store.py:290` |
| 5 | `put_kv_cache_chunks(...)` | KV 分块写入 | 写 | 按 block/slot 映射 | `angelspec/transfer/mooncake/eagle_store.py:217` |
| 6 | `flush()` | 等待全部在途 put | 同步栅栏 | 返回键前必调 | `angelspec/transfer/mooncake/eagle_store.py:447` |
| 7 | `remove_tensors(...)` | `batch_remove(force=True)` | 删 | 训练消费后回收 | `angelspec/transfer/mooncake/eagle_store.py:871` |

## 4. 逐方法请求字典与响应解包契约（Full Dict Schemas）

### 4.1 方法契约：`put` → Mooncake `batch_put_from`（`angelspec/transfer/mooncake/eagle_store.py:382-445`）

#### A. 发往下游的组装键表（Outbound Payload Dict）

| 下游键路径 | 类型 | 必填条件 | 默认值 / 固定值 | 值来源与转换逻辑 | 组装行号 |
|---|---|---|---|---|---|
| `{key}_ids` | `int64 Tensor` | 必填 | — | `input_ids` 原张量，经 `_as_storage_dtype` 归一 | `angelspec/transfer/mooncake/eagle_store.py:411` |
| `{key}_hs` | `bf16 Tensor` | `hidden_states is not None` | 不写该键 | 多层隐藏态按最后一维拼接 | `angelspec/transfer/mooncake/eagle_store.py:414` |
| `{key}_tgt` | `bf16 Tensor` | `target is not None` | 不写该键 | 目标 logits 对应张量 | `angelspec/transfer/mooncake/eagle_store.py:418` |
| `{key}_lhs` | `bf16 Tensor` | `last_hidden_states is not None` | 不写该键 | 末层隐藏态 | `angelspec/transfer/mooncake/eagle_store.py:422` |

```json
{
  "shapes": {"input_ids": [2048], "hidden_states": [2048, 12288], "last_hidden_states": [2048, 4096]},
  "dtypes": {"input_ids": "torch.int64", "hidden_states": "torch.bfloat16", "last_hidden_states": "torch.bfloat16"}
}
```

#### B. 返回值与 `get` 解包规则表（Response Unpacking）

| 返回/请求键路径 | 类型 | 判空兜底与转换规则 | 解包行号 |
|---|---|---|---|
| `shapes` | `dict[str, tuple]` | `put` 返回「实际存储后」的形状，调用方必须原样透传给消费者 | `angelspec/transfer/mooncake/eagle_store.py:428` |
| `dtypes` | `dict[str, torch.dtype]` | 与 shapes 成对，缺失时 `get` 用 `HIDDEN_STATES_STORAGE_DTYPE` 兜底 | `angelspec/transfer/mooncake/eagle_store.py:431`、`:598` |
| `shapes["input_ids"]` | `tuple` | `get` 强制 `torch.int64`（忽略透传 dtype） | `angelspec/transfer/mooncake/eagle_store.py:589` |
| `shapes["hidden_states"]` / `["target"]` / `["last_hidden_states"]` | `tuple` | 键存在才追加对应物理键 `_hs`/`_tgt`/`_lhs` | `angelspec/transfer/mooncake/eagle_store.py:592`、`:602`、`:608` |
| `Eagle3TargetOutput` 字段 | dataclass | `tensor_map` 按名回填，缺失字段为 `None` | `angelspec/transfer/mooncake/eagle_store.py:631` |

#### C. 下游错误码拦截与翻译

| 下游错误码 / 条件 | 下游语义 | 本仓转换后的异常 / 兜底返回值 | 代码行号 |
|---|---|---|---|
| `store_full_error_codes=(-200,)` | 分布式池写满 | 按 `store_full_wait_seconds` 等待并重试，超过 `store_full_max_wait_seconds` 才失败 | `angelspec/config/mooncake_config.py:72`、`:73` |
| `get` 取不到键 | 样本尚未就绪 | 抛 `MooncakeSampleUnavailable` | `angelspec/transfer/mooncake/eagle_store.py:60` |
| `setup()` 返回非 0 | 连接失败 | 抛 `RuntimeError`，提示检查 master/metadata 地址 | `angelspec/transfer/mooncake/store.py:146` |
| HTTP 代理污染元数据 PUT | `http=400 -> rc=-200 -> batch_put_from -900` | `setup` 主动 unset `http_proxy`/`https_proxy` 等 6 个变量 | `angelspec/transfer/mooncake/store.py:103` |

## 5. 共变耦合与修改清单（Co-Change Playbook）

- **给 `put` 新增张量键**：改 `angelspec/transfer/mooncake/eagle_store.py:411` 键拼装 → 同步 `:428` shapes/dtypes 子字典 → 核对 `:587` `get` 键列表与 `:631` `Eagle3TargetOutput` 字段 → 更新推理引擎返回字典（`angelspec/inference/engine/sgl_engine.py:490`）→ 更新 [参数组装与映射](../topology-and-mapping.md) → 跑 `pytest tests/test_mooncake_put_retry.py`。
- **改连接参数**：`angelspec/config/mooncake_config.py:30` 的 `MooncakeConfig` → `angelspec/transfer/mooncake/store.py:137` 的 `setup` 调用 → `angelspec/controller/setup.py:32` 的 `build_mooncake_config` → [配置字典](../../contracts/configuration.md) 的 `MOONCAKE_*` 全表 → 跑 `pytest tests/test_mooncake_tombstone.py`。
- **特殊协议陷阱**：`local_hostname` 在 driver 侧烘焙后会带到远端 actor，`angelspec/transfer/mooncake/store.py:81` 强制按本节点 IP 覆写；`protocol="rdma"` 且 `device_name` 为空时 `:69` 仅告警并使用自动发现，混合 IB 子网可能失败。
