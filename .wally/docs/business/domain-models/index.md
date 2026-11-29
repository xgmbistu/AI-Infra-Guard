---
kind: domain-model
scope: domain-models-index
status: draft
origin: generated
source_paths: [pkg/database/task.go, pkg/database/model.go, common/websocket/task.go, common/agent/types.go, common/agent/parse_cmdline.go, common/runner/runner.go, common/utils/api.go, pkg/vulstruct/advisory.go, internal/mcp/scanner.go, common/websocket/knowledge2_api.go, common/websocket/knowledge_api.go]
symbols: [Session, TaskMessage, User, Model, TaskStore, ModelStore, TaskCreateRequest, TaskRequest, SubTask, CmdContent]
upstream: [business/index.md, overview/glossary.md, overview/system-architecture.md]
downstream: [integrations/topology-and-mapping.md, architecture/data-and-adapter.md]
---

# 领域模型：ER、字段字典、读写归属与文件型知识库

本页登记 SQLite 持久化模型与内存/协议结构的精确字段集。术语映射见 [`../overview/glossary.md`](../../overview/glossary.md)，字段流转见 [`../integrations/topology-and-mapping.md`](../../integrations/topology-and-mapping.md)，业务流入口见 [`../index.md`](../index.md)。

## 1. ER 关系与归属总览

```mermaid
erDiagram
  USER ||--o{ SESSION : "owns"
  USER ||--o{ MODEL : "owns"
  SESSION ||--o{ TASKMESSAGE : "has"
```

- `Session` 通过 `Username` 外键关联 `User`（`pkg/database/task.go:63`），通过 `SessionID` 外键关联多条 `TaskMessage`（`pkg/database/task.go:64`）。
- `Model` 通过 `Username` 外键关联 `User`（`pkg/database/model.go:56`）。
- 自动迁移范围：`TaskStore.Init` 迁移 `User`/`Session`/`TaskMessage`（`pkg/database/task.go:100-105`），`ModelStore.Init` 迁移 `Model`（`pkg/database/model.go:70`）。

## 2. Session 精确字段字典

定义于 `pkg/database/task.go:46-66`；默认值与约束取自 GORM tag 原文。

| 字段 | 类型 | 默认值 | 约束（`gorm`） | 位置 |
|---|---|---|---|---|
| `ID` | `string` | 无 | `primaryKey;column:id` | `pkg/database/task.go:47` |
| `Username` | `string` | 无 | `column:username;not null` | `pkg/database/task.go:48` |
| `Title` | `string` | 无 | `column:title` | `pkg/database/task.go:49` |
| `TaskType` | `string` | 无 | `column:task_type;not null` | `pkg/database/task.go:50` |
| `Content` | `string` | 无 | `column:content;not null` | `pkg/database/task.go:51` |
| `Params` | `datatypes.JSON` | 无 | `column:params` | `pkg/database/task.go:52` |
| `Attachments` | `datatypes.JSON` | 无 | `column:attachments` | `pkg/database/task.go:53` |
| `Status` | `string` | `todo` | `column:status;not null;default:'todo'` | `pkg/database/task.go:54` |
| `AssignedAgent` | `string` | 无 | `column:assigned_agent` | `pkg/database/task.go:55` |
| `CountryIsoCode` | `string` | 无 | `column:contry_iso_code`（源码拼写如此） | `pkg/database/task.go:56` |
| `StartedAt` | `*int64` | `nil` | `column:started_at` | `pkg/database/task.go:57` |
| `CompletedAt` | `*int64` | `nil` | `column:completed_at` | `pkg/database/task.go:58` |
| `CreatedAt` | `int64` | 无 | `column:created_at;not null` | `pkg/database/task.go:59` |
| `UpdatedAt` | `int64` | 无 | `column:updated_at;not null` | `pkg/database/task.go:60` |
| `User` | `User` | 关联对象 | `foreignKey:Username` | `pkg/database/task.go:63` |
| `Messages` | `[]TaskMessage` | 关联集合 | `foreignKey:SessionID` | `pkg/database/task.go:64` |
| `Share` | `bool` | `false` | `column:share;not null;default:false` | `pkg/database/task.go:65` |

