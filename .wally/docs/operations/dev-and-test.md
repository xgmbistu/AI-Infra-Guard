---
kind: operations
scope: dev-and-test
status: draft
origin: generated
source_paths: [CODEBUDDY.md, go.mod, .github/workflows/go-test.yml, .github/workflows/yaml-lint.yml, .github/workflows/docker-publish.yml, .github/workflows/create-release.yml, cmd/yamlcheck/main.go, common/utils/runtime_paths.go, common/utils/utils.go, common/websocket/api_test.go, common/websocket/update_api_test.go, pkg/database/config.go, docker-compose.yml, docker-compose.images.yml, Dockerfile, Dockerfile_Agent, start.sh, scripts/publish_pypi.py, agent-scan/README.md, mcp-scan/README.md]
symbols: [RunWebServer, ResolveUvBin, resolveRuntimeDir, RunCmdWithContext, newTestTaskManager, buildFakeClone, LoadConfigFromEnv, InitDB]
upstream: [overview/glossary.md]
downstream: [operations/deployment-and-runtime.md, unittest/unittest.md, integration_test/integration_test.md]
---

# 构建、启动与验证命令手册

本页把仓库中**真实存在**的构建入口、CI 触发条件、测试目录与隔离手段收敛为一张可复制的操作表。所有命令均来自 `CODEBUDDY.md:7` 的 Common Commands 段、`.github/workflows/` 下的四份工作流、两份 compose 文件以及脚本源码；仓库未提供的能力显式标注「[仓库内未找到字面实现]」，不作推断。术语与 `Session`、`TaskCreateRequest` 等符号的对应关系先读 [`../overview/glossary.md`](../overview/glossary.md)。

## 1. 工具链与前置条件

| 项目 | 事实值 | 权威锚点 | 操作含义 |
|---|---|---|---|
| Go 工具链 | `go 1.23.2` | `go.mod:3` | 本地与 CI 的 Go 版本基线；CI 用 `go-version-file: go.mod` 跟随，避免版本漂移 |
| 模块路径 | `github.com/Tencent/AI-Infra-Guard` | `go.mod:1` | 所有 `go test` 包路径的前缀 |
| Makefile | [仓库内未找到字面实现] | 仓库根目录无 `Makefile`/`makefile`/`GNUmakefile` | 不存在 `make build`、`make test` 之类入口，直接使用原生命令 |
| 前端 | Vite/React/pnpm，无独立前端构建步骤 | `Dockerfile:3`、`Dockerfile:20` | 仅镜像构建阶段执行 `pnpm build`，本地二进制复用已 embed 的静态资源 |
| Python | 4 个扫描子进程由 `uv run` 或 `python` 拉起 | `common/utils/utils.go:480`、`common/utils/runtime_paths.go:12` | 本地验证须保证 uv 可解析，或用 `AIG_UV_BIN` 显式覆盖 |

Go 二进制构建采用 `CGO_ENABLED=0`、`-ldflags="-s -w"`、`-trimpath`、`-buildvcs=false`，这两条命令在 `CODEBUDDY.md:26` 与 `CODEBUDDY.md:29` 给出，也是 `Dockerfile:42` 与 `Dockerfile_Agent:16` 的实际构建参数。

## 2. 本地构建与启动命令表

| 目标 | 命令（逐字来自源码/配置） | 锚点 | 产物/预期 |
|---|---|---|---|
| Web 服务二进制 | `CGO_ENABLED=0 go build -ldflags="-s -w" -trimpath -buildvcs=false -o ai-infra-guard ./cmd/cli/main.go` | `CODEBUDDY.md:26` | 根目录 `ai-infra-guard` |
| Agent 二进制 | `CGO_ENABLED=0 go build -ldflags="-s -w" -trimpath -buildvcs=false -o agent ./cmd/agent` | `CODEBUDDY.md:29` | 根目录 `agent` |
| 全量 Go 单测 | `go test ./...` | `CODEBUDDY.md:36`、`.github/workflows/go-test.yml:38` | 注意 CI 使用 `-count=1` 关闭缓存 |
| 定点单测 | `go test ./common/runner/...`、`go test ./common/fingerprints/parser/...`、`go test ./pkg/vulstruct/...`、`go test ./internal/mcp/...` | `CODEBUDDY.md:39`、`CODEBUDDY.md:40`、`CODEBUDDY.md:41`、`CODEBUDDY.md:42` | 按包快速回归 |
| YAML 规则校验 | `go run cmd/yamlcheck/main.go` | `CODEBUDDY.md:77` | 需显式传路径参数；无参数时打印用法并退出 1，见 `cmd/yamlcheck/main.go:36-42` |
| 源码构建双容器 | `docker-compose up -d` | `CODEBUDDY.md:17` | 对应 `docker-compose.yml:3` 的两个 `build` 段 |
| 预构建镜像双容器 | `docker-compose -f docker-compose.images.yml up -d` | `CODEBUDDY.md:12` | 镜像标签为 `zhuquelab/aig-server:latest` 与 `zhuquelab/aig-agent:latest`，见 `docker-compose.images.yml:6`、`docker-compose.images.yml:29` |
| 容器内启动命令 | `exec ./ai-infra-guard webserver --server 0.0.0.0:8088` | `start.sh:27` | 镜像 `CMD`，Web 端口 8088 |
| 独立扫描包构建/上传 | `python scripts/publish_pypi.py build`、`python scripts/publish_pypi.py upload mcp model` | `scripts/publish_pypi.py:4`、`scripts/publish_pypi.py:27` | 模块清单 `skill/mcp/agent/model/infra/compliance` |

