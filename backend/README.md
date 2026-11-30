# Backend: OpenAI Agents SDK over AG-UI

The agent server of the harness: `agent_server.py` (FastAPI) serves one AG-UI endpoint per agent with
`add_openai_agents_fastapi_endpoint`, on port 8291 (the doc uses 8000).

| File | What |
|---|---|
| `agent_server.py` | The quickstart's three `agent_server.py` lines (marked `# doc`), completed with the imports, `Agent`, `AGENTS` and `lifespan` the page never shows (`ADDED:`, FINDINGS.md #1). Agents: `default` (quickstart and guide pages), `subagents` (Sub-agents page). `GET /health` for `start-all.sh` and CI. |
| `_common.py` | The quickstart's `_common.py`, with the imports and constants it uses but never defines (`ADDED:`). |
| `demo_agents/subagents.py` | The Sub-agents page's agent, verbatim; `demo_agents/_common.py` supplies the `MODEL` / `chat_settings` the page never shows. |

## Run

```bash
cp .env.example .env      # set OPENAI_API_KEY
uv sync
uv run --env-file .env python agent_server.py
```

`bash ../start-all.sh` starts it together with the runtime and the Angular apps.
