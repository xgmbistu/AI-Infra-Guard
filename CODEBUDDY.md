# CODEBUDDY.md This file provides guidance to CodeBuddy when working with code in this repository.

## Project Overview

**AI-Infra-Guard (A.I.G)** is an AI Red Teaming Platform by Tencent Zhuque Lab. It is a **Go + Python hybrid** application with a Server-Agent distributed architecture. The Go backend handles the web server, task scheduling, and WebSocket communication, while three Python sub-projects provide specialized security scanning capabilities. Licensed under MIT.

## Common Commands

### Build & Run (Docker — primary method)

```bash
# Pull pre-built images and start
docker-compose -f docker-compose.images.yml up -d

# Build from source and start
docker-compose up -d

# Access web UI at http://localhost:8088
# Access Swagger docs at http://localhost:8088/docs/index.html
```

### Build Go Binary Locally

```bash
# Build the CLI / web server binary
CGO_ENABLED=0 go build -ldflags="-s -w" -trimpath -buildvcs=false -o ai-infra-guard ./cmd/cli/main.go

# Build the agent binary
CGO_ENABLED=0 go build -ldflags="-s -w" -trimpath -buildvcs=false -o agent ./cmd/agent
```

### Run Go Tests

```bash
# Run all Go tests
go test ./...

# Run tests for a specific package
go test ./common/runner/...
go test ./common/fingerprints/parser/...
go test ./pkg/vulstruct/...
go test ./internal/mcp/...
```

### CLI Usage

```bash
# Run infrastructure scan from CLI
./ai-infra-guard scan -t <target_url>

# Start the web server
./ai-infra-guard webserver
```

### Python Sub-projects

```bash
# AIG-PromptSecurity (jailbreak evaluation) — uses uv package manager
cd AIG-PromptSecurity
uv sync                  # install dependencies
uv run cli_run.py --base_url <url> --api_key <key> --model <model> --scenarios <...> --techniques <...>

# agent-scan
cd agent-scan
pip install -r requirements.txt
python main.py -m <model> -k <api_key> -u <base_url> --agent_provider dify --language en

# mcp-scan
cd mcp-scan
pip install -r requirements.txt
python main.py --model <model> --base_url <url> --api_key <key> --repo <folder>
```

### YAML Rule Validation (CI)

```bash
go run cmd/yamlcheck/main.go
```

## Architecture

### Distributed Server-Agent Architecture

The system deploys as two Docker containers communicating over WebSocket:

- **webserver** (`cmd/cli/main.go` → `webserver` subcommand): A Gin-based HTTP server on port 8088 that serves the SPA frontend (embedded via `embed.FS`), REST API (`/api/v1/`), SSE task progress, and manages the AgentManager/TaskManager.
- **agent** (`cmd/agent/main.go`): A worker process that connects to the webserver via WebSocket (`/api/v1/agents/ws`), registers 4 task executors, and waits for dispatched tasks. The agent connects using `AIG_SERVER` environment variable.

Task lifecycle: Frontend → REST API → TaskManager → AgentManager dispatches via WebSocket → Agent executes → streams results back via WebSocket → SSE pushes to frontend.

### Go Backend (`common/`, `internal/`, `pkg/`)

**`common/websocket/`** — Core web server layer:
- `server.go`: Gin router setup, route registration, static file serving, CORS
- `api.go`: REST API handlers for tasks, knowledge base CRUD, file upload (chunked), models
- `task_manager.go` (~1500 LOC): Central task orchestrator — creates tasks, manages SSE channels, persists state to SQLite, assigns tasks to agents
- `agent.go`: AgentManager handles WebSocket connections, agent registration, task assignment, heartbeat

