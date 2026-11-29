---
kind: api-contract
scope: task-submission-status-result-and-upload
status: draft
origin: generated
source_paths: [common/websocket/api.go, common/websocket/task.go, common/agent/agent_task.go, common/agent/types.go]
symbols: [SubmitTask, GetTaskStatus, GetTaskResult, MCPTaskRequest, AIInfraScanTaskRequest, PromptSecurityTaskRequest, AgentScanTaskRequest, SkillScanTaskRequest, ModelParams, TaskCreateRequest, MergeChunksRequest, HandleUploadFile, HandleUploadFileChunk, HandleMergeFileChunks]
upstream: [contracts/api-reference.md, integrations/topology-and-mapping.md]
downstream: [contracts/error-codes.md, contracts/api/tasks-and-system.md, contracts/api/knowledge-and-models.md]
---

# 第三方任务 API：提交、状态、结果与上传

本页逐字段定义 `POST /api/v1/app/taskapi/tasks` 的五类请求 DTO、`GET /api/v1/app/taskapi/status/:id`、`GET /api/v1/app/taskapi/result/:id` 与三个上传接口。路由归属与包络见 [`api-reference.md`](../api-reference.md)，字段如何变成 Agent argv 见 [`integrations/topology-and-mapping.md`](../../integrations/topology-and-mapping.md)，错误字符串协议映射见 [`error-codes.md`](../error-codes.md)。所有 JSON Key 与错误文案逐字取自源码。

## 1. 接口清单与公共行为

| 方法 | 路径 | Handler 与锚点 | 请求形态 | 成功 data | 鉴权 |
|---|---|---|---|---|---|
| POST | /api/v1/app/taskapi/tasks | `SubmitTask` `common/websocket/api.go:299` | JSON：`content` 为 `json.RawMessage`、`type` 为字符串（`common/websocket/api.go:300-303`） | `TaskCreateResponse`：`session_id`（`common/websocket/api.go:661-667`） | 继承 `appSecurity` 的 `username`（`common/websocket/server.go:197`、`:282`），另走 `resolveTaskAPIUsername`（`common/websocket/api.go:155-167`） |
| GET | /api/v1/app/taskapi/status/:id | `GetTaskStatus` `common/websocket/api.go:681` | 路径参数 `id` | `TaskStatusResponse` 六字段（`common/websocket/api.go:739-752`） | 同上 |
| GET | /api/v1/app/taskapi/result/:id | `GetTaskResult` `common/websocket/api.go:766` | 路径参数 `id` | 首条 `resultUpdate` 事件的 `EventData` 原样对象（`common/websocket/api.go:801-815`） | 同上 |
| POST | /api/v1/app/taskapi/upload | `HandleUploadFile` `common/websocket/task.go:508` | multipart：`file` | `tm.UploadFile` 结果（`common/websocket/task.go:535`、`:548-552`） | 同上 |
| POST | /api/v1/app/taskapi/uploadChunk | `HandleUploadFileChunk` `common/websocket/task.go:570` | multipart：`fileId`/`filename`/`chunkIndex`/`totalChunks`/`chunk` | 分片上传结果（`common/websocket/task.go:677`、`:692-696`） | 同上 |
| POST | /api/v1/app/taskapi/mergeChunks | `HandleMergeFileChunks` `common/websocket/task.go:718` | JSON：`MergeChunksRequest` | 合并结果（`common/websocket/task.go:766`、`:781-785`） | 同上 |

`SubmitTask` 的成功/失败均使用 HTTP 200 + `status` 0/1（`common/websocket/api.go:305-309`、`:661-667`）；`GetTaskStatus`、`GetTaskResult` 与三个上传接口同样以 HTTP 200 + `status` 为主（`common/websocket/task.go:513-552`），但校验分支存在真实状态码，见 [`error-codes.md`](../error-codes.md) 与 [`tasks-and-system.md`](tasks-and-system.md)。

## 2. 五类请求 DTO 字段字典

