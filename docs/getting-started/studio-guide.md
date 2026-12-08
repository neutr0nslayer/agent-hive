# Studio Web UI Guide

The **`agent-hive` Studio** (`hive/dashboard.html`) is a zero-build, single-file glassmorphic web application served directly at `/`.

---

## Layout & Navigation

- **Collapsible Sidebar** grouped into three sections:
  - **Workspace:** `Chat`, `Agents`, `Tool Forge`, `Files`
  - **Intelligence & Ops:** `Scheduler`, `Inbox`, `My Bots`
  - **Platform:** `Admin`, `API Playground`
- **Sticky Topbar:** Displays live server health, active orchestrator/worker models, your remaining token quota, and a **Dark / Light theme toggle** (persisted in `localStorage`).
- **Non-Blocking Glass Modals:** Confirmations, credential resets, and configuration prompts use animated in-app dialogs rather than browser popups.

---

## Streaming Chat & Thinking Trace

- **Starter Prompt Cards:** Empty chat views show quick-start cards to launch common workflows immediately.
- **Auto-Growing Composer:** Press `Enter` to send, `Shift+Enter` for newlines.
- **Live `Thinking…` / `Thought for Xs` Trace:**
  - Streams upstream reasoning tokens (`reasoning_content` / `<think>`) and live tool-call announcements in real time via `POST /api/v1/chat/stream`.
  - Smooth CSS grid-row collapse/expand toggle lets you inspect the full orchestration trace at any time.
  - **Pinned Sticky Scroll:** Auto-scrolls only while you are pinned near the bottom; scrolling up pauses auto-scroll so you can read earlier reasoning without being pulled down.

---

## File Uploads in Chat

Drag and drop or attach files directly in the chat composer (`POST /api/v1/chat/upload/stream`):
- **Allowed formats:** `.md`, `.markdown`, `.txt`, `.csv` (UTF-8 text only; binary/null-byte files are rejected with `400`).
- **Limits:** Up to **5 files** per message, **2 MB** per file.
- **Persistence:** Uploaded files are saved under `/data/workspace/uploads/<username>/` and remain accessible in the **Files** tab and to worker agents via `read_file`.

---

## Workspace Explorer (`Files`)

Browse, inspect, edit, and download files inside `/data/workspace/`:
- **Markdown Preview:** Built-in offline renderer supporting headings, tables, fenced code blocks, blockquotes, lists, inline styles, and safe links.
- **CSV Table Viewer:** Renders structured tables (up to 500 rows) directly in the browser.
- **Modes:** Switch between **Preview**, **Split** (editor + live preview), and **Raw Edit**, or download any file.

---

## Tool Forge, Agents, Scheduler & Platform Tabs

- **Agents:** Inspect worker specs, edit prompts/tools/models, run a worker directly, or delete unused workers.
- **Tool Forge:** View built-in and dynamically synthesized custom tools, inspect generated Python code & unit tests, synthesize new tools directly, or delete custom tools.
- **Scheduler:** Create interval or timezone-aware daily recurring jobs, pause/resume, trigger immediate runs, and inspect `schedule_runs` history.
- **Inbox & My Bots:** Manage optional Email triage/drafts, WhatsApp QR pairing & per-chat sync settings, and per-user Telegram bot linking.
- **Admin & API Playground:** Manage users (`active` / `restricted` / `revoked`), token quotas, signup toggle, live model overrides, scoped API keys + client kits, and test `/api/v1/*` endpoints interactively.
