# contract/03_core_interfaces.md — shared functions (exact names and signatures)

Later files import these. Do not rename.

## app/core/config.py
`settings` — instance of `Settings(BaseSettings)` reading `.env`. Fields: `DATABASE_URL`, `REDIS_URL`, `JWT_SECRET`, `JWT_EXPIRE_MINUTES=480`, `CORS_ORIGINS` (comma string → list via property `cors_origins_list`), `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER=""`, `SMTP_PASSWORD=""`, `EMAIL_FROM`.

## app/core/db.py
`engine`, `SessionLocal`, `Base` (DeclarativeBase), `get_db()` (FastAPI dependency yielding a Session, always closed).

## app/core/security.py
`hash_password(plain: str) -> str`
`verify_password(plain: str, hashed: str) -> bool`
`create_access_token(user_id: int, room_id: int, role: str) -> str`  (claims: `sub` = str(user_id), `room_id`, `role`, `exp`)
`decode_access_token(token: str) -> dict`  (raises `ValueError` if invalid/expired)

## app/core/deps.py
`bearer_scheme = HTTPBearer(auto_error=False)` — reads the `Authorization: Bearer <token>` header. (Do NOT use OAuth2PasswordBearer: login is JSON, and with HTTPBearer the `/docs` Authorize button lets you simply paste a token.)
`get_current_user(credentials=Depends(bearer_scheme), db=Depends(get_db)) -> User` — missing/invalid/expired token => 401 `{"detail": "Not authenticated"}`; loads the user from the DB; user must have `status == active`, else 403 `{"detail": "Account not active"}`.
`require_student(user=Depends(get_current_user)) -> User`
`require_admin(user=Depends(get_current_user)) -> User`   (role admin OR master_admin)
`require_master(user=Depends(get_current_user)) -> User`  (master_admin only)
Wrong role => 403 `{"detail": "Not allowed"}`.

## app/schemas/common.py
`Page[T]` generic Pydantic model: `items: list[T]`, `total: int`, `page: int`, `page_size: int`.
`PageParams` helper not required; routers take `page: int = 1, page_size: int = 20`.

## app/services/audit_service.py
`log_action(db, room_id: int, actor_id: int, action: str, target_type: str | None = None, target_id: int | None = None, details: dict | None = None) -> None`  (adds a row; does not commit; caller commits)

## app/services/notification_service.py
`notify(db, room_id: int, user_id: int, type: str, title: str, body: str = "", link: str | None = None, dedupe_key: str | None = None) -> None`  (skips silently if `dedupe_key` already exists; does not commit)
`notify_many(db, room_id: int, user_ids: list[int], type: str, title: str, body: str = "", link: str | None = None) -> None`

## app/services/eligibility.py  (pure: no DB, no FastAPI)
```
@dataclass Reason: code: str; message: str
@dataclass EligibilityResult: eligible: bool; reasons: list[Reason]
check_eligibility(profile, posting, room, existing_application, now) -> EligibilityResult
```
`profile`, `posting`, `room`, `existing_application` are the ORM objects (or simple objects with the same attribute names); `existing_application` may be None. Rules and codes: see contract/04_api.md §Eligibility.

## app/services/cache.py (added later, optional)
`get_cached(key) -> str | None`, `set_cached(key, value, ttl=60)`, `delete_prefix(prefix)`. Must silently do nothing if Redis is down.

## Test helpers (tests/conftest.py)
Fixtures: `db`, `client` (FastAPI TestClient using the test DB), and plain functions `make_room(client, code="TEST") -> dict`, `make_student(client, room_code, roll="S001", ...) -> dict`, `make_admin(client, room_code, username="coord1") -> dict`, `auth_header(token) -> dict`. Each `make_*` returns `{"token": ..., "user": {...}}`. Test DB: `postgresql+psycopg://campfire:campfire@localhost:5432/campfire_test`; tables created once per session and emptied after each test.
