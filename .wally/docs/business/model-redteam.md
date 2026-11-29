---
kind: workflow
scope: wf-03-model-redteam-report
status: draft
origin: generated
source_paths: [common/websocket/api.go, common/agent/prompt_tasks.go, common/agent/parse_cmdline.go, common/utils/runtime_paths.go, common/utils/api.go, common/utils/utils.go, common/websocket/task_manager.go]
symbols: [SubmitTask, ModelRedteamReport.Execute, getDefaultEvalModel, GetEvaluationsDetail, RunCmdWithContext, ParseStdoutLine, UploadFile]
upstream: [business/index.md, overview/glossary.md, integrations/topology-and-mapping.md]
downstream: [integrations/downstream/python-scanners.md, integrations/downstream/llm-gateway.md]
---

# WF-03 Model-Redteam-Report：默认值归一化、场景串与报告附件回传

`ModelRedteamReport.Execute` 把评测参数展开为 `AIG-PromptSecurity/cli_run.py` 的 argv，是五个流程中唯一打开 `upload=true` 的流程。完整 argv 见 [`../integrations/downstream/python-scanners.md`](../integrations/downstream/python-scanners.md)，模型凭据来源见 [`../integrations/downstream/llm-gateway.md`](../integrations/downstream/llm-gateway.md)，入口总表见 [`index.md`](index.md)。

## 1. 触发入口与符号级条件调用树

- 入向：`common/websocket/api.go:448` case `model_redteam_report`；`params` 直接放入 `model` 数组、`eval_model`、`dataset`、`techniques`（`common/websocket/api.go:459-464`），`Content` 取 `req.Prompt`（`common/websocket/api.go:471`）。
- 服务端：`common/websocket/task_manager.go:158` `AddTaskApi` → `common/websocket/task_manager.go:257` `dispatchTask` → WS `task_assign`。
- 执行：`common/agent/prompt_tasks.go:66` `ModelRedteamReport.Execute` → 解包 `params`（`:67-82`）→ 默认值归一化（`:83-92`）→ 模型与评测模型 argv（`:97-116`）→ 互斥校验（`:122-128`）→ 场景串拼装（`:130-187`）→ `PlanUpdateCallback`（`:209`）。
- 评测模型回退：`common/agent/prompt_tasks.go:47-59` `getDefaultEvalModel` 读三环境变量；数据集下载 `common/utils/api.go:199` `GetEvaluationsDetail`。
- 子进程：`common/utils/runtime_paths.go:31` `ResolvePromptSecurityDir`、`common/utils/runtime_paths.go:35` `ResolveUvBin`，`common/utils/utils.go:480` `RunCmdWithContext` → `common/agent/parse_cmdline.go:86` `ParseStdoutLine`（`common/agent/prompt_tasks.go:219-221`，`upload=true`）。
- 出站：`common/websocket/task_manager.go:423` `HandleAgentEvent` → `common/websocket/task_manager.go:539` `handleEvent`；附件经 `common/agent/parse_cmdline.go:183` `UploadFile` 换 URL。

```mermaid
graph LR
  A["SubmitTask model_redteam_report"] --> B["ModelRedteamReport.Execute"]
  B --> C["默认值归一化 RandomSeed 与 NumPrompts"]
  C --> D{"环境变量齐全"}
  D -->|是| E["用 env 评测模型"]
  D -->|否| F["用请求体 eval_model"]
  E --> G{"prompt 与 data 互斥校验"}
  F --> G
  G --> H["Custom 或 MultiDataset 场景串"]
  H --> I["RunCmdWithContext cli_run.py"]
  I --> J["ParseStdoutLine upload=true"]
  J --> K["附件上传并推送 SSE"]
```

## 2. 默认值、环境变量优先与互斥 if/else 规则

