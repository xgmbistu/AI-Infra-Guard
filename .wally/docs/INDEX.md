# A.I.G（AI-Infra-Guard）· Agent 知识库总路由表（INDEX）

> **Agent 读取规程（必读）**：
> 1. **禁止一次性全量读取 `.wally/docs/`**。先查下方「任务意图路由表」或「源码路径反向索引」，只打开命中的 1–3 篇目标文档（可用 `Read(limit=15)` 先看顶部 YAML 头确认 `source_paths`、`symbols` 与 `status`）。
> 2. **弱命中与草稿核验纪律**：标记 `status: draft` 的文档为源码提取草稿；从文档拿到 `路径:L起-L止`（`符号名`）、上下游字典结构与「共变耦合清单」后，执行修改前必须调用 `Read(path, offset, limit)` 复核源码字面实现（近邻词线索不等于原词覆盖）。
> 3. **人工精修保护**：标记 `origin: human` 或 `status: verified` 的页面为人工确认权威结论，后续重跑知识库严禁覆盖。本次基准：`chore/wally-init-20261129-c78042` @ `b3a376786da1e1c07d44bee99a59ccf27e49bc2b`（无人工页，漂移提醒 0）。
> 4. **外部权威页**：`apis/`、`devops/`、`integration_test/`、`sqls/`、`unittest/` 为 SOP 专用页，仅作链接引用，不纳入 codewiki 管理页集合，也不强行套用本套 YAML 模板。

A.I.G 是腾讯朱雀实验室的 AI 红队平台：Go 1.23.2 + Gin + GORM/SQLite 的 webserver 通过 WebSocket 把任务派发给独立 Agent 进程，Agent 以 `uv run` 拉起 MCP/越狱/Agent/Skill 四类 Python 扫描器，并把 stdout 的 `{"type","content"}` JSON 行事件回流为 SSE；另提供纯 Go 的基础设施指纹 + CVE 匹配直扫链。核心契约是 `TaskCreateRequest → task_assign → 子进程 argv → 结构化事件 → Session/TaskMessage`。

---

## 1. 任务意图最短路由表（Agent Intent Router）

| Agent 当前待办任务类型 | 按序必读文档（1 → 2 → 3） |
|---|---|
| **上游加字段透传/组装给下游**（高频任务参数变更） | [参数组装与字段映射](integrations/topology-and-mapping.md) → [Python 扫描器下游契约](integrations/downstream/python-scanners.md) → [入向接口参考](contracts/api-reference.md) |
| **新增/修改本仓对外接口或命令** | [入向接口参考](contracts/api-reference.md) → [Gin API 接入组件](architecture/webserver-api.md) → [错误码字典](contracts/error-codes.md) |
| **对接新下游 / 修改返回解析** | [上下游集成总览](integrations/index.md) → 对应 `integrations/downstream/<target>.md` → [错误码字典](contracts/error-codes.md) |
| **修改业务校验规则 / 状态流转逻辑** | [业务能力总表](business/index.md) → 对应 `business/<workflow>.md` → [核心数据模型](business/domain-models/index.md) |
| **修改任务派发 / Agent 注册 / SSE 回流** | [异步任务编排与 Agent 执行端](architecture/agent-worker.md) → [主干调用链全景](overview/callchain-panorama.md) → [排障 Runbook](operations/runbook-and-observability.md) |
| **修改指纹 DSL / CVE 匹配 / 安全评分** | [核心扫描引擎](architecture/scan-engine.md) → [WF-01 基础设施扫描](business/ai-infra-scan.md) → [高危雷区与历史陷阱](operations/pitfalls-and-adr.md) |
| **定位报错 / 异常码 / 降级原因** | [错误码字典](contracts/error-codes.md) → [主干调用链全景](overview/callchain-panorama.md) → [排障 Runbook](operations/runbook-and-observability.md) |
| **跨模块重构 / 评估联动修改与跑单测** | [模块依赖矩阵](architecture/module-dep-matrix.md) → [高危雷区与历史陷阱](operations/pitfalls-and-adr.md) → [构建与单测映射](operations/dev-and-test.md) |
| **理解项目全貌 / 术语对齐** | [系统技术架构](overview/system-architecture.md) → [业务架构全景](overview/business-architecture.md) → [领域术语与符号映射](overview/glossary.md) |

