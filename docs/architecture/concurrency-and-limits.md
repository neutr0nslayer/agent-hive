# Streaming, Concurrency & Token Accounting

This document covers how `agent-hive` streams real-time reasoning traces, coordinates concurrent access across entrypoints, and tracks token usage.

---

## Real-Time NDJSON Streaming Protocol

The Studio UI and streaming API clients use:
- `POST /api/v1/chat/stream` (JSON body)
- `POST /api/v1/chat/upload/stream` (multipart form with up to 5 `.md`/`.txt`/`.csv` files)

Both endpoints return `application/x-ndjson` (one JSON object per line) with periodic keepalive pings so reverse proxies do not drop long-running multi-step reasoning turns.

### Event Types
| `type` | Payload | Description |
|---|---|---|
| `status` | `{"type": "status", "text": "..."}` | Live orchestrator/worker lifecycle & tool-call announcements. |
| `reasoning_delta` | `{"type": "reasoning_delta", "delta": "..."}` | Incremental reasoning tokens from `reasoning_content` or `<think>` blocks. |
| `content_delta` | `{"type": "content_delta", "delta": "..."}` | Incremental final-answer tokens streamed from the model. |
| `ping` | `{"type": "ping"}` | Keepalive heartbeat emitted while waiting on upstream models or tools. |
| `done` | `{"type": "done", "reply": "...", "logs": [...], "tokens_used": N, ...}` | Final turn payload with persisted message metadata and token totals. |
| `error` | `{"type": "error", "detail": "..."}` | Structured error message if execution fails or quota is exceeded. |

---

## Concurrency Model (`op_lock`)

- **Shared Orchestrator Serialization:** Inside `hive/server.py`, a process-wide lock (`op_lock`) currently serializes active orchestrator turns across Studio chat, REST API, `TaskScheduler`, `TelegramBotManager`, and `WhatsAppSyncManager` to prevent interleaved orchestrator history mutations.
- **Background Daemons:** Three lightweight daemon threads run inside FastAPI's lifespan context:
  1. `TaskScheduler` — polls every `5s` for due jobs.
  2. `TelegramBotManager` — spawns one long-polling thread per user with an enabled bot token.
  3. `WhatsAppSyncManager` — polls every `5s` when WAHA is configured, aggregating per-chat unread bursts whose `wait_seconds` quiet window has elapsed.
- **Read Paths:** SQLite runs in WAL mode, allowing concurrent read endpoints (`/api/v1/agents`, `/api/v1/tools`, `/api/v1/files`, `/api/v1/chat/history`, etc.) to respond without blocking.

---

## Token Usage Tracking & Quotas

- **Thread-Local Accumulator (`hive/llm.py`):** `start_usage_tracking()` and `finish_usage_tracking()` aggregate `prompt_tokens`, `completion_tokens`, and `total_tokens` across every nested LLM call within a turn (orchestrator + worker delegations + tool synthesis/repair).
- **Local Model Fallback:** If a local OpenAI-compatible server omits the `usage` object in its response, `hive/llm.py` estimates token counts from character length (`~4 chars/token`).
- **Quota Enforcement:**
  - Before starting a turn (or scheduled run), `hive/server.py` / `hive/scheduler.py` verifies the user is `active` and `tokens_used < token_limit` (when a limit is set).
  - Exhausted accounts receive **HTTP `429 Too Many Requests`** (`TOKEN_LIMIT_EXCEEDED`), and scheduled jobs are marked `skipped` in `schedule_runs`.
  - Admins can inspect usage, adjust limits, or reset counters per user in the **Admin** dashboard.