`Status` 取值为 `todo/doing/done/error/terminated`（`common/websocket/task_manager.go:51-55`）。启动时 `ResetRunningTasks` 把 `doing` 或 `failed` 批量改为 `error`（`pkg/database/task.go:92-97`）。

## 3. TaskMessage / User / Model 字段字典

`TaskMessage` 定义于 `pkg/database/task.go:69-79`，是 SSE 事件的落库载体：

| 字段 | 类型 | 默认值 | 约束 | 位置 |
|---|---|---|---|---|
| `ID` | `string` | 无 | `primaryKey;column:id` | `pkg/database/task.go:70` |
| `SessionID` | `string` | 无 | `column:session_id;not null` | `pkg/database/task.go:71` |
| `Type` | `string` | 无 | `column:type;not null` | `pkg/database/task.go:72` |
| `EventData` | `datatypes.JSON` | 无 | `column:event_data;not null` | `pkg/database/task.go:73` |
| `Timestamp` | `int64` | 无 | `column:timestamp;not null` | `pkg/database/task.go:74` |
| `CreatedAt` | `int64` | 无 | `column:created_at;not null` | `pkg/database/task.go:75` |
| `Session` | `Session` | 关联对象 | `foreignKey:SessionID` | `pkg/database/task.go:78` |

`User` 定义于 `pkg/database/task.go:36-43`：

| 字段 | 类型 | 默认值 | 约束 | 位置 |
|---|---|---|---|---|
| `UserID` | `string` | 无 | `primaryKey;column:user_id` | `pkg/database/task.go:37` |
| `Username` | `string` | 无 | `column:username;not null;uniqueIndex` | `pkg/database/task.go:38` |
| `Email` | `string` | 无 | `column:email;not null;uniqueIndex` | `pkg/database/task.go:39` |
| `IsActive` | `bool` | `true` | `column:is_active;not null;default:true` | `pkg/database/task.go:40` |
| `FirstLogin` | `bool` | `true` | `column:first_login;not null;default:true` | `pkg/database/task.go:41` |
| `CreatedAt` | `int64` | 无 | `column:created_at;not null` | `pkg/database/task.go:42` |

`Model` 定义于 `pkg/database/model.go:39-57`：

| 字段 | 类型 | 默认值 | 约束 | 位置 |
|---|---|---|---|---|
| `ModelID` | `string` | 无 | `primaryKey;column:model_id` | `pkg/database/model.go:40` |
| `Username` | `string` | 无 | `column:username;not null` | `pkg/database/model.go:41` |
| `ModelName` | `string` | 无 | `column:model_name;not null` | `pkg/database/model.go:42` |
| `Token` | `string` | 无 | `column:token;not null` | `pkg/database/model.go:43` |
| `BaseURL` | `string` | 无 | `column:base_url;not null` | `pkg/database/model.go:44` |
| `Note` | `string` | 无 | `column:note` | `pkg/database/model.go:45` |
| `Limit` | `int` | 无 | `column:limit` | `pkg/database/model.go:46` |
| `Default` | `[]string` | 无 | `gorm:"-"`（非持久列） | `pkg/database/model.go:47` |
| `CreatedAt` | `int64` | 无 | `column:created_at;not null` | `pkg/database/model.go:48` |
| `UpdatedAt` | `int64` | 无 | `column:updated_at;not null` | `pkg/database/model.go:49` |
| `ExtraHeaders` | `map[string]string` | 无 | `column:extra_headers;serializer:json` | `pkg/database/model.go:52` |
| `ExtraBody` | `map[string]any` | 无 | `column:extra_body;serializer:json` | `pkg/database/model.go:53` |
| `User` | `User` | 关联对象 | `foreignKey:Username` | `pkg/database/model.go:56` |