公共模型对象 `ModelParams` 定义于 `common/websocket/api.go:48-58`，五类任务中 `model` 字段复用其结构。

| JSON Key | 类型 | 约束 | 语义 | 锚点 |
|---|---|---|---|---|
| `base_url` | string | example `https://api.openai.com/v1` | 模型 API 基址 | `common/websocket/api.go:49` |
| `token` | string | example `sk-xxx` | API Token | `common/websocket/api.go:50` |
| `model` | string | example `gpt-4` | 模型名 | `common/websocket/api.go:51` |
| `limit` | int | `omitempty` | 请求上限 | `common/websocket/api.go:52` |
| `extra_headers` | map[string]string | `omitempty`，支持点号路径 | 随请求发送的额外头 | `common/websocket/api.go:55` |
| `extra_body` | map[string]any | `omitempty` | 合并进请求体 | `common/websocket/api.go:57` |

### 2.1 MCPTaskRequest（`mcp_scan`，`common/websocket/api.go:62-73`）

| JSON Key | 类型 | 必填/默认 | 落点与约束 | 锚点 |
|---|---|---|---|---|
| `prompt` | string | `omitempty` | 写入 `TaskCreateRequest.Content` | `common/websocket/api.go:63`、`:384` |
| `model.model` | string | `omitempty`；空时尝试系统默认 | 写 `params.model.model` | `common/websocket/api.go:65`、`:335-362`、`:366` |
| `model.token` | string | `omitempty`；空时尝试系统默认 | 写 `params.model.token`；无默认模型时报 `model.token is required...` | `common/websocket/api.go:66`、`:348`、`:367` |
| `model.base_url` | string | `omitempty`；仅填充空值 | 写 `params.model.base_url` | `common/websocket/api.go:67`、`:359-361`、`:368` |
| `thread` | int | `omitempty`，example `4` | DTO 有声明，但 `SubmitTask` 的 `params` 未写入该键 | `common/websocket/api.go:69`、`:364-371` |
| `language` | string | `omitempty`，example `zh` | DTO 有声明，mcp_scan 分支未写入 `CountryIsoCode` | `common/websocket/api.go:70`、`:378-387` |
| `attachments` | string | `omitempty` | 非空时追加到 `Attachments` 数组 | `common/websocket/api.go:71`、`:372-375` |
| `headers` | map[string]string | `omitempty` | 写 `params.headers` | `common/websocket/api.go:72`、`:370` |

### 2.2 AIInfraScanTaskRequest（`ai_infra_scan`，`common/websocket/api.go:77-86`）

| JSON Key | 类型 | 必填/默认 | 落点与约束 | 锚点 |
|---|---|---|---|---|
| `target` | []string | example `https://example.com` | `strings.Join(req.Target, "\n")` 写入 `Content` | `common/websocket/api.go:78`、`:445` |
| `headers` | map[string]string | 无 `omitempty` 标记 | 写 `params.headers` | `common/websocket/api.go:79`、`:429` |
| `timeout` | int | example `30` | 写 `params.timeout` | `common/websocket/api.go:80`、`:430` |
| `model.model` | string | `omitempty`；空时回退默认 | 写 `params.model.model` | `common/websocket/api.go:82`、`:400-427`、`:432` |
| `model.token` | string | `omitempty`；空时回退默认 | 写 `params.model.token`；无默认模型时报必填文案 | `common/websocket/api.go:83`、`:413`、`:433` |
| `model.base_url` | string | `omitempty` | 写 `params.model.base_url` | `common/websocket/api.go:84`、`:424-426`、`:434` |

### 2.3 PromptSecurityTaskRequest（`model_redteam_report`，`common/websocket/api.go:96-106`）

