---
kind: api-contract
scope: app-tasks-agent-ws-system-version-docs-static-and-sse
status: draft
origin: generated
source_paths: [common/websocket/task.go, common/websocket/sse_manager.go, common/websocket/task_manager.go, common/websocket/update_api.go, common/websocket/version_api.go, common/websocket/server.go]
symbols: [HandleTaskSSE, HandleTaskCreate, HandleUpdateTask, HandleDeleteTask, HandleTerminateTask, HandleShare, HandleGetTaskDetail, HandleGetTaskList, HandleDownloadFile, TaskCreateRequest, TaskUpdateRequest, MergeChunksRequest, isValidSessionID, validateFileUpload, validateTaskUpdateRequest, UpdateDataRequest, UpdateStatus, VersionCheckResponse, serveStaticFallback]
upstream: [contracts/api-reference.md, contracts/api/task-api.md]
downstream: [contracts/error-codes.md, contracts/configuration.md]
---

# app/tasks、Agent WebSocket、system、静态兜底与 SSE 协议

本页覆盖 `appSecurity` 组下全部 `/api/v1/app/tasks` 路由、`/api/v1/agents/ws`、version、system、docs、images 与 `NoRoute`，并给出 SSE 连接协议、数据同步出参与版本检查出参的逐字字段。权威锚点：`common/websocket/task.go:39`、`common/websocket/sse_manager.go:74`、`common/websocket/task_manager.go:539`、`common/websocket/update_api.go:80`、`common/websocket/version_api.go:54`、`common/websocket/server.go:47`。总索引见 [`api-reference.md`](../api-reference.md)；第三方任务 API 见 [`task-api.md`](task-api.md)；错误文案见 [`error-codes.md`](../error-codes.md)。

## 1. app/tasks 全部路由

以下 12 条均挂载 `setupIdentityMiddleware`（`common/websocket/server.go:197`），Handler 均在 `common/websocket/task.go`。

| 方法 | 路径（相对 /api/v1/app/tasks） | Handler 与锚点 | 请求字段 | 成功 data | 典型状态码 |
|---|---|---|---|---|---|
| GET | 空路径 | `HandleGetTaskList` `common/websocket/task.go:789` | `q`、`taskType` query（`:793-794`） | `tasks` 数组（`:836-842`） | 200 + `status:0/1` |
| GET | /:sessionId | `HandleGetTaskDetail` `common/websocket/task.go:913` | 路径 `sessionId` | 任务详情对象（`:954-958`） | 400/500/200 |
| POST | /share | `HandleShare` `common/websocket/task.go:846` | JSON `sessionId`，`binding:"required"`（`:847-849`） | `nil`，消息 `设置分享成功`（`:905-909`） | 400/403/500/200 |
| GET | /sse/:sessionId | `HandleTaskSSE` `common/websocket/task.go:213` | 路径 `sessionId` | SSE 流（无 JSON 包络） | 400/404/500 |
| POST | 空路径 | `HandleTaskCreate` `common/websocket/task.go:271` | `TaskCreateRequest`（`:273-275`） | `sessionId`、`title`（`:319-326`） | 200 + `status:0/1` |
| POST | /uploadFile | `HandleUploadFile` `common/websocket/task.go:508` | multipart `file` | 上传结果（`:548-552`） | 200 + `status:0/1` |
| POST | /uploadChunk | `HandleUploadFileChunk` `common/websocket/task.go:570` | `fileId`/`filename`/`chunkIndex`/`totalChunks`/`chunk` | 分片结果（`:692-696`） | 200 + `status:0/1` |
| POST | /mergeChunks | `HandleMergeFileChunks` `common/websocket/task.go:718` | `MergeChunksRequest` | 合并结果（`:781-785`） | 200 + `status:0/1` |
| POST | /:sessionId/downloadFile | `HandleDownloadFile` `common/websocket/task.go:962` | JSON `fileUrl`，`binding:"required"`（`:985-987`） | 文件流，响应头由 `DownloadFile` 设置（`:1048`） | 400/404/500 |
| PUT | /:sessionId | `HandleUpdateTask` `common/websocket/task.go:379` | `TaskUpdateRequest` | `nil`（`:440-444`） | 200 + `status:0/1` |
| DELETE | /:sessionId | `HandleDeleteTask` `common/websocket/task.go:448` | 路径 `sessionId` | `nil`（`:489-493`） | 200 + `status:0/1` |
| POST | /:sessionId/terminate | `HandleTerminateTask` `common/websocket/task.go:330` | 路径 `sessionId` | `nil`（`:371-375`） | 200 + `status:0/1` |

