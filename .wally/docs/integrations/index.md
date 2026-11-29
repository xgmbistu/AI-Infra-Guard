---
kind: integration
scope: integrations-catalog-and-bidirectional-topology
status: draft
origin: generated
source_paths: [common/websocket/server.go, common/websocket/task_manager.go, common/agent/agent.go, common/utils/api.go, common/utils/models/openai.go, common/apichecker/proxy.go, common/websocket/update_api.go, common/utils/chromium/screenshot.go, cmd/cli/cmd/api_checker.go]
symbols: [RunWebServer, SubmitTask, dispatchTask, HandleAgentEvent, processMessage, UploadFile, NewOpenAI, NewWithModelStore, HandleTriggerDataUpdate, NewWebScreenShotWithOptions]
upstream: [overview/glossary.md, overview/system-architecture.md]
downstream: [integrations/topology-and-mapping.md, integrations/downstream/python-scanners.md, integrations/downstream/llm-gateway.md, integrations/downstream/task-server.md, integrations/downstream/api-checker.md]
---

# 集成总览：上游触发源 ↔ 本仓编排 ↔ 四类下游

本页是 integrations 分册入口，汇总所有跨进程/跨网络边界。逐字段映射见 [`topology-and-mapping.md`](topology-and-mapping.md)，术语见 [`../overview/glossary.md`](../overview/glossary.md)。

## 1. 双向拓扑

```mermaid
graph LR
  U1["前端 POST 与 SSE 订阅"] --> C["webserver 编排层"]
  U2["CLI 命令入口"] --> C
  U3["模型与 Agent 配置库"] --> C
  C --> D1["四个 Python 扫描器"]
  C --> D2["OpenAI 兼容模型网关"]
  C --> D3["webserver 回连 HTTP API"]
  C --> D4["API Checker 反向代理"]
  C --> D5["GitHub data-sync"]
  C --> D6["Chromium 截图"]
  D1 --> D3
  D6 --> D3
```

- 上游触发源：前端 `POST /api/v1/app/taskapi/tasks` 由 `common/websocket/server.go:285` 挂载，处理函数 `SubmitTask` 在 `common/websocket/server.go:286`；`webserver` 装配入口 `common/websocket/server.go:47`。
- 本仓编排：`common/websocket/task_manager.go:257` `dispatchTask` 选 Agent 并下发；`common/agent/agent.go:232` `processMessage` 执行分发；`common/websocket/task_manager.go:539` `handleEvent` 将事件落库并推 SSE。
- 下游分四类：Python 子进程（结构化 stdout）、模型网关（OpenAI 兼容 SSE）、回连 HTTP（文件/知识库）、API Checker（SSE 反向代理）；另有两条数据获取支线（GitHub、Chromium）。

## 2. 仓内组件「上游有谁 ↔ 下游调谁」

| 仓内组件 | 上游有谁 | 下游调谁 | 权威锚点 |
|---|---|---|---|
| `common/websocket/server.go` Gin 路由 | 前端 SPA、CLI、API 调用方 | `SubmitTask`、`AgentManager`、`SSEManager`、API Checker 代理 | `common/websocket/server.go:47,285` |
| `common/websocket/api.go` `SubmitTask` | HTTP `POST /api/v1/app/taskapi/tasks` | `TaskManager.AddTaskApi` | `common/websocket/api.go:299,651` |
| `common/websocket/task_manager.go` `dispatchTask` | `AddTaskApi` 落库的 `TaskCreateRequest` | WebSocket `task_assign` → Agent | `common/websocket/task_manager.go:257,412` |
| `common/agent/agent.go` Agent 执行端 | `task_assign` WS 消息 | 四个 `Task.Execute` + WS 事件回传 | `common/agent/agent.go:232,266-296` |
| `common/agent/parse_cmdline.go` | 子进程 stdout 行 | `TaskCallbacks` → WS → SSE | `common/agent/parse_cmdline.go:86,101-208` |
| `common/utils/api.go` 回连客户端 | Agent 任务封装、评测与漏洞模块 | webserver 五个 HTTP 端点 | `common/utils/api.go:69,130,199,237,282` |
| `common/utils/models/openai.go` | `model_api.go`、`tasks.go`、`plugins.go` | 外部 OpenAI 兼容端点 | `common/utils/models/openai.go:67,94,121,141` |
| `common/apichecker/proxy.go` | 浏览器/CLI 请求 | Python checker 上游 + 模型库 | `common/apichecker/proxy.go:80,113,124` |
| `cmd/cli/cmd/api_checker.go` | `ai-infra-guard api-checker` 命令 | `services/api_checker/server.py` 或 `main.py` | `cmd/cli/cmd/api_checker.go:53,63-81` |

