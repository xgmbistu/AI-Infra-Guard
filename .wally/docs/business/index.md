---
kind: workflow
scope: business-index
status: draft
origin: generated
source_paths: [common/websocket/server.go, common/websocket/api.go, common/websocket/task.go, common/websocket/task_manager.go, common/agent/types.go, common/agent/agent.go, common/agent/tasks.go, common/agent/mcp_task.go, common/agent/prompt_tasks.go, common/agent/agent_task.go, common/agent/skill_task.go, common/agent/parse_cmdline.go, pkg/database/task.go]
symbols: [SubmitTask, TaskCreateRequest, AddTaskApi, dispatchTask, HandleAgentEvent, handleEvent, processMessage, AIInfraScanAgent.Execute, McpTask.Execute, ModelRedteamReport.Execute, AgentTask.Execute, SkillTask.Execute, ParseStdoutLine]
upstream: [overview/glossary.md, overview/system-architecture.md, architecture/webserver-api.md]
downstream: [business/ai-infra-scan.md, business/mcp-scan.md, business/model-redteam.md, business/agent-scan.md, business/skill-scan.md, business/domain-models/index.md, integrations/topology-and-mapping.md]
---

# 业务流程总览：五类扫描任务的入口、编排与归口

本页是 `.wally/docs/business/` 的唯一入口，只登记业务流边界与专页索引。术语字典见 [`../overview/glossary.md`](../overview/glossary.md)，字段映射见 [`../integrations/topology-and-mapping.md`](../integrations/topology-and-mapping.md)，子进程 stdout 契约见 [`../integrations/downstream/python-scanners.md`](../integrations/downstream/python-scanners.md)，接口层见 [`../architecture/webserver-api.md`](../architecture/webserver-api.md)。

## 1. 统一主链与符号级条件调用树

五类任务共用一条「HTTP 入向 → 服务端编排 → WS 下发 → Agent 执行 → stdout 解包 → WS/SSE 落库」主链，差异只在 params 组装与 `Execute` 封装。

```mermaid
graph LR
  A["POST /api/v1/app/taskapi/tasks"] --> B["SubmitTask 五种 type 分支"]
  B --> C["AddTaskApi 预存 Session"]
  C --> D["dispatchTask 轮询选 Agent"]
  D --> E["WS task_assign 下发"]
  E --> F["processMessage 按 GetName 选执行器"]
  F --> G["五个 Execute 各自执行"]
  G --> H["ParseStdoutLine 逐行解包"]
  H --> I["HandleAgentEvent 落库与 SSE"]
```

符号调用树（电报体）：

- 路由挂载：`common/websocket/server.go:285` 注册 `/api/v1/app/taskapi/tasks`，处理函数 `SubmitTask` 见 `common/websocket/api.go:299`。
- 入向分发：`common/websocket/api.go:322-650` 按 `content.Type` 的五种小写别名 `mcp_scan`/`ai_infra_scan`/`model_redteam_report`/`agent_scan`/`skill_scan` 组装 `TaskCreateRequest`（`common/websocket/task.go:39`）；`default` 分支返回 `unsupported task type`（`common/websocket/api.go:643-649`）。
- 编排落库：`common/websocket/task_manager.go:158` `AddTaskApi` → `common/websocket/task_manager.go:257` `dispatchTask`；状态常量 `todo/doing/done/error/terminated` 见 `common/websocket/task_manager.go:51-55`。
- 下发：`common/websocket/task_manager.go:383-394` 构造 `WSMessage`，`common/websocket/task_manager.go:412` `WriteJSON`；`Timeout` 固定 `3600`（`common/websocket/task_manager.go:209`、`common/websocket/task_manager.go:391`）。
- 执行分发：`common/agent/agent.go:232` `processMessage` 按 `task.TaskType` 匹配 `taskFunc.GetName()`（`common/agent/agent.go:262`）；任务类型字面量见 `common/agent/types.go:74-82`。
- 五个执行器：`common/agent/tasks.go:103`、`common/agent/mcp_task.go:45`、`common/agent/prompt_tasks.go:66`、`common/agent/agent_task.go:57`、`common/agent/skill_task.go:46`。
- 出站：`common/agent/parse_cmdline.go:86` `ParseStdoutLine` → `common/websocket/task_manager.go:423` `HandleAgentEvent` → `common/websocket/task_manager.go:539` `handleEvent`（`StoreEvent` 落库后 `SendEvent` 推 SSE）。

## 2. WF-01..WF-05 全量业务流总表

