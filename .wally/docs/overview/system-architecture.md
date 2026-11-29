---
kind: panorama
scope: system-architecture
status: draft
origin: generated
source_paths: [cmd/cli/cmd/webserver.go, common/websocket/server.go, cmd/agent/main.go, common/agent/agent.go, common/websocket/task_manager.go, pkg/database/config.go, common/utils/runtime_paths.go]
symbols: [RunWebServer, main, NewTaskManager, InitDB, resolveRuntimeDir, RegisterTaskFunc]
upstream: [INDEX.md]
downstream: [architecture/index.md, integrations/index.md]
---

# 系统技术架构

A.I.G 是 **Go 服务端 + Go Agent 双进程 + Python 扫描子进程** 的分布式 AI 红队平台：webserver 以 Gin 暴露 REST/SSE/Swagger/静态 SPA，通过 WebSocket 把任务下发给注册进来的 Agent；Agent 以 `uv run` 拉起四类 Python 扫描器，并把 stdout 的 JSON 行事件回传服务端落库与 SSE 推送。在线请求路径与扫描执行路径彻底隔离，SQLite 是唯一共享状态。

## 1. 运行时分层与依赖拓扑

```mermaid
graph TB
    subgraph entry ["接入与触发层"]
        CLI["Cobra CLI / cmd/cli/cmd/root.go"]
        HTTP["Gin REST+SSE / server.go"]
        WS["Agent WS / agents/ws"]
    end
    subgraph orch ["编排与状态层"]
        TM["TaskManager / task_manager.go"]
        AM["AgentManager / agent.go"]
        DB["SQLite TaskStore+ModelStore"]
    end
    subgraph exec ["执行层"]
        AG["Agent 客户端 / common/agent/agent.go"]
        PY["Python 扫描子进程 / uv run"]
    end
    subgraph engine ["扫描引擎层"]
        FP["指纹 DSL+预探测 / fingerprints"]
        VUL["CVE 区间匹配 / vulstruct"]
        MCP["MCP 插件 / internal/mcp"]
    end
    CLI --> HTTP
    HTTP --> TM
    WS --> AM
    AM --> TM
    TM --> DB
    TM --> AG
    AG --> PY
    PY --> FP
    PY --> VUL
    PY --> MCP
```

| 架构层 | 包含目录 / 文件 | 核心职责 | 越界禁令（Agent 修改红线） |
|---|---|---|---|
| 接入与触发层 | `cmd/cli/cmd/root.go:29`、`common/websocket/server.go:47-347`、`cmd/agent/main.go:30-76` | Cobra 子命令注册、Gin 路由/静态资源/Swagger、Agent 进程启动与注册 | 禁止在 Handler 内直接拼装下游私有字典或裸 SQL；鉴权中间件目前只注入 `username`，不得假设存在真实权限校验 |
| 编排与状态层 | `common/websocket/task_manager.go:58-67`、`common/websocket/agent.go:79-85`、`pkg/database/task.go:82-86` | 任务状态机、round-robin 派发、WebSocket 连接管理、事件落库与 SSE 转发 | 状态字面量必须复用 `TaskStatus*` 常量；终态判定必须走 `isTerminalTaskStatus`（`common/websocket/task_manager.go:692`） |
| 执行层 | `common/agent/agent.go:74-88`、`common/agent/{mcp_task,prompt_tasks,agent_task,skill_task}.go` | `TaskInterface.Execute` 四/五实现、argv 拼装、子进程行回调、WS 事件上报 | 子进程参数必须走 `exec.CommandContext` + 固定 argv，禁止 `shell=True`；stdout 事件键名必须与 Python `aig_logger` 对齐 |
| 扫描引擎层 | `common/fingerprints/{parser,preload}`、`pkg/vulstruct`、`internal/mcp`、`common/runner/runner.go:419` | DSL 编译求值、HTTP 指纹预探测、CVE 版本区间匹配、MCP 插件审计、安全评分 | 引擎不得耦合 Gin/HTTP 框架对象；规则文件新增必须能被 `cmd/yamlcheck/main.go` 校验 |
| 存储与底座 | `pkg/database/config.go:59-78`、`pkg/httpx/httpx.go:37-45`、`common/utils/{api.go,runtime_paths.go}` | SQLite WAL/参数化查询、HTTP 重试、回连 webserver 的文件/评测集 API、Python 目录与 uv 解析 | 外部域名/凭据一律走配置项；token 不回显、不写日志（见 `maskParamsToken`，`common/websocket/task_manager.go:1542`） |

## 2. 进程启动装配与停机序列（Bootstrap Call Tree）

