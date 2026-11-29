---
kind: config-dict
scope: environment-variables-and-runtime-config
status: draft
origin: generated
source_paths: [common/websocket/config.go, common/utils/runtime_paths.go, pkg/database/config.go, pkg/database/model.go, common/agent/prompt_tasks.go, cmd/cli/cmd/webserver.go, cmd/cli/cmd/api_checker.go, cmd/cli/cmd/scan.go, cmd/agent/main.go, common/websocket/model_api.go, internal/gologger/gologger.go, trpc_go.yaml, docker-compose.yml, Dockerfile]
symbols: [LoadFileUploadConfigFromEnv, ResolveAgentScanDir, ResolveMcpScanDir, ResolveSkillScanDir, ResolvePromptSecurityDir, ResolveUvBin, LoadConfigFromEnv, AutoAddModels, getDefaultEvalModel, defaultAPICheckerURL, findAPICheckerDir, findAPICheckerPython, maskToken, maskValues]
upstream: [contracts/api-reference.md, contracts/error-codes.md]
downstream: [contracts/api/knowledge-and-models.md, contracts/api/tasks-and-system.md]
---

# 环境变量与运行时配置字典

本页登记仓库内全部运行期配置入口：Go 侧 `os.Getenv`/`os.LookupEnv`、CLI 标志默认值、Python 子进程与 API Checker 变量、容器注入但 Go 未读取的变量，以及优先级链与密钥不回显规则。路由与代理挂载见 [`api-reference.md`](api-reference.md)，配置缺失引发的错误文本见 [`error-codes.md`](error-codes.md)，模型 token 掩码的出参字段见 [`api/knowledge-and-models.md`](api/knowledge-and-models.md)。

## 1. Go 侧环境变量字典

