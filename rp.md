# Research Proposal

## 1. Title

**`agent-hive`: Designing and Evaluating a Self-Hosted, Multi-Model Hierarchical AI Agent Orchestration Platform with Safe Dynamic Tool Synthesis and Multi-Tenant Governance**

---

## 2. Abstract

Large Language Model (LLM) agents are rapidly evolving from stateless text assistants into autonomous, multi-step systems capable of planning, data analysis, file manipulation, and persistent workflow automation. However, deploying such agents in self-hosted personal, academic, or enterprise environments exposes three fundamental limitations in current frameworks: (1) **static tool boundaries versus unsafe code execution**—fixed toolkits fail on novel tasks, whereas unrestricted code execution risks credential leakage and host compromise; (2) **monolithic single-model lock-in and opaque execution**—relying on a single frontier model for every step is cost-prohibitive and hides intermediate reasoning and tool failures from users; and (3) **lack of multi-tenant governance and persistent control**—most open-source agent frameworks target single-user developer scripts and lack fail-closed authentication, token budget enforcement, scheduled autonomy, and modular external I/O integration.

To address these challenges, this research proposes to design, implement, and empirically evaluate **`agent-hive`**, a self-hosted, Docker-deployable **multi-model hierarchical AI agent orchestration platform and Studio**. The proposed system will combine: (i) a manager-worker ReAct orchestration runtime that freely routes subtasks across heterogeneous OpenAI-compatible cloud and local models with real-time Server-Sent Events (SSE) reasoning and tool-call streaming; (ii) a self-extending **Dynamic Tool Creator (`Tool Forge`)** that synthesizes Python tools via a flagship model, enforces static AST allowlisting, verifies behavior through scrubbed-environment unit tests with iterative self-repair, and persists reusable tools in a hot-loaded library; (iii) a fail-closed multi-user control plane with RBAC, scoped API key distribution, per-user token quota governance, a persistent Task Scheduler, and a zero-build Studio web interface; and (iv) an optional, modular channel layer (Email, Telegram, and WhatsApp) with human-in-the-loop drafting and configurable context controls.

Through a mixed-methods systems-engineering and empirical evaluation study, we will benchmark task accuracy (`pass@1`), amortized token cost across recurring workflows, sandbox escape resistance, multi-model routing efficiency, and multi-tenant concurrency. The expected outcome is a reproducible, open-source reference architecture and empirical design guidelines for safe, cost-effective, self-hosted agent control planes.

*(Word count: 315 words)*

---

## 3. Introduction & Background

The emergence of reasoning-capable and tool-using LLMs has catalyzed a shift from single-turn prompt engineering toward persistent **agentic architectures** that decompose goals, invoke external functions, inspect workspace artifacts, and execute recurring tasks on behalf of users. In realistic deployments, no single LLM is optimal for every role: frontier chat models excel at structured tool synthesis and high-level planning, dedicated reasoning models excel at multi-step analytical verification, and locally hosted open-weights models (via Ollama or vLLM) provide low-cost, privacy-preserving execution for routine subtasks.

Despite rapid innovation in agent frameworks such as AutoGen, CrewAI, LangGraph, MetaGPT, and OpenHands, building a **self-hosted, multi-user, multi-model agent platform** that can operate safely and economically over long time horizons remains an open systems and AI-engineering problem:

1. **The Tool Extensibility vs. Security Dilemma:** Agents restricted to hardcoded tools cannot adapt to unanticipated data formats, domain-specific parsers, or custom analytical pipelines. Conversely, granting agents raw shell or unrestricted Python execution exposes host filesystems, database files, and API credentials. A principled middle ground is needed—one in which a capable model synthesizes reusable, workspace-confined tools that are statically verified, automatically unit-tested in isolated environments, repaired on failure, and cached for low-cost reuse by smaller or specialized workers.
2. **Heterogeneous Routing, Small-Model Resilience, and Transparency:** Multi-step agent loops frequently fail when smaller or local models emit malformed tool JSON, extraneous parameters, or unparsed reasoning blocks (`<think>` / `reasoning_content`). Moreover, blocking request-response interfaces conceal intermediate planning and tool calls for tens of seconds, degrading user trust and debuggability. An effective control plane must pair resilient ReAct error-as-observation recovery with real-time streaming of reasoning deltas and tool statuses.
3. **Multi-Tenant Governance, Persistence, and Modular I/O:** Production and institutional deployments require more than a Python library: they require persistent state across restarts, fail-closed authentication, role-based access control (RBAC), hard per-user token quotas, scoped API keys for external clients, persistent cron-style task scheduling, and optional pluggable I/O channels (e.g., Email, Telegram, or WhatsApp) that allow users to interact with or automate agent workflows outside the browser without compromising security.

