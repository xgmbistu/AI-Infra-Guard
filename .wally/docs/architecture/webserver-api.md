---
kind: component
scope: webserver-api
status: draft
origin: generated
source_paths: [common/websocket/server.go, common/websocket/task.go, common/websocket/types.go, common/websocket/sse_manager.go, internal/options/options.go]
symbols: [RunWebServer, serveStaticFallback, setupIdentityMiddleware, HandleTaskSSE, SSEManager, TaskCreateRequest, Options]
upstream: [INDEX.md, overview/system-architecture.md, architecture/index.md]
downstream: [architecture/agent-worker.md, architecture/ui-and-cli.md, contracts/api-reference.md, integrations/index.md]
---

# Gin API 接入组件（Webserver API）

本页锁定 HTTP/SSE/WS 三种入口在 Gin 路由树上的装配位置、身份中间件的真实行为、8 个 `/api/v1` 分组的端点数与执行模式，以及静态 SPA 回退链路。Agent 侧执行编排见 [定时/异步任务编排与 Agent 执行端](agent-worker.md)，前端与 CLI 如何消费这些端点见 [前端 + CLI](ui-and-cli.md)，完整端点字典见 [API 参考](../contracts/api-reference.md)。所有行号均为仓库根相对路径。

## 1. 洋葱链与启动装配顺序

`RunWebServer` (`common/websocket/server.go:47`) 是一条严格顺序的启动链；任何一步失败会 `log.Fatalf` 或降级为告警，顺序不可随意交换，因为后一步依赖前一步注入的对象。

| 顺序 | 动作与符号 | 源码锚点 | 失败/降级行为 |
|---|---|---|---|
| 1 | `trpc.InitTrpc("./trpc_go.yaml")` | `common/websocket/server.go:49` | 失败即 `log.Fatalf` |
| 2 | `gin.Default()` 建立默认中间件（Logger + Recovery） | `common/websocket/server.go:54` | 无 |
| 3 | 数据库：`LoadConfigFromEnv` → `InitDB` → `NewTaskStore.Init` → `NewModelStore.Init/AutoAddModels` | `common/websocket/server.go:61`、`:62`、`:68`、`:74`、`:80` | DB 初始化仅打 Error；`TaskStore.Init` 失败致命 |
| 4 | API Checker 反向代理：`NewWithModelStore` → `EnableConfiguredModelResolution(setupIdentityMiddleware())` → `Register(r)` | `common/websocket/server.go:82`、`:86`、`:87` | URL 为空则整段跳过；构造失败仅告警 |
| 5 | `NewAgentManager` / `NewModelManager` / `LoadFileUploadConfigFromEnv` | `common/websocket/server.go:96`、`:99`、`:102` | 配置校验失败仅告警 |
| 6 | `NewSSEManager` → `NewTaskManager(..., sseManager)` → `ResetRunningTasks` → `agentManager.SetTaskManager` | `common/websocket/server.go:111`、`:113`、`:114`、`:120` | 重置失败致命；双向引用在此闭合 |
| 7 | `/api/v1` 路由分组注册 | `common/websocket/server.go:123` | 无 |
| 8 | `/docs/*any` Swagger、全局 `NoRoute(serveStaticFallback)` | `common/websocket/server.go:332`、`:341` | Swagger 必须注册在 `NoRoute` 之前 |
| 9 | `r.Run(options.WebServerAddr)` | `common/websocket/server.go:344` | 监听地址来自 `Options.WebServerAddr` |

执行模式由 `Options` 中的 `WebServer` / `WebServerAddr` / `APICheckerURL` 三个字段决定（`internal/options/options.go:44`、`:45`、`:46`），但 `webserver` 子命令并不走 `flag` 包的 `ParseOptions()`（`internal/options/options.go:68`），而是 Cobra 自行构造 `Options`；`ParseOptions` 的 `-ws`/`-ws-addr` 默认值（`internal/options/options.go:82`、`:83`）在当前 CLI 路径上不是生效入口。

```mermaid
flowchart LR
  A["gin.Default 默认中间件"] --> B["trpc.InitTrpc 初始化"]
  B --> C["数据库与 SSE Manager 装配"]
  C --> D["APIChecker 代理及身份解析注入"]
  D --> E["v1 路由分组注册"]
  E --> F["knowledge 组"]
  E --> G["app 组"]
  E --> H["system 组"]
  E --> I["agents ws version images"]
  F --> J["NoRoute 静态回退"]
  G --> J
  H --> J
  I --> J
  subgraph "挂载身份中间件的分组"
    F
    G
    H
  end
```

## 2. 八个 `/api/v1` 分组：端点数、鉴权与执行模式

