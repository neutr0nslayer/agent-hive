# Database Schema & Persistence

All persistent state in `agent-hive` lives under `/data` (mounted via the `hive_data` Docker volume) so restarts and upgrades preserve every user, agent, tool, schedule, and workspace artifact.

---

## `/data` Volume Layout

```text
/data/
├── agents.db            # SQLite database (WAL mode, 14 tables)
├── agents.db-wal        # Write-Ahead Log
├── agents.db-shm        # Shared-memory index
├── custom_tools/        # Mirrored Python source files for verified custom tools (*.py)
└── workspace/           # Sandboxed agent & user workspace
    ├── uploads/<user>/  # Validated .md/.txt/.csv files uploaded via Studio or Telegram
    └── output/          # Agent-generated reports, digests, and artifacts
```

*(Optional)* When `--profile whatsapp` is active, a separate `waha_sessions` Docker volume persists WhatsApp WebSocket pairing at `/app/.sessions`.

---

## SQLite WAL Configuration (`hive/registry.py`)

- **Journal Mode:** `PRAGMA journal_mode=WAL` for concurrent readers alongside serialized writes.
- **Thread Safety:** Protected by an internal threading lock around write transactions.
- **Automatic Migrations:** `_init_db()` creates missing tables and runs idempotent `ALTER TABLE` column migrations on startup so existing `/data/agents.db` files upgrade seamlessly.

---

## All 14 Relational Tables

| # | Table | Purpose | Key Columns |
|---:|---|---|---|
| 1 | `agents` | Specialized worker specs | `name` (PK), `description`, `system_prompt`, `tools` (JSON), `endpoint`, `model`, `created_at` |
| 2 | `tasks` | Worker execution history | `id`, `agent`, `task`, `status`, `result`, `created_at`, `finished_at` |
| 3 | `users` | Multi-user accounts & quotas | `id`, `username`, `password_hash` (PBKDF2), `role`, `status`, `must_reset_credentials`, `token_limit`, `tokens_used`, `prompt_tokens`, `completion_tokens`, `request_count`, `restriction_reason`, `created_at`, `last_login_at` |
| 4 | `sessions` | Hashed HttpOnly login sessions | `token_hash` (SHA-256), `user_id`, `created_at`, `expires_at` |
| 5 | `chat_messages` | Per-user persistent chat turns | `id`, `user_id`, `role`, `content`, `files_json`, `logs_json`, `tokens_used`, `created_at` |
| 6 | `api_keys` | Hashed scoped API keys | `id`, `name`, `key_prefix`, `key_hash` (SHA-256), `scopes`, `created_at`, `expires_at`, `last_used_at`, `request_count`, `revoked` |
| 7 | `settings` | Persisted JSON key-value config | `key`, `value` (`allow_signup`, `default_user_token_limit`, model overrides, `email_config`, email caches) |
| 8 | `scheduled_tasks` | Recurring interval & daily jobs | `id`, `user_id`, `owner_name`, `name`, `target_type`, `agent_name`, `prompt`, `trigger_type`, `interval_minutes`, `daily_time`, `days_of_week`, `timezone_offset_minutes`, `enabled`, `next_run_at`, `last_run_at`, `last_status`, `last_result`, `last_error`, `run_count`, `notify_telegram`, `notify_whatsapp` |
| 9 | `schedule_runs` | Per-run scheduler audit log | `id`, `schedule_id`, `status`, `result`, `error`, `tokens_used`, `started_at`, `finished_at` |
| 10 | `custom_tools` | Dynamically synthesized tools | `name` (PK), `description`, `schema_json`, `code`, `tests`, `created_by_model`, `created_by_user`, `use_count`, `created_at`, `updated_at` |
| 11 | `inbox_drafts` | Unified Email & WhatsApp draft queue | `id`, `channel`, `external_id`, `sender_name`, `sender_addr`, `subject`, `in_reply_to`, `incoming_body`, `priority`, `summary`, `draft_subject`, `draft_reply`, `status`, `error`, `created_at`, `updated_at`, `sent_at` |
| 12 | `whatsapp_messages` | Buffered incoming WhatsApp messages | `id`, `chat_id`, `chat_name`, `is_group`, `sender_name`, `body`, `processed`, `created_at` |
| 13 | `whatsapp_chat_settings` | Per-chat WhatsApp sync & auto-reply | `chat_id` (PK), `chat_name`, `is_group`, `auto_reply`, `wait_seconds`, `history_limit`, `context`, `last_synced_sig`, `last_synced_at`, `last_auto_reply_at`, `auto_reply_count`, `updated_at` |
| 14 | `user_channels` | Per-user Telegram & WhatsApp targets | `user_id` (PK), `telegram_bot_token`, `telegram_chat_id`, `telegram_enabled`, `telegram_link_code`, `whatsapp_target`, `updated_at` |
