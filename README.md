# EV Route Planner

![CI](https://github.com/shaynakhan019-sudo/ev_route_planner/actions/workflows/ci.yml/badge.svg)

A web app that visualises electric-vehicle routes on a network of locations and
charging stations. Pick a start, a destination and a search algorithm (A*, UCS,
Greedy Best-First or BFS) and watch the route appear on the map.

**Live demo:** https://ev-route-planner-2.onrender.com

> The backend runs on Render's free plan and goes to sleep after about 15 minutes
> without traffic. The first request after a pause can take around a minute.
> Open the page once and wait for the dropdowns to fill.

## Tech stack

| Part | Tech |
|------|------|
| Frontend (`frontend/`) | React 18, TypeScript, Vite, Tailwind CSS, shadcn/ui, Lucide, React Flow (`@xyflow/react`), Framer Motion |
| Backend (`ev_route_planner/`) | Python 3.12, Flask, BFS / UCS / Greedy / A* |
| Tests | pytest (backend, 35 tests), Vitest + React Testing Library (frontend, 14 tests) |
| DevOps | GitHub Actions, Docker, Docker Compose, Nginx, Render |

## How it works

```
Browser ──> Frontend (static files) ──/api──> Flask backend (gunicorn)
```

The frontend only talks to three endpoints (see [docs/api.md](docs/api.md)):
`GET /api/locations`, `GET /api/graph` and `POST /api/route`. The graph is held
in `ev_route_planner/graph.py`, so no database is needed.

## Quick start (Docker, one command)

```bash
docker compose up --build
```

Open <http://localhost:8080>. The API is also reachable at <http://localhost:8000/api/graph>.

## Quick start (local development)

Run the backend and the frontend in two terminals, both at the same time.

Backend (terminal 1, from the repo root):

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements-dev.txt
python -m ev_route_planner.app          # http://localhost:8000
```

Frontend (terminal 2):

```bash
cd frontend
npm install
npm run dev                             # http://localhost:5173 (proxies /api to :8000)
```

If you see `Address already in use` on port 8000, an older server is still
running (another terminal tab or Docker). Stop it with `Ctrl+C`, or find it with
`lsof -i :8000`.

## Running the tests

```bash
# backend (from the repo root, venv active)
python -m pytest -v

# frontend
cd frontend && npm test
```

Lint and type-check, exactly as CI runs them:

```bash
ruff check .                            # backend lint
cd frontend && npm run lint && npx tsc -b
```

CI (`.github/workflows/ci.yml`) runs all of this on every push and pull request,
plus a production build and a Docker image build.

## Production build

```bash
cd frontend
npm run build                           # outputs frontend/dist
```

## Deployment

The live demo runs on [Render](https://render.com) as two services: the backend
as a Docker web service and the frontend as a static site. Full steps and
settings are in [docs/deployment.md](docs/deployment.md).

## Documentation

- [docs/setup.md](docs/setup.md): installation, running, production build, troubleshooting
- [docs/deployment.md](docs/deployment.md): deploying to Render
- [docs/api.md](docs/api.md): the API contract with examples
- [docs/structure.md](docs/structure.md): project structure and how the pieces fit together
- [docs/testing-and-ci.md](docs/testing-and-ci.md): tests, CI pipeline and Docker details

## Team

The project was split into four parts: backend (Flask and algorithms), UI shell
(themes and layout), the route planner page, and testing, DevOps and docs.
