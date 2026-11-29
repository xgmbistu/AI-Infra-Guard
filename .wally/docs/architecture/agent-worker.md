---
kind: component
scope: agent-worker
status: draft
origin: generated
source_paths: [common/websocket/task_manager.go, common/websocket/agent.go, common/agent/agent.go, common/agent/types.go, cmd/agent/main.go, pkg/database/task.go]
symbols: [TaskManager, AddTask, AddTaskApi, dispatchTask, HandleAgentEvent, shouldIgnoreAgentEvent, AgentManager, Agent, TaskRequest, TaskContent, RegisterTaskFunc]
upstream: [INDEX.md, overview/system-architecture.md, overview/callchain-panorama.md, architecture/webserver-api.md]
downstream: [architecture/scan-engine.md, architecture/data-and-adapter.md, integrations/downstream/task-server.md, operations/runbook-and-observability.md]
---

# 定时/异步任务编排与 Agent 执行端

本页把服务端 `TaskManager`/`AgentManager` 与独立 Agent 进程之间的状态机、分派算法、协议载荷和终态判定串成一条可验证的链。HTTP 入口的路由与鉴权见 [Gin API 接入组件](webserver-api.md)，Agent 拿到任务后如何调用扫描引擎见 [核心引擎](scan-engine.md)，落库表结构见 [存储/缓存/传输底座](data-and-adapter.md)。

## 1. 服务端任务状态机与落库时机

服务端状态常量只有五个：`todo` / `doing` / `done` / `error` / `terminated`（`common/websocket/task_manager.go:51-55`），落库字段 `Session.Status` 默认 `'todo'`（`pkg/database/task.go:54`）。注意两条创建路径的初始状态**不同**：Web 路径 `AddTask` 注释写「状态为 todo」，实际构造的是 `TaskStatusDoing`（`common/websocket/task_manager.go:99-112`）；第三方 API 路径 `AddTaskApi` 才真正写 `TaskStatusTodo`（`common/websocket/task_manager.go:165-178`），随后由 `UpdateSessionAssignedAgent` 一并改成 `doing` 并写 `started_at`（`pkg/database/task.go:201-210`）。

```mermaid
stateDiagram-v2
    [*] --> todo: 第三方 API AddTaskApi 预存
    [*] --> doing: Web 提交 AddTask 预存
    todo --> doing: UpdateSessionAssignedAgent
    doing --> done: resultUpdate 事件
    doing --> error: error 事件
    doing --> terminated: TerminateTask 用户终止
    doing --> error: 重启 ResetRunningTasks
    done --> [*]
    error --> [*]
    terminated --> [*]
```

| 迁移 | 触发符号 | 精确条件 | 源码锚点 |
|---|---|---|---|
| 任意 → `error` | `ResetRunningTasks` | `status = 'doing' or status = 'failed'`，批量刷 `error` 并更新 `updated_at` | `pkg/database/task.go:92-96` |
| `doing` → `done` | `HandleAgentEvent` 的 `resultUpdate` 分支 | `convertToStruct(event, &ResultUpdateEvent{})` 成功后 | `common/websocket/task_manager.go:478-493` |
| `doing` → `error` | `HandleAgentEvent` 的 `error` 分支 | 只要事件类型字面量为 `error`，不解析内容 | `common/websocket/task_manager.go:472-477` |
| 非终态 → `terminated` | `TerminateTask` | 创建者本人且 `!isTerminalTaskStatus` | `common/websocket/task_manager.go:592-623` |
| 终态判定 | `isTerminalTaskStatus` | 仅 `done` / `error` / `terminated` 为真 | `common/websocket/task_manager.go:692-699` |

「重启即 error」与 Agent 侧 `pending/running/complete/failed`（`common/agent/types.go:43-48`）是两套命名空间，不可混用；术语映射见 [领域术语表](../overview/glossary.md)。

## 2. 创建路径与 100 秒 SSE 等待窗

`AddTask`（`common/websocket/task_manager.go:87-155`）是一条带阻塞等待的同步链；`AddTaskApi`（`common/websocket/task_manager.go:158-228`）跳过等待，直接取 Agent 下发。

