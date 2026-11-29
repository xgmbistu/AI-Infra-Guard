---
kind: component
scope: architecture-index
status: draft
origin: generated
source_paths: [cmd/cli/cmd/root.go, cmd/agent/main.go, common/websocket/server.go, common/agent/agent.go, common/runner/runner.go, common/fingerprints/parser/synax.go, pkg/database/config.go, pkg/httpx/httpx.go, frontend/src/App.tsx, internal/mcp/scanner.go]
symbols: [rootCmd, main, RunWebServer, Agent, Runner, Rule.Eval, InitDB, NewScanner]
upstream: [INDEX.md, overview/system-architecture.md]
downstream: [architecture/module-dep-matrix.md]
---

# 组件技术架构总表

按运行时框架模型把全仓技术模块归为 `API Service` / `Async Worker` / `Core Engine` / `Data & Adapter` / `UI & CLI` 五类，并把不单独成篇的工具、配置与非运行期目录完整归档，确保顶层与二级源码目录零遗漏。依赖边与影响面见 [`architecture/module-dep-matrix.md`](module-dep-matrix.md)，分层红线见 [`overview/system-architecture.md`](../overview/system-architecture.md)。

## 1. 全量核心组件矩阵（Tier 1 & Tier 2）

| 组件标识 | 框架模型 | 源码路径 | 核心入口符号（`路径:行号`） | 技术能力与业务边界 | 直接上游 | 直接下游 | 详情文档 |
|---|---|---|---|---|---|---|---|
| `webserver-api` | `API Service` | `common/websocket/` | `RunWebServer` (`common/websocket/server.go:47`) | Gin 路由/SSE/Swagger/静态 SPA，59 条 `/api/v1` 路由 + 5 条 relay | CLI `webserver`、浏览器、第三方 | `task-manager`、`data-adapter` | [`webserver-api.md`](webserver-api.md) |
| `agent-worker` | `Async/Cron Worker` | `common/websocket/task_manager.go`、`common/agent/agent.go` | `dispatchTask` (`common/websocket/task_manager.go:257`)、`Agent.Start` (`common/agent/agent.go:98`) | WS 注册/round-robin 派发/状态机/终态事件短路 | `webserver-api` | `scan-engine`、`python-scanners` | [`agent-worker.md`](agent-worker.md) |
| `scan-engine` | `Core Engine` | `common/fingerprints/`、`pkg/vulstruct/`、`internal/mcp/`、`common/runner/` | `Rule.Eval` (`common/fingerprints/parser/synax.go:220`)、`AdvisoryEngine.GetAdvisories` (`pkg/vulstruct/advisory.go:96`)、`NewScanner` (`internal/mcp/scanner.go:72`) | DSL 编译求值、指纹预探测、CVE 区间匹配、MCP 插件审计、`CalcSecScore` | `agent-worker`、`CLI scan` | `data-adapter` | [`scan-engine.md`](scan-engine.md) |
| `data-adapter` | `Data & Adapter` | `pkg/database/`、`pkg/httpx/`、`common/utils/`、`common/middleware/` | `InitDB` (`pkg/database/config.go:59`)、`HTTPX.Get` (`pkg/httpx/httpx.go:215`)、`RunCmdWithContext` (`common/utils/utils.go:480`) | SQLite WAL/GORM、参数化查询、HTTP 重试、回连 API、uv/目录解析 | `webserver-api`、`scan-engine` | SQLite / 本地磁盘 / 模型网关 | [`data-and-adapter.md`](data-and-adapter.md) |
| `ui-and-cli` | `UI & CLI` | `cmd/cli/`、`frontend/src/`、`Dockerfile:3-20` | `Execute` (`cmd/cli/cmd/root.go:37`)、`App.tsx` (`frontend/src/App.tsx:1`) | Cobra 三子命令、Vite/React SPA、`embed.FS` 静态托管、SSE 订阅 | 用户终端 / 浏览器 | `webserver-api` | [`ui-and-cli.md`](ui-and-cli.md) |

组件边界补充：`cmd/agent/main.go:46-68` 是 Agent 侧 5 个任务执行器的注册点，`common/runner/runner.go:70` 是 CLI 直扫与 `WF-01` 共用的扫描器构造入口；二者分别归入 `agent-worker` 与 `scan-engine`，不单独成篇。

## 2. 轻量辅助模块归档表（Tier 3 Utilities — 零遗漏兜底）

