---
kind: operations
scope: runbook-and-observability
status: draft
origin: generated
source_paths: [trpc_go.yaml, common/websocket/version_api.go, common/websocket/update_api.go, common/websocket/sse_manager.go, common/websocket/api.go, common/websocket/task_manager.go, common/websocket/agent.go, common/websocket/server.go, common/agent/parse_cmdline.go, common/utils/runtime_paths.go, pkg/database/task.go, pkg/database/config.go, services/api_checker/server.py]
symbols: [HandleVersionCheck, HandleGetUpdateStatus, HandleTriggerDataUpdate, SSEManager, SendEvent, isTerminalTaskStatus, shouldIgnoreAgentEvent, ParseStdoutLine, ResolveUvBin, TaskMessage]
upstream: [operations/deployment-and-runtime.md, overview/glossary.md]
downstream: [operations/pitfalls-and-adr.md, devops/test-env-deploy.md, integration_test/integration_test.md]
---

# 运维手册与可观测性信号

本页给出「先看哪个信号、再沿哪条调用链定位」的排障路径。所有阈值与接口均取自源码字面量：日志配置见 `trpc_go.yaml:1-13`，Agent 心跳常量见 `common/websocket/agent.go:35-40`，SSE 心跳见 `common/websocket/sse_manager.go:105-151`。部署拓扑见 [`./deployment-and-runtime.md`](./deployment-and-runtime.md)，已知陷阱见 [`./pitfalls-and-adr.md`](./pitfalls-and-adr.md)。

## 1. 诊断信号总览

| 信号类别 | 入口 | 能回答的问题 | 锚点 |
|---|---|---|---|
| 服务端日志 | `./logs/trpc.log` | 任务创建/分发/事件推送是否发生、错误细节 | `trpc_go.yaml:6-12` |
| 前端可见版本 | `GET /api/v1/version` | 运行版本与 CHANGELOG 是否加载 | `common/websocket/server.go:309-319` |
| 远端版本检查 | `GET /api/v1/system/version` | 当前版本、GitHub 最新版本、是否需要升级 | `common/websocket/version_api.go:83-118` |
| 数据同步状态 | `GET /api/v1/system/update-data` | 同步是否在跑、成功与否、更新文件数 | `common/websocket/update_api.go:123-140` |
| SSE 进度流 | `GET /api/v1/app/tasks/sse/:sessionId` | 连接是否建立、事件是否实时到达 | `common/websocket/server.go:214` |
| 任务状态 | `GET /api/v1/app/taskapi/status/:id` | `status` 与累积的 `log` 文本 | `common/websocket/server.go:289`、`common/websocket/api.go:723-747` |
| 事件落库 | `task_messages` 表 | 断线期间的事件是否仍被保存 | `pkg/database/task.go:69-80`、`common/websocket/task_manager.go:548-553` |
| Agent 心跳 | WS ping/pong | Agent 是否在线、是否被判失效 | `common/websocket/agent.go:358-415` |
| api-checker 健康 | `GET /healthz` | uvicorn 进程与关键开关是否生效 | `services/api_checker/server.py:2067-2075` |

## 2. 信号明细与阈值

### 2.1 日志配置

`trpc_go.yaml` 只配置 `plugins.log.default` 两路输出：console 级别 `info`，file 级别 `debug`，文件路径 `./logs/trpc.log`，`max_size: 10`（MB）、`max_backups: 10`、`max_age: 7`、`compress: false`（`trpc_go.yaml:1-13`）。因此**控制台看不到 debug，但文件里有**；排查事件推送细节必须看文件日志。日志初始化发生在 `RunWebServer` 开头（`common/websocket/server.go:49`）。

### 2.2 版本与同步接口

| 接口 | 处理函数 | 返回要点 | 降级行为 |
|---|---|---|---|
| `GET /api/v1/version` | 内联闭包 | `version` 与 `changelog`；读不到 `CHANGELOG.md` 时 `changelog` 为空串 | 不报错，见 `common/websocket/server.go:309-319` |
| `GET /api/v1/system/version` | `HandleVersionCheck` | `VersionCheckResponse` 含 `current_version`、`latest_version`、`update_required`、`message` | 拉取失败时仍返回 200、`status:1`，见 `common/websocket/version_api.go:83-99` |
| `GET /api/v1/system/update-data` | `HandleGetUpdateStatus` | `UpdateStatus`：`running`、`success`、`started_at`、`finished_at`、`message`、`files_updated`、`ref` | 上次失败时外层 `status:1`，见 `common/websocket/update_api.go:123-140` |
| `POST /api/v1/system/update-data` | `HandleTriggerDataUpdate` | 异步触发，固定 `ref=main`、全部分录；重复触发返回「sync already running」 | 见 `common/websocket/update_api.go:154-191` |

`getLatestVersion` 请求的是 GitHub releases 的 `latest` HTML 页（`githubReleasesLatestURL`，`common/websocket/version_api.go:40`），用 302 的 `Location` 头取 tag，缓存 10 分钟（`common/websocket/version_api.go:43`）、超时 10 秒（`common/websocket/version_api.go:46`）；**任何失败都降级为「当前版本」且无错误**（`common/websocket/version_api.go:135-192`）。所以「永远显示已最新」不等于真的没有新版本，也可能是网络不可达。

