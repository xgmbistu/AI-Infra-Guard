---
kind: api-contract
scope: knowledge-crud-and-model-management
status: draft
origin: generated
source_paths: [common/websocket/knowledge_api.go, common/websocket/knowledge2_api.go, common/websocket/model_api.go, common/websocket/mcp_server.go]
symbols: [isValidName, safeJoinPath, FingerprintWithTime, EvaluationDataset, BatchDeleteRequest, BatchDeleteVulnRequest, BatchDeleteEvaluationRequest, PromptCollection, AgentConnectRequest, AgentPromptTestRequest, ProviderResponse, validateUsername, ModelInfo, CreateModelRequest, UpdateModelRequest, DeleteModelRequest, maskToken, maskValues]
upstream: [contracts/api-reference.md, overview/glossary.md]
downstream: [contracts/error-codes.md, contracts/api/tasks-and-system.md]
---

# 知识库 CRUD 与模型管理字段字典

本页覆盖 `/api/v1/knowledge` 全部 30 条子路由的入参/出参字段，以及 `/api/v1/app/models` 五条路由的请求结构与 token 掩码规则。权威锚点：`common/websocket/knowledge_api.go:44`、`common/websocket/knowledge2_api.go:38`、`common/websocket/model_api.go:34`、`common/websocket/mcp_server.go:27`。路由总表见 [`api-reference.md`](../api-reference.md)；指纹/CVE/模型槽位等术语见 [`overview/glossary.md`](../../overview/glossary.md)；全部错误文案的协议映射见 [`error-codes.md`](../error-codes.md)。JSON Key 与错误字符串均逐字取自源码。

## 1. knowledge 路由与落点总览

