---
kind: operations
scope: dev-and-test
status: draft
origin: generated
source_paths: [pyproject.toml, Makefile, conftest.py, tools/run_all_tests.sh, .github/workflows/lint.yml, .pre-commit-config.yaml, examples/qwen3-8b-dfly/run.sh]
symbols: [_MockFinder, _is_available, main, test, lint]
upstream: [INDEX.md]
downstream: [operations/deployment-and-runtime.md, contracts/configuration.md]
---

# 构建启动与单测验证手册（Agent Verification Playbook）

AngelSpec 是 Python 库（无 Web 服务），验证闭环为「安装依赖 → 静态检查 → pytest → 示例脚本冒烟」。全部命令核实自 `pyproject.toml`、`Makefile` 与 CI 配置；修改代码后的回归选型规则见第 2 节，环境隔离硬约定见 [配置字典](../contracts/configuration.md)；命令契约见 [入向接口参考](../contracts/api-reference.md)，联动修改见 [模块依赖矩阵](../architecture/module-dep-matrix.md)。

## 1. 环境前置与可执行命令速查

| 动作 | 精确执行命令 | 配置来源（`路径:行号`） | 备注 / 前置环境变量 |
|---|---|---|---|
| 运行时版本 | Python `>=3.11` | `pyproject.toml:11` | CI 用 `3.12`（`.github/workflows/lint.yml:18`） |
| 基础安装 | `pip install -e .` | `Makefile:3`、`:4` | — |
| 开发依赖 | `pip install -e ".[dev]"` + `pre-commit install` | `Makefile:6`、`:7`、`pyproject.toml:45` | dev 组含 `pre-commit`/`pytest`/`ruff`（`:46-48`） |
| vLLM 后端 | `pip install -e ".[vllm]"` + `pip install mooncake-transfer-engine` | `pyproject.toml:51`、`:52` | vLLM `>=0.18.0` |
| 全量单测 | `pytest tests/ -v` 或 `./tools/run_all_tests.sh` | `Makefile:10`、`:11`、`tools/run_all_tests.sh:9` | 脚本会 `cd` 到项目根（`:5`、`:7`） |
| 单文件/单用例 | `pytest tests/test_config_backend.py -v` | — | 改单模块优先跑精准用例 |
| Lint | `ruff check .` + `ruff format --check .` | `Makefile:13`、`:14`、`:15`、`pyproject.toml:66` | ruff `line-length=99`、`target-version=py311`（`:67`、`:68`） |
| 格式化 | `ruff check --fix .` + `ruff format .` | `Makefile:17`、`:18`、`:19` | — |
| CI 静态检查 | `SKIP=no-commit-to-branch pre-commit run --all-files --show-diff-on-failure` | `.github/workflows/lint.yml:24` | 仅 `main` 的 push/PR 触发（`:4`、`:6`） |
| 文档构建 | `make -C docs html` | `Makefile:21`、`:22` | Sphinx 产物在 `docs/_build` |
| 训练冒烟 | `./examples/qwen3-8b-dfly/run.sh` | `examples/qwen3-8b-dfly/run.sh:37` | 需 8 GPU，默认 `CUDA_VISIBLE_DEVICES`（`:13`） |

`tools/run_all_tests.sh` 用 `set -euo pipefail`（`:3`）并把 `"$@"` 透传给 pytest（`:9`），可直接追加 `-k`/`-x` 等参数。

## 2. 源码模块 → 必跑回归测试映射表（Module-to-Test Map）

