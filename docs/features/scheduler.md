# Persistent Task Scheduler

`hive/scheduler.py` runs a persistent background daemon that executes recurring orchestrator or direct worker tasks on a schedule, enforces per-user token quotas, logs every run, and optionally pushes results to Telegram or WhatsApp.

---

## Supported Trigger Modes

### 1. Repeating Intervals (`trigger_type = "interval"`)
- **Short intervals (5m–1h):** `5`, `10`, `15`, `20`, `30`, `45`, `60` minutes.
- **Long intervals (4h increments):** `240` (4h), `480` (8h), `720` (12h), `960` (16h), `1200` (20h), `1440` (24h) minutes.

### 2. Timezone-Aware Daily Schedules (`trigger_type = "daily"`)
- Specify local wall-clock time (`daily_time = "HH:MM"`), active weekdays (`days_of_week`: `0`=Sun through `6`=Sat), and `timezone_offset_minutes` (automatically captured from your browser in the Studio UI).

---

## Target Types

Each scheduled job can run against either:
- **`orchestrator`**: Sends the prompt through the full manager agent (can delegate to multiple workers or synthesize tools).
- **`agent`**: Invokes a specific worker agent directly (`agent_name`) for faster, deterministic runs.

---

## Execution Lifecycle, Quotas & Crash Recovery

1. **5-Second Poll Loop:** `TaskScheduler` checks SQLite `scheduled_tasks` for enabled jobs where `next_run_at <= now`.
2. **Crash Recovery:** On startup, any job left stuck in `running` from an abrupt container stop is automatically recovered and rescheduled.
3. **Pre-Run Governance Check:** Verifies the owning user is `active` and has remaining token quota. If restricted or over quota, the run is recorded as `skipped` in `schedule_runs` without calling any LLM.
4. **Audit Trail:** Every execution records `status`, `result`, `error`, `tokens_used`, `started_at`, and `finished_at` in `schedule_runs`.
5. **Channel Delivery:**
   - **`notify_telegram`:** Sends the formatted HTML report to the owner's linked Telegram bot.
   - **`notify_whatsapp`:** Sends a structured multi-part WhatsApp report (Header → Chunked Body Parts ≤ 2,800 chars → End Marker) to the owner's configured WhatsApp target.

---

## Managing Schedules

- **Studio UI:** Open the **Scheduler** tab to create, edit, pause/resume, run-now, delete, or view run history.
- **Telegram Bot:** `/schedules`, `/schedule`, `/run_schedule`, `/pause_schedule`, `/resume_schedule`, `/del_schedule`.
- **REST API:** `GET/POST /api/v1/schedules`, `PUT/DELETE /api/v1/schedules/{id}`, `POST /api/v1/schedules/{id}/run`, `GET /api/v1/schedules/{id}/runs`.
