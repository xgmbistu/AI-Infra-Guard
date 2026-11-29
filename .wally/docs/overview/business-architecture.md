---
kind: panorama
scope: business-architecture
status: draft
origin: generated
source_paths: [common/websocket/api.go, common/websocket/task_manager.go, common/agent/types.go, common/runner/runner.go, common/fingerprints/parser/synax.go, pkg/database/task.go]
symbols: [SubmitTask, dispatchTask, TaskTypeAIInfraScan, CalcSecScore, Rule.Eval, Session]
upstream: [INDEX.md]
downstream: [business/index.md, business/domain-models/index.md]
---

# 业务架构全景

A.I.G 面向三类触发角色：浏览器用户（Web SPA）、第三方调用方（`taskapi` 与 CLI）以及注册进来的 Agent 执行节点；五个业务域共用同一条「提交任务 → 选 Agent → 子进程扫描 → 事件回流」闭环，差异集中在 5 个 `TaskInterface.Execute` 的 argv 拼装与产物上。所有扫描结果最终以 `TaskMessage` 事件与 `Session.Status` 两种形态落在同一 SQLite 库。

## 1. 角色触发源与业务域拓扑

```mermaid
graph LR
    subgraph triggers ["触发源"]
        User["浏览器用户 / SPA"]
        Third["第三方 API / taskapi"]
        Admin["知识库维护 / knowledge"]
    end
    subgraph domains ["业务能力域"]
        Infra["基础设施指纹与 CVE / WF-01"]
        Mcp["MCP 服务审计 / WF-02"]
        Jail["模型越狱评测 / WF-03"]
        AgentSec["Agent 工作流测试 / WF-04"]
        Skill["Skill 代码审计 / WF-05"]
    end
    subgraph comps ["支撑组件与底座"]
        TM["TaskManager 编排"]
        Engine["指纹/CVE/MCP 引擎"]
        DB["SQLite Session+Event"]
    end
    User --> Infra
    User --> Mcp
    User --> Jail
    User --> AgentSec
    User --> Skill
    Third --> Infra
    Admin --> Engine
    Infra --> TM
    Mcp --> TM
    Jail --> TM
    AgentSec --> TM
    Skill --> TM
    TM --> Engine
    TM --> DB
```

## 2. 业务域边界与能力矩阵

| 业务域标识 | 业务域名称 | 核心业务职责 | 核心状态实体 | 归属代码模块 | 核心准入/配额约束 | 关联业务清单 |
|---|---|---|---|---|---|---|
| `DOM-01` | AI 基础设施扫描 | 探测目标 AI 组件指纹并匹配 CVE，输出安全评分 | `Session`、`VersionVul` | `common/agent/tasks.go:103`、`common/runner/runner.go:419` | `target` 非空；`timeout` 默认 30s；限速 200 req/s（`common/agent/tasks.go:127,371`） | [`WF-01`](../business/ai-infra-scan.md) |
| `DOM-02` | MCP 服务安全审计 | 对源码目录或远端 MCP 服务做代码审计/恶意行为检测 | `SubTask[]`、`Issue` | `common/agent/mcp_task.go:45`、`internal/mcp/scanner.go:72` | 模型三元组非空或存在默认模型；附件白名单 `.zip/.tar.gz/.tgz/.whl` | [`WF-02`](../business/mcp-scan.md) |
| `DOM-03` | 模型越狱评测 | 调度攻击策略与评测模型，生成越狱报告 | `PromptContent` | `common/agent/prompt_tasks.go:66` | `prompt` 与 `data` 不可同时为空或同时存在；`num_prompts=0 → -1` | [`WF-03`](../business/model-redteam.md) |
| `DOM-04` | Agent 工作流安全测试 | 通过 provider YAML 驱动 Dify/Coze 等 Agent 的多技能检测 | `AgentScanSkills`、`SubTask[]` | `common/agent/agent_task.go:57` | `agent_data`/`eval_model` 必填；`skills` 必须在 11 项白名单内 | [`WF-04`](../business/agent-scan.md) |
| `DOM-05` | Skill 代码审计 | 审计 Agent Skill 目录/仓库的供应链与代码执行风险 | `SubTask[]` | `common/agent/skill_task.go:46` | 仅 code 模式（URL 分支不可达，见 [`pitfalls`](../operations/pitfalls-and-adr.md)） | [`WF-05`](../business/skill-scan.md) |
| `DOM-06` | 知识库与模型配置 | 维护指纹、CVE、评测集、MCP 插件、Prompt 集合、Agent 配置、模型槽位 | `FingerPrint`、`VersionVul`、`Model` | `common/websocket/knowledge_api.go:88`、`common/websocket/knowledge2_api.go:38`、`common/websocket/model_api.go:116` | 名称校验 `isValidName`/`safeJoinPath`；模型 token 掩码返回 | [`knowledge API`](../contracts/api/knowledge-and-models.md) |