## 3. 外部下游全量清单（按是否有真实源码证据）

| 外部下游 | 触发任务 / 调用点 | 源码证据 | 边界说明 |
|---|---|---|---|
| `mcp-scan` Python 扫描器 | `McpTask.Execute` `common/agent/mcp_task.go:45,211-213` | 有：`mcp-scan/mcp_scan/main.py:84`、`mcp-scan/mcp_scan/utils/aig_logger.py:28-153` | 仓内含完整 Python 源码 |
| `AIG-PromptSecurity` Python | `ModelRedteamReport.Execute` `common/agent/prompt_tasks.go:66,219-221` | 有：`AIG-PromptSecurity/cli_run.py:51`、`AIG-PromptSecurity/cli/aig_logger.py:27-60` | 仓内含完整 Python 源码 |
| `agent-scan` Python 扫描器 | `AgentTask.Execute` `common/agent/agent_task.go:57,155-157` | 有：`agent-scan/agent_scan/main.py:91`、`agent-scan/agent_scan/utils/aig_logger.py:82-170` | 仓内含完整 Python 源码 |
| `skill-scan` Python 扫描器 | `SkillTask.Execute` `common/agent/skill_task.go:46,172-174` | 有：`skill-scan/skill_scan/main.py:84`、`skill-scan/skill_scan/utils/aig_logger.py:10-129` | 仓内含完整 Python 源码；URL 模式为存量死路径 |
| OpenAI 兼容 LLM 网关 | `common/websocket/model_api.go:334`、`common/agent/tasks.go:433` | 有客户端：`common/utils/models/openai.go:67,94,121,141` | 服务端为 `[外部黑盒：本仓未包含服务端实现]` |
| webserver 回连 HTTP API | `common/utils/api.go:69,130,199,237,282` | 有客户端 + 服务端：`common/websocket/server.go:141,150,159,222,234` | 同仓进程间 HTTP，非外部服务 |
| API Checker Python 服务 | `cmd/cli/cmd/api_checker.go:53,65-76`；`common/apichecker/proxy.go:113-119` | 有：`services/api_checker/server.py:2094-2157`、`services/api_checker/README.md:74-80` | checker 服务在仓内；被探测的中转站是外部黑盒 |
| GitHub data-sync | `POST /api/v1/system/update-data` → `common/websocket/server.go:325` | 有：`common/websocket/update_api.go:42-45,232-244` | GitHub 远端仓库为 `[外部黑盒：本仓未包含服务端实现]` |
| Chromium 截图 | `common/runner/ai.go:108-129`；`common/agent/tasks.go:557,570` | 有：`common/utils/chromium/screenshot.go:53-80` | 浏览器二进制为系统依赖，经 go-rod 本地启动 |

## 4. 页面导航与阅读顺序

1. [`topology-and-mapping.md`](topology-and-mapping.md)：入向字段 → 下游字典键 → stdout → SSE 的逐字段映射矩阵。
2. [`downstream/python-scanners.md`](downstream/python-scanners.md)：四扫描器 argv 全集、stdout 六类 schema、状态转换。
3. [`downstream/llm-gateway.md`](downstream/llm-gateway.md)：模型网关请求组装、探针、重试与 token 计数。
4. [`downstream/task-server.md`](downstream/task-server.md)：Agent 回连五个 HTTP 调用的键、Header、超时与解包。
5. [`downstream/api-checker.md`](downstream/api-checker.md)：反向代理、SSE 凭据注入与 CLI 发现顺序。
6. 架构背景：[`../overview/system-architecture.md`](../overview/system-architecture.md)；术语表：[`../overview/glossary.md`](../overview/glossary.md)。

## 5. 共变耦合与修改清单（Co-Change Playbook）

- 新增外部下游 → 在本页清单补「源码证据 + 边界」两列，并在对应 `downstream-contract` 页展开契约。
- 改入口路由（`common/websocket/server.go:285,325`）→ 同步 [`topology-and-mapping.md`](topology-and-mapping.md) 与任务 API 契约。
- 改回连端点（`common/utils/api.go:69,130,199,237,282`）→ 同步 [`downstream/task-server.md`](downstream/task-server.md) 及服务端路由表。
- 改进程发现或 CLI 入口 → 同步 [`downstream/python-scanners.md`](downstream/python-scanners.md) 与 [`downstream/api-checker.md`](downstream/api-checker.md)。
- 外部黑盒行为变化（模型网关、GitHub、中转站）无法在本仓修复：只能通过配置或适配层吸收，参见各契约页的「外部黑盒」标注。
