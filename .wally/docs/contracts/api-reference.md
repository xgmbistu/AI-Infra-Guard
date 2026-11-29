---
kind: api-contract
scope: http-api-index-and-envelope
status: draft
origin: generated
source_paths: [common/websocket/server.go, common/websocket/types.go, common/websocket/api.go, common/websocket/mcp_server.go, common/websocket/update_api.go, common/apichecker/proxy.go]
symbols: [RunWebServer, setupIdentityMiddleware, APIResponse, Response, SuccessResponse, ErrorResponse, ErrorResponseWithStatus, Register, serveStaticFallback]
upstream: [overview/glossary.md, integrations/topology-and-mapping.md]
downstream: [contracts/api/task-api.md, contracts/api/knowledge-and-models.md, contracts/api/tasks-and-system.md, contracts/error-codes.md, contracts/configuration.md]
---

# HTTP API 总索引、包络与鉴权

本页是 Mode B 单仓全量接口契约的总索引：公共响应包络、身份注入规则、`RunWebServer` 注册的**全部**入向路由，以及 API Checker 反向代理注册的全部路由，均逐条列出，不做省略。术语沿用 [`overview/glossary.md`](../overview/glossary.md)，字段落链沿用 [`integrations/topology-and-mapping.md`](../integrations/topology-and-mapping.md)。逐接口参数字典下钻到 [`api/task-api.md`](api/task-api.md)、[`api/knowledge-and-models.md`](api/knowledge-and-models.md)、[`api/tasks-and-system.md`](api/tasks-and-system.md)；错误文本见 [`error-codes.md`](error-codes.md)，环境变量见 [`configuration.md`](configuration.md)。

## 1. 公共协议与响应包络

服务端入口为 `common/websocket/server.go:47` 的 `RunWebServer`， Gin 引擎由 `common/websocket/server.go:54` `gin.Default()` 创建；版本分组 `v1 := r.Group("/api/v1")` 位于 `common/websocket/server.go:123`。主包络定义与取值约束如下。

| 包络 | 定义锚点 | 字段（JSON Key 原样） | 取值与语义 |
|---|---|---|---|
| `APIResponse` | `common/websocket/api.go:134-138` | `status`、`message`、`data` | `status` 为 `0` 成功、`1` 失败（注释见 `common/websocket/api.go:135`）；`message` 例 `ok`；`data` 为 `interface{}` |
| `Response` | `common/websocket/types.go:56-60` | `status`、`message`、`data` | 与 `APIResponse` 同形的早期基础结构 |
| `SuccessResponse` | `common/websocket/types.go:88-90` | `status`、`message` | 固定 `http.StatusOK`（HTTP 200）+ `status:0`，**无 `data` 键** |
| `ErrorResponse` | `common/websocket/types.go:92-94` | `status`、`message` | 固定 HTTP 200 + `status:1`，无 `data` 键 |
| `ErrorResponseWithStatus` | `common/websocket/types.go:96-98` | `status`、`message` | 固定 HTTP 200 + 调用方给定 `status` |
| `updateDataResponse` | `common/websocket/update_api.go:91-95` | `status`、`message`、`data` | `data` 为强类型 `UpdateStatus`，不是任意对象 |
| `GetMcpPluginList` 专用包络 | `common/websocket/mcp_server.go:39-50` | `code`、`msg`、`data` | 成功 `code:0, msg:""`；失败 HTTP 500 + `code:1, msg` 为错误文本；**不用 `status`** |

关键不对称：多数业务错误走 HTTP 200 + `status:1`（`common/websocket/api.go:305-309`、`common/websocket/task.go:276-281` 等），但部分校验/权限错误走真实 HTTP 状态码，例如 `HandleShare` 的 400/403/500（`common/websocket/task.go:851`、`common/websocket/task.go:889`、`common/websocket/task.go:881`）、`HandleTaskSSE` 的 400/404/500（`common/websocket/task.go:217`、`common/websocket/task.go:238`、`common/websocket/task.go:252`）。非包络响应还有：`GET /api/v1/version` 直接返回 `version` 与 `changelog` 两键（`common/websocket/server.go:315-318`）；`/docs/` 返回 302 跳转（`common/websocket/server.go:334`）；静态资源返回带 MIME 的原始字节（`common/websocket/server.go:375-380`）；SSE 返回 `text/event-stream` 帧（`common/websocket/sse_manager.go:74`、`common/websocket/sse_manager.go:199-200`）；代理路径透传上游字节（`common/apichecker/proxy.go:119`）。