**`common/agent/`** — Agent-side task execution framework:
- `agent.go`: WebSocket client, task executor registration, message dispatch loop
- `types.go`: Shared types for all 4 task types and WebSocket message protocol
- `tasks.go`: `AIInfraScanTask` — orchestrates fingerprint scan + vuln matching + AI analysis
- `mcp_task.go`: `McpTask` — invokes `mcp-scan/main.py` via subprocess
- `prompt_tasks.go`: `PromptTask` — invokes `AIG-PromptSecurity/cli_run.py` via subprocess
- `agent_task.go`: `AgentTask` — invokes `agent-scan/main.py` via subprocess

**`common/runner/`** — CLI scan runner (for non-agent direct scans):
- `runner.go`: Target parsing (URL, CIDR, local port scan), parallel fingerprint probing, vuln matching, security scoring

**`common/fingerprints/`** — Fingerprint identification engine:
- `parser/`: Custom DSL lexer/parser that compiles YAML fingerprint rules into executable Rule objects. Supports body/header/icon-hash matching with boolean expressions.
- `preload/`: Concurrent HTTP probing engine that sends requests and matches responses against compiled rules, extracting component name + version.

**`internal/mcp/`** — MCP security scanning engine:
- `scanner.go`: AI-driven code audit using LLM, connects to MCP servers via Stdio/SSE/Stream
- `plugins.go`: Loads security detection plugins from `data/mcp/*.yaml`, each defining rules and prompt templates

**`pkg/database/`** — SQLite persistence via GORM (tasks, sessions, models, agent configs).

**`pkg/vulstruct/`** — Vulnerability matching engine:
- `advisory.go`: `AdvisoryEngine` loads vuln YAML files from `data/vuln/`, matches component+version against known CVEs using DSL-compiled version range expressions.

**`pkg/httpx/`** — HTTP client with proxy, retry, redirect control, and encoding detection.

### Python Sub-projects

All three Python sub-projects integrate with Go via the same pattern: Go spawns a subprocess (`uv run <script>` or `python <script>`), Python outputs structured JSON lines to stdout (`newPlanStep`, `statusUpdate`, `toolUsed`, `actionLog`, `resultUpdate`), and Go's `ParseStdoutLine()` parses and forwards them through WebSocket to the frontend.

**`AIG-PromptSecurity/`** — Jailbreak / Red Team Evaluation:
- Entry: `cli_run.py`, managed by `uv` (has `pyproject.toml`)
- `deepteam/red_teamer/`: Core red team engine — orchestrates attack simulation, scenario generation, evaluation
- `deepteam/attacks/`: Attack strategies (single-turn: Raw, Stego, StrataSword, Zalgo, Caesar, etc.; multi-turn; attack simulator)
- `deepteam/vulnerabilities/`: 17+ vulnerability scenario types (Bias, Toxicity, PII, PromptLeakage, IllegalActivity, etc.)
- `deepteam/metrics/`: 26+ evaluation metrics (BiasMetric, HarmMetric, SQLInjection, SSRF, Jailbreak, etc.)
- `deepteam/plugin_system/`: Extensible plugin framework for custom attacks/metrics/vulnerabilities
- Key deps: `deepeval`, `openai`, `jieba`, `pyahocorasick`

**`agent-scan/`** — Agent Security Scanning:
- Entry: `main.py`, a multi-agent framework for testing AI agent workflows on platforms like Dify/Coze
- `core/agent.py`: Three-stage `ScanPipeline` — Info Collection → Parallel Vulnerability Detection (4 skill workers) → Vulnerability Review
- `core/agent_adapter/adapter.py`: Multi-provider adapter (OpenAI/Anthropic/Google/Cohere/Ollama/HTTP/WebSocket)
- `core/report/`: OWASP ASI-compliant vulnerability report generation
- `tools/`: XML-schema-based tool registry with dialogue, batch, skill, task, thinking, finish tools
- `prompt/skills/`: Detection skill templates (data-leakage, tool-abuse, indirect-injection, authorization-bypass, owasp-asi)
- Key deps: `mcp`, `openai`, `httpx`

