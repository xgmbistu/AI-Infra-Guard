---
kind: component
scope: module-dep-matrix
status: draft
origin: generated
source_paths: [common/websocket/server.go, common/websocket/task_manager.go, common/websocket/agent.go, common/agent/agent.go, common/agent/tasks.go, common/fingerprints/preload/preload.go, pkg/vulstruct/advisory.go, pkg/database/task.go, common/utils/api.go]
symbols: [RunWebServer, dispatchTask, HandleAgentEvent, processMessage, RunFpReqs, GetAdvisories, TaskStore, newAPIClient]
upstream: [architecture/index.md]
downstream: [operations/pitfalls-and-adr.md]
---

# 仓内模块依赖矩阵与影响面图谱

本页刻画仓内模块的真实调用边、高扇入底座与跨进程边界。组件选型见 [`architecture/index.md`](index.md)，修改高危雷区见 [`operations/pitfalls-and-adr.md`](../operations/pitfalls-and-adr.md)，跨仓/外部依赖见 [`integrations/index.md`](../integrations/index.md)。

## 1. 模块依赖拓扑图

```mermaid
graph LR
    CLI["Cobra CLI / cmd/cli"] --> WS["Webserver API / server.go"]
    UI["SPA / frontend"] --> WS
    WS --> TM["TaskManager / task_manager.go"]
    WS --> AM["AgentManager / agent.go"]
    AM --> TM
    WS --> MS["ModelStore+TaskStore"]
    TM --> MS
    TM --> AG["Agent 客户端 / common/agent"]
    AG --> PY["Python 子进程 / uv run"]
    PY --> ENG["指纹+CVE+MCP 引擎"]
    ENG --> HTTPX["HTTPX+LLM 客户端"]
    AG --> API["回连 webserver HTTP API"]
    API --> WS
```

## 2. 模块×模块真实调用边明细

| 调用方模块（Caller） | 被调方模块（Callee） | 耦合介质 | 契约符号 | 证据锚点（`路径:行号`） |
|---|---|---|---|---|
| `cmd/cli` | `common/websocket` | 同步函数调用 | `RunWebServer` | `cmd/cli/cmd/webserver.go:57` |
| `common/websocket/server.go` | `pkg/database` | 同步函数调用 | `LoadConfigFromEnv`、`InitDB`、`NewTaskStore`、`NewModelStore` | `common/websocket/server.go:61-74` |
| `common/websocket/server.go` | `common/apichecker` | 反向代理注册 | `NewWithModelStore`、`Register`、`EnableConfiguredModelResolution` | `common/websocket/server.go:82-87` |
| `common/websocket/api.go` | `common/websocket/task_manager.go` | 同步函数调用 | `AddTaskApi` | `common/websocket/api.go:651` |
| `common/websocket/task_manager.go` | `common/websocket/agent.go` | WebSocket `WriteJSON` | `WSMsgTypeTaskAssign`、`TaskContent` | `common/websocket/task_manager.go:383-412` |
| `common/websocket/task_manager.go` | `pkg/database` | GORM 同步调用 | `CreateSession`、`UpdateSessionAssignedAgent`、`StoreEvent` | `common/websocket/task_manager.go:114,282,549` |
| `common/websocket/task_manager.go` | `common/websocket/sse_manager.go` | 内存连接表 + SSE 帧 | `SendEvent` | `common/websocket/task_manager.go:556` |
| `common/websocket/agent.go` | `common/websocket/task_manager.go` | 回调注入 | `SetTaskManager`、`HandleAgentEvent` | `common/websocket/server.go:120`、`common/websocket/agent.go:477` |
| `common/agent/agent.go` | `common/agent/{mcp_task,prompt_tasks,agent_task,skill_task,tasks}.go` | 接口分发 | `TaskInterface.Execute` | `common/agent/agent.go:90`、`common/agent/tasks.go:76` |
| `common/agent/*_task.go` | `common/utils` | `exec.CommandContext` 子进程 | `ResolveUvBin`、`ResolveXxxDir`、`RunCmdWithContext` | `common/agent/mcp_task.go:203-213`、`common/utils/utils.go:480` |
| `common/agent/parse_cmdline.go` | `common/websocket/types.go` 对应事件结构 | JSON 行 → 回调 → WS | `CmdContent`、`TaskCallbacks` | `common/agent/parse_cmdline.go:86-208` |
| `common/agent/tasks.go` | `common/runner` + `common/fingerprints/preload` + `pkg/vulstruct` | 同步进程内调用 | `runner.New`、`RunEnumeration`、`RunFpReqs`、`GetAdvisories` | `common/agent/tasks.go:103`、`common/runner/runner.go:419`、`pkg/vulstruct/advisory.go:96` |
| `common/fingerprints/preload` | `pkg/httpx` | HTTP 客户端 | `HTTPX.Get/POST` | `common/fingerprints/preload/preload.go:83-100` |
| `pkg/vulstruct/advisory.go` | `common/utils/api.go` | 出站 HTTP | `LoadRemoteVulStruct` | `pkg/vulstruct/advisory.go:74` |
| `common/agent/parse_cmdline.go` | `common/utils/api.go` | 出站 HTTP（附件回传） | `UploadFile` | `common/agent/parse_cmdline.go:183` |
| `common/utils/models/openai.go` | OpenAI 兼容网关 | HTTPS SDK | `NewOpenAI`、`clientOptions`、`ChatStream` | `common/utils/models/openai.go:67,94,141` |
| `common/websocket/update_api.go` | GitHub 远端 | `git clone` 子进程 | `runDataUpdate` | `common/websocket/update_api.go:197,232-244` |

