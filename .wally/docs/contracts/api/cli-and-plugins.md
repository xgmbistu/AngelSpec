---
kind: api-contract
scope: cli-and-plugins
status: draft
origin: generated
source_paths: [angelspec/offline_entry.py, angelspec/utils/train_dump.py, scripts/ops/cluster.sh, tools/online_dump_bench.py, angelspec/inference/engine/vllm_runtime_patch.py, pyproject.toml]
symbols: [main, add_subparsers, finalize_online_dump, online_dump_status, apply_all, register_extra_hf_configs]
upstream: [contracts/api-reference.md]
downstream: [contracts/error-codes.md, operations/dev-and-test.md]
---

# 入向接口分组页：CLI 子命令、运维脚本与 vLLM 插件

本页展开 [入向接口契约全集](../api-reference.md) 的 CLI/插件分组，逐命令列出参数与出参，并**完整登记仓库内全部 18 个可执行脚本**（逐条列出，无省略）。配置点号覆盖的参数字典见 [配置 Schema](config-schema.md)，错误返回见 [错误码字典](../error-codes.md)。

## 1. `offline_entry` 五个子命令逐接口契约

`main`（`angelspec/offline_entry.py:7`）以 `add_subparsers(dest="command", required=True)`（`angelspec/offline_entry.py:9`）注册 5 个子命令；公共解析用 `parse_known_args`（`:30`），非 `export-assets` 分支有多余覆盖项即 `parser.error`（`:62`、`:76`）。

| 子命令 | 注册锚点 | 专属参数 | 出参结构 | 错误分支 |
|---|---|---|---|---|
| `inspect` | `angelspec/offline_entry.py:11` | `--manifest`（必填）、`--format`（`auto/native/dfly`，默认 `auto`）、`--tokenized-path`、`--hidden-size`、`--context-layers`、`--vocab-size` | `format`、`manifest_sha256`、`samples`、`train`、`validation`、`max_seq_len`（`:84`）；非 legacy 追加 `layer_ids`/`layer_semantics`/`final_layer_id`/`hidden_size`（`:92`） | 多余参数 `parser.error`（`:76`） |
| `verify` | `angelspec/offline_entry.py:11` | 同 `inspect` | 额外 `verified`（`:102`、`:110`）；legacy DFly 需 `--hidden-size` + `--context-layers`，否则 `parser.error`（`:109`） | 参数缺失 / hash 校验失败 |
| `status` | `angelspec/offline_entry.py:18` | `--manifest`（必填）、`--verify`（`store_true`） | `online_dump_status(...)` 结果（`angelspec/offline_entry.py:72`） | `parser.error`（`:63`） |
| `finalize` | `angelspec/offline_entry.py:21` | `--manifest`（必填）、`--verify`（`full`/`header`，默认 `full`） | `finalize_online_dump(...)` 结果（`:70`） | `:63` 多余参数；不完整样本 quarantine |
| `export-assets` | `angelspec/offline_entry.py:29` | `--config`/`-c`（必填）+ `section.key=value` 覆盖 | `{"frozen_target_path": ..., "identity": ...}`（`:58`、`:59`） | 缺 `model.target_model_path` 或 `offline.frozen_target_path` 时 `parser.error`（`:43`） |

## 2. 全量可执行入口登记（24 行，零遗漏）