`ModelParams` 为下发用扁平结构，字段 `BaseUrl`/`Token`/`Model`/`Limit`/`ExtraHeaders`/`ExtraBody`（`pkg/database/model.go:28-36`），由 `dispatchTask` 替换 `model_id` 后构造（`common/websocket/task_manager.go:311-320`）。

## 4. Writer / Reader 归属矩阵

`TaskStore` 写方法（`pkg/database/task.go`）：`CreateUser:128`、`CreateSession:162`、`SetShare:180`、`UpdateSessionStatus:185`、`UpdateSessionAssignedAgent:202`、`UpdateSession:214`、`DeleteSession:221`、`DeleteSessionMessages:226`、`DeleteUser:230`、`UpdateUserFirstLogin:235`、`DeleteSessionWithMessages:240`、`CreateTaskMessage:257`、`StoreEvent:303`、`ResetRunningTasks:92`。读方法：`GetUser:135`、`GetUserByEmail:145`、`CheckUserExists:155`、`GetSession:170`、`GetSessionMessages:264`、`GetUserSessions:274`、`GetUserSessionsByType:286`、`GetSessionEvents:322`、`GetSessionEventsByType:327`、`SearchUserSessionsSimple:337`、`visibleSessionsQuery:373`。

`ModelStore` 写方法（`pkg/database/model.go`）：`CreateModel:79`、`UpdateModel:138`、`DeleteModel:174`、`BatchDeleteModels:179`、`AutoAddModels:205`。读方法：`GetModel:87`、`GetModelByUser:101`、`GetAllModels:111`、`GetUserModels:121`、`CheckModelExists:185`、`CheckModelExistsByUser:199`；YAML 模型见 `LoadYamlModels`（`pkg/database/yaml_model.go:31`）与 `GetYamlModel`（`pkg/database/yaml_model.go:51`）。

| 实体 | 主 Writer（`path:line`） | 主 Reader（`path:line`） | 触发业务 |
|---|---|---|---|
| `Session` | `TaskStore.CreateSession:162`、`UpdateSessionStatus:185`、`UpdateSessionAssignedAgent:202` | `TaskStore.GetSession:170` | 五类任务创建与分发（`common/websocket/task_manager.go:158-428`） |
| `TaskMessage` | `TaskStore.StoreEvent:303` | `GetSessionEvents:322`、`GetSessionEventsByType:327` | SSE 事件落库（`common/websocket/task_manager.go:549`） |
| `User` | `TaskStore.CreateUser:128`、`UpdateUserFirstLogin:235` | `GetUser:135`、`GetUserByEmail:145` | 登录与用户名解析（`common/websocket/api.go:155-167`） |
| `Model` | `ModelStore.CreateModel:79`、`UpdateModel:138` | `GetModel:87`、`GetUserModels:121` | 模型回退与 `model_id` 替换（`common/websocket/api.go:169-189`） |

## 5. 内存 / 协议结构字典

| 结构 | 用途 | 字段（`path:line`） |
|---|---|---|
| `TaskCreateRequest` | 入向 HTTP 请求体 / 服务端内存任务 | `ID`、`SessionID`、`Username`、`Task`、`Timestamp`、`Content`、`Params`、`Attachments`、`CountryIsoCode`（`common/websocket/task.go:39-49`） |
| `TaskRequest` | WS `task_assign` 下发给 Agent 的执行形态 | `SessionId`、`TaskType`、`Params`（`json.RawMessage`）、`Timeout`、`Content`、`Language`、`Attachments`（`common/agent/types.go:125-133`） |
| `SubTask` | 步骤计划项 | `Status`、`Title`、`StartedAt`、`StepId`（`common/agent/types.go:282-287`） |
| `CmdContent` | Python stdout 每行外层包络 | `Type`、`Content`（`json.RawMessage`）（`common/agent/parse_cmdline.go:59-62`） |

`TaskCreateRequest.Params` 是 `map[string]interface{}`，`TaskRequest.Params` 是 `json.RawMessage`（`common/agent/types.go:128`），由各 `Execute` 二次解包。`CmdContent` 的 `Content` 再按 `AgentMsgType*` 解为 `CmdNewPlanStep`/`CmdStatusUpdate`/`CmdToolUsed`/`CmdActionLog`（`common/agent/parse_cmdline.go:31-57`）。

