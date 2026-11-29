---
kind: downstream-contract
scope: openai-compatible-llm-gateway
status: draft
origin: generated
source_paths: [common/utils/models/openai.go, common/utils/models/openai_stream_retry_test.go, common/websocket/model_api.go, common/agent/tasks.go, pkg/database/model.go, internal/mcp/plugins.go]
symbols: [OpenAI, NewOpenAI, clientOptions, Vaild, ChatStream, ChatResponse, ChatWithImage, GetTotalToken, ResetToken, ChatStreamEvent, AIModel]
upstream: [integrations/topology-and-mapping.md, architecture/data-and-adapter.md]
downstream: [integrations/index.md, integrations/downstream/task-server.md]
---

# OpenAI 兼容模型网关：请求组装、探针与流式重试契约

**边界**：本页只描述 Go 侧客户端 `common/utils/models/openai.go`。`[外部黑盒：本仓未包含服务端实现]`——被测 OpenAI 兼容端点由用户配置（`pkg/database/model.go:39-53`），其鉴权、限流、内容过滤行为不在本仓。模型凭据如何经 `dispatchTask` 下发，见 [`../topology-and-mapping.md`](../topology-and-mapping.md)。

## 1. 符号调用树与实例构造

- `AIModel` 接口仅暴露 `ChatStream`（`common/utils/models/openai.go:47-50`）。
- `NewOpenAI(key, model, url)`（`common/utils/models/openai.go:67-79`）：URL 为空时回退 `https://api.openai.com/`（`:68-70`），缺尾斜杠时补 `/`（`:71-73`）。
- 实际构造多为直接字面量：模型管理 API `common/websocket/model_api.go:323-330` 注入 `Key/Model/BaseUrl/ExtraHeaders/ExtraBody` 后 `Vaild`；AI 分析 `common/agent/tasks.go:137` 构造后 `ChatResponse`（`:433`）；MCP 插件 `internal/mcp/plugins.go:184,207` 消费 `ChatStream`。
- 模型表字段：`database.ModelParams` `pkg/database/model.go:28-36`；持久化 `database.Model` 的 `extra_headers`/`extra_body` 列 `pkg/database/model.go:51-53`。

## 2. 请求组装契约（clientOptions）

`clientOptions()`（`common/utils/models/openai.go:94-108`）返回 `[]option.RequestOption`，顺序固定、便于测试比对：

| 配置来源 | 选项构造 | 语义 | 权威行号 |
|---|---|---|---|
| `ai.BaseUrl` | `option.WithBaseURL` | 已归一化尾斜杠 | `common/utils/models/openai.go:96` |
| `ai.Key` | `option.WithAPIKey` | 作为 Bearer 凭据 | `common/utils/models/openai.go:97` |
| `buildHTTPClient()` | `option.WithHTTPClient` | TLS 关闭校验 | `common/utils/models/openai.go:98,83-91` |
| `ai.ExtraHeaders` | `option.WithHeader(key, value)` | 逐键随请求发送，如 `HTTP-Referer`、`X-Title`；键按字典序排列 | `common/utils/models/openai.go:101-103`、`common/utils/models/openai.go:110-118` |
| `ai.ExtraBody` | `option.WithJSONSet(key, value)` | 支持点号路径写成嵌套 JSON，如 `provider.order`、`stream_options.include_usage` | `common/utils/models/openai.go:104-106`、`common/utils/models/openai_stream_retry_test.go:324-326,340` |

安全权衡：`buildHTTPClient` 设 `InsecureSkipVerify: true`（`common/utils/models/openai.go:87`，注释 `#nosec G402`），使自签名/私服 CA 端点可用；这同时放弃服务端证书校验，属已知取舍。

## 3. Vaild 探针与空正文判定

`Vaild(ctx)`（`common/utils/models/openai.go:121-140`）是非流式健康探针：

| 项 | 固定值 / 判定 | 权威行号 |
|---|---|---|
| 消息 | `openai.UserMessage("only return '1'")` | `common/utils/models/openai.go:125` |
| 模型 | `ai.Model` | `common/utils/models/openai.go:127` |
| 随机种子 | `Seed: openai.Int(24)` | `common/utils/models/openai.go:128` |
| 传输错误 | 直接返回 `err` | `common/utils/models/openai.go:130-132` |
| 空 choices | `errors.New("no response")` | `common/utils/models/openai.go:133-135` |
| 空正文 | `errors.New("invalid response")` | `common/utils/models/openai.go:136-138` |