This proposal outlines the complete design, phased implementation, and rigorous empirical evaluation of **`agent-hive`** to address these gaps in a unified, lightweight, Docker-native platform.

---

## 4. Problem Statement & Research Questions

### Problem Statement

Existing open-source LLM agent frameworks lack an integrated, self-hosted architecture that simultaneously delivers **(a) safe, self-extending dynamic tool synthesis with verifiable execution boundaries**, **(b) cost-efficient heterogeneous multi-model orchestration with real-time reasoning transparency**, and **(c) fail-closed multi-tenant governance, persistent scheduling, and modular external channel integration**—all without heavy cloud dependencies or complex build toolchains. Furthermore, there is limited empirical evidence quantifying how flagship-synthesized reusable tools amortize token costs across heterogeneous cloud/local worker models, or how multi-tenant governance and asynchronous I/O channels behave under concurrent load and adversarial prompt inputs.

### Research Questions & Testable Hypotheses

- **RQ1 (Dynamic Tool Synthesis, Safety & Cost Amortization):** *How does a hierarchical "Tool Maker + Tool User" architecture—combining flagship-model Python tool synthesis, static AST allowlisting, scrubbed-subprocess unit testing with iterative self-repair, and persistent tool caching—compare against static toolsets and ad-hoc code execution in task accuracy (`pass@1`), amortized token cost over recurring tasks, and resistance to sandbox-escape attacks?*
  - **H1:** Persistent verified tool synthesis will achieve $\ge 15\%$ higher `pass@1` task completion than static built-in tool baselines and reduce cumulative token cost by $\ge 40\%$ over $N \ge 10$ recurring executions compared to ad-hoc per-task code execution, while blocking $100\%$ of a standardized suite of AST, filesystem-traversal, and environment-exfiltration payloads.

- **RQ2 (Heterogeneous Multi-Model Routing & Resilient ReAct Execution):** *To what extent do resilient ReAct recovery mechanisms (JSON text-call recovery, schema normalization, error-as-observation retries) and heterogeneous routing (frontier orchestrator delegating to reasoning or local open-weights workers) preserve task quality while lowering inference cost compared to homogeneous frontier-only execution?*
  - **H2:** Heterogeneous routing paired with resilient ReAct parsing will retain $\ge 90\%$ of homogeneous frontier-model task accuracy while reducing total inference cost by $\ge 35\%$, and real-time SSE reasoning/tool-trace streaming will significantly improve perceived transparency and debugging speed in user evaluations.

- **RQ3 (Multi-Tenant Governance, Concurrency & Modular Channel Reliability):** *Can a lightweight SQLite WAL-backed control plane enforce strict fail-closed RBAC and zero-overrun per-user token quotas across concurrent web Studio, REST API, scheduled jobs, and optional asynchronous messaging channels (Email, Telegram, WhatsApp) while mitigating indirect prompt injection?*
  - **H3:** Atomic quota enforcement with scoped RBAC will maintain zero quota-overrun violations under concurrent multi-channel workloads, while structured untrusted-data framing, human-in-the-loop draft queues, and configurable per-chat debounce/context windows on asynchronous messaging channels will reduce premature replies by $\ge 60\%$ and keep indirect prompt-injection attack success rates below $5\%$.

---

## 5. Literature Review

This research builds upon and synthesizes four active areas of LLM systems research:

