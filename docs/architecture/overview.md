# Architecture Overview

`agent-hive` is a self-hosted, multi-model **hierarchical AI agent orchestration platform** built on Python 3.12, FastAPI, and SQLite WAL.

---

## High-Level System Diagram

```text
┌────────────────────────────────────────────────────────────────────────────────────────┐
│                               Clients & Entrypoints                                    │
│  • Studio Web SPA (/) — Streaming Chat + Thinking Trace + .md/.txt/.csv Upload,        │
│    Agents, Tool Forge, Workspace (MD/CSV Preview/Split/Edit), Scheduler, Inbox,        │
│    My Bots, Admin Dashboard, API Playground                                            │
│  • REST API (/api/v1/*, 48 endpoints) + Swagger (/docs) + ReDoc (/redoc)               │
│  • Interactive CLI & Key Manager (main.py — zero-pip local mode)                       │
│  • Optional Modular Channels: Email (IMAP/SMTP), Per-User Telegram Bots, WhatsApp      │
└────────────────────────────────────┬───────────────────────────────────────────────────┘
                                     │
                                     ▼
┌────────────────────────────────────────────────────────────────────────────────────────┐
│                         FastAPI Control Plane (hive/server.py)                         │
│  • Fail-Closed Auth: HttpOnly session cookies, SHA-256 API keys, Master token          │
│  • RBAC Scopes (read / write / admin) & Per-User Token Quota Enforcement (HTTP 429)    │
│  • Real-Time NDJSON Streaming (/api/v1/chat/stream, /api/v1/chat/upload/stream)        │
│  • Lifespan Daemons: TaskScheduler + TelegramBotManager + WhatsAppSyncManager          │
└───────────┬────────────────────────┬───────────────────────────┬───────────────────────┘
            │                        │                           │
            ▼                        ▼                           ▼
┌──────────────────────┐  ┌────────────────────┐  ┌──────────────────────────────────────┐
│ Orchestrator         │  │ TaskScheduler      │  │ Modular I/O Channels (hive/channels/)│
│ (orchestrator.py)    │  │ (scheduler.py)     │  │ • email_client.py (IMAP/SMTP)        │
│ • list/create_agent  │  │ • Interval & daily │  │ • telegram_bot.py (long-polling)     │
│ • assign_task        │  │   cron triggers    │  │ • whatsapp_client.py (WAHA NOWEB)    │
│ • list/create_tool   │  │ • Quota-checked    │  │ • formatting.py (MD → TG HTML / WA)  │
│ • recent_tasks       │  │ • Channel push     │  └──────────────────┬───────────────────┘
└───────────┬──────────┘  └──────────┬─────────┘                     │
            │                        │                               │
            ├─────────► ToolCreator (tool_creator.py)                │
            │           • Flagship model synthesis                   │
            │           • AST allowlist + scrubbed unit tests        │
            │           • 3x self-repair → persist & hot-load        │
            ▼                                                        ▼
┌─────────────────────────────────────┐    ┌─────────────────────────────────────────────┐
│ Shared ReAct Loop & Streaming LLM   │    │ ToolLibrary (hive/tools.py)                 │
│ • runner.py: ReAct loop, schema     │    │ • Built-in: web_fetch, read/write/list_file,│
│   validation, error-as-observation, │    │   email triage/drafting, [run_python]       │
│   max_steps cap, live status emits  │    │ • Custom: dynamically synthesized tools     │
│ • llm.py: OpenAI/DeepSeek SSE &     │    │   executed in scrubbed-env subprocesses     │
│   blocking HTTP, reasoning_content  │    │   with workspace-confined I/O helpers       │
│   & <think> parsing, token meter    │    └─────────────────────────────────────────────┘
└─────────────────────────────────────┘
```

---

## Core Execution Flow

### 1. Hierarchical Orchestration (`hive/orchestrator.py`)
1. A user message arrives via Studio chat, REST API, CLI, Scheduler, or Telegram.
2. The **Orchestrator** runs inside the shared ReAct loop (`hive/runner.py`) with access to six meta-tools:
   - `list_agents` — Inspect existing specialized workers.
   - `create_agent` — Persist a new worker (`AgentSpec`) with a tailored system prompt, model/endpoint, and least-privilege tool subset.
   - `assign_task` — Delegate a subtask to a worker and record the run in SQLite `tasks`.
   - `list_tools` — Inspect all built-in and custom tools currently registered in `ToolLibrary`.
   - `create_tool` — Invoke `ToolCreator` to synthesize, test, and hot-register a missing Python tool.
   - `recent_tasks` — Review recent worker outcomes for continuity.
3. If a worker's primary endpoint fails and `use_local_fallback = true`, the orchestrator automatically retries on `fallback_endpoint` / `fallback_model`.

### 2. Resilient ReAct Loop (`hive/runner.py`)
- Validates every tool call against its flat JSON schema and silently strips unknown extra arguments.
- Recovers tool calls emitted as raw JSON text (`{"name": ..., "arguments": ...}`) by smaller local models.
- Converts schema/runtime exceptions into `"ERROR: ..."` tool observations so the model can self-correct on the next step.
- Enforces `max_steps` (default `8`), forcing a final text response if the step cap is reached.

### 3. Streaming LLM Client (`hive/llm.py`)
- Uses Python's standard `urllib.request` against any OpenAI-compatible `/chat/completions` endpoint (600s timeout).
- When a thread-local emitter is active (`start_stream_emitter`), sends `stream: true`, parses upstream `text/event-stream` SSE deltas, separates `reasoning_content` and `<think>...</think>` blocks from final content, and reconstructs streamed `tool_calls`.
- Automatically omits `temperature` for reasoning models (`reasoner` / `-r1`) and preserves `reasoning_content` across multi-turn tool calls.

---

## Module Map

| Module | Role |
|---|---|
| `main.py` | CLI REPL, API key manager (`key create/list/rotate/revoke`), `--serve` bootstrap |
| `hive/server.py` | FastAPI control plane (61 routes / 48 `/api/v1/*`), Auth/RBAC, NDJSON streaming, lifespan daemons |
| `hive/registry.py` | Thread-safe SQLite WAL persistence (14 tables), PBKDF2/SHA-256 auth, migrations |
| `hive/orchestrator.py` | Manager agent, worker delegation, fallback routing, channel AI workflows |
| `hive/runner.py` | Shared ReAct loop, schema validation, error-as-observation retry |
| `hive/llm.py` | OpenAI-compatible blocking + SSE streaming client, token usage accumulator |
| `hive/tool_creator.py` | Dynamic Tool Creator (`Tool Forge`): synthesis, AST guard, test/repair loop |
| `hive/tools.py` | Built-in `ToolLibrary`, workspace confinement, custom tool hot-loader |
| `hive/scheduler.py` | Persistent cron/interval daemon scheduler with crash recovery & channel push |
| `hive/channels/` | Optional modular adapters: `email_client.py`, `telegram_bot.py`, `whatsapp_client.py`, `formatting.py` |
| `hive/dashboard.html` | Zero-build glassmorphic Studio SPA |
