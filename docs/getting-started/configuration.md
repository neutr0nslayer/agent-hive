# Configuration

`agent-hive` is configured through two complementary layers:
1. **`config.toml`** — Model endpoints, model aliases, orchestrator/worker/tool-creator defaults, and runtime limits.
2. **`.env` / Environment Variables** — Secrets (API keys, master token, optional channel credentials) and container paths.

Runtime model selections changed in the Studio Admin panel are persisted in SQLite (`settings` table) and survive restarts.

---

## `config.toml` Reference

Copy `config.toml.example` to `config.toml` to customize endpoints and defaults (in Docker, uncomment the `./config.toml:/app/config.toml:ro` volume mount in `docker-compose.yml`).

```toml
[endpoints.deepseek]
base_url = "https://api.deepseek.com"
api_key_env = "DEEPSEEK_API_KEY"

# Example: local Ollama endpoint (from Docker, use host.docker.internal)
# [endpoints.ollama]
# base_url = "http://host.docker.internal:11434/v1"
# api_key = "ollama"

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
fallback_endpoint = ""
fallback_model = ""

[tool_creator]
endpoint = "deepseek"
model = "v4"
max_repair_attempts = 3
tools_dir = "custom_tools"

[runtime]
max_steps = 8
workspace = "workspace"
db_path = "agents.db"
allow_python = false
history_turns = 6
```

### Section Breakdown
| Section | Key | Description |
|---|---|---|
| `[endpoints.<name>]` | `base_url`, `api_key_env` / `api_key` | Any OpenAI-compatible `/v1/chat/completions` endpoint (DeepSeek, OpenAI, Ollama, vLLM, LM Studio). |
| `[models]` | `<alias> = "<model-id>"` | Short aliases usable in `config.toml`, `/model`, REST API, and Studio UI. |
| `[orchestrator]` | `endpoint`, `model` | Manager agent responsible for planning, delegation, and tool creation. |
| `[workers]` | `endpoint`, `model`, `use_local_fallback`, `fallback_endpoint`, `fallback_model` | Default endpoint/model for newly created worker agents and automatic failover target. |
| `[tool_creator]` | `endpoint`, `model`, `max_repair_attempts`, `tools_dir` | Flagship model used by Tool Forge (`hive/tool_creator.py`) to synthesize and repair custom Python tools. |
| `[runtime]` | `max_steps`, `workspace`, `db_path`, `allow_python`, `history_turns` | ReAct step cap, sandboxed workspace directory, SQLite path, optional `run_python` toggle, and orchestrator memory window. |

---

## Environment Variables (`.env`)

| Variable | Default | Purpose |
|---|---|---|
| `DEEPSEEK_API_KEY` | *(required for DeepSeek)* | API key referenced by `api_key_env = "DEEPSEEK_API_KEY"`. |
| `HIVE_PORT` | `8000` | Host port mapped to container port `8000`. |
| `HIVE_HOST` | `0.0.0.0` | Server bind address. |
| `HIVE_SERVE` | `false` | Automatically run `--serve` when executing `main.py`. |
| `HIVE_DB_PATH` | `/data/agents.db` | Path to the SQLite WAL database. |
| `HIVE_WORKSPACE` | `/data/workspace` | Root folder for agent file tools and user uploads. |
| `HIVE_CUSTOM_TOOLS_DIR` | `/data/custom_tools` | Disk mirror for verified custom tool Python modules. |
| `HIVE_ALLOW_PYTHON` | `false` | Enables the `run_python` tool. See [Security & RBAC](../operations/security-and-rbac.md). |
| `HIVE_API_TOKEN` | *(empty)* | Optional static master admin bearer token for headless automation. |
| `EMAIL_IMAP_HOST` / `PORT` | `imap.gmail.com` / `993` | Optional IMAP server (can also be configured in Studio Inbox UI). |
| `EMAIL_SMTP_HOST` / `PORT` | `smtp.gmail.com` / `587` | Optional SMTP server. |
| `EMAIL_USER` / `EMAIL_PASSWORD` | *(empty)* | Optional Email credentials (e.g., Gmail App Password). |
| `WAHA_URL` | `http://waha:3000` | Optional WAHA sidecar URL (`--profile whatsapp`). |
| `WAHA_API_KEY` | `hive_waha_internal_key` | Shared secret between `agent-hive` and WAHA. |
| `WAHA_WEBHOOK_URL` | `http://agent-hive:8000/api/v1/webhooks/whatsapp` | Callback URL for incoming WhatsApp webhooks. |
| `WAHA_WEBHOOK_SECRET` | *(empty)* | Optional webhook verification secret. |

---

## Connecting Local Models (Ollama / vLLM)

`docker-compose.yml` includes `extra_hosts: ["host.docker.internal:host-gateway"]` so the container can reach model servers running on your host machine:

```toml
[endpoints.ollama]
base_url = "http://host.docker.internal:11434/v1"
api_key = "ollama"

[models]
local_qwen = "qwen2.5:14b"
```

You can then assign `local_qwen` as your default worker model or fallback endpoint while keeping a frontier model as the orchestrator and tool creator.
