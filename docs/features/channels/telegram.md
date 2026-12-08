# Per-User Telegram Bots

`hive/channels/telegram_bot.py` lets every `agent-hive` user connect their own personal Telegram bot via **long-polling** — no public HTTPS domain, webhook URL, or reverse proxy is required.

---

## Setup & Pairing

1. Message `@BotFather` on Telegram and create a new bot (`/newbot`) to obtain a bot token.
2. Open **My Bots** in the Studio UI (`PUT /api/v1/me/channels`), paste your bot token, enable Telegram, and save.
3. Click **Generate Link Code** to receive a one-time pairing code.
4. Send `/link <CODE>` to your bot in Telegram. Once paired, `agent-hive` binds your `telegram_chat_id` in `user_channels` and rejects messages from any other chat ID.

`TelegramBotManager` automatically launches one background long-polling thread per enabled user and cleanly stops/restarts it when settings change.

---

## Supported Interactions

- **Plain Messages:** Routed directly to the Orchestrator with your user context and token quota, formatted with `md_to_telegram_html()` (`parse_mode="HTML"`).
- **Document Uploads:** Send `.md`, `.markdown`, `.txt`, or `.csv` files directly to your bot to save them to `/data/workspace/uploads/<username>/` and analyze them immediately.
- **Slash Commands (18+):**
  - **System & Agents:** `/status`, `/agents`, `/run <agent> <task>`, `/tasks`, `/reset`, `/help`
  - **Tool Forge:** `/tools`, `/create_tool <description>`
  - **Workspace:** `/files`, `/read <path>`
  - **Scheduler:** `/schedules`, `/schedule ...`, `/run_schedule <id>`, `/pause_schedule <id>`, `/resume_schedule <id>`, `/del_schedule <id>`
  - **Inbox & Drafts:** `/emails`, `/draft_emails`, `/drafts`, `/send_draft <id>`
- **Scheduled Delivery:** Enable `notify_telegram` on any scheduled task to receive its output directly in Telegram.
