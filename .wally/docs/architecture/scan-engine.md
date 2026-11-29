---
kind: component
scope: scan-engine
status: draft
origin: generated
source_paths: [common/fingerprints/parser/token.go, common/fingerprints/parser/synax.go, common/fingerprints/parser/parser.go, common/fingerprints/preload/preload.go, common/fingerprints/preload/version_range.go, common/fingerprints/preload/mlfow.go, pkg/vulstruct/advisory.go, pkg/vulstruct/scanner.go, internal/mcp/scanner.go, internal/mcp/plugins.go, common/runner/runner.go]
symbols: [ParseTokens, TransFormExp, Rule.Eval, AdvisoryEval, Config, RunFpReqs, EvalFpVersion, parseVersionRange, intersectVersionRanges, AdvisoryEngine, GetAdvisories, Scanner.RegisterPlugin, NewYAMLPlugin, CalcSecScore]
upstream: [INDEX.md, overview/system-architecture.md, architecture/agent-worker.md]
downstream: [integrations/downstream/python-scanners.md, integrations/downstream/task-server.md, contracts/configuration.md, operations/pitfalls-and-adr.md]
---

# 核心引擎：指纹 DSL、版本区间、CVE 匹配与 MCP 插件

本页覆盖纯 Go 扫描路径的完整判定链：YAML → 词法 → AST → HTTP 并发探测 → 版本提取 → CVE 区间求值 → 安全评分，以及并列的 MCP 插件扫描器。Python 子进程的调用边界见 [Python 扫描子进程](../integrations/downstream/python-scanners.md)，远程知识库端点见 [任务服务端](../integrations/downstream/task-server.md)，引擎被执行端拉起的时序见 [任务编排与 Agent 执行端](agent-worker.md)，规则目录与语言环境变量见 [配置契约](../contracts/configuration.md)。

## 1. 指纹 DSL 编译链：ParseTokens → TransFormExp → Rule.Eval

词法器把表达式切成 `Token{name, content}`（`common/fingerprints/parser/token.go:29-32`）。关键字分两组，决定了同一套 AST 的两种输入：

| 函数 | 允许的关键字 | 比较运算符 | 源码锚点 |
|---|---|---|---|
| `ParseTokens` | `body` / `header` / `icon` / `hash` | `=` `==` `!=` `~=` | `common/fingerprints/parser/token.go:37-47`、`:70-72` |
| `ParseAdvisorTokens` | `version` / `is_internal` | 上四项 + `>` `>=` `<` `<=` | `common/fingerprints/parser/token.go:59-66`、`:75-77` |

`parseTokensWithOptions`（`common/fingerprints/parser/token.go:80-118`）逐 rune 扫描：双引号进入 `parseQuotedText`，支持 `\"` 转义与末尾反斜杠报错（`:121-139`）；`= ~ ! | & > <` 进入 `parseOperator`，按最长前缀匹配（`:142-164`），因此 `==` 不会被切成两个 `=`；括号直接成 token；空白跳过；其余走 `parseKeyword`，未知文本报 `unknown text:`（`:194-205`）。`CheckBalance` 用计数器校验括号配对（`:170-191`）。

`transfromRule`（`common/fingerprints/parser/parser.go:95-104`）串起三步：词法 → 括号平衡 → `TransFormExp`。后者建立 `Rule{root Exp}`（`common/fingerprints/parser/synax.go:41-43`、`:77-89`），AST 节点只有三类：`dslExp{op,left,right,cacheRegx}`、`logicExp{op,left,right}`、`bracketExp{inner}`（`:45-72`）。`parseExpr` 处理 `&&`/`||`，并对右值是 `*bracketExp` 的情况交换左右以抬高括号优先级（`:92-120`）；`parsePrimaryExpr` 要求「关键字 + 运算符 + 文本」三元组，正则运算符 `~=` 时预编译并缓存 `regexp.Regexp`（`:123-178`、`:154-160`），非法正则直接返回错误。

