---
kind: downstream-contract
scope: api-checker-reverse-proxy-and-cli
status: draft
origin: generated
source_paths: [common/apichecker/proxy.go, common/apichecker/proxy_transport_test.go, cmd/cli/cmd/api_checker.go, services/api_checker/server.py, services/api_checker/README.md, common/websocket/server.go]
symbols: [Handler, New, NewWithModelStore, Serve, Register, serveCheck, resolveVisibleModel, checkerRequestHeaders, stripServicePrefix, writeBadGateway, runAPIChecker, findAPICheckerDir, findAPICheckerPython, DetectRequest]
upstream: [integrations/topology-and-mapping.md, overview/system-architecture.md]
downstream: [integrations/index.md, integrations/downstream/llm-gateway.md]
---

# API Checker：Go 反向代理 ↔ Python SSE 服务契约

**边界**：被探测的模型中转站本身是 `[外部黑盒：本仓未包含服务端实现]`；checker 的 Python 实现在本仓 `services/api_checker/server.py`，Go 侧只做反向代理与服务端凭据注入。全量下游清单见 [`../index.md`](../index.md)。

## 1. 双进程符号调用树

- CLI：`ai-infra-guard api-checker ...`（别名 `relay-checker`，`cmd/cli/cmd/api_checker.go:36-47`）→ `runAPIChecker` `:53` → `findAPICheckerDir` `:113` / `findAPICheckerPython` `:91` → `exec.CommandContext` 拉起 `server.py` 或 `main.py`（`:63-76`）。
- 服务端：`NewWithModelStore(upstream, modelStore)`（`common/apichecker/proxy.go:80`）→ `Register(router)` `:124` → `Serve(c)` `:113`；`POST /api/v1/relay/check/stream` 走 `serveCheck` `:145-226`，其余路径走 `httputil.ReverseProxy`（`:95-107,119`）。
- Python：`POST /api/v1/relay/check/stream` → `api_relay_check_stream`（`services/api_checker/server.py:2094-2157`），`GET /api-checker/docs` 等见 `:2051-2078`。

## 2. 上游 URL 校验与 Register 挂载契约

`NewWithModelStore`（`common/apichecker/proxy.go:80-110`）对 upstream 做四道校验：

| 校验项 | 规则 | 错误语义 | 权威行号 |
|---|---|---|---|
| `url.Parse` | 必须可解析 | `parse API checker upstream` | `common/apichecker/proxy.go:81-84` |
| `Scheme` | 仅 `http` / `https` | `must use http or https` | `common/apichecker/proxy.go:85-87` |
| `Host` | 非空 | `host is required` | `common/apichecker/proxy.go:88-90` |
| `User` / `RawQuery` / `Fragment` | 必须全空 | `must not contain credentials, query, or fragment` | `common/apichecker/proxy.go:91-93` |

挂载表（`common/apichecker/proxy.go:124-129`）：`router.Any("/api/v1/relay/*path", h.Serve)`（`:125`，前缀常量 `RelayPrefix` `:38-40`）；`router.Any("/api-checker"+path, h.Serve)`（`:126-128`，`servicePaths` 为 `/docs`、`/redoc`、`/openapi.json`、`/healthz`，`:47-52`）。`stripServicePrefix` 仅做精确匹配去前缀（`common/apichecker/proxy.go:241-255`）；前端页面路径不注册（测试 `common/apichecker/proxy_transport_test.go:267`）。反向代理 `Director` 改写路径、过滤请求头、设置 `req.Host = target.Host`（`common/apichecker/proxy.go:97-102`）。

## 3. SSE 与转发头白名单

- `proxy.FlushInterval = -1`（`common/apichecker/proxy.go:104-106`）：每次写入立即刷新，支撑 checker 的长耗时 `text/event-stream`；测试 `common/apichecker/proxy_transport_test.go:117`。
- 转发头白名单 `forwardedRequestHeaders`：`Accept`、`Accept-Encoding`、`Content-Type`、`If-Modified-Since`、`If-None-Match`、`Range`、`User-Agent`、`X-Request-ID`（`common/apichecker/proxy.go:54-63`），由 `checkerRequestHeaders` 逐白名单复制（`:257-265`）。AIG 会话头不转发（测试 `common/apichecker/proxy_transport_test.go:293`）。
- 上游不可用时 `writeBadGateway` 返回 `status:1`、`message:"API checker upstream unavailable"`、`data:null` 且 `Cache-Control: no-store`（`common/apichecker/proxy.go:267-275`；测试 `:329`）。

## 4. serveCheck：服务端模型凭据解析（token 不回浏览器）