```text
cmd/cli/main.go:25 main()
  └─ cmd/cli/cmd/root.go:37 Execute() -> rootCmd.Execute() (Cobra: scan / webserver / api-checker)
       └─ cmd/cli/cmd/webserver.go:42 webserverCmd.Run
            ├─ common/websocket/server.go:47 RunWebServer(options)
            ├─ server.go:49 trpc.InitTrpc("./trpc_go.yaml") -> 控制台 info + 文件 debug 双 writer
            ├─ server.go:61 database.LoadConfigFromEnv() -> DB_PATH 默认 db/tasks.db
            ├─ server.go:62 database.InitDB() -> WAL + shared cache + ParameterizedQueries
            ├─ server.go:68 taskStore.Init() -> AutoMigrate + 索引
            ├─ server.go:74 modelStore.Init() / :80 AutoAddModels()
            ├─ server.go:82 apichecker.NewWithModelStore() -> :87 Register(r)（APICheckerURL 非空时）
            ├─ server.go:96 NewAgentManager() / :99 NewModelManager() / :111 NewSSEManager()
            ├─ server.go:113 NewTaskManager() -> :120 agentManager.SetTaskManager(taskManager)
            ├─ server.go:123 r.Group("/api/v1") -> 59 条路由 + Swagger + NoRoute
            └─ server.go:344 r.Run(options.WebServerAddr) -> 默认 127.0.0.1:8088

cmd/agent/main.go:30 main()
  ├─ :35 AIG_SERVER 兜底；:45 ws://<server>/api/v1/agents/ws
  ├─ :46 agent.NewAgent(AgentConfig{ServerURL, Info})
  ├─ :64-68 RegisterTaskFunc ×5（AIInfraScanAgent / McpTask / ModelRedteamReport / AgentTask / SkillTask）
  └─ :71 x.Start() -> common/agent/agent.go:98 连接/注册/收发循环；:75 x.Stop()
```

停机边界：服务端 `r.Run` 无显式优雅关闭钩子；Agent 侧 `x.Stop()` 断开 WS（`cmd/agent/main.go:75`），Python 子进程由 `common/utils/utils.go:480` `RunCmdWithContext` 的 `context.Context` 取消触发进程组清理。完整装配与停机细节见 [`architecture/webserver-api.md`](../architecture/webserver-api.md) 与 [`architecture/agent-worker.md`](../architecture/agent-worker.md)。

## 3. 跨切面工程机制速查表

| 机制维度 | 核心符号与源码锚点 | 全局实现规则 |
|---|---|---|
| 认证鉴权与租户隔离 | `setupIdentityMiddleware` (`common/websocket/server.go:384-397`) | 只从 `username` header 取值，空则 `public_user` 并写入 Gin context；**无密码/签名校验**，README 明确不得公网部署；数据按 `username` 过滤见 `pkg/database/task.go:373` `visibleSessionsQuery` |
| 并发、锁与线程卸载 | `TaskManager.mu` (`common/websocket/task_manager.go:59`)、`dispatchCounter` (`common/websocket/task_manager.go:66`)、`AgentConnection.stateMu` (`common/websocket/agent.go:67-77`)、`SSEManager` 连接表 (`common/websocket/sse_manager.go:42-46`) | round-robin 用 `atomic.AddUint64` 无锁选人；SSE 与 Agent 连接各自持锁；Python 子进程是天然卸载，不阻塞 Gin 请求线程 |
| 缓存与指纹失效 | `indexCache` (`common/fingerprints/preload/preload.go:83`)、`Rule.dslExp.cacheRegx` (`common/fingerprints/parser/synax.go:45`) | 指纹探测把 `GET /` 响应复用给所有 `Path=="/"` 规则；规则正则编译后缓存；知识库更新走 `git clone + 目录覆盖`（`common/websocket/update_api.go:197-260`），无细粒度缓存失效 |
| 异常到协议状态映射 | `SuccessResponse`/`ErrorResponse` (`common/websocket/types.go:88-98`)、`error` 事件分支 (`common/websocket/task_manager.go:472-477`) | 多数业务错误为 HTTP 200 + `status:1`；部分参数/权限校验返回真实 400/403/404/500（全表见 [`contracts/error-codes.md`](../contracts/error-codes.md)） |
| 外部边界与默认降级 | `resolveRuntimeDir` (`common/utils/runtime_paths.go:49-58`)、`ResolveUvBin` (`common/utils/runtime_paths.go:35-47`)、`LoadConfigFromEnv` (`pkg/database/config.go:46-56`) | 目录按「环境变量 → `/app/<dir>` → 工作目录/可执行文件目录 8 级向上」探测；uv 按「环境变量 → PATH → `/usr/local/bin/uv`」；均未配置则返回明确错误而非静默降级 |

## 4. 配置、数据与安全基线

- **配置入口分散但可枚举**：Go 侧 19 个环境变量读取点、容器注入 7 个、Python/API Checker 22 个，全集与覆盖优先级见 [`contracts/configuration.md`](../contracts/configuration.md)。
- **持久化目录契约**：`data/{fingerprints,vuln,vuln_en,mcp,eval,agents}`、`db/tasks.db`、`uploads/`、`logs/trpc.log`、`/api-checker-data`，卷映射与安全边界见 [`operations/deployment-and-runtime.md`](../operations/deployment-and-runtime.md)。
- **不变量**：模型 token 不进日志（`pkg/database/config.go:37-48` 关闭参数插值 + `ParameterizedQueries: true`），列表返回前脱敏（`common/websocket/task_manager.go:1542-1563`），所有 SQL 走 GORM 参数化；静态路径穿越由 `common/websocket/server.go:127-131` 与 `common/websocket/task_manager.go:928-951` 双重拦截。
