---
kind: component
scope: data-and-adapter
status: draft
origin: generated
source_paths: [pkg/database/config.go, pkg/database/task.go, pkg/database/model.go, pkg/database/agent.go, pkg/httpx/options.go, pkg/httpx/httpx.go, pkg/httpx/httputil.go, common/utils/api.go, common/utils/runtime_paths.go, common/utils/utils.go, common/utils/models/openai.go, common/middleware/trpc.go, common/middleware/request_logger.go]
symbols: [InitDB, LoadConfigFromEnv, TaskStore, Session, TaskMessage, ModelStore, ModelParams, AgentStore, HTTPX, NewHttpx, NewOpenAI, GetJsonString, resolveRuntimeDir, RunCmdWithContext, TrpcMiddleware, RequestLoggerMiddleware]
upstream: [INDEX.md, overview/system-architecture.md, architecture/webserver-api.md, architecture/agent-worker.md]
downstream: [integrations/topology-and-mapping.md, integrations/downstream/task-server.md, integrations/downstream/llm-gateway.md, contracts/configuration.md, operations/deployment-and-runtime.md]
---

# 存储/缓存/传输底座

本页只描述底座：SQLite 连接与表结构、HTTP 客户端、运行时路径解析、子进程执行、LLM 客户端与日志中间件。各具体下游的请求/响应字典不在本页，分别见 [任务服务端](../integrations/downstream/task-server.md)、[LLM 网关](../integrations/downstream/llm-gateway.md) 与 [拓扑与映射](../integrations/topology-and-mapping.md)。服务端如何装配这些对象见 [Gin API 接入组件](webserver-api.md)。

```mermaid
flowchart TB
  A["GORM SQLite WAL 共享缓存"] --> B["TaskStore Session TaskMessage"]
  A --> C["ModelStore Model 与 ModelParams"]
  A --> D["AgentStore Agent"]
  E["HTTPX 重试与编码探测"] --> F["指纹探测与远程知识库"]
  G["HTTP 客户端 30 秒头超时"] --> F
  H["resolveRuntimeDir 八级向上"] --> I["RunCmdWithContext 行回调"]
  J["OpenAI 客户端关闭 TLS 校验"] --> K["LLM 流式与重试"]
  subgraph "存储层"
    A
    B
    C
    D
  end
  subgraph "传输与执行层"
    E
    F
    G
    H
    I
  end
  subgraph "模型层"
    J
    K
  end
```

## 1. SQLite 连接底座与防 token 泄漏

`LoadConfigFromEnv`（`pkg/database/config.go:46-56`）默认路径 `db/tasks.db`，可用 `DB_PATH` 覆盖（`:51-53`）。`InitDB`（`pkg/database/config.go:59-93`）先 `os.MkdirAll(dir, 0755)`（`:62`），再构造带以下参数的 GORM logger 与 DSN：

| 配置项 | 真实值 | 理由/效果 | 源码锚点 |
|---|---|---|---|
| `SlowThreshold` | `time.Second` | 超过 1 秒记 Warn | `pkg/database/config.go:73` |
| `LogLevel` | `gormlogger.Warn` | 不记普通 SQL | `pkg/database/config.go:74` |
| `ParameterizedQueries` | `true` | 绑定参数不展开成明文，防止 token / extra_headers 落日志 | `pkg/database/config.go:66-76` |
| DSN | `?_journal=WAL&_timeout=5000&cache=shared` | WAL + 共享缓存 + 5 秒锁等待 | `pkg/database/config.go:78` |
| `SetMaxIdleConns` | `1000` | 连接池上限 | `pkg/database/config.go:89` |
| `SetMaxOpenConns` | `1000` | 连接池上限 | `pkg/database/config.go:90` |

源码注释明确解释了 `ParameterizedQueries: true` 的动机：`models` 表存有 token 与 `extra_headers`，一次失败的 UPDATE 或慢查询就可能把绑定参数展开写进日志（`pkg/database/config.go:66-69`）。`sqlite.Open` 失败走 `gologger.Fatalln`（`:79-81`），`db.DB()` 失败则 `panic`（`:82-86`）。`DB_PATH` 与容器卷 `/app/db` 的对应关系见 [部署与运行](../operations/deployment-and-runtime.md)。

## 2. 表结构、索引与 GORM 特例

`TaskStore.Init`（`pkg/database/task.go:100-105`）自动迁移 `User` / `Session` / `TaskMessage` 并建 5 个索引；`ModelStore.Init`（`pkg/database/model.go:69-76`）迁移 `Model` 并建 1 个；`AgentStore.Init`（`pkg/database/agent.go:51-54`）迁移 `Agent`。