## 3. 变更爆炸半径与架构审计（Blast-Radius Audit）

- **高扇入核心底座（改签名必须全仓搜索调用点并跑全量单测）**：
  1. `common/websocket/task_manager.go:58` `TaskManager` —— 被 `common/websocket/server.go:113`、`common/websocket/api.go:651`、`task.go` 全部 Handler、`common/websocket/agent.go:477` 依赖；核心契约 `AddTaskApi`/`dispatchTask`/`HandleAgentEvent`（`task_manager.go:158,257,423`）。
  2. `common/agent/types.go:125` `TaskRequest` —— 5 个 `TaskInterface.Execute` 共用入参结构；协议键 `sessionId/taskType/params/timeout/content/countryIsoCode/attachments` 变更需同步 Go 与 Python 两侧。
  3. `pkg/database/task.go:100` `TaskStore.Init` —— 全局唯一 `sessions`/`task_messages` 表与索引的创建点，表结构或 `AutoMigrate` 变更影响所有任务落库路径。
  4. `common/agent/parse_cmdline.go:86` `ParseStdoutLine` —— 4 类 Python 扫描器 stdout 契约汇聚点；新增 `CmdContent.Type` 分支必须同步 Python `aig_logger` 的 schema。
  5. `pkg/database/config.go:59` `InitDB` —— 全局唯一 SQLite 句柄来源；`DB_PATH` 与 WAL 参数变更影响所有持久化路径。
  6. `common/utils/runtime_paths.go:49` `resolveRuntimeDir` —— 4 个 Python 子项目目录共用解析器；环境变量或探测顺序变更会同时影响 4 类任务。
- **循环依赖与函数内延迟导入（Lazy Import）记录**：
  - Go 包层面未发现循环依赖或函数体内 `import` 延迟加载（Go 编译器禁止包环）。
  - 存在**运行期回环边**：`common/websocket/update_api.go:74` `LoadRemoteVulStruct` → `pkg/vulstruct/advisory.go:74` → `common/utils/api.go:282` → `GET /api/v1/knowledge/vulnerabilities` → 回到本仓 webserver；以及 Agent 回连 `common/utils/api.go:69-235` → webserver 的 3 个接口。二者均为跨进程 HTTP 回环，修改路由前缀或 `X-APIKey` 时必须两端同步。
  - Python 侧 `aig_logger` 通过 `--aig-mode` 动态开关输出（`mcp-scan/mcp_scan/utils/aig_logger.py:88-106`），Go 侧 `ParseStdoutLine` 依赖该运行时行为，静态调用图不可见。
- **内嵌子仓 / 跨进程边界约定**：
  - `common/websocket/static/*` 由 `//go:embed static/*`（`common/websocket/server.go:44-45`）在构建期固化，前端 `frontend/dist` 经 `Dockerfile:35-36` 覆盖；改前端必须重建镜像。
  - `services/api_checker/` 为独立 Python 服务，经 `common/apichecker/proxy.go:80-92` 反向代理接入，不在同一进程。
  - 4 个 Python 扫描目录由 `common/utils/runtime_paths.go:19-33` 的 `ResolveXxxDir` 在运行期发现，可用 `AIG_*_DIR` 覆盖；不在 Go 编译单元内。

## 4. 跨仓依赖矩阵（`repo_deps` · 多仓工作区适用）

本工作区为**单仓模式**，不存在仓到仓依赖边（`repoDeps: []`）。所有外部系统均以「下游契约」形式建档，真实源码证据见 [`integrations/index.md`](../integrations/index.md) 与各 `integrations/downstream/*.md`：OpenAI 兼容模型网关（`common/utils/models/openai.go:94-107`）、GitHub 远端数据同步（`common/websocket/update_api.go:43`）、API Checker Python 服务（`common/apichecker/proxy.go:80`）、四类 Python 扫描子进程（`common/agent/*_task.go`）。

- **跨仓环检测结论**：无仓到仓循环依赖；存在两条**同仓跨进程 HTTP 回环**（数据同步加载漏洞库、Agent 回连文件/评测集），解耦边界是 `X-APIKey: zhuque` 固定头与 `/api/v1/knowledge|tasks` 路由前缀，二者必须成对修改。
