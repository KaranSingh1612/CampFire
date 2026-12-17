# 09_COMMANDS.md — copy-paste commands

Windows users: use PowerShell. macOS/Linux: any terminal. Lines starting with `#` are comments.

## A. Check installs (once)
```
git --version
node -v
npm -v
docker --version
docker compose version
python --version      # 3.12 or 3.13 recommended. If 3.14 gives package errors, install 3.13 and use it for the venv.
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```
VS Code: Python, Pylance, Ruff, ESLint, Tailwind CSS IntelliSense, Docker extensions.

## B. Create the repo
1. On GitHub create an empty repo `campfire`. Clone it: `git clone <url>` then `cd campfire`.
2. Copy into it: `AGENT_RULES.md` (root), the `contract/` folder, and the numbered guides into a folder named `guide/`.
3. Create `.gitignore` with these lines:
```
.env
venv/
__pycache__/
*.pyc
node_modules/
dist/
.pytest_cache/
storage/
.DS_Store
```
4. `git add . && git commit -m "docs: add project guides and contract" && git push`

## C. Create folders (run from the repo root)
macOS/Linux:
```
mkdir -p backend/app/{core,models,schemas,routers,services,tasks} backend/tests backend/scripts docs/screenshots
for d in backend/app backend/app/core backend/app/models backend/app/schemas backend/app/routers backend/app/services backend/app/tasks backend/tests backend/scripts; do touch $d/__init__.py; done
```
PowerShell:
```
$dirs = "backend/app","backend/app/core","backend/app/models","backend/app/schemas","backend/app/routers","backend/app/services","backend/app/tasks","backend/tests","backend/scripts","docs/screenshots"
foreach ($d in $dirs) { New-Item -ItemType Directory -Force $d | Out-Null }
foreach ($d in $dirs | Where-Object { $_ -ne "docs/screenshots" }) { New-Item -ItemType File -Force "$d/__init__.py" | Out-Null }
```

## D. Backend environment (once, then every new terminal activate the venv)
```
cd backend
python -m venv venv
# Windows PowerShell:   venv\Scripts\Activate.ps1
# Windows cmd:          venv\Scripts\activate.bat
# macOS/Linux:          source venv/bin/activate
```
After packet B01 gives you `requirements.txt`:
```
pip install -r requirements.txt
pip freeze > requirements.txt     # pins exact versions
copy .env.example .env            # Windows;  cp .env.example .env  on macOS/Linux
```
PowerShell blocked scripts? Run once: `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`.
In VS Code: Ctrl+Shift+P → "Python: Select Interpreter" → pick the one in `backend/venv`.

## E. Services (Docker Desktop must be open)
```
docker compose up -d db redis mailpit
docker compose ps
# create the test database once:
docker compose exec db psql -U campfire -c "CREATE DATABASE campfire_test;"
```
pgAdmin connection: host `localhost`, port `5432`, database `campfire`, user `campfire`, password `campfire`. Mailpit inbox: http://localhost:8025

## F. Alembic (once, before B05)
```
cd backend
alembic init alembic
# agent replaces alembic/env.py (packet B05), then:
alembic revision --autogenerate -m "initial tables"
alembic upgrade head
```

## G. Frontend project (Day 7, before F01)
From the repo root:
```
npm create vite@latest frontend -- --template react-ts
cd frontend
npm install
npm install tailwindcss@3 postcss autoprefixer @tanstack/react-query@5 react-router-dom@6 react-hook-form zod@3 @hookform/resolvers@3 lucide-react date-fns
npx tailwindcss init -p
```
Delete `src/App.css` and the `src/assets` folder. Packet F01 replaces `index.html`, `src/main.tsx`, `src/App.tsx`, `src/index.css`, `tailwind.config.js`, `postcss.config.js`.
Optional `frontend/.env`: `VITE_API_URL=http://localhost:8000/api/v1`

## H. Daily run commands
```
# terminal 1 (backend, venv active):   cd backend && uvicorn app.main:app --reload
# terminal 2 (frontend):                cd frontend && npm run dev
# tests:                                cd backend && pytest
# seed demo data:                       cd backend && python -m scripts.seed
# worker (Day 13):                      cd backend && celery -A app.tasks.celery_app worker -B -l info
# API docs:  http://localhost:8000/docs     App: http://localhost:5173
```

## I. Git every packet
```
git status
git add .
git commit -m "feat: <packet message>"
git push
git log --oneline          # history
git restore .              # throw away uncommitted changes (careful)
```

## J. Docker full stack (Day 13)
```
docker compose up --build        # everything
docker compose logs -f api       # watch one service
docker compose down              # stop (add -v to also wipe the database)
```

## K. Troubleshooting
| Problem | Try |
|---|---|
| `docker` fails | Open Docker Desktop and wait until it says running |
| Port 5432 already used | Stop other Postgres, or change the host port in `docker-compose.yml` to `5433:5432` and update `DATABASE_URL` |
| `ModuleNotFoundError: app` | Run commands from `backend/`; check `__init__.py` files exist |
| pip install fails on Python 3.14 | Recreate venv with Python 3.13/3.12 (`py -3.13 -m venv venv` on Windows) |
| Alembic sees no tables | `models/__init__.py` must import every model; check env.py uses `Base.metadata` |
| CORS error in browser | `CORS_ORIGINS` in `backend/.env` must include `http://localhost:5173`; restart backend |
| 401 on every request | Token missing/expired; log in again; check `campfire_token` in browser storage |
| Tailwind classes do nothing | `tailwind.config.js` `content` must include `./index.html` and `./src/**/*.{ts,tsx}` |
| Agent output missing files | Reply: "You skipped <path>. Output only that file, complete." |
| Data from another room appears | Stop. Ask an agent to fix the missing `room_id` filter in that service and add a test |
