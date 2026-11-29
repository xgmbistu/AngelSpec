---
kind: operations
scope: boundary
status: draft
origin: generated
source_paths: []
symbols: []
upstream: [INDEX.md]
downstream: []
---

# 认知边界与外部黑盒声明（Agent Anti-Hallucination Boundary）

本页界定本套 `.wally/docs/` 已核验的源码快照边界、仓库外不可见的黑盒服务、静态分析局限及生成物可信度等级，防止 Agent 脑补仓外实现或把语义弱命中当字面证据。生成物状态与保护规则见 [INDEX 读取规程](../INDEX.md)。

## 1. 核验基准快照与生成物状态

- **Git 分支与提交**：`chore/wally-init-20261129-c71349` @ `2a080b062668b8463afe62f6a5de0d679f590da9`（短 SHA `2a080b0`），工作树干净。
- **生成模式与覆盖目录**：`FULL`（无有效 `.wiki-meta.json` 基线）· 已完整扫描：`angelspec/`、`configs/`、`examples/`、`scripts/`、`tools/`、`tests/`、`docs/`、`.github/` 及仓库根构建文件。
- **生成物可信度声明**：除显式标注为人工精修或已核验状态的页面外，本套 codewiki 管理页均为草稿态与自动生成来源；Agent 改动核心逻辑前必须按页内 `path:line` 回读源码字面核验。
- **外部引用页**：`apis/`、`devops/`、`integration_test/`、`sqls/`、`unittest/` 属 `wally-init` SOP 权威文档，本套知识库只在 [INDEX](../INDEX.md) 中链接，不复制正文、不强加 YAML 头、不计入 `pageOrder`（详见 [INDEX 第 5 节](../INDEX.md)）。
- **原有薄页处理**：`overview/system-architecture.md` 与 `integrations/index.md` 原为 `origin: generated` 的 `wally-init` 骨架占位页（`source_paths: []`），本次按 `thin` 页增量补齐为正式内容，未覆盖任何人工精修或已核验页。

## 2. 仓库外黑盒系统清单（Out-of-Repo Black Boxes）

以下目标仅在本仓内存在出向调用封装或 CLI 调用，其**服务端内部实现不在本仓库内**；出向请求/响应字典契约已按本仓代码记录于 [上下游集成总览](../integrations/index.md)，远端内部逻辑严禁猜测：

| 外部黑盒目标 | 本仓边界文件（`路径:行号`） | 本仓已核实的契约范围 | 不可见的远端黑盒范围 |
|---|---|---|---|
| vLLM（含 `extract_hidden_states` / KV Connector） | `angelspec/inference/engine/vllm_engine.py:521`、`angelspec/inference/engine/vllm_runtime_patch.py:1823` | `speculative_config` / `kv_transfer_config` 字典键、插件补丁顺序、返回 `kv_transfer_params` 解包 | vLLM 调度器、KV Connector 服务端、插件加载器内部实现 |
| SGLang（patched `sgl.Engine`） | `angelspec/inference/engine/sgl_engine.py:236`、`:490` | `engine_kwargs` 全键、`mooncake_key`/shapes/dtypes 返回字典 | sglang scheduler、spec_training 补丁实现 |
| Mooncake master / 元数据服务 | `angelspec/transfer/mooncake/store.py:137`、`angelspec/transfer/mooncake/utils.py:297` | `setup()` 参数、`batch_put_from`/`batch_get_into` 键后缀、错误码 `(-200,)` | Master 进程、RDMA 传输、元数据 HTTP 服务端 |
| HuggingFace Hub / transformers | `angelspec/config/utils.py:78`、`angelspec/utils/hf_config_registry.py:4` | `from_pretrained` 入参、自定义 `AutoConfig.register` 名称、返回字段映射 | Hub 鉴权、模型仓库内容、transformers 内部解析 |
| Ray 集群 / GCS | `angelspec/ray/placement_group.py:640`、`angelspec/utils/env.py:75` | placement group 角色、`runtime_env.env_vars` 全键 | raylet 调度、ObjectRef 传输、集群资源管理器 |
| W&B / SwanLab 服务端 | `angelspec/utils/wandb.py:60`、`angelspec/utils/swanlab.py:71` | 登录参数、脱敏集合、指标字典 | 云端存储、限流配额、看板渲染 |

## 3. 动态分发与运行期注入边界

| 动态机制位置（`路径:行号`） | 机制说明 | Agent 注意事项 |
|---|---|---|
| `angelspec/models/draft/auto.py:41`、`:110` | 按 `type(config)` / `architectures[0]` 字符串动态分派草稿类 | 静态 Grep 看不到实际加载的具体类，须读 config JSON 确认 |
| `angelspec/inference/engine/vllm_runtime_patch.py:1823` | 运行期 monkey patch，函数名在源码中只以字符串/反射出现 | 补丁顺序与是否生效依赖 vLLM 进程环境，静态分析无法判定 |
| `scripts/ops/cluster.sh:5` | `ANGELSPEC_CLUSTER_ENV` 指向宿主机只读 env 文件 | 文件内容不在 Git 仓内，测试时用 `cluster.env.example` 临时模拟 |
| `angelspec/config/train_config.py:917` | CLI 点号覆盖在运行期改变任意叶子键 | 静态 YAML 默认值不等于运行值，排障须核对实际 `flat_args` |
| `angelspec/inference/factory.py:111` | `inference_engine_type` 字符串白名单分派三类引擎 | 只装其一即可运行，未安装的后端在静态扫描中仍有完整代码 |
| `angelspec/utils/hf_config_registry.py:19` | `except Exception: pass` 静默吞掉 config 注册失败 | 是否真的注册成功须在运行环境核验，不能凭源码断言 |

## 4. 静态分析局限与诚实纪律

- **弱命中非证据**：语义近邻或模糊 Grep 命中不等于原词被覆盖；下结论前必须 `Read` 原文核验符号、配置键或字典字段字面存在。
- **未找到即如实写**：本仓源码中未发现 `degraded` 字面量（见 [错误码字典](../contracts/error-codes.md)），不存在 HTTP 数字错误码体系，不存在常驻监听端口；以上均按源码事实记录，未拼接猜测。
- **仓外实现不推测**：上表 6 类黑盒的远端内部逻辑一律标注「外部黑盒：本仓未包含服务端实现」，其请求/响应字典只按本仓组装代码记录。
- **快照时效**：本页基准 SHA 为生成时 HEAD；源码变动后须重跑 `wally-codewiki` Mode B 并按增量基线规则更新 `.wiki-meta.json`，未更新前不得声称全库已验证。