| 步骤 | 键 / 行为 | 权威行号 |
|---|---|---|
| 读取并限流 | `io.LimitReader`，`maxCheckRequestBytes = 1 << 20`，超限 `413` 中文 detail | `common/apichecker/proxy.go:44,146-154` |
| 选择器解析 | `checkSelector{use_configured_model, model_id}`；解析失败则原样转发 | `common/apichecker/proxy.go:140-143,158-162` |
| 手动模式 | 删除 `use_configured_model`、`model_id` 后转发 | `common/apichecker/proxy.go:163-177`；测试 `common/apichecker/proxy_transport_test.go:79-112` |
| 能力开关 | `modelStore == nil` 或 `configuredAuth == nil` → `503`；空 `model_id` → `400` | `common/apichecker/proxy.go:178-185` |
| 鉴权 | 调 `configuredAuth(c)`，`c.IsAborted()` 则退出 | `common/apichecker/proxy.go:186-189` |
| 取模型 | `modelStore.GetModelByUser(modelID, username)`，失败回退 `resolveVisibleModel` | `common/apichecker/proxy.go:191-195,228-239` |
| 注入凭据 | 删选择键；写 `payload["base_url"]`、`payload["api_key"]`、`payload["model"]` | `common/apichecker/proxy.go:201-210` |
| 默认语言 | `language` 为空则写 `"zh"` | `common/apichecker/proxy.go:211-214` |
| 转发 | 重置路径为 `/api/v1/relay/check/stream`，清 `RawPath` 后 `proxy.ServeHTTP` | `common/apichecker/proxy.go:216-225` |

注入的 `api_key` 只存在于发往 Python checker 的请求体（`common/apichecker/proxy.go:209`），不回浏览器；Python 侧日志只记后 3 位与 SHA-256（`services/api_checker/server.py:139-142`），并对文本做 `_redact_log_text`（`:152-154`）。`EnableConfiguredModelResolution` 在 `modelStore` 非空时挂上鉴权函数（`common/apichecker/proxy.go:131-138`）。

## 5. CLI 发现顺序与 Python 服务边界

| 项 | 发现顺序 / 默认值 | 权威行号 |
|---|---|---|
| 子命令 | `serve` / `server` → `server.py`，其余 → `main.py`；`serve` 不接收额外参数 | `cmd/cli/cmd/api_checker.go:63-71` |
| 根目录 | `AIG_API_CHECKER_DIR` → 从 cwd 与可执行文件目录逐级向上找 `services/api_checker` 或 `api_checker` | `cmd/cli/cmd/api_checker.go:113-154` |
| 目录有效性 | 含 `main.py`、`server.py`、`requirements.txt` 三个文件 | `cmd/cli/cmd/api_checker.go:156-163` |
| 解释器 | `AIG_API_CHECKER_PYTHON`（`exec.LookPath` + 绝对化）→ `python3` → `python` | `cmd/cli/cmd/api_checker.go:91-111` |
| 根路径 | 未显式设置时注入 `AIG_API_CHECKER_ROOT_PATH=/api-checker` | `cmd/cli/cmd/api_checker.go:77-81` |
| Python 根路径 | `AIG_API_CHECKER_ROOT_PATH` 去尾斜杠并补前导斜杠 | `services/api_checker/server.py:1985-1987` |
| Python 监听 | `HOST`（默认 `0.0.0.0`）、`PORT`（默认 `8000`） | `services/api_checker/server.py:2168-2169` |

Python `FastAPI` 关闭默认 `docs_url/redoc_url`（`services/api_checker/server.py:1993-1994`），自建 `/docs`、`/redoc`、`/healthz`（`:2051-2078`）；`/api-checker/openapi.json` 由 FastAPI 默认路由提供，Swagger/ReDoc 页面以 `PUBLIC_ROOT_PATH` 拼接该地址（`:2054,2062`）。`DetectRequest` 键为 `algorithm`（`full`/`quick`）、`base_url`、`api_key`、`model`、`language`（`zh`/`en`）、`iterations`、`no_think`（`services/api_checker/server.py:515-535`）。`base_url` 校验拒绝凭据、query/fragment、私网/环回目标（`services/api_checker/server.py:398-409`）。README 说明统一入口与命令行用法（`services/api_checker/README.md:74-80`）。Go 侧路由注册见 `common/websocket/server.go:47` 所在装配流程。

## 6. 共变耦合与修改清单（Co-Change Playbook）

- 改 `RelayPrefix` / `ServicePrefix` 或 `servicePaths`（`common/apichecker/proxy.go:38-52`）→ 同步 `Register`（`:124-129`）、`stripServicePrefix`（`:241-255`）与 `common/apichecker/proxy_transport_test.go:210`。
- 改 `checkSelector` 或注入键（`common/apichecker/proxy.go:140-143,206-214`）→ 同步 `DetectRequest`（`services/api_checker/server.py:515-535`）与 `common/apichecker/proxy_transport_test.go:79-112`。
- 改转发头白名单 → 同步 `common/apichecker/proxy.go:54-63` 与 `common/apichecker/proxy_transport_test.go:293`。
- 改 CLI `serve` 行为或默认根路径 → 同步 `cmd/cli/cmd/api_checker.go:63-81` 与 `services/api_checker/server.py:1985-1987`。
- 改 `FlushInterval` → 直接导致 SSE 事件被缓冲；回归 `common/apichecker/proxy_transport_test.go:117`，参见 [`llm-gateway.md`](llm-gateway.md) 的流式事件契约。
