---
kind: error-dict
scope: error-strings-and-protocol-mapping
status: draft
origin: generated
source_paths: [common/websocket/api.go, common/websocket/task.go, common/websocket/knowledge_api.go, common/websocket/knowledge2_api.go, common/websocket/model_api.go, common/websocket/server.go, common/websocket/task_manager.go, common/websocket/sse_manager.go, common/agent/parse_cmdline.go, common/websocket/update_api.go, common/websocket/version_api.go, common/apichecker/proxy.go]
symbols: [APIResponse, SuccessResponse, ErrorResponse, TaskStatusError, handleEvent, ParseStdoutLine, validateRef, allowedDataDirs, writeBadGateway, serveStaticFallback]
upstream: [contracts/api-reference.md, contracts/api/task-api.md]
downstream: [contracts/configuration.md, contracts/api/knowledge-and-models.md]
---

# 错误码与错误字符串协议映射

本页把所有异常出口按「本地错误 / 下游翻译 / 后台失败标识」三张表组织。权威锚点：`common/websocket/api.go:134`、`common/websocket/task.go:179`、`common/websocket/knowledge_api.go:42`、`common/websocket/knowledge2_api.go:381`、`common/websocket/model_api.go:83`、`common/websocket/server.go:349`、`common/websocket/sse_manager.go:166`、`common/websocket/update_api.go:66`、`common/websocket/version_api.go:83`、`common/apichecker/proxy.go:145`。所有字符串逐字取自源码；源码中找不到字面实现的条目显式标注 `[仓库内未找到字面实现]`。包络定义见 [`api-reference.md`](api-reference.md)，任务提交文案的入参上下文见 [`api/task-api.md`](api/task-api.md)，知识库与模型文案见 [`api/knowledge-and-models.md`](api/knowledge-and-models.md)。

## 1. 错误协议映射总览

| 通道 | 传输形态 | 判定方式 | 典型来源 |
|---|---|---|---|
| 业务错误（主流） | HTTP 200 + `{"status":1,"message":...}` 或 `{"status":1,"message":...,"data":null}` | 检查 `status` 而非 HTTP 码 | `APIResponse`（`common/websocket/api.go:134-138`）、`SuccessResponse`/`ErrorResponse`（`common/websocket/types.go:88-98`） |
| 校验/权限错误 | 真实 HTTP 4xx/5xx + 同形包络 | 同时检查 HTTP 码与 `status` | `HandleShare`（`common/websocket/task.go:851-904`）、`HandleTaskSSE`（`common/websocket/task.go:217-256`）、知识库 CRUD |
| 纯文本错误 | HTTP 403/500 + `text/plain` 字符串 | 无 JSON 可解析 | `Forbidden`（`common/websocket/server.go:128`）、`Internal Server Error`（`common/websocket/server.go:367`） |
| 代理错误 | HTTP 400/404/413/503 + `{"detail":...}`；502 + `status/message/data` | 先看 `detail` 或 `status` | `common/apichecker/proxy.go:148-218`、`writeBadGateway` `:267-275` |
| 插件列表专用 | HTTP 200/500 + `{"code":0/1,"msg":...,"data":...}` | 检查 `code`，**不是 `status`** | `GetMcpPluginList`（`common/websocket/mcp_server.go:39-50`） |
| SSE 流内错误 | HTTP 200 + `text/event-stream`，事件 `error` 或流建立失败 JSON | 订阅 `event: error`，或读建立阶段的 JSON | `common/websocket/sse_manager.go:87-91`、`:199-200` |
| 后台失败标识 | 落库状态 `todo/doing/done/error/terminated` 与异步 `message` 文案 | 轮询 `GET /api/v1/system/update-data` 或任务状态接口 | `common/websocket/task_manager.go:51-55`、`common/websocket/update_api.go:85` |

注意 `SuccessResponse` 与 `ErrorResponse` 只输出 `status`、`message` 两键（`common/websocket/types.go:88-94`），没有 `data`；而 `gin.H` 直写的错误多带 `data:null`。两者不可混用解析。

## 2. 本地错误表（Go Handler 逐字）

### 2.1 任务 API 与任务管理（`api.go`、`task.go`）