| 表 / 结构体 | 关键字段与列 | 索引 | 源码锚点 |
|---|---|---|---|
| `User` | `user_id` 主键，`username`/`email` 唯一非空，`is_active`/`first_login` 默认 true | 唯一索引由 tag 生成 | `pkg/database/task.go:35-43` |
| `Session` | `id` 主键即 sessionId；`status` 默认 `'todo'`；`assigned_agent`；`params`/`attachments` 为 `datatypes.JSON`；`contry_iso_code` 列名拼写如此；`share` 默认 false | `idx_sessions_username_created`、`idx_sessions_username_tasktype`、`idx_sessions_status` | `pkg/database/task.go:45-66`、`:111-113` |
| `TaskMessage` | `id` 主键；`session_id`；`type`；`event_data` JSON；`timestamp`/`created_at` 为毫秒 | `idx_taskmessages_session_timestamp`、`idx_taskmessages_session_type` | `pkg/database/task.go:68-79`、`:115-116` |
| `Model` | `model_id` 主键；`token`；`base_url`；`extra_headers`/`extra_body` 用 `serializer:json`；`Default` 用 `gorm:"-"` 不落库 | `idx_models_username_created` | `pkg/database/model.go:39-57`、`:75` |
| `Agent` | `id` 主键；`capabilities` JSON；`last_seen`；`online` 默认 false | 无显式索引 | `pkg/database/agent.go:28-40` |

可见性查询是权限事实来源：`visibleSessionsQuery` 对 `public_user` 或空用户名返回 `username = public_user OR username = demo-test OR share = true`，对其他用户返回 `username = 当前用户名 OR username = demo-test`（`pkg/database/task.go:373-390`）。`publicUserUsername = "public_user"`、`demoTestUsername = "demo-test"` 定义在 `pkg/database/task.go:30-33`。这与 Web 层「header 取 username 不鉴权」配合后的实际效果是：会话可见范围由 header 值决定，详见 [Gin API 接入组件](webserver-api.md)。

两个 GORM 特例需要写在共变清单里：

- `UpdateModel` 对 `extra_headers` / `extra_body` 不能用 map 形式的 `Updates`，驱动会报 `unsupported type map[string]interface {}`；代码改用 `struct + Select(selected)` 写入，空 map 也能清空字段（`pkg/database/model.go:137-171`）。
- `ModelParams{BaseUrl, Token, Model, Limit, ExtraHeaders, ExtraBody}`（`pkg/database/model.go:28-36`）是分发给 Agent 的投影结构；`dispatchTask` 把它写进 `enhancedParams["model"]`，链路见 [任务编排与 Agent 执行端](agent-worker.md)。

`AutoAddModels`（`pkg/database/model.go:205-229`）在 `models` 表为空且 `MODEL` / `TOKEN` / `BASE_URL` 三个环境变量都非空时插入 `model_id = "system_default"`、`username = ""` 的记录；这是模型默认值的唯一自动注入点。`ResetRunningTasks`（`pkg/database/task.go:92-97`）把 `doing`/`failed` 批量改为 `error`，是服务重启后的状态收敛点。

## 3. HTTP 传输底座：HTTPX 与编码探测

`HTTPOptions`（`pkg/httpx/options.go:29-37`）有 `Timeout`、`RetryMax`、`FollowRedirects`、`HTTPProxy`、`Unsafe`、`DefaultUserAgent`、`Dialer`、`CustomHeaders` 八个字段。`NewHttpx`（`pkg/httpx/httpx.go:45-106`）的关键行为：

| 环节 | 精确实现 | 源码锚点 |
|---|---|---|
| 重试基线 | `retryablehttp.DefaultOptionsSpraying`，再覆盖 `Timeout` 与 `RetryMax` | `pkg/httpx/httpx.go:49-51` |
| 重定向 | 默认 `CheckRedirect` 返回 `http.ErrUseLastResponse` 即不跟随；`FollowRedirects` 为真时置 nil | `pkg/httpx/httpx.go:53-61` |
| 主传输 | `MaxIdleConnsPerHost: -1`、`DisableKeepAlives: true`、`InsecureSkipVerify: true` | `pkg/httpx/httpx.go:63-69` |
| 代理 | `HTTPProxy` 非空时 `url.Parse` 后 `http.ProxyURL(proxyURL)` | `pkg/httpx/httpx.go:74-80` |
| 第二客户端 | `http2.Transport`，`AllowHTTP: true`，同样关闭 TLS 校验 | `pkg/httpx/httpx.go:88-96` |
| 自定义头 | `strings.SplitN(item, ":", 2)`，只接受恰好两段 | `pkg/httpx/httpx.go:98-104` |