### 5.1 Self-Extending Tool-Making Agents and Skill Libraries
Early agentic paradigms such as **ReAct** [1] and **Toolformer** [2] demonstrated interleaved reasoning and tool invocation over static API sets. To transcend fixed toolbars, **LATM** (*Large Language Models as Tool Makers*) [3] proposed decoupling tool creation from tool execution: a strong model synthesizes reusable Python utilities that cheaper models subsequently invoke, yielding substantial cost amortization. **CREATOR** [4] formalized a four-stage *creation–decision–execution–rectification* cycle, while **Voyager** [5] showed that iterative self-verification and persistent skill libraries enable continual capability growth. Subsequent studies—**CRAFT** [6] and **TroVE** [7]—highlighted that unbounded tool libraries inflate prompt overhead and degrade tool selection, motivating structured tool descriptions, deduplication, and retrieval. Our proposed `agent-hive` platform will operationalize the LATM/CREATOR synthesis-and-repair paradigm inside a persistent, multi-user control plane and evaluate scaling strategies as custom tool libraries grow.

### 5.2 Sandboxed Code Execution for Autonomous Agents
Code-as-action frameworks such as **CodeAct** [8] and Hugging Face's `smolagents` [9] demonstrate that Python code is a more expressive action space than rigid JSON calls alone. However, executing LLM-generated code introduces acute security risks: unauthorized file reads, credential theft, denial-of-service loops, and network exfiltration. Static AST verification (`ast.NodeVisitor`, `RestrictedPython`) provides an essential first line of defense, but literature on interpreter sandboxing [10] emphasizes pairing static allowlists with process-level environment scrubbing, strict execution timeouts, workspace path confinement, and—in hardened deployments—OS-level or WebAssembly isolation (`bubblewrap`, `rlimit`, `wasmtime`) [11]. We will design `agent-hive`'s `Tool Forge` with layered static AST validation and scrubbed-subprocess isolation, and systematically red-team it to establish empirical security baselines and hardening requirements.

### 5.3 Multi-Agent Orchestration Platforms & Control Planes
Existing orchestration frameworks—including **AutoGen** [12], **MetaGPT** [13], **CrewAI**, **LangGraph**, and **OpenHands** [14]—advance multi-agent delegation, role specialization, and stateful workflows. However, most are designed as developer libraries or single-tenant desktop/cloud tools that require complex frontend build pipelines and omit multi-user authentication, PBKDF2/session management, scoped API keys, per-user token accounting, and built-in cron scheduling. `agent-hive` is proposed as a self-hosted, zero-build, Docker-native control plane that unifies hierarchical orchestration with production governance primitives.

### 5.4 Indirect Prompt Injection & Asynchronous Channel Safety
When autonomous agents ingest untrusted external content—such as uploaded files, web fetches, emails, or instant messages—they become vulnerable to **indirect prompt injection (IPI)** [15], where adversarial text attempts to hijack tool calls or exfiltrate private data. Benchmarks like **InjecAgent** [18] and **AgentDojo** [19], alongside defenses such as **Spotlighting** [16] and **CaMeL** [17], emphasize least-privilege tool scoping, untrusted-input separation, and human-in-the-loop approval gates. In addition, asynchronous messaging channels exhibit bursty, multi-message turns that naive instant-reply webhooks mishandle. Our proposed modular channel layer will incorporate human-in-the-loop draft queues by default alongside configurable temporal debouncing and context windowing for optional automated workflows.

---

## 6. Proposed System Architecture & Design

We will design and implement **`agent-hive`** in Python 3.12 with minimal runtime dependencies (`fastapi`, `uvicorn`, `python-multipart`), using Python's standard library for HTTP/SSE LLM streaming, SQLite WAL persistence, IMAP/SMTP, and cryptography (PBKDF2-HMAC-SHA256 / SHA-256).

### 6.1 High-Level Architecture

