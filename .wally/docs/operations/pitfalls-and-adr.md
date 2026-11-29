---
kind: operations
scope: pitfalls-and-adr
status: draft
origin: generated
source_paths: [common/websocket/task_manager.go, common/websocket/server.go, common/websocket/websocket.go, common/websocket/agent.go, common/agent/agent.go, pkg/database/config.go, pkg/database/agent.go, internal/options/options.go, cmd/cli/cmd/scan.go, common/agent/skill_task.go, common/agent/parse_cmdline.go, common/runner/runner.go, agent-scan/agent_scan/main.py, skill-scan/skill_scan/main.py, skill-scan/skill_scan/utils/aig_logger.py, Dockerfile]
symbols: [TaskManager, AddTask, AddTaskApi, dispatchTask, shouldIgnoreAgentEvent, maskParamsToken, handleEvent, normalizeSeverity, NewWSServer, NewAgentStore, ParseOptions, ParseStdoutLine]
upstream: [operations/runbook-and-observability.md, overview/glossary.md]
downstream: [operations/boundary.md, architecture/agent-worker.md]
---

# 架构决策记录与高危雷区

本页记录「为什么这样实现」的 ADR 与「注释和行为不一致」的高危雷区，并列出存量未挂载的死代码及其**当前真正生效入口**。所有结论都锚定到具体 `路径:行`；排障信号见 [`./runbook-and-observability.md`](./runbook-and-observability.md)，边界清单见 [`./boundary.md`](./boundary.md)。

## 1. 架构决策记录（ADR）

| 编号 | 决策 | 动机与证据 | 代价/约束 | 锚点 |
|---|---|---|---|---|
| ADR-1 | Server-Agent 通过 WebSocket 分发任务，Agent 不直连模型或数据库 | Webserver 用 `AgentManager` 选人、`dispatchTask` 下发 `task_assign`，Agent 经同一连接回传事件；模型凭据在服务端注入 `model` 对象后再下发 | Agent 离线即无法分发；需心跳维持在线判定 | `common/websocket/server.go:279`、`common/websocket/task_manager.go:257-394`、`common/websocket/agent.go:67` |
| ADR-2 | SQLite 启用 WAL + 参数化查询，防止 token 泄漏 | DSN 带 `_journal=WAL&_timeout=5000&cache=shared`；GORM logger 设 `ParameterizedQueries: true`，注释明确指出 `models` 表含 token 与 `extra_headers`，默认日志会展开绑定参数为明文 | 共享缓存 + WAL 依赖文件系统语义；不得改回默认 logger | `pkg/database/config.go:66-78` |
| ADR-3 | 前端由 `embed.FS` 编入二进制，无独立前端构建步骤 | `//go:embed static/*` 定义 `staticFS`；镜像构建阶段先把 `frontend/dist` 覆盖到 `common/websocket/static/`，再执行 Go 构建；`Dockerfile_Agent` 无前端阶段 | 更新前端必须重建 Go 二进制/镜像；fallback 只认 `static/index.html` | `common/websocket/server.go:44-45`、`Dockerfile:35-36`、`common/websocket/server.go:358-381` |
| ADR-4 | Python 子进程以 stdout 的 JSON 行作为跨语言契约 | `CmdContent` 只有 `type` 与 `content` 两个字段；Go 用 `ParseStdoutLine` 解析，非 JSON 行直接打印；Go 侧回调转成 WS/SSE 事件 | 扫描器必须在集成模式下保持每行合法 JSON；stderr 也被合并进 stdout | `common/agent/parse_cmdline.go:59-62`、`common/agent/parse_cmdline.go:86-100`、`common/utils/utils.go:507` |
| ADR-5 | 扫描器保留 `--aig-mode` 与 standalone 双模（顶点发现/入口模式判定） | agent-scan 与 skill-scan 在 argparse 定义 `--aig-mode`；开启时输出结构化 JSON，关闭时走人类可读输出或 SARIF；Go 后端调用时自动加该开关 | 两种输出格式必须分别验证；standalone 用户不应手动开启 | `agent-scan/agent_scan/main.py:155`、`agent-scan/agent_scan/main.py:178-179`、`agent-scan/agent_scan/main.py:220`、`skill-scan/skill_scan/main.py:132`、`skill-scan/skill_scan/main.py:155-158`、`skill-scan/skill_scan/main.py:216`、`skill-scan/skill_scan/utils/aig_logger.py:62` |

