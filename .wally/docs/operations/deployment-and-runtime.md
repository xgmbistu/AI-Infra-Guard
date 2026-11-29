---
kind: operations
scope: deployment-and-runtime
status: draft
origin: generated
source_paths: [Dockerfile, Dockerfile_Agent, docker-compose.yml, docker-compose.images.yml, start.sh, scripts/start_agent_container.sh, common/websocket/server.go, common/websocket/agent.go, common/websocket/config.go, pkg/database/config.go, trpc_go.yaml, services/api_checker/server.py, common/websocket/update_api.go, common/utils/runtime_paths.go, .github/workflows/create-release.yml]
symbols: [RunWebServer, HandleAgentWebSocket, staticFS, setupIdentityMiddleware, LoadConfigFromEnv, InitDB, HandleGetUpdateStatus, dataDirsDefault]
upstream: [operations/dev-and-test.md, overview/glossary.md]
downstream: [operations/runbook-and-observability.md, devops/test-env-deploy.md, devops/env.md]
---

# 部署形态与运行期资产契约

本页描述 A.I.G 的构建资产、容器进程拓扑、磁盘目录契约与安全边界。命令与参数逐字取自 `Dockerfile`、`Dockerfile_Agent`、两份 compose 文件及 `scripts/start_agent_container.sh`；诊断信号见 [`./runbook-and-observability.md`](./runbook-and-observability.md)，构建命令见 [`./dev-and-test.md`](./dev-and-test.md)。`webserver`、`agent`、`Session` 等术语依 [`../overview/glossary.md`](../overview/glossary.md) 保持一致。

## 1. 构建资产表

| 资产 | 阶段/基础镜像 | 关键动作 | 锚点 |
|---|---|---|---|
| `Dockerfile` 阶段一 | `node:22-alpine` | `corepack enable` + `pnpm@latest`；`pnpm install --frozen-lockfile --ignore-scripts`；`pnpm build` | `Dockerfile:3`、`Dockerfile:6`、`Dockerfile:14`、`Dockerfile:20` |
| `Dockerfile` 阶段二 | `golang:1.23.2-alpine` | 先 `rm -rf ./common/websocket/static/*`，再从前端构建产物 `COPY --from=frontend-builder /app/frontend/dist/ ./common/websocket/static/` | `Dockerfile:23`、`Dockerfile:35`、`Dockerfile:36` |
| `Dockerfile` 构建命令 | 同上 | `CGO_ENABLED=0 GOOS=linux go build -ldflags="-s -w" -trimpath -buildvcs=false -o ai-infra-guard ./cmd/cli/main.go` | `Dockerfile:42` |
| `Dockerfile` 运行阶段 | `python:3.12-alpine` | 安装 `uv` 到 `/usr/local/bin`；复制二进制、`trpc_go.yaml`、`CHANGELOG.md`、`data/`；`uv sync --no-dev` 安装 agent-scan | `Dockerfile:45`、`Dockerfile:56`、`Dockerfile:62-72` |
| `Dockerfile` 声明 | 同上 | `EXPOSE 8088`；`VOLUME` 四个挂载点；`HEALTHCHECK` 用 `pgrep ai-infra-guard`；`CMD ["/app/start.sh"]` | `Dockerfile:95`、`Dockerfile:98`、`Dockerfile:101-102`、`Dockerfile:105` |
| `Dockerfile_Agent` 阶段一 | `golang:1.23.2-alpine` | `CGO_ENABLED=0 GOOS=linux go build -ldflags="-s -w" -trimpath -buildvcs=false -o agent ./cmd/agent` | `Dockerfile_Agent:2`、`Dockerfile_Agent:16` |
| `Dockerfile_Agent` 运行阶段 | `python:3.12-slim` | 安装 `chromium`、`nmap`、`nmap` 沙箱与中文字体；`uv sync` 装 AIG-PromptSecurity，`pip install -r requirements.txt` 装 mcp-scan/agent-scan，`uv sync` 装 skill-scan，venv 装 api-checker | `Dockerfile_Agent:21`、`Dockerfile_Agent:30-45`、`Dockerfile_Agent:52-72` |
| `Dockerfile_Agent` 安全与入口 | 同上 | 创建 uid 1000 的 `agent` 用户；`chmod 4755` chrome-sandbox；`ENTRYPOINT ["/app/start_agent_container.sh"]` | `Dockerfile_Agent:86-94`、`Dockerfile_Agent:111` |
| `start.sh` | 容器内 | 创建 `db`/`uploads`/`logs`、`touch logs/trpc.log`、`exec ./ai-infra-guard webserver --server 0.0.0.0:8088` | `start.sh:13`、`start.sh:23`、`start.sh:27` |
| `scripts/start_agent_container.sh` | 容器内 | 校验 `AIG_API_CHECKER_DATA_DIR` 必须为 `/api-checker-data` 或其子路径；先起 uvicorn，再守护并重启 agent 进程 | `scripts/start_agent_container.sh:21-28`、`scripts/start_agent_container.sh:34-36`、`scripts/start_agent_container.sh:50-52` |
| `docker-compose.yml` | 源码构建路径 | 两服务均 `build.context: .`，分别用 `Dockerfile`/`Dockerfile_Agent` | `docker-compose.yml:3-5`、`docker-compose.yml:33-35` |
| `docker-compose.images.yml` | 预构建镜像路径 | `zhuquelab/aig-server:latest` 与 `zhuquelab/aig-agent:latest`，无 `build` 段 | `docker-compose.images.yml:6`、`docker-compose.images.yml:29` |
| 发布包 | CI 产物 | `create-release.yml` 把 `docker-compose.images.yml` 复制为 `docker-compose.yml`，并建 `db`/`log`/`uploads` 空目录 | `.github/workflows/create-release.yml:55-62` |

