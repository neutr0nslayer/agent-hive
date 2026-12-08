# Security, Authentication & RBAC

`agent-hive` is designed as a **fail-closed**, multi-tenant control plane with defense-in-depth across authentication, API access, file uploads, and tool execution.

---

## Authentication & Credential Hygiene

- **Fail-Closed by Default:** Every `/api/v1/*` route (except `/health`, login, and optional signup) requires a valid session cookie, scoped API key, or master token.
- **Bootstrap Admin Reset:** On first boot with no admin account, `agent-hive` generates a random `admin_<6hex>` username and password printed only to stdout (`docker compose logs`), sets `must_reset_credentials = 1`, and blocks all other endpoints (`403 MUST_RESET_CREDENTIALS`) until credentials are changed.
- **Password Hashing:** User passwords are stored using salted **PBKDF2-HMAC-SHA256**.
- **Sessions & API Keys:** Raw session tokens (`hive_sess_...`) and API keys (`hive_sk_...`) are shown once on creation and stored strictly as **SHA-256 hashes** in SQLite (`sessions`, `api_keys`). Browser sessions use `HttpOnly` cookies.

---

## RBAC & User Governance

| Account State | Behavior |
|---|---|
| `active` | Full access within assigned role (`user` or `admin`) and token quota. |
| `restricted` | Read-only access; writes, chat turns, and scheduled runs are blocked (`403`) with an admin-supplied `restriction_reason`. |
| `revoked` | All active sessions are invalidated immediately and login is blocked. |

- **Token Quotas:** Admins can set a global `default_user_token_limit` and per-user `token_limit`. Exhausted accounts receive `429 TOKEN_LIMIT_EXCEEDED`.
- **Signup Control:** Self-registration (`allow_signup`) can be toggled off by an admin at any time.

---

## Upload & Workspace Confinement

- **Strict Upload Allowlist:** Chat and Telegram uploads accept only UTF-8 `.md`, `.markdown`, `.txt`, and `.csv` files (≤ 2 MB each, max 5 files/turn). Null-byte/binary payloads and disallowed extensions are rejected with `400`.
- **Path-Traversal Guard:** All workspace tools (`read_file`, `write_file`, `ws_read`, `ws_write`) resolve paths strictly inside `/data/workspace/` and reject escapes (`../`, symlinks pointing outside).

---

## Tool Execution Threat Model

1. **Dynamic Tool Forge (`hive/tool_creator.py`):**
   - Enforces a strict 32-module stdlib AST allowlist, blocks dangerous imports/calls/dunder escapes, and runs both tests and live tool invocations in a **scrubbed-environment subprocess** (zero host/API secrets in `env`, strict timeout).
   - *Limitation:* Runs inside the `agent-hive` container without kernel namespace or `rlimit` RAM/CPU isolation. Treat Tool Forge as a trusted/semi-trusted team feature, not a hostile multi-tenant public code runner.
2. **Optional `run_python` (`HIVE_ALLOW_PYTHON=false` by default):**
   - Runs arbitrary Python as the container's `hive` user (30s timeout, scrubbed env). **Not a full sandbox** — keep disabled unless running in an isolated container/VM with restricted egress.
3. **Indirect Prompt Injection (Email / WhatsApp / Web):**
   - Email and WhatsApp default to **human-in-the-loop draft queues** (`inbox_drafts`) rather than unattended sending. Only enable per-chat WhatsApp `auto_reply` on trusted chats with explicit instructions.