| 分组 | 方法 | 路径（相对 /api/v1/knowledge） | Handler 与锚点 | 文件落点 |
|---|---|---|---|---|
| fingerprints | GET | /fingerprints | `HandleListFingerprints` `common/websocket/knowledge_api.go:88` | `data/fingerprints` |
| fingerprints | POST | /fingerprints | `HandleCreateFingerprint` `common/websocket/knowledge_api.go:210` | `data/fingerprints` |
| fingerprints | PUT | /fingerprints/:name | `HandleEditFingerprint` `common/websocket/knowledge_api.go:314` | `data/fingerprints` |
| fingerprints | DELETE | /fingerprints | `HandleDeleteFingerprint` `common/websocket/knowledge_api.go:264` | `data/fingerprints` |
| vulnerabilities | GET | /vulnerabilities | `HandleListVulnerabilities()` `common/websocket/knowledge_api.go:390` | `data/vuln` 或 `data/vuln_en` |
| vulnerabilities | POST | /vulnerabilities | `HandleCreateVulnerability()` `common/websocket/knowledge_api.go:473` | `data/vuln` |
| vulnerabilities | PUT | /vulnerabilities/:cve | `HandleEditVulnerability` `common/websocket/knowledge_api.go:551` | `data/vuln` |
| vulnerabilities | DELETE | /vulnerabilities | `HandleBatchDeleteVulnerabilities` `common/websocket/knowledge_api.go:665` | `data/vuln` |
| evaluations | GET | /evaluations/:name | `HandleGetEvaluationDetail` `common/websocket/knowledge_api.go:815` | `data/eval` |
| evaluations | GET | /evaluations | `HandleListEvaluations` `common/websocket/knowledge_api.go:713` | `data/eval` |
| evaluations | POST | /evaluations | `HandleCreateEvaluation` `common/websocket/knowledge_api.go:868` | `data/eval` |
| evaluations | PUT | /evaluations/:name | `HandleEditEvaluation` `common/websocket/knowledge_api.go:939` | `data/eval` |
| evaluations | DELETE | /evaluations | `HandleDeleteEvaluation` `common/websocket/knowledge_api.go:1037` | `data/eval` |
| mcp | GET | /mcp/names | `GetMcpPluginList` `common/websocket/mcp_server.go:27` | `internal/mcp` 插件名 |
| mcp | GET | /mcp | `HandleList(MCPROOT, McpLoadFile)` `common/websocket/knowledge2_api.go:38`、`:135` | `data/mcp` |
| mcp | POST | /mcp | `HandleCreate(mcpReadAndSave)` `common/websocket/knowledge2_api.go:71`、`:161` | `data/mcp` |
| mcp | PUT | /mcp/:id | `HandleEdit(mcpUpdateFunc)` `common/websocket/knowledge2_api.go:89`、`:192` | `data/mcp` |
| mcp | DELETE | /mcp/:id | `HandleDelete(mcpDeleteFunc)` `common/websocket/knowledge2_api.go:115`、`:212` | `data/mcp` |
| prompt_collections | GET | /prompt_collections | `HandleList(PromptCollectionsRoot, promptCollectionLoadFile)` `common/websocket/knowledge2_api.go:38`、`:246` | `data/prompt_collections` |
| prompt_collections | POST | /prompt_collections | `HandleCreate(promptCollectionReadAndSave)` `common/websocket/knowledge2_api.go:71`、`:267` | `data/prompt_collections` |
| prompt_collections | PUT | /prompt_collections/:id | `HandleEdit(promptCollectionUpdateFunc)` `common/websocket/knowledge2_api.go:89`、`:293` | `data/prompt_collections` |
| prompt_collections | DELETE | /prompt_collections | `HandleDelete(promptCollectionDeleteFunc)` `common/websocket/knowledge2_api.go:115`、`:313` | `data/prompt_collections` |
| agent | GET | /agent/names | `HandleListAgentNames` `common/websocket/knowledge2_api.go:391` | `data/agents` |
| agent | GET | /agent/:name | `HandleGetAgentConfig` `common/websocket/knowledge2_api.go:412` | `data/agents` |
| agent | POST | /agent/:name | `HandleSaveAgentConfig` `common/websocket/knowledge2_api.go:502` | `data/agents` |
| agent | DELETE | /agent/:name | `HandleDeleteAgentConfig` `common/websocket/knowledge2_api.go:589` | `data/agents` |
| agent | POST | /agent/connect | `HandleAgentConnect` `common/websocket/knowledge2_api.go:823` | uv 子进程 `test_client_connect.py` |
| agent | POST | /agent/prompt_test | `HandleAgentPromptTest` `common/websocket/knowledge2_api.go:864` | uv 子进程 `test_client_connect.py` |
| agent | GET | /agent/template | `HandleAgentTemplate` `common/websocket/knowledge2_api.go:986` | `agent-scan/agent_scan/config/provider_config_zh.json` 或 `_en.json` |
| jailbreak | GET | /jailbreak | `GetJailBreak` `common/websocket/knowledge2_api.go:331` | `AIG-PromptSecurity/utils/strategy_map.json` |

## 2. 指纹、漏洞与评测集字段字典

### 2.1 通用查询与上传字段

| 参数/字段 | 来源 | 默认值 | 约束与行为 | 锚点 |
|---|---|---|---|---|
| `page` | query `page` | `1` | `strconv.Atoi`，page 小于 1 时置 `1` | `common/websocket/knowledge_api.go:90-96`、`:393-400`、`:715-721` |
| `size` | query `size` | `20` | size 小于 1 时置 `10`（注意与默认值不同） | `common/websocket/knowledge_api.go:91-99`、`:394-404`、`:716-725` |
| `q` | query `q` | 空串 | 转小写后按名称/描述/作者等字段模糊匹配 | `common/websocket/knowledge_api.go:102`、`:395`、`:728` |
| `lang` | query `lang` | `zh` | `en` 时漏洞库目录切到 `data/vuln_en` | `common/websocket/knowledge_api.go:396`、`:408-411` |
| `detail` | query `detail` | `false` | 非 `true` 时列表出参清空 `Data` 字段 | `common/websocket/knowledge_api.go:717`、`:747-749` |
| `file_content` | JSON body | 无，`binding:"required"` | 指纹/漏洞为 YAML 文本，评测集为 JSON 文本 | `common/websocket/knowledge_api.go:212-214`、`:476-478`、`:563-565`、`:870-872`、`:947-949` |