| 被修改的源码文件 / 目录 | 必跑测试文件 | 关键覆盖契约点 | 精确运行命令 |
|---|---|---|---|
| `angelspec/config/train_config.py` | `tests/test_config_backend.py`、`tests/test_default_flags.py` | 配置扁平前缀、默认标志推导 | `pytest tests/test_config_backend.py tests/test_default_flags.py -v` |
| `angelspec/models/draft/auto.py` | `tests/test_draft_model_config.py`、`tests/test_release_config_names.py` | 架构注册表、打包配置别名 | `pytest tests/test_draft_model_config.py -v` |
| `angelspec/transfer/mooncake/eagle_store.py` | `tests/test_mooncake_put_retry.py`、`tests/test_mooncake_tombstone.py` | put 重试、失败 tombstone、键后缀 | `pytest tests/test_mooncake_put_retry.py -v` |
| `angelspec/controller/inference_manager.py` | `tests/test_inference_manager_ft.py`、`tests/test_inference_dispatch_overlap.py` | quarantine 阈值、分派重叠 | `pytest tests/test_inference_manager_ft.py -v` |
| `angelspec/inference/engine/vllm_engine.py` | `tests/test_vllm_pp_hidden_states.py`、`tests/test_vllm_dp_worlds.py` | PP 隐藏态、DP 世界 | `pytest tests/test_vllm_pp_hidden_states.py -v` |
| `angelspec/inference/engine/sgl_engine.py` | `tests/test_usp_sequence_shard.py`、`tests/test_usp_leader_scatter.py` | USP 分片与 leader 散射 | `pytest tests/test_usp_sequence_shard.py -v` |
| `angelspec/data/offline.py` | `tests/test_offline_assets.py`、`tests/test_offline_packing.py` | 资产格式、receipt 校验 | `pytest tests/test_offline_assets.py -v` |
| `angelspec/inference/online_dump.py` | `tests/test_online_dump.py` | recipe 一致性、writer 失败 | `pytest tests/test_online_dump.py -v` |
| `angelspec/training/trainer.py` | `tests/test_checkpoint_resume.py`、`tests/test_epoch_checkpoints.py` | 断点续训、epoch 保留 | `pytest tests/test_checkpoint_resume.py -v` |
| `angelspec/controller/eval.py` / `online_eval.py` | `tests/test_named_eval.py` | 命名评测集与缓存指纹 | `pytest tests/test_named_eval.py -v` |

## 3. 测试环境隔离与 Mock / Fixture 编写规范

`conftest.py:4` 说明根级 conftest 的作用：当 `torch` 不可用时（如 Mac 开发机）安装元路径 mock finder，并预置轻量 `angelspec` 命名空间包，避免 `angelspec/__init__.py` 的 eager 模型导入触发 torch 缺失。

1. **重依赖 Mock 白名单**：`_MockFinder.PREFIXES`（`conftest.py:31`）列出 `torch`、`mooncake`、`transformers`、`vllm`、`sglang`、`ray`、`omegaconf`、`wandb`、`swanlab`、`datasets` 等 22 个前缀；`find_spec`（`:56`）命中后由 `create_module`（`:62`）返回 `_Proxy` 模块，`__getattr__` 返回 `MagicMock()`（`:64`、`:65`）。
2. **可用性探测**：`_is_available("torch")`（`conftest.py:20`、`:76`）决定是否在 `sys.meta_path` 插入 finder（`:78`）。
3. **命名空间包隔离**：`conftest.py:83` 起预置 `ModuleType("angelspec")` 并设 `__path__`（`:85`），使 `from angelspec.config...` 不触发包初始化（`:80` 注释）。
4. **提交禁令**：禁止提交测试生成的临时数据库、日志、向量快照或会话记录，遵循仓库 `AGENTS.md` 约定；新增单测必须复用上述 mock 夹具，不得自建破坏隔离的 `sys.modules` 注入。

## 4. CI 与 pre-commit 钩子

`.github/workflows/lint.yml:20` 安装 `pre-commit`，`:24` 运行全量检查；`.pre-commit-config.yaml:1` 起配置钩子：`check-symlinks`、`destroyed-symlinks`、`trailing-whitespace`、`check-yaml`、`check-toml`、`check-ast`、`check-added-large-files`、`check-merge-conflict`、`detect-private-key`、`no-commit-to-branch` 等（`:4-18`），以及 `black`（`--line-length=99`）、`isort`（`--profile=black`）、`flake8`（`--max-line-length=99`）。注意 `pyproject.toml:70` 的 ruff `select` 与 pre-commit 的 black/flake8 并存，改动需同时满足两套规则。

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

- 新增运行依赖：先在 `pyproject.toml:12` 说明用途 → 若可选则放 `[project.optional-dependencies]`（`:44`） → 同步 `conftest.py:31` 的 mock 前缀（否则无 GPU 机器无法导入） → 跑全量 `pytest tests/ -v`。
- 改命令入口：`Makefile:10`、`:13` → `tools/run_all_tests.sh:9` → CI `.github/workflows/lint.yml:24` → 更新本页速查表。
- 改 mock 白名单：`conftest.py:31` → 核对 `angelspec/__init__.py:23` 的 eager 导入清单 → 跑 `pytest tests/test_config_backend.py` 验证无 torch 环境可导入。