`Rule.Eval(config *Config)`（`common/fingerprints/parser/synax.go:220-283`）的四个输入来自 `Config{Body, Header, Icon int32, Hash}`（`common/fingerprints/parser/parser.go:74-80`），其中 `icon` 用 `strconv.Itoa(int(config.Icon))` 转字符串（`:232-234`）。求值前两侧统一 `strings.ToLower`（`:239-240`），运算符语义为：`==` 全等、`=` 包含、`!=` 不包含、`~=` 正则命中（`:242-253`）；`&&`/`||` 均短路（`:255-271`）。任一未知左值或运算符会 `panic`，不是返回 false。

`compileMatchers`（`common/fingerprints/parser/parser.go:129-155`）在加载期做一条硬约束：同一 `HttpRule` 内 `hash` 匹配器不得与非 `hash` 匹配器共存，否则报 `hash matcher cannot coexist with other matcher types`，也不允许 `hash` 与其他字段写在同一个表达式里（`:139-152`）。这条约束由 `Rule.hashUsage()` 的 AST 遍历实现（`common/fingerprints/parser/synax.go:406-436`）。`InitFingerPrintFromData` 对 `Http` 与 `Version` 两组规则都执行编译（`common/fingerprints/parser/parser.go:113-126`）。

## 2. 并发探测、根路径缓存与版本区间求解

`preload.Runner.RunFpReqs(uri, concurrent, faviconHash)`（`common/fingerprints/preload/preload.go:76-173`）用 `sizedwaitgroup.New(concurrent)` 控制并发（`:77`），每个 `FingerPrint` 一个 goroutine，外加 `CollectedFpReqs()` 中的自定义识别器（当前仅 `Mlflow{}`，`:44-49`、`:150-169`）。

| 环节 | 精确行为 | 源码锚点 |
|---|---|---|
| URI 规整 | `strings.TrimRight(uri, "/")` | `common/fingerprints/preload/preload.go:80` |
| 根路径复用 | 先 `r.hp.Get(uri+"/", nil)` 取 `indexCache`，规则 `Path=="/" && Method=="GET"` 直接复用 | `common/fingerprints/preload/preload.go:82`、`:91-92` |
| 其余请求 | POST 走 `r.hp.POST(uri+Path, Data, nil)`，其余走 GET；出错 `continue` | `common/fingerprints/preload/preload.go:94-102` |
| 响应哈希 | `sha256.Sum256(resp.Data)` 转 hex 字符串 | `common/fingerprints/preload/preload.go:107-108` |
| 求值输入 | `Config{Body: DataStr, Header: GetHeaderRaw(), Icon: faviconHash, Hash: respHash}` | `common/fingerprints/preload/preload.go:109-114` |
| 空匹配器 | `len(req.GetDsl()) == 0` 时视为命中 | `common/fingerprints/preload/preload.go:117-126` |
| 命中后 | 调 `EvalFpVersion`，把 `Info.Metadata["type"]` 写入 `FpResult.Type` | `common/fingerprints/preload/preload.go:128-145` |
| 去重 | 同名保留版本号非空者 | `common/fingerprints/preload/preload.go:177-199` |

调用点在 `common/runner/runner.go:312`：`r.fpEngine.RunFpReqs(fullUrl, 10, faviconHash)`，并发固定为 **10**，与 `-limit` 的 200 无关；`faviconHash` 取自 `utils.GetFaviconBytes` + `utils.FaviconHash`，取不到时置 0（`:305-309`）。`isInternal` 初值 true，URL 含 `127.0.0.1` 或 `localhost` 时置 false（`:314-319`），该布尔会进入 CVE 的 `is_internal` 判定。

`EvalFpVersion`（`common/fingerprints/preload/preload.go:209-302`）遍历 `fp.Version` 规则：无 `VersionRange` 时用 `(?i)` 前缀编译 `Extractor.Regex`，`Group` 越界则回退到最后一个子匹配（`:256-284`）；有 `VersionRange` 时调用 `parseVersionRange` 收集区间，最后 `intersectVersionRanges` 求交（`:287-299`）。`versionRange{min, max, minInclusive, maxInclusive}`（`common/fingerprints/preload/version_range.go:28-33`）支持两种语法：Maven 风格 `[a,b]` / `(a,b)`（`:43-69`）与比较式 `>=` / `>` / `<=` / `<` / `==` / `=` / 裸版本号（`:78-124`）。`applyLowerBound`/`applyUpperBound` 取最紧边界，同值时包含性按逻辑与收窄（`:134-168`）；`isValid` 拒绝 `min > max` 与「同值但任一端开区间」（`:170-184`）；`intersectVersionRanges` 在多区间求交后要求至少一个边界非空（`:213-236`）。

