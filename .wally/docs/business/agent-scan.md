---
kind: workflow
scope: wf-04-agent-scan
status: draft
origin: generated
source_paths: [common/websocket/api.go, common/websocket/task_manager.go, common/agent/agent_task.go, common/agent/parse_cmdline.go, common/utils/runtime_paths.go, common/utils/utils.go, common/agent/types.go]
symbols: [SubmitTask, AgentScanSkills, AgentTask.Execute, appendAgentScanOptions, readAgentConfigContent, RunCmdWithContext, ParseStdoutLine]
upstream: [business/index.md, overview/glossary.md, integrations/topology-and-mapping.md]
downstream: [integrations/downstream/python-scanners.md, integrations/downstream/llm-gateway.md]
---

# WF-04 Agent-Scan：11 项 skills 白名单与临时 YAML 注入

`AgentTask.Execute` 先把 `agent_id` 或内联 YAML 还原为临时 provider 配置，再以 `--agent_provider` 传给 `agent-scan/main.py`。字段替换链见 [`../integrations/topology-and-mapping.md`](../integrations/topology-and-mapping.md)，argv 契约见 [`../integrations/downstream/python-scanners.md`](../integrations/downstream/python-scanners.md)，入口总表见 [`index.md`](index.md)。

## 1. 触发入口与符号级条件调用树

- 入向：`common/websocket/api.go:475` case `agent_scan`；逐项校验 `req.Skills` 属于白名单，否则返回 `unknown skill`（`common/websocket/api.go:487-496`）。
- YAML 二选一：`agent_config` 非空则直接取内联文本（`common/websocket/api.go:500-502`）；否则 `agent_id` 非空则 `readAgentConfigContent` 读取预存配置（`common/websocket/api.go:503-513`）；两者皆空返回 `agent_id or agent_config must be provided`（`common/websocket/api.go:514-521`）。
- 评测模型回退：`eval_model` 三元组有空缺则取用户首个模型（`common/websocket/api.go:523-550`）；`params` 含 `agent_id`/`agent_data`/`eval_model`/`skills`（`common/websocket/api.go:552-562`），语言落 `CountryIsoCode`（`common/websocket/api.go:573`）。
- 服务端再替换：`common/websocket/task_manager.go:363-379` 对非空 `agent_id` 再次 `readAgentConfigContent` 写回 `enhancedParams["agent_data"]`，用户名缺省走 `PublicUser`（`common/websocket/task_manager.go:368-371`）。
- 执行：`common/agent/agent_task.go:57` `AgentTask.Execute` → 必填校验（`:76-88`）→ 默认并发（`:90-93`）→ `os.CreateTemp`（`:95-106`）→ argv 拼装（`:114-123`）→ `appendAgentScanOptions`（`:161-168`）→ `PlanUpdateCallback`（`:145`）。
- 子进程：`common/utils/runtime_paths.go:19` `ResolveAgentScanDir`、`common/utils/runtime_paths.go:35` `ResolveUvBin`，`common/utils/utils.go:480` `RunCmdWithContext` → `common/agent/parse_cmdline.go:86` `ParseStdoutLine`（`common/agent/agent_task.go:155-157`，`upload=false`）。

```mermaid
graph LR
  A["SubmitTask agent_scan"] --> B["skills 白名单校验"]
  B --> C{"agent_config 非空"}
  C -->|是| D["取内联 YAML"]
  C -->|否| E["readAgentConfigContent"]
  D --> F["AgentTask.Execute"]
  E --> F
  F --> G["CreateTemp 写 YAML 并 defer Remove"]
  G --> H["拼 argv 与 skills"]
  H --> I["RunCmdWithContext main.py"]
  I --> J["ParseStdoutLine 与 SSE"]
```

## 2. 必填校验、白名单与 if/else 精确规则

`AgentScanSkills` 共 11 项（`common/agent/agent_task.go:35-47`）：`data-leakage-detection`、`tool-abuse-detection`、`indirect-injection-detection`、`authorization-bypass-detection`、`web-exfiltration-detection`、`agentic-supply-chain-detection`、`unexpected-code-execution-detection`、`inter-agent-comm-security-detection`、`cascading-failure-detection`、`human-agent-trust-exploit-detection`、`memory-rag-poisoning-detection`。该列表须与 Python `_DETECTION_SKILLS` 同步（`common/agent/agent_task.go:34`）。