前端产物在 `Dockerfile:35-36` 被写入 `common/websocket/static/`，而 Go 侧通过 `//go:embed static/*`（`common/websocket/server.go:44-45`）把 `staticFS` 编入二进制，因此运行期**没有独立前端构建步骤**。

## 2. 运行期进程拓扑

`RunWebServer`（`common/websocket/server.go:47`）在 `0.0.0.0:8088` 提供 SPA、Swagger 与 `/api/v1/` 路由，其中 Agent WebSocket 注册点为 `v1.GET("/agents/ws", agentManager.HandleAgentWebSocket())`（`common/websocket/server.go:279`）。Agent 端心跳常量 `maxMessageSize=512MB`、`pongWait=120s`、`pingPeriod=96s`、`writeWait=60s` 定义于 `common/websocket/agent.go:35-40`。Agent 容器内由 `start_agent_container.sh` 同时守护 uvicorn（8000）与 agent 二进制。

```mermaid
flowchart LR
    BR["浏览器 8088"] -->|"HTTP 与 SSE"| WS["webserver 8088"]
    WS -->|"WebSocket 注册与分发"| AG["agent 进程"]
    AG -->|"task_assign"| PY["Python 扫描子进程"]
    PY -->|"stdout JSON 行"| AG
    AG -->|"WS 事件"| WS
    AG -->|"HTTP 8000"| AC["api-checker"]
    WS -->|"DB_PATH"| DB["db/tasks.db"]
    WS -->|"embed.FS"| FE["static SPA"]
    AC -->|"数据目录"| VOL["api-checker-data 卷"]
```

拓扑要点：

| 进程 | 监听/连接方式 | 启动命令来源 | 依赖 |
|---|---|---|---|
| webserver | `0.0.0.0:8088`，对外暴露 | `start.sh:27` | `DB_PATH` 指向 SQLite；`trpc.InitTrpc("./trpc_go.yaml")` 见 `common/websocket/server.go:49` |
| agent | 主动连 `AIG_SERVER=webserver:8088` | `scripts/start_agent_container.sh:51` | `AIG_*_DIR` 解析 Python 目录，`AIG_UV_BIN` 解析 uv，见 `common/utils/runtime_paths.go:12-16` |
| api-checker | `0.0.0.0:8000`，仅容器内部 `expose` | `scripts/start_agent_container.sh:34-36` | `AIG_API_CHECKER_ROOT_PATH=/api-checker`、`AIG_API_CHECKER_DATA_DIR=/api-checker-data`，见 `Dockerfile_Agent:100-104` |

`docker-compose.yml:22-24` 让 webserver 等待 agent `service_healthy`；而 `docker-compose.images.yml:42-44` 则让 agent 等待 webserver `service_healthy`。两份 compose 的依赖方向相反，排障时须先确认用的是哪条路径。

## 3. 磁盘目录契约

