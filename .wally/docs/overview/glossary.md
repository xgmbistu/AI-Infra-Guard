---
kind: panorama
scope: glossary
status: draft
origin: generated
source_paths: [common/agent/types.go, common/websocket/task.go, common/websocket/task_manager.go, pkg/database/task.go, common/fingerprints/parser/parser.go]
symbols: [TaskCreateRequest, Session, TaskStatusTodo, TaskTypeAIInfraScan, FingerPrint, AgentMsgTypeResultUpdate]
upstream: [INDEX.md]
downstream: [business/domain-models/index.md, contracts/api-reference.md]
---

# 领域术语与代码符号精确映射表

本表消除「任务 / 会话 / 指纹 / 漏报」等需求话术与 Go 结构体、常量字面量之间的命名鸿沟，供 Agent 将自然语言需求精确翻译为代码符号。所有锚点均为仓库根相对路径 + 行号。

## 1. 自然语言术语 ↔ 源码符号映射字典

| 需求/业务常见叫法（含别名/缩写） | 精确技术与业务定义 | 源码对应类 / 表 / 字段 / 枚举 | 权威定义位置（`路径:行号`） |
|---|---|---|---|
| 任务 / 扫描任务 / Session | 一次扫描请求，以 `session_id` 全局唯一；在 SQLite 中即 `sessions` 表一行 | `TaskCreateRequest` / `database.Session` | `common/websocket/task.go:39`、`pkg/database/task.go:46` |
| 任务类型 / 扫描类型 | 驱动 Agent 侧 `TaskInterface` 分发的字面量（`AI-Infra-Scan`、`Mcp-Scan`、`Model-Redteam-Report`、`Agent-Scan`、`Skill-Scan`） | `TaskTypeAIInfraScan` 等常量 / `TaskInterface` | `common/agent/types.go:74-82`、`common/agent/tasks.go:76` |
| 任务状态 / 进度条 | 服务端状态为 `todo/doing/done/error/terminated`；Agent 侧另有 `pending/running/complete/failed` | `TaskStatusTodo` 等 / `TaskStatusPending` 等 | `common/websocket/task_manager.go:47-56`、`common/agent/types.go:43-48` |
| 步骤 / 计划项 | 子进程 stdout 解析出的 `newPlanStep` 子任务，前端按 `stepId` 渲染进度 | `SubTask` / `PlanUpdateEvent` | `common/agent/types.go:282`、`common/websocket/task.go:70` |
| 事件 / SSE 推送 | Agent 通过 WebSocket 上报、服务端落 `task_messages` 表并原样推给前端的 `planUpdate`/`toolUsed`/`resultUpdate` 等消息 | `TaskMessage` / `WSMessage` | `pkg/database/task.go:69`、`common/websocket/types.go:63` |
| 指纹 / 指纹规则 | 用 DSL 描述 HTTP body/header/icon-hash 匹配条件的 YAML 规则，编译为 `Rule` 后对响应求值 | `parser.FingerPrint` / `Rule` | `common/fingerprints/parser/parser.go:65`、`common/fingerprints/parser/synax.go:41` |
| 漏洞库 / CVE 规则 | 按组件名 + 版本区间匹配 CVE 的 YAML 条目，加载进 `AdvisoryEngine.ads` | `VersionVul` / `AdvisoryEngine` | `pkg/vulstruct/scanner.go:46`、`pkg/vulstruct/advisory.go:33` |
| 模型配置 / 模型槽位 | 保存在 `models` 表中的 OpenAI 兼容端点凭据；`extra_headers` 与 `extra_body` 支持 OpenRouter 风格路由 | `database.Model` / `ModelParams` | `pkg/database/model.go:39`、`pkg/database/model.go:28` |
| 安全评分 | 基于检出 CVE 严重度分桶计算的 `sec_score`，由 `CalcSecScore` 产出 | `CallbackReportInfo` / `CalcSecScore` | `common/runner/runner.go:761` |
| AIG 模式 / 结构化日志 | Python 子进程的 `--aig-mode` 开关，打开后 stdout 逐行输出 `{"type","content"}` JSON，由 Go `ParseStdoutLine` 解析 | `CmdContent` / `ParseStdoutLine` | `common/agent/parse_cmdline.go:59`、`common/agent/parse_cmdline.go:86` |
| Agent（执行端） | 独立进程，连接 `ws://<server>/api/v1/agents/ws` 注册并等待 `task_assign` | `Agent` / `AgentInfo` | `common/agent/agent.go:74`、`common/agent/types.go:84` |
| Webserver（服务端） | Gin HTTP 服务，暴露 REST/SSE/Swagger/静态 SPA，并托管 AgentManager/TaskManager | `RunWebServer` | `common/websocket/server.go:47` |

## 2. 易混概念严格辨析（Disambiguation）