## 6. 文件型知识库归属与加载入口

| 目录 | 内容 | 加载入口（`path:line`） | 语言/远程切换 |
|---|---|---|---|
| `data/fingerprints/` | 指纹 DSL YAML 规则 | 远程 `LoadRemoteFingerPrints`（`common/utils/api.go:237`）；本地目录扫描与 `parser.InitFingerPrintFromData`（`common/runner/runner.go:112-146`）；编译后 `preload.New`（`common/runner/runner.go:151`） | `LoadRemote` 为真走远程，否则读本地（`:106-113`） |
| `data/vuln/` | 中文 CVE 版本区间规则 | `AdvisoryEngine.LoadFromDirectory`（`pkg/vulstruct/advisory.go:43`） | 远程走 `LoadFromHost`（`pkg/vulstruct/advisory.go:74`） |
| `data/vuln_en/` | 英文 CVE 规则 | `initVulnerabilityDB` 中 `vulDir + "_en"`（`common/runner/runner.go:710-714`） | `Language=="en"` 时切换（`:711-713`） |
| `data/mcp/` | MCP 安全插件 YAML | `internal/mcp/scanner.go:111`、`internal/mcp/scanner.go:145`；知识库根常量 `MCPROOT="data/mcp"`（`common/websocket/knowledge2_api.go:133`） | 随插件目录加载 |
| `data/eval/` | 越狱评测 JSON 数据集 | `GetEvaluationsDetail` 按名取数（`common/utils/api.go:199`）；本地遍历 `root := "data/eval"`（`common/websocket/knowledge_api.go:732`）、按名读写（`common/websocket/knowledge_api.go:912`） | 数据集名由 `dataFile` 指定 |

指纹匹配时以 `Config{Body,Header,Icon,Hash}` 求值 DSL（`common/fingerprints/preload/preload.go:109-126`），漏洞匹配以 `AdvisoryConfig{Version,IsInternal}` 求值（`pkg/vulstruct/advisory.go:102-104`），两者共用 AST 但输入不同；评分分桶见 [`../architecture/data-and-adapter.md`](../../architecture/data-and-adapter.md)。

## 7. 共变耦合与修改清单（Co-Change Playbook）

- 改 `Session`/`TaskMessage` 字段（`pkg/database/task.go:46-79`）→ 同步 `TaskStore` 读写方法（`:128-337`）、`mustMarshalJSON`（`common/websocket/task_manager.go:1314-1324`）与前端事件渲染。
- 改 `Model` 字段（`pkg/database/model.go:39-57`）→ 同步 `ModelParams`（`:28-36`）、`dispatchTask` 替换（`common/websocket/task_manager.go:311-320`）与模型管理 API；参见 [`../integrations/topology-and-mapping.md`](../../integrations/topology-and-mapping.md)。
- 改 `CountryIsoCode` 列名（`pkg/database/task.go:56`）→ 注意源码拼写 `contry_iso_code`，迁移脚本与索引需同步，避免与 `countryIsoCode` JSON 键混淆。
- 改 `Status` 取值集合（`common/websocket/task_manager.go:51-55`）→ 同步 `isTerminalTaskStatus`（`:692-699`）、`ResetRunningTasks`（`pkg/database/task.go:92-97`）与 SSE 渲染。
- 改知识库目录名（`data/fingerprints/`、`data/vuln/`、`data/vuln_en/`、`data/mcp/`、`data/eval/`）→ 同步加载入口（`common/runner/runner.go:106-146`、`common/utils/api.go:199,237`、`common/websocket/knowledge2_api.go:133`、`common/websocket/knowledge_api.go:732`）与部署挂载。
- 改 stdout 包络 `CmdContent`（`common/agent/parse_cmdline.go:59-62`）→ 同步四份 Python `aig_logger.py` 与 [`../integrations/downstream/python-scanners.md`](../../integrations/downstream/python-scanners.md)。