| 步骤 | `AddTask`（Web） | `AddTaskApi`（第三方） |
|---|---|---|
| 去重 | `taskStore.GetSession` 命中即报「任务已存在」`:93-97` | 同逻辑 `:160-163` |
| 预存 | `Session{Status: TaskStatusDoing, Share: true}` `:100-112` | `Session{Status: TaskStatusTodo, Share: true}` `:166-178` |
| 等 SSE | `timeout := 100 * time.Second`，`HasConnection` 轮询，睡眠 500ms `:123-130` | 无此步 |
| 超时后果 | `cleanupFailedTask` 删内存 + 删库，返回「SSE连接建立超时」`:132-137` | 不适用 |
| 内存登记 | `tm.tasks[sessionId] = req` `:140-142` | 不登记，`dispatchTask` 不走此路径 |
| 选 Agent | `dispatchTask` 内 round-robin `:277-278` | 自身 round-robin `:191-192` |
| 下发 | `WriteJSON(taskMsg)` 含 `Timeout: 3600` `:411-412` | 同形式，无重试 `:220-221` |

代码注释写「每50ms检查一次」（`common/websocket/task_manager.go:129`），实际 `time.Sleep(500 * time.Millisecond)`，相差 10 倍；这是排障时容易误判的点。等待窗的本质是：前端必须先发 `GET /api/v1/app/tasks/sse/:sessionId` 建连（`common/websocket/task.go:213-268`），否则服务端会等待至 100 秒才回错。失败清理函数 `cleanupFailedTask` 同时删除内存 map 与数据库预存行（`common/websocket/task_manager.go:230-246`）。

## 3. round-robin 分派与模型 ID 替换契约

`dispatchCounter` 是 `TaskManager` 的 `uint64` 字段（`common/websocket/task_manager.go:66`），两条创建路径共用它：

| 环节 | 精确实现 | 源码锚点 |
|---|---|---|
| 候选集 | `GetAvailableAgents()` 仅返回 `isActive == true` 的连接，迭代 map 顺序不稳定 | `common/websocket/agent.go:513-526` |
| 计数 | `idx := atomic.AddUint64(&tm.dispatchCounter, 1) - 1` | `common/websocket/task_manager.go:277`、`:191` |
| 取模 | `selectedAgent := availableAgents[idx%uint64(len(availableAgents))]` | `common/websocket/task_manager.go:278` |
| 绑定 | `UpdateSessionAssignedAgent(sessionId, agentID)` 同时写 `status=doing`、`started_at` | `common/websocket/task_manager.go:282`、`pkg/database/task.go:201-210` |
| 二次校验 | 写前重读 `isActive`，失效则清空 `assigned_agent` 并报错 | `common/websocket/task_manager.go:398-408` |
| 写超时 | `SetWriteDeadline(time.Now().Add(writeWait))`，`writeWait = 60s` | `common/websocket/task_manager.go:411`、`common/websocket/agent.go:40` |
| 无重试 | 写失败直接返回，不改状态、不重选 | `common/websocket/task_manager.go:412-416` |

参数增强是分派阶段最重要的副作用。`addModel` 闭包（`common/websocket/task_manager.go:293-321`）用 `modelStore.GetModel(modelId)` 查库，把 `Model` 投影为 `database.ModelParams{Model, Token, BaseUrl, Limit, ExtraHeaders, ExtraBody}`（`:311-319`）；`record not found` 被翻译为「模型ID '%s' 不存在，请检查模型配置」（`:297-300`）。原始 `task.Params` 先浅拷贝到 `enhancedParams`（`:289-292`），再按以下字典键改写：

| 入参键 | 值类型分支 | 出参键与值 | 源码锚点 |
|---|---|---|---|
| `model_id` | `string` | `enhancedParams["model"] = *database.ModelParams` | `common/websocket/task_manager.go:323-331` |
| `model_id` | `[]interface{}` | `enhancedParams["model"] = []*database.ModelParams`，非字符串元素跳过 | `common/websocket/task_manager.go:332-347` |
| `eval_model_id` | `string` | `enhancedParams["eval_model"] = *database.ModelParams` | `common/websocket/task_manager.go:352-360` |
| `agent_id` | 非空 `string` | `enhancedParams["agent_data"] = string(agentData)`，用任务用户名读 YAML 配置，空则 `PublicUser` | `common/websocket/task_manager.go:363-378` |

最终 `WSMessage{Type: "task_assign", Content: TaskContent{...}}`（`common/websocket/task_manager.go:382-394`），`TaskContent` 字段为 `sessionId` / `taskType` / `content` / `params` / `attachments` / `timeout` / `countryIsoCode`（`common/websocket/task.go:153-161`）。Agent 侧反序列化目标为 `TaskRequest{Params: json.RawMessage}`（`common/agent/types.go:124-133`），因此 `enhancedParams` 中的 `ModelParams` 会在 Agent 侧再解成具体结构。注意 `model_id` 类型非法时只打 Error 日志、不下发（`common/websocket/task_manager.go:348-350`），这是静默失败路径。

## 4. WS 注册、心跳常量与上行协议

