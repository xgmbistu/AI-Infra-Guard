---
kind: workflow
scope: wf-05-skill-scan
status: draft
origin: generated
source_paths: [common/websocket/api.go, common/agent/skill_task.go, common/agent/mcp_task.go, common/agent/parse_cmdline.go, common/utils/runtime_paths.go, common/utils/utils.go, common/websocket/task_manager.go]
symbols: [SubmitTask, SkillTask.Execute, ExtractZipFile, ExtractTGZ, GitClone, ResolveSkillScanDir, RunCmdWithContext, ParseStdoutLine]
upstream: [business/index.md, overview/glossary.md, integrations/topology-and-mapping.md]
downstream: [integrations/downstream/python-scanners.md, architecture/scan-engine.md]
---

# WF-05 Skill-Scan：仅 code 模式与存量死路径雷区

`SkillTask.Execute` 结构镜像 `McpTask`，但只支持代码扫描。当前 `transport` 两个分支都赋 `"code"`，普通 URL 会落入 `GitClone` 而失败——这是必须登记的存量死路径。模块差异见 [`../integrations/downstream/python-scanners.md`](../integrations/downstream/python-scanners.md)，入向字段见 [`../integrations/topology-and-mapping.md`](../integrations/topology-and-mapping.md)，入口总表见 [`index.md`](index.md)。

## 1. 触发入口与符号级条件调用树

- 入向：`common/websocket/api.go:575` case `skill_scan`；`params` 仅含 `model` 三元组（`common/websocket/api.go:616-622`），附件非空才追加（`common/websocket/api.go:623-626`），`Content` 取 `req.Prompt`（`common/websocket/api.go:638`），语言落 `CountryIsoCode`（`common/websocket/api.go:641`）。
- 优先级注释：`prompt` 与附件同时提供时，`Content` 仍携带 prompt URL 作为 `--prompt` 上下文，但附件优先作为扫描目标（`common/websocket/api.go:628-631`）。
- 服务端：`common/websocket/task_manager.go:158` `AddTaskApi` → `common/websocket/task_manager.go:257` `dispatchTask` → WS `task_assign`。
- 执行：`common/agent/skill_task.go:46` `SkillTask.Execute` → 解包 `ScanSkillRequest`（`:47-59`）→ transport 判定（`:63-69`）→ 下载解压或 `GitClone`（`:76-129`）→ argv 拼装（`:131-141`）→ `PlanUpdateCallback`（`:162`）。
- 子进程：`common/utils/runtime_paths.go:27` `ResolveSkillScanDir`、`common/utils/runtime_paths.go:35` `ResolveUvBin`，`common/utils/utils.go:480` `RunCmdWithContext` → `common/agent/parse_cmdline.go:86` `ParseStdoutLine`（`common/agent/skill_task.go:172-174`，`upload=false`）。
- 出站：`common/websocket/task_manager.go:423` `HandleAgentEvent` → `common/websocket/task_manager.go:539` `handleEvent`。

```mermaid
graph LR
  A["SubmitTask skill_scan"] --> B["SkillTask.Execute"]
  B --> C{"附件非空或含 github.com"}
  C -->|是| D["transport code"]
  C -->|否| E["transport code 死路径"]
  D --> F{"有附件"}
  F -->|是| G["下载并解压"]
  F -->|否| H["GitClone 十分钟超时"]
  E --> H
  G --> I["argv 拼装含 repo"]
  H --> I
  I --> J["RunCmdWithContext 与 ParseStdoutLine"]
```

## 2. transport 死路径与 if/else 精确规则

`transport` 初值为 `"code"`（`common/agent/skill_task.go:64`）；条件为真赋 `"code"`（`common/agent/skill_task.go:65-66`），条件为假**同样**赋 `"code"`（`common/agent/skill_task.go:67-69`）。因此 `transport=="url"` 分支在 skill-scan 中不存在：非 github 的普通 URL（例如 SSE 地址）会进入 `GitClone(params.Content, extractPath, 10*time.Minute)`（`common/agent/skill_task.go:118-124`）并失败，URL 模式实际不可达。对照 MCP 的真实双分支见 `common/agent/mcp_task.go:63-67` 与 `common/agent/mcp_task.go:131-139`。