ADR-4 与 ADR-5 是同一契约的两面：`--aig-mode` 决定 stdout 是否为结构化 JSON，`ParseStdoutLine` 决定这些行能否变成前端事件。

## 2. 高危雷区表

| 编号 | 雷区（注释/命名与实际行为不符） | 实际行为 | 锚点 | 安全操作 |
|---|---|---|---|---|
| H-1 | `AddTask` 注释称「预存任务到数据库（状态为 todo）」 | 实际赋值为 `Status: TaskStatusDoing`；而 `AddTaskApi` 同位置才用 `TaskStatusTodo` | `common/websocket/task_manager.go:99-112`、`common/websocket/task_manager.go:165-178` | 判断任务是否「未开始」不能只看 `AddTask` 路径的注释 |
| H-2 | `AddTask` 中 `time.Sleep(500 * time.Millisecond) // 每50ms检查一次` | 实际间隔 500ms，是注释的 10 倍；总等待仍是 100 秒 | `common/websocket/task_manager.go:122-130` | 以 100 秒超时为准做前端等待设计，别按 50ms 估算轮询次数 |
| H-3 | `AddTaskApi` 注释「直接发送给 Agent（简化：无重试，无额外健康检查）」 | 确实只做一次 `WriteJSON`，失败即返回错误，不回退、不重选 Agent | `common/websocket/task_manager.go:214-224` | 失败后由调用方重试；不要假设服务端有补偿 |
| H-4 | `dispatchTask` 构造 `Timeout: 3600`，但执行侧 `context.WithTimeout` 被注释掉 | `AddTaskApi` 同样写 `Timeout: 3600`；Agent 收到后 `if task.Timeout > 0` 分支里真正的 `context.WithTimeout` 是注释，`taskCtx` 仍来自 `context.WithCancel` | `common/websocket/task_manager.go:391`、`common/websocket/task_manager.go:209`、`common/agent/agent.go:247-251` | 3600 秒**不是**硬超时；终止依赖 `terminate` 消息或手动 cancel |
| H-5 | `shouldIgnoreAgentEvent` 对终态任务一律忽略 | `isTerminalTaskStatus` 覆盖 `done`/`error`/`terminated`；终态后到达的结果、状态事件在 `HandleAgentEvent` 入口被丢弃 | `common/websocket/task_manager.go:692-712`、`common/websocket/task_manager.go:426-429` | 终态后的迟到结果不会覆盖前端；以事件表回溯 |
| H-6 | `handleEvent` 推送失败只记日志 | 事件先 `StoreEvent` 落库，再 `SendEvent`；连接不存在时仅 `Debugf`，**不补推、不重连** | `common/websocket/task_manager.go:548-565`、`common/websocket/sse_manager.go:166-178` | 断线期间的前端缺失不是丢库，重连后需主动按 `status` 接口取历史 |
| H-7 | `maskParamsToken` 显式脱敏 | 任务列表返回前把 `model`/`eval_model` 下 `token` 改为 `********`，同时支持单个对象和列表 | `common/websocket/task_manager.go:1428`、`common/websocket/task_manager.go:1542-1563` | 新增模型字段时须同步加入脱敏，避免绕过 |
| H-8 | 静态资源 fallback 只设置 `Content-Type`，未设置 `Cache-Control` | `assetPath` 读失败时回退 `static/index.html`，仅 `c.Header("Content-Type", "text/html")` 后 `c.Data` | `common/websocket/server.go:358-381` | 前端发版后浏览器可能缓存旧 HTML；排查时先强制刷新 |
| H-9 | `normalizeSeverity` 把 unknown 归到默认分支，而计分把 unknown 当 low 扣 10 分 | `normalizeSeverity` 的 `default` 返回 `SeverityUnknown`；`CalcSecScore` 中 `default: low++`，扣分公式 `high*70 + middle*30 + low*10`，故未知严重度按 10 分扣 | `common/runner/runner.go:747-759`、`common/runner/runner.go:765-787` | 新增严重度别名必须同时改 `yamlcheck.isValidSeverity`、`normalizeSeverity` 与计分分桶 |

H-4 尤其危险：`Timeout: 3600` 会被误读为「一小时自动结束」，实际只是下发的一个字段。

## 3. 存量未挂载死代码表

