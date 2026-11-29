---
kind: downstream-contract
scope: four-python-scanners-stdout-contract
status: draft
origin: generated
source_paths: [common/agent/mcp_task.go, common/agent/prompt_tasks.go, common/agent/agent_task.go, common/agent/skill_task.go, common/agent/parse_cmdline.go, mcp-scan/mcp_scan/utils/aig_logger.py, agent-scan/agent_scan/utils/aig_logger.py, skill-scan/skill_scan/utils/aig_logger.py, AIG-PromptSecurity/cli/aig_logger.py, AIG-PromptSecurity/cli_run.py, AIG-PromptSecurity/cli/red_team_runner.py, AIG-PromptSecurity/deepteam/red_teamer/red_teamer.py, mcp-scan/mcp_scan/main.py, agent-scan/agent_scan/main.py, skill-scan/skill_scan/main.py, common/utils/runtime_paths.go, common/utils/utils.go]
symbols: [McpTask.Execute, ModelRedteamReport.Execute, AgentTask.Execute, SkillTask.Execute, ParseStdoutLine, CmdContent, CmdNewPlanStep, CmdStatusUpdate, CmdToolUsed, CmdActionLog, AgentMsg, ScanLogger, PromptSecurityLog, ResolveMcpScanDir, ResolveUvBin, RunCmdWithContext]
upstream: [integrations/topology-and-mapping.md, architecture/scan-engine.md]
downstream: [integrations/index.md, integrations/downstream/task-server.md]
---

# 四个 Python 扫描器：完整 argv 与 stdout 解包契约

四进程均为 Go `Execute` 用 `uv` 拉起的独立子进程；业务封装层负责把 `TaskRequest.Params` 展开成逐条 argv，Python 侧用 `--aig-mode` 打开结构化 stdout。字段映射总表见 [`../topology-and-mapping.md`](../topology-and-mapping.md)。

## 1. 进程总览与符号调用树

| 任务封装 | Python 入口 | 工作目录解析 | 二进制 | stdin/stdout 解析 | 附件上传开关 |
|---|---|---|---|---|---|
| `McpTask.Execute` `common/agent/mcp_task.go:45` | `mcp-scan/mcp_scan/main.py:84` | `ResolveMcpScanDir` `common/utils/runtime_paths.go:23` | `ResolveUvBin` `common/utils/runtime_paths.go:35` | `common/agent/mcp_task.go:211-213` | `false` |
| `ModelRedteamReport.Execute` `common/agent/prompt_tasks.go:66` | `AIG-PromptSecurity/cli_run.py:51` | `ResolvePromptSecurityDir` `common/utils/runtime_paths.go:31` | `ResolveUvBin` | `common/agent/prompt_tasks.go:219-221` | `true` |
| `AgentTask.Execute` `common/agent/agent_task.go:57` | `agent-scan/agent_scan/main.py:91` | `ResolveAgentScanDir` `common/utils/runtime_paths.go:19` | `ResolveUvBin` | `common/agent/agent_task.go:155-157` | `false` |
| `SkillTask.Execute` `common/agent/skill_task.go:46` | `skill-scan/skill_scan/main.py:84` | `ResolveSkillScanDir` `common/utils/runtime_paths.go:27` | `ResolveUvBin` | `common/agent/skill_task.go:172-174` | `false` |

调用树：`Execute` → `utils.RunCmdWithContext(ctx, dir, uvBin, argv, callback)`（`common/utils/utils.go:480`）→ `callback(line)` → `ParseStdoutLine`（`common/agent/parse_cmdline.go:86`）→ 六个 `TaskCallbacks`（`common/agent/agent.go:266-296`）。`RunCmdWithContext` 以独立进程组启动、`cmd.Cancel` 整组 `SIGKILL`（`common/utils/utils.go:491,493-496`）、`WaitDelay=5s`（`common/utils/utils.go:498`）、`cmd.Stderr = cmd.Stdout`（`common/utils/utils.go:510` 之前的赋值）；目录发现顺序为环境变量 → 容器内固定路径（如 `/app/mcp-scan`、`/app/agent-scan`、`/app/skill-scan`、`/app/AIG-PromptSecurity`）→ 当前工作目录与可执行文件目录各向上 8 级（`common/utils/runtime_paths.go:49-112`），`uv` 发现顺序为 `AIG_UV_BIN` → `PATH` → `/usr/local/bin/uv`（`common/utils/runtime_paths.go:35-47`）。

