---
kind: operations
scope: boundary
status: draft
origin: generated
source_paths: [go.mod, .wally/docs/overview/glossary.md, common/websocket/server.go, common/websocket/update_api.go, common/websocket/config.go, common/utils/runtime_paths.go, common/utils/utils.go, common/agent/parse_cmdline.go, common/agent/skill_task.go, pkg/database/config.go, pkg/database/model.go, internal/options/banner.go, common/websocket/version_api.go, trpc_go.yaml, Dockerfile, Dockerfile_Agent, services/api_checker/server.py, agent-scan/agent_scan/main.py, skill-scan/skill_scan/main.py]
symbols: [staticFS, defaultGitHubRepo, validateRef, ResolveUvBin, RunCmdWithContext, ParseStdoutLine, ModelParams, GetVersion, HandleVersionCheck]
upstream: [overview/glossary.md, operations/dev-and-test.md]
downstream: [operations/pitfalls-and-adr.md, operations/deployment-and-runtime.md]
---

# 知识库边界与可信度声明

本页界定本次 CodeWiki（Mode B 单仓 FULL）的**建档范围**：基准快照、已覆盖的源码目录、仓库外黑盒、运行期注入边界，以及仅做链接不改写的外挂 SOP 页。术语口径以 [`../overview/glossary.md`](../overview/glossary.md) 为准；构建与部署事实分别见 [`./dev-and-test.md`](./dev-and-test.md) 与 [`./deployment-and-runtime.md`](./deployment-and-runtime.md)。

## 1. 基准快照与范围

| 项 | 值 | 说明 |
|---|---|---|
| 基准分支 | `chore/wally-init-20261129-c78042` | 本次建档所依据的分支名 |
| 基准提交 | `b3a376786da1e1c07d44bee99a59ccf27e49bc2b` | 完整 commit hash；工作树短符为 `b3a3767` |
| 模式 | FULL | 单仓全量建档，仅写 `.wally/docs/operations/` |
| 模块 | `github.com/Tencent/AI-Infra-Guard` | `go.mod:1` |
| 工具链 | `go 1.23.2` | `go.mod:3` |
| 运行版本常量 | `v4.6.11` | `internal/options/banner.go:26`、`internal/options/banner.go:29` |
| 写入范围 | `repo/.wally/docs/operations/` | 业务源码、SOP 外挂页均不改写；无 git commit/push |

术语页自身的 frontmatter 也是本页口径依据：`kind: panorama`、`scope: glossary`、`status: draft`、`origin: generated`（`.wally/docs/overview/glossary.md:1-9`）。

## 2. 已建档源码目录清单

| 目录 | 角色 | 关键锚点 |
|---|---|---|
| `cmd/` | CLI 入口与 `yamlcheck` 工具 | `cmd/yamlcheck/main.go:36-42`（无参数打印用法） |
| `common/` | webserver、Agent、runner、指纹解析、工具函数 | `common/websocket/server.go:47`、`common/runner/runner.go:419` |
| `internal/` | MCP 引擎、选项与版本、日志 | `internal/options/banner.go:29` |
| `pkg/` | GORM/SQLite 持久化、漏洞匹配、HTTP 客户端 | `pkg/database/config.go:46-78`、`pkg/database/model.go:28-39` |
| `frontend/` | Vite/React/pnpm 源码，仅镜像阶段构建 | `Dockerfile:3-20` |
| `services/api_checker/` | FastAPI/uvicorn 远端检测服务 | `services/api_checker/server.py:1985`、`services/api_checker/server.py:2067-2075` |
| `AIG-PromptSecurity/` | 越狱评测，uv 管理 | `Dockerfile_Agent:50-52` |
| `agent-scan/` | Agent 安全扫描，含 `pytests/` | `agent-scan/agent_scan/main.py:155` |
| `mcp-scan/` | MCP 扫描，含 `pytests/` | `Dockerfile_Agent:56-58` |
| `skill-scan/` | Skill 扫描，含 `pytests/` | `skill-scan/skill_scan/main.py:132` |
| `compliance/` | 独立合规评测子项目 | `Dockerfile_Agent:60-62`（其余扫描器同阶段安装） |
| `infra-scan/` | 独立基础设施扫描子项目 | `scripts/publish_pypi.py:27` 的 `MODULES` 清单 |
| `skills/` | 仓库内技能资产 | 与 `.agents/skills/` 约定并列存在 |
| `data/` | 规则与数据：`fingerprints`、`vuln`、`vuln_en`、`mcp`、`eval`、`agents` | `common/websocket/update_api.go:47`、`cmd/yamlcheck/main.go:234-241` |
| `scripts/` | 安装/发布/agent 容器启动脚本 | `scripts/start_agent_container.sh:21-28` |
| `docs/` | Swagger 生成文档来源 | `common/websocket/server.go:35` 的 blank import |

