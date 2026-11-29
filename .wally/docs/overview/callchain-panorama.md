---
kind: panorama
scope: callchain-panorama
status: draft
origin: generated
source_paths: [common/websocket/api.go, common/websocket/task_manager.go, common/websocket/agent.go, common/agent/agent.go, common/agent/parse_cmdline.go, common/agent/tasks.go, common/runner/runner.go, common/utils/api.go]
symbols: [SubmitTask, AddTaskApi, dispatchTask, processMessage, ParseStdoutLine, SendTaskResult, RunEnumeration, DownloadFile]
upstream: [INDEX.md]
downstream: [integrations/topology-and-mapping.md, contracts/error-codes.md]
---

# 主干调用链全景

全仓存在四条主干链：同步 API 建链（`CC-01`）、异步 Agent 执行与事件回流链（`CC-02`）、CLI 直扫链（`CC-03`）、Agent 回连 webserver 的旁路链（`CC-04`）。静态搜索在 WebSocket 异步分发、`exec.CommandContext` 子进程与 Python stdout 动态事件处会断链，本页用符号级条件调用树与桥接表显式连接投递点与消费入口。

## 1. 主干链路索引

| 链路 ID | 链路名称 | 模式 | 起点符号（`路径:行号`） | 终点落点（存储 / 下游 / 产物） | 对应业务页 |
|---|---|---|---|---|---|
| `CC-01` | 第三方建任务与 Agent 派发 | 同步 HTTP | `SubmitTask` (`common/websocket/api.go:299`) | `task_assign` WS 帧 / `sessions` 表 | [`business/index.md`](../business/index.md) |
| `CC-02` | Agent 执行与 SSE 事件回流 | 异步 WS + 子进程 | `Agent.processMessage` (`common/agent/agent.go:232`) | `task_messages` 表 + SSE 帧 | [`integrations/topology-and-mapping.md`](../integrations/topology-and-mapping.md) |
| `CC-03` | CLI 直扫 | 同步命令行 | `scanCmd.Run` (`cmd/cli/cmd/scan.go:54`) | 控制台 / JSON 结果文件 | [`architecture/ui-and-cli.md`](../architecture/ui-and-cli.md) |
| `CC-04` | Agent 回连文件与知识库 | 出站 HTTP | `DownloadFile` (`common/utils/api.go:69`) | 本地临时文件 / 评测集 JSON | [`integrations/downstream/task-server.md`](../integrations/downstream/task-server.md) |

`CC-02` 的主体实现位于 `common/agent/tasks.go:103` 的 `AIInfraScanAgent.Execute` 与四个 Python 封装任务（`common/agent/mcp_task.go:45`、`common/agent/prompt_tasks.go:66`、`common/agent/agent_task.go:57`、`common/agent/skill_task.go:46`）；所有分支共享同一套 stdout 事件回流骨架。

## 2. 符号级条件调用树（Hop-by-Hop Symbolic Traces）

### `CC-01`：第三方建任务与派发

```text
POST /api/v1/app/taskapi/tasks -> common/websocket/server.go:285 -> api.go:299 SubmitTask(req)
  ├─ [bind] api.go:304 ShouldBindJSON -> fail: HTTP 200 {status:1, message:"invalid parameters: ..."}
  ├─ [type switch] api.go:322-650
  │    ├─ mcp_scan: api.go:323-387 -> params{model{...}, headers}
  │    ├─ ai_infra_scan: api.go:388-447 -> params{headers, timeout, model} + Content=join(target,"\n")
  │    ├─ model_redteam_report: api.go:448-474 -> params{model[],eval_model,dataset,techniques}
  │    ├─ agent_scan: api.go:475-574 -> skills 白名单校验(:487-496) + agent_data YAML(:499-521)
  │    └─ skill_scan: api.go:575-642 -> params{model} + attachments
  ├─ [default model] api.go:169 resolveDefaultTaskAPIModel -> 空则 fail: "model.token is required when no default model is configured"
  ├─ [persist+dispatch] api.go:651 tm.AddTaskApi(&taskReq)
  │    ├─ task_manager.go:159-163 GetSession 去重 -> fail: "任务已存在"
  │    ├─ task_manager.go:165-182 CreateSession(todo, assigned_agent="")
  │    ├─ task_manager.go:185-188 GetAvailableAgents -> 空则 fail: "没有可用的Agent"
  │    ├─ task_manager.go:191-192 round-robin idx = atomic.AddUint64(&dispatchCounter,1)-1
  │    └─ task_manager.go:201-219 WSMessage{Type:"task_assign", Content:TaskContent{Timeout:3600}} -> WriteJSON
  └─ [return] api.go:661-667 HTTP 200 {status:0, data:{session_id}}
```