| 变量 | 默认值 | 读取锚点 | 用途与优先级 |
|---|---|---|---|
| `AIG_SERVER` | 空；为空且未给 `--server` 时输出 `server is empty` 并退出 | `cmd/agent/main.go:30-42` | Agent 连接地址；CLI `--server` 标志优先，env 次之；WebSocket URL 由 server 值与 `/api/v1/agents/ws` 拼成（`cmd/agent/main.go:44`） |
| `AIG_API_CHECKER_URL` | `http://127.0.0.1:8000`；compose 注入 `http://agent:8000` | `cmd/cli/cmd/webserver.go:74-79`（`os.LookupEnv`）、`common/websocket/server.go:81-93` | webserver 的 `--api-checker-url` 默认值；空值时跳过 `apichecker.Handler.Register`；上游必须是 http 或 https 绝对地址（`common/apichecker/proxy.go:80-93`） |
| `AIG_API_CHECKER_ROOT_PATH` | 未配置时由 CLI 写入子进程 `/api-checker` | `cmd/cli/cmd/api_checker.go:78-80`（`os.LookupEnv`）；Python 侧 `services/api_checker/server.py:1985` 默认空串 | 仅 `serve`/`server` 子命令下注入（`cmd/cli/cmd/api_checker.go:65-81`）；compose 亦显式注入（`docker-compose.yml:42`） |
| `AIG_API_CHECKER_DIR` | 从 cwd 与可执行文件目录向上查找 `services/api_checker` 或 `api_checker` | `cmd/cli/cmd/api_checker.go:31-34`、`:113-154` | 有效目录需同时含 `main.py`、`server.py`、`requirements.txt`（`:156-164`）；无效时返回 `AIG_API_CHECKER_DIR 不是有效的 checker 目录` |
| `AIG_API_CHECKER_PYTHON` | 依次 `exec.LookPath("python3")`、`python` | `cmd/cli/cmd/api_checker.go:31-34`、`:91-111` | 指定 Python 解释器；找不到时返回 `未找到 Python 解释器，请安装 Python 3.10+ 或设置 AIG_API_CHECKER_PYTHON` |
| `AIG_AGENT_SCAN_DIR` | `/app/agent-scan`，相对名 `agent-scan` | `common/utils/runtime_paths.go:12`、`:19-21` | `ResolveAgentScanDir`；候选链见第 4 节 |
| `AIG_MCP_SCAN_DIR` | `/app/mcp-scan`，相对名 `mcp-scan` | `common/utils/runtime_paths.go:13`、`:23-25` | `ResolveMcpScanDir`；MCP 扫描子进程工作目录 |
| `AIG_SKILL_SCAN_DIR` | `/app/skill-scan`，相对名 `skill-scan` | `common/utils/runtime_paths.go:14`、`:27-29` | `ResolveSkillScanDir`；Skill 扫描子进程工作目录 |
| `AIG_PROMPT_SECURITY_DIR` | `/app/AIG-PromptSecurity`，相对名 `AIG-PromptSecurity` | `common/utils/runtime_paths.go:15`、`:31-33` | `ResolvePromptSecurityDir`；`GetJailBreak` 据此读 `strategy_map.json`（`common/websocket/knowledge2_api.go:332-340`） |
| `AIG_UV_BIN` | `exec.LookPath("uv")`，再回退 `/usr/local/bin/uv` | `common/utils/runtime_paths.go:16`、`:35-47` | `ResolveUvBin`；都没有时返回 `unable to locate uv; set AIG_UV_BIN to override the path` |
| `FILE_UPLOAD_DIR` | `./uploads` | `common/websocket/config.go:27-49` | `LoadFileUploadConfigFromEnv`；`ValidateConfig` 转绝对路径、建目录并测可写（`:51-99`）；注意容器里的 `UPLOAD_DIR` 不被 Go 读取 |
| `DB_PATH` | `db/tasks.db`；容器注入 `/app/db/tasks.db` | `pkg/database/config.go:35-56` | `LoadConfigFromEnv`；`InitDB` 以 WAL、`_timeout=5000`、`cache=shared` 打开（`:58-78`） |
| `eval_base_url` | 空；缺失即报错 | `common/agent/prompt_tasks.go:47-60` | `getDefaultEvalModel` 三项必须同时非空，否则返回 `env not set`；成功时 `Limit` 固定为 1000 |
| `eval_api_key` | 空；缺失即报错 | `common/agent/prompt_tasks.go:49` | 评测模型凭据，与另两项共用校验 |
| `eval_model` | 空；缺失即报错 | `common/agent/prompt_tasks.go:50` | 评测模型名，与另两项共用校验 |
| `MODEL` | 空；为空时不自动建模型 | `pkg/database/model.go:205-225` | `AutoAddModels` 仅在 `models` 表计数为 0 且三项均非空时生效，写入 `ModelID` 为 `system_default`、`Note` 为 `系统默认内置` |
| `TOKEN` | 空；为空时不自动建模型 | `pkg/database/model.go:214` | 与 `MODEL`、`BASE_URL` 同时判断 |
| `BASE_URL` | 空；为空时不自动建模型 | `pkg/database/model.go:215` | 与 `MODEL`、`TOKEN` 同时判断 |
| `USERPROFILE` | 平台相关 | `common/utils/chromium/screenshot.go:195-196` | 仅 Windows 下定位 Chrome/Chromium 可执行文件，非服务端主链配置 |

Go 侧还有一类「写出但不读取」的变量：`common/websocket/update_api.go:241` 在 git clone 子进程环境中追加 `GIT_TERMINAL_PROMPT=0` 以禁用交互式凭据提示；本页按读取点口径不把它计入 Go 配置项。

## 2. 容器注入但 Go 侧未读取

以下变量在 `docker-compose.yml` 或 `Dockerfile` 中注入，但仓库 Go 代码中不存在读取点，按约定如实标注。

| 变量 | 注入位置与值 | Go 侧读取点 | 说明 |
|---|---|---|---|
| `APP_ENV` | `docker-compose.yml:10`、`Dockerfile:87`，值 `production` | `[仓库内未找到 Go 侧读取点]` | 仅作为部署标识存在 |
| `UPLOAD_DIR` | `docker-compose.yml:11`、`Dockerfile:88`，值 `/app/uploads` | `[仓库内未找到 Go 侧读取点]` | 实际上传目录由 `FILE_UPLOAD_DIR` 控制（`common/websocket/config.go:44`） |
| `TZ` | `docker-compose.yml:13`、`:40`、`Dockerfile:90`，值 `Asia/Shanghai` | `[仓库内未找到 Go 侧读取点]` | 由基础镜像与 libc 消费，Go 业务代码未显式读取 |
| `PYTHONUNBUFFERED` | `Dockerfile:91`，值 `1` | `[仓库内未找到 Go 侧读取点]` | 由 Python 运行时消费，影响 stdout 行缓冲 |
| `PYTHONDONTWRITEBYTECODE` | `Dockerfile_Agent:100` | `[仓库内未找到 Go 侧读取点]` | 由 Python 运行时消费 |
| `DEBIAN_FRONTEND` | `Dockerfile_Agent:23` | `[仓库内未找到 Go 侧读取点]` | 构建期 apt 行为控制 |
| `GIT_TERMINAL_PROMPT` | `common/websocket/update_api.go:241` 写入 `0` | `[仓库内未找到 Go 侧读取点]` | Go 仅设置子进程环境，不读取 |