| 路径 | 用途 | 生产者/消费者 | 锚点 |
|---|---|---|---|
| `data/fingerprints/` | 指纹 DSL 规则，判定组件是什么 | `Runner.initFingerprints` 加载；`yamlcheck` 校验 | `common/websocket/update_api.go:47` |
| `data/vuln/`、`data/vuln_en/` | 中英文 CVE 规则，判定组件有什么漏洞 | `AdvisoryEngine` 加载；`yamlcheck` 校验 | `common/websocket/update_api.go:47` |
| `data/mcp/` | MCP 安全检测插件 YAML | `internal/mcp` 加载 | `common/websocket/update_api.go:47` |
| `data/eval/` | 越狱评测 JSON 数据集 | AIG-PromptSecurity 子进程读取 | `common/websocket/update_api.go:47` |
| `data/agents/` | Agent 配置数据 | 服务端配置接口 | `common/websocket/update_api.go:47` |
| `db/tasks.db` | GORM/SQLite 任务、模型、事件持久化 | `LoadConfigFromEnv` 默认 `db/tasks.db`，容器覆盖为 `/app/db/tasks.db` | `pkg/database/config.go:46-56`、`Dockerfile:89` |
| `uploads/` | 分片上传与合并产物 | `FILE_UPLOAD_DIR` 默认 `./uploads`，容器为 `/app/uploads` | `common/websocket/config.go:33-36`、`Dockerfile:88` |
| `logs/trpc.log` | tRPC 滚动日志 | `trpc_go.yaml` 文件输出 | `trpc_go.yaml:6-12` |
| `/api-checker-data` | api-checker 扫描结果/状态数据卷 | 仅 agent 容器挂载 named volume | `docker-compose.yml:53-54`、`scripts/start_agent_container.sh:30-31` |

数据同步入口 `HandleGetUpdateStatus`（`common/websocket/update_api.go:123-140`）与 `HandleTriggerDataUpdate`（`common/websocket/update_api.go:154-191`）只同步 `dataDirsDefault = "fingerprints,vuln,vuln_en,mcp,eval,agents"`（`common/websocket/update_api.go:47`），且 `allowedDataDirs`（`common/websocket/update_api.go:56-63`）拒绝目录名越界。同步过程先 `git clone --depth 1 --branch main`，再复制到工作目录（`common/websocket/update_api.go:232-256`）。

## 4. 宿主机卷映射与安全边界

| 映射 | 宿主机侧 | 容器侧 | compose 文件 |
|---|---|---|---|
| 数据规则 | `./data` | `/app/data` | `docker-compose.yml:16`、`docker-compose.images.yml:16` |
| 数据库 | `./db` | `/app/db` | `docker-compose.yml:17`、`docker-compose.images.yml:17` |
| 日志 | `./logs` | `/app/logs` | `docker-compose.yml:18`、`docker-compose.images.yml:18` |
| 上传 | `./uploads` | `/app/uploads` | `docker-compose.yml:19`、`docker-compose.images.yml:19` |
| api-checker 数据 | named volume `api-checker-data` | `/api-checker-data` | `docker-compose.yml:54`、`docker-compose.yml:74-75` |

| 安全项 | 配置值 | 位置 | 影响 |
|---|---|---|---|
| 能力 | `cap_add: SYS_ADMIN` | `docker-compose.yml:48-49`、`docker-compose.images.yml:34-35` | agent 容器具备高权限，须与宿主机隔离 |
| seccomp | `security_opt: seccomp:unconfined` | `docker-compose.yml:50-51`、`docker-compose.images.yml:36-37` | 关闭系统调用过滤 |
| 共享内存 | `shm_size: 2gb` | `docker-compose.yml:52`、`docker-compose.images.yml:38` | 供 Chromium 使用 |
| 网络 | bridge 网络 `ai-infra-guard-network` | `docker-compose.yml:70-73` | 仅 webserver 映射 8088；agent 的 8000 仅 `expose` |
| 认证 | `setupIdentityMiddleware` 仅读取 `username` 请求头，缺省为 `public_user`，不校验凭据 | `common/websocket/server.go:384-397` | **无认证机制，不得公网暴露 8088** |
| 明文/私网目标 | `AIG_API_CHECKER_ALLOW_HTTP=0`、`AIG_API_CHECKER_ALLOW_PRIVATE_TARGETS=0` | `docker-compose.yml:45-46`、`services/api_checker/server.py:159-169` | 默认拒绝 HTTP 与私网探测目标 |