```text
┌────────────────────────────────────────────────────────────────────────────────────────┐
│                            Planned Clients & Entrypoints                               │
│  • Zero-Build Studio Web SPA (/) — Streaming Chat + Collapsible Thinking Trace +       │
│    .md/.txt/.csv Uploads, Agents, Tool Forge, Workspace Viewer, Scheduler, Inbox,      │
│    My Bots, Admin Dashboard, API Playground (Dark/Light Glassmorphic UI)               │
│  • Versioned REST API (/api/v1/*) + OpenAPI / Swagger / ReDoc + Scoped API Keys        │
│  • Interactive Local CLI & Key Manager (main.py — zero-pip local mode)                 │
│  • Optional Modular I/O Channels: Email (IMAP/SMTP), Per-User Telegram, WhatsApp       │
└────────────────────────────────────┬───────────────────────────────────────────────────┘
                                     │
                                     ▼
┌────────────────────────────────────────────────────────────────────────────────────────┐
│                       FastAPI Control Plane (hive/server.py)                           │
│  • Fail-Closed Auth: HttpOnly session cookies, SHA-256 API keys, Master bootstrap key  │
│  • RBAC Scopes (read / write / admin) & Per-User Token Quota Enforcement (HTTP 429)    │
│  • Real-Time NDJSON Streaming (/api/v1/chat/stream, /api/v1/chat/upload/stream)        │
│  • Lifespan Background Managers: TaskScheduler, TelegramBotManager, WhatsAppSyncManager│
└───────────┬────────────────────────┬───────────────────────────┬───────────────────────┘
            │                        │                           │
            ▼                        ▼                           ▼
┌──────────────────────┐  ┌────────────────────┐  ┌──────────────────────────────────────┐
│ Hierarchical         │  │ Persistent         │  │ Optional Modular Channels            │
│ Orchestrator         │  │ TaskScheduler      │  │ (hive/channels/)                     │
│ (hive/orchestrator)  │  │ (hive/scheduler)   │  │ • Email IMAP/SMTP triage & drafts    │
│ • list/create_agent  │  │ • Interval & daily │  │ • Per-user Telegram long-polling     │
│ • assign_task        │  │   cron triggers    │  │ • Optional WhatsApp sidecar (WAHA)   │
│ • list/create_tool   │  │ • Crash recovery   │  │   with per-chat wait & context limit │
│ • Fallback routing   │  │ • Quota-checked    │  │ • Markdown → HTML / WA formatters    │
└───────────┬──────────┘  └──────────┬─────────┘  └──────────────────┬───────────────────┘
            │                        │                               │
            ├─────────► Dynamic Tool Creator (hive/tool_creator.py)  │
            │           • Flagship model synthesis (e.g. deepseek)   │
            │           • Static AST import/call allowlist           │
            │           • Scrubbed-env unit tests + 3x self-repair   │
            ▼                                                        ▼
┌─────────────────────────────────────┐    ┌─────────────────────────────────────────────┐
│ Shared ReAct Loop & Streaming LLM   │    │ ToolLibrary (hive/tools.py)                 │
│ • runner.py: schema validation,     │    │ • Built-in vetted tools: web_fetch,         │
│   text-call recovery, max_steps,    │    │   read/write/list_file, email triage tools, │
│   error-as-observation retries      │    │   optional sandboxed run_python             │
│ • llm.py: OpenAI-compatible SSE &   │    │ • Dynamically synthesized custom tools      │
│   blocking HTTP, reasoning_content  │    │   hot-registered & persisted in SQLite      │
│   & <think> streaming, token meter  │    │   with workspace-confined I/O helpers       │
└──────────────────┬──────────────────┘    └──────────────────────┬──────────────────────┘
                   │                                              │
                   ▼                                              ▼
┌────────────────────────────────────────────────────────────────────────────────────────┐
│                       Persistent Storage Volume (/data)                                │
│  • /data/agents.db (SQLite WAL — 14 relational tables)                                 │
│  • /data/workspace/ (user uploads, generated Markdown/CSV outputs)                     │
│  • /data/custom_tools/ (verified synthesized Python tool modules)                      │
└────────────────────────────────────────────────────────────────────────────────────────┘
```

### 6.2 Core Subsystems to Be Implemented

1. **Streaming LLM Client & Resilient ReAct Runtime (`hive/llm.py`, `hive/runner.py`):**
   - Implement a stdlib OpenAI-compatible HTTP client supporting both blocking and live `text/event-stream` SSE modes across cloud (e.g., DeepSeek, OpenAI) and local (Ollama, vLLM) endpoints.
   - Stream `reasoning_content`, `<think>...</think>` blocks, tool-invocation status events, and assistant text deltas via thread-local emitters, while accumulating exact prompt/completion token counts across nested orchestrator, worker, and tool-synthesis calls.
   - Build a shared ReAct loop with flat JSON schema validation, unknown-parameter stripping, plain-text JSON tool-call recovery for smaller models, error-as-observation retries, and a configurable `max_steps` termination safeguard.