`yamlcheck` 的实际校验逻辑是按路径分类：`data/fingerprints/` 走 `parser.InitFingerPrintFromData`（`cmd/yamlcheck/main.go:102`），`data/vuln/` 与 `data/vuln_en/` 走 `vulstruct.ReadVersionVul`（`cmd/yamlcheck/main.go:116`），严重度白名单在 `cmd/yamlcheck/main.go:163-172`。CI 传入的三个目录字面量见下一节。

## 3. CI 工作流触发条件与命令

| 工作流文件 | 触发条件 | 关键命令 | 锚点 |
|---|---|---|---|
| `.github/workflows/go-test.yml` | `push` 到 `main`、`pull_request`、`workflow_dispatch`；`concurrency` 取消被取代运行 | `go build ./...`、`go test ./... -count=1` | `.github/workflows/go-test.yml:3-8`、`.github/workflows/go-test.yml:34`、`.github/workflows/go-test.yml:38` |
| `.github/workflows/yaml-lint.yml` | `push`/`pull_request` 且路径命中 `data/**` 或 `cmd/yamlcheck/**`，另支持手动触发 | `go test ./cmd/yamlcheck`、`go build -o yamlcheck ./cmd/yamlcheck`、`./yamlcheck data/fingerprints data/vuln data/vuln_en` | `.github/workflows/yaml-lint.yml:3-12`、`.github/workflows/yaml-lint.yml:32`、`.github/workflows/yaml-lint.yml:35`、`.github/workflows/yaml-lint.yml:38` |
| `.github/workflows/docker-publish.yml` | `push` 标签 `v*`，或 `workflow_dispatch` 带 `tag`/`force_build` | `docker/build-push-action` 使用 `./Dockerfile` 与 `./Dockerfile_Agent`，双平台 `linux/amd64,linux/arm64` | `.github/workflows/docker-publish.yml:3-7`、`.github/workflows/docker-publish.yml:156`、`.github/workflows/docker-publish.yml:169` |
| `.github/workflows/create-release.yml` | `push` 标签 `v*` | 从 `CHANGELOG.md` 抽取发布说明，打包 `docker-compose.images.yml`、`data/`、`README.md`、`LICENSE`、`CHANGELOG.md`，替换标签后生成 tar.gz 与 zip | `.github/workflows/create-release.yml:3-6`、`.github/workflows/create-release.yml:55`、`.github/workflows/create-release.yml:68`、`.github/workflows/create-release.yml:75` |

注意 `.github/workflows/yaml-lint.yml:38` 是 CI 唯一给出具体目录参数的 yamlcheck 调用；本地直接 `go run cmd/yamlcheck/main.go` 而不带路径会走到用法分支。

## 4. 测试目录与包映射表

### 4.1 Go 单测按包映射

| 包路径 | 测试文件数 | 代表测试文件 | 关注点 |
|---|---|---|---|
| `common/websocket` | 6 | `common/websocket/api_test.go`、`common/websocket/update_api_test.go` | API 处理器、数据同步白名单、令牌脱敏 |
| `common/runner` | 5 | `common/runner/runner_test.go` | 扫描主流程、严重度词表 |
| `common/fingerprints/parser` | 5 | `common/fingerprints/parser/synax_test.go` | 指纹 DSL 解析 |
| `common/utils` | 4 | `common/utils/runtime_paths_test.go` | 运行期目录/uv 解析 |
| `common/utils/models` | 4 | `common/utils/models/openai_json_test.go` | OpenAI 兼容客户端 |
| `pkg/httpx` | 3 | `pkg/httpx/httpx_test.go` | HTTP 编码与重试 |
| `common/fingerprints/preload` | 3 | `common/fingerprints/preload/preload_test.go` | 并发探测 |
| `pkg/vulstruct` | 2 | `pkg/vulstruct/advisory_test.go` | CVE 版本区间匹配 |
| `pkg/database` | 2 | `pkg/database/database_test.go` | SQLite 迁移与参数化 |
| `internal/mcp` | 2 | `internal/mcp/plugins_test.go` | MCP 插件加载 |
| `common/agent` | 2 | `common/agent/agent_test.go` | Agent 消息处理 |
| `common/apichecker` | 2 | `common/apichecker/proxy_transport_test.go` | 代理与传输 |
| `cmd/yamlcheck` | 1 | `cmd/yamlcheck/main_test.go` | 校验器自身 |
| `cmd/cli/cmd` | 1 | `cmd/cli/cmd/api_checker_test.go` | CLI 子命令 |