| 流程 | type 别名 → 任务类型 | 触发入口（`path:line`） | 串联模块与下游链 | 核心状态 | 专页 |
|---|---|---|---|---|---|
| WF-01 AI-Infra-Scan | `ai_infra_scan` → `TaskTypeAIInfraScan` | `common/websocket/api.go:388`、`common/websocket/server.go:285` | `common/agent/tasks.go:103` → `prepareTargets` → `scanPortsAndPrepareTargets` → `executeScan` → `runner.New`/`RunEnumeration` → 指纹 DSL → `AdvisoryEngine.GetAdvisories` → `CalcSecScore`（纯 Go，无 Python 子进程） | `todo→doing→done`；结果 `total/score/results` | [ai-infra-scan.md](ai-infra-scan.md) |
| WF-02 Mcp-Scan | `mcp_scan` → `TaskTypeMcpScan` | `common/websocket/api.go:323` | `common/agent/mcp_task.go:45` → 下载解压或 `GitClone` → `argv --repo` 或 `--server_url` → `utils.RunCmdWithContext` → `ParseStdoutLine`（`upload=false`） | `code`/`url` 双 transport；`todo→doing→done` | [mcp-scan.md](mcp-scan.md) |
| WF-03 Model-Redteam-Report | `model_redteam_report` → `TaskTypeModelRedteamReport` | `common/websocket/api.go:448` | `common/agent/prompt_tasks.go:66` → `getDefaultEvalModel` → `cli_run.py` → `ParseStdoutLine`（`upload=true`，附件回传） | `todo→doing→done`；校验 prompt 与 data 互斥 | [model-redteam.md](model-redteam.md) |
| WF-04 Agent-Scan | `agent_scan` → `TaskTypeAgentScan` | `common/websocket/api.go:475` | `common/websocket/task_manager.go:363-379` `agent_id→agent_data` YAML → `common/agent/agent_task.go:57` 临时 YAML → `--agent_provider` → `main.py` → `ParseStdoutLine` | `todo→doing→done`；11 项 skills 白名单 | [agent-scan.md](agent-scan.md) |
| WF-05 Skill-Scan | `skill_scan` → `TaskTypeSkillScan` | `common/websocket/api.go:575` | `common/agent/skill_task.go:46` → 附件解压或 `GitClone` → `--repo` → `main.py` → `ParseStdoutLine` | 两分支均 `transport="code"`（存量死路径）；`todo→doing→done` | [skill-scan.md](skill-scan.md) |

落库实体 `database.Session` 定义于 `pkg/database/task.go:46`，字段字典与读写归属见 [`domain-models/index.md`](domain-models/index.md)。

## 3. 精确 if/else 规则与数值阈值表

| 判定点 | 条件（`path:line`） | 真分支 | 假分支 | 关键数值 |
|---|---|---|---|---|
| type 分发 | `content.Type` 五别名匹配（`common/websocket/api.go:322-650`） | 对应 `TaskCreateRequest` 组装 | `default` 返回 `status:1` + `unsupported task type`（`:643-649`） | 5 种别名 |
| 默认模型回退 | `model=="" or token==""`（`common/websocket/api.go:335`、`common/websocket/api.go:400`、`common/websocket/api.go:587`） | `resolveDefaultTaskAPIModel` 取用户首个模型（`common/websocket/api.go:169-189`） | 原样使用请求凭据 | 缺省 `api_user`（`common/websocket/api.go:166`） |
| Agent 选择 | `len(availableAgents)`（`common/websocket/task_manager.go:268-278`） | `atomic.AddUint64` 轮询取模 | 返回 `没有可用的Agent`（`:271`） | 计数器 `dispatchCounter`，下发 `Timeout=3600` |
| SSE 等待 | `HasConnection`（`common/websocket/task_manager.go:123-137`） | 跳出等待 | `cleanupFailedTask` 并报错 | `timeout=100 * time.Second`，轮询 `500 * time.Millisecond` |
| 终态过滤 | `isTerminalTaskStatus`（`common/websocket/task_manager.go:692-712`） | 忽略 Agent 事件 | 正常 `handleEvent` | 终态集合 `done/error/terminated` |
| resultUpdate | `eventType=="resultUpdate"`（`common/websocket/task_manager.go:478-494`） | 置 `done` 并异步 `cleanupTask` | error 事件置 `error`（`:472-477`） | 清理走 `go tm.cleanupTask` |

## 4. 状态机与幂等/并发/异常补偿

服务端 Session 状态机：`todo`（`AddTaskApi` 预存，`common/websocket/task_manager.go:174`）→ `doing`（`AddTask` 预存，`common/websocket/task_manager.go:108`）→ `done`（`resultUpdate`，`common/websocket/task_manager.go:486`）/ `error`（`common/websocket/task_manager.go:474`）/ `terminated`（`common/websocket/task_manager.go:623`）。Agent 侧步骤状态为 `running/completed/failed`（`common/agent/types.go:58-60`），子任务状态为 `todo/doing/done`（`common/agent/types.go:68-70`），两套状态不可混用。

| 维度 | 机制 | 实现位置 | 补偿行为 |
|---|---|---|---|
| 幂等 | `GetSession` 命中即拒 `任务已存在` | `common/websocket/task_manager.go:159-163`、`common/websocket/task_manager.go:93-97` | 不覆盖已有 Session |
| 并发选人 | `atomic.AddUint64(&dispatchCounter, 1) - 1` 取模 | `common/websocket/task_manager.go:277-278`、`common/websocket/task_manager.go:191-192` | 无锁轮询，均匀分配 |
| 连接失效 | `isActive` 复核，失败重置 `assigned_agent` | `common/websocket/task_manager.go:398-408` | 返回错误，由上层清理 |
| 预存失败 | SSE 超时或分发失败 | `common/websocket/task_manager.go:134`、`common/websocket/task_manager.go:148` | `cleanupFailedTask` 删内存 + 删库（`:231-246`） |
| 完成清理 | `resultUpdate`/`TerminateTask` | `common/websocket/task_manager.go:493`、`common/websocket/task_manager.go:634` | `cleanupTask` 删内存并关闭 SSE（`:1346-1358`） |