## 3. Python 子进程与 API Checker 环境变量

| 变量 | 默认值 | 读取锚点 | 用途 |
|---|---|---|---|
| `LLM_API_KEY` | 空 | `skill-scan/skill_scan/main.py:65`、`mcp-scan/mcp_scan/main.py:66` | 扫描器 API Key 首选来源 |
| `OPENAI_API_KEY` | 空 | `skill-scan/skill_scan/main.py:66`、`mcp-scan/mcp_scan/main.py:67` | `LLM_API_KEY` 为空时的回退 |
| `OPENROUTER_API_KEY` | 空 | `mcp-scan/mcp_scan/main.py:68`、`mcp-scan/mcp_scan/redteam/orchestrator.py:35`、`services/api_checker/ventor_qtest/runner/cli.py:179` | MCP 扫描第三顺位 Key；红队与 qtest 也读取 |
| `API_KEY` | 空 | `mcp-scan/mcp_scan/redteam/orchestrator.py:35` | `OPENROUTER_API_KEY` 缺失时的回退 |
| `LLM_MODEL` | 空 | `skill-scan/skill_scan/main.py:70`、`mcp-scan/mcp_scan/main.py:72` | 扫描器模型名首选来源 |
| `OPENAI_MODEL` | 空 | `skill-scan/skill_scan/main.py:71`、`mcp-scan/mcp_scan/main.py:73` | 模型名回退 |
| `LLM_BASE_URL` | 空 | `skill-scan/skill_scan/main.py:75`、`mcp-scan/mcp_scan/main.py:77` | 模型端点首选来源 |
| `OPENAI_BASE_URL` | 空 | `skill-scan/skill_scan/main.py:76`、`mcp-scan/mcp_scan/main.py:78` | 端点回退 |
| `MCP_TIMEOUT_SECONDS` | `30` | `mcp-scan/mcp_scan/utils/mcp_tools.py:58` | MCP 工具调用超时秒数 |
| `AIG_EVAL_DIR` | 依次尝试 cwd 下 `data/eval` 与包目录下 `data/eval` | `compliance/aig_compliance/model_check.py:76-82` | 评测数据目录覆盖 |
| `AIG_API_CHECKER_CORS_ORIGINS` | 空串（不启用自定义 CORS） | `services/api_checker/server.py:2038-2046` | 逗号分隔的允许来源 |
| `AIG_API_CHECKER_DATA_DIR` | 包目录下 `runtime`（不同模块各自定义） | `services/api_checker/algorithms/common.py:24-26`、`services/api_checker/algorithms/pamela.py:38`、`services/api_checker/ventor_qtest/runner/orchestrator.py:34-37`；compose `:43` | checker 运行数据根，容器挂载 `/api-checker-data` |
| `AIG_API_CHECKER_ROOT_PATH` | 空串 | `services/api_checker/server.py:1985` | Swagger/路由根路径；CLI 在 serve 模式下默认注入 `/api-checker` |
| `AIG_API_CHECKER_LOG_LEVEL` | `INFO` | `services/api_checker/server.py:108`；`Dockerfile_Agent:104` | checker 日志级别 |
| `AIG_API_CHECKER_MAX_JOBS` | `20` | `services/api_checker/server.py:164`；`docker-compose.yml:44` | 最大并发任务数 |
| `AIG_API_CHECKER_ALLOW_HTTP` | 关闭 | `services/api_checker/server.py:175`；`docker-compose.yml:45` | 是否允许 HTTP 目标 |
| `AIG_API_CHECKER_ALLOW_PRIVATE_TARGETS` | 关闭 | `services/api_checker/server.py:176`；`docker-compose.yml:46` | 是否允许私网目标 |
| `AIG_API_CHECKER_BASELINES` | `DATA_DIR/baselines.json` | `services/api_checker/algorithms/common.py:28-30` | 基线数据文件覆盖 |
| `AIG_PAMELA_REFERENCE` | `PAMELA_DIR/reference/distributions.json` | `services/api_checker/algorithms/pamela.py:42-45` | PAMELA 参考指纹库覆盖 |
| `HOST` | `0.0.0.0` | `services/api_checker/server.py:2168` | uvicorn 监听地址 |
| `PORT` | `8000` | `services/api_checker/server.py:2169` | uvicorn 监听端口 |
| `AIG_API_CHECKER_SMOKE_PORT` | `18080` | `services/api_checker/tests/smoke_http.py:20` | 仅测试使用 |

