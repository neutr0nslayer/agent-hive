# Deployment & Operations

`agent-hive` is packaged as a non-root `python:3.12-slim` Docker image with full volume persistence, built-in healthchecks, and live development reload support.

---

## Container Topology (`docker-compose.yml`)

| Service | Profile | Purpose | Persistence |
|---|---|---|---|
| `agent-hive` | *(default)* | FastAPI Studio GUI, REST/SSE API, TaskScheduler, TelegramBotManager, WhatsAppSyncManager | `hive_data:/data` |
| `waha` | `whatsapp` | Optional WAHA `NOWEB` sidecar for personal WhatsApp | `waha_sessions:/app/.sessions` |
| `cli` | `cli` | Interactive REPL sharing the same `/data` volume | `hive_data:/data` |

### Hardening Built Into the Container
- Runs as non-root user (`uid 1000`, `hive`).
- `init: true` for proper PID 1 signal handling and zombie reaping.
- `security_opt: ["no-new-privileges:true"]`.
- `HEALTHCHECK` polling `http://127.0.0.1:8000/health`.

---

## Common Deployment Commands

```bash
# Standard production start
docker compose up -d --build

# Start with optional personal WhatsApp sidecar
docker compose --profile whatsapp up -d --build

# Live development mode (auto sync+restart on hive/ & main.py, rebuild on Dockerfile/requirements.txt)
docker compose up --watch

# View logs (including initial bootstrap admin credentials on first boot)
docker compose logs -f agent-hive

# Run interactive CLI against the live /data volume
docker compose run --rm cli
```

---

## Reverse Proxy & HTTPS (Production)

When exposing `agent-hive` beyond `localhost`, place it behind Caddy, Nginx, or Traefik with TLS termination.

**Important for SSE / NDJSON Streaming (`/api/v1/chat/stream`):**
Disable proxy response buffering so reasoning and content deltas stream immediately:
- **Nginx:** `proxy_buffering off; proxy_cache off; proxy_read_timeout 600s;`
- **Caddy:** Streams automatically with `reverse_proxy agent-hive:8000`.

---

## Backups & Upgrades

All platform state lives in the `hive_data` Docker volume (`/data/agents.db`, `/data/workspace/`, `/data/custom_tools/`).

```bash
# Safe online backup of SQLite WAL + workspace
docker compose exec agent-hive python3 -c "
import sqlite3
src = sqlite3.connect('/data/agents.db')
dst = sqlite3.connect('/data/agents.db.bak')
src.backup(dst)
dst.close(); src.close()
"
```

When upgrading images (`docker compose up -d --build`), SQLite migrations run automatically on startup without touching `hive_data` or `waha_sessions`.