## 2. 鉴权与身份注入

唯一的身份中间件是 `common/websocket/server.go:384-397` 的 `setupIdentityMiddleware`：优先取请求头 `username`（`common/websocket/server.go:387`），为空则置为 `public_user`（`common/websocket/server.go:390-392`），最后写入 Gin 上下文键 `username`（`common/websocket/server.go:394`）。它不校验凭据、不拒绝请求，只做身份归属。

| 挂载点 | 锚点 | 覆盖范围 | 说明 |
|---|---|---|---|
| `knowledge.Use(setupIdentityMiddleware())` | `common/websocket/server.go:135` | `/api/v1/knowledge` 全部子路由 | 指纹/漏洞/评测集/MCP/PromptCollections/Agent/jailbreak |
| `appSecurity.Use(setupIdentityMiddleware())` | `common/websocket/server.go:197` | `/api/v1/app/tasks`、`/api/v1/app/models`、`/api/v1/app/taskapi` | taskapi 通过 `appSecurity.Group("/taskapi")` 继承（`common/websocket/server.go:282`） |
| `system.Use(setupIdentityMiddleware())` | `common/websocket/server.go:323` | `/api/v1/system` 三条路由 | 数据同步与版本检查 |
| `EnableConfiguredModelResolution(setupIdentityMiddleware())` | `common/websocket/server.go:86`、`common/apichecker/proxy.go:134-138`、`common/apichecker/proxy.go:186` | 仅 `POST /api/v1/relay/check/stream` 且 `use_configured_model` 为真 | 由 `common/websocket/server.go:82` 创建的代理在 `options.APICheckerURL` 非空时注册（`common/websocket/server.go:81-93`） |

未挂载身份中间件：`/api/v1/images/:path`（`common/websocket/server.go:125`）、`/api/v1/agents/ws`（`common/websocket/server.go:276-280`）、`/api/v1/version`（`common/websocket/server.go:309`）、`/docs/*any`（`common/websocket/server.go:332`）、`serveStaticFallback`（`common/websocket/server.go:341`）以及除 check/stream 特殊分支外的 relay 代理请求。代理仅按白名单转发请求头（`common/apichecker/proxy.go:54-63`、`common/apichecker/proxy.go:257-265`），`username` 不在白名单内。任务 API 另有 `resolveTaskAPIUsername`（`common/websocket/api.go:155-167`）：依次取 Gin 键 `api_user`、请求头 `username`，缺省 `api_user`。

## 3. 主清单：RunWebServer 全部入向路由

下表逐条列出 `common/websocket/server.go:125-338` 与 `common/websocket/server.go:341` 的全部条目，共 61 条（v1 组内 59 条、Swagger 1 条、NoRoute 1 条）。「执行模式」区分同步 JSON、SSE 长连接、WebSocket 升级、异步任务与静态文件。