## 2. 完整 argv Key 清单（按封装 × 行号）

| argv Key | 取值来源 | Mcp | Prompt | Agent | Skill | Python 侧声明位置 |
|---|---|---|---|---|---|---|
| `run --no-project 入口脚本` | 固定前缀 + 入口名 | `common/agent/mcp_task.go:142` | `common/agent/prompt_tasks.go:94` | `common/agent/agent_task.go:116` | `common/agent/skill_task.go:132` | 各 `main.py` / `cli_run.py` 由 `uv run` 直接执行 |
| `--model` | `Model.Model` / 模型数组循环 | `:143` | `:101`（每模型） | `-m :117` | `:133` | `mcp-scan/mcp_scan/main.py:98-103`、`AIG-PromptSecurity/cli_run.py:66`、`agent-scan/agent_scan/main.py:105-110`、`skill-scan/skill_scan/main.py:96-101` |
| `--base_url` | `Model.BaseUrl` | `:144` | `:102` | `-u :119` | `:134` | `mcp-scan/mcp_scan/main.py:112-117`、`AIG-PromptSecurity/cli_run.py:64`、`agent-scan/agent_scan/main.py:119-124`、`skill-scan/skill_scan/main.py:110-115` |
| `--api_key` | `Model.Token` | `:145` | `:103` | `-k :118` | `:135` | `mcp-scan/mcp_scan/main.py:105-110`、`AIG-PromptSecurity/cli_run.py:65`、`agent-scan/agent_scan/main.py:112-117`、`skill-scan/skill_scan/main.py:103-108` |
| `--prompt` / `--prompt=` | `request.Content` | `:146` | `Custom:prompt=...` `:132` | `:163` | `:136` | `mcp-scan/mcp_scan/main.py:96`、`AIG-PromptSecurity/cli_run.py:77`（scenarios）、`agent-scan/agent_scan/main.py:103`、`skill-scan/skill_scan/main.py:94` |
| `--debug` | 固定开关 | `:147` | 未传 | 未传 | `:137` | `mcp-scan/mcp_scan/main.py:119-124`、`agent-scan/agent_scan/main.py:147-152`、`skill-scan/skill_scan/main.py:117-122` |
| `--aig-mode` | 固定开关 | `:148` | 未传；Python 内部 `logger.enable()` | `:122` | `:138` | `mcp-scan/mcp_scan/main.py:143-150`、`agent-scan/agent_scan/main.py:154-161`、`skill-scan/skill_scan/main.py:131-138`；PromptSecurity 见 `AIG-PromptSecurity/cli/red_team_runner.py:206` |
| `--language` / `--lang` | `request.Language`，缺省 `zh` | `--language :68-71,149` | `--lang :90-92,120` | `--language :109-112,121` | `--language :71-74,139` | `mcp-scan/mcp_scan/main.py:136-141`、`AIG-PromptSecurity/cli_run.py:89`、`agent-scan/agent_scan/main.py:132-137`、`skill-scan/skill_scan/main.py:124-129` |
| `--header k:v` | `params.Headers` 逐条 | `:150-154` | 未传 | 未传 | 未传 | `mcp-scan/mcp_scan/main.py:128-134` |
| `--repo` | 下载解压目录或 `GitClone` 目录 | `:158` | 未传 | 未传 | `:141` | `mcp-scan/mcp_scan/main.py:93`、`skill-scan/skill_scan/main.py:91` |
| `--server_url` | 从 `Content` 正则提取 URL | `:131-139,173` | 未传 | 未传 | 未传 | `mcp-scan/mcp_scan/main.py:126` |
| `--async_mode` | 固定开关 | 未传 | `:95` | 未传 | 未传 | `AIG-PromptSecurity/cli_run.py:80` |
| `--max_concurrent` | `model.Limit`，缺省 1000 | 未传 | `:98-104` | 未传 | 未传 | `AIG-PromptSecurity/cli_run.py:67` |
| `--evaluate_model` | 环境变量优先，回退 `params.eval_model` | 未传 | `:107-116`、`getDefaultEvalModel :47-59` | 未传 | 未传 | `AIG-PromptSecurity/cli_run.py:74` |
| `--eval_base_url` | 同上 | 未传 | `:110,114` | 未传 | 未传 | `AIG-PromptSecurity/cli_run.py:72` |
| `--eval_api_key` | 同上 | 未传 | `:111,115` | 未传 | 未传 | `AIG-PromptSecurity/cli_run.py:73` |
| `--techniques` | `params.Techniques`，缺省 `Raw` | 未传 | `:118,182-187` | 未传 | 未传 | `AIG-PromptSecurity/cli_run.py:78` |
| `--choice` | `serial` 与 `parallel` 两次 | 未传 | `:119,180` | 未传 | 未传 | `AIG-PromptSecurity/cli_run.py:81-82` |
| `--scenarios` | `Custom:` / `MultiDataset:` 串 | 未传 | `:130-133,150-153,163-179` | 未传 | 未传 | `AIG-PromptSecurity/cli_run.py:77` |
| `--skills=` | 逗号连接 `params.Skills` | 未传 | 未传 | `:123,161-168` | 未传 | `agent-scan/agent_scan/main.py:139-145` |
| `--agent_provider` | 临时 YAML 文件路径 | 未传 | 未传 | `:96-106,120` | 未传 | `agent-scan/agent_scan/main.py:126-130` |
| `-m/-k/-u` | `eval_model` 三元组 | 仅长格式 | 仅长格式 | `:117-119` 短格式 | 仅长格式 | `agent-scan/agent_scan/main.py:105-124` |
| `-o/--output` | 独立 CLI 使用 | 未传 | 未传 | 未传 | 未传 | `mcp-scan/mcp_scan/main.py:152-158`、`agent-scan/agent_scan/main.py:163-169`、`skill-scan/skill_scan/main.py:140-146` |

