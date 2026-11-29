---
kind: mapping
scope: integrations-topology-and-field-mapping
status: draft
origin: generated
source_paths: [common/websocket/api.go, common/websocket/task.go, common/websocket/task_manager.go, common/agent/types.go, common/agent/agent.go, common/agent/mcp_task.go, common/agent/prompt_tasks.go, common/agent/agent_task.go, common/agent/skill_task.go, common/agent/parse_cmdline.go, common/websocket/server.go]
symbols: [SubmitTask, AddTaskApi, dispatchTask, TaskCreateRequest, TaskRequest, WSMessage, McpTask.Execute, ModelRedteamReport.Execute, AgentTask.Execute, SkillTask.Execute, ParseStdoutLine, handleEvent]
upstream: [overview/glossary.md, overview/system-architecture.md]
downstream: [integrations/index.md, integrations/downstream/python-scanners.md, integrations/downstream/llm-gateway.md, integrations/downstream/task-server.md, integrations/downstream/api-checker.md]
---

# 主链字段映射：入向 HTTP → Agent argv → stdout → WS/SSE

本页消除「三明治夹心盲区」：只描述底层传输基类无法说明「哪个业务字段变成哪个下游字典键」。锚点全部为仓库根相对路径 + 真实行号。术语沿用 [`overview/glossary.md`](../overview/glossary.md)，全景见 [`overview/system-architecture.md`](../overview/system-architecture.md)。

## 1. 全链路拓扑与符号调用树

```mermaid
graph LR
  FE["前端 POST /api/v1/app/taskapi/tasks"] --> ST["SubmitTask 按五种 type 组装 params"]
  ST --> AT["AddTaskApi 落 TaskCreateRequest"]
  AT --> DT["dispatchTask 替换 model_id 与 agent_id"]
  DT --> WS["WSMessage task_assign 下发"]
  WS --> AG["Agent.processMessage 解 TaskRequest"]
  AG --> T1["四类 Task.Execute 拼 argv"]
  T1 --> PY["四个 Python 子进程"]
  PY --> PS["ParseStdoutLine 解包"]
  PS --> CB["TaskCallbacks 回调"]
  CB --> HE["HandleAgentEvent 与 handleEvent"]
  HE --> SSE["SSE 推前端"]
```

符号调用树（电报体）：
- 入口装配：`common/websocket/server.go:47` `RunWebServer`；任务 API 挂载 `common/websocket/server.go:285`，`SubmitTask(c, taskManager)` 位于 `common/websocket/server.go:286`。
- 入向：`common/websocket/api.go:299` `SubmitTask` → `common/websocket/api.go:322-650` 五种 `type` 分支 → `common/websocket/api.go:651` `tm.AddTaskApi`。
- 落库与分发：`common/websocket/task_manager.go:158` `AddTaskApi` → `common/websocket/task_manager.go:257` `dispatchTask` → `common/websocket/task_manager.go:383-394` `WSMessage` → `common/websocket/task_manager.go:412` `WriteJSON`。
- Agent 执行：`common/agent/agent.go:232` `processMessage` → `common/agent/agent.go:241-245` `task_assign` 解出 `TaskRequest` → `common/agent/agent.go:261-298` 构造 `TaskCallbacks` 并 `taskFunc.Execute`。
- 封装：`common/agent/mcp_task.go:45`、`common/agent/prompt_tasks.go:66`、`common/agent/agent_task.go:57`、`common/agent/skill_task.go:46` 四个 `Execute`。
- 出站：`common/agent/parse_cmdline.go:86` `ParseStdoutLine` → `common/agent/agent.go:267-295` 回调 → `common/websocket/task_manager.go:423` `HandleAgentEvent` → `common/websocket/task_manager.go:539` `handleEvent` 落库 + 推 SSE。

## 2. 上游入参字段 → 下游字典键映射矩阵

`TaskCreateRequest` 定义于 `common/websocket/task.go:39-49`；`SubmitTask` 只读 HTTP 体 `{content,type}`（`common/websocket/api.go:300-303`），五种类型各自把 `content` 内的业务字段重排为 `params` 字典键。

