---
kind: workflow
scope: wf-02-mcp-scan
status: draft
origin: generated
source_paths: [common/websocket/api.go, common/agent/mcp_task.go, common/agent/parse_cmdline.go, common/utils/runtime_paths.go, common/utils/utils.go, common/agent/agent.go, common/websocket/task_manager.go]
symbols: [SubmitTask, McpTask.Execute, ExtractZipFile, ExtractTGZ, GitClone, ResolveMcpScanDir, ResolveUvBin, RunCmdWithContext, ParseStdoutLine]
upstream: [business/index.md, overview/glossary.md, integrations/topology-and-mapping.md]
downstream: [integrations/downstream/python-scanners.md, integrations/downstream/task-server.md]
---

# WF-02 Mcp-Scan：transport 判定、附件解压与 argv 拼装

`McpTask.Execute` 把任务参数展开为 `mcp-scan/main.py` 的 argv，按 `code` 或 `url` 两种 transport 分流。完整 argv 与 stdout 契约见 [`../integrations/downstream/python-scanners.md`](../integrations/downstream/python-scanners.md)，字段来源见 [`../integrations/topology-and-mapping.md`](../integrations/topology-and-mapping.md)，入口总表见 [`index.md`](index.md)。

## 1. 触发入口与符号级条件调用树

- 入向：`common/websocket/api.go:323` case `mcp_scan`；模型为空时走 `resolveDefaultTaskAPIModel`（`common/websocket/api.go:334-362`）；`params` 仅含 `model` 与 `headers`（`common/websocket/api.go:364-371`），`Content` 取 `req.Prompt`（`common/websocket/api.go:384`），附件非空才追加（`common/websocket/api.go:372-375`）。
- 服务端：`common/websocket/task_manager.go:158` `AddTaskApi` → `common/websocket/task_manager.go:257` `dispatchTask` → WS `task_assign`。
- 执行：`common/agent/mcp_task.go:45` `McpTask.Execute` → 解包 `ScanMcpRequest`（`:46-59`）→ transport 判定（`:62-67`）→ 下载/解压或 `GitClone`（`:75-130`）→ argv 拼装（`:141-189`）→ `PlanUpdateCallback`（`:201`）。
- 环境：`common/utils/runtime_paths.go:23` `ResolveMcpScanDir`、`common/utils/runtime_paths.go:35` `ResolveUvBin`（`common/agent/mcp_task.go:203-210`）。
- 子进程：`common/utils/utils.go:480` `RunCmdWithContext` → 行回调 → `common/agent/parse_cmdline.go:86` `ParseStdoutLine`（`common/agent/mcp_task.go:211-213`，`upload=false`）。
- 出站：`common/agent/agent.go:269` 回调 `SendTaskResult` → `common/websocket/task_manager.go:423` `HandleAgentEvent` → `common/websocket/task_manager.go:539` `handleEvent`。

```mermaid
graph LR
  A["SubmitTask mcp_scan"] --> B["McpTask.Execute"]
  B --> C{"附件非空或含 github.com"}
  C -->|是| D["transport code"]
  C -->|否| E["transport url"]
  D --> F{"有附件"}
  F -->|是| G["下载并解压"]
  F -->|否| H["GitClone 十分钟超时"]
  E --> I["正则提取 server_url"]
  G --> J["argv 拼装与 RunCmdWithContext"]
  H --> J
  I --> J
  J --> K["ParseStdoutLine 与 SSE"]
```

## 2. transport 判定与附件白名单 if/else 规则

