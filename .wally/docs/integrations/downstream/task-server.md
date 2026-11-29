---
kind: downstream-contract
scope: agent-to-webserver-http-callbacks
status: draft
origin: generated
source_paths: [common/utils/api.go, common/websocket/server.go, common/websocket/task.go, common/websocket/knowledge_api.go, common/agent/parse_cmdline.go, common/agent/mcp_task.go, common/agent/prompt_tasks.go, common/agent/skill_task.go, common/runner/runner.go, pkg/vulstruct/advisory.go]
symbols: [DownloadFile, UploadFile, UploadFileResponse, GetEvaluationsDetail, LoadRemoteFingerPrints, LoadRemoteVulStruct, newTransferClient, newAPIClient, HandleUploadFile, HandleDownloadFile]
upstream: [integrations/topology-and-mapping.md, architecture/agent-worker.md]
downstream: [integrations/index.md, integrations/downstream/python-scanners.md]
---

# Agent 回连 webserver：五个 HTTP 调用精确契约

Agent 既是 WS 客户端，也是 webserver 的 HTTP 客户端：下载附件、上传报告附件、取评测集、取指纹与漏洞库。服务端实现同在本仓，故不属外部黑盒；黑盒边界见 [`../index.md`](../index.md)。上一跳字段来源见 [`../topology-and-mapping.md`](../topology-and-mapping.md)。

## 1. 方向、共享客户端与符号调用树

| 类别 | 函数 | 客户端 | 总超时 | 调用方 |
|---|---|---|---|---|
| 文件下载 | `DownloadFile` `common/utils/api.go:69` | `newTransferClient` `:76` | 无总超时 | `common/agent/mcp_task.go:100`、`common/agent/skill_task.go:99` |
| 文件上传 | `UploadFile` `common/utils/api.go:130` | `newTransferClient` `:171` | 无总超时 | `common/agent/parse_cmdline.go:183` |
| 小 JSON API | `GetEvaluationsDetail` `common/utils/api.go:199` | `newAPIClient` `:209` | 2 分钟 | `common/agent/prompt_tasks.go:167` |
| 小 JSON API | `LoadRemoteFingerPrints` `common/utils/api.go:237` | `newAPIClient` `:253` | 2 分钟 | `common/runner/runner.go:108` |
| 小 JSON API | `LoadRemoteVulStruct` `common/utils/api.go:282` | `newAPIClient` `:298` | 2 分钟 | `pkg/vulstruct/advisory.go:75` |

调用树：`Task.Execute` → `utils.DownloadFile/GetEvaluationsDetail`；`ParseStdoutLine` → `utils.UploadFile`（`common/agent/parse_cmdline.go:166-203`）；`Runner.initFingerprints` → `LoadRemoteFingerPrints`（`common/runner/runner.go:108`）；`AdvisoryEngine` → `LoadRemoteVulStruct`（`pkg/vulstruct/advisory.go:75`）。

## 2. 五个 HTTP 调用精确契约

所有调用统一带 Header `X-APIKey: zhuque`（`common/utils/api.go:88,168,206,250,295`）。

| 函数 | 方法与 URL 模板 | 请求字典键 / Body | Header | 成功判定 | 响应解包 | 权威行号 |
|---|---|---|---|---|---|---|
| `DownloadFile` | `POST http://{server}/api/v1/app/tasks/{sessionId}/downloadFile` | `{"fileUrl": uri}` | `Content-Type: application/json`；`X-APIKey: zhuque` | `StatusCode == 200`；否则返回状态码 + body | 响应体 `io.Copy` 直接写入本地路径 | `common/utils/api.go:78-83,87-88,97-114` |
| `UploadFile` | `POST http://{server}/api/v1/app/tasks/uploadFile` | multipart 字段 `file`，文件名 `filepath.Base(filePath)` | `Content-Type: writer.FormDataContentType()`；`X-APIKey: zhuque` | `StatusCode == 200` 且 JSON 可解析 | `UploadFileResponse.data.fileUrl` / `data.filename` | `common/utils/api.go:120-127,143,161,167-168,184-196` |
| `GetEvaluationsDetail` | `GET http://{server}/api/v1/knowledge/evaluations/{name}` | 无 body | `X-APIKey: zhuque` | `StatusCode == 200` 且 JSON 可解析 | 只取 `msg.data`（`json.RawMessage`），忽略 `status/message` | `common/utils/api.go:199-206,222-234` |
| `LoadRemoteFingerPrints` | `GET http://{hostname}/api/v1/knowledge/fingerprints?page=1&size=9999` | 无 body | `X-APIKey: zhuque` | `StatusCode == 200` 且 JSON 可解析 | `data.items[]` 逐条 `parser.InitFingerPrintFromData`；`data.total` 仅解包不使用 | `common/utils/api.go:237-250,259-279` |
| `LoadRemoteVulStruct` | `GET` URL 由调用方传入：`http://{host}/api/v1/knowledge/vulnerabilities?page=1&size=9999&lang={lang}` | 无 body | `X-APIKey: zhuque` | `StatusCode == 200` 且 JSON 可解析 | 取 `data.items[]`（`Total` 解包不使用）；返回 `[]json.RawMessage` | `common/utils/api.go:282-295,304-315`；URL 构造 `pkg/vulstruct/advisory.go:75` |