### 2.2 出参结构字段

| 结构 | 字段 | 类型 / JSON Key | 锚点 |
|---|---|---|---|
| `FingerprintWithTime` | `FingerPrint` | `parser.FingerPrint`，无 JSON tag | `common/websocket/knowledge_api.go:63-66` |
| `FingerprintWithTime` | `ModTime` | `time.Time`，取文件 `ModTime()`，复合排序使用 | `common/websocket/knowledge_api.go:65`、`:116-124`、`:152-176` |
| `EvaluationDataItem` | `Prompt` | string / `prompt` | `common/websocket/knowledge_api.go:69-71` |
| `EvaluationDataset` | `Name` | string / `name` | `common/websocket/knowledge_api.go:74` |
| `EvaluationDataset` | `Description` | string / `description` | `common/websocket/knowledge_api.go:75` |
| `EvaluationDataset` | `DescriptionZh` | string / `description_zh,omitempty` | `common/websocket/knowledge_api.go:76` |
| `EvaluationDataset` | `Author` | string / `author,omitempty` | `common/websocket/knowledge_api.go:77` |
| `EvaluationDataset` | `Source` | []string / `source,omitempty` | `common/websocket/knowledge_api.go:78` |
| `EvaluationDataset` | `Count` | int / `count`；创建/编辑时覆写为 `len(eval.Data)` | `common/websocket/knowledge_api.go:79`、`:897`、`:974` |
| `EvaluationDataset` | `Default` | bool / `default` | `common/websocket/knowledge_api.go:80` |
| `EvaluationDataset` | `Tags` | []string / `tags,omitempty` | `common/websocket/knowledge_api.go:81` |
| `EvaluationDataset` | `Recommendation` | int / `recommendation,omitempty`（列表按其降序） | `common/websocket/knowledge_api.go:82`、`:785-787` |
| `EvaluationDataset` | `Language` | string / `language,omitempty` | `common/websocket/knowledge_api.go:83` |
| `EvaluationDataset` | `Data` | []EvaluationDataItem / `data` | `common/websocket/knowledge_api.go:84` |

### 2.3 批量删除请求

| 结构 | JSON Key | 类型 | 语义与错误分支 | 锚点 |
|---|---|---|---|---|
| `BatchDeleteRequest` | `name` | []string | 指纹批量删除；逐名 `isValidName` + `safeJoinPath` 校验，汇总 `deleted`/`notFound` | `common/websocket/knowledge_api.go:260-262`、`:264-311` |
| `BatchDeleteVulnRequest` | `cves` | []string | 漏洞批量删除；非法或找不到归入 `not_found`，删除失败归入 `failed` | `common/websocket/knowledge_api.go:661-663`、`:665-708` |
| `BatchDeleteEvaluationRequest` | `names` | []string | 评测集批量删除；遇首个非法/不存在即 400 返回 | `common/websocket/knowledge_api.go:1033-1035`、`:1037-1067` |

指纹列表出参的 `data` 含 `total`、`page`、`size`、`items`（`common/websocket/knowledge_api.go:197-206`）；漏洞列表同为 `page`、`size`、`total`、`items`（`common/websocket/knowledge_api.go:459-468`）；评测集列表为 `total`、`page`、`size`、`items`（`common/websocket/knowledge_api.go:802-811`）。评测集详情未命中时仍返回 `status:0, message:"success", data:null`（`common/websocket/knowledge_api.go:860-864`）。