### 4.2 Python 子项目安装与测试目录映射

| 子项目 | 依赖安装字面来源 | 测试目录/命令 | 锚点/说明 |
|---|---|---|---|
| AIG-PromptSecurity | `cd AIG-PromptSecurity` 后 `uv sync` | `AIG-PromptSecurity/tests/`；目录内有 8 个 `test_clirun_*.sh` 与多个 `test_*.py` | `CODEBUDDY.md:60`；统一 pytest 入口 [仓库内未找到字面实现] |
| agent-scan | `pip install -r requirements.txt` | `agent-scan/pytests/`，命令 `pytest pytests/` | `CODEBUDDY.md:65`、`agent-scan/README.md:306` |
| mcp-scan | `pip install -r requirements.txt` | `mcp-scan/pytests/`，命令 `uv run pytest` | `CODEBUDDY.md:70`、`mcp-scan/README.md:351` |
| skill-scan | 镜像内 `uv sync` | `skill-scan/pytests/`；统一 pytest 入口 [仓库内未找到字面实现] | `Dockerfile_Agent:66` |
| compliance | 独立 `pyproject.toml` | `compliance/tests/test_compliance.py`；统一 pytest 入口 [仓库内未找到字面实现] | `compliance/pyproject.toml:6` |
| services/api_checker | `services/api_checker/requirements.txt` | `services/api_checker/tests/`：`test_algorithms.py`、`test_qtest.py`、`test_server.py`、`smoke_http.py`、`smoke_sse.py` | `Dockerfile_Agent:68`；统一 pytest 入口 [仓库内未找到字面实现] |
| agent-scan 的 Go 测试 | 不适用 | `agent-scan/agent_scan/` 下 [仓库内未找到字面实现]（全仓 `*_test.go` 清单中无 agent-scan 条目） | 以 `go test ./...` 全量覆盖为准 |

依赖声明参考：`agent-scan/pyproject.toml:56`、`mcp-scan/pyproject.toml:55`、`skill-scan/pyproject.toml:56` 均列出 `pytest>=8.0.0`；`services/api_checker/requirements.txt:1` 起为 fastapi/uvicorn 等运行时依赖。

## 5. 测试隔离与外部边界 mock 规范