### 2.3 SSE、任务状态与事件表

| 信号 | 关键行为 | 锚点 |
|---|---|---|
| SSE 建连 | `AddConnection` 校验 `http.Flusher`，同 `sessionId` 旧连接被关闭，写入 `connected` 事件 | `common/websocket/sse_manager.go:55-103` |
| SSE 心跳 | 每 10 秒发一条 `liveStatus` 心跳，文本为「思考中...」 | `common/websocket/sse_manager.go:107-131` |
| SSE 事件 | `SendEvent` 找不到连接时返回「连接不存在」错误；事件格式为 `id`/`event`/`data` | `common/websocket/sse_manager.go:166-178`、`common/websocket/sse_manager.go:198-201` |
| 任务创建 | `AddTask` 等待 SSE 连接，timeout 100 秒，循环中每 500ms 检查一次 | `common/websocket/task_manager.go:122-130` |
| 事件处理 | `handleEvent` **先** `StoreEvent` 落库，**再** `SendEvent` 推送；推送失败仅记日志 | `common/websocket/task_manager.go:539-565` |
| 状态接口 `log` | 从事件表取 `actionLog` 的 `EventData`，拼接 `ActionLog` 字段 | `common/websocket/api.go:723-747` |
| 事件表 | `TaskMessage` 字段 `id`/`session_id`/`type`/`event_data`/`timestamp`；建 `(session_id,timestamp)` 与 `(session_id,type)` 索引 | `pkg/database/task.go:69-80`、`pkg/database/task.go:115-116` |

注意 `AddTask` 的注释写「状态为 todo」但实际赋值 `TaskStatusDoing`（`common/websocket/task_manager.go:99-112`）；而 `AddTaskApi` 留的是 `TaskStatusTodo`（`common/websocket/task_manager.go:165-178`）。看状态字段时须区分走的是哪条入口。

### 2.4 Agent WebSocket 心跳

| 常量 | 值 | 含义 | 锚点 |
|---|---|---|---|
| `maxMessageSize` | `512 * 1024 * 1024`（512MB） | 读消息上限 | `common/websocket/agent.go:37` |
| `pongWait` | `120s` | 等待 pong 的超时 | `common/websocket/agent.go:38` |
| `pingPeriod` | `(pongWait * 8) / 10`，即 96s | 服务端 ping 周期 | `common/websocket/agent.go:39` |
| `writeWait` | `60s` | 写超时 | `common/websocket/agent.go:40` |

`writePump` 每 `pingPeriod` 发 `PingMessage`，失败后 sleep 1 秒重试一次，再失败就把 `isActive` 置为 false 并停止心跳（`common/websocket/agent.go:358-415`）。`GetAvailableAgents` 依赖 `isActive` 选人，因此心跳失败会直接表现为「没有可用的Agent」。

## 3. 症状 → 根因决策树

```mermaid
flowchart TD
    S["症状：任务无进展"] --> A{"状态卡在 todo 或 doing"}
    S --> B{"Agent 事件未出现在前端"}
    S --> C{"Python 子进程无结构化输出"}
    S --> D{"数据同步失败"}
    A --> A1["无可用 Agent：检查心跳与 isActive"]
    A --> A2["SSE 未连上 100 秒超时被清理"]
    B --> B1["终态拦截 shouldIgnoreAgentEvent"]
    B --> B2["断连只落库不补推 task_messages"]
    C --> C1["stdout 非 JSON 行被直接打印"]
    C --> C2["uv 或目录解析失败"]
    D --> D1["ref 校验或目录白名单拒绝"]
    D --> D2["git clone 失败"]
```

