---
kind: operations
scope: pitfalls-and-adr
status: draft
origin: generated
source_paths: [angelspec/models/draft/auto.py, angelspec/data/offline.py, angelspec/inference/engine/vllm_runtime_patch.py, angelspec/config/train_config.py, angelspec/models/draft/llama3_eagle.py, angelspec/config/inference_config.py]
symbols: [AutoEagle3DraftModel, _legacy_file_aliases, LEGACY_FORMAT, apply_all, _normalize_legacy_backend, _PREFIXED_SECTIONS]
upstream: [INDEX.md, overview/system-architecture.md]
downstream: [operations/boundary.md, contracts/error-codes.md]
---

# 关键架构决策（ADR）、修改高危雷区与存量死路径警示

本页汇总决定本仓代码结构的硬性权衡，以及 Agent 修改时极易误踩的隐式耦合与**存量未挂载历史代码**。排查异常时配合 [排障 Runbook](runbook-and-observability.md)，错误信息配合 [错误码字典](../contracts/error-codes.md)。

## 1. 核心架构决策与不可违背的工程约束（Key ADRs）

| 编号 | 决策主题 | 核心实现机制与源码锚点 | Agent 修改时必须遵守的硬约束 |
|---|---|---|---|
| `ADR-01` | 推理与训练进程组分离 | 隐藏态经 Mooncake 中转而非直传（`angelspec/transfer/mooncake/eagle_store.py:382`、`:565`） | 禁止在训练侧直接加载目标模型权重；不得绕过 `mooncake_key` 直传张量 |
| `ADR-02` | 7 种草稿架构共用一条管线 | `AutoDraftModel` / `AutoDraftModelConfig` 双注册表（`angelspec/models/draft/auto.py:41`、`:110`） | 新增架构必须双表登记 + SDK 导出 + 打包 config，缺一即加载失败 |
| `ADR-03` | 结构化配置 → 扁平 Namespace | `load_config`（`angelspec/config/train_config.py:893`）+ `config_to_flat_args`（`:957`） | 禁止在 YAML 里定义 `_PREFIXED_SECTIONS`（`:946`）未登记的子节前缀 |
| `ADR-04` | vLLM 通过插件注入而非 fork | `vllm.general_plugins` → `apply_all`（`angelspec/inference/engine/vllm_runtime_patch.py:1823`） | 改 vLLM 行为优先加 `apply_*` 补丁，禁止硬改 vLLM 源码；补丁顺序有依赖 |
| `ADR-05` | 扁平模块、无 Web 层 | 包发现 `include = ["angelspec*"]`（`pyproject.toml:35`） | 禁止引入分层框架或新增常驻服务端口 |
| `ADR-06` | 离线资产原子写 + digest 校验 | `writer_lock` + `atomic_json` + `_check_receipt`（`angelspec/data/offline.py:30`、`:134`、`:455`） | 禁止直接覆盖 manifest.json 或跳过 receipt 校验 |

## 2. 修改高危雷区与隐式耦合表（Danger Zones & Hidden Couplings）

| 高危源码位置（`路径:行号`） | 涉及符号 | 隐蔽陷阱机制 | 安全修改标准动作 |
|---|---|---|---|
| `angelspec/models/draft/auto.py:54`、`:59`、`:64` | `AutoDraftModel.from_config` | DFlare 复用 `DFlashConfig`，靠 `fusion_type=="gated_sum"` 或 `model_arch=="dflare"` 二次分派；漏判会把 DFlare checkpoint 静默重建成 DFlash，丢弃 `layer_fusion_weights` | 改分派条件必须同时核对 `AutoDraftModelConfig.from_dict`（`:124`）与 `tools/convert_to_hf.py` 的加载路径 |
| `angelspec/config/train_config.py:946`、`:962` | `_PREFIXED_SECTIONS` / `_add` | 新增状态键未登记前缀会产出两个同名扁平键，直接 `ValueError` 或静默取错值 | 先登记前缀再补 YAML 字段，并跑 `pytest tests/test_config_backend.py` |
| `angelspec/config/inference_config.py:108` | `VllmConfig.block_size=64` | 与 MLA/DSA 稀疏后端的 cache-only 层切分强绑定，改值会切分 KV 组并压缩容量 | 仅在同步修改稀疏后端时改，并跑 `pytest tests/test_vllm_dp_worlds.py` |
| `angelspec/config/inference_config.py:97` | 多节点 vLLM `mp` 路径 | 旧版「每节点一个 LLM()」会让 follower 报 `collective_rpc should not be called on follower node` | 多节点必须用 `ray` 后端（`distributed_executor_backend`），不要复活 `mp` 多节点分支 |
| `angelspec/transfer/mooncake/store.py:81` | `local_hostname` 覆写 | driver 烘焙的 IP 会被带到远端 actor，若不按本节点 IP 覆写，注册的 segment 其他节点不可达 | 保持 `RayActor.get_node_ip()` 覆写逻辑，勿改用配置值直连 |
| `angelspec/data/offline.py:351`、`:360` | `self.legacy` 判别 | native v2 逐层命名与 legacy v1 拼接布局互不兼容，`_load_legacy`（`:474`）只在 legacy 分支生效 | 改资产格式必须同步 `FORMAT`/`LEGACY_FORMAT`（`:20`）与 `validate_sample`（`:251`） |
| `angelspec/inference/engine/vllm_runtime_patch.py:35`、`:1858` | `_running_in_vllm_worker` / `apply_eagle3_mixin` | 补丁仅在 vLLM worker 进程生效，driver 侧调用不会注入；`apply_all` 顺序变化可能让后续 mixin 找不到类 | 保持 `:1834-1859` 的调用顺序，新增补丁插在依赖它的 `apply_eagle3_mixin` 之前 |