服务端心跳与连接常量集中在 `common/websocket/agent.go:35-54`：

| 常量 | 值 | 用途 | 源码锚点 |
|---|---:|---|---|
| `maxMessageSize` | `512 * 1024 * 1024`（512MB） | `SetReadLimit`，限制单条 Agent 消息 | `common/websocket/agent.go:37`、`:193` |
| `pongWait` | `120s` | 收到 pong 后重置读截止 | `common/websocket/agent.go:38`、`:194-197` |
| `pingPeriod` | `(pongWait * 8) / 10` = `96s` | 服务端 `writePump` 发 ping 的周期 | `common/websocket/agent.go:39`、`:360` |
| `writeWait` | `60s` | 所有写操作的 deadline | `common/websocket/agent.go:40` |
| `WSMsgTypeRegister` | `register` | Agent 首帧 | `common/websocket/agent.go:41` |
| 事件类型集合 | `liveStatus`/`planUpdate`/`newPlanStep`/`statusUpdate`/`toolUsed`/`resultUpdate`/`actionLog`/`error` | 与前端 SSE 同名 | `common/websocket/agent.go:46-53` |

`AgentRegisterContent` 要求 `agent_id` / `hostname` / `ip` / `version` 均 `required`，且 `ip` 必须通过 `validate:"required,ip"`（`common/websocket/agent.go:87-94`）；同 ID 重注册会先把旧连接 `isActive=false` 并 `Close()`（`:274-283`），新连接回 `register_ack`（`:301-308`）。Agent 侧读上限是 `1024*1024*5`（5MB，`common/agent/agent.go:140`），与服务端 512MB 不对称；Agent ping 处理回 pong 的控制帧 deadline 为 60s（`:144-147`），pong 处理把读截止设为 60s（`:150-154`），短于服务端 `pongWait` 120s。

执行端启动链：`cmd/agent/main.go:30-76` 读 `-server` 或 `AIG_SERVER`（`:32-39`），拼 `ws://<server>/api/v1/agents/ws`（`:45`），构造 `AgentInfo{ID:"test_id", HostName:"test_hostname", IP:"127.0.0.1", Version:"0.1"}`（`:46-55`），随后注册 **5 个** `TaskInterface`：`AIInfraScanAgent`、`McpTask`、`ModelRedteamReport`、`AgentTask`、`SkillTask`（`cmd/agent/main.go:56-68`），最后 `Start()` → `Stop()`（`:71`、`:75`）。`RegisterTaskFunc` 同时把 `GetName()` 追加到 `info.Capabilities`（`common/agent/agent.go:90-95`）。

`Start()` 先 `connect()` 再起 `handleSend` 协程、同步跑 `handleReceive`（`common/agent/agent.go:98-106`）。`processMessage` 的分支为 `register_ack`（空处理）、`task_assign`、`terminate`（`common/agent/agent.go:239-330`）。收到 `task_assign` 后创建 `TaskContext{Status: TaskStatusPending}`（`:253-260`），按 `taskType == taskFunc.GetName()` 精确匹配执行器（`:261-262`），命中即置 `running` 并 `go taskFunc.Execute(taskCtx, task, callbacks)`（`:264`、`:297-313`）。`Task.Timeout` 虽被读取，但 `context.WithTimeout` 那行被注释（`common/agent/agent.go:249-251`），所以服务端下发的 `Timeout: 3600` 在当前代码里**不产生实际超时**。

任务类型字面量固定为 `Test-Demo` / `AI-Infra-Scan` / `Mcp-Scan` / `Model-Redteam-Report` / `Model-Jailbreak` / `Agent-Scan` / `Skill-Scan`（`common/agent/types.go:74-82`），对外 REST 的小写下划线别名映射见 [API 参考](../contracts/api-reference.md)。

## 5. 终态事件忽略、事件落库与回调上行

`shouldIgnoreAgentEvent`（`common/websocket/task_manager.go:701-712`）是终态守门员：会话查不到 → `true`；状态非终态 → `false`；状态终态 → `true`。它在 `HandleAgentEvent` 入口被调用（`common/websocket/task_manager.go:426-429`），命中即整条丢弃，因此 terminate 之后迟到的 `resultUpdate` 不会把状态改回 `done`。

`handleEvent`（`common/websocket/task_manager.go:539-569`）是唯一的落库+推流出口，顺序为：生成事件 ID（`:543`）→ 反射读取 `Timestamp`，失败回退 `time.Now().UnixMilli()`（`:572-589`）→ `taskStore.StoreEvent` 失败即 return（`:549-553`）→ `sseManager.SendEvent`（`:556`），其中「连接不存在」降级为 Debug（`:559-563`）。事件类型到副作用的映射：

