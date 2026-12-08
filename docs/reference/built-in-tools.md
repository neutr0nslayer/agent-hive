# Built-in Tools & Workspace Helpers (`hive/tools.py`)

Worker agents only receive the specific subset of tools granted in their `AgentSpec.tools` list. All tool outputs are clipped to **`6,000` characters** (`MAX_OUT`) to protect model context windows.

---

## Built-in Vetted Tools

| Tool Name | Parameters | Description |
|---|---|---|
| `web_fetch` | `url` (string, required) | Fetches an `http(s)` URL and strips `<script>`, `<style>`, `<noscript>`, `<svg>`, and `<head>` tags to return readable text. |
| `read_file` | `path` (string, required) | Reads a UTF-8 text file relative to `/data/workspace/` (path-traversal guarded). |
| `write_file` | `path`, `content` (strings, required) | Creates or overwrites a UTF-8 text file relative to `/data/workspace/` (auto-creates parent directories). |
| `list_files` | *(none)* | Lists all files currently stored in `/data/workspace/`. |
| `list_unread_emails` | `scan_last` (int, default `100`, max `500`) | Scans the last `N` inbox messages via IMAP and returns unread headers and text snippets. |
| `summarize_important_emails` | `scan_last` (int, default `100`) | Filters automated noise/newsletters and generates a prioritized Markdown briefing of important unread mail. |
| `batch_prepare_email_drafts` | `scan_last` (int, default `100`), `instructions` (string, optional) | Batch-generates editable reply drafts in `inbox_drafts` for all actionable unread emails. |
| `run_python` *(opt-in)* | `code` (string, required) | Enabled only when `allow_python = true` / `HIVE_ALLOW_PYTHON=true`. Runs Python in `workspace/` with a 30s timeout and scrubbed env vars. **Not a full OS sandbox.** |

---

## Orchestrator Meta-Tools (`hive/orchestrator.py`)

Only the top-level **Orchestrator** has access to these meta-tools:
- `list_agents` — Inspect available worker agents.
- `create_agent` — Create and persist a new specialized worker agent.
- `assign_task` — Delegate a subtask to a worker agent.
- `list_tools` — List all built-in and dynamically synthesized custom tools.
- `create_tool` — Synthesize, AST-verify, unit-test, and hot-register a new custom Python tool via Tool Forge.
- `recent_tasks` — Retrieve recent worker task results.

---

## Custom Tool Workspace Helpers

Dynamically synthesized tools in Tool Forge cannot call Python's built-in `open()`. Instead, the execution harness injects three safe, workspace-confined helpers:
- `ws_read(rel_path: str) -> str` — Read a file inside `/data/workspace/`.
- `ws_write(rel_path: str, content: str) -> str` — Write a file inside `/data/workspace/`.
- `ws_list() -> list[str]` — List relative file paths in `/data/workspace/`.