清单之外的根目录 Markdown（如 `api.md`、`README.md`、`CHANGELOG.md`）与 PDF 资料未逐页建档，只作为接口/变更背景引用。

## 3. 仓库外黑盒表

| 黑盒 | 交互方式 | 代码证据 | 边界处置 |
|---|---|---|---|
| OpenAI 兼容模型端点 | 服务端保存 `BaseURL`/`Token`/`Model`/`ExtraHeaders`/`ExtraBody`，`dispatchTask` 注入任务参数后由 Agent 子进程调用 | `pkg/database/model.go:28-39`、`common/websocket/task_manager.go:288-331` | 凭据不明文落库/回显/写日志；列表返回前 `maskParamsToken` 脱敏（`common/websocket/task_manager.go:1542-1563`） |
| GitHub 远端（data-sync） | `git clone --depth 1 --branch main` 到临时目录，再复制白名单目录 | `common/websocket/update_api.go:43`、`common/websocket/update_api.go:232-256` | `validateRef` 与 `allowedDataDirs` 双重限制（`common/websocket/update_api.go:54-77`）；`GIT_TERMINAL_PROMPT=0` 避免交互 |
| 各扫描器 GitClone | `skill_task.go` 仅识别 `github.com` 字样并进入 code 模式；仓库内扫描器 Python 代码中 [仓库内未找到字面实现] 名为 `GitClone` 的符号或 `git clone` 字面命令 | `common/agent/skill_task.go:63-69` | 不能据此断言扫描器会自行克隆；实际克隆行为以 data-sync 为准 |
| 被探测目标站点 | `RunEnumeration` 对 URL 与非 URL 目标并发发起 HTTP 探测 | `common/runner/runner.go:419-478` | 属外部目标，测试须用本地 mock 服务；不得把生产目标写进用例 |
| Chromium 浏览器 | agent 镜像安装 `chromium`/`chromium-sandbox` 并设 setuid；Go 侧截图工具查找浏览器可执行文件 | `Dockerfile_Agent:36-37`、`Dockerfile_Agent:91-94`、`common/utils/chromium/screenshot.go:56`、`common/utils/chromium/screenshot.go:200-204` | 运行依赖容器提供；本地缺浏览器时相关能力不可用 |
| api-checker 远端检测目标 | uvicorn 服务按 `AIG_API_CHECKER_ROOT_PATH` 挂载并受 CORS/目标开关约束 | `services/api_checker/server.py:1985`、`services/api_checker/server.py:2038-2042`、`services/api_checker/server.py:159-169` | 默认 `ALLOW_HTTP=0`、`ALLOW_PRIVATE_TARGETS=0`，不允许放宽后对公网暴露 |
| tRPC 平台 | 通过 `trpc_go.yaml` 初始化日志插件，console info + file debug | `common/websocket/server.go:49`、`trpc_go.yaml:1-13` | 日志落 `./logs/trpc.log`，滚动 10MB × 10、保留 7 天 |
| GitHub releases（版本检查） | 请求 releases `latest` 页面读 302 的 `Location`，缓存 10 分钟 | `common/websocket/version_api.go:40`、`common/websocket/version_api.go:135-192` | 网络失败降级为当前版本，不作为可靠升级依据 |

## 4. 动态分发与运行期注入边界

| 边界 | 注入方式 | 解析/生效位置 | 影响 |
|---|---|---|---|
| Python 扫描器目录 | `AIG_AGENT_SCAN_DIR`、`AIG_MCP_SCAN_DIR`、`AIG_SKILL_SCAN_DIR`、`AIG_PROMPT_SECURITY_DIR` | `common/utils/runtime_paths.go:12-16`、`common/utils/runtime_paths.go:49-58` | 按「环境变量 → 容器绝对路径 → 工作目录向上 8 层」探测；未找到即报错 |
| uv 可执行文件 | `AIG_UV_BIN` | `common/utils/runtime_paths.go:16`、`common/utils/runtime_paths.go:35-47` | 覆盖值优先于 `LookPath("uv")` 与 `/usr/local/bin/uv` |
| 子进程取消 | `RunCmdWithContext` 的独立进程组 + `cmd.Cancel` | `common/utils/utils.go:476-498` | 取消时杀整组，避免 uv 派生的 Python 孤儿进程继续探测 |
| 扫描器模式开关 | `--aig-mode` | `agent-scan/agent_scan/main.py:155`、`agent-scan/agent_scan/main.py:178-179`、`skill-scan/skill_scan/main.py:132`、`skill-scan/skill_scan/main.py:155-158` | 开启时 stdout 输出结构化 JSON；standalone 默认关闭 |
| stdout 决定 UI 事件 | `CmdContent` 的 `type`/`content` 由 `ParseStdoutLine` 分发 | `common/agent/parse_cmdline.go:59-62`、`common/agent/parse_cmdline.go:86-100` | 非 JSON 行只打印，不产生事件；这是跨语言契约边界 |
| 前端静态资源 | `//go:embed static/*` 在**构建时**固化 | `common/websocket/server.go:44-45`、`Dockerfile:35-36` | 运行期改动 `static/` 目录不会生效，必须重建二进制 |
| 数据库路径 | `DB_PATH` 默认 `db/tasks.db` | `pkg/database/config.go:46-56`、`pkg/database/config.go:66-78` | 容器覆盖为 `/app/db/tasks.db`；WAL + 参数化查询 |
| 上传目录 | `FILE_UPLOAD_DIR` 默认 `./uploads` | `common/websocket/config.go:44-46` | 影响分片上传与合并产物落点 |
| 版本字符串 | 编译期常量 `version = "v4.6.11"` | `internal/options/banner.go:26` | `GET /api/v1/version` 与版本检查均读它（`common/websocket/server.go:309`、`common/websocket/version_api.go:84`） |