| 边界 | 隔离变量/手段 | 定位 | 规范 |
|---|---|---|---|
| SQLite 数据库 | `DB_PATH` 指向临时库 | `pkg/database/config.go:46-56` | 默认 `db/tasks.db`；测试用 `os.CreateTemp` 生成路径后交给 `database.NewConfig`，见 `common/websocket/api_test.go:44-50` |
| 上传目录 | `FILE_UPLOAD_DIR` 指向临时目录 | `common/utils/runtime_paths.go` 之外、`common/websocket/config.go:44-46` | 默认 `./uploads`，`ValidateConfig` 会创建并写测试文件校验可写性 |
| Python 扫描器目录 | `AIG_AGENT_SCAN_DIR`、`AIG_MCP_SCAN_DIR`、`AIG_SKILL_SCAN_DIR`、`AIG_PROMPT_SECURITY_DIR` | `common/utils/runtime_paths.go:12-16` | 按「环境变量 → 容器绝对路径 → 工作目录/可执行文件向上 8 层」顺序探测，见 `common/utils/runtime_paths.go:49-58`、`common/utils/runtime_paths.go:101-108` |
| uv 可执行文件 | `AIG_UV_BIN` | `common/utils/runtime_paths.go:16`、`common/utils/runtime_paths.go:35-47` | 优先级：覆盖值 → `exec.LookPath("uv")` → `/usr/local/bin/uv`；找不到时报错并提示设置该变量 |
| 子进程取消 | `RunCmdWithContext` 独立进程组 | `common/utils/utils.go:480-498` | 取消时 `killProcessGroup` 覆盖 uv 及其派生的 Python 进程，`WaitDelay` 为 5 秒；测试应传入可取消 context |
| HTTP 外部服务 | `httptest` 本地服务器 | `common/websocket/api_test.go:20-21`、`common/websocket/api_test.go:89-97` | API 测试通过 `gin.New()` + `httptest.NewRecorder` 走内存路由，不访问真实网络 |
| SSE 连接 | 直接 `NewSSEManager()` 注入 `TaskManager` | `common/websocket/api_test.go:59-61` | 不建立真实长连接；`HasConnection` 决定任务是否进入分发 |
| Agent 选人 | `GetAvailableAgents()` 空列表 | `common/websocket/task_manager.go:184-188` | 无可用 Agent 时返回「没有可用的Agent」，测试可据此断言失败分支 |
| 数据同步 git | `GIT_TERMINAL_PROMPT=0` | `common/websocket/update_api.go:241` | 禁止交互式凭据提示；`validateRef` 与 `allowedDataDirs` 限制输入，见 `common/websocket/update_api.go:54-77` |
| api-checker 目标 | `AIG_API_CHECKER_ALLOW_HTTP`、`AIG_API_CHECKER_ALLOW_PRIVATE_TARGETS` 默认 0 | `docker-compose.yml:45-46`、`services/api_checker/server.py:159-169` | 默认禁止明文 HTTP 与私网目标，测试不得依赖放宽开关 |
| api-checker 数据目录 | `AIG_API_CHECKER_DATA_DIR` 必须为 `/api-checker-data` 或其子路径 | `scripts/start_agent_container.sh:21-28` | 不满足直接退出 1；避免挂载卷越界 |

`newTestTaskManager` 在 `common/websocket/api_test.go:41-70` 完成「临时库 → `TaskStore`/`ModelStore` 初始化 → `AgentManager` + `SSEManager` 注入 → cleanup 关闭并删库」的完整隔离闭环；`buildFakeClone` 在 `common/websocket/update_api_test.go:34-51` 用 `t.TempDir()` 构造假克隆树，并由 `TestCopyDataDirs_selectiveDirs`（`common/websocket/update_api_test.go:53`）通过 `os.Chdir` 切换工作目录验证白名单复制。更多测试口径见 [`../unittest/unittest.md`](../unittest/unittest.md)，端到端场景见 [`../integration_test/integration_test.md`](../integration_test/integration_test.md)。

## 6. 共变耦合与修改清单

| 变更项 | 必须同步核对 | 验证命令 | 风险 |
|---|---|---|---|
| 升级 Go 版本 | `go.mod:3`、两份 Dockerfile 的 `golang:1.23.2-alpine`、`.github/workflows/go-test.yml:30`、`.github/workflows/yaml-lint.yml:28` | `go build ./...` 与 `go test ./... -count=1` | 版本漂移导致 CI 与镜像构建不一致 |
| 修改构建参数 | `CODEBUDDY.md:26`、`CODEBUDDY.md:29`、`Dockerfile:42`、`Dockerfile_Agent:16` | 两条 `CGO_ENABLED=0 go build` | 本地可运行但镜像缺少 `-trimpath` 等参数 |
| 新增/移动 `data/` 子目录 | `cmd/yamlcheck/main.go:234-241` 的 `categorizeFile`、`common/websocket/update_api.go:56-63` 的 `allowedDataDirs`、`.github/workflows/create-release.yml:56` 的打包清单 | `go run cmd/yamlcheck/main.go data/fingerprints data/vuln data/vuln_en` | 新目录既不被校验也不被同步 |
| 调整 Python 扫描器目录布局 | `common/utils/runtime_paths.go:12-33` 的四个环境变量、两份 Dockerfile 的 `COPY` 路径、`scripts/publish_pypi.py:27` 的 `MODULES` | `go test ./common/utils/...` | 运行期目录解析失败，子进程无法启动 |
| 修改 CI 触发路径 | `.github/workflows/go-test.yml:3-8`、`.github/workflows/yaml-lint.yml:3-12`、`.github/workflows/docker-publish.yml:3-7`、`.github/workflows/create-release.yml:3-6` | 手动 `workflow_dispatch` 复核 | 规则改动漏跑 yamlcheck 或测试 |
| 引入新的外部依赖 | `go.mod:5`、`services/api_checker/requirements.txt:1`、各 `pyproject.toml` | `go mod download` 对应镜像构建阶段 | 新增运行依赖未说明理由，违反仓库约束 |

共变原则：任何命令字面量变更必须同时更新本节映射表与 [`./deployment-and-runtime.md`](./deployment-and-runtime.md) 中的构建资产表，并以 CI 实际执行结果为准。