**`mcp-scan/`** — MCP Server Security Scanning:
- Entry: `main.py`, supports code audit mode (uploaded/cloned repos) and URL dynamic scanning
- `agent/agent.py`: Multi-stage `ScanPipeline` similar to agent-scan
- `tools/`: Shell execution, file reading, MCP tool bridging, thinking, finish tools
- `prompt/agents/`: Prompt templates for code audit, vuln review, dynamic verification, malicious behavior testing
- Key deps: `mcp`, `openai`

### Data Directory (`data/`)

- `data/fingerprints/`: ~60+ YAML fingerprint rules for AI components (Ollama, vLLM, Dify, Gradio, Jupyter, etc.). Each defines HTTP request paths and DSL match conditions.
- `data/vuln/` and `data/vuln_en/`: CVE vulnerability database organized by component (589+ CVEs across 43+ components). Each YAML file describes one CVE with severity, version ranges, and remediation.
- `data/eval/`: 13 JSON datasets for jailbreak evaluation (JailBench, ChatGPT-Jailbreak-Prompts, CBRN, cyberattack, privacy-leakage, etc.)
- `data/mcp/`: MCP security scan plugin rules (YAML with prompt templates)

### Task Types

| Task Type | Go Handler | Python Module | Description |
|-----------|-----------|---------------|-------------|
| `AI-Infra-Scan` | `tasks.go` | N/A (pure Go) | Fingerprint identification + CVE matching for exposed AI services |
| `Mcp-Scan` | `mcp_task.go` | `mcp-scan/` | MCP Server security scan (code audit or remote URL) |
| `Model-Redteam-Report` | `prompt_tasks.go` | `AIG-PromptSecurity/` | LLM jailbreak evaluation with attack strategies |
| `Agent-Scan` | `agent_task.go` | `agent-scan/` | AI agent workflow security testing (Dify, Coze, etc.) |

### Contribution: Adding Plugin Rules

- **Fingerprint rules**: Add YAML files to `data/fingerprints/` following existing format (DSL match expressions)
- **Vulnerability rules**: Add YAML files to `data/vuln/<component>/` with CVE details and version ranges
- **MCP plugins**: Add YAML files to `data/mcp/` with security detection rules and prompt templates
- **Evaluation datasets**: Add JSON files to `data/eval/` for jailbreak testing scenarios
- Run `go run cmd/yamlcheck/main.go` to validate YAML format before submitting

### Key Technical Details

- **Go version**: 1.23.2, module: `github.com/Tencent/AI-Infra-Guard`
- **Web framework**: Gin (`gin-gonic/gin`)
- **Database**: SQLite via GORM, stored at `DB_PATH` (default `/app/db/tasks.db`)
- **Frontend**: Embedded SPA via `embed.FS` (no separate frontend build step in this repo)
- **Python env**: AIG-PromptSecurity uses `uv` (pyproject.toml); agent-scan and mcp-scan use `pip` (requirements.txt)
- **WebSocket protocol messages**: `register`, `register_ack`, `task_assign`, `resultUpdate`, `actionLog`, `toolUsed`, `newPlanStep`, `statusUpdate`, `planUpdate`, `error`, `terminate`
- **Logging**: tRPC-Go logging framework, configured via `trpc_go.yaml`
- **Config**: Environment variables (`APP_ENV`, `UPLOAD_DIR`, `DB_PATH`, `AIG_SERVER`), no separate config file for app settings


<!-- wally-init:entry:start -->
## Classify the request before entering development SOP