以上均为「运行期可变 / 构建期固化」的分界线：动态项通过环境变量或子进程 stdout 注入，静态项（前端、版本常量）只能通过重新构建改变。

## 5. 外挂 SOP 页清单与排除理由

下列页面属于 SOP 外部引用页，本次只建立链接，**不修改其内容**：

| 页面 | 用途 | 排除理由 |
|---|---|---|
| [`../apis/index.md`](../apis/index.md) | 接口索引 | 由 SOP 维护 API 契约，operations 页只引用路由事实 |
| [`../devops/env.md`](../devops/env.md) | 开发环境配置说明 | 外部模板页，含占位内容，改写会破坏 SOP 归属 |
| [`../devops/test-env-deploy.md`](../devops/test-env-deploy.md) | 测试环境部署 | 外部部署 SOP，本页只提供构建资产与进程拓扑 |
| [`../integration_test/integration_test.md`](../integration_test/integration_test.md) | 集成测试说明 | 测试用例由 SOP 单独维护 |
| [`../sqls/README.md`](../sqls/README.md) | SQL/表结构说明 | 数据模型页归属 SOP，operations 页只说明 `task_messages` 事件来源 |
| [`../unittest/unittest.md`](../unittest/unittest.md) | 单元测试说明 | 单测口径由 SOP 维护，本页只给目录映射 |

## 6. draft 可信度声明

| 维度 | 声明 |
|---|---|
| 生成方式 | 本页由 CodeWiki 自动生成，`origin: generated`、`status: draft`、`kind: operations`；非人工审核结论 |
| 证据等级 | 所有 `path:line` 锚点均在基准提交 `b3a376786da1e1c07d44bee99a59ccf27e49bc2b` 上核对；未找到字面实现的能力显式标注「[仓库内未找到字面实现]」 |
| 时间敏感项 | 版本常量、CI 触发条件、镜像标签、依赖版本可能随后续提交变化；引用前请复核对应文件 |
| 未验证项 | 未执行真实部署、未连接外部模型端点/目标站点、未运行 Python 子项目完整测试；相关描述为源码静态解读 |
| 使用建议 | 将本页作为导航与核对清单，不替代 CI 实际结果；任何与本页冲突的现场证据以源码与运行日志为准 |

## 7. 共变耦合与修改清单

| 变更项 | 必须同步核对 | 验证动作 | 风险 |
|---|---|---|---|
| 切换基准提交或分支 | 本页第 1 节快照信息与全部 `path:line` 锚点 | 逐页复核锚点是否仍存在 | 文档与源码版本错位，结论失效 |
| 增删顶层源码目录 | 第 2 节目录清单、`scripts/publish_pypi.py:27` 的 `MODULES` | 全仓目录对比 | 新子项目未建档或旧目录残留 |
| 调整 `AIG_*` 环境变量前缀 | `common/utils/runtime_paths.go:12-16`、`common/websocket/config.go:44-46`、`docker-compose.yml:39-47` | 运行 `go test ./common/utils/...` | 运行期目录/uv 解析失败 |
| 修改 `--aig-mode` 输出格式 | `agent-scan/agent_scan/main.py:155`、`skill-scan/skill_scan/main.py:132`、`common/agent/parse_cmdline.go:86-100` | 同时验证开关两种输出 | UI 事件契约断裂 |
| 修改 embed 前端或版本常量 | `common/websocket/server.go:44-45`、`Dockerfile:35-36`、`internal/options/banner.go:26` | 重建二进制后核对版本接口 | 静态资源或版本信息陈旧 |
| 改写外挂 SOP 页 | 第 5 节清单与排除理由 | 确认只更新链接、不改正文 | 破坏 SOP 归属与人工保护内容 |

共变原则：当基准提交、目录结构、环境变量前缀或 embed 构建方式发生变化时，必须同步更新本页快照信息、目录清单与注入边界表，并复核 [`./pitfalls-and-adr.md`](./pitfalls-and-adr.md) 中的生效入口结论。