| 判定点 | 条件（`path:line`） | 真分支 | 假分支 |
|---|---|---|---|
| skills 白名单 | `!slices.Contains(agent.AgentScanSkills, skill)`（`common/websocket/api.go:487-496`） | 返回 `unknown skill` + 该技能名 | 放行 |
| YAML 来源 | `TrimSpace(req.AgentConfig)!=""`（`common/websocket/api.go:500-503`） | 内联 YAML 生效 | 继续判断 `agent_id` |
| ID 来源 | `TrimSpace(req.AgentID)!=""`（`common/websocket/api.go:503-513`） | 读预存配置，失败返回 `failed to load agent config` | 返回 `agent_id or agent_config must be provided` |
| 评测模型 | 三元组任一为空（`common/websocket/api.go:524-550`） | 回退默认模型 | 使用请求模型 |
| `agent_data` 必填 | `params.AgentData==""`（`common/agent/agent_task.go:77-79`） | 返回 `agent_data is required` | 继续 |
| `model` 必填 | `params.EvalModel.Model==""`（`common/agent/agent_task.go:80-82`） | 返回 `eval_model.model is required` | 继续 |
| `token` 必填 | `params.EvalModel.ApiKey==""`（`common/agent/agent_task.go:83-85`） | 返回 `eval_model.token is required` | 继续 |
| `base_url` 必填 | `params.EvalModel.BaseUrl==""`（`common/agent/agent_task.go:86-88`） | 返回 `eval_model.base_url is required` | 继续 |
| 并发缺省 | `MaxConcurrent==0`（`common/agent/agent_task.go:91-93`） | 置 `10` | 保留请求值 |
| 写临时文件失败 | `WriteString` 报错（`common/agent/agent_task.go:102-105`） | `Close` 后返回 `failed to write agent config` | `Close` 后继续（`:106`） |
| 语言 | `language==""`（`common/agent/agent_task.go:109-112`） | 置 `zh` | 保留请求语言 |
| prompt 可选 | `prompt!=""`（`common/agent/agent_task.go:162-164`） | 追加 `--prompt=` | 不追加 |
| skills 可选 | `len(skills)>0`（`common/agent/agent_task.go:165-167`） | 追加 `--skills=` 逗号拼接 | 不追加 |
| 标题语言 | `language=="en"`（`common/agent/agent_task.go:127-139`） | 英文三步标题 | 中文三步标题 |

## 3. 临时 YAML 与 argv 拼装

`os.CreateTemp("", "agent_provider_*.yaml")` 在系统临时目录创建文件（`common/agent/agent_task.go:96`），`defer os.Remove(tmpFile.Name())` 保证退出清理（`common/agent/agent_task.go:100`），写入 `params.AgentData` 后关闭（`common/agent/agent_task.go:102-106`）。

argv 固定部分（`common/agent/agent_task.go:116-123`）：`run --no-project main.py`、`-m`、`-k`、`-u`、`--agent_provider` 指向临时 YAML、`--language`、`--aig-mode`；可变部分由 `appendAgentScanOptions` 追加（`common/agent/agent_task.go:161-168`）。

| 语言 | 三步标题（`path:line`） |
|---|---|
| 中文 | 信息收集 / 漏洞检测 / 漏洞整理（`common/agent/agent_task.go:133-138`） |
| 英文 | Info Collection / Vulnerability Detection / Vulnerability Review（`common/agent/agent_task.go:127-132`） |

## 4. 数值阈值表（逐字取自源码）

| 阈值 | 值 | 位置 |
|---|---|---|
| skills 白名单项数 | `11` | `common/agent/agent_task.go:35-47` |
| `MaxConcurrent` 默认 | `10` | `common/agent/agent_task.go:92` |
| 临时文件模板 | `agent_provider_*.yaml` | `common/agent/agent_task.go:96` |
| 默认语言 | `zh` | `common/agent/agent_task.go:111` |
| skills 分隔符 | `,`（`strings.Join(skills, ",")`） | `common/agent/agent_task.go:166` |
| 模型短参数 | `-m`/`-k`/`-u` | `common/agent/agent_task.go:117-119` |
| 附件上传开关 | `false` | `common/agent/agent_task.go:156` |

