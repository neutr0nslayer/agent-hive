# CLI Reference (`main.py`)

`main.py` provides three modes of operation: an **interactive REPL**, an **API key manager**, and the **HTTP server entrypoint**. The CLI and key manager require zero `pip` packages (FastAPI is imported lazily only for `--serve`).

---

## Starting the Server or REPL

```bash
# Interactive REPL (local)
python3 main.py [path/to/config.toml]

# Interactive REPL (inside Docker)
docker compose run --rm cli

# Run FastAPI Studio & REST API
python3 main.py --serve --host 0.0.0.0 --port 8000
```

---

## Interactive REPL Slash Commands

| Command | Description |
|---|---|
| `/help` | List all available CLI commands. |
| `/agents` | List all registered worker agents with their models, endpoints, and tools. |
| `/show <name>` | Print full JSON specification for a worker agent. |
| `/run <name> <task>` | Run a specific worker directly, bypassing the orchestrator. |
| `/model` | Display active orchestrator, default worker, aliases, and per-agent models. |
| `/model orch <model> [endpoint]` | Switch the orchestrator model live. |
| `/model workers <model> [endpoint]` | Switch the default model for new worker agents. |
| `/model <agent> <model> [endpoint]` | Switch a specific worker agent's model (persisted in SQLite). |
| `/delete <name>` | Delete a worker agent (only humans can delete agents). |
| `/tasks` | Show the 10 most recent worker task runs. |
| `/keys` | List issued API keys, scopes, status, and request counts. |
| `/reset` | Clear the orchestrator's in-memory conversation history. |
| `/quit` or `/exit` | Exit the REPL. |

Plain text without a leading `/` is sent directly to the orchestrator.

---

## API Key Lifecycle CLI (`python main.py key ...`)

Manage scoped API keys directly against `/data/agents.db` (locally or via `docker compose exec agent-hive`):

```bash
# Create a scoped API key (shown once, with ready-to-paste .env and curl snippets)
docker compose exec agent-hive python main.py key create "ci-client" --scopes read,write --days 30

# Output machine-readable JSON for automation
docker compose exec agent-hive python main.py key create "bot" --scopes read,write --json

# List all API keys
docker compose exec agent-hive python main.py key list

# Rotate an existing key (generates a new secret, invalidates the old hash)
docker compose exec agent-hive python main.py key rotate <key_id>

# Revoke a key immediately
docker compose exec agent-hive python main.py key revoke <key_id>
```