下表按 `common/websocket/server.go:123-329` 逐条清点，共 **59** 个注册端点。执行模式列中「异步提交」指请求立即返回 `session_id`、实际工作在 goroutine 中完成。

| 分组 | 端点数 | 子资源分布与源码锚点 | 身份中间件 | 执行模式 |
|---|---:|---|---|---|
| `/api/v1/images` | 1 | `GET /images/:path`（`:125`） | 否 | 同步文件读取 |
| `/api/v1/knowledge` | 30 | fingerprints 4（`:141-144`）、vulnerabilities 4（`:150-153`）、evaluations 5（`:159-163`）、mcp 5（`:168-172`）、prompt_collections 4（`:177-180`）、agent 7（`:184-190`）、jailbreak 1（`:193`） | 是（`:135`） | 30 同步 CRUD |
| `/api/v1/app/tasks` | 12 | 列表/详情/分享/SSE/新建/完整上传/分片上传/合并/下载/编辑/删除/终止（`:202-247`） | 是（`:197`，经 `app` 组继承） | 11 同步 + 1 SSE |
| `/api/v1/app/models` | 5 | 列表/详情/新建/更新/删除（`:254-272`） | 是（继承） | 5 同步 |
| `/api/v1/agents/ws` | 1 | `GET /ws` → `agentManager.HandleAgentWebSocket()`（`:279`） | 否 | WS 长连接 |
| `/api/v1/app/taskapi` | 6 | `POST /tasks`、`GET /status/:id`、`GET /result/:id`、`POST /upload`、`POST /uploadChunk`、`POST /mergeChunks`（`:285-306`） | 是（继承 `app` 组，尽管注释称「提供给第三方」） | 1 异步提交 + 5 同步 |
| `/api/v1/system` | 3 | `POST /update-data`、`GET /update-data`、`GET /version`（`:325-327`） | 是（`:323`） | 1 异步提交 + 2 同步 |
| `/api/v1/version` | 1 | `GET /version`，读 `CHANGELOG.md` 并回 `version.GetVersion()`（`:309-319`） | 否 | 同步 |

异步提交的两个精确契约：`POST /api/v1/app/taskapi/tasks` 经 `SubmitTask`（`common/websocket/api.go:299`）落到 `tm.AddTaskApi`（`common/websocket/api.go:651`），成功响应为 HTTP 200 + `{"status":0,"session_id":...}`（`common/websocket/api.go:660`）；`POST /api/v1/system/update-data` 在持有 `updateMu` 时置 `Running=true` 后启动 `go runDataUpdate(ref, dirs)` 并立即返回快照（`common/websocket/update_api.go:154`、`:181`）。二者均非真正 HTTP 202，调用方应以 `status` 字段而非状态码判定受理。

SSE 模式仅 `GET /api/v1/app/tasks/sse/:sessionId` 一处，接入 `HandleTaskSSE`（`common/websocket/task.go:213`）；WS 模式仅 Agent 注册入口一处。`/api-checker` 前缀由反向代理自行 `router.Any(ServicePrefix+path, h.Serve)` 注册，不在上述 v1 分组内，但 `serveStaticFallback` 显式为其留出 404 分支（`common/websocket/server.go:352`）。

## 3. 身份洋葱：只取 header，不做鉴权

`setupIdentityMiddleware`（`common/websocket/server.go:384-396`）的全部逻辑是：读 `username` header，空值填 `public_user`，`c.Set("username", username)` 后 `c.Next()`。它不校验 token、不查库、不区分角色，因此任何请求方只要带上 `username: alice` 即被视为 alice。

| 消费点 | 取用户名方式 | 源码锚点 | 权限效果 |
|---|---|---|---|
| 新建任务 | `username := c.GetString("username")` 并覆写 `req.Username` | `common/websocket/task.go:295`、`:298` | 客户端请求体里的 `username` 被静默覆盖 |
| 任务列表/详情/更新/删除/终止 | 同一 `c.GetString("username")` | `common/websocket/task.go:792`、`:936`、`:422`、`:471`、`:353` | 与 `Session.Username` 比对 |
| 分享任务 | `username != session.Username` → 403 | `common/websocket/task.go:888` | 唯一显式 403 分支 |
| SSE 建连 | 取 `username` 后传 `EstablishSSEConnection` | `common/websocket/task.go:246`、`:249` | 仅用于日志与 `GetConnectionsByUser` |
| 第三方任务 API | 优先 `api_user` gin 键，其次 `username` header，最后 `api_user` | `common/websocket/api.go:155-166` | 未走身份中间件的路径仍有兜底名 |