## 5. 业务域×接口×错误码×配置键交叉表

本表错误码仅取源码真实字面量：`status` 为 API 业务码（`0` 成功、`1` 失败，`common/websocket/api.go:661-666`），HTTP 码取 Gin 常量，Session 状态取 `common/websocket/task_manager.go:51-55`。

| 业务域 | 接口/入口 | 源码可见失败码 | 会话/步骤状态 | 相关配置键 |
|---|---|---|---|---|
| 任务提交通用 | `POST /taskapi/tasks`（`common/websocket/api.go:299`） | `status:1` + `invalid parameters`；`unsupported task type`（`:644-648`） | `todo`/`doing` | `DB_PATH`、`FILE_UPLOAD_DIR` |
| AI 基础设施扫描 | `ai_infra_scan`（`common/websocket/api.go:388`） | `status:1` + `failed to resolve default model`（`:403-408`） | `doing`→`done`/`error` | 模型回退用户首个模型；`AIG_SERVER` |
| MCP 扫描 | `mcp_scan`（`common/websocket/api.go:323`） | `status:1` + `model.token is required`（`:346-352`） | `todo`→`done` | `AIG_MCP_SCAN_DIR`、`AIG_UV_BIN` |
| 模型红队评测 | `model_redteam_report`（`common/websocket/api.go:448`） | `prompt 和 data 不能同时使用`/`不能同时为空`（`common/agent/prompt_tasks.go:122-128`） | `todo`→`done` | `eval_base_url`、`eval_api_key`、`eval_model`（`common/agent/prompt_tasks.go:48-50`） |
| Agent 扫描 | `agent_scan`（`common/websocket/api.go:475`） | `unknown skill`（`:489-494`）、`agent_id or agent_config must be provided`（`:515-521`） | `todo`→`done` | `AIG_AGENT_SCAN_DIR`、`AIG_UV_BIN` |
| Skill 扫描 | `skill_scan`（`common/websocket/api.go:575`） | `status:1` + `failed to resolve default model`（`:590-595`） | `todo`→`done` | `AIG_SKILL_SCAN_DIR`、`AIG_UV_BIN` |
| SSE 连接 | `GET /taskapi/sse/:sessionId`（`common/websocket/task.go:213`） | HTTP `400` 无效 sessionId（`:226-233`）、HTTP `404` 任务不存在（`:236-244`）、HTTP `500` 建连失败（`:250-258`） | 依赖 Session 存在 | 无 |
| 任务详情/分享 | `common/websocket/task.go:912`、`common/websocket/task.go:845` | HTTP `403` 无权限访问（`:888-895`） | 不改状态 | 无 |

远端知识库请求统一带请求头 `X-APIKey`（取值见 `common/utils/api.go:237-260` 源码常量，此处不回显）；环境变量前缀 `AIG_*` 为本仓自有，`eval_*` 沿用历史约定。配置全集由契约页维护。

## 6. SOP 专用外部页边界

以下目录为 SOP 与运维专用外部页，仅作外部引用，**不属于 codewiki 管理页**，不参与本目录的互链校验与共变清单：`.wally/docs/apis/`、`.wally/docs/devops/`、`.wally/docs/integration_test/`、`.wally/docs/sqls/`、`.wally/docs/unittest/`。本页及五个流程专页只链接 codewiki 管理页（overview、architecture、integrations、business 四类）。

## 7. 共变耦合与修改清单（Co-Change Playbook）

- 改入向五别名或 `TaskCreateRequest`（`common/websocket/task.go:39-49`）→ 同步 `common/websocket/api.go:322-650` 五个组装点与五个 `Execute` 的局部 struct tag。
- 改 Session 状态常量（`common/websocket/task_manager.go:51-55`）→ 同步 `HandleAgentEvent`（`common/websocket/task_manager.go:472-494`）、`isTerminalTaskStatus`（`:692-699`）与前端渲染。
- 改下发键替换（`common/websocket/task_manager.go:288-380`）→ 同步五个执行器 `json` tag，保持「增键不删键」语义。
- 改 stdout `type` 字面量（`common/agent/parse_cmdline.go:101-208`）→ 同步四份 Python `aig_logger.py` 与 SSE 事件类型；参见 [`../integrations/downstream/python-scanners.md`](../integrations/downstream/python-scanners.md)。
- 新增流程 → 同步本页第 2 节总表、第 5 节交叉表、[`../overview/glossary.md`](../overview/glossary.md) 术语字典与 [`../integrations/topology-and-mapping.md`](../integrations/topology-and-mapping.md) 字段映射。