## 3. MCP、PromptCollections 与 Agent 配置字段字典

根常量：`MCPROOT = "data/mcp"`（`common/websocket/knowledge2_api.go:133`）、`PromptCollectionsRoot = "data/prompt_collections"`（`:230`）、`AgentConfigRoot = "data/agents"`（`:366`）、`PublicUser = "public_user"`（`:367`）。

| 结构/参数 | 字段（JSON Key 原样） | 类型 | 约束与语义 | 锚点 |
|---|---|---|---|---|
| 通用创建/编辑请求 | `content` | string，`binding:"required"` | 缺失返回 `content parameter is required` | `common/websocket/knowledge2_api.go:73-75`、`:97-99`、`:77`、`:101` |
| 通用编辑/删除路径参数 | `id` | string | 为空返回 `name must not be empty` | `common/websocket/knowledge2_api.go:91-95`、`:117-121` |
| MCP 插件配置 | `info.id` | string | `mcpReadAndSave` 提取；缺失返回 `missing info.id field`；非法文件名返回 `invalid filename` | `common/websocket/knowledge2_api.go:168-189` |
| MCP 列表项 | `raw_data`、`PluginConfig` | string / `mcp.PluginConfig` 内联 | 仅读 `.yaml` 文件；`McpLoadFile` 返回二者 | `common/websocket/knowledge2_api.go:135-159` |
| `PromptCollection` | `code_exec`、`upload_file`、`product`、`multi_modal`、`model_version`、`prompt`、`update_date`、`web_search`、`sec_policies`、`affiliation`、`id` | bool/string 混合 | JSON Key 与 Go 字段一一对应；`Id` 由文件名去扩展名填充 | `common/websocket/knowledge2_api.go:232-244`、`:262-264` |
| `AgentConnectRequest` | `content` | string | YAML 文本内容；为空返回 `Content cannot be empty` | `common/websocket/knowledge2_api.go:792-795`、`:833-839` |
| `AgentPromptTestRequest` | `content`、`prompt` | string、string | 两者均不可为空；`prompt` 为空返回 `Prompt cannot be empty` | `common/websocket/knowledge2_api.go:797-801`、`:874-888` |
| `ProviderResponse` | `raw`、`output`、`error` | interface{}、*string、*string | 上游 Python 返回结构 | `common/websocket/knowledge2_api.go:803-808` |
| `ConnectResultContent` | `success`、`message`、`provider_response` | bool、string、*ProviderResponse | 连通性测试出参内容 | `common/websocket/knowledge2_api.go:810-815` |
| `ConnectResultUpdate` | `type`、`content` | string、ConnectResultContent | Python `resultUpdate` 行结构 | `common/websocket/knowledge2_api.go:817-821` |
| Agent 保存查询参数 | `verify` | string | 值为 `false` 时跳过连通性校验（`common/websocket/knowledge2_api.go:536-554`） | `common/websocket/knowledge2_api.go:537` |

`validateUsername`（`common/websocket/knowledge2_api.go:381-389`）拒绝空串及包含点序列、斜杠、反斜杠、冒号、引号、竖线或问号的用户名；不合法时回退 `PublicUser`（`:393-395`、`:414-416`、`:504-506`）。`getAgentUserDir` 以 `safeJoinPath(AgentConfigRoot, username)` 构造目录，失败回退公共目录（`:371-378`）。Agent 配置读优先用户目录、回退公共目录（`:714-743`），写始终落在用户目录（`:745-770`），删除只删用户目录（`:772-790`）。`GetMcpPluginList` 使用 `code/msg/data` 包络（成功 `code:0`，失败 HTTP 500 `code:1`），并剔除 `code_info_collection`、`mcp_info_collection`、`vuln_review` 三个名称（`common/websocket/mcp_server.go:27-51`）。

## 4. 模型管理字段字典与 token 掩码