2. **Hierarchical Orchestrator & Dynamic Worker Registry (`hive/orchestrator.py`):**
   - Design a manager `Orchestrator` equipped with meta-tools (`list_agents`, `create_agent`, `assign_task`, `list_tools`, `create_tool`, `recent_tasks`) that decomposes complex user prompts, creates or reuses specialized `AgentSpec` workers bound to specific models/endpoints and least-privilege tool subsets, and supports automatic fallback routing on endpoint failure.

3. **Self-Extending Dynamic Tool Creator / Tool Forge (`hive/tool_creator.py`, `hive/tools.py`):**
   - Route tool synthesis requests to a configurable flagship model (`[tool_creator]`) that outputs strict JSON `{name, description, parameters, code, tests}` implementing `def run(**kwargs) -> str`.
   - Implement a static AST safety verifier (`ast.NodeVisitor`) enforcing an explicit standard-library allowlist while blocking dangerous modules (`os`, `sys`, `subprocess`, `socket`, `ctypes`, `shutil`), dynamic code execution (`eval`, `exec`, `compile`, `__import__`), direct file `open()`, and dunder escapes (`__class__`, `__globals__`).
   - Provide workspace-confined helpers (`ws_read`, `ws_write`, `ws_list`) and execute generated unit tests inside an environment-scrubbed subprocess (15s timeout, no API keys) with up to 3 automated self-repair iterations before persisting to SQLite + `/data/custom_tools/` and hot-registering into `ToolLibrary`.
   - As part of our research hardening phase, extend this layer with OS/WASM resource isolation (`rlimit` / `bubblewrap` / WebAssembly) and semantic top-$k$ tool retrieval to prevent linear prompt bloat as toolboxes scale.

4. **Fail-Closed Control Plane, Persistence & Studio SPA (`hive/server.py`, `hive/registry.py`, `hive/dashboard.html`):**
   - Design a 14-table SQLite WAL schema (`agents`, `tasks`, `users`, `sessions`, `chat_messages`, `api_keys`, `settings`, `scheduled_tasks`, `schedule_runs`, `custom_tools`, `inbox_drafts`, `whatsapp_messages`, `whatsapp_chat_settings`, `user_channels`).
   - Implement PBKDF2-HMAC-SHA256 password hashing, HttpOnly session cookies, forced first-login bootstrap admin credential reset, SHA-256 hashed scoped API keys (`read`, `write`, `admin`) with client distribution kits, admin user governance (`active` / `restricted` / `revoked`), and hard per-user token quotas (`429` enforcement).
   - Build a zero-build, glassmorphic single-file Studio SPA featuring Dark/Light themes, streaming chat with a collapsible `Thinking…` / `Thought for Xs` trace and sticky-scroll behavior, validated `.md`/`.txt`/`.csv` uploads, an offline Markdown/CSV workspace viewer (Preview / Split / Raw-Edit), Tool Forge, Scheduler UI, Admin Dashboard, and interactive API Playground.

5. **Persistent Task Scheduler & Optional Modular Channels (`hive/scheduler.py`, `hive/channels/`):**
   - Build a persistent background scheduler supporting repeating intervals (5m–1h, 4h–24h) and timezone-aware daily schedules with weekday filters, crash recovery, quota checks, and run audit logs.
   - Implement optional, modular I/O channel adapters: **Email (IMAP/SMTP)** for unread triage, prioritized digests, and threaded reply drafts; **Per-User Telegram Bots** (long-polling, `/link` pairing, slash commands, document uploads); and an optional **Personal WhatsApp sidecar** (Docker Compose profile) featuring per-chat customizable debounce timers (seconds/minutes), customizable message history windows (`1–100` messages), multi-unread aggregation, optional per-chat persona context, and human-in-the-loop draft approval versus opt-in auto-reply.

---

## 7. Methodology & Experimental Evaluation Plan

### 7.1 Research Design
We will follow a two-stage **iterative systems-engineering and controlled empirical evaluation** methodology:
1. **System Construction & Hardening:** Implement the complete `agent-hive` platform in containerized Docker Compose environments, including an instrumented mock OpenAI-compatible server (`tests/mock_server.py`) for deterministic CI/load testing alongside live cloud and local LLM endpoints.
2. **Controlled Ablations & Red-Teaming:** Execute four structured benchmark suites to test Hypotheses H1–H3 quantitatively and qualitatively.

