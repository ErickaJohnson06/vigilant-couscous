# render-reset-docker

A minimal, Docker-based FastAPI app pinned to Python 3.12 with wheel-safe deps (pandas 2.2.2).
This avoids the pandas compile failure on CPython 3.13 by controlling the runtime via Docker.

## Files
- `Dockerfile` -> Python 3.12-slim, installs wheels, starts uvicorn on port 8080
- `requirements.txt` -> pinned packages
- `app.py` -> sample app
- `render.yaml` -> Render Blueprint for one-click deploy (Docker)
- `.dockerignore` -> keeps image small

## Deploy: Render (Blueprint)
1. Push this folder to a new GitHub repo.
2. In Render: **New → Blueprint** → connect the repo.
3. Review the `render.yaml` and click **Apply**.
4. After the service appears, it will build and start automatically.

You should NOT see any pandas compilation; logs will show `Using cached pandas-2.2.2-...whl`.