| 概念 A（`源码符号`） | 概念 B（`源码符号`） | 关键差异（粒度 / 读写时机 / 存储位置 / 混用后果） | 对照源码锚点 |
|---|---|---|---|
| `TaskCreateRequest`（入向 HTTP 请求体） | `TaskRequest`（WebSocket `task_assign` 载荷） | 前者是用户提交形态，字段为 `taskType`/`params`；后者是 Agent 执行形态，字段为 `taskType`/`params`（`json.RawMessage`）。`dispatchTask` 会把 `model_id` 替换为完整 `model` 对象后再下发 | `common/websocket/task.go:39` vs `common/agent/types.go:125`、`common/websocket/task_manager.go:288-394` |
| `database.Session.Status`（`todo/doing/done/error/terminated`） | `StatusUpdateEvent.AgentStatus`（`running/completed/failed`） | 前者是服务端任务生命周期，落 SQLite；后者是 Python 子进程步骤状态，仅用于 SSE 渲染。混用会导致终态判定失效 | `common/websocket/task_manager.go:51` vs `common/agent/types.go:257` |
| `AgentStatus`（Agent 侧枚举 `idle/running/...`） | `AgentConnection`（服务端 WebSocket 连接对象） | 前者是上报的状态字面量；后者才是服务端选人（`GetAvailableAgents`）的真实依据，按 `isActive` 与心跳判定 | `common/agent/types.go:57` vs `common/websocket/agent.go:67`、`common/websocket/agent.go:513` |
| `parser.Rule.Eval`（指纹 DSL 求值） | `Rule.AdvisoryEval`（CVE 版本区间求值） | 前者消费 `Config{Body,Header,Icon,Hash}`；后者消费 `AdvisoryConfig{Version,IsInternal}`。两者共用 AST 但输入不同 | `common/fingerprints/parser/synax.go:220` vs `common/fingerprints/parser/synax.go:327` |
| `data/fingerprints/`（判定组件是什么） | `data/vuln/` + `data/vuln_en/`（判定组件有什么 CVE） | 指纹在前、漏洞匹配在后；`Runner.initFingerprints` 与 `Runner.initVulnerabilityDB` 分别加载，语言由 `lang` 切换 | `common/runner/runner.go:102`、`common/runner/runner.go:702` |

## 3. 代码命名与枚举惯例

- **任务类型字面量固定集合**：`Test-Demo`、`AI-Infra-Scan`、`Mcp-Scan`、`Model-Redteam-Report`、`Model-Jailbreak`、`Agent-Scan`、`Skill-Scan`，定义于 `common/agent/types.go:74-82`，对外 `POST /api/v1/app/taskapi/tasks` 则使用小写下划线别名（`mcp_scan`、`ai_infra_scan`、`model_redteam_report`、`agent_scan`、`skill_scan`），映射见 `common/websocket/api.go:322-650`。
- **WebSocket 消息方向约定**：`register`/`resultUpdate`/`actionLog`/`toolUsed`/`newPlanStep`/`statusUpdate`/`planUpdate`/`error` 为 Agent → Server；`register_ack`/`task_assign`/`terminate` 为 Server → Agent，分别见 `common/agent/types.go:24-40` 与 `common/websocket/agent.go:35-65`。
- **SSE 事件类型与 WS 事件类型刻意同名**（`liveStatus`、`planUpdate`、`newPlanStep`、`statusUpdate`、`toolUsed`、`actionLog`、`resultUpdate`、`error`），服务端 `handleEvent` 原样透传并落库，见 `common/websocket/task_manager.go:539-569`。
- **环境变量前缀**：`AIG_*` 为本仓自有配置（如 `AIG_SERVER`、`AIG_API_CHECKER_URL`、`AIG_MCP_SCAN_DIR`），无前缀的 `DB_PATH`、`FILE_UPLOAD_DIR`、`eval_*` 为沿用历史约定，全集见 [`contracts/configuration.md`](../contracts/configuration.md)。

## 4. 术语落点导航与维护纪律

| 术语类别 | 权威定义页 | 消费页 |
|---|---|---|
| 任务 / 事件 / 状态 / 步骤 | 本页第 1–3 节 | [`business/domain-models/index.md`](../business/domain-models/index.md)、[`contracts/api-reference.md`](../contracts/api-reference.md) |
| 指纹 / CVE / 评分 / MCP 插件 | [`architecture/scan-engine.md`](../architecture/scan-engine.md) | [`business/ai-infra-scan.md`](../business/ai-infra-scan.md) |
| 模型槽位 / 环境变量 / 密钥规则 | [`contracts/configuration.md`](../contracts/configuration.md) | [`integrations/downstream/llm-gateway.md`](../integrations/downstream/llm-gateway.md) |

新增术语必须先在本页锁定中英文叫法与 `path:line` 权威锚点，再在对应叶子页引用；若源码字面量改名，必须同步本表、`overview/business-architecture.md` 与相关契约页，避免 Agent 按旧术语改错对象。