| 事件类型 | 服务端副作用 | 源码锚点 |
|---|---|---|
| `liveStatus` / `planUpdate` / `newPlanStep` / `statusUpdate` / `toolUsed` / `actionLog` | 仅结构化日志，不改 `Session.Status` | `common/websocket/task_manager.go:436-471` |
| `error` | `UpdateSessionStatus(sessionId, TaskStatusError)` | `common/websocket/task_manager.go:472-477` |
| `resultUpdate` | `UpdateSessionStatus(sessionId, TaskStatusDone)` + `go cleanupTask` | `common/websocket/task_manager.go:478-494` |

Agent 侧七个回调与上行方法的绑定见 `common/agent/agent.go:266-296`：`ResultCallback` → `SendTaskResult`、`ToolUseLogCallback` → `SendsToolUsedLog`、`ToolUsedCallback` → `SendToolUsed`、`NewPlanStepCallback` → `SendNewPlanStep`、`StepStatusUpdateCallback` → `SendStepStatusUpdate`、`PlanUpdateCallback` → `SendPlanUpdate`、`ErrorCallback` → `SendError`。`SendTaskResult`（`common/agent/agent.go:335-365`）先把结果包成 `Event{Type:"resultUpdate", Result: map}`（`:340-345`），再套 `ResultUpdate{Type:"event", SessionId, Event}`（`:348-354`），外层 `RequestData{Type: AgentMsgTypeResultUpdate}` 进入 `sendChan`（`:357-363`）；服务端 `handleAgentEvent` 解出 `TaskEventMessage` 后用其 `SessionID` 与 `Event` 继续转发（`common/websocket/agent.go:485-508`）。

终止链路是双向的：`TerminateTask` 校验创建者（`common/websocket/task_manager.go:603-606`）、终态短路（`:608-611`）、`notifyAgentToTerminate` 发 `terminate` 载荷 `{"session_id":..., "reason":"用户主动终止"}`（`:639-672`）、`sendTerminationEvent` 推 `statusUpdate` 且 `AgentStatus:"terminated"`（`:674-690`）、落 `TaskStatusTerminated`（`:623`）并异步清理（`:634`）。Agent 收到 `ServerMsgTypeTerminate` 后解析 `TerminateTaskRequest{SessionID, Reason}` 并 `cancelTask`（`common/agent/agent.go:317-327`、`:380-394`）；`cancelTask` 命中后调用 `context.CancelFunc`，由 `RunCmdWithContext` 的进程组清理保证子进程不残留，详见 [存储/缓存/传输底座](data-and-adapter.md)。

## 共变耦合与修改清单（Co-Change Playbook）

| 变更动作 | 必须同改的协同点 | 依据 |
|---|---|---|
| 新增任务状态字面量 | `isTerminalTaskStatus`、`shouldIgnoreAgentEvent`、`UpdateSessionStatus` 的 `completed_at` 分支、前端进度渲染 | `common/websocket/task_manager.go:692-712`、`pkg/database/task.go:192-196` |
| 改 SSE 等待窗或轮询间隔 | 前端必须先建连的时序约定、超时错误文案、100 秒与心跳 10 秒的倍数关系 | `common/websocket/task_manager.go:123-137`、`common/websocket/sse_manager.go:107` |
| 改 `TaskContent` 字段 | Agent `TaskRequest`、REST `TaskCreateRequest`、`SubmitTask` 的类型别名映射三处同步 | `common/websocket/task.go:153-161`、`common/agent/types.go:124-133`、`common/websocket/api.go:299-650` |
| 改 `enhancedParams` 键名 | 所有执行器读取 `params.model` / `eval_model` / `agent_data` 的代码；`ModelParams` JSON 标签 | `common/websocket/task_manager.go:293-380`、`pkg/database/model.go:28-36` |
| 新增/删除 `RegisterTaskFunc` | `TaskType*` 常量集合、对外别名映射、前端任务类型下拉、Agent 能力上报 | `cmd/agent/main.go:64-68`、`common/agent/types.go:74-82` |
| 改心跳常量 | 服务端 `pongWait`/`pingPeriod`/`writeWait` 与 Agent 侧 60s 读截止需成对调整，否则误判掉线 | `common/websocket/agent.go:37-40`、`common/agent/agent.go:140-154` |
| 启用 `Task.Timeout` | 解除 `context.WithTimeout` 注释后需复核 3600 秒与扫描子进程、SSE 等待窗的关系 | `common/agent/agent.go:249-251`、`common/websocket/task_manager.go:391` |