| 来源 | 触发条件 | 字面错误文本 | HTTP | 锚点 |
|---|---|---|---|---|
| `SubmitTask` | 外层 JSON 绑定/各类型 content 反序列化失败 | `invalid parameters: ` 拼接 `err.Error()` | 200 | `common/websocket/api.go:307`、`:329`、`:394`、`:454`、`:481`、`:581` |
| `SubmitTask` | 默认模型查询失败 | `invalid parameters: failed to resolve default model: ` 拼接 `err.Error()` | 200 | `common/websocket/api.go:340`、`:405`、`:531`、`:592` |
| `SubmitTask` | 未配置默认模型（mcp/ai_infra/skill） | `invalid parameters: model.token is required when no default model is configured` | 200 | `common/websocket/api.go:348`、`:413`、`:600` |
| `SubmitTask` | agent_scan 未配置默认模型 | `invalid parameters: no default model configured` | 200 | `common/websocket/api.go:539` |
| `SubmitTask` | 技能白名单校验失败 | `invalid parameters: unknown skill: ` 拼接技能名 | 200 | `common/websocket/api.go:491` |
| `SubmitTask` | 服务端 Agent 配置读取失败 | `invalid parameters: failed to load agent config: ` 拼接 `err.Error()` | 200 | `common/websocket/api.go:509` |
| `SubmitTask` | 缺少 agent_id 与 agent_config | `invalid parameters: agent_id or agent_config must be provided` | 200 | `common/websocket/api.go:517` |
| `SubmitTask` | 未知任务类型 | `unsupported task type` | 200 | `common/websocket/api.go:646` |
| `SubmitTask` | `AddTaskApi` 失败 | `task creation failed: ` 拼接 `err.Error()` | 200 | `common/websocket/api.go:656` |
| `GetTaskStatus` | 路径参数为空 | `session ID is required` | 200 | `common/websocket/api.go:687` |
| `GetTaskStatus`、`GetTaskResult` | 会话 ID 格式非法 | `invalid session ID format` | 200 | `common/websocket/api.go:697`、`:783` |
| `GetTaskStatus` | 会话不存在 | `task not found` | 200 | `common/websocket/api.go:708` |
| `GetTaskStatus` | 事件查询失败 | `failed to retrieve task data` | 200 | `common/websocket/api.go:719` |
| `GetTaskResult` | 尚无 `resultUpdate` 事件 | `task result not available yet` | 200 | `common/websocket/api.go:796` |
| `GetTaskResult` | 事件反序列化失败 | `failed to retrieve task result` | 200 | `common/websocket/api.go:807` |
| `HandleTaskSSE` | 参数为空/格式非法/任务不存在 | `sessionId不能为空`、`无效的sessionId格式`、`任务不存在` | 400/404 | `common/websocket/task.go:219`、`:229`、`:240` |
| `HandleTaskSSE` | 建立连接失败 | `建立SSE连接失败: ` 拼接 `err.Error()` | 500 | `common/websocket/task.go:254` |
| `HandleTaskCreate` | 绑定失败/格式非法/建任务失败 | `参数错误`、`无效的会话ID格式`、`任务创建失败: ` 拼接 `err.Error()` | 200 | `common/websocket/task.go:278`、`:288`、`:308` |
| `HandleUpdateTask` | 校验失败 | `会话ID不能为空`、`无效的会话ID格式`、`参数错误: `、`请求参数验证失败: `、`任务信息更新失败: ` | 200 | `common/websocket/task.go:385`、`:395`、`:405`、`:415`、`:432` |
| `HandleDeleteTask` | 校验/删除失败 | `会话ID不能为空`、`无效的会话ID格式`、`任务删除失败: ` | 200 | `common/websocket/task.go:454`、`:464`、`:481` |
| `HandleTerminateTask` | 校验/终止失败 | `会话ID不能为空`、`无效的会话ID格式`、`任务终止失败: ` | 200 | `common/websocket/task.go:336`、`:346`、`:363` |
| `HandleShare` | 校验/权限/存储失败 | `参数错误: `、`sessionId不能为空`、`无效的sessionId格式`、`获取任务详情失败: `、`无权限访问`、`设置分享失败: ` | 400/500/403 | `common/websocket/task.go:853`、`:861`、`:871`、`:883`、`:891`、`:900` |
| `HandleGetTaskDetail` | 校验/查询失败 | `sessionId不能为空`、`无效的sessionId格式`、`获取任务详情失败: ` | 400/500 | `common/websocket/task.go:919`、`:929`、`:946` |
| `HandleGetTaskList` | 搜索/列表失败 | `搜索任务失败: `、`获取任务列表失败: ` | 200 | `common/websocket/task.go:814`、`:827` |
| `HandleDownloadFile` | 校验失败 | `sessionId不能为空`、`无效的会话ID格式`、`参数错误: `、`文件URL不能为空` | 400 | `common/websocket/task.go:968`、`:978`、`:991`、`:1001` |
| `HandleDownloadFile` | 按错误文本分流 | `任务不存在`、`文件不存在于此任务中`、`文件不存在` | 404 | `common/websocket/task.go:1018-1035` |
| `HandleDownloadFile` | 其他下载错误 | `文件下载失败: ` 拼接 `err.Error()` | 500 | `common/websocket/task.go:1039` |
| `validateFileUpload` | 文件名为空/含非法字符 | `文件名不能为空`、`文件名包含非法字符` | 200 | `common/websocket/task.go:190`、`:195` |
| `validateTaskUpdateRequest` | 标题超长 | `标题长度超过限制` | 200 | `common/websocket/task.go:206` |
| 分片上传 | 参数缺失/非法 | `参数不完整: 需要 fileId, filename, chunkIndex, totalChunks`、`无效的fileId格式`、`文件名包含非法字符`、`无效的chunkIndex`、`无效的totalChunks`、`chunkIndex必须小于totalChunks`、`参数不完整` | 200 | `common/websocket/task.go:584`、`:594`、`:604`、`:615`、`:625`、`:634`、`:736` |
| 分片读写 | 文件获取/读取/上传失败 | `获取分片数据失败: `、`打开分片文件失败: `、`读取分片数据失败: `、`分片上传失败: `、`文件合并失败: ` | 200 | `common/websocket/task.go:645`、`:656`、`:667`、`:683`、`:772` |