自定义识别器 `Mlflow`（`common/fingerprints/preload/mlfow.go:31-94`）不走 DSL：`Match` 用浏览器 UA 请求根路径并查找 `<title>MLflow</title>`（`:37-49`），`GetVersion` 抽取 JS 路径、定位特征串后正则 `\d+\.\d+\.\d+` 取版本（`:57-89`）。

## 3. CVE 匹配：AdvisoryEngine 与版本 DSL 复用

`VersionVul{Info, Rule, RuleCompile, References}`（`pkg/vulstruct/scanner.go:46-51`）自定义 `UnmarshalYAML` 把 `Rule` 声明为 `*string`，缺失该键直接报 `missing required field 'rule'`（`:53-78`）。`ReadVersionVul`（`:82-121`）在 `Rule == ""` 时把 `RuleCompile` 置 nil（`:93-96`），否则复用 `ParseAdvisorTokens` → `CheckBalance` → `TransFormExp` 编译为同一套 AST（`:100-119`）。

`AdvisoryEngine{ads []VersionVul}`（`pkg/vulstruct/advisory.go:33-35`）提供三种装载方式：

| 方法 | 行为 | 源码锚点 |
|---|---|---|
| `LoadFromDirectory(dir)` | 目录则 `utils.ScanDir`，否则单文件；只处理 `.yaml`；单文件解析失败整体返回错误，读文件失败仅告警跳过 | `pkg/vulstruct/advisory.go:43-72` |
| `LoadFromHost(host, lang)` | 请求 `http://<host>/api/v1/knowledge/vulnerabilities?page=1&size=9999&lang=<lang>`，逐条 `ReadVersionVul`，解析失败仅告警 | `pkg/vulstruct/advisory.go:74-90` |
| `GetAdvisories(packageName, version, isInternal)` | 先按 `Info.FingerPrintName` 精确过滤，再按版本区间求值 | `pkg/vulstruct/advisory.go:96-111` |

`GetAdvisories` 的条件是：仅当 `version != "" && ad.Rule != ""` 时才调用 `ad.RuleCompile.AdvisoryEval(&parser.AdvisoryConfig{Version: version, IsInternal: isInternal})`（`pkg/vulstruct/advisory.go:102-105`）；否则无条件收录（`:106-108`）。CLI 侧的 `initVulnerabilityDB`（`common/runner/runner.go:701-727`）按 `LoadRemote` 选择远程/本地，本地路径在 `Language == "en"` 时给目录名追加 `_en`（`:710-714`），加载完打 `count` 日志并回调 `Step01`。

`Rule.AdvisoryEval`（`common/fingerprints/parser/synax.go:327-404`）与 `Rule.Eval` 共用 AST 但输入为 `AdvisoryConfig`。比较前先 `versionCheck`：去 `v` 前缀、`latest` → `999`、空串 → `0`（`common/fingerprints/parser/synax.go:293-322`），预发布标签用 `([0-9])-?([A-Za-z]+)([0-9]*)$` 单独保留（`:288`、`:304-314`），避免把 `3.11.0rc2` 压成 `3.11.02`。版本解析失败两侧都回退 `0.0.0`（`:341-350`）。运算符中 `=` 与 `==` 都映射为 `Equal`（`:352-355`），`is_internal` 直接返回 `config.IsInternal`（`:370-371`），逻辑运算同样短路（`:376-392`）。

## 4. MCP 插件引擎与四种连接类型