| 分组 | 方法 | 路径 | 鉴权 | 执行模式 | Handler 符号与锚点 | 下游落点 |
|---|---|---|---|---|---|---|
| images | GET | /api/v1/images/:path | 无 | 静态文件 | 内联闭包 `common/websocket/server.go:125-132` | `uploads/` 目录按 path 参数拼接；含 `..` 返回 403 `Forbidden`（`common/websocket/server.go:127-129`） |
| knowledge/fingerprints | GET | /api/v1/knowledge/fingerprints | username | 同步 JSON | `HandleListFingerprints` `common/websocket/knowledge_api.go:88` | 遍历 `data/fingerprints` 下 yaml（`common/websocket/knowledge_api.go:106-128`） |
| knowledge/fingerprints | POST | /api/v1/knowledge/fingerprints | username | 同步 JSON | `HandleCreateFingerprint` `common/websocket/knowledge_api.go:210` | 校验后写 `data/fingerprints` 下 name 加 `.yaml`（`common/websocket/knowledge_api.go:241-251`） |
| knowledge/fingerprints | PUT | /api/v1/knowledge/fingerprints/:name | username | 同步 JSON | `HandleEditFingerprint` `common/websocket/knowledge_api.go:314` | 原文件与新文件均为 `data/fingerprints` 下 yaml（`common/websocket/knowledge_api.go:352-381`） |
| knowledge/fingerprints | DELETE | /api/v1/knowledge/fingerprints | username | 同步 JSON | `HandleDeleteFingerprint` `common/websocket/knowledge_api.go:264` | 批量删除 `data/fingerprints` 下 yaml（`common/websocket/knowledge_api.go:275-293`） |
| knowledge/vulnerabilities | GET | /api/v1/knowledge/vulnerabilities | username | 同步 JSON | `HandleListVulnerabilities()` `common/websocket/knowledge_api.go:390` | `AdvisoryEngine.LoadFromDirectory`，`lang=en` 切到 `data/vuln_en`（`:408-412`） |
| knowledge/vulnerabilities | POST | /api/v1/knowledge/vulnerabilities | username | 同步 JSON | `HandleCreateVulnerability()` `common/websocket/knowledge_api.go:473` | `ReadVersionVul` 校验后写 CVE 大写名 yaml（`:505-540`） |
| knowledge/vulnerabilities | PUT | /api/v1/knowledge/vulnerabilities/:cve | username | 同步 JSON | `HandleEditVulnerability` `common/websocket/knowledge_api.go:551` | 遍历 `data/vuln` 定位旧文件并迁移（`:599-652`） |
| knowledge/vulnerabilities | DELETE | /api/v1/knowledge/vulnerabilities | username | 同步 JSON | `HandleBatchDeleteVulnerabilities` `common/websocket/knowledge_api.go:665` | 按 CVE 列表遍历删除（`:676-696`） |
| knowledge/evaluations | GET | /api/v1/knowledge/evaluations/:name | username | 同步 JSON | `HandleGetEvaluationDetail` `common/websocket/knowledge_api.go:815` | 遍历 `data/eval` 下 json 按 name 精确匹配（`:832-856`） |
| knowledge/evaluations | GET | /api/v1/knowledge/evaluations | username | 同步 JSON | `HandleListEvaluations` `common/websocket/knowledge_api.go:713` | 遍历 `data/eval`，`detail` 非 true 时清空 `Data`（`:737-749`） |
| knowledge/evaluations | POST | /api/v1/knowledge/evaluations | username | 同步 JSON | `HandleCreateEvaluation` `common/websocket/knowledge_api.go:868` | 写 `data/eval` 下 name 加 `.json`（`:912-929`） |
| knowledge/evaluations | PUT | /api/v1/knowledge/evaluations/:name | username | 同步 JSON | `HandleEditEvaluation` `common/websocket/knowledge_api.go:939` | 写 `data/eval`，必要时删除旧文件（`:989-1024`） |
| knowledge/evaluations | DELETE | /api/v1/knowledge/evaluations | username | 同步 JSON | `HandleDeleteEvaluation` `common/websocket/knowledge_api.go:1037` | 按 names 批量删除 json（`:1044-1063`） |
| knowledge/mcp | GET | /api/v1/knowledge/mcp/names | username | 同步 JSON | `GetMcpPluginList` `common/websocket/mcp_server.go:27` | `mcp.NewScanner` 的 `GetAllPluginNames`，剔除三类内置名（`:28-37`） |
| knowledge/mcp | GET | /api/v1/knowledge/mcp | username | 同步 JSON | `HandleList(MCPROOT, McpLoadFile)` `common/websocket/knowledge2_api.go:38`、`135` | 遍历 `data/mcp` 下 yaml（`:41-53`） |
| knowledge/mcp | POST | /api/v1/knowledge/mcp | username | 同步 JSON | `HandleCreate(mcpReadAndSave)` `common/websocket/knowledge2_api.go:71`、`161` | 解析 `info.id` 后写 `data/mcp` 下 yaml（`:175-189`） |
| knowledge/mcp | PUT | /api/v1/knowledge/mcp/:id | username | 同步 JSON | `HandleEdit(mcpUpdateFunc)` `common/websocket/knowledge2_api.go:89`、`192` | 按 id 写 `data/mcp` 下 yaml（`:205-209`） |
| knowledge/mcp | DELETE | /api/v1/knowledge/mcp/:id | username | 同步 JSON | `HandleDelete(mcpDeleteFunc)` `common/websocket/knowledge2_api.go:115`、`212` | 校验存在后删 yaml（`:218-226`） |
| knowledge/prompt_collections | GET | /api/v1/knowledge/prompt_collections | username | 同步 JSON | `HandleList(PromptCollectionsRoot, promptCollectionLoadFile)` `common/websocket/knowledge2_api.go:38`、`246` | 遍历 `data/prompt_collections` 下 json（`:230`、`:250-264`） |
| knowledge/prompt_collections | POST | /api/v1/knowledge/prompt_collections | username | 同步 JSON | `HandleCreate(promptCollectionReadAndSave)` `common/websocket/knowledge2_api.go:71`、`267` | 取 `id` 写 json（`:276-290`） |
| knowledge/prompt_collections | PUT | /api/v1/knowledge/prompt_collections/:id | username | 同步 JSON | `HandleEdit(promptCollectionUpdateFunc)` `common/websocket/knowledge2_api.go:89`、`293` | 按 id 写 json（`:306-310`） |
| knowledge/prompt_collections | DELETE | /api/v1/knowledge/prompt_collections | username | 同步 JSON | `HandleDelete(promptCollectionDeleteFunc)` `common/websocket/knowledge2_api.go:115`、`313` | 按 id 删 json（`:319-329`） |
| knowledge/agent | GET | /api/v1/knowledge/agent/names | username | 同步 JSON | `HandleListAgentNames` `common/websocket/knowledge2_api.go:391` | 合并用户目录与 `public_user` 目录配置名（`:397-408`） |
| knowledge/agent | GET | /api/v1/knowledge/agent/:name | username | 同步 JSON | `HandleGetAgentConfig` `common/websocket/knowledge2_api.go:412` | 读 `data/agents` 下用户配置，回退 public（`:427-447`） |
| knowledge/agent | POST | /api/v1/knowledge/agent/:name | username | 同步 JSON + 外部子进程 | `HandleSaveAgentConfig` `common/websocket/knowledge2_api.go:502` | `testAgentConnectivity` 经 uv 跑 `test_client_connect.py`（`:452-499`），通过后写 yaml（`:566-575`） |
| knowledge/agent | DELETE | /api/v1/knowledge/agent/:name | username | 同步 JSON | `HandleDeleteAgentConfig` `common/websocket/knowledge2_api.go:589` | 删用户目录下 yaml/yml（`:604-623`） |
| knowledge/agent | POST | /api/v1/knowledge/agent/connect | username | 同步 JSON + 外部子进程 | `HandleAgentConnect` `common/websocket/knowledge2_api.go:823` | `testAgentConnectivity`（`:842`） |
| knowledge/agent | POST | /api/v1/knowledge/agent/prompt_test | username | 同步 JSON + 外部子进程 | `HandleAgentPromptTest` `common/websocket/knowledge2_api.go:864` | uv 跑带 `--prompt` 的连接测试（`:930-956`） |
| knowledge/agent | GET | /api/v1/knowledge/agent/template | username | 静态 JSON | `HandleAgentTemplate` `common/websocket/knowledge2_api.go:986` | 读 `provider_config_zh.json` 或 `_en.json`（`:987-1003`） |
| knowledge/jailbreak | GET | /api/v1/knowledge/jailbreak | username | 同步 JSON | `GetJailBreak` `common/websocket/knowledge2_api.go:331` | `ResolvePromptSecurityDir` 后读 `strategy_map.json`（`:332-362`） |
| app/tasks | GET | /api/v1/app/tasks | username | 同步 JSON | `HandleGetTaskList` `common/websocket/task.go:789` | `SearchUserTasksSimple` 或 `GetUserTasksByType`（`:809`、`:822`） |
| app/tasks | GET | /api/v1/app/tasks/:sessionId | username | 同步 JSON | `HandleGetTaskDetail` `common/websocket/task.go:913` | `tm.GetTaskDetail`（`:941`） |
| app/tasks | POST | /api/v1/app/tasks/share | username | 同步 JSON | `HandleShare` `common/websocket/task.go:846` | `taskStore.SetShare`（`:896`） |
| app/tasks | GET | /api/v1/app/tasks/sse/:sessionId | username | SSE 长连接 | `HandleTaskSSE` `common/websocket/task.go:213` | `EstablishSSEConnection` 并阻塞至断连（`:249-266`） |
| app/tasks | POST | /api/v1/app/tasks | username | 同步 JSON | `HandleTaskCreate` `common/websocket/task.go:271` | `tm.AddTask` 后分发 Agent（`:303`） |
| app/tasks | POST | /api/v1/app/tasks/uploadFile | username | 同步 JSON | `HandleUploadFile` `common/websocket/task.go:508` | `tm.UploadFile`（`:535`） |
| app/tasks | POST | /api/v1/app/tasks/uploadChunk | username | 同步 JSON | `HandleUploadFileChunk` `common/websocket/task.go:570` | `tm.UploadFileChunk`（`:677`） |
| app/tasks | POST | /api/v1/app/tasks/mergeChunks | username | 同步 JSON | `HandleMergeFileChunks` `common/websocket/task.go:718` | `tm.MergeFileChunks`（`:766`） |
| app/tasks | POST | /api/v1/app/tasks/:sessionId/downloadFile | username | 文件流 | `HandleDownloadFile` `common/websocket/task.go:962` | `tm.DownloadFile`（`:1013`） |
| app/tasks | PUT | /api/v1/app/tasks/:sessionId | username | 同步 JSON | `HandleUpdateTask` `common/websocket/task.go:379` | `tm.UpdateTask`（`:427`） |
| app/tasks | DELETE | /api/v1/app/tasks/:sessionId | username | 同步 JSON | `HandleDeleteTask` `common/websocket/task.go:448` | `tm.DeleteTask`（`:476`） |
| app/tasks | POST | /api/v1/app/tasks/:sessionId/terminate | username | 同步 JSON | `HandleTerminateTask` `common/websocket/task.go:330` | `tm.TerminateTask`（`:358`） |
| app/models | GET | /api/v1/app/models | username | 同步 JSON | `HandleGetModelList` `common/websocket/model_api.go:116` | `modelStore.GetUserModels`，token 掩码（`:125-157`） |
| app/models | GET | /api/v1/app/models/:modelId | username | 同步 JSON | `HandleGetModelDetail` `common/websocket/model_api.go:171` | `GetModel` 且校验归属（`:190-210`） |
| app/models | POST | /api/v1/app/models | username | 同步 JSON | `HandleCreateModel` `common/websocket/model_api.go:239` | `OpenAI.Vaild` 探针后 `CreateModel`（`:323-359`） |
| app/models | PUT | /api/v1/app/models/:modelId | username | 同步 JSON | `HandleUpdateModel` `common/websocket/model_api.go:380` | `CheckModelExistsByUser` 与 `UpdateModel`（`:410-522`） |
| app/models | DELETE | /api/v1/app/models | username | 同步 JSON | `HandleDeleteModel` `common/websocket/model_api.go:543` | `BatchDeleteModels`（`:596`） |
| agents | GET | /api/v1/agents/ws | 无 | WebSocket 升级 | `agentManager.HandleAgentWebSocket()` `common/websocket/server.go:279` | AgentManager 注册连接并等待 `task_assign` |
| app/taskapi | POST | /api/v1/app/taskapi/tasks | username（继承）+ `api_user` 解析 | 同步 JSON | `SubmitTask` `common/websocket/api.go:299` | 五类分支组装后 `tm.AddTaskApi`（`:322-651`） |
| app/taskapi | GET | /api/v1/app/taskapi/status/:id | username（继承） | 同步 JSON | `GetTaskStatus` `common/websocket/api.go:681` | `GetSession` + 汇总 `actionLog`（`:704-746`） |
| app/taskapi | GET | /api/v1/app/taskapi/result/:id | username（继承） | 同步 JSON | `GetTaskResult` `common/websocket/api.go:766` | 取 `resultUpdate` 事件（`:792-815`） |
| app/taskapi | POST | /api/v1/app/taskapi/upload | username（继承） | 同步 JSON | `HandleUploadFile` `common/websocket/task.go:508` | 同 app/tasks 上传 |
| app/taskapi | POST | /api/v1/app/taskapi/uploadChunk | username（继承） | 同步 JSON | `HandleUploadFileChunk` `common/websocket/task.go:570` | 同 app/tasks 分片上传 |
| app/taskapi | POST | /api/v1/app/taskapi/mergeChunks | username（继承） | 同步 JSON | `HandleMergeFileChunks` `common/websocket/task.go:718` | 同 app/tasks 合并分片 |
| version | GET | /api/v1/version | 无 | 同步 JSON | 内联闭包 `common/websocket/server.go:309-319` | `os.ReadFile("CHANGELOG.md")` + `version.GetVersion()` |
| system | POST | /api/v1/system/update-data | username | 异步任务 | `HandleTriggerDataUpdate` `common/websocket/update_api.go:154` | `go runDataUpdate`（`:181`）克隆并覆盖 data 子目录 |
| system | GET | /api/v1/system/update-data | username | 同步 JSON | `HandleGetUpdateStatus` `common/websocket/update_api.go:123` | 读取全局 `updateStatus` 快照（`:124-139`） |
| system | GET | /api/v1/system/version | username | 同步 JSON + HTTP 探测 | `HandleVersionCheck` `common/websocket/version_api.go:83` | `getLatestVersion` 走 GitHub releases/latest，10 分钟缓存（`:135-191`） |
| docs | GET | /docs/*any | 无 | 302 或 Swagger UI | 内联闭包 `common/websocket/server.go:332-338` | `/docs/` 重定向 `/docs/index.html`，其余交给 `ginSwagger.WrapHandler` |
| NoRoute | 全部未匹配方法 | 任意未注册路径 | 无 | 静态兜底 | `serveStaticFallback` `common/websocket/server.go:349-381` | `/api/` 与 `/api-checker` 前缀返回 404 `detail`；其余读 embed `staticFS`，失败返回 500 |

## 4. API Checker 反向代理路由

`apichecker.Handler.Register` 位于 `common/apichecker/proxy.go:124-132`，由 `common/websocket/server.go:87` 在 `options.APICheckerURL` 非空时挂载。常量与前缀见 `common/apichecker/proxy.go:38-52`：`RelayPrefix` 为 `/api/v1/relay`，`ServicePrefix` 为 `/api-checker`，`servicePaths` 含四路径。

| 分组 | 方法 | 路径 | 鉴权 | 执行模式 | Handler 符号与锚点 | 下游落点 |
|---|---|---|---|---|---|---|
| relay | ANY | /api/v1/relay/*path | 默认无；check/stream 分支按配置注入 | 反向代理 / SSE 透传 | `Handler.Serve` `common/apichecker/proxy.go:113-120`，注册 `common/apichecker/proxy.go:125` | 上游 `AIG_API_CHECKER_URL`；`FlushInterval = -1` 支持长流（`common/apichecker/proxy.go:106`） |
| relay/check | POST | /api/v1/relay/check/stream | `configuredAuth`，即 `setupIdentityMiddleware`（`common/websocket/server.go:86`、`common/apichecker/proxy.go:186`） | 服务端凭据注入后代理 | `serveCheck` `common/apichecker/proxy.go:145-226`；分支判定 `common/apichecker/proxy.go:114-118` | `GetModelByUser` 失败回退 `GetUserModels`（`:191-195`），失败 404；注入 `base_url`/`api_key`/`model`，`language` 缺省 `zh`（`:208-214`） |
| checker 文档 | ANY | /api-checker/docs | 无 | 反向代理（剥前缀） | `Register` `common/apichecker/proxy.go:126-128`、`stripServicePrefix` `:241-255` | 上游 `/docs` |
| checker 文档 | ANY | /api-checker/redoc | 无 | 反向代理（剥前缀） | `Register` `common/apichecker/proxy.go:126-128`、`stripServicePrefix` `:241-255` | 上游 `/redoc` |
| checker 文档 | ANY | /api-checker/openapi.json | 无 | 反向代理（剥前缀） | `Register` `common/apichecker/proxy.go:126-128`、`stripServicePrefix` `:241-255` | 上游 `/openapi.json` |
| checker 健康 | ANY | /api-checker/healthz | 无 | 反向代理（剥前缀） | `Register` `common/apichecker/proxy.go:126-128`、`stripServicePrefix` `:241-255` | 上游 `/healthz` |

`Register` 实际注册 5 条（1 条 relay 通配 + 4 条 servicePaths）；`POST /api/v1/relay/check/stream` 是 relay 通配路由内的特殊分支，不额外计数。代理失败由 `writeBadGateway` 返回 HTTP 502 与 `{"status":1,"message":"API checker upstream unavailable","data":null}`（`common/apichecker/proxy.go:267-275`）；请求体上限 `maxCheckRequestBytes = 1 左移 20 位`（`common/apichecker/proxy.go:44`、`:146-154`）。转发请求头白名单见 `common/apichecker/proxy.go:54-63`。

## 5. 路由计数与子页索引

| 来源 | 注册条目数 | 统计口径 |
|---|---|---|
| `common/websocket/server.go:125-338` v1 组内 | 59 | images 1 + knowledge 30 + app/tasks 12 + app/models 5 + agents 1 + taskapi 6 + version 1 + system 3 |
| `common/websocket/server.go:332-338` Swagger | 1 | `/docs/*any` |
| `common/websocket/server.go:341` NoRoute | 1 | `serveStaticFallback` |
| `common/apichecker/proxy.go:124-132` API Checker | 5 | relay 通配 1 + servicePaths 4 |
| 合计 | 66 | 另有 `check/stream` 特殊分支 1 条，计入 relay 通配路由 |

逐接口参数字典按业务域拆为三页，本页作为总索引：任务提交、状态结果与上传见 [`api/task-api.md`](api/task-api.md)；知识库 CRUD 与模型管理见 [`api/knowledge-and-models.md`](api/knowledge-and-models.md)；app/tasks、Agent WebSocket、system、docs、images 与 SSE 协议见 [`api/tasks-and-system.md`](api/tasks-and-system.md)。所有错误字符串按协议映射汇总在 [`error-codes.md`](error-codes.md)。

## 6. 共变耦合与修改清单

- 新增或改动 `v1.Group` 路由 → 同步更新本页主清单、`api/task-api.md`、`api/knowledge-and-models.md`、`api/tasks-and-system.md` 的对应表，并复核 `NoRoute` 对 `/api/` 前缀的 404 分支（`common/websocket/server.go:351-355`）。
- 改动 `setupIdentityMiddleware`（`common/websocket/server.go:384-397`）→ 同步核对四个 `Use` 挂载点（`common/websocket/server.go:135`、`:197`、`:323`）与代理 `configuredAuth`（`common/websocket/server.go:86`），并检查 `resolveTaskAPIUsername`（`common/websocket/api.go:155-167`）的回退顺序。
- 改动 `APIResponse` / `Response` / 三个响应助手（`common/websocket/api.go:134-138`、`common/websocket/types.go:56-60`、`common/websocket/types.go:88-98`）→ 同步所有 `gin.H` 文案表格与 [`error-codes.md`](error-codes.md) 的 HTTP 200 + `status:1` 映射。
- 改动 `Register` 或 `servicePaths`（`common/apichecker/proxy.go:47-52`、`:124-132`）→ 同步 `stripServicePrefix`（`common/apichecker/proxy.go:241-255`）、`serveStaticFallback` 的 ServicePrefix 判断（`common/websocket/server.go:352-353`）以及容器的 `AIG_API_CHECKER_ROOT_PATH` 默认值（`cmd/cli/cmd/api_checker.go:78-80`）。
- 改动 `GetMcpPluginList` 包络（`common/websocket/mcp_server.go:39-50`）→ 单独校验其为 `code/msg/data` 而非 `status/message/data`，避免前端按主包络解析。
