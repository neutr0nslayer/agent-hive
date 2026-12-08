# Email Channel (IMAP / SMTP)

The optional Email channel (`hive/channels/email_client.py`) uses Python's standard library (`imaplib`, `smtplib`) to scan unread mail, filter automated noise, generate prioritized Markdown briefings, and prepare threaded reply drafts for human review before sending.

---

## Setup

You can configure Email credentials either in `.env` or persistently via the Studio **Inbox → Email** settings panel (`PUT /api/v1/inbox/email/config`):

```env
EMAIL_IMAP_HOST=imap.gmail.com
EMAIL_IMAP_PORT=993
EMAIL_SMTP_HOST=smtp.gmail.com
EMAIL_SMTP_PORT=587
EMAIL_USER=you@gmail.com
EMAIL_PASSWORD=your-16-char-app-password
```

> [!TIP]
> For Gmail or Outlook with 2FA enabled, generate a dedicated **App Password** rather than using your main account password.

---

## Core Workflows

### 1. Unread Inbox Scan
- `GET /api/v1/inbox/email/unread?refresh=false|true` (and built-in tool `list_unread_emails`) scans unread messages from the last `N` emails (default `100`, max `500`), strips HTML safely, tags newsletters/automated alerts, and caches the snapshot + `fetched_at` timestamp in SQLite until you trigger a refresh.

### 2. Prioritized Important Email Digest
- `POST /api/v1/inbox/email/summarize` (and tool `summarize_important_emails`) filters out automated noise and produces a prioritized Markdown briefing saved to `/data/workspace/output/email_digest/`.

### 3. Batch Reply Draft Queue & Threaded Send
- `POST /api/v1/inbox/email/batch-draft` (and tool `batch_prepare_email_drafts`) generates editable reply drafts for all actionable unread emails at once into `inbox_drafts`.
- Review and edit drafts inline in the Studio **Inbox** tab (or via Telegram `/drafts` & `/send_draft`), then send individually or in batch. Outgoing replies include proper `In-Reply-To` and `References` headers so they thread cleanly in the recipient's inbox.