`UploadFileResponse` 定义为 `status`/`message`/`data{fileUrl,filename}`（`common/utils/api.go:120-127`）。`DownloadFile` 在写入前自校验本地路径非空且不含 `..`（`common/utils/api.go:70-74`）；调用方还需自保路径边界，函数注释明确不做路径验证（`common/utils/api.go:66-68`）。

## 3. 响应解包与上游回填

- **报告附件 URL 回填**：`ParseStdoutLine` 的 `upload=true` 分支把 `resultUpdate.content[i].attachment`（本地相对路径）经 `path.Join(rootDir, attachment)` 交给 `UploadFile`（`common/agent/parse_cmdline.go:178-183`），再用 `info.Data.FileUrl` 覆盖原键（`:189`），重组 `content["content"]` 后回调前端（`:192-204`）。`common/agent/prompt_tasks.go:154` 下载的评测附件同样经 `DownloadFile` 落地。
- **评测集落盘**：`GetEvaluationsDetail` 只返回 `data` 段（`common/utils/api.go:227-234`），`PromptTask.Execute` 写入 `os.TempDir()` 下以数据集名和时间戳命名的 JSON 文件（`common/agent/prompt_tasks.go:163-178`），再拼成 `MultiDataset:dataset_file=...` argv。
- **指纹编译**：`LoadRemoteFingerPrints` 对 `data.items[]` 逐条调用 `parser.InitFingerPrintFromData`，解析失败记录 `Fatalf` 并跳过该条（`common/utils/api.go:270-278`）。
- **漏洞规则**：`LoadRemoteVulStruct` 仅返回原始 `data.items[]`（`common/utils/api.go:315`），由 `pkg/vulstruct` 继续解析；语言通过 URL 的 `lang` 参数切换（`pkg/vulstruct/advisory.go:75`）。
- **上传前置校验**：`common/agent/prompt_tasks.go:144-149` 验证临时文件路径必须位于 `uploads` 目录内，防止路径穿越。

## 4. 超时策略与失败语义

| 策略 | 值 | 作用域 | 权威行号 |
|---|---|---|---|
| `responseHeaderTimeout` | `30s` | 所有请求；只约束等待响应头，不限制长传输 body | `common/utils/api.go:37-43,55` |
| `requestTimeout` | `2m` | 仅 `newAPIClient` 的整体 `Timeout` | `common/utils/api.go:41-42,60-64` |
| 文件传输 | 无总超时 | `newTransferClient` 不设 `Client.Timeout` | `common/utils/api.go:45-57` |

失败传播：`DownloadFile` 非 200 返回 `下载失败，HTTP 状态码：N content:...`（`common/utils/api.go:98-101`），上层包装为 `download failed`（`common/agent/mcp_task.go:101-103`）；`UploadFile` 失败时 `ParseStdoutLine` 记日志并 `return`（`common/agent/parse_cmdline.go:184-187`），该条 resultUpdate 不再回调。服务端 sending headers 后卡住不会被超时截断，这是接受的取舍（`common/utils/api.go:47-49`）。

## 5. 服务端落点（本仓内）

| 路由 | 注册位置 | Handler |
|---|---|---|
| `POST /api/v1/app/tasks/uploadFile` | `common/websocket/server.go:222` | `HandleUploadFile` `common/websocket/task.go:508` |
| `POST /api/v1/app/tasks/{sessionId}/downloadFile` | `common/websocket/server.go:234` | `HandleDownloadFile` `common/websocket/task.go:962` |
| `GET /api/v1/knowledge/evaluations/{name}` | `common/websocket/server.go:159` | `HandleGetEvaluationDetail` `common/websocket/knowledge_api.go:815` |
| `GET /api/v1/knowledge/fingerprints` | `common/websocket/server.go:141` | `HandleListFingerprints` `common/websocket/knowledge_api.go:88` |
| `GET /api/v1/knowledge/vulnerabilities` | `common/websocket/server.go:150` | `HandleListVulnerabilities` `common/websocket/knowledge_api.go:390` |

## 6. 共变耦合与修改清单（Co-Change Playbook）

- 改请求字典键（如 `fileUrl`）→ 同步服务端 Handler 与 `common/agent/mcp_task.go:100`、`common/agent/skill_task.go:99`、`common/agent/prompt_tasks.go:154`。
- 改 `UploadFileResponse.data` 结构 → 同步 `common/agent/parse_cmdline.go:183-190` 的 `info.Data.FileUrl` 回填。
- 改 `X-APIKey` 值或 Header 名 → 五个客户端调用点全改（`common/utils/api.go:88,168,206,250,295`）。
- 改超时常量 → 评估大附件场景；`requestTimeout` 仅影响小 JSON API（`common/utils/api.go:60-64`）。
- 改知识库分页参数 `page=1&size=9999` → 同步 `common/utils/api.go:246` 与 `pkg/vulstruct/advisory.go:75`，并确认服务端上限。