| 编号 | 症状 | 决策路径与判据 | 根因定位锚点 | 处置 |
|---|---|---|---|---|
| 1 | 任务一直 `todo`/`doing` | 查日志「没有可用的Agent」→ 若出现，看 `GetAvailableAgents` 与 `isActive`；若无，查「SSE连接建立超时」 | `common/websocket/task_manager.go:184-188`、`common/websocket/task_manager.go:267-272`、`common/websocket/task_manager.go:122-137` | 恢复 agent 容器/WS 注册；或让前端先建立 SSE 再提交任务 |
| 2 | Agent 已上报但前端无事件 | 查任务 `status` 是否已是 `done`/`error`/`terminated` → `shouldIgnoreAgentEvent` 对终态一律返回 true | `common/websocket/task_manager.go:692-712`、`common/websocket/task_manager.go:426-429` | 终态后的迟到事件按设计丢弃；从 `task_messages` 补看历史 |
| 3 | Python 子进程失败、UI 无步骤 | 看 stdout 是否出现非 JSON 原文行 → `ParseStdoutLine` 对非花括号开头或解析失败的行只 `fmt.Println`；再查 `ResolveUvBin` 与 `resolveRuntimeDir` 是否报错 | `common/agent/parse_cmdline.go:86-100`、`common/utils/runtime_paths.go:35-47`、`common/utils/runtime_paths.go:49-58` | 修正扫描器 stdout 契约、设置 `AIG_UV_BIN` 或 `AIG_*_DIR` |
| 4 | 数据同步失败 | 看 `GET /api/v1/system/update-data` 的 `message`：`invalid ref` → `validateRef`；`copy failed` → `allowedDataDirs`/路径；`git clone failed` → 远端可达性 | `common/websocket/update_api.go:65-77`、`common/websocket/update_api.go:56-63`、`common/websocket/update_api.go:232-256` | 同步固定用 `main`，通常需检查网络与容器 git |
| 5 | SSE 显示已连接但中途事件缺失 | 查 `handleEvent`：落库成功后再推 SSE，连接不存在时仅 `Debugf` 跳过，**不补推** | `common/websocket/task_manager.go:548-565`、`common/websocket/sse_manager.go:166-178` | 以 `GET /api/v1/app/taskapi/status/:id` 的 `log` 与事件表为准重建现场 |
| 6 | 版本检查永远「已是最新」 | `getLatestVersion` 在请求失败、状态码非 301/302、Location 解析失败时均返回当前版本且 `err=nil` | `common/websocket/version_api.go:135-192` | 手动访问 releases 页确认；这不是版本比较逻辑的问题 |
| 7 | agent 容器反复重启 | 看 `start_agent_container.sh`：agent 退出后 2 秒重启；若 api-checker 退出则容器退出 | `scripts/start_agent_container.sh:39-57`、`scripts/start_agent_container.sh:80-83` | 先看 `/healthz` 与 `AIG_API_CHECKER_DATA_DIR` 白名单校验 |

## 4. 证据采集清单

| 顺序 | 采集动作 | 期望输出 | 备注 |
|---|---|---|---|
| 1 | 记录 `GET /api/v1/version` 与 `GET /api/v1/system/version` | 运行版本、CHANGELOG 是否为空 | 两者路由不同，见 `common/websocket/server.go:309`、`common/websocket/server.go:327` |
| 2 | 记录 `GET /api/v1/system/update-data` | `running`/`success`/`message`/`files_updated` | 上次失败外层 `status:1` |
| 3 | 取 `./logs/trpc.log` 中同 `sessionId` 的日志 | 创建、SSE 等待、分发、事件推送链路 | file writer 为 debug 级别，`trpc_go.yaml:7` |
| 4 | 取 `GET /api/v1/app/taskapi/status/:id` 的 `status` 与 `log` | `log` 为所有 `actionLog` 拼接结果 | `common/websocket/api.go:723-747` |
| 5 | 查 `task_messages` 表按 `session_id` 过滤 | 断线期间事件是否仍在 | 索引见 `pkg/database/task.go:115-116` |
| 6 | 看 agent 日志心跳与 `isActive` 变化 | ping 失败重试与最终失效标记 | `common/websocket/agent.go:383-407` |
| 7 | 看 api-checker `/healthz` | `max_jobs`、`allow_http_targets`、`allow_private_targets` | `services/api_checker/server.py:2067-2075` |

数据库文件位置由 `DB_PATH` 决定（`pkg/database/config.go:46-56`），日志滚动由 `trpc_go.yaml:8-12` 控制；采集前先按 [`./deployment-and-runtime.md`](./deployment-and-runtime.md) 确认卷映射。

## 5. 共变耦合与修改清单

| 变更项 | 必须同步核对 | 验证动作 | 风险 |
|---|---|---|---|
| 调整 SSE 心跳间隔 | `common/websocket/sse_manager.go:107`、前端连接保持逻辑 | 观察 10 秒心跳是否到达 | 心跳过长被中间件断开，表现为事件缺失 |
| 调整 Agent 心跳常量 | `common/websocket/agent.go:35-40`、`common/websocket/agent.go:358-415` | 观察 `isActive` 与选人日志 | 误判在线状态，任务无法分发 |
| 修改任务状态写入 | `common/websocket/task_manager.go:99-112`、`common/websocket/task_manager.go:165-178`、`common/websocket/task_manager.go:692-712` | 核对终态拦截与 `log` 输出 | 终态拦截失效或状态语义漂移 |
| 修改事件落库/推送顺序 | `common/websocket/task_manager.go:539-565`、`pkg/database/task.go:69-80` | 断连场景下验证事件仍在库 | 只推不落库会丢失审计线索 |
| 修改日志级别或路径 | `trpc_go.yaml:1-13`、`start.sh:23`、`Dockerfile:89` | 确认 `./logs/trpc.log` 可写 | debug 丢失导致排障无证据 |
| 修改版本检查降级策略 | `common/websocket/version_api.go:135-192` | 断网下调用接口 | 降级逻辑变化可能把网络故障误报为版本落后 |

共变原则：新增诊断接口或日志字段时，必须同步更新本节信号总览与决策树，并在 [`../integration_test/integration_test.md`](../integration_test/integration_test.md) 补充对应验证场景；未实测的分支须在交付说明中标注为未验证。
