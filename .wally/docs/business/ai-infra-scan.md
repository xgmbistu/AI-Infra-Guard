---
kind: workflow
scope: wf-01-ai-infra-scan
status: draft
origin: generated
source_paths: [common/websocket/api.go, common/agent/tasks.go, common/runner/runner.go, common/fingerprints/preload/preload.go, pkg/vulstruct/advisory.go, common/agent/agent.go, common/agent/parse_cmdline.go, common/websocket/task_manager.go]
symbols: [SubmitTask, AIInfraScanAgent.Execute, prepareTargets, scanPortsAndPrepareTargets, executeScan, runner.New, RunEnumeration, RunFpReqs, AdvisoryEngine.GetAdvisories, CalcSecScore, scanAnalysisFailures, SendTaskResult]
upstream: [business/index.md, overview/glossary.md, integrations/topology-and-mapping.md]
downstream: [integrations/downstream/python-scanners.md, architecture/scan-engine.md]
---

# WF-01 AI-Infra-Scan：纯 Go 扫描链与降级补偿

本流程是五类中唯一不拉起 Python 子进程的业务流：从 `SubmitTask` 组装 params 到 `SendTaskResult` 全程在 Go 进程内完成。入口总表见 [`index.md`](index.md)，字段映射见 [`../integrations/topology-and-mapping.md`](../integrations/topology-and-mapping.md)，引擎细节见 [`../architecture/scan-engine.md`](../architecture/scan-engine.md)。

## 1. 触发入口与符号级条件调用树

- 入向：`common/websocket/api.go:388` case `ai_infra_scan`，解包 `AIInfraScanTaskRequest`（`common/websocket/api.go:389-398`），模型回退见 `common/websocket/api.go:399-427`，`Content` 用 `strings.Join(req.Target, "\n")` 生成（`common/websocket/api.go:445`）。
- 落库分发：`common/websocket/task_manager.go:158` `AddTaskApi` → `common/websocket/task_manager.go:257` `dispatchTask` → WS `task_assign`。
- Agent 分发：`common/agent/agent.go:232` `processMessage` 按 `GetName()` 命中 `AIInfraScanAgent`（`common/agent/agent.go:261-264`）。
- 执行主链：`common/agent/tasks.go:103` `AIInfraScanAgent.Execute` → `common/agent/tasks.go:268` `prepareTargets` → `common/agent/tasks.go:307` `scanPortsAndPrepareTargets` → `common/agent/tasks.go:353` `executeScan`。
- 引擎链：`common/runner/runner.go:70` `runner.New` → `common/runner/runner.go:419` `RunEnumeration` → 指纹 `common/fingerprints/preload/preload.go:76` `RunFpReqs` → DSL 求值 → `common/runner/runner.go:336` `AdvisoryEngine.GetAdvisories` → `common/runner/runner.go:761` `CalcSecScore`。
- 出站：`common/agent/tasks.go:663` `ResultCallback` → `common/agent/agent.go:335` `SendTaskResult` → `common/websocket/task_manager.go:423` `HandleAgentEvent` → `common/websocket/task_manager.go:539` `handleEvent`。
- 边界：本流程不经 `common/agent/parse_cmdline.go:86` `ParseStdoutLine`（该解包器只服务四个 Python 子进程流程），结果由 `ResultCallback` 直接回传。

```mermaid
graph LR
  A["SubmitTask ai_infra_scan"] --> B["AIInfraScanAgent.Execute"]
  B --> C{"有附件"}
  C -->|是| D["prepareTargets 下载并拆分"]
  C -->|否| E["按换行拆分 Content"]
  D --> F["scanPortsAndPrepareTargets"]
  E --> F
  F --> G["runner.New 与 RunEnumeration"]
  G --> H["RunFpReqs 指纹 DSL"]
  H --> I["GetAdvisories 版本匹配"]
  I --> J["CalcSecScore 评分"]
  J --> K["ResultCallback 与 SendTaskResult"]
```

## 2. 精确 if/else 规则与 403/404 降级