| 判定点 | 条件（`path:line`） | 真分支 | 假分支 |
|---|---|---|---|
| transport 判定 | `len(files)>0 or strings.Contains(request.Content,"github.com")`（`common/agent/skill_task.go:65-69`） | `transport="code"` | `transport="code"`（死路径，不可达 url） |
| 语言 | `language==""`（`common/agent/skill_task.go:71-74`） | `language="zh"` | 保留请求语言 |
| 附件后缀 | `strings.HasSuffix(file, support)` 命中 `supports`（`common/agent/skill_task.go:85-92`） | `ext` 取命中后缀 | `ext==""` 打印 `Unsupported file type` 并 `continue`（`:93-96`） |
| 解压分派 | `switch ext`（`common/agent/skill_task.go:104-111`） | `.zip`/`.whl` 走 `ExtractZipFile`；`.tgz`/`.tar.gz` 走 `ExtractTGZ` | `default` 返回 `Unsupported file type` |
| 解压结果 | `err!=nil`（`common/agent/skill_task.go:112-114`） | 返回 `extract failed` | `folder=extractPath`（`:115`） |
| 无附件代码模式 | `transport=="code"` 且无 files（`common/agent/skill_task.go:117-124`） | `GitClone(... 10*time.Minute)` | — |
| 目录校验 | `os.IsNotExist(err) or !info.IsDir()`（`common/agent/skill_task.go:126-128`） | 返回 `folder does not exist or is not a directory` | 继续 argv |
| 标题语言 | `language=="en"`（`common/agent/skill_task.go:143-156`） | 英文三步标题 | 中文三步标题 |

## 3. 附件白名单、argv 与中英文 taskTitles

附件白名单为 `.zip`、`.tar.gz`、`.tgz`、`.whl`（`common/agent/skill_task.go:86`），与 MCP 完全一致（`common/agent/mcp_task.go:87`）。下载文件名 `tmp-` 前缀拼接 `time.Now().UnixMicro()` 与后缀（`common/agent/skill_task.go:98`），解压目录不带后缀（`common/agent/skill_task.go:103`、`common/agent/skill_task.go:118`）。

argv 固定顺序（`common/agent/skill_task.go:132-141`）：`run --no-project main.py`、`--model`、`--base_url`、`--api_key`、`--prompt`、`--debug`、`--aig-mode`、`--language`，最后无条件追加 `--repo folder`（`common/agent/skill_task.go:141`）。

| 语言 | 三步标题（`path:line`） |
|---|---|
| 中文 | 信息收集 / 代码审计 / 漏洞整理（`common/agent/skill_task.go:150-155`） |
| 英文 | Info Collection / Code Audit / Vulnerability Review（`common/agent/skill_task.go:144-149`） |

## 4. 与 MCP 的差异矩阵

| 维度 | Skill-Scan | Mcp-Scan |
|---|---|---|
| transport 分支 | 两分支均 `code`（`common/agent/skill_task.go:63-69`） | `code`/`url` 双分支（`common/agent/mcp_task.go:63-67`） |
| URL 参数 | 无 `--server_url` | 有 `--server_url`（`common/agent/mcp_task.go:173`） |
| headers | 无；入向 params 不含 headers（`common/websocket/api.go:616-622`） | 逐条 `--header k:v`（`common/agent/mcp_task.go:150-154`） |
| 专属 argv | `--repo`（`common/agent/skill_task.go:141`） | `--repo` 或 `--server_url`（`common/agent/mcp_task.go:158`、`common/agent/mcp_task.go:173`） |
| 步骤数 | 固定 3 步 | `code` 3 步、`url` 4 步 |
| 附件白名单 | `.zip`/`.tar.gz`/`.tgz`/`.whl`（`common/agent/skill_task.go:86`） | 同左（`common/agent/mcp_task.go:87`） |
| 上传开关 | `false`（`common/agent/skill_task.go:173`） | `false`（`common/agent/mcp_task.go:212`） |