`internal/mcp.Scanner`（`internal/mcp/scanner.go:40-52`）持有 `PluginConfigs`、`aiModel`、`client`、`callback`、`codePath` 与 `language`，`NewScanner` 默认语言 `zh`（`:72-85`）。插件装载的精确路径逻辑：`filepath.Join(filepath.Dir(os.Executable()), "data", "mcp")`，不存在则退回 `os.Getwd()` 下的同名相对路径（`internal/mcp/scanner.go:138-152`），`RegisterPlugin` 只加载 `.yaml`（`:158-166`）；传入非空 `plugins` 时按 `plugin.Info.ID` 白名单过滤（`:167-176`）；零插件返回「未加载任何插件」（`:181-183`）。`NewYAMLPlugin`（`internal/mcp/plugins.go:53-66`）用 yaml.v3 反序列化 `PluginConfig`，其键为 `info.id` / `info.name` / `info.description` / `info.author` / `info.categories`、`rules`、`prompt_template`（`:35-45`），单条 `Rule` 为 `{name, pattern, description}`（`:47-51`）。

| 输入形态 | 入口 | 连接实现与超时 | 源码锚点 |
|---|---|---|---|
| 本地命令 | `InputCommand` | `client.NewStdioMCPClient(command, argv)` + `InitMcpClient` | `internal/mcp/scanner.go:187-197` |
| URL | `InputUrl` | 依次尝试后缀 `""` / `/mcp` / `/sse`，每个先 Streamable 再 SSE | `internal/mcp/scanner.go:199-221` |
| SSE | `InputSSELink` | `NewSSEMCPClient`，`http.Client{Timeout: 10 * time.Second}` | `internal/mcp/scanner.go:223-235` |
| Streamable HTTP | `InputStreamLink` | `NewStreamableHttpClient`，`WithHTTPTimeout(10*time.Second)` | `internal/mcp/scanner.go:237-248` |
| 代码目录 | `InputCodePath` | `filepath.Abs` 后存 `codePath` | `internal/mcp/scanner.go:250-257` |

问题级别为 `low` / `medium` / `high` / `critical`（`internal/mcp/plugins.go:68-76`），连接类型 `MCPType` 为 `command` / `sse` / `stream` / `code`（`:78-85`），`Issue` 字段为 `title` / `description` / `level` / `suggestion` / `risk_type`（`:87-94`）。`ParseIssues`（`:111-147`）用 `<result>...</result>` 块正则提取；`SummaryResult`（`:149-197`）在 prompt 中要求模型把结果包进 `<arg>`，并声明只保留 critical/high/medium。`tmpWriter.Write` 按换行切分并逐行回调（`internal/mcp/scanner.go:290-310`），`Finally` 冲刷残留缓存（`:312-319`）。`SetLanguage` 把 `zh-CN` 归一为 `zh`（`:259-270`）。

## 5. 不变量与阈值（真实代码值）

| 项 | 真实值 | 不变量说明 | 源码锚点 |
|---|---|---|---|
| 指纹探测并发 | `10` | 写死在调用点，不受 `-limit=200` 影响 | `common/runner/runner.go:312` |
| favicon 失败回退 | `0` | 哈希取不到时用 0，`icon` DSL 仍可求值 | `common/runner/runner.go:305-309` |
| 内网标记 | `127.0.0.1` / `localhost` → `isInternal=false` | 进入 CVE 的 `is_internal` 求值 | `common/runner/runner.go:314-319` |
| 响应哈希 | `sha256` 的 hex 字符串 | 仅对原始 `resp.Data` 计算 | `common/fingerprints/preload/preload.go:107-108` |
| MCP HTTP 超时 | `10 * time.Second` | SSE 与 Streamable 两处一致 | `internal/mcp/scanner.go:224`、`:238` |
| MCP 默认语言 | `zh`，`zh-CN` → `zh` | 影响 prompt 语言注入 | `internal/mcp/scanner.go:81`、`:259-270` |
| 版本 `latest` | `999` | 保证 `latest` 大于常规三段版本 | `common/fingerprints/parser/synax.go:295-297` |
| 版本解析失败 | `0.0.0` | 实际值与规则值两侧均回退 | `common/fingerprints/parser/synax.go:341-350` |
| 区间合法性 | `min > max` 或同值开区间 → 错误 | `isValid` 拒绝 | `common/fingerprints/preload/version_range.go:170-184` |
| 区间求交 | 至少一个边界非空，否则失败 | 空交集视为无版本信息 | `common/fingerprints/preload/version_range.go:231-233` |
| hash 匹配器 | 不得与非 hash 匹配器共存 | 加载期拒绝而非运行期忽略 | `common/fingerprints/parser/parser.go:139-152` |
| 大小写 | 两侧 `strings.ToLower` | 指纹匹配大小写不敏感 | `common/fingerprints/parser/synax.go:239-240` |
| 严重度分桶 | `critical/high/高危/严重/高/危急` → high；`medium/中危/中等` → medium；`low/info/低/信息` → low；其余 unknown | 与 yamlcheck 的 `isValidSeverity` 对齐 | `common/runner/runner.go:747-758` |
| 安全分基线 | `100`，无漏洞直接返回 100 | `total == 0` 分支 | `common/runner/runner.go:761-781` |
| 扣分 | high `-70`、medium `-30`、low `-10`，下限 `0` | 绝对扣分制 | `common/runner/runner.go:782-787` |