| 判定点 | 条件（`path:line`） | 真分支 | 假分支 |
|---|---|---|---|
| transport | `len(files)>0 or strings.Contains(request.Content,"github.com")`（`common/agent/mcp_task.go:63-67`） | `transport="code"` | `transport="url"` |
| 语言 | `language==""`（`common/agent/mcp_task.go:68-71`） | `language="zh"` | 使用请求语言 |
| 附件后缀 | `strings.HasSuffix(file, support)` 命中 `supports`（`common/agent/mcp_task.go:86-93`） | `ext` 取命中后缀 | `ext==""` 打印 `Unsupported file type` 并 `continue`（`:94-97`） |
| 解压分派 | `switch ext`（`common/agent/mcp_task.go:105-112`） | `.zip`/`.whl` 走 `ExtractZipFile`；`.tgz`/`.tar.gz` 走 `ExtractTGZ` | `default` 返回 `Unsupported file type` |
| 解压结果 | `err!=nil`（`common/agent/mcp_task.go:113-115`） | 返回 `extract failed` | `folder=extractPath`（`:116`） |
| 无附件代码模式 | `transport=="code"` 且无 files（`common/agent/mcp_task.go:118-124`） | `GitClone(params.Content, extractPath, 10*time.Minute)` | — |
| 目录校验 | `os.IsNotExist(err) or !info.IsDir()`（`common/agent/mcp_task.go:127-130`） | 返回 `folder does not exist or is not a directory` | 继续 argv |
| URL 提取 | 正则 `https?://[^\s]+` 命中（`common/agent/mcp_task.go:133-138`） | `serverUrl=match` | `serverUrl=params.Content`（`:137`） |
| headers | `params.Headers!=nil`（`common/agent/mcp_task.go:150-154`） | 逐条 `--header k:v` | 不追加 |

附件类型白名单为 `.zip`、`.tar.gz`、`.tgz`、`.whl`（`common/agent/mcp_task.go:87`）；下载文件名为 `tmp-` 前缀拼接 `time.Now().UnixMicro()` 与后缀（`common/agent/mcp_task.go:99`），解压目录同名前缀不带后缀（`common/agent/mcp_task.go:104`、`common/agent/mcp_task.go:119`）。

## 3. argv 拼装与中英文 taskTitles 差异

公共 argv 顺序固定（`common/agent/mcp_task.go:141-154`）：`run --no-project main.py`、`--model`、`--base_url`、`--api_key`、`--prompt`、`--debug`、`--aig-mode`、`--language`，随后按需追加 `--header`。

| transport | 专属 argv（`path:line`） | 中文步骤（`common/agent/mcp_task.go:165-171`） | 英文步骤（`common/agent/mcp_task.go:159-164`） |
|---|---|---|---|
| `code` | `--repo folder`（`:158`） | 信息收集 / 代码审计 / 漏洞整理 | Info Collection / Code Audit / Vulnerability Review |
| `url` | `--server_url serverUrl`（`:173`） | 信息收集 / 恶意行为检测 / 漏洞检测 / 漏洞整理 | Info Collection / Malicious Testing / Vulnerability Testing / Vulnerability Review |

`code` 为 3 步、`url` 为 4 步；步骤 `StepId` 用 `strconv.Itoa(i+1)` 生成（`common/agent/mcp_task.go:198-200`），随后 `PlanUpdateCallback` 推送（`common/agent/mcp_task.go:201`）。子进程入口 `main.py` 由 `uv run --no-project` 拉起，目录与解释器发现见 [`../integrations/downstream/python-scanners.md`](../integrations/downstream/python-scanners.md)。

## 4. 数值阈值表（逐字取自源码）

| 阈值 | 值 | 位置 |
|---|---|---|
| `GitClone` 超时 | `10*time.Minute` | `common/agent/mcp_task.go:120` |
| 临时目录权限 | `0755` | `common/agent/mcp_task.go:78` |
| 附件后缀白名单 | `.zip`、`.tar.gz`、`.tgz`、`.whl` | `common/agent/mcp_task.go:87` |
| 默认语言 | `zh` | `common/agent/mcp_task.go:69-71` |
| `code` 步骤数 | `3` | `common/agent/mcp_task.go:159-171` |
| `url` 步骤数 | `4` | `common/agent/mcp_task.go:174-188` |
| 附件上传开关 | `false` | `common/agent/mcp_task.go:212` |

## 5. 状态机与失败补偿

Session 状态沿用服务端 `todo→doing→done/error/terminated`（`common/websocket/task_manager.go:51-55`）。步骤状态为 `todo/doing/done`（`common/agent/types.go:68-70`），由 `ParseStdoutLine` 在 `newPlanStep` 时置 `doing` 并把之前步骤置 `done`（`common/agent/parse_cmdline.go:110-123`），`resultUpdate` 时全部置 `done`（`common/agent/parse_cmdline.go:156-160`）。