调用点在 `common/websocket/model_api.go:334`；注意 `dispatchTask` 里的同类探针被注释（`common/websocket/task_manager.go:304-310`），因此任务下发时不做可用性校验。同一「200 但 choices 为空即错误」约定也用于 `ChatWithImage`（`common/utils/models/openai.go:285-289`）与 `ChatWithImageByte`（`:316-320`）。

## 4. ChatStream 事件契约、重试上限与 token 计数

`ChatStreamEvent{Text, Err}`（`common/utils/models/openai.go:42-45`）：错误事件 `Text` 为空、失败时**只发一次**且随后关闭 channel（`common/utils/models/openai.go:158,161-168`）；正常完成直接关闭、不发错误事件。测试以 `collectStream` 固化「错误后无后续事件、错误事件不带文本」（`common/utils/models/openai_stream_retry_test.go:59-88,76-81`）。

| 机制 | 实现 | 权威行号 | 测试固化 |
|---|---|---|---|
| 重试上限 | `const maxRetries = 3` | `common/utils/models/openai.go:156,169` | `common/utils/models/openai_stream_retry_test.go:179-198` 期望恰好 3 次请求 |
| 退避 | `time.Duration(1<<attempt) * time.Second`，即 2s、4s；退避中响应 `ctx.Done()` | `common/utils/models/openai.go:170-179` | `common/utils/models/openai_stream_retry_test.go:241-273` |
| 零输出才重试 | 未发过非空 delta 时 `continue`；最后一次失败置 `terminalErr` | `common/utils/models/openai.go:189,216-232` | `common/utils/models/openai_stream_retry_test.go:129-160` |
| 部分输出后不重试 | `emitted=true` 时 mid-stream 失败直接终止，避免重放重复文本（#693） | `common/utils/models/openai.go:205-225` | `common/utils/models/openai_stream_retry_test.go:90-127` |
| 取消语义 | 发文本前检查 `ctx.Err()`；发送中选择 `ctx.Done()` 则关流并终止 | `common/utils/models/openai.go:180-183,198-204,212-215` | `common/utils/models/openai_stream_retry_test.go:200-239` |
| usage 收集 | `evt.Usage.TotalTokens > 0` 写入 `totalToken` | `common/utils/models/openai.go:192-195` | `common/utils/models/openai_stream_retry_test.go:316-356` |
| token 累计 | defer 中 `ai.UseToken += totalToken`（仅 `>0`） | `common/utils/models/openai.go:161-168` | `common/utils/models/openai_stream_retry_test.go:298-314` |
| 读取/清零 | `GetTotalToken()` / `ResetToken()` | `common/utils/models/openai.go:324-330` | `common/utils/models/openai_stream_retry_test.go:352-355` |

请求固定 `Seed: openai.Int(24)`（`common/utils/models/openai.go:186`）；usage 上报需调用方通过 `ExtraBody` 设置 `stream_options.include_usage`（`common/utils/models/openai_stream_retry_test.go:324-326,340`）。`ChatResponse`（`common/utils/models/openai.go:239-251`）累加 `Text`，遇 `Err` 返回「已收到的部分文本 + 错误」（测试 `common/utils/models/openai_stream_retry_test.go:275-296`）。图片输入走 base64 data URL（`common/utils/models/openai.go:267-270,297-301`）。

## 5. 共变耦合与修改清单（Co-Change Playbook）

- 改 `clientOptions`（`common/utils/models/openai.go:94-108`）→ 同步模型管理 API 构造（`common/websocket/model_api.go:323-330`）与 `ExtraBody` 点号路径测试。
- 改重试/退避常量或 `emitted` 判定 → 同步 `openai_stream_retry_test.go:94-127,129-198,241-273` 全部用例，防止回归 #693。
- 改 `ChatStreamEvent` → 同步全部消费者：`common/agent/tasks.go:433,532,586`、`common/runner/ai.go:152`、`internal/mcp/plugins.go:184,207`、`common/utils/models/openai.go:244-249`。
- 改空正文判定 → 同步 `Vaild`（`:133-138`）与图片分支（`:285-289,316-320`）。
- 改 TLS 策略需安全评审；当前 `InsecureSkipVerify` 影响所有外部模型端点，参见 [`integrations/index.md`](../index.md) 与 [`integrations/downstream/task-server.md`](task-server.md)。