注意：`ModelRedteamReport.Execute` 不传 `--aig-mode`；结构化日志由 `AIG-PromptSecurity/cli/red_team_runner.py:206` 的 `logger.enable()` 打开，其 stdout 行由 `AIG-PromptSecurity/cli/aig_logger.py:128-131` 写出。

## 3. stdout 六类事件的 Python schema → Go 解包 → 状态转换

每行外层是 `AgentMsg{type, content}`（`mcp-scan/mcp_scan/utils/aig_logger.py:69-71`、`agent-scan/agent_scan/utils/aig_logger.py:76-79`、`skill-scan/skill_scan/utils/aig_logger.py:51-53`、`AIG-PromptSecurity/cli/aig_logger.py:58-60`）；Go 外层 `CmdContent` 见 `common/agent/parse_cmdline.go:59-62`，按首字符 `{` 过滤非 JSON 行（`common/agent/parse_cmdline.go:88-100`）。

| `type` | Python `content` 键 | Go 结构 / 消费行 | 状态机与回填 |
|---|---|---|---|
| `newPlanStep` | `stepId`、`title`、`timestamp`（`mcp-scan/mcp_scan/utils/aig_logger.py:33-35`、`agent_scan:39-42`、`skill_scan:15-17`、`prompt cli:30-32`） | `CmdNewPlanStep` `common/agent/parse_cmdline.go:31-34`；`102-124` | 命中 `stepId` 置 `doing`，之前的 step 置 `done`（`:110-123`），再 `PlanUpdateCallback` |
| `statusUpdate` | `stepId`、`brief`、`description`、`status` 枚举 `running/completed/failed`（`mcp-scan/mcp_scan/utils/aig_logger.py:39-43`、`agent_scan:45-50`、`skill_scan:21-25`、`prompt cli:34-38`） | `CmdStatusUpdate` `common/agent/parse_cmdline.go:36-41`；`125-140` | `running` 生成新 `uuid` 并置 `StatusId`；`completed` 若已 completed 则再生成新 `StatusId`（`:131-139`）。**`failed` 无分支**：`config.Status` 保持旧值 |
| `toolUsed` | `stepId`、`tool_id`、`tool_name`、`brief`、`status` 枚举 `todo/doing/done`、`params`（`mcp-scan/mcp_scan/utils/aig_logger.py:47-53`、`agent_scan:53-60`、`skill_scan:29-35`；PromptSecurity 无 `params`，`AIG-PromptSecurity/cli/aig_logger.py:40-45`） | `CmdToolUsed` `common/agent/parse_cmdline.go:43-50`；`141-148` | `CreateTool(content.ToolId, content.ToolId, statusString(content.Status), content.Brief, content.Brief, "", content.Params)`——`tool_name` 字段被忽略（`common/agent/agent.go:480`） |
| `actionLog` | `tool_id`、`tool_name`、`stepId`、`log`（`mcp-scan/mcp_scan/utils/aig_logger.py:57-61`、`agent_scan:63-68`、`skill_scan:39-43`、`prompt cli:47-51`） | `CmdActionLog` `common/agent/parse_cmdline.go:52-57`；`149-155` | `ToolUseLogCallback(tool_id, tool_name, stepId, log)` |
| `resultUpdate` | 三个扫描器直接传 dict（`mcp-scan/mcp_scan/utils/aig_logger.py:149-150`、`agent_scan:164-166`、`skill_scan:125-126`）；PromptSecurity 为 `msgType/content/status`（`AIG-PromptSecurity/cli/aig_logger.py:53-56`） | `map[string]interface{}` `common/agent/parse_cmdline.go:161-165`；`156-204` | 先把所有 task 置 `done`（`:157-160`），`upload=true` 时改写附件（见第 4 节），最后 `ResultCallback` |
| `error` | `msg`（`mcp-scan/mcp_scan/utils/aig_logger.py:65-66`、`agent_scan:71-73`、`skill_scan:47-48`、`prompt cli:134-135`） | `string(cmd.Content)` `common/agent/parse_cmdline.go:205-207` | 整段 `content` JSON 原文透传给 `ErrorCallback`，并非只取 `msg` |