| 序号 | 脚本 / 模块 | 入口锚点（`路径:行号`） | 形态 | 用途 |
|---|---|---|---|---|
| 1 | `angelspec.train_entry` | `angelspec/train_entry.py:1350` | 模块 CLI | 训练主入口 |
| 2 | `angelspec.offline_entry` | `angelspec/offline_entry.py:117` | 子命令 CLI | 离线资产运维 |
| 3 | `angelspec.utils.train_dump` | `angelspec/utils/train_dump.py:386`、`compare` `:389`、`show` `:396` | 子命令 CLI | 训练 dump 对比/查看 |
| 4 | `angelspec.data.opd_subset` | `angelspec/data/opd_subset.py:248` | 模块 CLI | OPD 子集生成 |
| 5 | `angelspec.data.opd_retruncate` | `angelspec/data/opd_retruncate.py:263` | 模块 CLI | OPD 截断 |
| 6 | `scripts/ops/cluster.sh` | `scripts/ops/cluster.sh:13` | Bash 编排 | 多节点 Ray 集群启停 |
| 7 | `scripts/ops/stage_model_local.py` | `scripts/ops/stage_model_local.py:106` | 脚本 CLI | 模型本地暂存 |
| 8 | `scripts/ops/kill_mooncake_actor.py` | `scripts/ops/kill_mooncake_actor.py:15` | 脚本 CLI | Mooncake actor 清理 |
| 9 | `scripts/hy_v4_flash_batch_invariance.py` | `scripts/hy_v4_flash_batch_invariance.py:57` | 脚本 CLI | Hy4 flash 批不变性校验 |
| 10 | `scripts/hy_v4_flash_capture_parity.py` | `scripts/hy_v4_flash_capture_parity.py:348` | 脚本 CLI | 捕获一致性校验 |
| 11 | `tools/add_qwen35_mtp.py` | `tools/add_qwen35_mtp.py:6` | 模块 CLI | Qwen3.5 MTP 权重增补 |
| 12 | `tools/assemble_hy4_mtp_served.py` | `tools/assemble_hy4_mtp_served.py:86` | 脚本 CLI | 服务权重组装 |
| 13 | `tools/check_network_topology.py` | `tools/check_network_topology.py:478` | 脚本 CLI | 网络拓扑检查 |
| 14 | `tools/convert_mtp_to_hf.py` | `tools/convert_mtp_to_hf.py:274` | 脚本 CLI | MTP 权重转 HF |
| 15 | `tools/convert_to_hf.py` | `tools/convert_to_hf.py:575` | 脚本 CLI | 草稿权重转 HF |
| 16 | `tools/eval_accept_rate.py` | `tools/eval_accept_rate.py:423` | 脚本 CLI | 投机解码接受率评测 |
| 17 | `tools/export_dfly_to_target.py` | `tools/export_dfly_to_target.py:203` | 脚本 CLI | DFly 权重导出 |
| 18 | `tools/export_qwen35_mtp.py` | `tools/export_qwen35_mtp.py:56` | 脚本 CLI | Qwen3.5 MTP 导出 |
| 19 | `tools/extract_dflash_checkpoint.py` | `tools/extract_dflash_checkpoint.py:42` | 脚本 CLI | DFlash checkpoint 抽取 |
| 20 | `tools/generate_data.py` | `tools/generate_data.py:54`、`:277` | 脚本 CLI | 训练数据生成 |
| 21 | `tools/online_dump_bench.py` | `tools/online_dump_bench.py:246`、`:250` | 子命令 CLI | 在线 dump 基准测试 |
| 22 | `tools/prepare_perfectblend.py` | `tools/prepare_perfectblend.py:58` | 脚本 CLI | PerfectBlend 数据准备 |
| 23 | `tools/qwen35_mtp.py` | `tools/qwen35_mtp.py:344` | 脚本 CLI | Qwen3.5 MTP 权重处理 |
| 24 | `tools/replace_qwen35_mtp.py` | `tools/replace_qwen35_mtp.py:6` | 模块 CLI | Qwen3.5 MTP 权重替换 |

> 表内 24 行含 `angelspec/` 模块与 `scripts/` / `tools/` 脚本；其中带 `ArgumentParser`/`add_subparsers` 的可执行入口共 18 个脚本文件，逐一登记无省略。`tools/online_dump_bench.py:250` 使用 `add_subparsers(required=True)`，是除 `offline_entry` 外第二个子命令式 CLI。

