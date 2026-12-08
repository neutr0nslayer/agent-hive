# REST API Reference

`agent-hive` exposes **61 FastAPI routes** (**48 versioned `/api/v1/*` endpoints**) alongside interactive OpenAPI documentation:
- **Swagger UI:** `/docs`
- **ReDoc:** `/redoc`
- **OpenAPI 3.1 JSON:** `/openapi.json`
- **Health Check:** `GET /health` (unauthenticated)

*(See also the legacy root [API_DOCUMENTATION.md](../../API_DOCUMENTATION.md) for extended client examples.)*

---

## Authentication

All `/api/v1/*` endpoints (except auth login/signup/health) are **fail-closed** and accept any of:
1. **HttpOnly Session Cookie:** `hive_session=<token>` (set automatically by `POST /api/v1/auth/login`).
2. **Bearer Token:** `Authorization: Bearer <hive_sk_... | HIVE_API_TOKEN | hive_sess_...>`
3. **API Key Header:** `X-API-Key: <hive_sk_... | HIVE_API_TOKEN>`

### RBAC Scopes
- **`read`:** Inspect agents, tools, tasks, files, chat history, schedules, and inbox state.
- **`write`:** Chat, upload files, create/run agents, synthesize tools, manage schedules, send drafts.
- **`admin`:** Manage users, token quotas, live models, API keys, and global settings.

### Common Status Codes
| Code | Meaning |
|---:|---|
| `400` | Validation error (e.g., disallowed upload extension or binary file). |
| `401` | Missing, expired, or invalid session/API key. |
| `403` | Insufficient scope, `MUST_RESET_CREDENTIALS`, or `restricted`/`revoked` account. |
| `404` | Resource not found. |
| `429` | Per-user token quota exhausted (`TOKEN_LIMIT_EXCEEDED`). |

---

## Endpoint Groups

### Auth & Profile
- `POST /api/v1/auth/signup` — Create a user account (when `allow_signup` is enabled).
- `POST /api/v1/auth/login` — Authenticate and set `hive_session` cookie.
- `POST /api/v1/auth/logout` — Revoke current session.
- `GET /api/v1/auth/me` — Current user profile, role, status, and token usage.
- `POST /api/v1/auth/reset-credentials` — Mandatory first-login admin username/password reset.

### Chat & Real-Time Streaming
- `POST /api/v1/chat` — Blocking orchestrator turn (`{"message": "..."}`).
- `POST /api/v1/chat/stream` — Real-time NDJSON streaming turn (`status`, `reasoning_delta`, `content_delta`, `ping`, `done`).
- `POST /api/v1/chat/upload` — Blocking chat with `.md`/`.txt`/`.csv` multipart uploads.
- `POST /api/v1/chat/upload/stream` — Streaming NDJSON chat with `.md`/`.txt`/`.csv` uploads.
- `GET /api/v1/chat/history` / `DELETE /api/v1/chat/history` — Fetch or clear persistent user chat history.

### Agents, Tools & Tasks
- `GET /api/v1/agents` / `POST /api/v1/agents` — List or create worker agents.
- `GET /api/v1/agents/{name}` / `PUT /api/v1/agents/{name}` / `DELETE /api/v1/agents/{name}` — Inspect, update, or delete a worker.
- `POST /api/v1/agents/{name}/run` — Run a specific worker directly.
- `GET /api/v1/tools` / `POST /api/v1/tools/create` / `DELETE /api/v1/tools/{name}` — List built-in & custom tools, synthesize a new tool via Tool Forge, or delete a custom tool.
- `GET /api/v1/tasks` — Recent worker task execution history.

### Workspace Files
- `GET /api/v1/files` — List files under `/data/workspace/`.
- `GET /api/v1/files/{path}` / `PUT /api/v1/files/{path}` / `DELETE /api/v1/files/{path}` — Read, write, or delete workspace files (path-traversal protected).

### Scheduler
- `GET /api/v1/schedules` / `POST /api/v1/schedules` — List or create interval/daily scheduled jobs.
- `PUT /api/v1/schedules/{id}` / `DELETE /api/v1/schedules/{id}` — Update, pause/resume, or delete a schedule.
- `POST /api/v1/schedules/{id}/run` — Trigger a scheduled job immediately.
- `GET /api/v1/schedules/{id}/runs` — Execution audit history for a schedule.

### Channels (Email, Telegram, Optional WhatsApp)
- `GET /api/v1/me/channels` / `PUT /api/v1/me/channels` / `POST /api/v1/me/channels/telegram/link-code` — Configure per-user Telegram bot & WhatsApp notification target.
- `GET /api/v1/inbox/email/config` / `PUT /api/v1/inbox/email/config` — Configure IMAP/SMTP settings.
- `GET /api/v1/inbox/email/unread` / `POST /api/v1/inbox/email/summarize` / `POST /api/v1/inbox/email/batch-draft` — Email unread scan, prioritized digest, and batch reply drafting.
- `GET /api/v1/inbox/drafts` / `PUT /api/v1/inbox/drafts/{id}` / `POST /api/v1/inbox/drafts/{id}/send` / `DELETE /api/v1/inbox/drafts/{id}` — Manage unified Email & WhatsApp draft queue.
- `GET /api/v1/inbox/whatsapp/status` / `GET /api/v1/inbox/whatsapp/qr` / `POST /api/v1/inbox/whatsapp/enable-sync` / `GET /api/v1/inbox/whatsapp/chats` / `PUT /api/v1/inbox/whatsapp/chats/{chat_id}/settings` / `POST /api/v1/webhooks/whatsapp` — Optional WAHA sidecar pairing, per-chat wait/context/auto-reply settings, and webhook receiver.

### Admin & API Keys
- `GET /api/v1/admin/users` / `PUT /api/v1/admin/users/{id}` / `POST /api/v1/admin/users/{id}/reset-usage` — User governance (`active`/`restricted`/`revoked`) & token quotas.
- `GET /api/v1/admin/settings` / `PUT /api/v1/admin/settings` — Global signup toggle, default token quota, and live persisted model switching.
- `GET /api/v1/keys` / `POST /api/v1/keys` / `POST /api/v1/keys/{id}/rotate` / `DELETE /api/v1/keys/{id}` — Scoped API key lifecycle and client distribution kits.

---

## Quick `curl` Example

```bash
curl -N -X POST "http://localhost:8000/api/v1/chat/stream" \
  -H "Authorization: Bearer hive_sk_your_key" \
  -H "Content-Type: application/json" \
  -d '{"message": "List available agents and tools"}'
```
