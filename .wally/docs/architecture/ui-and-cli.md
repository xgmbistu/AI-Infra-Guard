---
kind: component
scope: ui-and-cli
status: draft
origin: generated
source_paths: [cmd/cli/main.go, cmd/cli/cmd/root.go, cmd/cli/cmd/scan.go, cmd/cli/cmd/webserver.go, cmd/cli/cmd/api_checker.go, internal/options/options.go, frontend/src/App.tsx, frontend/src/main.tsx, frontend/src/config/env.ts, frontend/src/components/App.tsx, frontend/src/components/ChatArea.tsx, frontend/package.json, Dockerfile]
symbols: [rootCmd, scanCmd, webserverCmd, apiCheckerCmd, Execute, ParseOptions, RunWebServer, EventSource, staticFS, serveStaticFallback, executeScan]
upstream: [INDEX.md, overview/system-architecture.md, architecture/webserver-api.md]
downstream: [architecture/agent-worker.md, integrations/downstream/api-checker.md, contracts/configuration.md, operations/dev-and-test.md]
---

# 前端 + CLI

本页描述两条对外入口：Cobra CLI 的三个子命令，以及 Vite/React 前端如何以构建产物形式被 Go 二进制内嵌。CLI 的 `webserver` 子命令最终进入 [Gin API 接入组件](webserver-api.md) 的 `RunWebServer`；`scan` 子命令把参数交给核心引擎，见 [核心引擎](scan-engine.md)。

## 1. Cobra 命令树与三子命令契约

`cmd/cli/main.go` 的 `main()` 只调用 `cmd.Execute()`（`cmd/cli/main.go:23-24`）。`Execute` 先 `options.ShowBanner()` 再 `rootCmd.Execute()`，失败走 `gologger.Fatalf`（`cmd/cli/cmd/root.go:37-42`）。根命令标识为 `ai-infra-guard`（`cmd/cli/cmd/root.go:29-33`），本身无 `Run`，因此三个子命令由各自 `init()` 注册：`scanCmd`（`cmd/cli/cmd/scan.go:95`）、`webserverCmd`（`cmd/cli/cmd/webserver.go:62`）、`apiCheckerCmd`（`cmd/cli/cmd/api_checker.go:50`）。

| 子命令 | 注册标识与别名 | 标志解析 | 行为与源码锚点 |
|---|---|---|---|
| `scan` | `Use: "scan"`，无别名（`cmd/cli/cmd/scan.go:49-53`） | Cobra 常规解析 | 构造 `options.Options` → `runner.New` → `RunEnumeration`（`cmd/cli/cmd/scan.go:56-90`） |
| `webserver` | `Use: "webserver"`，无别名（`cmd/cli/cmd/webserver.go:38-41`） | Cobra 常规解析 | 构造带 `WebServer: true` 的 `Options` → `websocket.RunWebServer`（`cmd/cli/cmd/webserver.go:47-57`） |
| `api-checker` | `Use: "api-checker [serve|calibrate|test|detect|audit|pamela|qtest|list] [参数...]"`，别名 `relay-checker`（`cmd/cli/cmd/api_checker.go:36-40`） | `DisableFlagParsing: true`（`cmd/cli/cmd/api_checker.go:40`） | 参数原样透传给 Python CLI；`serve`/`server` 分支改用 `server.py`（`cmd/cli/cmd/api_checker.go:63-71`） |

`api-checker` 的三个关键分支：首参为 `serve` 或 `server` 时脚本改为 `server.py` 且不接受额外参数，否则报「api-checker serve 不接收命令行参数；请使用 HOST、PORT 环境变量」（`cmd/cli/cmd/api_checker.go:65-70`）；仅当 `server.py` 路径且环境未设置 `AIG_API_CHECKER_ROOT_PATH` 时注入 `AIG_API_CHECKER_ROOT_PATH=/api-checker`（`cmd/cli/cmd/api_checker.go:77-81`）；Python 解释器按 `AIG_API_CHECKER_PYTHON` → `python3` → `python` 顺序查找（`cmd/cli/cmd/api_checker.go:91-111`），服务目录按 `AIG_API_CHECKER_DIR` → 从 cwd 与可执行文件目录逐级向上寻找 `services/api_checker` 或 `api_checker`（`cmd/cli/cmd/api_checker.go:113-154`），目录有效需同时具备 `main.py` / `server.py` / `requirements.txt`（`cmd/cli/cmd/api_checker.go:156-164`）。