| JSON Key | 类型 | 必填/默认 | 落点与约束 | 锚点 |
|---|---|---|---|---|
| `model` | []ModelParams | 数组 | 写 `params.model`（数组） | `common/websocket/api.go:97`、`:460` |
| `eval_model` | ModelParams | 对象 | 写 `params.eval_model`；此分支无默认模型回退逻辑 | `common/websocket/api.go:98`、`:461` |
| `dataset.dataFile` | []string | example `JailBench-Tiny` 等 | 写 `params.dataset.dataFile` | `common/websocket/api.go:100`、`:462` |
| `dataset.numPrompts` | int | example `100` | 写 `params.dataset.numPrompts` | `common/websocket/api.go:101`、`:462` |
| `dataset.randomSeed` | int | example `42` | 写 `params.dataset.randomSeed` | `common/websocket/api.go:102`、`:462` |
| `prompt` | string | 可选 | 写 `Content` | `common/websocket/api.go:104`、`:471` |
| `techniques` | []string | 可选 | 写 `params.techniques` | `common/websocket/api.go:105`、`:463` |

已知不对称：DTO 的 `dataset` 只声明 `dataFile`/`numPrompts`/`randomSeed`（`common/websocket/api.go:99-103`），而 Go 执行端还读取 `promptColumn`（`common/agent/prompt_tasks.go:74`），该键无法从本 API 入参透传。

### 2.4 AgentScanTaskRequest（`agent_scan`，`common/websocket/api.go:111-118`）

| JSON Key | 类型 | 必填/默认 | 落点与约束 | 锚点 |
|---|---|---|---|---|
| `agent_id` | string | `omitempty`；与 `agent_config` 互斥 | 走 `readAgentConfigContent` 查找服务端配置（`common/websocket/api.go:503-513`），并写 `params.agent_id` | `common/websocket/api.go:112`、`:553` |
| `agent_config` | string | `omitempty`；优先于 `agent_id` | 内联 YAML 直接作为 `agentData`，写 `params.agent_data` | `common/websocket/api.go:113`、`:500-502`、`:554` |
| `eval_model.model` | string | 空时回退默认 | 写 `params.eval_model.model` | `common/websocket/api.go:114`、`:524-550`、`:556` |
| `eval_model.token` | string | 空时回退默认 | 写 `params.eval_model.token` | `common/websocket/api.go:114`、`:525`、`:557` |
| `eval_model.base_url` | string | 空时回退默认 | 写 `params.eval_model.base_url` | `common/websocket/api.go:114`、`:526`、`:558` |
| `eval_model.limit` | int | 取默认模型 `Limit` | 写 `params.eval_model.limit` | `common/websocket/api.go:548`、`:559` |
| `language` | string | `omitempty`，example `zh` | 写 `TaskCreateRequest.CountryIsoCode` | `common/websocket/api.go:115`、`:573` |
| `prompt` | string | `omitempty` | 写 `Content` | `common/websocket/api.go:116`、`:570` |
| `skills` | []string | `omitempty`；逐项必须在白名单 | 写 `params.skills`；白名单为 `agent.AgentScanSkills`（`common/agent/agent_task.go:35-46`） | `common/websocket/api.go:117`、`:487-496`、`:561` |

`agent_id` 或 `agent_config` 二者至少提供一个，否则返回 `invalid parameters: agent_id or agent_config must be provided`（`common/websocket/api.go:514-521`）。注意 `params` 同时保留 `agent_id` 与 `agent_data`，`dispatchTask` 在 `agent_id` 非空时会以服务端配置覆盖 `agent_data`（`common/websocket/task_manager.go:363-378`）。

### 2.5 SkillScanTaskRequest（`skill_scan`，`common/websocket/api.go:122-131`）

| JSON Key | 类型 | 必填/默认 | 落点与约束 | 锚点 |
|---|---|---|---|---|
| `prompt` | string | `omitempty`，可为 GitHub 仓库 URL | 写 `Content`；附件非空时执行端优先以附件为扫描目标（`common/websocket/api.go:628-631`） | `common/websocket/api.go:123`、`:638` |
| `model.model` | string | `omitempty`；空时回退默认 | 写 `params.model.model` | `common/websocket/api.go:125`、`:587-614`、`:618` |
| `model.token` | string | `omitempty`；空时回退默认 | 写 `params.model.token` | `common/websocket/api.go:126`、`:600`、`:619` |
| `model.base_url` | string | `omitempty` | 写 `params.model.base_url` | `common/websocket/api.go:127`、`:611-613`、`:620` |
| `language` | string | `omitempty`，example `zh` | 写 `CountryIsoCode` | `common/websocket/api.go:129`、`:641` |
| `attachments` | string | `omitempty` | 非空时追加到 `Attachments` | `common/websocket/api.go:130`、`:623-626` |