## 5. 数值阈值表与状态机

| 阈值 | 值 | 位置 |
|---|---|---|
| `GitClone` 超时 | `10*time.Minute` | `common/agent/skill_task.go:119` |
| 临时目录权限 | `0755` | `common/agent/skill_task.go:79` |
| 附件后缀白名单 | `.zip`、`.tar.gz`、`.tgz`、`.whl` | `common/agent/skill_task.go:86` |
| 默认语言 | `zh` | `common/agent/skill_task.go:73` |
| 步骤数 | `3` | `common/agent/skill_task.go:143-156` |
| 附件上传开关 | `false` | `common/agent/skill_task.go:173` |

步骤状态 `todo/doing/done`（`common/agent/types.go:68-70`）由 `ParseStdoutLine` 推进，`resultUpdate` 时全部置 `done`（`common/agent/parse_cmdline.go:156-160`）；Session 侧终态由 `common/websocket/task_manager.go:478-494` 管理。失败补偿与 MCP 一致：`MkdirAll`/下载/解压/`GitClone`/目录校验任一失败即直接 `return`，无重试（`common/agent/skill_task.go:77-129`）。

## 6. 幂等/并发/异常补偿表

| 维度 | 机制 | 实现位置 | 说明 |
|---|---|---|---|
| 幂等 | sessionId 重复拒绝 | `common/websocket/task_manager.go:159-163` | 不覆盖已有 Session |
| 多附件覆盖 | `folder` 循环内反复赋值，最后一个有效附件生效 | `common/agent/skill_task.go:83-116` | 前序解压目录不清理 |
| 临时文件命名 | `time.Now().UnixMicro()` 微秒前缀 | `common/agent/skill_task.go:98`、`common/agent/skill_task.go:103` | 降低并发同名概率 |
| 子进程生命周期 | `RunCmdWithContext` 整组 `SIGKILL`，`WaitDelay=5s` | `common/utils/utils.go:480-498` | 上下文取消即终止 |
| stdout 状态累计 | `CmdConfig.StatusId` 由 `running` 生成 UUID | `common/agent/parse_cmdline.go:131-139` | 连续 `completed` 再生成新 ID |
| 死路径补偿 | 无；URL 直接进 `GitClone` 失败 | `common/agent/skill_task.go:67-69`、`common/agent/skill_task.go:118-124` | 需人工修复分支并补 `--server_url` |

## 7. 共变耦合与修改清单（Co-Change Playbook）

- **雷区（存量死路径）**：`common/agent/skill_task.go:63-69` 两个分支都赋 `"code"`，`else` 形同虚设。修复时必须同时补 `transport="url"` 分支、从 `Content` 提取 URL 的逻辑（参照 `common/agent/mcp_task.go:131-139`）、`--server_url` argv（`common/agent/mcp_task.go:173`）与 Python `skill-scan/skill_scan/main.py` 的对应参数，否则 URL 模式仍不可达；修复后须同步本页第 2、4、6 节描述。
- 改附件白名单（`common/agent/skill_task.go:86`）→ 同步 MCP 白名单（`common/agent/mcp_task.go:87`）与上传接口允许类型。
- 改 argv key（`common/agent/skill_task.go:132-141`）→ 同步 `skill-scan/skill_scan/main.py` 的 `parse_args`；参见 [`../integrations/downstream/python-scanners.md`](../integrations/downstream/python-scanners.md)。
- 改中英文 taskTitles（`common/agent/skill_task.go:143-156`）→ 同步 `generateTaskTitle` 的 Skill 分支（`common/websocket/task_manager.go:1298-1306`）与前端渲染。
- 改目录/解释器发现（`common/utils/runtime_paths.go:19-47`）→ 同步部署环境变量 `AIG_SKILL_SCAN_DIR`、`AIG_UV_BIN`。
- 改入向 `SkillScanTaskRequest`（`common/websocket/api.go:122-131`）→ 同步 `ScanSkillRequest`（`common/agent/skill_task.go:47-54`）与字段映射表（[`../integrations/topology-and-mapping.md`](../integrations/topology-and-mapping.md)）。