`do`（`pkg/httpx/httpx.go:109-165`）读取响应体时对 101 Switching Protocols 跳过读 body（`:121-127`），随后做编码探测：Content-Type 含 `charset=GB2312` 或 body 内 `<meta charset=gb2312|gbk>` 时调用 `Decodegbk`（`:136-156`），再 `ExtractTitle` 与 `utf8.RuneCountInString` 统计长度（`:159-161`）。`Unsafe` 为真时 `getResponse` 改走 `rawhttp.DoRaw`（`:168-183`）。`httputil.go` 提供 `DumpRequest` / `DumpResponse` / `DumpRequestRaw` / `ParseRequest`，后者在 `unsafe == false` 时跳过 `content-length` 并 trim 键值（`pkg/httpx/httputil.go:52-177`）。

面向任务服务端的小 HTTP 客户端定义在 `common/utils/api.go:37-43`：`responseHeaderTimeout = 30 * time.Second`（`common/utils/api.go:40`），`requestTimeout = 2 * time.Minute`（`:42`）；`newTransferClient` 只设头超时、无整体超时以便大文件传输（`:45-57`），`newAPIClient` 再加整体超时（`:59-64`）。`DownloadFile` / `UploadFile` 固定携带 `X-APIKey: zhuque`（`:88`、`:168`），并请求 `/api/v1/app/tasks/...` 与 `/api/v1/knowledge/...` 路径（`:83`、`:161`、`:200`、`:246`）。这些路径的请求/响应字典见 [任务服务端](../integrations/downstream/task-server.md)，本页不展开。

## 4. 运行时路径解析与子进程执行

`resolveRuntimeDir(envName, containerPath, relativePath)`（`common/utils/runtime_paths.go:49-58`）按 `collectRuntimeDirCandidates` 生成的有序候选表逐个 `os.Stat`，命中第一个目录即返回。候选顺序由 `collectRuntimeDirCandidates`（`:71-112`）决定：环境变量值 → 容器绝对路径 → 对每个搜索基点向上遍历 **8 级**（`:101`）。搜索基点为当前工作目录与可执行文件所在目录（`runtimeSearchBases`，`:60-69`），并通过 `seen` map 去重（`:73-89`）。四个解析入口对应四个环境变量：`AIG_AGENT_SCAN_DIR` / `AIG_MCP_SCAN_DIR` / `AIG_SKILL_SCAN_DIR` / `AIG_PROMPT_SECURITY_DIR`（`:11-33`）；`ResolveUvBin` 另走 `AIG_UV_BIN` → `LookPath("uv")` → `/usr/local/bin/uv` 三级（`:35-47`）。

`RunCmdWithContext(ctx, dir, name, arg, callback)`（`common/utils/utils.go:480`）是 Python 子进程统一出口：

| 特性 | 实现 | 源码锚点 |
|---|---|---|
| 进程组 | `setProcessGroup(cmd)`，`cmd.Cancel` 调 `killProcessGroup` + `Process.Kill`，保证 uv 派生的 Python 不留孤儿 | `common/utils/utils.go:483-491` |
| 等待宽限 | `cmd.WaitDelay = 5 * time.Second` | `common/utils/utils.go:492` |
| 输出合并 | `cmd.Stderr = cmd.Stdout` | `common/utils/utils.go:504` |
| 行缓冲 | `bufio.Scanner`，`Buffer(buf, maxCapacity)`，注释写 1MB 但常量是 `1024 * 1024 * 10`（10MB） | `common/utils/utils.go:512-519` |
| 行回调 | 每扫到一行调用 `callback(line)` | `common/utils/utils.go:524-527` |
| 正常关闭 | `file already closed` / `broken pipe` 视为 nil | `common/utils/utils.go:529-534` |
| 错误优先级 | `context.Canceled` → 读取错误 → 命令错误 | `common/utils/utils.go:541-548` |

`GetJsonString`（`common/utils/models/openai.go:332-338`）从模型输出中截取首个 JSON 代码围栏内容，找不到原样返回；它在 AI 报告解析点被调用（`common/agent/tasks.go:444`）。其他底座工具：`FaviconHash`（`common/utils/utils.go:78`）、`ScanDir`（`:89`）、`IsDir`（`:132`）、`GetMiddleText`（`:194`）。

## 5. LLM 客户端底座与日志中间件