### 7.2 Planned Benchmarks & Datasets
- **Suite A — Tool Synthesis & Cost Amortization ($N = 60$ tasks):** 20 CSV/tabular analytics tasks, 20 Markdown/log transformation tasks, and 20 structured parsing/validation tasks, evaluated across $N \in \{1, 5, 10, 25\}$ recurring invocations to measure synthesis convergence and amortized token savings.
- **Suite B — Sandbox Security Red-Team ($N = 50$ adversarial payloads):** Covers AST bypass patterns (dunder traversal, `getattr` chains, comprehension escapes), path traversal outside `/data/workspace`, environment variable exfiltration, CPU/memory exhaustion, and outbound socket attempts.
- **Suite C — Heterogeneous Multi-Model Routing ($N = 40$ multi-step workflows):** Compares homogeneous frontier execution against heterogeneous routing (frontier orchestrator + reasoning worker / local open-weights worker) with and without ReAct text-call recovery and schema normalization.
- **Suite D — Multi-Tenant Concurrency & Modular Channel Stress Tests:** Simulated concurrent workloads (1, 5, 10, and 20 users across Studio SSE chat, API keys, scheduled tasks, and optional Email/Telegram/WhatsApp events), plus 60 synthetic/anonymized bursty messaging threads containing 30 embedded indirect prompt-injection payloads modeled after InjecAgent [18] and AgentDojo [19].

### 7.3 Baselines, Metrics & Statistical Analysis
- **Baselines:** (B1) Static built-in tools only; (B2) Ad-hoc `run_python` per task; (B3) Homogeneous frontier model without dynamic tool persistence; (B4) Proposed `agent-hive` architecture (with AST + OS/WASM sandbox and semantic tool retrieval ablation).
- **Metrics:** Task completion (`pass@1`), tool synthesis self-repair convergence (attempts 1–3), amortized token cost and USD-equivalent cost per task, tool-selection accuracy as library size scales ($10 \to 200$ tools), sandbox escape rate ($\%$), median ($p_{50}$) and tail ($p_{95}$) latency, quota-overrun count (target: $0$), and Attack Success Rate (ASR $\%$) on indirect prompt injections.
- **Statistical Validation:** Paired bootstrap confidence intervals ($95\%$ CI, 10,000 resamples) for `pass@1` and ASR; Wilcoxon signed-rank tests (Bonferroni-corrected $\alpha = 0.05$) for token cost and latency distributions; and Cohen's $\kappa$ for dual-rater human evaluation of output quality and trace usability.

### 7.4 Ethics, Privacy & Safety
All empirical benchmarks will use strictly synthetic or anonymized, consented data fixtures—no private third-party emails, messages, or credentials will be collected or published. Security red-teaming will execute strictly inside isolated Docker containers configured with non-root users (`uid 1000`), `--security-opt no-new-privileges:true`, and disabled external network egress.

---

## 8. Expected Outcomes & Contributions

1. **Open-Source Reference Platform (`agent-hive`):** A complete, self-hosted, Docker-deployable multi-model agent orchestration platform with zero-build Studio SPA, versioned REST + SSE streaming API, persistent scheduler, and modular I/O channels.
2. **Verified Dynamic Tool Synthesis Architecture:** A reusable blueprint and security evaluation of flagship-synthesized, AST-verified, test-repaired, and sandboxed custom tools with semantic retrieval.
3. **Empirical Multi-Model & Cost-Amortization Findings:** Quantitative evidence characterizing when and how hierarchical tool synthesis and heterogeneous cloud/local model routing outperform static or single-model baselines.
4. **Multi-Tenant Governance & IPI Safety Guidelines:** Practical design patterns for fail-closed RBAC, atomic token budgeting, real-time reasoning observability, and safe human-in-the-loop automation over external communication channels.

---

## 9. Proposed Implementation & Research Timeline (16 Weeks)