`HandleGetTaskList` 在 `q` 非空时调用 `SearchUserTasksSimple`（`Page:1`、`PageSize:999`，`common/websocket/task.go:801-809`），否则按 `taskType` 过滤调用 `GetUserTasksByType`（`:822`）。`HandleDownloadFile` 按错误文本分支映射状态码：`任务不存在`、`文件不存在于此任务中`、`文件不存在` 均为 404，其余为 500（`common/websocket/task.go:1017-1042`）。

## 2. 任务请求字段与校验函数

### 2.1 结构字段

| 结构 | 字段（JSON Key 原样） | 类型 | 约束 | 锚点 |
|---|---|---|---|---|
| `TaskCreateRequest` | `id`、`sessionId`、`taskType`、`timestamp`、`content` | string/int64 | 均 `validate:"required"` | `common/websocket/task.go:39-46` |
| `TaskCreateRequest` | `username` | string | `omitempty`，服务端用中间件值覆盖 | `common/websocket/task.go:42`、`:294-298` |
| `TaskCreateRequest` | `params`、`attachments`、`countryIsoCode` | map/[]string/string | 均 `omitempty` | `common/websocket/task.go:46-48` |
| `TaskUpdateRequest` | `title` | string | `validate:"required"`；校验时去首尾空白且长度不得超过 100 | `common/websocket/task.go:164-166`、`:201-210` |
| `MergeChunksRequest` | `fileId`、`filename` | string | `binding:"required"`；不得含 `..`、斜杠或反斜杠 | `common/websocket/task.go:700-702`、`:743-760` |
| `MergeChunksRequest` | `totalChunks`、`fileSize` | int、int64 | `binding:"required"` 且必须大于 0 | `common/websocket/task.go:703-704`、`:733-740` |

第三方提交接口对 `TaskCreateRequest` 的装配见 [`task-api.md`](task-api.md) 第 3 节；两处使用同一结构但入参形态不同。

### 2.2 校验函数逐字约束