## 3. 存量死路径与历史兼容保留代码警示（Legacy / Unmounted Code Traps）

> **极其重要**：下列符号 `Grep` 能搜到，但当前产品主链路已不再挂载或仅作历史兼容回退，防止 Agent 搜到同名函数后改错地方、修改在运行态完全不生效。

| 存量代码位置（`路径:行号`） | 符号 / 配置名 | 当前真实状态 | 当前真正生效的主入口位置 |
|---|---|---|---|
| `angelspec/models/draft/auto.py:101` | `AutoEagle3DraftModel = AutoDraftModel` | 历史别名，仅为兼容旧 import 保留，无独立实现 | `AutoDraftModel`（`:40`） |
| `angelspec/models/draft/auto.py:105`、`:158` | `_legacy_file_aliases` | 旧 config 文件名到打包 config 的兼容映射（`dflare_draft_config.json` 等 3 项） | `AutoDraftModelConfig.from_file`（`:158`）的打包目录回退 |
| `angelspec/data/offline.py:20`、`:21` | `LEGACY_FORMAT` / `LEGACY_KEYS` | v1 拼接布局兼容读取，新写入统一走 native v2 | `FORMAT` 常量与 `HiddenWriter.write`（`:639`） |
| `angelspec/data/offline.py:295`、`:474` | `validate_tensors` / `_load_legacy` | 仅 legacy/DFly 导入路径调用 | `HiddenDataset.load`（`:493`）的 native 分支 |
| `angelspec/config/train_config.py:862` | `_normalize_legacy_backend` | 旧 `attention_backend` 名归一，仅兼容历史 YAML | `load_config`（`:893`）合并前的归一 |
| `angelspec/config/inference_config.py:97` | vLLM 多节点 `mp` 路径描述 | 注释明确标注会 crash，当前不挂载 | `distributed_executor_backend=None` 时自动选 `ray`（`:95`、`:99`） |
| `angelspec/models/draft/llama3_eagle.py:71`、`:244` | FA4 / cute DSL 可选分支 | 注释明确「optional and unused for MTP」，sdpa/flex 路径仍 import | `llama3_eagle.py` 的 sdpa/flex 主实现 |
| `angelspec/data/megatron_bin.py:101` | `doc_count` 读取 | 二进制头读出但注释标注 `unused here` | 同文件的样本数据读取逻辑 |
| `angelspec/transfer/mooncake/draft_store.py:6` | `sys.modules[__name__] = eagle_store` | 模块别名，保证 patch/isinstance 一致，无独立业务实现 | `angelspec/transfer/mooncake/eagle_store.py:161` `DraftMooncakeStore` |

## 4. 共变耦合与修改清单（Agent Co-Change Playbook）

1. 改架构分派：`angelspec/models/draft/auto.py:41`、`:54`、`:110` → `angelspec/__init__.py:37` 导出 → `angelspec/config/` 打包 config → 跑 `pytest tests/test_draft_model_config.py`。
2. 改配置前缀：`angelspec/config/train_config.py:946` → `:957` 扁平化 → [配置字典](../contracts/configuration.md) → 跑 `pytest tests/test_default_flags.py`。
3. 改 vLLM 补丁：`angelspec/inference/engine/vllm_runtime_patch.py:1823` → `pyproject.toml:41` 入口 → [vLLM 下游契约](../integrations/downstream/vllm.md) → 跑 `pytest tests/test_dsv41_dfly.py`。
4. 清理死代码前：先按本页第 3 节核对是否仍有兼容回退调用方，确认无引用后再删，并同步 [认知边界声明](boundary.md) 的已扫描范围。