关键不变量：SSE 连接表以 `sessionId` 为唯一键（`common/websocket/sse_manager.go:43`、`:90`），推送路径 `SendEvent(id, sessionID, ...)` 不校验 `Username`（`common/websocket/sse_manager.go:166-178`）。因此「谁能听某个会话的进度」取决于是否知道 `sessionId`，而非 header 中的用户名。`isValidSessionID` 只允许 `[a-zA-Z0-9_-]+` 且长度 1–50（`common/websocket/task.go:179-183`），这是会话标识唯一的约束。

另外，`TrpcMiddleware` 虽定义了 `trace_id` 注入（`common/middleware/trpc.go:30-56`），但在 `RunWebServer` 中被注释掉（`common/websocket/server.go:56`），`RequestLoggerMiddleware` 同样被注释（`common/websocket/server.go:57`）。于是 `getTraceID` 在多数真实请求上返回 `"unknown"`（`common/websocket/task.go:168-176`），日志中的 `trace_id=unknown` 不是异常而是当前默认状态。

## 4. SSE 连接表、心跳与断连语义

`SSEConnection` 持有 `SessionID` / `Username` / `Writer` / `Flusher` / `CloseChan` / `LastPing` 六个字段（`common/websocket/sse_manager.go:32-39`），`SSEManager` 用 `map[string]*SSEConnection` + `sync.RWMutex` 保护（`common/websocket/sse_manager.go:42-45`）。

| 环节 | 精确行为 | 源码锚点 |
|---|---|---|
| 冲突建连 | 同 `sessionId` 已存在时 `close(existing.CloseChan)`，旧连接被顶掉 | `common/websocket/sse_manager.go:60-63` |
| 流能力检测 | `w.(http.Flusher)` 失败返回 `streaming unsupported` | `common/websocket/sse_manager.go:67-71` |
| 响应头 | `text/event-stream`、`Cache-Control: no-cache`、`Connection: keep-alive`、`Access-Control-Allow-Origin: *` | `common/websocket/sse_manager.go:74-78` |
| 首帧 | `connected` 事件，带 `message` 与 `sessionId` | `common/websocket/sse_manager.go:94-97` |
| 心跳周期 | `time.NewTicker(10 * time.Second)` | `common/websocket/sse_manager.go:107` |
| 心跳载荷 | `liveStatus` 类型，`Text` 固定为「思考中...」，`Timestamp` 用 `UnixMilli()` | `common/websocket/sse_manager.go:120-131` |
| 心跳帧格式 | `fmt.Fprintf(conn.Writer, "data: %s\n\n", eventData)`，仅 `data` 字段，无 `event:` | `common/websocket/sse_manager.go:139` |
| 断连清理 | 写失败即 `RemoveConnection`，`close(CloseChan)` + `delete(map)` | `common/websocket/sse_manager.go:140-143`、`:154-163` |
| 事件推送格式 | `id: %s\nevent: %s\ndata: %s\n\n`，三字段齐全 | `common/websocket/sse_manager.go:200-201` |
| 连接不存在 | `SendEvent` 返回「连接不存在」，上层降级为 Debug 日志 | `common/websocket/sse_manager.go:171-174`、`common/websocket/task_manager.go:559` |
| HTTP handler 阻塞 | `<-c.Request.Context().Done()` 后 `CloseSSESession(sessionId)` | `common/websocket/task.go:263`、`:266` |

注意两套帧格式不对称：心跳只有 `data`，业务事件有 `id/event/data`。前端必须为 `connected`/`planUpdate` 等注册 `addEventListener`，而 `liveStatus` 心跳只能作为 `onmessage` 或同名事件消费；相关前端订阅点见 [前端 + CLI](ui-and-cli.md)。同时 `AddConnection` 只在写失败时由心跳 goroutine 触发移除，没有基于 `LastPing` 的读侧超时判定，`LastPing` 字段仅被写入（`common/websocket/sse_manager.go:147`、`:209`）而未被读取做超时。

## 5. 静态 SPA fallback、embed.FS 与缓存破坏风险

`//go:embed static/*` + `var staticFS embed.FS`（`common/websocket/server.go:44-45`）把 `common/websocket/static/` 编进 Go 二进制；该目录由 Docker 多阶段构建把 `frontend/dist/` 复制而来（`Dockerfile:35-36`），Go 侧无独立构建步骤。`serveStaticFallback`（`common/websocket/server.go:349-381`）的判定顺序是精确契约：

| 判定 | 结果 | 源码锚点 |
|---|---|---|
| path 以 `/api/` 开头，或等于/以 `/api-checker` 开头 | HTTP 404 `{"detail":"API endpoint not found"}`，不退 SPA | `common/websocket/server.go:351-355` |
| 普通资源 | `assetPath = "static" + path` | `common/websocket/server.go:358` |
| `path == "/"` | `assetPath = "static/index.html"` | `common/websocket/server.go:359-361` |
| `staticFS.ReadFile` 失败 | 回退读 `static/index.html`，以 `text/html` 返回 200 | `common/websocket/server.go:363-372` |
| 扩展名无 MIME | 默认 `text/plain` | `common/websocket/server.go:375-379` |
| `/images/:path` 含 `..` | 403 `Forbidden`；否则 `uploads/<path>` | `common/websocket/server.go:127-131` |