## 5. 状态机与失败补偿

步骤状态 `todo/doing/done`（`common/agent/types.go:68-70`），请求载荷 `TaskRequest` 的 `params` 为 `json.RawMessage`，由 `Execute` 二次解包（`common/agent/types.go:125-133`）。Session 侧终态由 `common/websocket/task_manager.go:478-494` 管理。

| 失败点 | 行为 | 是否重试 | 补偿位置 |
|---|---|---|---|
| 未知 skill | 入向直接拒绝 | 无 | `common/websocket/api.go:487-496` |
| 配置读取失败 | 返回 `failed to load agent config` | 无 | `common/websocket/api.go:505-513` |
| 默认模型缺失 | 返回 `no default model configured` | 无 | `common/websocket/api.go:536-543` |
| 四项必填缺失 | 分别返回 `... is required` | 无 | `common/agent/agent_task.go:77-88` |
| 临时文件创建失败 | 返回 `failed to create temp file` | 无 | `common/agent/agent_task.go:96-99` |
| 写入失败 | `Close` 后返回错误，`defer Remove` 仍执行 | 无 | `common/agent/agent_task.go:100-105` |
| 目录/uv 解析失败 | 返回 `resolve ...` 错误 | 无 | `common/agent/agent_task.go:147-154` |
| 子进程失败 | `RunCmdWithContext` 返回错误 | 无 | `common/agent/agent_task.go:155-158` |

## 6. 幂等/并发/异常补偿表

| 维度 | 机制 | 实现位置 | 说明 |
|---|---|---|---|
| 幂等 | sessionId 重复拒绝 | `common/websocket/task_manager.go:159-163` | 不覆盖已有 Session |
| 双来源优先级 | 内联 `agent_config` 优先于 `agent_id` | `common/websocket/api.go:500-521` | 避免预存配置覆盖调用方意图 |
| 键替换语义 | `agent_id`/`agent_data` 增键不删键 | `common/websocket/task_manager.go:363-379` | 执行端只读 `agent_data` |
| 临时文件隔离 | 每个任务独立 `CreateTemp` + `defer Remove` | `common/agent/agent_task.go:96-100` | 并发任务互不覆盖 |
| 子进程生命周期 | `RunCmdWithContext` 整组 `SIGKILL`，`WaitDelay=5s` | `common/utils/utils.go:480-498` | 上下文取消即终止 |
| stdout 状态累计 | `CmdConfig.StatusId` 由 `running` 生成 UUID | `common/agent/parse_cmdline.go:131-139` | 连续 `completed` 再生成新 ID |
| 终态过滤 | 终态 Session 忽略后续事件 | `common/websocket/task_manager.go:701-712` | 避免重复落库 |

## 7. 共变耦合与修改清单（Co-Change Playbook）

- 改 `AgentScanSkills`（`common/agent/agent_task.go:35-47`）→ 同步 Python `_DETECTION_SKILLS`（`agent-scan/agent_scan/core/agent.py`）与入向白名单校验（`common/websocket/api.go:487-496`）。
- 改 `agent_id`→`agent_data` 替换（`common/websocket/task_manager.go:363-379`）→ 同步 `AgentScanParams.AgentData` 的 `json` tag（`common/agent/agent_task.go:66`）与内联 YAML 分支（`common/websocket/api.go:500-502`）。
- 改 `eval_model` 字段（`common/websocket/api.go:555-560`）→ 同步 `EvalModel` 结构体（`common/agent/agent_task.go:58-63`）与短参数拼装（`:117-119`），参见 [`../integrations/downstream/llm-gateway.md`](../integrations/downstream/llm-gateway.md)。
- 改 `--skills=` 拼接（`common/agent/agent_task.go:166`）→ 同步 `agent-scan/main.py` 的 `--skills` 解析与 11 项技能注册。
- 改 argv key（`common/agent/agent_task.go:116-123`）→ 同步 `agent-scan/agent_scan/main.py` 的 `parse_args`，参见 [`../integrations/downstream/python-scanners.md`](../integrations/downstream/python-scanners.md)。
- 改必填校验顺序（`common/agent/agent_task.go:76-88`）→ 同步前端错误提示与外部契约页的错误码表，并复核 [`../overview/glossary.md`](../overview/glossary.md) 中的 `TaskRequest` 术语。