一个容易踩坑的耦合：`normalizeSeverity` 会产出 `unknown`，但 `CalcSecScore` 的 `switch` 只有 `SeverityHigh` / `SeverityMedium` 两个显式分支，`default` 把 `unknown` 与 `low` 一起按 `-10` 计（`common/runner/runner.go:764-773`）。因此拼写错误的严重度并不会被忽略，而是静默按低危扣分；规则文件应在 CI 用 `cmd/yamlcheck` 先行校验。

## 共变耦合与修改清单（Co-Change Playbook）

| 变更动作 | 必须同改的协同点 | 依据 |
|---|---|---|
| 新增 DSL 关键字 | `token.go` 常量、`ParseTokens` 与 `ParseAdvisorTokens` 关键字列表、`parsePrimaryExpr` 的 case 分支、`Eval`/`AdvisoryEval` 的取值分支 | `common/fingerprints/parser/token.go:37-66`、`common/fingerprints/parser/synax.go:129-163`、`:227-238`、`:337-374` |
| 改运算符语义 | 最长前缀表、AST 编译的三元组校验、两套 Eval 的 switch、yamlcheck 校验器 | `common/fingerprints/parser/token.go:143-157`、`common/fingerprints/parser/synax.go:242-253`、`:351-369` |
| 改 `Config` 字段 | `RunFpReqs`/`EvalFpVersion` 的赋值点、`hashUsage` 守卫、所有 YAML 规则 | `common/fingerprints/parser/parser.go:74-80`、`common/fingerprints/preload/preload.go:109-114`、`:234-239` |
| 改探测并发或根路径缓存 | `common/runner/runner.go:312` 的固定值 10、`indexCache` 的 `Path=="/" && Method=="GET"` 条件、目标限流配置 | `common/fingerprints/preload/preload.go:82`、`:91-92`、`common/runner/runner.go:312` |
| 改版本区间语法 | `parseVersionRange` 两种语法分支、`String()` 输出、`intersectVersionRanges` 求交规则、`EvalFpVersion` 的 extractor 回退 | `common/fingerprints/preload/version_range.go:35-132`、`:186-236` |
| 改 CVE 装载端点 | `LoadFromHost` 的 URL 模板、Web 端 `/api/v1/knowledge/vulnerabilities` 分页参数、语言 `_en` 目录后缀 | `pkg/vulstruct/advisory.go:75`、`common/runner/runner.go:707-714` |
| 新增 MCP 连接类型 | `MCPType` 常量、`Scanner` 的 `Input*` 方法、`data/mcp` 插件 YAML 的提示词 | `internal/mcp/plugins.go:78-85`、`internal/mcp/scanner.go:187-257` |
| 调整安全评分 | `normalizeSeverity` 别名集与 `cmd/yamlcheck` 的 `isValidSeverity` 必须同步；扣分常量写死，需同步报告文档 | `common/runner/runner.go:747-796` |