---

## 2. 源码路径/核心文件 → 文档反向索引（Source-to-Doc Reverse Index）

> 当用户直接指定修改某个源码目录或文件时，由此表 O(1) 反查对应知识文档：

| 仓库源码路径（前缀或关键文件） | 架构模型 / 角色 | 首选关联文档 | 关联上下游/业务文档 |
|---|---|---|---|
| `cmd/cli/cmd/{root,scan,webserver,api_checker}.go` | `UI & CLI` | [`architecture/ui-and-cli.md`](architecture/ui-and-cli.md) | [`contracts/configuration.md`](contracts/configuration.md) |
| `cmd/agent/main.go`、`common/agent/` | `Async Worker` | [`architecture/agent-worker.md`](architecture/agent-worker.md) | [`integrations/downstream/python-scanners.md`](integrations/downstream/python-scanners.md) |
| `common/websocket/{server,task.go,api.go,model_api.go,knowledge*_api.go}` | `API Service` | [`architecture/webserver-api.md`](architecture/webserver-api.md) | [`contracts/api-reference.md`](contracts/api-reference.md) |
| `common/websocket/{task_manager,agent,sse_manager}.go` | `Async Worker` | [`architecture/agent-worker.md`](architecture/agent-worker.md) | [`business/index.md`](business/index.md) |
| `common/fingerprints/`、`pkg/vulstruct/`、`internal/mcp/`、`common/runner/` | `Core Engine` | [`architecture/scan-engine.md`](architecture/scan-engine.md) | [`business/ai-infra-scan.md`](business/ai-infra-scan.md) |
| `pkg/database/`、`pkg/httpx/`、`common/utils/`、`common/middleware/` | `Data & Adapter` | [`architecture/data-and-adapter.md`](architecture/data-and-adapter.md) | [`business/domain-models/index.md`](business/domain-models/index.md) |
| `common/agent/{mcp_task,prompt_tasks,agent_task,skill_task,parse_cmdline}.go` | `Downstream Wrapper` | [`integrations/topology-and-mapping.md`](integrations/topology-and-mapping.md) | [`integrations/downstream/python-scanners.md`](integrations/downstream/python-scanners.md) |
| `common/utils/models/openai.go`、`pkg/database/model.go` | `LLM Gateway Wrapper` | [`integrations/downstream/llm-gateway.md`](integrations/downstream/llm-gateway.md) | [`contracts/configuration.md`](contracts/configuration.md) |
| `common/utils/api.go` | `HTTP Wrapper` | [`integrations/downstream/task-server.md`](integrations/downstream/task-server.md) | [`integrations/index.md`](integrations/index.md) |
| `common/apichecker/`、`services/api_checker/` | `Reverse Proxy` | [`integrations/downstream/api-checker.md`](integrations/downstream/api-checker.md) | [`contracts/api-reference.md`](contracts/api-reference.md) |
| `frontend/src/` | `UI` | [`architecture/ui-and-cli.md`](architecture/ui-and-cli.md) | [`operations/deployment-and-runtime.md`](operations/deployment-and-runtime.md) |
| `data/{fingerprints,vuln,vuln_en,mcp,eval,agents}/` | `Rule Data` | [`business/domain-models/index.md`](business/domain-models/index.md) | [`operations/boundary.md`](operations/boundary.md) |
| `AIG-PromptSecurity/`、`agent-scan/`、`mcp-scan/`、`skill-scan/` | `Python Subprocess` | [`integrations/downstream/python-scanners.md`](integrations/downstream/python-scanners.md) | [`operations/dev-and-test.md`](operations/dev-and-test.md) |
| `Dockerfile*`、`docker-compose*.yml`、`trpc_go.yaml`、`start.sh` | `Deploy Config` | [`operations/deployment-and-runtime.md`](operations/deployment-and-runtime.md) | [`contracts/configuration.md`](contracts/configuration.md) |

