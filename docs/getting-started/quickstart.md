# Quickstart

Get **`agent-hive`** running in under 5 minutes with Docker Compose (recommended) or directly with Python 3.12.

---

## Option 1: Docker Compose (Recommended)

### 1. Copy the environment template
```bash
cp .env.example .env
```

Edit `.env` and add your API key (e.g., DeepSeek or any OpenAI-compatible provider):
```env
DEEPSEEK_API_KEY=sk-your-deepseek-api-key
HIVE_PORT=8000
```

### 2. Build and start the server
```bash
docker compose up -d --build
```

*(Optional)* If you also want the personal WhatsApp sidecar enabled, include the `whatsapp` profile:
```bash
docker compose --profile whatsapp up -d --build
```

### 3. Retrieve your first-login admin credentials
On first boot (when no admin account exists in `/data/agents.db`), `agent-hive` generates a one-time bootstrap admin username (`admin_<6hex>`) and random password and prints them to container logs:
```bash
docker compose logs agent-hive
```

### 4. Sign in and reset admin credentials
1. Open `http://localhost:8000/` (or your configured `HIVE_PORT`).
2. Sign in with the temporary credentials from `docker compose logs`.
3. Complete the mandatory **Reset Credentials** prompt to set your permanent admin username and password. Until this reset is completed, all other API endpoints return `403 MUST_RESET_CREDENTIALS`.

### 5. Verify health
```bash
curl http://localhost:8000/health
```

---

## Option 2: Local Python CLI (Zero-Pip Mode)

The interactive CLI uses only the Python 3.11+ standard library (FastAPI is imported lazily only when `--serve` is passed):

```bash
cp config.toml.example config.toml
cp .env.example .env
# Edit .env and set DEEPSEEK_API_KEY=...

python3 main.py
```

Inside the REPL:
```text
you> create an agent that summarizes web pages, then summarize https://example.com into notes/example.md
you> /agents
you> /model
you> /tasks
```

To start the web Studio & REST API locally without Docker:
```bash
pip install -r requirements.txt
python3 main.py --serve --host 0.0.0.0 --port 8000
```

---

## Next Steps
- [Configuration](configuration.md) — Configure multiple endpoints, local Ollama/vLLM models, and runtime limits.
- [Studio Guide](studio-guide.md) — Tour of the glassmorphic Studio SPA, streaming thinking trace, uploads, and Workspace viewer.
- [Agents & Models](../features/agents-and-models.md) — Mix and match orchestrator and worker models.