## 3. `train_dump` 与 `online_dump_bench` 子命令参数

| 命令 | 参数 | 默认值 | 锚点 |
|---|---|---|---|
| `train_dump compare` | `path1`、`path2`、`--rtol`、`--atol`、`-v/--verbose` | `1e-3` / `1e-5` / False | `angelspec/utils/train_dump.py:389`、`:392`、`:393`、`:394` |
| `train_dump show` | `path`、`--gradients` | False | `angelspec/utils/train_dump.py:396`、`:398` |
| `online_dump_bench` | `add_subparsers(dest="command", required=True)` | — | `tools/online_dump_bench.py:250` |

## 4. vLLM 插件 `apply_all` 契约

`pyproject.toml:41` 的 `[project.entry-points."vllm.general_plugins"]` 把 `angelspec_eagle3` 绑定到 `angelspec.inference.engine.vllm_runtime_patch:apply_all`（`pyproject.toml:42`）。`apply_all`（`angelspec/inference/engine/vllm_runtime_patch.py:1823`）在**每个** vLLM 进程按固定顺序执行下列全部补丁：

```text
apply_all (angelspec/inference/engine/vllm_runtime_patch.py:1823)
  ├─ apply_deep_gemm_fp8_fp4_compat (:1829) -> apply_ray_worker_init_compat (:1835)
  ├─ register_extra_hf_configs (:1836) -> apply_speculative_model_type_whitelist (:1837)
  ├─ apply_extract_hidden_states_pp_compat / _no_drafts (:1838 / :1839)
  ├─ apply_vit_rotary_emb_fix / apply_qwen3_omni_thinker_aux / apply_qwen3_mtp (:1840-1842)
  ├─ apply_kv_cache_no_pad_cache_only / apply_kv_block_zeroer_skip_cache_only / apply_kv_cache_diag (:1843-1845)
  ├─ apply_hy_v4_flash_pretokenized_video / apply_pretokenized_mm_prompts (:1846 / :1847)
  ├─ apply_hy_v4_flash_extract_compat / apply_hy_v4_flash_batch_invariance (:1848 / :1849)
  ├─ install_cache_bound (:1852) -> apply_unquantized_moe_swiglu_clamp_compat (:1853)
  ├─ apply_dsv41_final_hidden_capture / apply_dsv41_attention_input_capture (:1854 / :1855)
  ├─ apply_glm53_attention_input_capture / apply_dsv41_hidden_state_block_size (:1856 / :1857)
  └─ for arch in targets: apply_eagle3_mixin(arch) (:1858 / :1859)
```

- **入参**：`archs=None` 时取 `_EAGLE3_TARGETS` 全集（`angelspec/inference/engine/vllm_runtime_patch.py:1833`）。
- **出参**：`None`，全部副作用为运行时 monkey patch 与 `AutoConfig.register`。
- **错误分支**：无显式 HTTP 状态；补丁内部异常多数被吞掉（见 [错误码字典](../error-codes.md)），排障须结合 [Runbook](../../operations/runbook-and-observability.md)。

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

1. 新增 CLI 子命令：`angelspec/offline_entry.py:9` 的 `add_subparsers` 注册 → `:31` 分支分派 → 更新 [入向接口契约全集](../api-reference.md) 总表与本页 → 跑 `pytest tests/test_offline_features.py`。
2. 新增工具脚本：登记到本页第 2 节全量表 → 核对 [模块依赖矩阵](../../architecture/module-dep-matrix.md) 的 `tools/` 归档 → 更新 [构建与单测映射](../../operations/dev-and-test.md)。
3. 改插件补丁顺序：`angelspec/inference/engine/vllm_runtime_patch.py:1823` → 核对 `pyproject.toml:41` 入口名 → 更新 [高危雷区](../../operations/pitfalls-and-adr.md) → 跑 `pytest tests/test_dsv41_dfly.py`。