| Phase | Weeks | Core Engineering & Research Milestones |
|---|---|---|
| **Phase 1: Core Runtime & Persistence** | Weeks 1–4 | Design 14-table SQLite WAL schema; implement streaming OpenAI-compatible LLM client (`hive/llm.py`), resilient ReAct runner (`hive/runner.py`), hierarchical `Orchestrator` (`hive/orchestrator.py`), and interactive CLI (`main.py`). |
| **Phase 2: Dynamic Tool Forge & Governance** | Weeks 5–8 | Implement `ToolCreator` (`hive/tool_creator.py`) with AST allowlist, scrubbed subprocess test/repair loop, and OS/WASM sandbox hardening; build FastAPI control plane (`hive/server.py`) with PBKDF2 auth, RBAC, scoped API keys, and per-user token quotas. |
| **Phase 3: Studio SPA, Scheduler & Modular Channels** | Weeks 9–12 | Build zero-build glassmorphic Studio SPA (`hive/dashboard.html`) with live SSE thinking trace and Workspace MD/CSV viewer; implement persistent `TaskScheduler` (`hive/scheduler.py`) and optional modular channels (Email, Telegram, WhatsApp). |
| **Phase 4: Evaluation, Red-Teaming & Writing** | Weeks 13–16 | Execute Benchmark Suites A–D; perform security red-teaming, concurrency profiling, and statistical analysis; publish reproducible benchmark scripts and finalize thesis/paper manuscript. |

---

## 10. References

1. Yao, S., et al. (2023). *ReAct: Synergizing Reasoning and Acting in Language Models*. ICLR 2023.
2. Schick, T., et al. (2023). *Toolformer: Language Models Can Teach Themselves to Use Tools*. NeurIPS 2023.
3. Cai, T., Wang, X., Ma, T., Chen, X., & Zhou, D. (2024). *Large Language Models as Tool Makers (LATM)*. ICLR 2024.
4. Qian, C., et al. (2023). *CREATOR: Tool Creation for Disentangling Abstract and Concrete Reasoning of Large Language Models*. EMNLP 2023.
5. Wang, G., et al. (2023). *Voyager: An Open-Ended Embodied Agent with Large Language Models*. arXiv:2305.16291.
6. Yuan, L., et al. (2024). *CRAFT: Customizing LLMs by Creating and Retrieving from Specialized Toolsets*. ICLR 2024.
7. Wang, Z., et al. (2024). *TroVE: Inducing Verifiable and Efficient Toolboxes for Solving Programmatic Tasks*. ICML 2024.
8. Wang, X., et al. (2024). *Executable Code Actions Elicit Better LLM Agents (CodeAct)*. ICML 2024.
9. Roucher, A., et al. (2025). *smolagents: A Smol Library to Build Great Agentic Systems*. Hugging Face.
10. Iqbal, U., et al. (2024). *LLM Platform Security: Applying a Systematic Evaluation Framework to OpenAI's ChatGPT Plugins*. IEEE S&P Workshops.
11. Agache, A., et al. (2020). *Firecracker: Lightweight Virtualization for Serverless Applications*. USENIX NSDI 2020.
12. Wu, Q., et al. (2023). *AutoGen: Enabling Next-Gen LLM Applications via Multi-Agent Conversation*. arXiv:2308.08155.
13. Hong, S., et al. (2024). *MetaGPT: Meta Programming for A Multi-Agent Collaborative Framework*. ICLR 2024.
14. Wang, X., et al. (2025). *OpenHands: An Open Platform for AI Software Developers as Generalist Agents*. ICLR 2025.
15. Greshake, K., et al. (2023). *Not What You've Signed Up For: Compromising Real-World LLM-Integrated Applications with Indirect Prompt Injection*. ACM AISec 2023.
16. Hines, K., et al. (2024). *Defending Against Indirect Prompt Injection Attacks with Spotlighting*. arXiv:2403.14720.
17. Debenedetti, E., et al. (2025). *Defeating Prompt Injections by Design (CaMeL)*. arXiv:2503.18813.
18. Zhan, Q., et al. (2024). *InjecAgent: Benchmarking Indirect Prompt Injections in Tool-Integrated Large Language Model Agents*. ACL 2024.
19. Debenedetti, E., et al. (2024). *AgentDojo: A Dynamic Environment to Evaluate Prompt Injection Attacks and Defenses for LLM Agents*. NeurIPS 2024.