| 函数 | 规则 | 失败文案 | 锚点 |
|---|---|---|---|
| `isValidSessionID` | 正则 `^[a-zA-Z0-9_-]+$`，且长度大于 0、不超过 50 | 各 handler 自行返回 `无效的会话ID格式` / `无效的sessionId格式` | `common/websocket/task.go:179-183` |
| `validateFileUpload` | 文件名非空；不得包含 `..`、`/`、`\` | `文件名不能为空`、`文件名包含非法字符` | `common/websocket/task.go:186-198` |
| `validateTaskUpdateRequest` | `Title` 非空时先 `strings.TrimSpace`，再限制长度不超过 100 | `标题长度超过限制` | `common/websocket/task.go:201-210` |
| 分片 `fileId`/`filename` 校验 | 不得包含 `..`、`/`、`\`，否则返回 `无效的fileId格式` 或 `文件名包含非法字符` | `无效的fileId格式`、`文件名包含非法字符` | `common/websocket/task.go:590-608`、`:742-760` |
| 分片序号校验 | chunkIndex 不小于 0 且小于 totalChunks，totalChunks 大于 0 | `无效的chunkIndex`、`无效的totalChunks`、`chunkIndex必须小于totalChunks` | `common/websocket/task.go:610-638` |

## 3. agents/ws、version、system、docs、images 与 NoRoute

| 分组 | 方法 | 路径 | 鉴权 | 行为与执行模式 | Handler 与锚点 |
|---|---|---|---|---|---|
| agents | GET | /api/v1/agents/ws | 无 | WebSocket 升级；Agent 注册并等待 `task_assign` | `agentManager.HandleAgentWebSocket()` `common/websocket/server.go:276-280` |
| version | GET | /api/v1/version | 无 | 读 `CHANGELOG.md`（失败置空字节），返回 `version` 与 `changelog` 两键 | 内联闭包 `common/websocket/server.go:309-319` |
| system | POST | /api/v1/system/update-data | username | 触发异步克隆与 data 目录覆盖 | `HandleTriggerDataUpdate` `common/websocket/update_api.go:154` |
| system | GET | /api/v1/system/update-data | username | 返回同步状态快照 | `HandleGetUpdateStatus` `common/websocket/update_api.go:123` |
| system | GET | /api/v1/system/version | username | 从 GitHub releases/latest 取最新 tag，10 分钟缓存 | `HandleVersionCheck` `common/websocket/version_api.go:83` |
| docs | GET | /docs/*any | 无 | 路径恰为 `/docs/` 时 302 到 `/docs/index.html`，否则交给 `ginSwagger.WrapHandler` | 内联闭包 `common/websocket/server.go:332-338` |
| images | GET | /api/v1/images/:path | 无 | path 含 `..` 返回 403 `Forbidden`；否则 `context.File(filepath.Join("uploads", path))` | 内联闭包 `common/websocket/server.go:125-132` |
| NoRoute | 任意 | 任意未匹配路径 | 无 | `/api/` 或 `/api-checker` 前缀返回 404 `{"detail":"API endpoint not found"}`；其余读 embed `staticFS`，失败返回 500 `Internal Server Error` | `serveStaticFallback` `common/websocket/server.go:349-381` |

NoRoute 的静态路径构造为 `assetPath := "static" + path`，根路径改为 `static/index.html`（`common/websocket/server.go:358-361`）；读取失败时再尝试 `static/index.html`，仍失败才返回 500（`common/websocket/server.go:363-369`）；MIME 由 `mime.TypeByExtension` 决定，空值回退 `text/plain`（`common/websocket/server.go:375-379`）。

## 4. SSE 连接协议

`HandleTaskSSE`（`common/websocket/task.go:213-268`）先校验 `sessionId`（空 → 400 `sessionId不能为空`，格式非法 → 400 `无效的sessionId格式`，任务不存在 → 404 `任务不存在`），再取上下文中 `username` 并调用 `tm.EstablishSSEConnection`（`common/websocket/task.go:246-249`），随后阻塞在 `c.Request.Context().Done()`，断连时 `CloseSSESession`（`:263-267`）。建立失败返回 500 `建立SSE连接失败: ` 拼接错误（`common/websocket/task.go:252-256`）。

`SSEManager.AddConnection` 的行为与帧格式（`common/websocket/sse_manager.go`）：

| 阶段 | 值/格式 | 锚点 |
|---|---|---|
| 同 session 冲突 | 关闭既有连接（`close(existing.CloseChan)`） | `common/websocket/sse_manager.go:60-64` |
| Flusher 检查 | 不支持时返回 `streaming unsupported` | `common/websocket/sse_manager.go:65-69` |
| 响应头 | `Content-Type: text/event-stream`、`Cache-Control: no-cache`、`Connection: keep-alive`、`Access-Control-Allow-Origin: *`、`Access-Control-Allow-Headers: Cache-Control` | `common/websocket/sse_manager.go:74-78` |
| 首帧 | `event: connected`，data 含 `message:"SSE连接已建立"` 与 `sessionId` | `common/websocket/sse_manager.go:87-91` |
| 心跳 | 每 10 秒发送 `event: liveStatus`，`Text` 为 `思考中...`，以 `data: ` 加 JSON 加双换行写出 | `common/websocket/sse_manager.go:108-139` |
| 事件帧 | `id:`、`event:`、`data:` 三段加空行，分别填事件 ID、事件类型与 JSON 事件体（实现为 `fmt.Fprintf` 格式串） | `common/websocket/sse_manager.go:199-200` |
| 连接不存在 | `连接不存在: sessionId=%s` | `common/websocket/sse_manager.go:166-172` |
| 序列化/发送失败 | `序列化事件失败: %v`、`发送事件失败: %v` | `common/websocket/sse_manager.go:196`、`:203` |

事件体结构定义在 `common/websocket/task.go`，SSE `event` 值与 WS 事件类型刻意同名：`liveStatus`（`LiveStatusEvent`，`:62-67`）、`planUpdate`（`PlanUpdateEvent`/`PlanTaskItem`，`:70-82`）、`newPlanStep`（`:85-91`）、`statusUpdate`（`StatusUpdateEvent`，`:94-103`）、`toolUsed`（`ToolUsedEvent`/`ToolInfo`，`:106-125`）、`actionLog`（`:128-136`）、`resultUpdate`（`:139-144`）。外层统一为 `TaskEventMessage`：`id`、`type`、`sessionId`、`timestamp`、`event`（`common/websocket/task.go:52-58`）。服务端 `handleEvent` 先 `StoreEvent` 落库再 `sseManager.SendEvent` 推送（`common/websocket/task_manager.go:539-569`）；`error` 事件会把会话状态更新为 `TaskStatusError`（`common/websocket/task_manager.go:472-477`）。

## 5. 数据同步与版本检查出参

| 结构 | 字段（JSON Key 原样） | 类型 | 语义 | 锚点 |
|---|---|---|---|---|
| `UpdateDataRequest` | 无字段 | 空结构 | 请求体可选且被忽略，始终从 main 分支同步全部默认目录 | `common/websocket/update_api.go:106-109`、`:154-160` |
| `UpdateStatus` | `running` | bool | 是否正在同步 | `common/websocket/update_api.go:81` |
| `UpdateStatus` | `success` | *bool，`omitempty` | 上次同步成败；非失败时 API `status` 为 0，失败为 1 | `common/websocket/update_api.go:82`、`:128-133` |
| `UpdateStatus` | `started_at`、`finished_at` | time.Time、*time.Time，`omitempty` | 起止时间 | `common/websocket/update_api.go:83-84` |
| `UpdateStatus` | `message` | string | 阶段文案，见下表 | `common/websocket/update_api.go:85` |
| `UpdateStatus` | `files_updated` | int | 已写入文件数 | `common/websocket/update_api.go:86` |
| `UpdateStatus` | `ref` | string，`omitempty` | 固定为 `defaultGitHubBranch`，即 `main` | `common/websocket/update_api.go:43-44`、`:87`、`:159` |
| `updateDataResponse` | `status`、`message`、`data` | int、string、UpdateStatus | 标准包络，`data` 为强类型 | `common/websocket/update_api.go:90-95` |
| `VersionCheckResponse` | `current_version` | string | 当前运行版本 | `common/websocket/version_api.go:55` |
| `VersionCheckResponse` | `latest_version` | string | GitHub 最新 tag；失败时为空串 | `common/websocket/version_api.go:56`、`:93` |
| `VersionCheckResponse` | `update_required` | bool | `compareVersions` 判定结果 | `common/websocket/version_api.go:57`、`:101` |
| `VersionCheckResponse` | `message` | string | 人类可读文案 | `common/websocket/version_api.go:58`、`:103-106` |

同步默认目录为 `dataDirsDefault = "fingerprints,vuln,vuln_en,mcp,eval,agents"`（`common/websocket/update_api.go:47`），白名单 `allowedDataDirs` 同这六项（`:56-63`）。`validateRef` 拒绝空值、超过 200 字符及非 `[a-zA-Z0-9._-/]` 字符（`:66-77`）。阶段文案逐字如下：`sync already running`（`:168`）、`sync started`（`:188`）、`cloning repository…`（`:176`）、`failed to create temp dir: %v`（`:220`）、`invalid ref: %v`（`:228`）、`git clone --depth 1 --branch %s …`（`:233`）、`git clone failed: %v\n%s`（`:243`）、`copying data directories…`（`:248`）、`copy failed: %v`（`:252`）、`sync complete — %d file(s) updated from ref %q`（`:256`）。

版本检查失败时返回 HTTP 200 + `status:1`，`message` 为 `failed to fetch latest version: %v`，`data.message` 为 `Unable to check for updates: %v`（`common/websocket/version_api.go:88-97`）；成功 `message` 为 `ok`（`:110`），文案为 `You are running the latest version` 或 `A new version %s is available (current: %s)`（`:103-106`）。`getLatestVersion` 在任何网络/解析异常下降级为返回当前版本且 `error` 为 nil（`common/websocket/version_api.go:156-158`、`:165-167`、`:190-191`），缓存 TTL 为 10 分钟（`:43`），请求超时 10 秒（`:46`）。

## 6. 共变耦合与修改清单

- 改 `TaskCreateRequest` 或 `TaskUpdateRequest`（`common/websocket/task.go:39-49`、`:164-166`）→ 同步 `HandleTaskCreate`/`HandleUpdateTask`（`:271`、`:379`）与第三方装配（`task-api.md`）。
- 改 `isValidSessionID`（`common/websocket/task.go:179-183`）→ 同步所有使用它的 handler：SSE、建任务、终止、更新、删除、分享、详情、下载（`common/websocket/task.go:226`、`:285`、`:343`、`:392`、`:461`、`:868`、`:926`、`:975`）。
- 改 SSE 帧格式或响应头（`common/websocket/sse_manager.go:74-78`、`:199-200`）→ 同步前端事件解析、事件体结构（`common/websocket/task.go:52-144`）与 [`error-codes.md`](../error-codes.md) 的 SSE 错误映射。
- 改 `UpdateStatus` 字段或 `apiStatus` 规则（`common/websocket/update_api.go:80-95`、`:128-133`）→ 同步 `updateStatusJSON` 与 `MarshalJSON`（`:382-405`），避免内部互斥状态被序列化。
- 改同步默认目录/白名单（`common/websocket/update_api.go:47`、`:56-63`）→ 同步 `copyDataDirs` 的拒绝逻辑（`:263-297`）与容器 data 卷挂载（`docker-compose.yml:16`）。
- 改 `VersionCheckResponse` 或降级策略（`common/websocket/version_api.go:54-59`、`:135-191`）→ 同步前端版本提示与 [`configuration.md`](../configuration.md) 中的网络出口约束。