### 2.2 知识库与模型管理

| 来源 | 触发条件 | 字面错误文本 | HTTP | 锚点 |
|---|---|---|---|---|
| `knowledge_api.go` | 参数/YAML/JSON 解析 | `参数解析失败`、`YAML解析失败: `、`JSON解析失败: ` | 400 | `common/websocket/knowledge_api.go:217`、`:224`、`:882` |
| `knowledge_api.go` | 必填为空 | `指纹名称不能为空`、`CVE编号不能为空`、`评测集名称不能为空`、`评测数据不能为空` | 400 | `common/websocket/knowledge_api.go:228`、`:492`、`:886`、`:892` |
| `knowledge_api.go` | 内容校验 | `指纹内容校验失败: `、`漏洞内容校验失败: `、`第%d条数据的prompt不能为空` | 400 | `common/websocket/knowledge_api.go:233`、`:507`、`:902` |
| `knowledge_api.go` | 名称非法 | `指纹名称非法`、`CVE编号非法`、`原CVE编号非法`、`指纹分类名称非法`、`评测集名称非法`、`评测集名称非法，只允许字母、数字、下划线和横线` | 400 | `common/websocket/knowledge_api.go:238`、`:496`、`:559`、`:500`、`:824`、`:909` |
| `knowledge_api.go` | 路径越界 | `非法路径`（内部错误 `path traversal detected: %q is outside base %q`） | 400 | `common/websocket/knowledge_api.go:243`、`safeJoinPath` `:57` |
| `knowledge_api.go` | 冲突 | `指纹已存在`、`新指纹名称已存在`、`该CVE编号的漏洞已存在`、`新CVE编号的漏洞已存在`、`评测集已存在`、`新评测集名称已存在` | 409 | `common/websocket/knowledge_api.go:247`、`:370`、`:532`、`:635`、`:918`、`:1007` |
| `knowledge_api.go` | 不存在 | `原指纹不存在`、`原漏洞不存在`、`原评测集不存在`、`评测集不存在` | 404/400 | `common/websocket/knowledge_api.go:358`、`:609`、`:995`、`:1056` |
| `knowledge_api.go` | 写入/序列化 | `文件写入失败: `、`YAML序列化失败: `、`JSON序列化失败: `、`创建目录失败: `、`删除失败: `、`删除原文件失败: ` | 500/400 | `common/websocket/knowledge_api.go:252`、`:537`、`:925`、`:522`、`:1060`、`:642` |
| `knowledge_api.go` | 批量删除汇总 | `部分删除失败`、`部分CVE未找到`、`参数解析失败或CVE列表为空`、`参数错误` | 500/404/400 | `common/websocket/knowledge_api.go:699`、`:703`、`:668`、`:267` |
| `knowledge2_api.go` | 通用 CRUD 助手 | `content parameter is required`、`name must not be empty`、`failed to save config: `、`update failed: `、`delete failed: `、`invalid filename`、`missing info.id field`、`file not found` | 400/500 | `common/websocket/knowledge2_api.go:77`、`:93`、`:81`、`:106`、`:124`、`:182`、`:177`、`:224` |
| `knowledge2_api.go` | Agent 配置 | `invalid config name`、`config not found`、`failed to read config: `、`failed to retrieve: `、`content must not be empty`、`connectivity check failed: `、`Saved successfully and connectivity check passed` | 400/404/500/200 | `common/websocket/knowledge2_api.go:422`、`:432`、`:438`、`:401`、`:531`、`:543`、`:585` |
| `knowledge2_api.go` | 连通性与 prompt 测试 | `Invalid request body: `、`Content cannot be empty`、`Prompt cannot be empty`、`Failed to run connectivity test: `、`Failed to create temporary file: `、`Failed to write config file: `、`Failed to resolve agent-scan directory: `、`Failed to resolve uv binary: `、`Failed to run prompt test: `、`Failed to parse result: ` | 400/500 | `common/websocket/knowledge2_api.go:828`、`:836`、`:885`、`:846`、`:895`、`:906`、`:917`、`:925`、`:942`、`:953` |
| `knowledge2_api.go` | jailbreak 读取 | `Failed to resolve prompt security directory: `、`Failed to read strategy map: `、`Failed to parse strategy map: ` | 200 + `status:1` | `common/websocket/knowledge2_api.go:336`、`:345`、`:354` |
| `model_api.go` | 字段校验 | `模型ID不能为空`、`模型名称不能为空`、`API Token不能为空`、`基础URL不能为空`、`模型ID列表不能为空`、`请求参数错误: ` | 200 | `common/websocket/model_api.go:181`、`:270`、`:280`、`:290`、`:563`、`:249` |
| `model_api.go` | 权限/存在性 | `模型不存在`、`无权限查看此模型`、`模型ID已存在`、`模型不存在或无权限`、`检查模型失败: `、`检查模型权限失败: `、`读取模型失败: ` | 200 | `common/websocket/model_api.go:195`、`:206`、`:317`、`:425`、`:307`、`:415`、`:464` |
| `model_api.go` | 探针与持久化 | `模型校验失败: `、`创建模型失败: `、`更新模型失败: `、`删除模型失败: `、`获取模型列表失败: ` | 200 | `common/websocket/model_api.go:339`、`:364`、`:527`、`:601`、`:130` |
| `mcp_server.go` | 插件名读取失败 | `err.Error()` 填入 `msg`，`code:1` | 500 | `common/websocket/mcp_server.go:39-43` |