### `CC-02`：Agent 执行与事件回流

```text
WS register -> common/websocket/agent.go:165 HandleAgentWebSocket -> :257 handleRegister -> AgentManager 登记
  └─ task_assign 帧 -> common/agent/agent.go:232 processMessage
       ├─ [:248-260] 解析 TaskRequest -> 按 TaskType 调 5 个 TaskInterface.Execute
       ├─ Execute 内 callbacks.PlanUpdateCallback -> agent.go:565 SendPlanUpdate -> WS {type:"planUpdate"}
       ├─ Execute 内 utils.RunCmdWithContext(uvBin, argv) -> Python stdout 每行
       │    └─ common/agent/parse_cmdline.go:86 ParseStdoutLine
       │         ├─ newPlanStep(:102) -> NewPlanStepCallback + 前置标记 done
       │         ├─ statusUpdate(:125) -> running/completed -> StatusId 生成/复用
       │         ├─ toolUsed(:141) -> CreateTool(tool_id,tool_id,...) -> ToolUsedCallback
       │         ├─ actionLog(:149) -> ToolUseLogCallback
       │         ├─ resultUpdate(:156) -> upload=true 时遍历 content[i].attachment 上传换 URL(:178-190) -> ResultCallback
       │         └─ error(:205) -> ErrorCallback
       ├─ agent.go:335 SendTaskResult -> WS {type:"resultUpdate"}
       └─ server.go:279 agentManager.HandleAgentWebSocket -> agent.go:477 handleAgentEvent
            └─ task_manager.go:423 HandleAgentEvent
                 ├─ :426 shouldIgnoreAgentEvent(终态?) -> 是真则丢弃
                 ├─ :539 handleEvent -> StoreEvent(:549) -> sseManager.SendEvent(:556)
                 └─ :472 error 分支 -> UpdateSessionStatus(error)；:478 resultUpdate -> done + cleanupTask(:493)
```

### `CC-03`：CLI 直扫

```text
cmd/cli/main.go:25 main -> cmd/cli/cmd/root.go:37 Execute -> scanCmd.Run(scan.go:54)
  ├─ [flags] scan.go:98-114 解析 -t/-f/-o/--fps/--vul/--timeout/--limit ...
  ├─ [early exit] scan.go:82-88 --check-vul / --list-vul 直接返回
  └─ runner.New(scanOptions) (common/runner/runner.go:70)
       ├─ runner.go:102 initFingerprints() -> LoadRemoteFingerPrints 或本地 YAML
       ├─ runner.go:702 initVulnerabilityDB() -> AdvisoryEngine.LoadFromDirectory
       ├─ runner.go:419 RunEnumeration -> sizedwaitgroup 并发
       │    └─ preload.RunFpReqs(:76) -> HTTPX.Get/POST -> Rule.Eval -> VersionVul 匹配
       └─ runner.go:603 reportScanScore -> CalcSecScore(:761) -> handleOutput(:482)
```

### `CC-04`：Agent 回连文件与知识库

