# Dynamic Tool Forge (`hive/tool_creator.py`)

When no built-in tool satisfies a task, `agent-hive` can synthesize, statically verify, unit-test, repair, and permanently register new Python tools at runtime without restarting the server.

---

## End-to-End Synthesis Pipeline

```text
Orchestrator / User ("create_tool")
        │
        ▼
1. Flagship Synthesis ([tool_creator] endpoint, default deepseek-chat)
   Outputs strict JSON: { name, description, parameters, code, tests }
        │
        ▼
2. Static AST Safety Check (check_ast_safety)
   Enforces stdlib module allowlist & blocks unsafe calls/dunder escapes
        │
        ▼
3. Automated Unit Test Execution (scrubbed-env subprocess, 15s timeout)
   Runs in an isolated temp workspace with ws_read / ws_write / ws_list
        │
        ├── Fail (up to max_repair_attempts = 3) ──► Feed exact error/traceback back to model
        │
        ▼ Pass
4. Persist & Hot-Register
   • Saved to SQLite (`custom_tools`) + `/data/custom_tools/<name>.py`
   • Immediately registered into `ToolLibrary` for same-turn worker delegation
   • Automatically reloaded on every container restart
```

---

## Tool Code Contract

Every synthesized tool must define a top-level entry point:

```python
def run(**kwargs) -> str:
    ...
```

- **Parameters:** Flat JSON Schema (`type: "object"` with typed `properties` and `required` list).
- **Return Value:** String (clipped to `6,000` characters by `ToolLibrary` to protect context windows).
- **Workspace Helpers:** Because direct `open()` is blocked by the AST guard, the execution harness injects three workspace-confined helpers:
  - `ws_read(rel_path: str) -> str`
  - `ws_write(rel_path: str, content: str) -> str`
  - `ws_list() -> list[str]`

All paths passed to these helpers are resolved against `/data/workspace` and checked to prevent `../` path traversal.

---

## Static AST Safety Guard (`check_ast_safety`)

Before any generated code executes, `ast.parse()` + a custom `ast.NodeVisitor` enforces:
- **Allowed Imports (Explicit Stdlib Allowlist):** `math`, `statistics`, `json`, `csv`, `re`, `datetime`, `collections`, `itertools`, `functools`, `decimal`, `fractions`, `hashlib`, `base64`, `html`, `urllib.parse`, `xml.etree.ElementTree`, `difflib`, `string`, `textwrap`, `uuid`, `random`, `typing`, `dataclasses`, `enum`, `bisect`, `heapq`, `operator`, `time`, `calendar`, `zlib`, `unicodedata`.
- **Blocked Modules & Built-ins:** `os`, `sys`, `subprocess`, `socket`, `shutil`, `ctypes`, `importlib`, `urllib.request`, `http`, `pathlib`, `eval`, `exec`, `compile`, `__import__`, `open`, `globals`, `locals`, `vars`, `getattr`, `setattr`, `delattr`.
- **Blocked Attributes:** Dangerous methods (`system`, `popen`, `environ`, `rmtree`, etc.) and dunder escapes (`__class__`, `__bases__`, `__subclasses__`, `__globals__`, `__builtins__`, `__code__`, etc.).

---

## Runtime Execution & Governance

- **Scrubbed Environment:** Both unit tests and live custom tool invocations run in a child Python process whose environment variables are stripped (`_scrubbed_env()`), ensuring `DEEPSEEK_API_KEY`, `HIVE_API_TOKEN`, email passwords, and WAHA keys are never visible to tool code.
- **Built-in Protection:** Custom tools cannot overwrite or delete built-in tools (`web_fetch`, `read_file`, `write_file`, `list_files`, etc.).
- **Usage Tracking:** Every invocation increments `use_count` in `custom_tools`, visible in the **Tool Forge** UI and `GET /api/v1/tools`.

> [!NOTE]
> AST allowlisting + scrubbed-env subprocesses provide strong defense-in-depth for trusted and semi-trusted workspaces, but do not provide full kernel/VM isolation (e.g., `rlimit` memory caps or Linux namespaces). See [Security & RBAC](../operations/security-and-rbac.md) for deployment hardening guidance.