| 判定点 | 条件（`path:line`） | 真分支 | 假分支 / 降级 |
|---|---|---|---|
| 目标拆分 | `len(request.Attachments)==0`（`common/agent/tasks.go:271-273`） | 直接返回按 `\n` 切分的目标 | 逐附件下载到 `temp_uploads` 后按 `\n` 追加（`common/agent/tasks.go:281-300`） |
| 路径穿越 | `!strings.HasPrefix(absFileName, absTempDir+sep)`（`common/agent/tasks.go:285-290`） | 返回 `非法文件路径` | 继续下载读取 |
| 超时缺省 | `reqScan.Timeout==0`（`common/agent/tasks.go:126-128`） | 置 `30` | 保留请求值 |
| AI 模式 | `Token!="" or BaseUrl!=""`（`common/agent/tasks.go:131-145`） | 构造 `models.OpenAI`；两者皆空则 `model parameters are required` | 纯 Go 模式，不调模型 |
| 端口探测 | `iputil.IsIP(target)`（`common/agent/tasks.go:312-316`） | 加入 `hosts` 跑 `NmapScan` | 仅加入 `finalTargets` |
| 端口开放 | `ported.State.State=="open"`（`common/agent/tasks.go:335-339`） | 追加 `地址:端口`，`success+1` | 跳过该端口 |
| 4xx 响应 | `StatusCode>=400 && <500`（`common/runner/runner.go:289-290`） | 日志标红；无指纹命中则不产出 advisory，评分维持 `100` | 2xx 绿、3xx 黄、5xx 加粗黄 |
| 403 语义 | 响应为 403 或登录页（`common/runner/ai.go:61`） | AI 未鉴权判定为低风险，不追加高危漏洞 | 有可利用敏感功能才判高危 |
| 3xx 跳转 | `>=300 && <400`（`common/runner/runner.go:296-299`） | 取 `Location` 递归 `runDomainRequest` | 不跳转 |
| 内网标记 | URL 含 `127.0.0.1` 或 `localhost`（`common/runner/runner.go:315-320`） | `isInternal=false` | 默认 `isInternal=true` |
| 版本匹配 | `version!="" && ad.Rule!=""`（`pkg/vulstruct/advisory.go:102-108`） | `RuleCompile.AdvisoryEval` 通过才收录 | 直接收录该 advisory |
| 截图分析降级 | `runAnalysisStep` 内 `analyze()` 返回错误（`common/agent/tasks.go:700-710`） | 置 `AgentStatusFailed`，保留错误描述，不覆盖原结果 | 置 `AgentStatusCompleted` |
| AI 摘要失败 | `ChatResponse` 报错（`common/agent/tasks.go:532-539`、`common/agent/tasks.go:586-590`） | `analysisFailures.record` 并报 `AgentStatusFailed` | 写入 `result.Reason` / `result.Summary` |
| 完成文案降级 | `completionTexts` 计数大于 0（`common/agent/tasks.go:684-696`） | 文案改为 `partialScanComplete`，附 `N个目标的分析失败` | 返回原文案 |

## 3. 数值阈值表（逐字取自源码）

| 阈值 | 值 | 位置 |
|---|---|---|
| 目标 join 分隔符 | `\n` | `common/websocket/api.go:445` |
| 默认语言 | `zh` | `common/agent/tasks.go:112-114` |
| 默认扫描超时 | `30` | `common/agent/tasks.go:126-128` |
| 并发限速 `RateLimit` | `200` | `common/agent/tasks.go:371` |
| AI/截图并发上限 `maxConcurrentAnalysis` | `5` | `common/agent/tasks.go:494` |
| Nmap 端口集 | `11434,1337,7000-9000,18789` | `common/agent/tasks.go:323`、`common/agent/tasks.go:326` |
| 指纹并发 | `10` | `common/runner/runner.go:312` |
| 高危扣分 | `70` | `common/runner/runner.go:783` |
| 中危扣分 | `30` | `common/runner/runner.go:783` |
| 低危扣分 | `10` | `common/runner/runner.go:783` |
| 评分区间 | `100 - deduction`，下限 `0`；无漏洞时 `100` | `common/runner/runner.go:774-787` |
| 追加漏洞严重度 | `high` 或 `medium` | `common/agent/tasks.go:574-576` |

## 4. 状态机与三步计划

计划固定三步（`common/agent/tasks.go:355`）：`初始化环境` → `执行深度扫描` → `智能分析与报告生成`；中文对应 `common/agent/tasks.go:228-230`，英文对应 `common/agent/tasks.go:166-168`。