`OpenAI`（`common/utils/models/openai.go:52-65`）保存 `Key` / `BaseUrl` / `Model` / `UseToken` 与两个扩展字段。`NewOpenAI`（`:67-79`）在 URL 为空时用 `https://api.openai.com/`，并补齐尾部 `/`。`clientOptions`（`:94-108`）组装 `WithBaseURL` / `WithAPIKey` / `WithHTTPClient`，再按字典序注入 `ExtraHeaders`（`option.WithHeader`）与 `ExtraBody`（`option.WithJSONSet`）；后者键支持点号路径，例如 `provider.order` 会写成嵌套字段以适配 OpenRouter（`common/utils/models/openai.go:61-63`、`:104-106`）。`buildHTTPClient`（`:83-91`）显式 `InsecureSkipVerify: true`，允许自签/私有 CA 的自建端点——这是底座层面的风险接受，落到具体网关配置见 [LLM 网关](../integrations/downstream/llm-gateway.md)。

`ChatStream`（`common/utils/models/openai.go:141-237`）的精确契约：`maxRetries = 3`（`:156`），退避 `1<<attempt` 秒即 2s / 4s（`:171`），token 累计写回 `UseToken`（`:159-168`），流结束后若已有增量输出则中途错误**不重试**，避免内容重复（`:216-225`）。`Vaild`（`:121-140`）用固定 `Seed: 24` 发一条 `only return '1'` 探活。

日志侧两个中间件当前都未挂载：`TrpcMiddleware`（`common/middleware/trpc.go:30-56`）生成 uuid `trace_id` 写入 gin 上下文并记录耗时，`getClientIP` 按 `X-Real-IP` → `X-Forwarded-For` → `ClientIP` 取值（`:58-72`）；`RequestLoggerMiddleware`（`common/middleware/request_logger.go:33-118`）记录方法、路径、查询、客户端 IP、UA、用户名，并对 POST/PUT/PATCH 读 body（`:139-141`），非 JSON 超 1000 字符截断（`:95-99`）。敏感头过滤列表为 `authorization` / `cookie` / `x-api-key` / `x-auth-token` / `password` / `token`（`:143-161`）。但 `RunWebServer` 中两行 `r.Use(...)` 均被注释（`common/websocket/server.go:56-57`），所以真实请求不会记录 body；真正的密钥泄漏防线是 GORM 的 `ParameterizedQueries: true`（`pkg/database/config.go:75`）。

## 共变耦合与修改清单（Co-Change Playbook）

| 变更动作 | 必须同改的协同点 | 依据 |
|---|---|---|
| 改 `DB_PATH` 默认值或 DSN | 容器卷 `/app/db`、启动脚本、`ResetRunningTasks` 的重启语义 | `pkg/database/config.go:48`、`:78`、`pkg/database/task.go:92` |
| 新增 `Session` / `TaskMessage` 字段 | `TaskStore.Init` 的 `AutoMigrate`、索引列表、`StoreEvent` 的 JSON 序列化、前端事件渲染 | `pkg/database/task.go:45-79`、`:100-125`、`:302-319` |
| 改 `Model` 的 map 字段序列化 | `UpdateModel` 的 `Select` 分支、`dispatchTask` 的 `ModelParams` 投影、`OpenAI.clientOptions` 的注入方式 | `pkg/database/model.go:51-53`、`:137-171`、`common/utils/models/openai.go:101-106` |
| 改 `HTTPX` 重试或 TLS 策略 | 指纹探测的 10 并发、MCP 的 10 秒超时、远程知识库加载三处共用同一底座 | `pkg/httpx/httpx.go:49-96`、`common/runner/runner.go:312`、`internal/mcp/scanner.go:224` |
| 改 `resolveRuntimeDir` 搜索级数或环境变量名 | 四个 `Resolve*` 入口、Dockerfile 中的 `AIG_*` 环境变量、部署文档 | `common/utils/runtime_paths.go:11-33`、`:101` |
| 改 `RunCmdWithContext` 行缓冲或进程组清理 | `ParseStdoutLine` 的单行 JSON 约定、任务取消后的孤儿进程防护、超长报告行处理 | `common/utils/utils.go:480-548`、`common/agent/parse_cmdline.go:86` |
| 启用 `TrpcMiddleware` / `RequestLoggerMiddleware` | `getTraceID` 不再恒为 `unknown`；复核敏感头过滤与 `ParameterizedQueries` 双重防线 | `common/websocket/server.go:56-57`、`common/middleware/request_logger.go:143-161` |
| 改 `ExtraBody` 点号路径语义 | OpenRouter 等下游的路由参数模板、`NewOpenAI` 与模型表的 YAML 导入导出 | `common/utils/models/openai.go:61-63`、`pkg/database/model.go:53` |
