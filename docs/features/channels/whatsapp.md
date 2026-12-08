# Optional Personal WhatsApp Channel (WAHA Sidecar)

`agent-hive` supports an optional personal WhatsApp integration powered by the lightweight **WAHA `NOWEB`** WebSocket sidecar (`devlikeapro/waha:latest`). It is disabled by default and enabled via Docker Compose's `whatsapp` profile.

---

## Starting the WhatsApp Sidecar

```bash
docker compose --profile whatsapp up -d --build
```

In `.env`, configure a shared key (optional; defaults to an internal key):
```env
WAHA_URL=http://waha:3000
WAHA_API_KEY=change-me-waha-key
```

### Pairing via QR Code
1. Open **Inbox → WhatsApp** in the Studio UI.
2. Click **Start / Refresh QR** (`GET /api/v1/inbox/whatsapp/qr`).
3. Scan the live QR code from WhatsApp on your phone (**Linked Devices → Link a Device**).
4. Session state persists in the `waha_sessions` Docker volume across restarts.

---

## Grouped Unread Sync & Per-Chat Automation

Human messaging is bursty — people often send 3–8 short messages in a row rather than one paragraph. Instead of replying immediately to every single webhook event, `WhatsAppSyncManager` (`hive/channels/whatsapp_client.py`) handles conversations cleanly:

1. **Webhook Buffering:** Incoming events (`POST /api/v1/webhooks/whatsapp`) are canonicalized (`@lid` → `@c.us` via `remoteJidAlt`, `@g.us` group subject resolution) and buffered in `whatsapp_messages` (`processed = 0`).
2. **Customizable Per-Chat Quiet Wait (`wait_seconds`):**
   - A `5s` background poll loop waits until no new message has arrived in a chat for its configured wait duration (default **`120s`**, customizable per chat in **seconds or minutes**, with a starvation cap of `max(3 * wait_s, wait_s + 300)` so active chats never stall forever).
3. **Customizable Context Length (`history_limit`):**
   - When the wait expires, `agent-hive` fetches the chat's recent history (**1–100 messages**, default **`20`**) plus **all** pending unread messages so every point in a multi-message burst is addressed in one coherent response.
4. **Per-Chat Auto-Reply & Optional Persona Context (`whatsapp_chat_settings`):**
   - **Draft Mode (Default, `auto_reply = false`):** Generates a single combined reply draft in `inbox_drafts` for human review/edit before sending.
   - **Auto-Reply Mode (`auto_reply = true`):** Can be enabled selectively for individual people or groups, with an optional per-chat **Context / Instructions** field (e.g., tone, language, role, or topic rules).

---

## Multi-Part Scheduled Reports

When a scheduled task has `notify_whatsapp` enabled, `hive/channels/whatsapp_client.py` converts Markdown using `md_to_whatsapp()` (`*bold*`, `_italic_`, bullet lists) and delivers long outputs as an ordered sequence:
1. **Header message** (schedule name & metadata)
2. **Chunked body parts** (`Part i/N`, each ≤ 2,800 characters)
3. **`END OF REPORT`** footer marker