### 2.3 静态路由、代理与系统接口

| 来源 | 触发条件 | 字面错误文本 | HTTP | 锚点 |
|---|---|---|---|---|
| `server.go` | images 路径含 `..` | `Forbidden`（纯文本） | 403 | `common/websocket/server.go:127-129` |
| `serveStaticFallback` | `/api/` 或 `/api-checker` 前缀未匹配 | `{"detail": "API endpoint not found"}` | 404 | `common/websocket/server.go:351-355` |
| `serveStaticFallback` | embed 静态资源读取失败且回退 index 也失败 | `Internal Server Error`（纯文本） | 500 | `common/websocket/server.go:363-368` |
| `proxy.go` | 请求体读取/超限 | `读取检测请求失败`、`检测请求体过大` | 400/413 | `common/apichecker/proxy.go:148`、`:152` |
| `proxy.go` | 配置不可用 | `AIG 模型配置不可用`、`model_id 不能为空`、`模型配置不存在或无权使用`、`请求体字段校验失败` | 503/400/404 | `common/apichecker/proxy.go:179`、`:183`、`:197`、`:203` |
| `proxy.go` | 请求体重建失败 | `创建检测请求失败` | 500 | `common/apichecker/proxy.go:169`、`:218` |
| `writeBadGateway` | 上游不可用 | `API checker upstream unavailable`，包络 `status:1, data:null` | 502 | `common/apichecker/proxy.go:267-275` |
| `validateRef` | ref 非法 | `ref must not be empty`、`ref too long (max 200 chars)`、`ref %q contains invalid characters: only [a-zA-Z0-9._-/] are allowed` | 200（异步状态内） | `common/websocket/update_api.go:66-77` |
| `runDataUpdate` | 同步失败 | `failed to create temp dir: %v`、`invalid ref: %v`、`git clone failed: %v\n%s`、`copy failed: %v` | 200（异步状态内） | `common/websocket/update_api.go:220`、`:228`、`:243`、`:252` |
| `copyDataDirs`/`copyDir` | 拷贝失败 | `copying data/%s: %w`、`resolving dst %q: %w`、`read %s: %w`、`write %s: %w` | 200（异步状态内） | `common/websocket/update_api.go:292`、`:315`、`:355`、`:358` |
| `HandleVersionCheck` | 版本探测失败 | `failed to fetch latest version: %v`（`message`）、`Unable to check for updates: %v`（`data.message`） | 200 + `status:1` | `common/websocket/version_api.go:90`、`:95` |