| 步骤 | 初始状态 | 推进条件（`path:line`） | 终态 |
|---|---|---|---|
| step01 初始化 | `todo`（`common/agent/tasks.go:358`） | `PlanUpdateCallback` + `NewPlanStepCallback`（`:364`） | `done`（`:468`） |
| step02 扫描 | `doing`（`common/agent/tasks.go:469`） | `RunEnumeration` + `analysisWg.Wait()`（`:620-624`） | `done`（`:640`） |
| step03 报告 | `doing`（`common/agent/tasks.go:641`） | 汇总 `total/score/results`（`:655-660`） | `done`（`:661`） |

Session 侧状态由服务端管理：预存 `doing`（`common/websocket/task_manager.go:108`）或 `todo`（`common/websocket/task_manager.go:174`），`resultUpdate` 置 `done`（`common/websocket/task_manager.go:486`），`error` 事件置 `error`（`common/websocket/task_manager.go:474`）。步骤状态枚举为 `running/completed/failed`（`common/agent/types.go:58-60`），子任务状态为 `todo/doing/done`（`common/agent/types.go:68-70`）。

## 5. 幂等/并发/异常补偿表

| 维度 | 机制 | 实现位置 | 补偿行为 |
|---|---|---|---|
| 幂等 | `GetSession` 命中拒绝重复 sessionId | `common/websocket/task_manager.go:159-163` | 不覆盖已有任务 |
| 结果去重 | 指纹结果按名称去重，保留非空版本 | `common/fingerprints/preload/preload.go:175-184` | 同名空版本被丢弃 |
| 并发写结果 | `sync.Mutex` 保护 `scanResults` | `common/agent/tasks.go:485`、`common/agent/tasks.go:598-600` | 串行追加，避免丢失 |
| 并发限流 | `analysisSem` 信号量容量 `5` | `common/agent/tasks.go:494-495`、`common/agent/tasks.go:520-521` | 超出阻塞等待 |
| 并发等待 | `analysisWg.Wait()` 后再评分 | `common/agent/tasks.go:624` | 避免评分遗漏并发结果 |
| 配置收集 | `configMu` 保护临时回调文本 | `common/agent/tasks.go:396-404` | 串行拼接 |
| 失败计数 | `scanAnalysisFailures` 用 map 每目标记一次 | `common/agent/tasks.go:670-682` | 多阶段失败不重复计数 |
| 资源释放 | `defer r.Close()`；截图写临时文件后上传 | `common/agent/tasks.go:617`、`common/agent/tasks.go:563-572` | 子进程/临时文件收尾 |
| 配置阶段失败 | AI 初始化解析失败时回退默认完成态 | `common/agent/tasks.go:443-449` | 不阻断后续扫描 |

## 6. 共变耦合与修改清单（Co-Change Playbook）

- 改 `target` 入参形态（`common/websocket/api.go:445`）→ 同步 `prepareTargets` 的 `\n` 拆分（`common/agent/tasks.go:269`）与附件追加逻辑（`:300`）。
- 改默认语言或文本（`common/agent/tasks.go:161-265`）→ 同步 `generateTaskTitle` 中英文案（`common/websocket/task_manager.go:1215-1239`）与前端渲染。
- 改 Nmap 端口集（`common/agent/tasks.go:323`、`common/agent/tasks.go:326`）→ 同步部署侧端口放通与指纹库覆盖（[`../architecture/scan-engine.md`](../architecture/scan-engine.md)）。
- 改评分扣分（`common/runner/runner.go:782-787`）→ 同步 `normalizeSeverity` 分桶（`:747-758`）与规则校验器 `isValidSeverity`，否则规则数据与计分不一致。
- 改 stdout 事件或结果键（`common/agent/tasks.go:656-660`）→ 同步 [`../integrations/downstream/python-scanners.md`](../integrations/downstream/python-scanners.md) 的 `resultUpdate` 约定与 SSE 渲染；实体字段见 [`domain-models/index.md`](domain-models/index.md)。
- 改模型回退（`common/websocket/api.go:169-189`）→ 同步其余四类任务的回退分支与模型管理 API，避免凭据来源不一致。
