# AngelSpec · Agent 知识库总路由表（INDEX）

> **Agent 读取规程（必读）**：
> 1. **禁止一次性全量读取 `.wally/docs/`**。先查下方「任务意图路由表」或「源码路径反向索引」，只打开命中的 1–3 篇目标文档（可用 `Read(limit=15)` 先看顶部 YAML 头确认 `source_paths`、`symbols` 与 `status`）。
> 2. **弱命中与草稿核验纪律**：标记 `status: draft` 的文档为源码提取草稿；从文档拿到 `路径:行号`（`符号名`）、上下游字典结构与「共变耦合清单」后，执行修改前必须调用 `Read(path, offset, limit)` 复核源码字面实现（近邻词线索不等于原词覆盖）。
> 3. **人工精修保护**：标记为人工作业来源或已核验状态的页面属于人工确认权威结论，后续重跑知识库严禁覆盖。本套生成页均为草稿态与自动生成来源。基准提交：`chore/wally-init-20261129-c71349` @ `2a080b062668b8463afe62f6a5de0d679f590da9`。

AngelSpec 是 torch-native 的投机解码草稿模型训练框架：driver 进程经 Ray 装配推理 GPU 组与训练 GPU 组，推理侧产出目标隐藏态写入 Mooncake 张量池，训练侧按键取数做 FSDP2 同步优化；对外无 HTTP 服务，全部入向交互为 CLI + YAML 点号覆盖 + vLLM 插件入口。

---

## 1. 任务意图最短路由表（Agent Intent Router）

| Agent 当前待办任务类型 | 按序必读文档（1 → 2 → 3） |
|---|---|
| **上游加字段透传/组装给推理引擎**（高频需求） | [参数组装与字段映射](integrations/topology-and-mapping.md) → `integrations/downstream/mooncake.md` → [入向接口参考](contracts/api-reference.md) |
| **新增/修改 CLI 命令或配置键** | [入向接口参考](contracts/api-reference.md) → [CLI 与插件](contracts/api/cli-and-plugins.md) / [配置 Schema](contracts/api/config-schema.md) → [配置字典](contracts/configuration.md) |
| **对接新下游引擎 / 修改返回解析** | [上下游集成总览](integrations/index.md) → `integrations/downstream/vllm.md` → [错误码字典](contracts/error-codes.md) |
| **修改训练规则 / 步数 / 状态流转** | [业务能力总表](business/index.md) → `business/wf-training-loop.md` → [推理传输模型](business/domain-models/inference-io.md) |
| **新增/修改草稿架构或损失函数** | [训练核心引擎](architecture/training-core-engine.md) → [配置模型](business/domain-models/config-model.md) → [高危雷区](operations/pitfalls-and-adr.md) |
| **定位报错 / 异常 / 隔离原因** | [错误码字典](contracts/error-codes.md) → [主干调用链全景](overview/callchain-panorama.md) → [排障 Runbook](operations/runbook-and-observability.md) |
| **跨模块重构 / 评估联动修改与跑单测** | [模块依赖矩阵](architecture/module-dep-matrix.md) → [高危雷区与历史陷阱](operations/pitfalls-and-adr.md) → [构建与单测映射](operations/dev-and-test.md) |
| **部署 / 集群 / 运行期目录** | [部署与运行时](operations/deployment-and-runtime.md) → [配置字典](contracts/configuration.md) → [认知边界](operations/boundary.md) |
| **全仓认知 / 术语对照** | [系统技术架构](overview/system-architecture.md) · [业务架构全景](overview/business-architecture.md) · [主干调用链全景](overview/callchain-panorama.md) · [术语表](overview/glossary.md) |

---

## 2. 源码目录/核心文件 → 文档反向索引（Source-to-Doc Reverse Index）

> 当用户直接指定修改某个源码目录或文件时，由此表 O(1) 反查对应知识文档：