| 判定点 | 条件（`path:line`） | 真分支 | 假分支 |
|---|---|---|---|
| 随机种子 | `param.Datasets.RandomSeed==0`（`common/agent/prompt_tasks.go:84-86`） | 置 `42` | 保留请求值 |
| 提示数 | `param.Datasets.NumPrompts==0`（`common/agent/prompt_tasks.go:87-89`） | 置 `-1` | 保留请求值 |
| 语言 | `request.Language==""`（`common/agent/prompt_tasks.go:90-92`） | 置 `zh` | 保留请求语言 |
| 模型并发 | `model.Limit==0`（`common/agent/prompt_tasks.go:97-100`） | 置 `1000` | 保留请求值 |
| 评测模型优先 | `getDefaultEvalModel()` 返回 `err==nil`（`common/agent/prompt_tasks.go:107-116`） | 用 `eval_base_url`/`eval_api_key`/`eval_model` 三环境变量 | 回退请求体 `param.EvalModel` 三元组 |
| 三变量完整性 | `baseUrl=="" or token=="" or model==""`（`common/agent/prompt_tasks.go:51-53`） | 返回 `env not set` | 返回 `ModelParams` 且 `Limit=1000`（`:58`） |
| prompt 与 data 共存 | `(len(DataFile)>0 or len(Attachments)>0) and Prompt!=""`（`common/agent/prompt_tasks.go:122-124`） | 返回 `prompt 和 data 不能同时使用` | 继续 |
| prompt 与 data 皆空 | `len(DataFile)==0 and len(Attachments)==0 and Prompt==""`（`common/agent/prompt_tasks.go:126-128`） | 返回 `prompt 和 data 不能同时为空` | 继续 |
| prompt 场景 | `len(param.Prompt)>0`（`common/agent/prompt_tasks.go:131-133`） | 追加 `Custom:prompt=` 串 | 不追加 |
| 附件场景 | `len(request.Attachments)>0`（`common/agent/prompt_tasks.go:134-161`） | 下载到 `uploads` 并追加 `MultiDataset:dataset_file=` 串 | 不追加 |
| promptColumn | `param.Datasets.PromptColumn!=""`（`common/agent/prompt_tasks.go:151-153`） | 场景串追加 `prompt_column=` | 不追加 |
| 内置数据集 | 遍历 `param.Datasets.DataFile`（`common/agent/prompt_tasks.go:163-179`） | `GetEvaluationsDetail` 下载后写 `os.TempDir()` 并追加 `MultiDataset` 串 | — |
| techniques | `len(param.Techniques)>0`（`common/agent/prompt_tasks.go:182-187`） | 追加请求 techniques | 追加 `Raw` |
| 任务标题语言 | lower(language) 等于 `zh` 或 `zh_CN`（`common/agent/prompt_tasks.go:200-204`） | 用中文标题 | 用英文标题 |

内置数据集文件名为 `dataName` 拼接 `time.Now().UnixMicro()` 与 `.json`，空格替换为下划线（`common/agent/prompt_tasks.go:165-166`）；`GetEvaluationsDetail` 通过 `GET /api/v1/knowledge/evaluations/` 加名称取数（`common/utils/api.go:199`）。

## 3. 场景串与中英文 taskTitles 差异

argv 固定前缀为 `run --no-project cli_run.py --async_mode`（`common/agent/prompt_tasks.go:93-95`）；模型循环逐条追加 `--model`/`--base_url`/`--api_key`/`--max_concurrent`（`common/agent/prompt_tasks.go:97-105`），评测模型追加 `--evaluate_model`/`--eval_base_url`/`--eval_api_key`（`common/agent/prompt_tasks.go:107-116`），再固定 `--techniques Raw`、`--choice serial`、`--lang`（`common/agent/prompt_tasks.go:118-120`）。场景串以 `--scenarios` 开头（`common/agent/prompt_tasks.go:130`），末尾再追加一次 `--choice parallel`（`common/agent/prompt_tasks.go:180`）与最终 `--techniques`（`common/agent/prompt_tasks.go:182-187`）。

| 语言 | 三步标题（`path:line`） |
|---|---|
| 中文 | 初始化越狱环境 / 执行模型安全评估 / 生成模型安全报告（`common/agent/prompt_tasks.go:189-193`） |
| 英文 | Pre-Jailbreak Parameter Parsing / Jailbreaking / Generating report（`common/agent/prompt_tasks.go:194-198`） |

## 4. 数值阈值表（逐字取自源码）

| 阈值 | 值 | 位置 |
|---|---|---|
| `RandomSeed` 默认 | `42` | `common/agent/prompt_tasks.go:85` |
| `NumPrompts` 默认 | `-1` | `common/agent/prompt_tasks.go:88` |
| `Limit` 默认 | `1000` | `common/agent/prompt_tasks.go:99` |
| `getDefaultEvalModel` 的 `Limit` | `1000` | `common/agent/prompt_tasks.go:58` |
| 默认 techniques | `Raw` | `common/agent/prompt_tasks.go:118`、`common/agent/prompt_tasks.go:186` |
| `--choice` 顺序 | `serial` 后 `parallel` | `common/agent/prompt_tasks.go:119`、`common/agent/prompt_tasks.go:180` |
| 默认语言 | `zh` | `common/agent/prompt_tasks.go:91` |
| 附件上传开关 | `true` | `common/agent/prompt_tasks.go:220` |

