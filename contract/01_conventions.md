# contract/01_conventions.md — rules shared by all code

## Stack and pinned libraries (use ONLY these)
**Backend (Python 3.12 or 3.13):** fastapi[standard], uvicorn, sqlalchemy>=2, psycopg[binary] (v3), alembic, pydantic>=2, pydantic-settings, bcrypt, PyJWT, pytest, httpx, ruff, redis, celery.
**Frontend:** react, react-dom, typescript, vite, tailwindcss@3 (with postcss, autoprefixer), @tanstack/react-query@5, react-router-dom@6, react-hook-form, zod@3, @hookform/resolvers@3, lucide-react, date-fns.
No other libraries. No UI kits. No chart or calendar libraries.

## Backend conventions
- Package root: `backend/app`. Import style: `from app.core.db import get_db`.
- SQLAlchemy 2.0 style (`select(...)`, `db.scalars(...)`, `Mapped[...]`, `mapped_column`). **Synchronous**, not async.
- DB URL form: `postgresql+psycopg://campfire:campfire@localhost:5432/campfire`.
- Routers are thin (call a service or do a tiny query). Business rules go in `services/`. Every route has `response_model` and an explicit `status_code` on creates (201) and deletes (204).
- API prefix: `/api/v1` (set in `main.py` when including routers). `/health` has no prefix.
- JSON keys: snake_case. Datetimes: timezone-aware UTC, ISO-8601. IDs: int. Decimals: send as float.
- Room code: stored UPPERCASE. Student `username` = roll number stored UPPERCASE. Admin username stored as typed, compared case-insensitively (store lowercase).
- Passwords: 8 to 72 characters (bcrypt limit). Validate in Pydantic.
- Not found OR belongs to another room => **404** (never 403) so rooms cannot probe each other.
- Status codes: 200 read/update, 201 create, 204 delete/no body, 401 bad/missing token or bad login, 403 wrong role / account not active, 404 missing, 409 duplicate/conflict, 422 validation or not eligible.
- Error body: `{"detail": "message"}`. Eligibility failure body: `{"detail": {"code": "NOT_ELIGIBLE", "reasons": [{"code": "CGPA_TOO_LOW", "message": "..."}]}}`.
- Lists that can grow: `Page` shape `{"items": [...], "total": int, "page": int, "page_size": int}`; query params `page` (default 1) and `page_size` (default 20, max 100).

## Frontend conventions
- API base URL: `import.meta.env.VITE_API_URL` (default `http://localhost:8000/api/v1`).
- Token in `localStorage` under key `campfire_token`. Sent as `Authorization: Bearer <token>`.
- All network code lives in `src/api/*.ts` (plain functions + TanStack Query hooks in the same file). Components never call `fetch`.
- One component per file, named like the file, under about 120 lines; split when larger.
- Show loading (skeleton), empty and error states for every data view.
- Hiding a button by role is only for looks; the backend enforces permissions.

## Naming
Files: Python `snake_case.py`; React components `PascalCase.tsx`; other TS `camelCase.ts`. DB tables plural snake_case; model classes singular PascalCase.