## 3. 下游翻译表（WS/SSE/Python）

| 层级 | 事件/文案 | 翻译动作 | 锚点 |
|---|---|---|---|
| Python 子进程 | `error` 事件由 `error_log(msg)` 写出，内容为 `ErrorLog(msg=msg)` | Go `ParseStdoutLine` 走 `AgentMsgTypeError` 分支，调用 `ErrorCallback(content)` | `agent-scan/agent_scan/utils/aig_logger.py:168-170`、`common/agent/parse_cmdline.go:205-207` |
| Python 子进程 | `Agent provider is not valid` | 由 `scanLogger.error_log` 发出，转为 WS `error` 事件 | `agent-scan/agent_scan/main.py:211` |
| Python 子进程 | `Execution failed: ` 拼接异常与堆栈 | 由 `error_log` 发出（agent-scan/mcp-scan/skill-scan 三处） | `agent-scan/agent_scan/main.py:259`、`mcp-scan/mcp_scan/main.py:285`、`skill-scan/skill_scan/main.py:237` |
| Python 子进程 | `[LLM Error:` 前缀错误串 | Python 内部标识，最终仍由 `error_log` 汇入 `error` 事件 | `agent-scan/agent_scan/utils/llm.py:29-38` |
| Python 子进程 | `agent_error` 事件类型 | `[仓库内未找到字面实现]`（仓库内只有 `error` 事件类型） | `common/agent/parse_cmdline.go:205` |
| Go stdout 解析 | `Failed to AgentMsgTypeNewPlanStep unmarshal command`、`Failed to AgentMsgTypeStatusUpdate unmarshal command`、`Failed to AgentMsgTypeToolUsed unmarshal command`、`Failed to AgentMsgTypeActionLog unmarshal command`、`Failed to AgentMsgTypeResultUpdate unmarshal command` | 记 error 日志并丢弃该行，不触发回调 | `common/agent/parse_cmdline.go:105`、`:128`、`:144`、`:152`、`:163` |
| Go stdout 解析 | `Failed to parse result file json`、`Failed to parse result file`、`Failed to upload file` | 结果文件解析/上传失败，记日志 | `common/agent/parse_cmdline.go:170`、`:174`、`:185`、`:194`、`:199` |
| WS → 落库 | `error` 事件触发 `UpdateSessionStatus(sessionId, TaskStatusError)` | 服务端任务终态置为 `error` | `common/websocket/task_manager.go:472-477` |
| SSE 推送 | `连接不存在: sessionId=%s`、`序列化事件失败: %v`、`发送事件失败: %v`、`streaming unsupported` | 连接不存在按调试日志处理，其余记 error 日志并终止推送 | `common/websocket/sse_manager.go:170`、`:196`、`:203`、`:67` |
| SSE 落库 | `存储事件失败`、`推送事件到SSE失败` 日志前缀 | `handleEvent` 先落库再推送，任一失败即返回 | `common/websocket/task_manager.go:552-563` |

