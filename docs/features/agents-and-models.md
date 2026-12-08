# Agents & Multi-Model Routing

`agent-hive` separates **orchestration** (planning, delegation, tool synthesis) from **specialized execution** (worker agents), letting you freely mix cloud and local OpenAI-compatible models.

---

## How Worker Agents Work

Each worker agent is stored in SQLite (`agents` table) as an `AgentSpec`:
- **`name`** — Unique identifier (e.g., `web_summarizer`, `csv_analyst`).
- **`description`** — Short summary used by the orchestrator when deciding whom to delegate to.
- **`system_prompt`** — Role-specific instructions for the worker.
- **`tools`** — Least-privilege subset of built-in or custom tools granted to this worker.
- **`endpoint` & `model`** — Target OpenAI-compatible endpoint and model ID (or alias like `v4`, `r1`).

Workers are created automatically by the orchestrator when a task calls for a new specialist, or manually via the **Agents** tab in Studio or `POST /api/v1/agents`.

> [!NOTE]
> The orchestrator intentionally has **no delete tool** — only authenticated users (via Studio, REST API, or `/delete` in CLI) can remove agents.

---

## Multi-Model Routing Patterns

| Role | Recommended Model Type | Example |
|---|---|---|
| `[orchestrator]` | Fast, strong tool-calling chat model | `deepseek-chat` (`v4`) |
| `[tool_creator]` | Highest-capability code synthesis model | `deepseek-chat` (`v4`) |
| `[workers]` (default) | Reasoning model or local open-weights model | `deepseek-reasoner` (`r1`) or Ollama `qwen2.5:14b` |
| Per-Agent Override | Custom per-worker model | Fast model for summarization, `r1` for math/analysis |

---

## Live Model Switching

- **Studio Admin UI:** Update the active Orchestrator, Default Worker, or Tool Creator model/endpoint live; changes are persisted in SQLite (`settings` table) across restarts.
- **CLI (`/model`):**
  ```text
  you> /model                        # inspect current orchestrator, default worker, and per-agent models
  you> /model orch v4                # switch orchestrator to v4 (deepseek-chat)
  you> /model workers r1             # switch default worker model to r1 (deepseek-reasoner)
  you> /model math_solver r1         # switch a specific worker agent
  ```
- **Direct Worker Execution:** Skip the orchestrator when you already know which specialist to run:
  - CLI / Telegram: `/run <agent_name> <task>`
  - REST API: `POST /api/v1/agents/{name}/run`

---

## Automatic Endpoint Fallback

In `config.toml`, enable automatic failover for worker calls if a primary endpoint times out or returns an error:

```toml
[workers]
endpoint = "deepseek"
model = "r1"
use_local_fallback = true
fallback_endpoint = "ollama"
fallback_model = "qwen2.5:14b"
```