---

## 3. 模块技术能力清单（Component Registry）

| 组件标识 | 框架模型 | 核心源码路径 | 核心入口符号（`路径:行号`） | 上游调用方 | 下游依赖 | 文档 |
|---|---|---|---|---|---|---|
| `webserver-api` | `API` | `common/websocket/` | `RunWebServer` (`common/websocket/server.go:47`) | CLI / SPA / 第三方 | `task-manager`、`data-adapter` | [`architecture/webserver-api.md`](architecture/webserver-api.md) |
| `agent-worker` | `Worker` | `common/websocket/task_manager.go`、`common/agent/agent.go` | `dispatchTask` (`common/websocket/task_manager.go:257`)、`Agent.Start` (`common/agent/agent.go:98`) | `webserver-api` | `scan-engine`、Python 子进程 | [`architecture/agent-worker.md`](architecture/agent-worker.md) |
| `scan-engine` | `Engine` | `common/fingerprints/`、`pkg/vulstruct/`、`internal/mcp/`、`common/runner/` | `Rule.Eval` (`common/fingerprints/parser/synax.go:220`)、`RunEnumeration` (`common/runner/runner.go:419`) | `agent-worker`、CLI | `data-adapter` | [`architecture/scan-engine.md`](architecture/scan-engine.md) |
| `data-adapter` | `DAO` | `pkg/database/`、`pkg/httpx/`、`common/utils/` | `InitDB` (`pkg/database/config.go:59`)、`RunCmdWithContext` (`common/utils/utils.go:480`) | 全仓 | SQLite / 模型网关 | [`architecture/data-and-adapter.md`](architecture/data-and-adapter.md) |
| `ui-and-cli` | `UI-CLI` | `cmd/cli/`、`frontend/src/` | `Execute` (`cmd/cli/cmd/root.go:37`) | 用户终端 | `webserver-api` | [`architecture/ui-and-cli.md`](architecture/ui-and-cli.md) |

---

## 4. 业务流程与下游依赖速查

| 流程 ID | 名称 | 专页 | 主要下游 |
|---|---|---|---|
| `WF-01` | AI 基础设施扫描 | [`business/ai-infra-scan.md`](business/ai-infra-scan.md) | 指纹 DSL / CVE 引擎 / LLM 网关 |
| `WF-02` | MCP 服务安全审计 | [`business/mcp-scan.md`](business/mcp-scan.md) | `mcp-scan` Python 子进程 |
| `WF-03` | 模型越狱评测 | [`business/model-redteam.md`](business/model-redteam.md) | `AIG-PromptSecurity`、附件回传 |
| `WF-04` | Agent 工作流测试 | [`business/agent-scan.md`](business/agent-scan.md) | `agent-scan` Python 子进程 |
| `WF-05` | Skill 代码审计 | [`business/skill-scan.md`](business/skill-scan.md) | `skill-scan` Python 子进程 |

- **全景认知**：[系统技术架构](overview/system-architecture.md) · [业务架构全景](overview/business-architecture.md) · [主干调用链全景](overview/callchain-panorama.md) · [领域术语与符号映射](overview/glossary.md)
- **上下游与契约**：[上下游集成总览](integrations/index.md) · [参数组装映射](integrations/topology-and-mapping.md) · [入向接口参考](contracts/api-reference.md) · [错误码字典](contracts/error-codes.md) · [配置手册](contracts/configuration.md)
- **业务与数据**：[业务流程总表](business/index.md) · [核心领域与数据模型](business/domain-models/index.md)
- **验证、雷区与边界**：[构建与单测映射](operations/dev-and-test.md) · [部署与运行时](operations/deployment-and-runtime.md) · [排障 Runbook](operations/runbook-and-observability.md) · [高危雷区与历史陷阱](operations/pitfalls-and-adr.md) · [认知边界声明](operations/boundary.md)
- **SOP 外部权威页（仅链接，不改写）**：[apis/](apis/index.md) · [devops/](devops/env.md) · [integration_test/](integration_test/integration_test.md) · [sqls/](sqls/README.md) · [unittest/](unittest/unittest.md)