任务类型字面量固定集合定义在 `common/agent/types.go:74-82`，是五种 `TaskInterface.Execute` 分发的唯一依据；第三方 API 的小写别名到这些字面量的映射见 `common/websocket/api.go:322-650`。

## 3. 全量业务流程主索引（`WF-*`）

| 流程 ID | 流程名称 | 触发入口（路由 + `路径:行号`） | 串联组件与下游（按执行序） | 关键状态迁移 | 流程专页 |
|---|---|---|---|---|---|
| `WF-01` | AI 基础设施扫描 | `POST /api/v1/app/taskapi/tasks` (`common/websocket/server.go:285`, `common/websocket/api.go:388`) | `SubmitTask → AddTaskApi → dispatchTask → AIInfraScanAgent.Execute → runner.RunEnumeration → 指纹 DSL → AdvisoryEngine.GetAdvisories → CalcSecScore → SSE` | `todo → doing → done` | [`ai-infra-scan.md`](../business/ai-infra-scan.md) |
| `WF-02` | MCP 服务安全审计 | 同上 `common/websocket/api.go:323`（`mcp_scan`） | `SubmitTask → McpTask.Execute → 下载/解压/GitClone → uv run mcp-scan → ParseStdoutLine → SSE` | `todo → doing → done/error` | [`mcp-scan.md`](../business/mcp-scan.md) |
| `WF-03` | 模型越狱评测 | 同上 `common/websocket/api.go:448`（`model_redteam_report`） | `SubmitTask → ModelRedteamReport.Execute → uv run AIG-PromptSecurity/cli_run.py → 报告附件 UploadFile → SSE` | `todo → doing → done/error` | [`model-redteam.md`](../business/model-redteam.md) |
| `WF-04` | Agent 工作流测试 | 同上 `common/websocket/api.go:475`（`agent_scan`） | `SubmitTask → dispatchTask 读 agent_data → AgentTask.Execute → uv run agent-scan/main.py → SSE` | `todo → doing → done/error` | [`agent-scan.md`](../business/agent-scan.md) |
| `WF-05` | Skill 代码审计 | 同上 `common/websocket/api.go:575`（`skill_scan`） | `SubmitTask → SkillTask.Execute → 下载/解压/GitClone → uv run skill-scan/main.py → SSE` | `todo → doing → done/error` | [`skill-scan.md`](../business/skill-scan.md) |

完整接口清单与字段字典见 [`contracts/api-reference.md`](../contracts/api-reference.md)，五条链路的符号级调用树见 [`overview/callchain-panorama.md`](callchain-panorama.md)。

## 4. 全局业务不变量（不可破坏的业务红线）

1. **任务唯一性与归属不变量**：同一 `session_id` 不得重复入库——`AddTask`/`AddTaskApi` 先查 `GetSession`，命中即返回「任务已存在」（`common/websocket/task_manager.go:92-97`、`:159-163`）；任务列表按 `username` 过滤（`pkg/database/task.go:373-391`）。
2. **SSE 连接先行不变量**：Web 路径必须先建立 SSE 连接才下发任务，100 秒内未连接则清理预存任务并报错（`common/websocket/task_manager.go:122-137`）；第三方 `taskapi` 路径跳过此约束（`AddTaskApi` 直接下发，`:184-219`）。
3. **终态事件短路不变量**：`done`/`error`/`terminated` 为终态（`common/websocket/task_manager.go:692-699`），`shouldIgnoreAgentEvent` 对终态任务的后续事件直接丢弃（`:701-713`），防止迟到的 Agent 事件把已完成任务改回 `doing`。
4. **模型与凭据安全不变量**：模型 ID 只在服务端解析为 `ModelParams` 后下发（`common/websocket/task_manager.go:288-380`）；列表接口对 token 脱敏（`common/websocket/model_api.go:87-108`）；GORM 日志关闭参数插值避免 token 落盘（`pkg/database/config.go:37-48`）。
5. **安全评分不变量**：`CalcSecScore` 以高危 `-70`、中危 `-30`、低危 `-10` 扣分且下限 `0`，无漏洞为 `100`（`common/runner/runner.go:761-787`）；DSL 求值只消费 `body/header/icon/hash` 四个输入（`common/fingerprints/parser/synax.go:220-292`）。