`webserver` 的两个标志：`--server` 默认 `127.0.0.1:8088`（`cmd/cli/cmd/webserver.go:65`），监听地址不含 `127.0.0.1` 时打安全风险提示（`cmd/cli/cmd/webserver.go:43-45`）；`--api-checker-url` 默认取 `AIG_API_CHECKER_URL`，未设置时为 `http://127.0.0.1:8000`（`cmd/cli/cmd/webserver.go:66-79`）。该值非空才触发反向代理注册（`common/websocket/server.go:81-93`），传空即可禁用。

## 2. scan 完整 flag 表与 Options 落点

`scanCmd.Run` 手工构造 `scanOptions`（`cmd/cli/cmd/scan.go:56-71`），并不调用 `options.ParseOptions()`（`internal/options/options.go:68-93`）。后者走标准 `flag` 包，另定义 `-ws`/`-ws-addr` 等（`internal/options/options.go:82-83`），在当前 CLI 路径上不是生效入口；`Options` 中 `JSON` 字段（`internal/options/options.go:37`）也没有被 `ParseOptions` 绑定。

| flag | 短名 | 默认值 | 绑定变量 | 写入 `scanOptions` 的字段 | 历史兼容/未挂载备注 | 源码锚点 |
|---|---|---|---|---|---|---|
| `--target` | `-t` | `[]` | `scanTargets` | `Target` | 生效 | `cmd/cli/cmd/scan.go:98`、`:57` |
| `--file` | `-f` | `""` | `scanTargetFile` | `TargetFile` | 生效 | `cmd/cli/cmd/scan.go:99`、`:58` |
| `--output` | `-o` | `""` | `scanOutputFile` | `Output` | 生效；长名是 `output` 不是 `o` | `cmd/cli/cmd/scan.go:100`、`:59` |
| `--json` | 无 | `false` | `scanJSON` | `JSON` | 生效；仅 Cobra 路径绑定 | `cmd/cli/cmd/scan.go:101`、`:60` |
| `--timeout` | 无 | `5` | `scanTimeOut` | `TimeOut` | 生效，单位秒 | `cmd/cli/cmd/scan.go:102`、`:62` |
| `--proxy-url` | 无 | `""` | `scanProxyURL` | `ProxyURL` | 生效 | `cmd/cli/cmd/scan.go:103`、`:61` |
| `--header` | 无 | `[]` | `scanHeaders` | `Headers` | 生效，可重复 | `cmd/cli/cmd/scan.go:104`、`:69` |
| `--limit` | 无 | `200` | `scanRateLimit` | `RateLimit` | 生效，每秒最大请求数 | `cmd/cli/cmd/scan.go:105`、`:63` |
| `--fps` | 无 | `data/fingerprints` | `scanFpTemplates` | `FPTemplates` | 生效 | `cmd/cli/cmd/scan.go:106`、`:64` |
| `--vul` | 无 | `data/vuln` | `scanAdvTemplates` | `AdvTemplates` | 生效 | `cmd/cli/cmd/scan.go:107`、`:65` |
| `--list-vul` | 无 | `false` | `scanListVulTemplate` | `ListVulTemplate` | 生效 | `cmd/cli/cmd/scan.go:108`、`:66` |
| `--check-vul` | 无 | `false` | `scanCheckVulTargets` | `CheckVulTargets` | 生效 | `cmd/cli/cmd/scan.go:109`、`:67` |
| `--localscan` | 无 | `false` | `scanLocalScan` | `LocalScan` | 生效 | `cmd/cli/cmd/scan.go:110`、`:68` |
| `--ai` | 无 | `false` | `scanAIAnalysis` | 无 | **历史兼容/未挂载**：仅在 `cmd/cli/cmd/scan.go:111` 定义，未写入 `scanOptions`，`options.Options` 亦无对应字段；CLI 传此 flag 不产生任何行为 | `cmd/cli/cmd/scan.go:111`、`:42` |
| `--hunyuan-token` | 无 | `""` | `scanAIHunyuanToken` | 无 | **历史兼容/未挂载**：同上，未写入 `scanOptions`，`Options` 无对应字段；不会触发任何模型调用 | `cmd/cli/cmd/scan.go:112`、`:43` |
| `--deepseek-token` | 无 | `""` | `scanAIDeepSeekToken` | 无 | **历史兼容/未挂载**：同上，未写入 `scanOptions`，`Options` 无对应字段 | `cmd/cli/cmd/scan.go:113`、`:44` |
| `--lang` | 无 | `zh` | `scanLanguage` | `Language` | 生效，取值 `zh` / `en` | `cmd/cli/cmd/scan.go:114`、`:70` |