```text
Execute 需附件 -> common/utils/api.go:69 DownloadFile(server, sessionId, uri, path)
  ├─ POST http://<server>/api/v1/app/tasks/<sessionId>/downloadFile (body: {fileUrl}) + X-APIKey: zhuque
  └─ server.go:234 HandleDownloadFile -> task_manager.go:1479 DownloadFile -> 本地路径
Execute 需评测集 -> api.go:199 GetEvaluationsDetail -> GET /api/v1/knowledge/evaluations/<name> -> 只取 msg.data
报告附件回传 -> parse_cmdline.go:183 utils.UploadFile -> POST /api/v1/app/tasks/uploadFile -> data.fileUrl 回填 resultUpdate
```

## 3. 跨线程 / 队列 / 子进程 / 协议桥接表（Static-Jump Bridges）

| 投递方符号（`路径:行号`） | 桥接机制 | 实际接收执行入口（`路径:行号`） | 载荷结构 |
|---|---|---|---|
| `SubmitTask` (`common/websocket/api.go:651`) | 函数调用 `AddTaskApi` | `TaskManager.AddTaskApi` (`common/websocket/task_manager.go:158`) | `*TaskCreateRequest` |
| `dispatchTask` (`common/websocket/task_manager.go:412`) | WebSocket `WriteJSON` | `Agent.processMessage` (`common/agent/agent.go:232`) | `WSMessage{type:"task_assign", content:TaskContent}` |
| 5 个 `Execute` 的 `RunCmdWithContext` (`common/utils/utils.go:480`) | `exec.CommandContext` 子进程 + stdout 行回调 | Python `main.py`/`cli_run.py` 的 `--aig-mode` 分支（如 `mcp-scan/mcp_scan/main.py:167`） | argv 字符串数组 |
| Python `aig_logger._log` (`mcp-scan/mcp_scan/utils/aig_logger.py:96`) | stdout JSON 行 | `ParseStdoutLine` (`common/agent/parse_cmdline.go:86`) | `CmdContent{type,content}` |
| `SendTaskResult` (`common/agent/agent.go:335`) | WebSocket `resultUpdate` | `HandleAgentEvent` (`common/websocket/task_manager.go:423`) | 事件体 JSON |
| `handleEvent` (`common/websocket/task_manager.go:556`) | SSE `SendEvent` | 前端 `EventSource('/api/v1/app/tasks/sse/:sessionId')` | `text/event-stream` 帧 |
| `HandleTriggerDataUpdate` (`common/websocket/update_api.go:154`) | `exec.Command("git", cloneArgs...)` 子进程 | `runDataUpdate` (`common/websocket/update_api.go:197`) | 固定 argv + 白名单目录复制 |

## 4. 链路变更同步清单

改动任一主干链时，按下列顺序同步，避免静态调用图断链：

1. 修改入向 DTO 或路由：先更新 [`contracts/api-reference.md`](../contracts/api-reference.md) 与对应 `contracts/api/*.md`，再回看 `CC-01` 的 type switch 与 `params` 组装行号。
2. 修改 `task_assign` 载荷或 Agent 事件类型：同步 `common/agent/types.go` 与 `common/websocket/task.go` 两侧结构，并刷新 [`architecture/agent-worker.md`](../architecture/agent-worker.md) 与 [`integrations/topology-and-mapping.md`](../integrations/topology-and-mapping.md)。
3. 修改 Python stdout 事件键：同步三个扫描器的 `aig_logger` schema、`common/agent/parse_cmdline.go` 的 `Cmd*` 结构与 [`integrations/downstream/python-scanners.md`](../integrations/downstream/python-scanners.md) 的解包表。
4. 修改桥接机制（WS 心跳、`exec.CommandContext`、SSE 帧、git 子进程）：同步本页第 3 节桥接表与 [`operations/runbook-and-observability.md`](../operations/runbook-and-observability.md) 的决策树。