缓存破坏风险：`index.html` 走回退分支时只设置 `Content-Type`，未设置 `Cache-Control: no-cache`（`common/websocket/server.go:370-371`）。一旦浏览器缓存了旧 `index.html`，其中引用的带哈希资源名在新二进制中已不存在，`ReadFile` 失败后会被回退成 **200 的 index.html**，前端按 JS 解析即报错，而不是得到 404 触发刷新。修复方向是给 HTML 回退分支加 `Cache-Control: no-store`，并让带扩展名的静态资源缺失时返回 404 而非 HTML。

`Response` / `SuccessResponse` / `ErrorResponse` / `ErrorResponseWithStatus`（`common/websocket/types.go:55-60`、`:88-98`）给出基础响应体；WS 消息统一为 `WSMessage{Type, Content}`（`common/websocket/types.go:62-66`），消息类型常量见 `common/websocket/types.go:28-45`。全局 CORS 中间件未启用：三行 `r.Use(...)` 均被注释（`common/websocket/server.go:56-58`），`Access-Control-Allow-Origin: *` 只由 SSE 连接单独设置（`common/websocket/sse_manager.go:77`），不能推广到 REST 端点。

## 6. 错误码与状态码契约表

| 场景 | HTTP 状态 | 业务 `status` | 消息字面量 | 源码锚点 |
|---|---:|---:|---|---|
| SSE 缺少 `sessionId` | 400 | 1 | `sessionId不能为空` | `common/websocket/task.go:217-221` |
| SSE 非法 `sessionId` | 400 | 1 | `无效的sessionId格式` | `common/websocket/task.go:227-232` |
| SSE 任务不存在 | 404 | 1 | `任务不存在` | `common/websocket/task.go:238-243` |
| SSE 建连失败 | 500 | 1 | `建立SSE连接失败: <err>` | `common/websocket/task.go:252-257` |
| 新建任务参数错/已存在/分发失败 | 200 | 1 | `参数错误` / `任务已存在...` / `任务分发失败: ...` | `common/websocket/task.go:276-311` |
| 分享越权 | 403 | 1 | `无权限访问` | `common/websocket/task.go:889-893` |
| 下载文件任务/文件不存在 | 404 | 1 | 三类字面量按 `err.Error()` 分支 | `common/websocket/task.go:1017-1035` |
| 任务 API 不支持的类型 | 200 | 1 | `unsupported task type` | `common/websocket/api.go:643-648` |
| API/静态路径未命中 | 404 | 无（纯 detail） | `API endpoint not found` | `common/websocket/server.go:354` |

## 共变耦合与修改清单（Co-Change Playbook）

| 变更动作 | 必须同改的协同点 | 依据 |
|---|---|---|
| 新增 `/api/v1` 子分组 | 决定是否 `Use(setupIdentityMiddleware())`；更新本页第 2 节端点计数与 [API 参考](../contracts/api-reference.md) | `common/websocket/server.go:123-329` |
| 改 `setupIdentityMiddleware` 的 header 名或默认值 | 同步 `resolveTaskAPIUsername` 的 `api_user` 兜底、`TaskCreateRequest.Username` 覆写、`public_user` 的可见性分支 | `common/websocket/server.go:387`、`common/websocket/api.go:155-166`、`pkg/database/task.go:376` |
| 改 SSE 心跳周期或帧格式 | 同步前端 `EventSource` 监听、AIG `AddTask` 的 100 秒等待窗 | `common/websocket/sse_manager.go:107`、`:139`、`common/websocket/task_manager.go:123` |
| 改 `serveStaticFallback` 回退策略 | 同步 Dockerfile 的 `frontend/dist` → `common/websocket/static` 复制与前端 `VITE_BASENAME` | `common/websocket/server.go:349`、`Dockerfile:36`、`frontend/src/config/env.ts:18` |
| 启用全局 CORS 或 Trpc 中间件 | 移除 SSE 自带 CORS 头避免重复；`getTraceID` 将不再恒为 `unknown`，需复核日志断言 | `common/websocket/server.go:56-58`、`common/websocket/sse_manager.go:77` |
| 调整 API Checker 前缀 | 同步 `apichecker.ServicePrefix`、静态 fallback 的排除分支与 CLI 默认注入的 `AIG_API_CHECKER_ROOT_PATH` | `common/websocket/server.go:352`、`cmd/cli/cmd/api_checker.go:79` |