应用技能侧另有 `AIG_TARGET_TOKEN`、`AIG_TARGET_BASE_URL`、`AIG_TARGET_MODEL`（`skills/aig-agent-redteam/scripts/common/llm_client.py:48-50`）与 `AIG_DATA_DIR`、`AIG_ROOT`（`skills/aig-agent-redteam/scripts/aig_data.py:115-121`），属于随仓技能脚本而非 webserver/Agent 运行链。

## 4. 覆盖优先级链与 CLI 默认值表

运行时目录解析统一走 `common/utils/runtime_paths.go:49-112`：① 环境变量（`collectRuntimeDirCandidates` 的 `addCandidate(os.Getenv(envName))`，`:92`）；② 容器绝对路径 `/app/...`（`:93`）；③ 从 `os.Getwd()` 与 `os.Executable()` 所在目录起，最多向上 8 层拼接相对目录名（`:60-69`、`:95-109`）。命中第一个存在的目录即返回（`:51-57`），全部失败返回 `unable to locate 名称; set 变量 to override the path`。

`ResolveUvBin`（`common/utils/runtime_paths.go:35-47`）优先级为：`AIG_UV_BIN` → `exec.LookPath("uv")` → `/usr/local/bin/uv`。`DB_PATH` 优先级为环境变量 → `db/tasks.db`（`pkg/database/config.go:48-55`）。`FILE_UPLOAD_DIR` 优先级为环境变量 → `./uploads`（`common/websocket/config.go:33-49`）。`AIG_API_CHECKER_URL` 经 `os.LookupEnv` 成为 flag 默认值，命令行显式传参可覆盖（`cmd/cli/cmd/webserver.go:66-79`）。`eval_*` 与 `MODEL`/`TOKEN`/`BASE_URL` 无 CLI 覆盖入口，见第 1 节。

| CLI 子命令 | 标志 | 默认值 | 锚点 |
|---|---|---|---|
| webserver | `--server` | `127.0.0.1:8088` | `cmd/cli/cmd/webserver.go:65` |
| webserver | `--api-checker-url` | `defaultAPICheckerURL()`，即 env 或 `http://127.0.0.1:8000` | `cmd/cli/cmd/webserver.go:66-71`、`:74-79` |
| webserver | 注入 `Options` | `TimeOut:10`、`RateLimit:200`、`FPTemplates:"data/fingerprints"`、`AdvTemplates:"data/vuln"`、`WebServer:true` | `cmd/cli/cmd/webserver.go:47-55` |
| agent | `--server` | 空，随后回退 `AIG_SERVER` | `cmd/agent/main.go:30-42` |
| scan | `--target` / `-t` | 空数组 | `cmd/cli/cmd/scan.go:98` |
| scan | `--file` / `-f` | 空串 | `cmd/cli/cmd/scan.go:99` |
| scan | `--output` / `-o` | 空串 | `cmd/cli/cmd/scan.go:100` |
| scan | `--json` | `false` | `cmd/cli/cmd/scan.go:101` |
| scan | `--timeout` | `5` 秒 | `cmd/cli/cmd/scan.go:102` |
| scan | `--proxy-url` | 空串 | `cmd/cli/cmd/scan.go:103` |
| scan | `--header` | 空数组 | `cmd/cli/cmd/scan.go:104` |
| scan | `--limit` | `200` | `cmd/cli/cmd/scan.go:105` |
| scan | `--fps` | `data/fingerprints` | `cmd/cli/cmd/scan.go:106` |
| scan | `--vul` | `data/vuln` | `cmd/cli/cmd/scan.go:107` |
| scan | `--list-vul` / `--check-vul` / `--localscan` / `--ai` | 均 `false` | `cmd/cli/cmd/scan.go:108-111` |
| scan | `--hunyuan-token` / `--deepseek-token` | 空串 | `cmd/cli/cmd/scan.go:112-113` |
| scan | `--lang` | `zh` | `cmd/cli/cmd/scan.go:114` |
| api-checker | 子命令参数 | 原样透传；`serve`/`server` 不接受额外参数 | `cmd/cli/cmd/api_checker.go:36-47`、`:63-71` |

