# Worker Suffix & ReAct Runner Prompts

- **Sources:** `hive/orchestrator.py` (`WORKER_SUFFIX`, lines 37–41) and `hive/runner.py` (lines 40–52, 105–106)

---

## 1. Worker System Prompt Suffix (`WORKER_SUFFIX`)

Appended to every worker agent's custom `AgentSpec.system_prompt` in `Orchestrator.run_worker()`:

```text
You work inside a sandboxed workspace folder; always use relative file paths.
Call tools only when needed. When you are finished, reply with a concise final answer and no tool call.
If something fails, say what failed instead of guessing.
```

---

## 2. ReAct Loop Step-Limit Prompt (`hive/runner.py`)

Injected as a `user` message when an agent hits `max_steps` (default `8`) to force a final response without further tool calls:

```text
Step limit reached. Reply now with your best final answer. Do not call tools.
```

---

## 3. Error-as-Observation Templates (`hive/runner.py`)

Returned as `tool` role observations so the model can self-correct malformed calls:

- **Unknown tool:**
  ```text
  ERROR: unknown tool '{name}'. Available: {available_tools}
  ```
- **Invalid JSON arguments:**
  ```text
  ERROR: arguments are not valid JSON ({error}). Call the tool again with valid JSON.
  ```
- **Schema validation failure:**
  ```text
  ERROR: {schema_error}. Fix the arguments and call the tool again.
  ```
- **Runtime exception:**
  ```text
  ERROR: {ExceptionType}: {message}
  ```
