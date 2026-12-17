# 03_SCHEDULE_15_DAYS.md

Day 1 can be any day you start. If you start Tuesday 15 Dec 2026, Day 15 = Tuesday 29 Dec 2026.
Pace: ~3 packets/day plus a learning block. Packet IDs refer to `06_WORK_PACKETS.md`. Every day ends with: tests green or page working, commit, push, 3-line log entry.

## Before Day 1 (one hour)
Do `09_COMMANDS.md` section A (check installs, Git identity, create repo, copy these docs in).

| Day | Learn (see 02_LEARNING_GUIDE) | Packets | Done when |
|---|---|---|---|
| **1** | Web/HTTP basics, Git, Python/FastAPI basics | B01, B02, B03 | `/health` works; models import; Docker services up |
| **2** | SQL basics, SQLAlchemy and migrations | B04, B05, B06 | 14 tables in pgAdmin; security/deps files in place |
| **3** | Authentication, Pydantic | B07, B08, B09 | Can create room, join, log in via `/docs`; auth tests pass |
| **4** | Multi-tenancy, intro to pytest | B10, B11, B12 | Users, profile, eligibility tests pass |
| **5** | Eligibility walkthrough | B13, B14, B15 | Create posting, apply, track via `/docs` |
| **6** | Read `/docs` as an API tour | B16, B17, B18, B19 | **Backend complete**: seed works, `pytest` all green |
| **7** | React + TypeScript basics, Tailwind | Create Vite project (09_COMMANDS B), F01, F02, F03, F04 | Cream/ink page runs; types and client in place |
| **8** | React Router, TanStack Query | F05, F06, F07 | Create community, log in as all roles, see the 3-column shell |
| **9** | Forms | F08, F09, F10 | Feed, detail, apply, post a job from the browser |
| **10** | – (testing mindset) | F11, F12, F13, F14 | Saved, applied, profile, users, tracker work |
| **11** | Product walkthrough | F15, F16, F17 | Announcements, notifications, help, calendar work |
| **12** | **Buffer day** | F18, F19 + fix list | All pages done; fix bugs; check the app as all 3 roles |
| **13** | Docker/Compose, Redis/Celery | I01, B20, B21 | `docker compose up --build` runs everything; reminder email in Mailpit |
| **14** | CI/CD, deployment | I02, I03 | Green CI; app live on a public URL |
| **15** | System design, interview prep | D01, screenshots, resume bullets | README complete, demo recorded, project on resume |

## If you fall behind (cut in this order)
1. B21 Redis cache.
2. B20 Celery reminders (keep notifications in-app; still mention reminders as roadmap).
3. F17 calendar/reminders pages (keep the backend).
4. I03 live deploy: instead record a demo video and put screenshots in the README (the project still counts).
5. F18 stats polish (keep the Stats page only).
**Never cut:** auth, role checks, cross-room tests, eligibility, the README, Docker Compose.

## If you're ahead
Add the AI feature later as an extra packet: "paste job description → pre-filled posting form" (one backend packet using a free LLM API + one frontend button). Do it only after Day 15's checklist is done.

## Daily routine (copy into your notes)
Morning: learn block (the day's topics) → Packet 1 → Packet 2 → break → Packet 3 → test everything from the day → commit/push → log 3 lines (what worked, what broke, tomorrow's first packet).

## Checkpoints
- **End Day 6:** backend demo via `/docs` with seed data. If not done, drop F17 and B21 now.
- **End Day 9:** a job can be posted and applied to from the browser. This is the heart of the product.
- **End Day 12:** feature complete.
- **End Day 14:** live link works or demo is recorded.