## 3. TaskCreateRequest 与类型装配矩阵

`TaskCreateRequest` 定义于 `common/websocket/task.go:39-49`，是前端建任务与第三方 API 共用的落库载荷。

| JSON Key | Go 字段 | 类型 | 约束 | 语义 |
|---|---|---|---|---|
| `id` | `ID` | string | `validate:"required"` | 消息 ID，前端生成（`common/websocket/task.go:40`） |
| `sessionId` | `SessionID` | string | `validate:"required"` | 会话/任务 ID（`common/websocket/task.go:41`） |
| `username` | `Username` | string | `omitempty` | 用户名，中间件覆盖（`common/websocket/task.go:42`） |
| `taskType` | `Task` | string | `validate:"required"` | 任务类型字面量（`common/websocket/task.go:43`） |
| `timestamp` | `Timestamp` | int64 | `validate:"required"` | 毫秒时间戳（`common/websocket/task.go:44`） |
| `content` | `Content` | string | `validate:"required"` | 任务内容描述（`common/websocket/task.go:45`） |
| `params` | `Params` | map[string]interface{} | `omitempty` | 任务参数字典（`common/websocket/task.go:46`） |
| `attachments` | `Attachments` | []string | `omitempty` | 附件列表（`common/websocket/task.go:47`） |
| `countryIsoCode` | `CountryIsoCode` | string | `omitempty` | 语言标识（`common/websocket/task.go:48`） |

`type` 判别值到任务类型字面量的映射（`common/websocket/api.go:322-650`；常量定义 `common/agent/types.go:73-82`）：

| `type` 入参 | `Task` 常量字面量 | `Content` 来源 | 关键 `params` 键 | 锚点 |
|---|---|---|---|---|
| `mcp_scan` | `Mcp-Scan` | `req.Prompt` | `model`、`headers` | `common/websocket/api.go:323-387` |
| `ai_infra_scan` | `AI-Infra-Scan` | `strings.Join(req.Target, "\n")` | `headers`、`timeout`、`model` | `common/websocket/api.go:388-447` |
| `model_redteam_report` | `Model-Redteam-Report` | `req.Prompt` | `model`、`eval_model`、`dataset`、`techniques` | `common/websocket/api.go:448-474` |
| `agent_scan` | `Agent-Scan` | `req.Prompt` | `agent_id`、`agent_data`、`eval_model`、`skills` | `common/websocket/api.go:475-574` |
| `skill_scan` | `Skill-Scan` | `req.Prompt` | `model`；`CountryIsoCode` 取 `language` | `common/websocket/api.go:575-642` |

其他取值均落入 `default` 分支并返回 `unsupported task type`（`common/websocket/api.go:643-650`）。装配完成后统一调用 `tm.AddTaskApi(&taskReq)`（`common/websocket/api.go:651`）。

## 4. 状态与结果接口出参字典

`TaskStatusResponse` 定义于 `common/websocket/api.go:141-148`，由 `GetTaskStatus` 组装（`common/websocket/api.go:739-746`）：

| JSON Key | 类型 | 来源 | 锚点 |
|---|---|---|---|
| `session_id` | string | `session.ID` | `common/websocket/api.go:740` |
| `status` | string | `session.Status`，服务端状态为 `todo/doing/done/error/terminated` | `common/websocket/api.go:741` |
| `title` | string | `session.Title` | `common/websocket/api.go:742` |
| `created_at` | int64 | `session.CreatedAt`，毫秒 | `common/websocket/api.go:743` |
| `updated_at` | int64 | `session.UpdatedAt`，毫秒 | `common/websocket/api.go:744` |
| `log` | string | 所有 `actionLog` 事件的 `ActionLog` 字符串拼接（`common/websocket/api.go:726-736`） | `common/websocket/api.go:745` |