- Development SOP is required for feature implementation, bug fixes, refactoring, performance work, and changes to runtime behavior, APIs, data structures, configuration, scripts, Agent rules or Skills. Design, contracts and accompanying documentation within that development request remain part of its SOP; a small change or a document-only intermediate step is not an exemption. Follow task context when the user explicitly starts/resumes SOP.
- Handle directly without creating an SOP task: questions, explanations, read-only analysis/standalone review, status checks, unrelated conversation, and purely editorial documentation work, and staging/committing existing changes (git add / git commit). Inspect the actual request and diff; the Git operation itself does not require a new SOP task or retroactive six-phase artifacts, even when existing changes include code. Honor existing development delivery gates, project commit rules and user authorization.
- Scope follows the current requested work, not question phrasing, file suffix, line count, or whether the branch already has a task. Enter SOP if consultation turns into a development request. Mixed code, runtime configuration, rule or behavior changes are not documentation exemptions. Calling an existing development delivery a commit-only operation does not waive its applicable gates. A neutral Git hook result neither proves gate completion nor grants Commit/Push authorization.

## Mandatory checkpoint for development tasks

Once the request is classified as development, small changes, simple features, or adding one page do not exempt it from SOP. Reading this root file does not complete task routing. Before investigating implementation, editing business files, or executing change commands:

1. Read `.wally/core/entry.md` and run `python3 .wally/scripts/sop_context.py` to route by the actual branch. Reuse any current routing result and look up only missing fields.
2. For a matched task, use the script output to load the task overview, bound rules, project policy, and current phase. If there is no task and the user has not chosen a branch, ask for the branch as directed by the entry and wait. Routing stops there for this turn. Resolve other issues such as missing files or ambiguous matches before implementation.
3. In the first work update, report the actual branch, task directory, rules version, and current phase. If a task is pending creation, label the version as the currently installed version. Report only verified facts.
4. Before each phase, read its artifact and required bound rules. Complete Clarify and Plan before implementing. Repeat routing after compaction, resumption, branch changes, or delegation. Explicitly pass task, bound version, and phase to subagents; they follow this checkpoint too.

5. For knowledge, start at `.wally/docs/INDEX.md`; read and update relevant pages under the task-bound `core/knowledge.md` policy. Missing indexes fall back to actual Profile documentation paths and source; record gaps.
6. Repository-managed Skills live canonically under `.agents/skills/` (`clarify`, `sop-aware-code-review`, `wally-open-cli`), with per-skill symlinks into mainstream IDE/CLI `skills/` directories. Upon entering `01 Clarify` (unless formally skipped by SOP), read `.agents/skills/clarify/SKILL.md` together with the task-bound `core/clarify.md` before asking questions or editing `01-clarify.md`.

## Phases and completion criteria

For new development tasks only. Consultation and lightweight documentation operations do not activate this workflow. Existing tasks always follow their bound version; this outline does not replace a historical task contract.

- 01 Clarify: measurable goals, scope, success criteria, key constraints, and unresolved business questions. Read `.agents/skills/clarify/SKILL.md` and this version's `clarify.md`; validate sufficient inputs without repeating interviews.
- 02 Plan: impact, call chains/state machines, data/protocol compatibility, UT/IT design, risks, and rollback.
- 03 Implement + UT + Docs: follow project rules under `.wally/rules/`, then Red → Green → Refactor → incremental coverage → Docs → incremental CR. Applicable gates must pass before Deploy.
- 04 Deploy: environment, baseline, scope, effective-version verification, and rollback. Preserve defect baselines before hot updates.
- 05 IT: execute Plan, inspect individual results and aggregate gates, and close defect A/B verification.
- 06 Review + Commit: read `.agents/skills/sop-aware-code-review/SKILL.md` (also applicable to 03 incremental CR), recheck changed evidence, time logs, and residual risk; handle authorized external systems/resources and prepare the commit before authorized Git operations.

### Phase Dependency Summary (Skills / Rules / Tools & Checkpoints)