## 5. 密钥不回显与日志配置

模型凭据的对外掩码由 `common/websocket/model_api.go:83-106` 实现：常量 `maskedToken` 为 `********`；`maskToken` 对空串返回空串，否则固定返回掩码串（`:87-92`）；泛型 `maskValues` 保留所有键并将值统一替换为掩码串（`:97-106`）。列表与详情出参均调用这两个函数（`common/websocket/model_api.go:145`、`:150-151`、`:220`、`:225-226`）。更新时掩码串代表「沿用原值」：`token` 仅在非空且不等于掩码串时写库（`:440-442`），`extra_headers`/`extra_body` 若含掩码值会先从库读回原值再合并（`:446-520`）。`resolveTaskAPIUsername` 缺省为 `api_user`（`common/websocket/api.go:155-167`），不读取或回显凭据。数据库侧显式关闭参数插值：`gormlogger.Config` 的 `ParameterizedQueries: true`，`LogLevel: Warn`，`SlowThreshold: 1s`（`pkg/database/config.go:70-77`），避免 token 与 `extra_headers` 被展开进日志。

日志框架有两套：tRPC-Go 侧由 `trpc_go.yaml:1-13` 配置，`plugins.log.default` 含 console writer（level `info`）与 file writer（level `debug`，路径 `./logs/trpc.log`，`max_size:10` MB、`max_backups:10`、`max_age:7`、`compress:false`）。`internal/gologger` 侧定义 `ErrorLevel`/`WarnLevel`/`InfoLevel`/`DebugLevel`/`TraceLevel`（`internal/gologger/gologger.go:32-38`），`LogFormatter.Format` 按级别着色、输出 `时间戳 级别 文件:行号` 并将结构化字段编码为 JSON（`:102-164`）；`scan` 子命令把日志级别设为 `InfoLevel`（`cmd/cli/cmd/scan.go:73-74`）。容器在 `Dockerfile:98` 声明 `/app/uploads`、`/app/db`、`/app/data`、`/app/logs` 为卷，日志落盘路径与 tRPC 配置一致。

## 6. 共变耦合与修改清单

- 改 `LoadFileUploadConfigFromEnv`（`common/websocket/config.go:39-49`）→ 同步容器 `UPLOAD_DIR` 注入（`docker-compose.yml:11`、`Dockerfile:88`）的语义说明，并在 [`api-reference.md`](api-reference.md) 核对 images 路由的 `uploads/` 拼接（`common/websocket/server.go:131`）。
- 改 `common/utils/runtime_paths.go:11-17` 的常量或候选链（`:49-112`）→ 同步 agent-scan、mcp-scan、skill-scan、AIG-PromptSecurity 四个子进程的启动目录与 `AIG_UV_BIN` 解析。
- 改 `AutoAddModels`（`pkg/database/model.go:205-225`）→ 同步 `MODEL`/`TOKEN`/`BASE_URL` 的默认值表与 [`api/knowledge-and-models.md`](api/knowledge-and-models.md) 的模型字段字典。
- 改 `getDefaultEvalModel`（`common/agent/prompt_tasks.go:47-60`）→ 同步 `eval_*` 三项必填约束与 `env not set` 文案（见 [`error-codes.md`](error-codes.md)）。
- 改 `maskToken`/`maskValues`（`common/websocket/model_api.go:83-106`）→ 同步更新接口的掩码恢复逻辑（`:440-520`）与 `ParameterizedQueries` 设置（`pkg/database/config.go:70-77`），确保密钥既不回显也不落日志。
- 改 `trpc_go.yaml` 的日志路径或级别 → 同步容器卷声明（`Dockerfile:98`）与 `gologger` 的级别设置（`cmd/cli/cmd/scan.go:74`）。
- 新增环境变量时先确认是否存在 `os.Getenv`/`os.LookupEnv` 或 Python `os.environ` 读取点；无读取点则按第 2 节格式标注 `[仓库内未找到 Go 侧读取点]`，不得臆测用途。