## 4. 后台失败标识表

| 标识/文案 | 取值或原文 | 含义 | 锚点 |
|---|---|---|---|
| `TaskStatusTodo` / `TaskStatusDoing` | `todo` / `doing` | 服务端任务待执行 / 执行中 | `common/websocket/task_manager.go:51-52` |
| `TaskStatusDone` | `done` | 收到 `resultUpdate` 后写入的终态 | `common/websocket/task_manager.go:53`、`:480` |
| `TaskStatusError` | `error` | 收到 `error` 事件后写入的终态 | `common/websocket/task_manager.go:54`、`:474` |
| `TaskStatusTerminated` | `terminated` | 终止后的终态 | `common/websocket/task_manager.go:55` |
| Agent 侧状态 | `pending` / `running` / `complete` / `failed` | 子进程步骤状态，仅用于 SSE 渲染，不与服务端状态混用 | `common/agent/types.go:42-48` |
| 同步初始态 | `idle`、`cloning repository…`、`copying data directories…`、`sync started`、`sync already running` | `UpdateStatus.Message` 的阶段值 | `common/websocket/update_api.go:99`、`:176`、`:248`、`:168`、`:188` |
| 同步成功终态 | `sync complete — %d file(s) updated from ref %q`，`success:true` | 克隆与拷贝完成 | `common/websocket/update_api.go:256` |
| 同步失败终态 | `failed to create temp dir: %v`、`git clone failed: %v\n%s`、`copy failed: %v`，`success:false` | 异步失败，`GET /api/v1/system/update-data` 返回 `status:1` | `common/websocket/update_api.go:220`、`:243`、`:252`、`:130-133` |
| 版本探测降级 | 返回当前版本且 `error` 为 nil | 网络/解析异常时对外表现为「已是最新版本」 | `common/websocket/version_api.go:156-158`、`:165-167`、`:190-191` |
| 附件下载/解压/克隆 | `download failed: %v`、`extract failed: %v`、`clone failed: %v`、`Unsupported file type: ` | Agent 侧附件准备失败，最终经 `error` 事件回传 | `common/agent/mcp_task.go:102`、`:114`、`:122`、`:96`；`common/agent/skill_task.go:101`、`:113`、`:121` |
| ZIP 解压（通用） | `打开ZIP文件失败: %v` | `utils.ExtractZipFile` 失败 | `common/utils/utils.go:306` |

## 5. 共变耦合与修改清单

- 改包络助手（`common/websocket/types.go:88-98`）或 `APIResponse`（`common/websocket/api.go:134-138`）→ 同步本页总览表与 [`api-reference.md`](api-reference.md) 的第 1 节，确认哪些 handler 仍带 `data` 键。
- 改 stdout `type` 字面量或 `content` 键（`common/agent/parse_cmdline.go:101-208`）→ 同步第 3 张表的翻译规则与 Python 四个 `aig_logger.py` 的 `error_log` 输出。
- 改 `TaskStatusError` 写入逻辑（`common/websocket/task_manager.go:472-477`）→ 同步服务端状态常量（`:51-55`）与 Agent 侧状态枚举（`common/agent/types.go:42-48`）的边界说明。
- 改 `validateRef` / `allowedDataDirs`（`common/websocket/update_api.go:52-77`）→ 同步第 4 张表的异步失败文案与 `copyDataDirs` 拒绝逻辑（`:263-297`）。
- 改代理错误出口（`common/apichecker/proxy.go:267-275`）→ 同步 `serveStaticFallback` 对 ServicePrefix 的 404 判断（`common/websocket/server.go:352-353`）与 [`configuration.md`](configuration.md) 的上游地址配置。
- 新增错误文案时先在本页检索逐字是否存在；不存在则按源码原文登记，禁止用近似文案替代。