| 失败点 | 行为 | 是否重试 | 补偿位置 |
|---|---|---|---|
| `MkdirAll` 失败 | 直接 `return err` | 无 | `common/agent/mcp_task.go:77-81` |
| 下载失败 | 返回 `download failed` | 无 | `common/agent/mcp_task.go:100-103` |
| 不支持后缀 | 打印日志并跳过该文件 | 无 | `common/agent/mcp_task.go:94-97` |
| 解压失败 | 返回 `extract failed` | 无 | `common/agent/mcp_task.go:113-115` |
| `GitClone` 失败 | 返回 `clone failed` | 无 | `common/agent/mcp_task.go:120-123` |
| 目录不存在 | 返回 `folder does not exist` | 无 | `common/agent/mcp_task.go:127-130` |
| 目录/uv 解析失败 | 返回 `resolve ... directory` / `resolve uv binary` | 无 | `common/agent/mcp_task.go:203-210` |

上述失败均把错误交回 `processMessage` 的错误日志路径（`common/agent/agent.go:298-301`），服务端 Session 是否转 `error` 取决于是否收到 `error` 事件（`common/websocket/task_manager.go:472-477`）；不存在自动重试。

## 6. 幂等/并发/异常补偿表

| 维度 | 机制 | 实现位置 | 说明 |
|---|---|---|---|
| 幂等 | sessionId 重复拒绝 | `common/websocket/task_manager.go:159-163` | 与其余流程一致 |
| 多附件覆盖 | `folder` 在循环中反复赋值，最后一个有效附件生效 | `common/agent/mcp_task.go:82-117` | 前序解压目录不清理 |
| 临时文件命名 | `time.Now().UnixMicro()` 微秒级前缀 | `common/agent/mcp_task.go:99`、`common/agent/mcp_task.go:104` | 降低并发同名概率 |
| 子进程生命周期 | `RunCmdWithContext` 独立进程组，`cmd.Cancel` 整组 `SIGKILL`，`WaitDelay=5s` | `common/utils/utils.go:491-498` | 上下文取消即终止 |
| stdout 状态累计 | `CmdConfig.StatusId` 由 `running` 生成 UUID | `common/agent/parse_cmdline.go:131-139` | 连续 `completed` 再次生成新 ID |
| 资源探测顺序 | 环境变量 → 容器固定路径 → 向上 8 级查找 | `common/utils/runtime_paths.go:49-112` | 找不到即报错退出 |

## 7. 共变耦合与修改清单（Co-Change Playbook）

- 改 transport 判定（`common/agent/mcp_task.go:63-67`）→ 同步 [`skill-scan.md`](skill-scan.md) 的对应死路径说明与 Python `main.py` 参数分支。
- 改附件白名单（`common/agent/mcp_task.go:87`）→ 同步 `skill-scan` 白名单（`common/agent/skill_task.go:86`）与上传接口允许类型。
- 改 argv key（`common/agent/mcp_task.go:142-189`）→ 同步 `mcp-scan/mcp_scan/main.py` 的 `parse_args`；参见 [`../integrations/downstream/python-scanners.md`](../integrations/downstream/python-scanners.md)。
- 改中英文 taskTitles（`common/agent/mcp_task.go:159-188`）→ 同步前端步骤渲染与 `generateTaskTitle` 的 MCP 分支（`common/websocket/task_manager.go:1275-1284`）。
- 改目录/解释器发现（`common/utils/runtime_paths.go:11-47`）→ 同步部署环境变量 `AIG_MCP_SCAN_DIR`、`AIG_UV_BIN`，并复核 [`../integrations/downstream/task-server.md`](../integrations/downstream/task-server.md) 的文件上传契约。
- 改字段来源 `headers`（`common/websocket/api.go:370`）→ 同步 `ScanMcpRequest.Headers`（`common/agent/mcp_task.go:53`）与字段映射表。