| 入向 HTTP 字段（`common/websocket/api.go`） | 任务类型 | 落点 `TaskCreateRequest` / `params` 键 | 权威行号 | 下层消费方 |
|---|---|---|---|---|
| `content.type` | 全部 | `Task` 字段（字面量 `TaskTypeXxx`） | `common/websocket/api.go:322-650` | `common/agent/agent.go:262` 按 `GetName()` 选执行器 |
| `content.prompt` | `mcp_scan` | `Content` | `common/websocket/api.go:384` | `common/agent/mcp_task.go:60` `--prompt` |
| `content.model.model/token/base_url` | `mcp_scan` | `params.model.{model,token,base_url}` | `common/websocket/api.go:364-371` | `common/agent/mcp_task.go:48-52` `ScanMcpRequest.Model` |
| `content.headers` | `mcp_scan` | `params.headers` | `common/websocket/api.go:370` | `common/agent/mcp_task.go:150-154` 逐条 `--header k:v` |
| `content.attachments` | `mcp_scan` | `Attachments` | `common/websocket/api.go:372-375` | `common/agent/mcp_task.go:82-117` 下载解压 |
| `content.target[]` | `ai_infra_scan` | `Content`（`strings.Join(...,"\n")`） | `common/websocket/api.go:445` | `common/agent/tasks.go` 纯 Go 扫描 |
| `content.headers/timeout/model.*` | `ai_infra_scan` | `params.headers/timeout/model.*` | `common/websocket/api.go:428-436` | `common/agent/tasks.go` |
| `content.model[]` | `model_redteam_report` | `params.model`（数组） | `common/websocket/api.go:459-460` | `common/agent/prompt_tasks.go:68,97-105` 循环 `--model/--base_url/--api_key/--max_concurrent` |
| `content.eval_model` | `model_redteam_report` | `params.eval_model` | `common/websocket/api.go:461` | `common/agent/prompt_tasks.go:69,107-116` |
| `content.dataset` | `model_redteam_report` | `params.dataset` | `common/websocket/api.go:462` | `common/agent/prompt_tasks.go:70-75` `dataset.dataFile/numPrompts/randomSeed/promptColumn` |
| `content.techniques` | `model_redteam_report` | `params.techniques` | `common/websocket/api.go:463` | `common/agent/prompt_tasks.go:182-187` |
| `content.prompt` | `model_redteam_report` | `Content` | `common/websocket/api.go:471` | `common/agent/prompt_tasks.go:83,131-133` `Custom:prompt=...` |
| `content.agent_id` / `content.agent_config` | `agent_scan` | `agent_data`（YAML 文本） | `common/websocket/api.go:498-521,554` | `common/agent/agent_task.go:66,102-106` 写临时 YAML |
| `content.eval_model` | `agent_scan` | `params.eval_model` | `common/websocket/api.go:555-560` | `common/agent/agent_task.go:58-63,117-119` `-m/-k/-u` |
| `content.skills` | `agent_scan` | `params.skills` | `common/websocket/api.go:561` | `common/agent/agent_task.go:68,161-168` `--skills=` |
| `content.language` | `agent_scan` / `skill_scan` | `CountryIsoCode` → `TaskRequest.Language` | `common/websocket/api.go:573,641` | `common/agent/agent_task.go:109-112` |
| `content.prompt` | `agent_scan` | `Content` | `common/websocket/api.go:570` | `common/agent/agent_task.go:123,162-164` `--prompt=` |
| `content.model.*` | `skill_scan` | `params.model.{model,token,base_url}` | `common/websocket/api.go:616-622` | `common/agent/skill_task.go:49-53` |
| `content.attachments` | `skill_scan` | `Attachments` | `common/websocket/api.go:623-626` | `common/agent/skill_task.go:83-116` |

已知不对称：`PromptSecurityTaskRequest.Datasets` 在 `common/websocket/api.go:99-103` 只声明 `dataFile/numPrompts/randomSeed`，而 Go 执行端读取 `promptColumn`（`common/agent/prompt_tasks.go:74`）；该列无法从本 API 入参透传。

## 3. dispatchTask 的键替换：从 ID 到完整凭据

`dispatchTask` 先浅拷贝 `task.Params` 到 `enhancedParams`（`common/websocket/task_manager.go:288-292`），再按三个键做替换，最终作为 `TaskContent.Params`（`common/websocket/task_manager.go:389`）下发。

| 入向键 | 替换后键 | 值形态 | 分支条件 | 权威行号 |
|---|---|---|---|---|
| `model_id` | `model` | 单个 `*database.ModelParams` | 字符串形态 | `common/websocket/task_manager.go:323-331` |
| `model_id` | `model` | `[]*database.ModelParams` | `[]interface{}` 形态 | `common/websocket/task_manager.go:332-347` |
| `eval_model_id` | `eval_model` | 单个 `*database.ModelParams` | 字符串形态 | `common/websocket/task_manager.go:352-360` |
| `agent_id` | `agent_data` | YAML 文本 `string` | 非空字符串；用户名缺省走 `PublicUser` | `common/websocket/task_manager.go:363-378` |

