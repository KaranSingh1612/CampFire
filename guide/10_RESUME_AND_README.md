# 10_RESUME_AND_README.md — making it resume-ready

## Project title and one-liner
**Campfire: multi-tenant campus placement platform** (FastAPI, PostgreSQL, React/TypeScript, Redis, Celery, Docker)
One-liner: "A private-room-per-college placement portal where TPOs post jobs with automatic eligibility checks and students apply, track and get reminders."

## Resume bullets (replace numbers with your real ones after Day 15)
- Designed and shipped a **multi-tenant placement platform** with three roles (TPO, coordinator, student) using FastAPI, PostgreSQL and React + TypeScript; strict per-college data isolation enforced on every query and covered by automated tests.
- Built a **rule-based eligibility engine** (CGPA, branch, backlogs, batch, placed-student policy) that returns all failing reasons; covered by **N unit tests** including boundary cases.
- Implemented **JWT authentication with bcrypt hashing**, role-based access control, an approval queue, and an append-only **audit log** for the master admin.
- Added **N REST endpoints** with Pydantic validation, Alembic migrations, and **pytest suite (N tests)**; CI on **GitHub Actions** runs lint and tests on every push.
- Built background **Celery + Redis** jobs for deadline and test reminders with email delivery, and Redis caching of the job feed with invalidation on change.
- Containerised the whole stack with **Docker Compose** and deployed it (Render + Neon / AWS); wrote the product spec, API contract and architecture docs.
- Professional UI (Tailwind) with announcements, notifications, saved jobs, calendar, help chat, and placement stats dashboard.

**Honest AI-assisted framing (use in interviews and optionally in the README):** "I wrote the product spec, data model and API contract, then built it in small verified increments with AI coding assistants. I ran and tested everything, wrote the test requirements, and can walk through every part." This is accurate, and the 15 questions in `02_LEARNING_GUIDE.md` prepare you for it. Do not claim you hand-typed the code.

## README checklist (packet D01 generates it; you verify)
- [ ] Title, one-liner, live link (or "demo video" link), screenshots (3 to 6)
- [ ] Features list by role
- [ ] Tech stack table
- [ ] Architecture diagram (Mermaid) and ER diagram (Mermaid)
- [ ] How the eligibility engine works (short)
- [ ] Security notes (hashing, JWT, tenancy isolation, audit log)
- [ ] Local setup in under 10 lines (`docker compose up --build`, seed command, demo logins)
- [ ] How to run tests
- [ ] Demo credentials: room `DEMO`, `tpo` / `Demo@1234`, `coord1` / `Demo@1234`, `S001` / `Demo@1234`
- [ ] Roadmap: AI job-post autofill, resume analysis, CSV import, WebSockets
- [ ] Note about free hosting sleeping (if on Render)

## Screenshots to take (Day 15)
1. Landing page. 2. Master admin view (left sidebar with room/audit bars). 3. Student feed with eligibility badges. 4. Job detail with "not eligible" reasons. 5. Posting form with a custom field. 6. Applicants tracker. 7. Announcements and notifications on the right. 8. Calendar. 9. Stats. 10. Mailpit with a reminder email. Save in `docs/screenshots/`.

## 3-minute demo script (record with any screen recorder, post on YouTube unlisted or in the README)
1. (20s) "Campfire gives every college a private room." Create a community as TPO.
2. (30s) Post a job with criteria and a custom field.
3. (30s) Log in as a student: feed, eligible vs not eligible, apply.
4. (30s) As coordinator: change status to selected; student gets a notification.
5. (30s) Help chat: ask as student; answer as admin; show it vanishes for the other admin.
6. (20s) Stats and audit log as master.
7. (20s) Show `pytest` passing and CI green.

## GitHub polish
Pin the repo; add topics (fastapi, react, postgresql, docker, placement); keep commit history clean (one commit per packet already does this); a green CI badge in the README; a short LinkedIn post with the demo video.

## Last-day verification (Day 15)
Fresh clone in a new folder → `docker compose up --build` works from the README alone; the seed command works; all three roles can log in; no secrets in the repo (`git log -p | grep -i secret` shows nothing real).