| 仓库源码路径（前缀或关键文件） | 架构模型 / 角色 | 首选关联文档 | 关联上下游/业务文档 |
|---|---|---|---|
| `angelspec/train_entry.py`、`angelspec/offline_entry.py`、`angelspec/config/`、`configs/` | `UI / CLI + 配置` | [cli-and-config.md](architecture/cli-and-config.md) | [api-reference.md](contracts/api-reference.md) · [config-schema.md](contracts/api/config-schema.md) |
| `angelspec/controller/`、`angelspec/ray/` | `Async Orchestration Worker` | [controller-orchestrator.md](architecture/controller-orchestrator.md) | [callchain-panorama.md](overview/callchain-panorama.md) · [business/index.md](business/index.md) |
| `angelspec/inference/`、`angelspec/inference/engine/` | `API / RPC Actor` | [inference-engine.md](architecture/inference-engine.md) | [vllm.md](integrations/downstream/vllm.md) · [sglang.md](integrations/downstream/sglang.md) |
| `angelspec/training/`、`angelspec/models/draft/`、`angelspec/models/ops/` | `Core Engine` | [training-core-engine.md](architecture/training-core-engine.md) | [wf-training-loop.md](business/wf-training-loop.md) · [pitfalls-and-adr.md](operations/pitfalls-and-adr.md) |
| `angelspec/models/target/`、`angelspec/models/draft/auto.py` | `Model Registry` | [training-core-engine.md](architecture/training-core-engine.md) | [config-model.md](business/domain-models/config-model.md) |
| `angelspec/data/`、`angelspec/data/offline.py` | `Data & Adapter` | [data-pipeline.md](architecture/data-pipeline.md) | [wf-offline-distillation.md](business/wf-offline-distillation.md) · [huggingface.md](integrations/downstream/huggingface.md) |
| `angelspec/transfer/mooncake/` | `Downstream Wrapper (张量底座)` | [mooncake.md](integrations/downstream/mooncake.md) | [topology-and-mapping.md](integrations/topology-and-mapping.md) · [inference-io.md](business/domain-models/inference-io.md) |
| `angelspec/transfer/mooncake/utils.py`、`angelspec/ray/placement_group.py` | `Infra Bootstrap` | [deployment-and-runtime.md](operations/deployment-and-runtime.md) | [ray.md](integrations/downstream/ray.md) |
| `angelspec/inference/engine/vllm_runtime_patch.py`、`pyproject.toml` | `Plugin Entry` | [cli-and-plugins.md](contracts/api/cli-and-plugins.md) | [vllm.md](integrations/downstream/vllm.md) · [pitfalls-and-adr.md](operations/pitfalls-and-adr.md) |
| `angelspec/utils/env.py`、`angelspec/utils/logging.py`、`angelspec/utils/wandb.py`、`angelspec/utils/swanlab.py` | `Cross-cutting Utilities` | [configuration.md](contracts/configuration.md) | [tracking.md](integrations/downstream/tracking.md) · [runbook-and-observability.md](operations/runbook-and-observability.md) |
| `angelspec/inference/online_dump.py`、`angelspec/controller/online_eval.py`、`angelspec/controller/eval.py` | `Dump / Eval Workflow` | [wf-offline-distillation.md](business/wf-offline-distillation.md) · [wf-online-eval.md](business/wf-online-eval.md) | [error-codes.md](contracts/error-codes.md) |
| `scripts/`、`tools/`、`examples/` | `Ops / Tool Scripts` | [cli-and-plugins.md](contracts/api/cli-and-plugins.md) | [dev-and-test.md](operations/dev-and-test.md) · [deployment-and-runtime.md](operations/deployment-and-runtime.md) |
| `tests/`、`conftest.py`、`.github/`、根构建文件 | `Verification / CI` | [dev-and-test.md](operations/dev-and-test.md) | [boundary.md](operations/boundary.md) |
| `docs/`、`.agent/`、`.agents/`、`.codebuddy/`、`.codex/`、`.windsurf/`、`.wally/` | `外部权威 / SOP 元数据` | [boundary.md](operations/boundary.md) | 本节第 5 节外部引用页清单 |

---

## 3. 模块技术能力清单（Component Registry）

| 组件标识 | 框架模型（Archetype） | 核心源码路径 | 核心入口符号（`路径:行号`） | 上游调用方 | 下游依赖 | 文档 |
|---|---|---|---|---|---|---|
| `cli-and-config` | `UI / CLI` | `angelspec/train_entry.py`、`angelspec/config/` | `parse_config`（`angelspec/train_entry.py:119`） | 工程师 / 调度脚本 | 控制器、工厂 | [查看](architecture/cli-and-config.md) |
| `controller-orchestrator` | `Async Worker` | `angelspec/controller/`、`angelspec/ray/` | `setup_async_training_with_engines`（`angelspec/controller/setup.py:39`） | CLI | 训练组、推理引擎 | [查看](architecture/controller-orchestrator.md) |
| `inference-engine` | `API / RPC Actor` | `angelspec/inference/` | `prepare_inference_engines`（`angelspec/inference/factory.py:98`） | 控制器 | Mooncake、vLLM/SGLang | [查看](architecture/inference-engine.md) |
| `training-core-engine` | `Core Engine` | `angelspec/training/`、`angelspec/models/` | `Trainer.train_from_queue`（`angelspec/training/trainer.py:617`） | 控制器队列 | Mooncake、HuggingFace | [查看](architecture/training-core-engine.md) |
| `data-pipeline` | `Data & Adapter` | `angelspec/data/`、`angelspec/transfer/` | `load_training_dataset`（`angelspec/data/dataset.py:535`） | 控制器 | HuggingFace、Mooncake | [查看](architecture/data-pipeline.md) |
| `mooncake-wrapper` | `Downstream Wrapper` | `angelspec/transfer/mooncake/` | `DraftMooncakeStore.put`（`angelspec/transfer/mooncake/eagle_store.py:382`） | 推理引擎 | 训练核心 | [查看](integrations/downstream/mooncake.md) |
| `draft-registry` | `Model Registry` | `angelspec/models/draft/auto.py` | `AutoDraftModel`（`angelspec/models/draft/auto.py:40`） | 训练核心 | 7 种草稿类 | [查看](architecture/training-core-engine.md) |