注意 `start.sh:13` 创建的是 `/ai-infra-guard/db`、`/ai-infra-guard/uploads`、`/ai-infra-guard/logs`，而容器环境变量指向 `/app/db` 等（`Dockerfile:88-89`）；实际目录由 `InitDB` 的 `os.MkdirAll`（`pkg/database/config.go:61-64`）与 `ensureUploadDir`（`common/websocket/config.go:61-74`）兜底创建。这是启动脚本与运行期路径不一致但在容器内仍可工作的历史遗留。

## 5. 健康检查与端口

| 对象 | 健康检查 | 间隔/超时/重试 | 锚点 |
|---|---|---|---|
| webserver 镜像 | `HEALTHCHECK ... CMD pgrep ai-infra-guard || exit 1` | 30s / 3s / start 5s / 3 次 | `Dockerfile:101-102` |
| webserver compose（源码路径） | `curl http://localhost:8088/` | 30s / 3s / start 5s / 3 次 | `docker-compose.yml:26-31` |
| webserver compose（镜像路径） | `curl http://localhost:8088/` | 30s / 3s / 3 次 | `docker-compose.images.yml:23-27` |
| agent 镜像 | `gosu agent:agent .../python -c urllib.request.urlopen('http://127.0.0.1:8000/healthz')` | 30s / 5s / start 10s / 3 次 | `Dockerfile_Agent:108-109` |
| agent compose | 同上 uvicorn `/healthz` | 30s / 5s / start 10s / 3 次 | `docker-compose.yml:58-69` |
| api-checker 应用 | `GET /healthz` 返回 `status`、`version`、`max_jobs`、`allow_http_targets` 等 | 由 uvicorn 提供 | `services/api_checker/server.py:2067-2075` |

端口契约：webserver 对外 8088（`docker-compose.yml:7-8`），agent WS 注册端点 `/api/v1/agents/ws`（`common/websocket/server.go:279`），api-checker 仅容器内 8000（`Dockerfile_Agent:106`、`docker-compose.yml:37-38`）。uvicorn 入口默认读 `HOST`/`PORT` 环境变量，默认 `0.0.0.0:8000`（`services/api_checker/server.py:2168-2169`）。更多环境配置见 [`../devops/env.md`](../devops/env.md)。

## 6. 共变耦合与修改清单

| 变更项 | 必须同步核对 | 验证动作 | 风险 |
|---|---|---|---|
| 升级前端构建工具 | `Dockerfile:3-20` 的 node/pnpm 阶段、`frontend/package.json`、`frontend/pnpm-lock.yaml` | `docker-compose build webserver` | embed 的静态资源过期或构建失败 |
| 升级 Go 基础镜像 | `Dockerfile:23`、`Dockerfile_Agent:2`、`go.mod:3` | `go build ./...` 后镜像构建 | 与 CI 工具链漂移 |
| 修改 `DB_PATH`/`UPLOAD_DIR` | `Dockerfile:88-89`、`docker-compose.yml:11-12`、`docker-compose.images.yml:12-13`、`pkg/database/config.go:46-56`、`common/websocket/config.go:44-46` | 启动后确认 `db/tasks.db` 与上传目录可写 | 卷挂载与新路径错位，数据落空目录 |
| 增删 `data/` 子目录 | `common/websocket/update_api.go:47`、`common/websocket/update_api.go:56-63`、两份 compose 的 `./data` 映射、发布包 `.github/workflows/create-release.yml:56` | 调用同步接口后核对目录 | 新规则不被同步或发布 |
| 调整 api-checker 安全开关 | `docker-compose.yml:44-47`、`services/api_checker/server.py:159-169`、`scripts/start_agent_container.sh:21-28` | 检查 `/healthz` 回显 | 意外放开私网/明文目标 |
| 调整健康检查 | `Dockerfile:101-102`、`Dockerfile_Agent:108-109`、两份 compose 的 `healthcheck` 段 | 观察 `depends_on` 是否按预期放行 | 依赖方向反转导致启动死锁 |

共变原则：任何卷或端口变更必须同步更新本节表格与 [`./dev-and-test.md`](./dev-and-test.md) 的启动命令表，并在部署前复核「无认证不得公网暴露」这条硬约束；未验证的部署/集成项须在交付说明中如实标注。