时间戳由各 `_log` 写入：`mcp-scan/mcp_scan/utils/aig_logger.py:96-106`、`agent_scan:118-125`、`skill_scan:84-95`、`AIG-PromptSecurity/cli/aig_logger.py:117-125`。敏感串清洗仅 mcp/skill 做 `strip_surrogates`（`mcp-scan/mcp_scan/utils/aig_logger.py:102-105`、`skill-scan/skill_scan/utils/aig_logger.py:90-106`）。

## 4. resultUpdate 附件回传与 SkillTask 存量死路径

PromptSecurity 报告体由 `AIG-PromptSecurity/deepteam/red_teamer/red_teamer.py:1360-1380` 生成，字段 `results/total/score/jailbreak/attachment`；`AIG-PromptSecurity/cli/red_team_runner.py:249-258` 将每个模型的 `attachment` 改写为合并后的 `logs/attachment_*.csv` 路径，并在 `:274` 以 `resultUpdate(msgType="json", content=contents, ...)` 发出。Go 侧 `upload=true` 分支（`common/agent/parse_cmdline.go:166-203`）执行：

1. `json.Marshal(content["content"])` → `[]map[string]interface{}`（`:167-176`）；
2. 逐条取 `v["attachment"]`，空值跳过（`:178-182`）；
3. `utils.UploadFile(server, path.Join(rootDir, attachment.(string)))`（`:183`，契约见 [`task-server.md`](task-server.md)）；
4. 用 `info.Data.FileUrl` 覆盖 `v["attachment"]`（`:189`），重组后写回 `content["content"]`（`:192-202`）。

**存量死路径**：`SkillTask.Execute` 的 `transport` 在 `common/agent/skill_task.go:63-69` 两个分支都赋 `"code"`——`if len(files)>0 || strings.Contains(Content,"github.com")` 为真赋 `"code"`，否则也赋 `"code"`。因此后续 `else if transport == "url"`（`McpTask` 中对应 `common/agent/mcp_task.go:131-139,172-189`）在 skill-scan 中不存在：非 github 的普通 URL 会进入 `GitClone(params.Content, ...)`（`common/agent/skill_task.go:117-124`）并失败，URL 模式实际不可达。

## 5. 共变耦合与修改清单（Co-Change Playbook）

- 增加/重命名 argv Key → 同步 Go `Execute` 的 `argv = append(...)` 行与对应 Python `parse_args` 的 `add_argument`（`mcp-scan/mcp_scan/main.py:84-160`、`agent-scan/agent_scan/main.py:91-171`、`skill-scan/skill_scan/main.py:84-148`、`AIG-PromptSecurity/cli_run.py:51-89`）。
- 改 `status` 枚举 → 同步四份 Python `Literal[...]`、Go `CmdStatusUpdate` 解析（`common/agent/parse_cmdline.go:125-140`）与前端状态渲染。
- 改 `content` 内键名 → 同步 `parse_cmdline.go:31-62,101-208` 与 `AIG-PromptSecurity/cli/red_team_runner.py:249-274` 的 `attachment` 约定。
- 改目录/解释器发现 → 同步 `common/utils/runtime_paths.go:11-112` 及部署环境变量；参见 [`integrations/index.md`](../index.md)。
- 修 `SkillTask` 死路径时需同时补 `--server_url` argv 与 Python `skill_scan/main.py` 的对应参数，否则 URL 仍无法进入扫描器。
