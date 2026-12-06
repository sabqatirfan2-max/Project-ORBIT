# ORBIT

**Reliable, self-hostable AI automation.**

ORBIT is an open-source project for building AI-powered workflows with explicit tool permissions, human approval checkpoints, execution history, and verifiable outcomes.

> Early scaffold: the first milestone is a minimal FastAPI service and a clean foundation for the execution engine. This is not yet a production-ready agent platform.

## Stack
- Backend: Python 3.11+, FastAPI, Pydantic
- Frontend: Next.js + TypeScript (planned; scaffold included)
- Database: PostgreSQL (planned)
- Worker/queue: planned
- Tests: pytest

## Quick start

```bash
cd apps/api
python -m venv .venv
source .venv/bin/activate       # Windows: .venv\\Scripts\\activate
pip install -e ".[dev]"
uvicorn orbit_api.main:app --reload
```

Open http://127.0.0.1:8000/docs and check http://127.0.0.1:8000/api/v1/health.

Run tests from the repository root:

```bash
pip install -e "apps/api[dev]"
pytest
```

## Repository layout

- `apps/api/` — FastAPI application
- `apps/worker/` — future background worker entry point
- `apps/studio/` — Next.js frontend placeholder
- `packages/` — future engine, policy, provider and tool packages
- `integrations/` — connector implementations
- `docs/` — architecture and development notes
- `examples/` — example workflow definitions

## Design principles
1. Explicit permissions for every tool.
2. Durable, observable workflow execution.
3. Human approval for sensitive actions.
4. Provider-neutral model integration.
5. Self-hosting as a first-class deployment option.

## Status
See [ROADMAP.md](ROADMAP.md) and [CONTRIBUTING.md](CONTRIBUTING.md).
