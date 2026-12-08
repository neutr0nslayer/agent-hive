# Troubleshooting

Quick diagnostics and fixes for the most common `agent-hive` issues.

---

## 1. Locked Out or `403 MUST_RESET_CREDENTIALS`
- **Cause:** Initial bootstrap admin account has not completed its mandatory first-login credential reset.
- **Fix:** Check `docker compose logs agent-hive` for the temporary `admin_<6hex>` username and password, sign in at `/`, and complete the Reset Credentials modal.

## 2. `429 TOKEN_LIMIT_EXCEEDED`
- **Cause:** Your account's `tokens_used` has reached its configured `token_limit`.
- **Fix:** An admin can increase your limit or click **Reset Usage** in the Studio **Admin** dashboard (`POST /api/v1/admin/users/{id}/reset-usage`).

## 3. Model / Endpoint Errors or Timeouts
- **Verify API key:** Confirm `DEEPSEEK_API_KEY` (or your custom `api_key_env`) is set in `.env` and restart with `docker compose up -d`.
- **Local Ollama from Docker:** Ensure `config.toml` uses `http://host.docker.internal:11434/v1` (not `localhost`) and that Ollama is listening on `0.0.0.0:11434`.
- **Fallback:** Set `use_local_fallback = true` and `fallback_endpoint` in `config.toml` under `[workers]`.

## 4. Streaming Chat Buffers Instead of Updating Live
- **Cause:** A reverse proxy (e.g., Nginx) is buffering `application/x-ndjson` responses.
- **Fix:** Disable response buffering (`proxy_buffering off; proxy_read_timeout 600s;`) for `/api/v1/chat/stream` and `/api/v1/chat/upload/stream`.

## 5. Custom Tool Synthesis Fails AST or Unit Tests
- **Cause:** The generated code attempted to import a blocked module (e.g., `os`, `requests`, `pathlib`) or called `open()` directly instead of `ws_read()` / `ws_write()`.
- **Fix:** Tool Forge automatically self-repairs up to `max_repair_attempts = 3`. If a task genuinely needs HTTP access, have the worker use the built-in `web_fetch` tool and pass the fetched text into a custom parser tool.

## 6. WhatsApp QR Code Not Loading or Session Disconnected
- **Check profile:** Ensure WAHA was started with `docker compose --profile whatsapp up -d`.
- **Check shared key:** Confirm `WAHA_API_KEY` matches between `agent-hive` and `waha` in `docker-compose.yml` / `.env`.
- **Check container logs:** `docker compose logs waha` and `docker compose logs agent-hive`.
- **Preserve sessions:** Never run `docker compose down -v` unless you intentionally want to wipe `hive_data` and `waha_sessions`.

## 7. Telegram Bot Not Responding
- Confirm the bot token is saved and **Enabled** in **My Bots**, and that you completed `/link <CODE>` from your Telegram chat.
- Ensure no other process is polling the same `@BotFather` token simultaneously (Telegram rejects competing `getUpdates` pollers).