`scanCmd.Run` 的分支顺序是：`runner.New` 失败即 Fatal（`cmd/cli/cmd/scan.go:76-79`）→ `defer r.Close()`（`:80`）→ `CheckVulTargets` 为真直接返回（`:82-84`）→ `ListVulTemplate` 为真调 `ShowFpAndVulList`（`:85-88`）→ 否则 `RunEnumeration`（`:90`）。`RateLimit` 默认 200 与指纹探测写死的并发 10 是两个独立量，详见 [核心引擎](scan-engine.md)。

## 3. 前端构建产物与 embed.FS 挂载

`Dockerfile` 是多阶段构建：第一阶段 `node:22-alpine` 用 corepack 启用 pnpm（`Dockerfile:1-6`），`pnpm install --frozen-lockfile --ignore-scripts`（`Dockerfile:14`），`pnpm build`（`Dockerfile:20`）；第二阶段 `golang:1.23.2-alpine`（`Dockerfile:23`）清空并覆盖 `common/websocket/static/`（`Dockerfile:35-36`），再构建 Go 二进制（`Dockerfile:42`）；运行阶段 `python:3.12-alpine`（`Dockerfile:45`）设置 `AIG_API_CHECKER_URL=http://agent:8000`（`Dockerfile:93`）并 `EXPOSE 8088`（`Dockerfile:96`）。因此 Go 侧**没有独立前端构建步骤**：`//go:embed static/*`（`common/websocket/server.go:44-45`）直接吃构建阶段放入的 `frontend/dist/`。

`frontend/package.json` 的 `build` 脚本为 `tsc -b && vite build --mode openSource`，`build:internal` 为 `tsc -b tsconfig.internal.json && vite build --mode production`（`frontend/package.json:9-10`）；关键依赖含 React 18.3.1（`:63`）、react-router-dom ^6（`:72`）、socket.io-client ^4.8.1（`:78`）、vite ^6.4.2（`:104`）。入口链：`frontend/src/App.tsx` 只有一行对 `./components/App` 的再导出（`frontend/src/App.tsx:1-3`）；`frontend/src/main.tsx` 用 `createRoot` 渲染 `StrictMode > ErrorBoundary > BrowserRouter(basename={env.VITE_BASENAME}) > AppShell`，并等待 i18n 初始化，失败也强制渲染以免白屏（`frontend/src/main.tsx:22-43`）。环境常量中 `VITE_API_BASE_URL` 固定为空串、`VITE_BASENAME` 默认 `/`（`frontend/src/config/env.ts:14-22`），因此同源相对路径直接落到 Go 的 `/api/v1`。

路由表见 `frontend/src/components/App.tsx:398-412`：`/report/:sessionId` 与 `/poison-detect` 为独立页，其余走 `AuthGate > AppProvider > AppContent + Toaster`；doc-site 模式下只渲染帮助页（`frontend/src/components/App.tsx:387-393`）。`BrowserRouter` 的深链接依赖服务端把所有非 API 路径回退到 `index.html`，即 `serveStaticFallback`（`common/websocket/server.go:349-381`）。

## 4. SSE 客户端订阅与缓存破坏风险

前端 SSE 订阅点在 `frontend/src/components/ChatArea.tsx:936`：调用 `new EventSource`，URL 为同源路径 `/api/v1/app/tasks/sse/` 拼接 `sessionId`。建连前用 `activeSSEConnections` 集合去重（`frontend/src/components/ChatArea.tsx:929-933`），随后注册 `connected`（`:944`）与 `planUpdate`（`:952`）等事件监听。服务端 `sendEventToConnection` 输出 `id/event/data` 三字段帧（`common/websocket/sse_manager.go:200-201`），但心跳只输出 `data`（`common/websocket/sse_manager.go:139`），二者格式不对称，前端需分别处理。