这些符号**仍在源码中**，但没有任何生产入口调用；修改它们不会改变现有行为，须改「当前真正生效入口」。

| 死代码符号 | 定义位置 | 为什么未被挂载（检索结论） | 当前真正生效入口 |
|---|---|---|---|
| `NewWSServer` / `HandleAIInfraWS` | `common/websocket/websocket.go:48` | 全仓除定义处注释外无调用点；生产 WS 路由走 Gin 的 `HandleAgentWebSocket` | `RunWebServer`（`common/websocket/server.go:47`）注册 `v1.GET("/agents/ws", agentManager.HandleAgentWebSocket())`（`common/websocket/server.go:279`） |
| `NewAgentStore` | `pkg/database/agent.go:47` | 全仓除定义处注释外无调用点；Agent 在线状态不落库，靠内存连接对象判定 | `AgentConnection`（`common/websocket/agent.go:67`）与 `GetAvailableAgents` 按 `isActive` 选人；注册消息走 `common/websocket/agent.go:41` 的 `WSMsgTypeRegister` |
| `ParseOptions` | `internal/options/options.go:68` | 旧 `flag` 包入口，无生产调用；CLI 已迁到 cobra | `cmd/cli/cmd/scan.go:100-113` 的 `scanCmd.Flags()` 系列（如 `--fps`、`--vul`、`--limit`） |
| `--ai` / `--hunyuan-token` / `--deepseek-token` | `cmd/cli/cmd/scan.go:111-113` | 三个 flag 已定义并绑定变量，但全仓无消费点；不会触发任何 AI 分析 | 模型通过 `model_id` 参数在 `dispatchTask` 中查库并注入完整 `model` 对象（`common/websocket/task_manager.go:288-331`） |
| skill-scan 的 URL 分支 | `common/agent/skill_task.go:63-69` | `if` 与 `else` 都把 `transport` 赋成 `"code"`，URL 分支实际不可达 | code 模式：以 `uploads` 为临时目录处理附件（`common/agent/skill_task.go:77`） |

检索方法：对符号名做全仓 Go 文件 grep，排除函数定义行后若无结果即判为未挂载；对 flag 变量 `scanAIAnalysis`/`scanAIHunyuanToken`/`scanAIDeepSeekToken` 同样检索其引用点。

## 4. 修改安全准则

| 场景 | 必做 | 依据 |
|---|---|---|
| 动任务状态机 | 同时核对两条入口的赋值与终态拦截 | H-1、H-5 |
| 动事件推送 | 保持「先落库、后推送」顺序，不可调换 | H-6 |
| 动模型/凭据展示 | 扩展脱敏函数并补单测 | H-7、ADR-2 |
| 动 Python 集成 | 同时验证 `--aig-mode` 开与关两种输出 | ADR-4、ADR-5 |
| 清理死代码 | 先确认无外部集成依赖，再按生效入口迁移 | 第 3 节 |

## 5. 共变耦合与修改清单

| 变更项 | 必须同步核对 | 验证动作 | 风险 |
|---|---|---|---|
| 新增严重度取值 | `cmd/yamlcheck/main.go:163-172`、`common/runner/runner.go:747-759`、计分函数 `common/runner/runner.go:765-787` | 用 `go test ./cmd/yamlcheck ./common/runner/...` 验证 | 规则通过校验但评分归错桶 |
| 修改任务下发字段 | `common/websocket/task_manager.go:200-224`、`common/websocket/task_manager.go:382-419`、`common/agent/agent.go:241-259` | 端到端提交一个任务并观察 WS 载荷 | `Timeout` 等字段被误认为生效 |
| 修改前端静态资源路径 | `common/websocket/server.go:44-45`、`common/websocket/server.go:358-381`、`Dockerfile:35-36` | 重建镜像后访问根路径 | 旧 HTML 缓存或 404 |
| 删除「死代码」 | 第 3 节所有符号定义与生效入口 | 全仓 grep 复核后再改 | 外部集成仍依赖旧入口 |
| 调整脱敏字段 | `common/websocket/task_manager.go:1542-1563`、任务列表接口 | 检查返回体中 `token` 值 | 凭据泄漏 |

共变原则：本页任一雷区被修复后，必须更新对应锚点与生效入口，并在 [`../unittest/unittest.md`](../unittest/unittest.md) 增加回归用例；未实际验证的修复须在交付说明里标注为未验证。