`database.ModelParams` 的字段集为 `model/token/base_url/limit/extra_headers/extra_body`（`pkg/database/model.go:28-36`）。替换是「增键不删键」：`model_id` / `eval_model_id` / `agent_id` 仍留在 `enhancedParams`，执行端只读新键（例：`common/agent/agent_task.go:66-69`）。`Vaild` 探针在此处被注释掉（`common/websocket/task_manager.go:304-310`），真正的模型校验落在模型管理 API（`common/websocket/model_api.go:323-334`）。Agent 侧反序列化目标为 `TaskRequest`（`common/agent/types.go:125-133`），其 `params` 是 `json.RawMessage`，由各 `Execute` 二次解包。

## 4. 下游返回键 → 上游回填矩阵

Python stdout 每行统一为 `{"type","content"}`（`common/agent/parse_cmdline.go:59-62`），Go 按 `type` 分支（`common/agent/parse_cmdline.go:101-208`），回调由 `common/agent/agent.go:266-296` 转成 WS 消息。

| stdout `type` | `content` 内消费键 | Go 解包目标 | 上游回填路径 | 权威行号 |
|---|---|---|---|---|
| `newPlanStep` | `stepId`、`title` | `CmdNewPlanStep` | `NewPlanStepCallback` → `SendNewPlanStep` → `newPlanStep` WS → SSE | `common/agent/parse_cmdline.go:102-124`、`common/agent/agent.go:280-282` |
| `statusUpdate` | `stepId`、`brief`、`description`、`status` | `CmdStatusUpdate`；`running` 生成 `uuid` 作 `StatusId` | `StepStatusUpdateCallback` → `SendStepStatusUpdate` | `common/agent/parse_cmdline.go:125-140`、`common/agent/agent.go:284-286` |
| `toolUsed` | `tool_id`、`tool_name`、`brief`、`status`、`stepId`、`params` | `CmdToolUsed` → `CreateTool` | `ToolUsedCallback` → `SendToolUsed` | `common/agent/parse_cmdline.go:141-148`、`common/agent/agent.go:480` |
| `actionLog` | `tool_id`、`tool_name`、`stepId`、`log` | `CmdActionLog` | `ToolUseLogCallback` → `SendsToolUsedLog` | `common/agent/parse_cmdline.go:149-155`、`common/agent/agent.go:272-274` |
| `resultUpdate` | `content`（映射）；`upload=true` 时 `content[i].attachment` | `map[string]interface{}`；附件经 `UploadFile` 换成 URL | `ResultCallback` → `SendTaskResult` → SSE/落库 | `common/agent/parse_cmdline.go:156-204`、`common/agent/agent.go:267-270` |
| `error` | 整段 `content` 原样转字符串 | `string(cmd.Content)` | `ErrorCallback` → `SendError` | `common/agent/parse_cmdline.go:205-207`、`common/agent/agent.go:292-294` |

服务端 `handleEvent` 先 `StoreEvent` 落库，再 `sseManager.SendEvent` 推前端（`common/websocket/task_manager.go:539-569`）。`upload` 开关只有 `ModelRedteamReport.Execute` 传 `true`（`common/agent/prompt_tasks.go:220`），其余三个封装传 `false`（`common/agent/mcp_task.go:212`、`common/agent/agent_task.go:156`、`common/agent/skill_task.go:173`）。

## 5. 共变耦合与修改清单（Co-Change Playbook）

- 改 `TaskCreateRequest`（`common/websocket/task.go:39-49`）字段 → 同步 `common/websocket/api.go:364-371,428-436,459-464,552-562,616-622` 五个组装点，并核对各 `Execute` 的局部 struct tag。
- 改 `dispatchTask` 替换键（`common/websocket/task_manager.go:323-378`）→ 同步四个 `Execute` 的 `json` tag；增删键时确认「增键不删键」语义未被破坏。
- 改 `TaskRequest`（`common/agent/types.go:125-133`）→ 同步 `common/websocket/task_manager.go:383-394` 构造与 `common/agent/agent.go:241-245` 反序列化。
- 改 stdout `type` 字面量或 `content` 键 → 同步 `common/agent/parse_cmdline.go:31-62,101-208` 与 Python 三个 `aig_logger.py`、PromptSecurity `cli/aig_logger.py`。
- 改 `handleEvent`（`common/websocket/task_manager.go:539`）→ 同步 SSE 事件类型与前端渲染；参见 [`downstream/python-scanners.md`](downstream/python-scanners.md) 与 [`integrations/index.md`](index.md)。