---

## 4. 业务流程与下游依赖速查

- **全景认知**：[系统技术架构](overview/system-architecture.md) · [业务架构全景](overview/business-architecture.md) · [主干调用链全景](overview/callchain-panorama.md) · [领域术语与符号映射](overview/glossary.md)
- **组件与依赖**：[组件技术架构总表](architecture/index.md) · [模块依赖矩阵](architecture/module-dep-matrix.md)
- **上下游与契约**：[上下游集成总览](integrations/index.md) · [参数组装映射](integrations/topology-and-mapping.md) · [Mooncake](integrations/downstream/mooncake.md) · [vLLM](integrations/downstream/vllm.md) · [SGLang](integrations/downstream/sglang.md) · [HuggingFace](integrations/downstream/huggingface.md) · [Ray](integrations/downstream/ray.md) · [追踪](integrations/downstream/tracking.md)
- **入向契约**：[入向接口参考](contracts/api-reference.md) · [CLI 与插件](contracts/api/cli-and-plugins.md) · [配置 Schema](contracts/api/config-schema.md) · [错误码字典](contracts/error-codes.md) · [配置手册](contracts/configuration.md)
- **业务与数据**：[业务能力总表](business/index.md) · [WF-01 训练主循环](business/wf-training-loop.md) · [WF-02 隐藏态生成](business/wf-hidden-state-generation.md) · [WF-03 在线评测](business/wf-online-eval.md) · [WF-04 离线蒸馏](business/wf-offline-distillation.md) · [领域模型总览](business/domain-models/index.md) · [配置模型](business/domain-models/config-model.md) · [推理传输模型](business/domain-models/inference-io.md)
- **验证、雷区与边界**：[构建与单测映射](operations/dev-and-test.md) · [部署与运行时](operations/deployment-and-runtime.md) · [排障 Runbook](operations/runbook-and-observability.md) · [高危雷区与历史陷阱](operations/pitfalls-and-adr.md) · [认知边界声明](operations/boundary.md)

---

## 5. SOP 外部引用页清单与排除理由（External Authority Pages）

以下页面由 `wally-init` SOP 初始化生成，属**外部权威文档**：本套 codewiki 只在 INDEX 中链接，不复制正文、不自动改写为 codewiki 模板、不强制 8 键 YAML 头、不计入 `.wiki-meta.json` 的 `pageOrder` / `pageCount`。排除理由为「SOP 专用及已有外部权威页仅检查被引用事实与链接，不强制改写其格式」。

| 外部引用页 | 用途 | 排除理由 |
|---|---|---|
| [apis/index.md](apis/index.md)、[apis/_template.md](apis/_template.md) | SOP API 契约模板 | `apis/` 属 SOP 专用目录 |
| [devops/env.md](devops/env.md)、[devops/test-env-deploy.md](devops/test-env-deploy.md) | 开发/测试环境 SOP | `devops/` 属 SOP 专用目录 |
| [integration_test/integration_test.md](integration_test/integration_test.md) | 集成测试 SOP | `integration_test/` 属 SOP 专用目录 |
| [sqls/README.md](sqls/README.md) | 数据库与 SQL SOP | `sqls/` 属 SOP 专用目录 |
| [unittest/unittest.md](unittest/unittest.md) | 单元测试 SOP 规范 | `unittest/` 属 SOP 专用目录 |

> 另有 `overview/system-architecture.md` 与 `integrations/index.md` 原为 `wally-init` 生成的 `thin` 骨架占位页（`origin: generated`、`source_paths: []`），本次已按 Mode B 增量补齐为正式 codewiki 页，**未覆盖任何人工精修或已核验页**；全量验收结果见 `.wiki-meta.json` 的 `verification` 字段。