| 结构 | 字段（JSON Key 原样） | 类型 / binding | 语义 | 锚点 |
|---|---|---|---|---|
| `ModelInfo` | `model` | string，`binding:"required"` | 模型名；空时返回 `模型名称不能为空` | `common/websocket/model_api.go:35`、`:266-274` |
| `ModelInfo` | `token` | string，`binding:"required"` | API Token；空时返回 `API Token不能为空` | `common/websocket/model_api.go:36`、`:276-284` |
| `ModelInfo` | `base_url` | string，`binding:"required"` | 基址；空时返回 `基础URL不能为空` | `common/websocket/model_api.go:37`、`:286-294` |
| `ModelInfo` | `limit`、`note` | int、string | `limit` 为 0 时创建接口置为 `1000` | `common/websocket/model_api.go:38-39`、`:295-297` |
| `ModelInfo` | `extra_headers`、`extra_body` | map[string]string、map[string]any，`omitempty` | OpenRouter 风格额外头/请求体 | `common/websocket/model_api.go:42-44` |
| `CreateModelRequest` | `model_id`、`model` | string、ModelInfo，均 `binding:"required"` | `model_id` 空返回 `模型ID不能为空`；已存在返回 `模型ID已存在` | `common/websocket/model_api.go:48-51`、`:256-264`、`:313-321` |
| `UpdateModelInfo` | `model`、`token`、`base_url`、`limit`、`note`、`extra_headers`、`extra_body` | 同 ModelInfo 但**无** `binding:"required"` | 支持只改名称/备注；掩码串表示沿用原值 | `common/websocket/model_api.go:53-66` |
| `UpdateModelRequest` | `model` | UpdateModelInfo，`binding:"required"` | 更新请求体 | `common/websocket/model_api.go:68-71` |
| `DeleteModelRequest` | `model_ids` | []string，`binding:"required"` | 空列表返回 `模型ID列表不能为空` | `common/websocket/model_api.go:73-76`、`:559-567` |

掩码实现：常量 `maskedToken = "********"`（`common/websocket/model_api.go:83`）；`maskToken` 对空串返回空串、否则返回掩码串（`:87-92`）；泛型 `maskValues` 保留所有键、将值统一替换为掩码串（`:97-106`）。列表与详情出参的 `token` 经 `maskToken` 处理（`common/websocket/model_api.go:145`、`:220`），`extra_headers`/`extra_body` 经 `maskValues` 处理（`:150-151`、`:225-226`）。更新时仅当 `token` 非空且不等于掩码串才写库（`:440-442`）；`extra_headers`/`extra_body` 若含掩码值，先从库读回原值再合并（`:446-520`），避免把掩码串当作真实凭据落库。创建时通过 `OpenAI.Vaild` 做连通探针（`common/websocket/model_api.go:323-343`），失败返回 `模型校验失败: ` 拼接错误文本。模型槽位默认由 `MODEL`/`TOKEN`/`BASE_URL` 环境变量自动注入，见 [`configuration.md`](../configuration.md)。

## 5. 路径安全与逐字错误文案

路径安全由两层构成：`validName` 正则 `^[a-zA-Z0-9\\._ -]+$` 配合 `isValidName` 拒绝包含 `..` 的名称（`common/websocket/knowledge_api.go:42-49`）；`safeJoinPath` 以 `filepath.Clean` 拼接后校验结果仍在 base 之下，越界返回 `path traversal detected: %q is outside base %q`（`common/websocket/knowledge_api.go:53-60`）。MCP/PromptCollections/Agent 写入另以 `strings.ContainsAny` 按源码列出的禁用字符集（含点序列、斜杠、反斜杠、冒号、引号、竖线与问号等）做文件名校验（`common/websocket/knowledge2_api.go:181-183`、`:200-202`、`:214-216`、`:282-284`）。

