<<<<<<< HEAD
# 🐝 Agent-Hive

A lightweight multi-model orchestrator agent that creates worker (child) agents and assigns them tasks on request.
Mix and match models freely — for example, run **DeepSeek V4** (`deepseek-chat`) as your orchestrator and **DeepSeek R1** (`deepseek-reasoner`) for your child agents (or vice-versa, or mix with local Ollama models).
=======
<div align="center">

<img src="hive/favicon.svg" alt="agent-hive logo" width="68" height="68" />

# agent-hive

**Self-Hosted, Multi-Model Hierarchical AI Agent Orchestration Platform & Studio**
>>>>>>> 46045db (docs: add structured docs/ hub, overhaul README, and sync config.toml.example)

*Orchestrate specialized worker agents across DeepSeek, OpenAI, Ollama, and vLLM — with real-time SSE thinking traces, a self-extending Dynamic Tool Forge, multi-user RBAC & token quotas, a persistent Task Scheduler, and optional modular channels.*

<br />

<!-- Dynamic Repository Stats -->
[![GitHub Stars](https://img.shields.io/github/stars/neutr0nslayer/agent-hive?style=for-the-badge&logo=github&color=f59e0b)](https://github.com/neutr0nslayer/agent-hive/stargazers)
[![GitHub Forks](https://img.shields.io/github/forks/neutr0nslayer/agent-hive?style=for-the-badge&logo=git&color=6366f1)](https://github.com/neutr0nslayer/agent-hive/network/members)
[![Open Issues](https://img.shields.io/github/issues/neutr0nslayer/agent-hive?style=for-the-badge&color=ef4444)](https://github.com/neutr0nslayer/agent-hive/issues)
[![Pull Requests](https://img.shields.io/github/issues-pr/neutr0nslayer/agent-hive?style=for-the-badge&color=10b981)](https://github.com/neutr0nslayer/agent-hive/pulls)
[![Last Commit](https://img.shields.io/github/last-commit/neutr0nslayer/agent-hive?style=for-the-badge&color=3b82f6)](https://github.com/neutr0nslayer/agent-hive/commits)
[![Repo Size](https://img.shields.io/github/repo-size/neutr0nslayer/agent-hive?style=for-the-badge&color=8b5cf6)](https://github.com/neutr0nslayer/agent-hive)
[![License](https://img.shields.io/github/license/neutr0nslayer/agent-hive?style=for-the-badge&color=0ea5e9)](LICENSE)

<!-- Tech Stack Badges -->
![Python 3.11+](https://img.shields.io/badge/Python-3.11+-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-48%20v1%20Endpoints-009688?style=flat-square&logo=fastapi&logoColor=white)
![SQLite WAL](https://img.shields.io/badge/SQLite-WAL%20%7C%2014%20Tables-003B57?style=flat-square&logo=sqlite&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose%20Ready-2496ED?style=flat-square&logo=docker&logoColor=white)
![OpenAI Compatible](https://img.shields.io/badge/Models-DeepSeek%20%7C%20OpenAI%20%7C%20Ollama%20%7C%20vLLM-111827?style=flat-square)

<br />

<!-- Quick Navigation Buttons -->
[![Quickstart](https://img.shields.io/badge/▶_Quickstart-16a34a?style=for-the-badge)](docs/getting-started/quickstart.md)
[![Studio Guide](https://img.shields.io/badge/Studio_UI-6366f1?style=for-the-badge)](docs/getting-started/studio-guide.md)
[![Architecture](https://img.shields.io/badge/Architecture-0284c7?style=for-the-badge)](docs/architecture/overview.md)
[![Tool Forge](https://img.shields.io/badge/Dynamic_Tool_Forge-d97706?style=for-the-badge)](docs/architecture/dynamic-tool-forge.md)
[![REST API](https://img.shields.io/badge/REST_API-0f766e?style=for-the-badge)](docs/reference/api.md)
[![Security](https://img.shields.io/badge/Security_%26_RBAC-dc2626?style=for-the-badge)](docs/operations/security-and-rbac.md)

</div>

---

## Platform Snapshot

| Metric | Live Specification |
|---|---|
| **Architecture** | Hierarchical Orchestrator + Specialized ReAct Worker Agents + Dynamic Tool Forge |
| **API Surface** | **61 FastAPI routes** (**48 versioned `/api/v1/*` endpoints**) + Swagger (`/docs`), ReDoc (`/redoc`), OpenAPI 3.1 |
| **Streaming** | Live upstream SSE (`text/event-stream`) → NDJSON (`reasoning_delta`, `content_delta`, `status`, `ping`, `done`) |
| **Persistence** | SQLite WAL (`/data/agents.db`, **14 tables**) + `/data/workspace/` + `/data/custom_tools/` |
| **Frontend** | Zero-build single-file glassmorphic Studio SPA (`hive/dashboard.html`) with Dark/Light themes |
| **CLI Mode** | Zero-`pip` local REPL & API key manager (`main.py`, Python 3.11+ standard library) |
| **Optional Channels** | Email (IMAP/SMTP), Per-User Telegram Bots (long-polling), Personal WhatsApp (`waha` Compose profile) |

---

## Architecture at a Glance

```text
Clients: Studio Web SPA (/) • REST & SSE API (/api/v1/*) • CLI (main.py) • Optional Channels (Email / Telegram / WhatsApp)
                                              │
                                              ▼
                       FastAPI Control Plane (hive/server.py)
        Fail-Closed Auth (PBKDF2 / SHA-256) • RBAC • Token Quotas (429) • NDJSON SSE
                   │                          │                          │
                   ▼                          ▼                          ▼
        Orchestrator (orchestrator.py)   TaskScheduler             Modular Channels
        • list/create_agent              (scheduler.py)            (hive/channels/)
        • assign_task • recent_tasks     • 5m–24h & daily cron     • Email IMAP/SMTP
        • list/create_tool               • Crash recovery          • Per-user Telegram
                   │                     • Channel push            • Optional WhatsApp
                   ▼
        Dynamic Tool Forge (tool_creator.py) ──► AST Allowlist + Scrubbed Unit Tests (3x Repair)
                   │
                   ▼
        Shared ReAct Loop (runner.py) + Streaming LLM Client (llm.py) + ToolLibrary (tools.py)
                   │
                   ▼
        Persistent /data Volume (hive_data): agents.db (14 SQLite WAL tables), workspace/, custom_tools/
```

---

## Key Features

- **Hierarchical Multi-Model Orchestration:** Run a flagship model (e.g., `deepseek-v4-pro`) as your orchestrator & tool maker while routing specialized workers to fast models (`deepseek-flash`) or local open-weights models (Ollama / vLLM) with automatic endpoint fallback.
- **Self-Extending Dynamic Tool Forge (`hive/tool_creator.py`):** When no built-in tool fits, `agent-hive` synthesizes Python tools, validates them against a 32-module static AST allowlist, runs automated unit tests in a scrubbed-env subprocess (up to 3 self-repair iterations), and permanently persists & hot-registers them into `ToolLibrary`.
- **Real-Time SSE Streaming & Thinking Trace:** Streams upstream `reasoning_content`, `<think>...</think>` blocks, tool calls, and final tokens over `POST /api/v1/chat/stream` into a collapsible `Thinking…` / `Thought for Xs` Studio UI widget with sticky-scroll.
- **Modern Zero-Build Studio SPA & Workspace Explorer:** Drag-and-drop `.md`/`.txt`/`.csv` uploads, offline Markdown & CSV (up to 500 rows) viewer with **Preview / Split / Raw-Edit** modes, Agent Studio, Tool Forge, Scheduler, Admin Dashboard, and API Playground.
- **Fail-Closed Multi-User Governance:** Auto-generated bootstrap admin credentials with mandatory first-login reset, PBKDF2-HMAC-SHA256 passwords, HttpOnly sessions, SHA-256 scoped API keys (`read`/`write`/`admin`) with one-click client kits, user `active`/`restricted`/`revoked` controls, and hard per-user token quotas (`429`).
- **Persistent Task Scheduler:** Repeating intervals (`5m–1h`, `4h–24h`) and timezone-aware daily schedules with weekday selection, crash recovery, quota checks, and run audit logs.
- **Optional Modular I/O Channels:** Pluggable adapters for **Email (IMAP/SMTP)** unread digests & threaded reply drafts, **Per-User Telegram Bots** (long-polling, 18+ slash commands, document uploads), and an optional **Personal WhatsApp (`waha` NOWEB)** sidecar with per-chat customizable debounce timers (seconds/minutes), `1–100` message context windows, and per-chat auto-reply/context rules.

---

## Quick Start

### 1. Deploy with Docker Compose (Recommended)

```bash
cp .env.example .env
# Edit .env and set DEEPSEEK_API_KEY=sk-... (and optionally HIVE_PORT=8000)

docker compose up -d --build

# Retrieve the one-time bootstrap admin username & password
docker compose logs agent-hive
```

Open `http://localhost:8000/`, sign in with the generated admin credentials from `docker compose logs`, and complete the mandatory first-login credential reset.

*(Optional)* Start with the personal WhatsApp sidecar enabled:
```bash
docker compose --profile whatsapp up -d --build
```

*(Optional)* Live reload during development:
```bash
docker compose watch
```

### 2. Run Locally via Zero-Pip CLI

```bash
cp config.toml.example config.toml
cp .env.example .env
python3 main.py
```

Or run the web server directly without Docker:
```bash
pip install -r requirements.txt
python3 main.py --serve --host 0.0.0.0 --port 8000
```

### 3. Mint an API Key & Stream a Turn

```bash
docker compose exec agent-hive python main.py key create "client-a" --scopes read,write --days 30

curl -N -X POST "http://localhost:8000/api/v1/chat/stream" \
  -H "Authorization: Bearer hive_sk_your_key" \
  -H "Content-Type: application/json" \
  -d '{"message": "List available agents and tools"}'
```

---

## Multi-Model Configuration

Customize endpoints, aliases, and fallback routing in `config.toml` (see [Configuration](docs/getting-started/configuration.md)):

```toml
[endpoints.deepseek]
base_url = "https://api.deepseek.com"
api_key_env = "DEEPSEEK_API_KEY"

[models]
v4 = "deepseek-v4-pro"
v3 = "deepseek-flash"
r1 = "deepseek-flash"
chat = "deepseek-v4-pro"
reasoner = "deepseek-v4-pro"

[orchestrator]
endpoint = "deepseek"
model = "v4"

[workers]
endpoint = "deepseek"
model = "r1"
use_local_fallback = false

[tool_creator]
endpoint = "deepseek"
model = "v4"
max_repair_attempts = 3
```

Switch models live anytime via the **Admin** dashboard or CLI (`/model orch v4`, `/model workers r1`, `/model <agent> r1`).

---

## Security Notice

> [!WARNING]
> Setting `allow_python = true` (`config.toml`) or `HIVE_ALLOW_PYTHON=true` (Docker) enables `run_python`, allowing worker agents to execute arbitrary Python inside the container as the `hive` user (30s timeout, scrubbed env). **It is not a full OS sandbox.** Keep it disabled unless running inside an isolated container/VM with restricted egress. See [Security, Auth & RBAC](docs/operations/security-and-rbac.md).

---

## Documentation

Full documentation lives in the [`docs/`](docs/) directory:

| Section | Guides |
|---|---|
| **Getting Started** | [Quickstart](docs/getting-started/quickstart.md) · [Configuration](docs/getting-started/configuration.md) · [Studio Web UI Guide](docs/getting-started/studio-guide.md) |
| **Architecture** | [Overview](docs/architecture/overview.md) · [Dynamic Tool Forge](docs/architecture/dynamic-tool-forge.md) · [Database Schema (14 Tables)](docs/architecture/database-schema.md) · [Streaming, Concurrency & Limits](docs/architecture/concurrency-and-limits.md) |
| **Features & Channels** | [Agents & Multi-Model Routing](docs/features/agents-and-models.md) · [Persistent Task Scheduler](docs/features/scheduler.md) · [Email](docs/features/channels/email.md) · [Telegram](docs/features/channels/telegram.md) · [WhatsApp (Optional)](docs/features/channels/whatsapp.md) |
| **Reference** | [REST API (48 `/api/v1/*` Endpoints)](docs/reference/api.md) · [CLI & Key Manager](docs/reference/cli.md) · [Built-in Tools & Helpers](docs/reference/built-in-tools.md) |
| **Operations** | [Deployment & Backups](docs/operations/deployment.md) · [Security, Auth & RBAC](docs/operations/security-and-rbac.md) · [Troubleshooting](docs/operations/troubleshooting.md) |
| **Prompts** | [Orchestrator](docs/prompts/orchestrator.md) · [Worker & ReAct Runner](docs/prompts/worker-and-runner.md) · [Tool Creator](docs/prompts/tool-creator.md) · [Email Workflows](docs/prompts/email-workflows.md) · [WhatsApp Workflows](docs/prompts/whatsapp-workflows.md) |
| **Research** | [Project Context](docs/research/project-context.md) · [Research Proposal](docs/research/research-proposal.md) |

---

## Testing Without an API Key

Start the scripted local OpenAI-compatible mock server:
```bash
python3 tests/mock_server.py 18080
```

---

## License

Licensed under the **GNU General Public License v3.0** — see [LICENSE](LICENSE) for details.