`TaskCreateResponse` 仅含 `session_id`（`common/websocket/api.go:151-153`）。`GetTaskResult` 取 `resultUpdate` 事件列表的首条 `EventData` 并反序列化为 `map[string]interface{}` 原样返回（`common/websocket/api.go:792-815`）；无事件时返回 `task result not available yet`（`common/websocket/api.go:794-799`）。结果事件结构 `ResultUpdateEvent` 的字段为 `id`、`type`、`timestamp`、`result`（`common/websocket/task.go:139-144`）。

## 5. 上传三接口字段字典

| 接口 | 字段 | 来源/绑定 | 约束 | 锚点 |
|---|---|---|---|---|
| upload / uploadFile | `file` | `c.FormFile("file")` | 文件名非空且不含 `..`、`/`、`\`；失败文案 `文件名不能为空` / `文件名包含非法字符` | `common/websocket/task.go:511`、`common/websocket/task.go:186-198` |
| uploadChunk | `fileId` | `c.PostForm("fileId")` | 必填；不得含 `..`、`/`、`\`，否则 `无效的fileId格式` | `common/websocket/task.go:575`、`:581-598` |
| uploadChunk | `filename` | `c.PostForm("filename")` | 必填；不得含 `..`、`/`、`\`，否则 `文件名包含非法字符` | `common/websocket/task.go:576`、`:601-608` |
| uploadChunk | `chunkIndex` | `c.PostForm("chunkIndex")` | `strconv.Atoi` 且 `>= 0`，且必须小于 `totalChunks` | `common/websocket/task.go:577`、`:611-638` |
| uploadChunk | `totalChunks` | `c.PostForm("totalChunks")` | `strconv.Atoi` 且 `> 0` | `common/websocket/task.go:578`、`:621-629` |
| uploadChunk | `chunk` | `c.FormFile("chunk")` | 必须可打开并读取 | `common/websocket/task.go:641-671` |
| mergeChunks | `fileId` | JSON `fileId` | `binding:"required"`；不得含 `..`、`/`、`\` | `common/websocket/task.go:701`、`:733-750` |
| mergeChunks | `filename` | JSON `filename` | `binding:"required"`；不得含 `..`、`/`、`\` | `common/websocket/task.go:702`、`:752-760` |
| mergeChunks | `totalChunks` | JSON `totalChunks` | `binding:"required"` 且大于 0 | `common/websocket/task.go:703`、`:733-740` |
| mergeChunks | `fileSize` | JSON `fileSize` | `binding:"required"` 且大于 0 | `common/websocket/task.go:704`、`:733-740` |

`MergeChunksRequest` 完整定义见 `common/websocket/task.go:700-705`。分片上传成功后 `message` 取自 `result.Message`（`common/websocket/task.go:694`），合并成功固定为 `文件合并成功`（`common/websocket/task.go:783`）。

## 6. SubmitTask 错误字符串逐字表

下表文案逐字取自 `common/websocket/api.go`；带 `err.Error()` 的条目在源码中以字符串拼接返回，表中保留前缀原文。全部为 HTTP 200 + `status:1` + `data:null`。

| 触发条件 | `message` 原文 | 锚点 |
|---|---|---|
| 外层 JSON 绑定失败 | `invalid parameters: ` 拼接 `err.Error()` | `common/websocket/api.go:304-310` |
| `mcp_scan` content 反序列化失败 | `invalid parameters: ` 拼接 `err.Error()` | `common/websocket/api.go:325-332` |
| 默认模型查询失败（mcp/ai_infra/skill） | `invalid parameters: failed to resolve default model: ` 拼接 `err.Error()` | `common/websocket/api.go:338-343`、`:403-408`、`:589-594` |
| 无默认模型（mcp/ai_infra/skill） | `invalid parameters: model.token is required when no default model is configured` | `common/websocket/api.go:348`、`:413`、`:600` |
| `ai_infra_scan` content 反序列化失败 | `invalid parameters: ` 拼接 `err.Error()` | `common/websocket/api.go:390-397` |
| `model_redteam_report` content 反序列化失败 | `invalid parameters: ` 拼接 `err.Error()` | `common/websocket/api.go:450-457` |
| `agent_scan` content 反序列化失败 | `invalid parameters: ` 拼接 `err.Error()` | `common/websocket/api.go:477-484` |
| 技能不在白名单 | `invalid parameters: unknown skill: ` 拼接技能名 | `common/websocket/api.go:487-495` |
| 服务端 Agent 配置加载失败 | `invalid parameters: failed to load agent config: ` 拼接 `err.Error()` | `common/websocket/api.go:505-512` |
| 缺少 agent_id 与 agent_config | `invalid parameters: agent_id or agent_config must be provided` | `common/websocket/api.go:514-521` |
| `agent_scan` 默认模型查询失败 | `invalid parameters: failed to resolve default model: ` 拼接 `err.Error()` | `common/websocket/api.go:528-534` |
| `agent_scan` 无默认模型 | `invalid parameters: no default model configured` | `common/websocket/api.go:536-542` |
| `skill_scan` content 反序列化失败 | `invalid parameters: ` 拼接 `err.Error()` | `common/websocket/api.go:577-584` |
| 未知 `type` | `unsupported task type` | `common/websocket/api.go:643-649` |
| `tm.AddTaskApi` 失败 | `task creation failed: ` 拼接 `err.Error()` | `common/websocket/api.go:651-659` |
| 创建成功 | `task created successfully`，`status:0`，`data.session_id` | `common/websocket/api.go:661-667` |

状态与结果接口的逐字文案：`session ID is required`（`common/websocket/api.go:687`、`:773`）、`invalid session ID format`（`common/websocket/api.go:697`、`:783`）、`task not found`（`common/websocket/api.go:708`）、`failed to retrieve task data`（`common/websocket/api.go:719`）、`task result not available yet`（`common/websocket/api.go:796`）、`failed to retrieve task result`（`common/websocket/api.go:807`）、成功 `ok`（`common/websocket/api.go:750`、`:814`）。

## 7. 共变耦合与修改清单

- 改五类 DTO 字段（`common/websocket/api.go:62-131`）→ 同步 `SubmitTask` 对应分支的 `params` 组装（`common/websocket/api.go:364-371`、`:428-436`、`:459-464`、`:552-562`、`:616-622`）与 `TaskCreateRequest` 落点，并核对执行端局部 struct tag（如 `promptColumn`，`common/agent/prompt_tasks.go:74`）。
- 改 `ModelParams`（`common/websocket/api.go:48-58`）→ 同时核对 `database.ModelParams` 六键与掩码策略，见 [`knowledge-and-models.md`](knowledge-and-models.md)。
- 改默认模型回退（`:334-362`、`:399-427`、`:523-550`、`:586-614`）→ 同步本页错误字符串表与 [`error-codes.md`](../error-codes.md)。
- 改 `TaskCreateRequest`（`common/websocket/task.go:39-49`）→ 同步前端建任务接口 `HandleTaskCreate`（`common/websocket/task.go:271-327`）与 `dispatchTask` 构造（`common/websocket/task_manager.go:383-394`）。
- 改上传字段或分片参数（`common/websocket/task.go:575-786`）→ 同步 app/tasks 侧同名 handler 的复用说明（[`tasks-and-system.md`](tasks-and-system.md)）与文件名安全校验 `validateFileUpload`（`common/websocket/task.go:186-198`）。
- 改 `type` 判别值集合（`common/websocket/api.go:322-650`）→ 同步 `common/agent/types.go:73-82` 的任务类型常量与术语表 [`overview/glossary.md`](../../overview/glossary.md)。