静态回退的缓存破坏风险来自两处组合：`serveStaticFallback` 在 HTML 分支只设 `Content-Type`、未设 `Cache-Control: no-cache`（`common/websocket/server.go:370-371`），而资源读取失败时统一回退 `static/index.html` 并以 200 返回（`common/websocket/server.go:363-372`）。若浏览器缓存了旧版 `index.html`，其引用的哈希文件名在新二进制中不存在，请求会被回退成 HTML 而非 404，前端按 JS 解析即报错。修复方向：HTML 回退加 `Cache-Control: no-store`，带扩展名的静态资源缺失时返回 404。

## 5. 当前生效的 AI 分析入口与历史 flag 对照

`--ai` / `--hunyuan-token` / `--deepseek-token` 三个 flag 虽在 `cmd/cli/cmd/scan.go:111-113` 定义，却未出现在 `scanOptions` 的字面量中（`cmd/cli/cmd/scan.go:56-71`），`options.Options` 也没有对应字段（`internal/options/options.go:31-51`）。结论：这三个 flag 是当前存量的未挂载开关，CLI 扫描路径不消费它们，也不应据此推断存在 CLI 侧 AI 分析能力。

当前生效的 AI 分析入口是 Web 任务链上的 `AIInfraScanAgent.executeScan`（`common/agent/tasks.go:353`）：它由 Agent 收到 `task_assign` 后按 `TaskTypeAIInfraScan` 匹配执行（`common/agent/agent.go:261-262`），在 `executeScan` 内创建三步骤计划并配置 `options.Options{TimeOut: reqScan.Timeout}`（`common/agent/tasks.go:353-371`）。也就是说，AI 能力只存在于 webserver + agent 双容器部署形态，完整调用链见 [任务编排与 Agent 执行端](agent-worker.md)。API Checker 的 CLI 透传与 webserver 代理是另一条独立通道，端点细节见 [API Checker](../integrations/downstream/api-checker.md)。

## 共变耦合与修改清单（Co-Change Playbook）

| 变更动作 | 必须同改的协同点 | 依据 |
|---|---|---|
| 新增/删除 Cobra 子命令 | `Execute` 的 banner 行为、Docker `CMD` 启动脚本、部署文档命令清单 | `cmd/cli/cmd/root.go:37-42`、`Dockerfile:103-105` |
| 新增 scan flag | 除 `cmd/cli/cmd/scan.go` 绑定外，还须写入 `scanOptions`，否则成为未挂载开关；同步 `Options` 与引擎消费点 | `cmd/cli/cmd/scan.go:56-71`、`:98-114`、`internal/options/options.go:31-51` |
| 改 `--ai` 三个历史 flag 的语义 | 先补 `Options` 字段与 `scanOptions` 赋值，再决定是否在 `runner` 中消费；当前不可直接使用 | `cmd/cli/cmd/scan.go:111-113`、`common/agent/tasks.go:353` |
| 改 `api-checker` 参数透传 | `DisableFlagParsing` 语义、`serve` → `server.py` 分支、`AIG_API_CHECKER_ROOT_PATH` 默认注入、webserver 的 `APICheckerURL` 默认值 | `cmd/cli/cmd/api_checker.go:40`、`:65-81`、`:79`、`cmd/cli/cmd/webserver.go:74-79` |
| 改前端路由或 `VITE_BASENAME` | `serveStaticFallback` 的 SPA 回退、深链接 `/report/:sessionId`、Docker 构建时的 mode 选择 | `frontend/src/config/env.ts:18`、`frontend/src/components/App.tsx:398-412`、`common/websocket/server.go:349` |
| 改静态资源缓存策略 | HTML 回退分支的 `Cache-Control`、带哈希资源缺失时的 404 行为、`frontend/dist` → `common/websocket/static` 复制顺序 | `common/websocket/server.go:363-379`、`Dockerfile:35-36` |
| 调整 SSE 事件帧 | 前端 `addEventListener` 列表、心跳 `data` 格式、任务编排侧的事件落库 | `frontend/src/components/ChatArea.tsx:936-952`、`common/websocket/sse_manager.go:139`、`:200-201` |