| Phase | Skill (`.agents/skills/`) | Rules (Bound Version / Task Snapshot) | Tools / Checkpoints |
|---|---|---|---|
| 01 Clarify | `clarify/SKILL.md` | `core/clarify.md`, `core/gates.md`, `core/knowledge.md` | `sop_context.py`, `create_task.py`, `date` |
| 02 Plan | — | `core/workflow.md`, `core/gates.md`, `core/knowledge.md` | `.wally/docs/INDEX.md`, `date` |
| 03 Implement + UT + Docs | `sop-aware-code-review/SKILL.md` (incremental CR) | `.wally/rules/`, `core/gates.md`, `core/knowledge.md` | `sop_context.py --checkpoint implement`, UT/coverage commands |
| 04 Deploy | Optional `wally-open-cli/SKILL.md` | `core/gates.md` | `sop_context.py --checkpoint deploy`, task snapshot `execution.json` |
| 05 IT | Optional `wally-open-cli/SKILL.md` | `core/gates.md` | `sop_context.py --checkpoint it`, task snapshot `execution.json` |
| 06 Review + Commit | `sop-aware-code-review/SKILL.md` | `.wally/review.md`, `.wally/commit.md`, `core/gates.md` | Client `token_report.py`, `git`, `date` |

New tasks always retain all six phases 01–06. A method explicitly marked `readiness: pending` is incomplete even with a guide/command: mark it BLOCKED and request the missing `gaps` from the user; do not auto-skip it. Only ready methods (or legacy configurations without readiness) use the command/guide rule below; ready does not mean execution passed. Before Deploy/IT read this task's `execution.json`: when both command and guide are empty, automatically skip without preparing environments or invoking tools; retain the generated SKIPPED records and zero-duration rows. If either method is set, execute the customer instructions. Missing environment, permission, or tools and execution failures must not be disguised as unconfigured skips. Skipped is not passed: disclose missing deployment/integration verification in Review and enforce other applicable gates. Historical tasks continue under their own bound rules.

Before actual Implement, Deploy or IT work, run `python3 .wally/scripts/sop_context.py --checkpoint implement`, `--checkpoint deploy` or `--checkpoint it`, respectively. If Clarify/Plan is incomplete or still an empty template, or the user intends to execute Deploy/IT without a configured method, explain the missing evidence, proposed action and impact, then wait for explicit user confirmation. Automatically skipping an unconfigured Deploy/IT phase requires no confirmation. An exception does not supply an execution method: obtain real commands/guidance rather than guessing.

Checkpoint exit code 3 means awaiting confirmation. Show the reason and `CONFIRM SOP <id>` once in the reply. Do not also call a question tool or emit another question card for the same decision; the chat UI turns that text into one decision card. The user must still explicitly send that exact text in chat for the input Hook to record approval. Never send it on the user's behalf, edit `.wally/local/sop-confirmations.json`, fabricate artifacts or retry in a loop. Rejection, silence, invalid or stale IDs are not approval. Do not ask again for the same task/phase with unchanged evidence; recheck after changes to branch, task, phase, bound rules or relevant evidence. Without the input Hook, remain pending or satisfy the prerequisites; never claim automatic approval.

Confirmation permits continuation with the stated gaps. Record the actual user authorization, missing evidence and unverified scope in the overview. Do not auto-complete prerequisites or turn SKIPPED/unverified work into a pass; all other acceptance criteria still apply. Phase checks and Review continue to evaluate quality. General tools are not denied by an SOP command allowlist or context error. Shell/MCP are not comprehensively intercepted: the Agent must invoke phase checkpoints explicitly. Existing client permissions and user authorization remain effective.

The Hook loads context and requests the two scoped confirmations for recognized business edits. General Shell, Git and date commands are not restricted by an SOP allowlist. Explicitly run the corresponding --checkpoint before Implement/Deploy/IT, then await user confirmation or satisfy the prerequisites. Confirmation permits disclosed gaps, never a false completion claim. Without enabled, trusted, supported Hooks these remain instructions, not comprehensive interception. Existing client permissions, user constraints and authorization remain effective.
<!-- wally-init:entry:end -->