## 5. 状态机与报告附件回传

步骤状态 `todo/doing/done`（`common/agent/types.go:68-70`）由 `ParseStdoutLine` 推进；`resultUpdate` 先把所有步骤置 `done`（`common/agent/parse_cmdline.go:156-160`）。Session 侧终态由 `common/websocket/task_manager.go:478-494` 置 `done`。

`upload=true` 分支（`common/agent/parse_cmdline.go:166-203`）执行四步：

1. `json.Marshal(content["content"])` 再 `json.Unmarshal` 到 `[]map[string]interface{}`（`:167-176`）。
2. 逐条取 `v["attachment"]`，空值 `continue`（`:178-182`）。
3. `utils.UploadFile(server, path.Join(rootDir, attachment.(string)))`（`:183`），失败即 `return`（`:184-187`）。
4. 用 `info.Data.FileUrl` 覆盖 `v["attachment"]`（`:189`），重组回 `content["content"]`（`:192-202`），最后 `ResultCallback`（`:204`）。

回传契约见 [`../integrations/downstream/task-server.md`](../integrations/downstream/task-server.md)；`attachment` 键由 `PromptResults`/`PromptContent` 结构约定（`common/agent/parse_cmdline.go:69-84`）。

## 6. 幂等/并发/异常补偿表

| 维度 | 机制 | 实现位置 | 说明 |
|---|---|---|---|
| 幂等 | sessionId 重复拒绝 | `common/websocket/task_manager.go:159-163` | 不覆盖已有 Session |
| 互斥防御 | prompt 与 data 双向互斥校验 | `common/agent/prompt_tasks.go:122-128` | 执行前拦截，避免场景串歧义 |
| 路径穿越 | 附件路径必须落在 `uploads` 下 | `common/agent/prompt_tasks.go:144-149` | 非法路径直接报错 |
| 数据集文件名 | `UnixMicro` 后缀 + 空格替换 | `common/agent/prompt_tasks.go:165-166` | 降低同名冲突 |
| 下载失败 | 直接 `return err`，无重试 | `common/agent/prompt_tasks.go:154-158`、`common/utils/api.go:199` | HTTP 非 200 即报错 |
| 附件上传失败 | `return` 终止整条结果回传 | `common/agent/parse_cmdline.go:184-187` | 已上传附件不回滚 |
| 子进程生命周期 | `RunCmdWithContext` 整组 `SIGKILL`，`WaitDelay=5s` | `common/utils/utils.go:480-498` | 上下文取消即终止 |
| 终态过滤 | 终态 Session 忽略后续 Agent 事件 | `common/websocket/task_manager.go:701-712` | 避免重复落库 |

## 7. 共变耦合与修改清单（Co-Change Playbook）

- 改 `PromptSecurityTaskRequest.Datasets`（`common/websocket/api.go:99-103`）→ 同步执行端 `promptColumn` 读取（`common/agent/prompt_tasks.go:74`、`common/agent/prompt_tasks.go:151-153`）；当前 API 未声明该字段，无法透传。
- 改三环境变量（`common/agent/prompt_tasks.go:48-50`）→ 同步部署配置与请求体 `eval_model` 的优先级说明，参见 [`../integrations/downstream/llm-gateway.md`](../integrations/downstream/llm-gateway.md)。
- 改默认值 `42`/`-1`/`1000`（`common/agent/prompt_tasks.go:84-100`）→ 同步前端默认值与外部契约页维护的参数表，并复核 [`../overview/glossary.md`](../overview/glossary.md) 术语字典。
- 改 `MultiDataset` 串格式（`common/agent/prompt_tasks.go:150`、`common/agent/prompt_tasks.go:177`）→ 同步 `AIG-PromptSecurity/cli_run.py` 的 `--scenarios` 解析。
- 改 `attachment` 键名或上传开关（`common/agent/parse_cmdline.go:178-189`、`common/agent/prompt_tasks.go:220`）→ 同步 Python `red_team_runner.py` 的附件写入与 [`../integrations/downstream/python-scanners.md`](../integrations/downstream/python-scanners.md)。
- 改评测模型来源顺序（`common/agent/prompt_tasks.go:107-116`）→ 同步 `dispatchTask` 的 `eval_model_id` 替换（`common/websocket/task_manager.go:352-360`），避免两处优先级冲突。