| 场景 | `message` 原文 | 锚点 |
|---|---|---|
| JSON/YAML 解析失败 | `参数解析失败`、`YAML解析失败: ` 拼接错误、`JSON解析失败: ` 拼接错误 | `common/websocket/knowledge_api.go:217`、`:224`、`:882`、`:959` |
| 指纹名称/CVE/评测集名称非法 | `指纹名称非法`、`CVE编号非法`、`原CVE编号非法`、`指纹分类名称非法`、`评测集名称非法，只允许字母、数字、下划线和横线` | `common/websocket/knowledge_api.go:238`、`:349`、`:496`、`:559`、`:586`、`:909`、`:986`、`:1047` |
| 路径越界 | `非法路径` | `common/websocket/knowledge_api.go:243`、`:354`、`:363`、`:517`、`:528`、`:618`、`:914`、`:991`、`:1000`、`:1052` |
| 冲突 | `指纹已存在`、`新指纹名称已存在`、`该CVE编号的漏洞已存在`、`新CVE编号的漏洞已存在`、`评测集已存在`、`新评测集名称已存在` | `common/websocket/knowledge_api.go:247`、`:370`、`:532`、`:635`、`:918`、`:1007` |
| 不存在 | `原指纹不存在`、`原漏洞不存在`、`原评测集不存在`、`评测集不存在`、`file not found`、`config not found` | `common/websocket/knowledge_api.go:358`、`:609`、`:995`、`:1056`、`common/websocket/knowledge2_api.go:224`、`:326`、`:432` |
| 写入/序列化 | `文件写入失败: `、`YAML序列化失败: `、`JSON序列化失败: `、`创建目录失败: ` | `common/websocket/knowledge_api.go:252`、`:382`、`:537`、`:541`、`:649`、`:653`、`:522`、`:623`、`:925`、`:930`、`:1020`、`:1025` |
| 通用 CRUD 助手 | `content parameter is required`、`failed to save config: `、`update failed: `、`delete failed: `、`deleted` | `common/websocket/knowledge2_api.go:77`、`:81`、`:101`、`:106`、`:124`、`:128` |
| 模型管理 | `模型不存在`、`无权限查看此模型`、`模型ID已存在`、`模型校验失败: `、`模型不存在或无权限`、`读取模型失败: `、`删除成功` | `common/websocket/model_api.go:195`、`:206`、`:317`、`:339`、`:425`、`:464`、`:611` |

完整错误清单及 HTTP 状态码映射见 [`error-codes.md`](../error-codes.md)。

## 6. 共变耦合与修改清单

- 改 `EvaluationDataset` 字段（`common/websocket/knowledge_api.go:73-85`）→ 同步创建/编辑校验（`:890-905`、`:967-982`）、列表摘要逻辑（`:747-749`）与前端 `numPrompts`/`randomSeed` 入参。
- 改 `isValidName` 或 `safeJoinPath`（`common/websocket/knowledge_api.go:42-60`）→ 同步指纹、漏洞、评测集、MCP、PromptCollections、Agent 六类写入点；`validateUsername`（`common/websocket/knowledge2_api.go:381-389`）需单独核对。
- 改 `AgentConnectRequest` / `AgentPromptTestRequest` / `ProviderResponse`（`common/websocket/knowledge2_api.go:792-821`）→ 同步 `testAgentConnectivity`（`:452-500`）与 Python `test_client_connect.py` 的 JSON 输出结构。
- 改 `ModelInfo` / `UpdateModelInfo`（`common/websocket/model_api.go:34-71`）→ 同步 `maskToken`/`maskValues`（`:83-106`）、更新时的掩码恢复（`:440-520`）与 [`configuration.md`](../configuration.md) 的 `MODEL`/`TOKEN`/`BASE_URL` 默认值注入。
- 改 `GetMcpPluginList` 包络（`common/websocket/mcp_server.go:39-50`）→ 核对前端解析；该接口不使用 [`api-reference.md`](../api-reference.md) 的 `status/message/data` 主包络。