| 源码文件路径 | 核心导出函数 / 类 / 常量 | 调用方模块 | 具体职责说明 |
|---|---|---|---|
| `cmd/yamlcheck/main.go:36` `main` | `isValidSeverity` (:163)、`findCaseInsensitivePathCollisions` (:177)、`walkYAMLFiles` (:210) | CI `.github/workflows/yaml-lint.yml` | 校验 `data/fingerprints`、`data/vuln`、`data/mcp` 的规则 YAML 格式与路径冲突 |
| `internal/options/banner.go:29` `GetVersion` / `:34` `ShowBanner` | 版本读取与横幅输出 | `cmd/cli/cmd/root.go:38` | 由 build VCS 信息与 `CHANGELOG.md` 提供版本展示 |
| `internal/gologger/gologger.go:49` `init` | `ContextHook.Fire` (:86)、`LogFormatter.Format` (:104) | 全仓 Go 模块 | logrus 封装，支持 trace_id 上下文注入与格式化 |
| `common/trpc/init.go:26` `InitTrpc` / `:40` `GetTrpcConfig` | trpc-go 配置装载 | `common/websocket/server.go:49` | 读取 `trpc_go.yaml`，初始化日志双 writer |
| `common/middleware/request_logger.go:33` `RequestLoggerMiddleware` | `isSensitiveHeader` (:144) | 当前**未挂载**（`common/websocket/server.go:57` 注释） | 请求体/头日志中间件，含敏感头过滤 |
| `common/middleware/trpc.go:30` `TrpcMiddleware` | `getClientIP` (:59) | 当前**未挂载**（`common/websocket/server.go:56` 注释） | tRPC 上下文注入中间件 |
| `common/utils/chromium/screenshot.go:195` | Windows Chrome/Chromium 路径探测 | `common/runner/ai.go:108` `ScreenShot` | AI 分析阶段截图，供 LLM 视觉判定 |
| `common/utils/favicon.go`、`common/utils/nmap.go`、`common/utils/code_language.go` | favicon hash、端口字符串解析、代码语言识别 | `runner`、`scan-engine` | 无独立状态的纯函数工具 |
| `scripts/{add_license_header.py,publish_pypi.py,start_agent_container.sh}` | 许可证注入、PyPI 发布、agent 容器启动 | 维护/发布期 | 不参与运行期进程 |
| `docs/{docs.go,swagger.json,swagger.yaml,architecture_evolution.md,api-checker-integration.md,api_data_update.md}` | Swagger 生成物与架构背景资料 | `common/websocket/server.go:35` blank import、`/docs/*any` | Swaggo 注解生成的 API 文档来源 |
| `README.md`、`api.md`、`api_zh.md`、`api_ja.md`、`CHANGELOG.md`、`readme/README_ZH.md` | 产品说明与多语言 API 背景 | 人类读者 | 不参与编译与运行 |
| `Research/`、`img/`、`*.pdf` | 研究资料与图片资产 | 文档引用 | 非源码目录，仅作背景与 UI 素材 |
| `.agent/`、`.agents/`、`.claude/`、`.codebuddy/`、`.codex/`、`.cursor/`、`.windsurf/`、`.github/`、`.wally/` | 各 IDE/CLI 的规则、技能与 CI 配置 | 开发期 / 本知识库 | 非运行期代码；`.agents/skills/` 为仓库托管技能规范源 |

## 3. 组件与业务流对应

| 组件 | 承载的业务流 | 关联集成契约 | 验证手册 |
|---|---|---|---|
| `webserver-api` | 全部 5 条 WF 的入向 | [`contracts/api-reference.md`](../contracts/api-reference.md) | [`dev-and-test.md`](../operations/dev-and-test.md) |
| `agent-worker` | `WF-01..WF-05` 派发与回流 | [`integrations/index.md`](../integrations/index.md) | [`runbook-and-observability.md`](../operations/runbook-and-observability.md) |
| `scan-engine` | `WF-01`（指纹/CVE）、`WF-02`（MCP 插件） | [`downstream/python-scanners.md`](../integrations/downstream/python-scanners.md) | [`pitfalls-and-adr.md`](../operations/pitfalls-and-adr.md) |
| `data-adapter` | 全流持久化与出站 HTTP | [`downstream/task-server.md`](../integrations/downstream/task-server.md) | [`deployment-and-runtime.md`](../operations/deployment-and-runtime.md) |
| `ui-and-cli` | CLI 直扫与 Web 操作入口 | [`contracts/configuration.md`](../contracts/configuration.md) | [`boundary.md`](../operations/boundary.md) |

## 4. 组件清单维护纪律

新增顶层源码目录或独立子项目时，按以下顺序登记，避免未映射目录出现：先在本页 Tier 1 表或 Tier 2 组件矩阵登记（含 `路径:行号` 入口符号），再在 [`operations/boundary.md`](../operations/boundary.md) 的目录清单与黑盒边界补行，最后更新 `.wiki-meta.json` 的 `moduleTree` 与 `fileToDocs`。纯工具、脚本、文档资产统一进本页 Tier 3 表，不单独成篇。组件删除或重命名时反向执行上述三步，并清理所有指向旧页的相对链接。
