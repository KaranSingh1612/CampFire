# 06_WORK_PACKETS.md — the whole app as small, independent agent jobs

Each packet is **one chat** with any free AI model. A packet produces **1 to 5 files** (small enough to fit one free-model reply). You paste the standard prompt, attach the listed files, save the output files, run the check, commit.

## The standard prompt (copy, fill the two <> parts)
```
You are generating files for the project Campfire. I do not code. Follow the attached AGENT_RULES.md exactly, including the output format (### FILE: path + one complete code block per file).

TASK: <paste the "Task" line of the packet>
FILES TO CREATE: <paste the "Creates" list>
Use the attached contract files for all names, fields and endpoints.
```
Attach (paste as text if the chat can't take files): `AGENT_RULES.md` + the packet's **Attach** files. For packets that change an earlier file, also attach that file.

## If something goes wrong
- **Reply cut off:** send `Continue from NEXT FILE. Same format.`
- **Model skipped or shortened a file:** send `File <path> was incomplete. Output the complete file again, no omissions.`
- **Error when you run it:** use the FIX prompt below.
- **Model ignores the contract/invents names:** start a fresh chat and re-attach the contract. Use a different free model.
```
FIX prompt:
Project Campfire. Follow AGENT_RULES.md. This error happened when I did <what you did>:
<paste only the last ~20 lines of the error>
Here is the file involved: <paste file>
Attached contract: <relevant file>
Output the corrected COMPLETE file(s) only.
```

## Free-model tips
Use the biggest-context free chat for packets with many attachments (B13, B14, F-series). Rotate between tools when a limit hits: each packet is self-contained, so any model can take the next one. Never continue a long chat; one packet = one chat.

---

# BACKEND PACKETS

### B01 · Backend skeleton and dev services
**Attach:** contract/01_conventions.md, contract/03_core_interfaces.md (config + db parts)
**Task:** Set up the backend project base: dependencies list, env example, settings, database connection, a FastAPI app with CORS and a `/health` route, and the Docker Compose file for local Postgres, Redis and Mailpit.
**Creates:** `backend/requirements.txt` (unpinned names from contract/01; you pin later with `pip freeze`), `backend/.env.example`, `backend/app/core/config.py`, `backend/app/core/db.py`, `backend/app/main.py`, `docker-compose.yml` (services db=postgres:16 user/password/db all `campfire`, redis:7, mailpit axllent/mailpit ports 8025 and 1025, volume for db)
**Check:** `docker compose up -d`; `uvicorn app.main:app --reload`; open `localhost:8000/health` → `{"status":"ok"}`.
**Commit:** `feat: backend skeleton and dev services`

### B02 · Models: rooms, users, profiles
**Attach:** contract/02_database.md, contract/03_core_interfaces.md (db part), `backend/app/core/db.py`
**Task:** Write the SQLAlchemy models and enums for Room, User, StudentProfile.
**Creates:** `backend/app/models/enums.py`, `models/room.py`, `models/user.py`, `models/profile.py`
**Check:** `python -c "from app.models.user import User"` (run from `backend/`) prints nothing.
**Commit:** `feat: room, user, profile models`

### B03 · Models: postings, applications, bookmarks
**Attach:** contract/02_database.md, `models/enums.py`, `models/user.py`
**Creates:** `models/posting.py`, `models/application.py` (Application + ApplicationHistory), `models/bookmark.py`
**Commit:** `feat: posting, application, bookmark models`

### B04 · Models: the rest + models/__init__
**Attach:** contract/02_database.md, `models/enums.py`
**Creates:** `models/notification.py`, `models/announcement.py`, `models/help.py` (HelpQuestion, HelpAnswer, HelpSnooze), `models/reminder.py`, `models/audit.py`, `models/__init__.py` (imports every model from B02-B04)
**Check:** `python -c "import app.models"` works.
**Commit:** `feat: remaining models`

### B05 · Alembic setup
**Attach:** `backend/app/core/db.py`, `backend/app/core/config.py`, `models/__init__.py`
**Task:** Configure Alembic to read the DB URL from settings and use `Base.metadata`. (You run `alembic init alembic` first, see 09_COMMANDS.md; the agent edits env.py.)
**Creates:** `backend/alembic/env.py` (complete replacement)
**Then you run:** `alembic revision --autogenerate -m "initial tables"` and `alembic upgrade head`. Open pgAdmin and confirm ~14 tables exist.
**Commit:** `feat: initial migration`

### B06 · Security and dependencies
**Attach:** contract/01_conventions.md, contract/03_core_interfaces.md, `core/config.py`, `core/db.py`, `models/user.py`
**Creates:** `backend/app/core/security.py`, `backend/app/core/deps.py`, `backend/app/schemas/common.py`
**Commit:** `feat: password hashing, JWT, role dependencies`

### B07 · Auth endpoints
**Attach:** contract/04_api.md (Shared shapes + Auth), contract/02_database.md, contract/03_core_interfaces.md, `core/security.py`, `core/deps.py`, `models/room.py`, `models/user.py`, `models/profile.py`
**Creates:** `schemas/auth.py`, `schemas/room.py` (RoomOut/RoomUpdate/PasswordsIn), `services/auth_service.py`, `services/audit_service.py`, `routers/auth.py`
**Check:** in `/docs`: create a room, join as student, login, click Authorize in `/docs`, paste the access_token, then call GET /auth/me.
**Commit:** `feat: auth endpoints`

### B08 · Test setup and auth tests
**Attach:** contract/03_core_interfaces.md (test helpers), contract/04_api.md (Auth), `main.py`, `core/db.py`, `routers/auth.py`
**Creates:** `backend/pytest.ini`, `backend/tests/conftest.py`, `backend/tests/test_auth.py` (cases: create room, duplicate code 409, join admin wrong key 401, join student, approval-mode pending, login ok, wrong password 401, pending login 403, student token on admin route 403 once any exists)
**Check:** `pytest` passes.
**Commit:** `test: auth tests`

### B09 · Room settings router
**Attach:** contract/04_api.md (Room), `core/deps.py`, `schemas/room.py`, `services/audit_service.py`
**Creates:** `routers/room.py`
**Commit:** `feat: room settings`

### B10 · Users management
**Attach:** contract/04_api.md (Users, Profile shapes), contract/02_database.md, `core/deps.py`, `services/audit_service.py`, `services/notification_service.py` (if it exists; otherwise ask agent to create it per contract/03)
**Creates:** `services/notification_service.py`, `schemas/user.py`, `services/user_service.py`, `routers/users.py`
**Commit:** `feat: user management`

### B11 · Profile
**Attach:** contract/04_api.md (Profile, ProfileOut), `models/profile.py`, `core/deps.py`
**Creates:** `schemas/profile.py`, `routers/profile.py`
**Commit:** `feat: student profile`

### B12 · Eligibility engine + tests
**Attach:** contract/04_api.md (§Eligibility), contract/03_core_interfaces.md (eligibility)
**Task:** Pure function, no database. Tests use simple stand-in objects (e.g. `SimpleNamespace`).
**Creates:** `services/eligibility.py`, `tests/test_eligibility.py` covering: CGPA equal passes, CGPA below fails, empty branches passes, case-insensitive branch, backlogs equal passes and +1 fails, deadline exactly now passes, multiple reasons at once, placed with block off/on, higher package allowed, equal package blocked, unknown package blocked, withdrawn then re-apply, incomplete profile only gives PROFILE_INCOMPLETE, all criteria empty passes.
**Check:** `pytest tests/test_eligibility.py` all green.
**Commit:** `feat: eligibility engine with tests`

### B13 · Postings
**Attach:** contract/04_api.md (Postings, shapes), contract/02_database.md (job_postings), `services/eligibility.py`, `services/audit_service.py`, `services/notification_service.py`, `core/deps.py`
**Creates:** `schemas/posting.py`, `services/posting_service.py`, `routers/postings.py`
**Check:** create a posting as admin in `/docs`, list as student shows `eligible`.
**Commit:** `feat: job postings`

### B14 · Applications
**Attach:** contract/04_api.md (Applications), contract/02_database.md, `services/eligibility.py`, `services/audit_service.py`, `services/notification_service.py`, `core/deps.py`, `schemas/posting.py`
**Creates:** `schemas/application.py`, `services/application_service.py`, `routers/applications.py` (also contains `GET /postings/{id}/applications` and the status/notes/withdraw/history endpoints)
**Commit:** `feat: applications and tracking`

### B15 · Bookmarks, notifications
**Attach:** contract/04_api.md (Bookmarks, Notifications), contract/02_database.md, `core/deps.py`, `schemas/posting.py`
**Creates:** `schemas/notification.py`, `routers/bookmarks.py`, `routers/notifications.py`
**Commit:** `feat: bookmarks and notifications`

### B16 · Announcements, help chat
**Attach:** contract/04_api.md (Announcements, Help chat), contract/02_database.md, `core/deps.py`, `services/audit_service.py`, `services/notification_service.py`
**Creates:** `schemas/announcement.py`, `schemas/help.py`, `services/help_service.py`, `routers/announcements.py`, `routers/help.py`
**Check:** two admins; a question answered by one disappears from the other's open list; snooze hides only for the snoozer.
**Commit:** `feat: announcements and help chat`

### B17 · Stats, audit log, reminders and calendar
**Attach:** contract/04_api.md (Stats, Audit, Reminders and calendar), contract/02_database.md, `core/deps.py`
**Creates:** `schemas/stats.py`, `schemas/reminder.py`, `services/stats_service.py`, `routers/stats.py`, `routers/audit.py`, `routers/reminders.py`
**Commit:** `feat: stats, audit log, reminders, calendar`

### B18 · Wire everything + seed data
**Attach:** contract/01_conventions.md, contract/04_api.md (Demo seed data), current `app/main.py`, list of router files
**Creates:** `backend/app/main.py` (complete replacement including every router under `/api/v1`), `backend/scripts/seed.py`
**Check:** `python -m scripts.seed` (from `backend/`) then log in as `tpo` in `/docs`.
**Commit:** `feat: wire routers and add demo seed`

### B19 · Backend tests: permissions and flows
**Attach:** contract/04_api.md, contract/03_core_interfaces.md (test helpers), `tests/conftest.py`
**Creates:** `tests/test_postings.py`, `tests/test_applications.py`, `tests/test_permissions.py`
**Must cover:** student cannot create posting (403); admin from room A gets 404 for room B posting/user; apply ok, duplicate 409, ineligible 422 with reasons; selecting a student marks placed and, with the room policy on, blocks re-apply; removed user's old token rejected; student cannot read another student's application.
**Check:** `pytest` all green. **This is your safety net: do not skip.**
**Commit:** `test: permissions, postings, applications`

### B20 · Celery reminders and email (do after frontend works)
**Attach:** contract/01_conventions.md, contract/02_database.md (reminders, notifications, bookmarks), `core/config.py`, `core/db.py`, `services/notification_service.py`
**Creates:** `app/tasks/celery_app.py` (beat schedule every 15 min), `app/tasks/reminders.py` (scan: postings with deadline in next 24h → notify students who bookmarked or applied, using dedupe_key; due personal reminders → notify + mark sent), `app/tasks/emails.py` (SMTP send via smtplib to Mailpit, retries 3x), `app/services/email_service.py`
**Check:** `celery -A app.tasks.celery_app worker -B -l info`; seed a deadline soon; email appears at `localhost:8025`.
**Commit:** `feat: celery reminders and email`

### B21 · Redis cache for the job feed
**Attach:** contract/03_core_interfaces.md (cache), `core/config.py`, `services/posting_service.py`
**Creates:** `services/cache.py`, `services/posting_service.py` (complete replacement: cache the room's feed list for 60 s, delete on create/update/close/delete; per-student fields computed after reading the cache; log hit/miss)
**Commit:** `feat: redis feed cache`

---

# FRONTEND PACKETS
(Before F01 you create the Vite project yourself with the commands in 09_COMMANDS.md.)

**Routing rule for F05-F18:** each packet that creates pages must ALSO output a complete updated `frontend/src/App.tsx` that adds the new routes from contract/05_frontend_routes.md (keep all earlier routes). So always attach the current `src/App.tsx` to those packets. F19 then does a final cleanup.

### F01 · Config, tokens, router skeleton
**Attach:** contract/01_conventions.md, contract/05_frontend_routes.md, contract/06_design.md
**Creates:** `frontend/tailwind.config.js`, `frontend/postcss.config.js`, `frontend/index.html` (Google Fonts links, title Campfire), `frontend/src/index.css`, `frontend/src/main.tsx`, `frontend/src/App.tsx` (React Router with only a temporary "Campfire" home route for now)
**Check:** `npm run dev` shows a cream page with ink text.
**Commit:** `feat: tailwind tokens and app entry`

### F02 · API client, types, auth context
**Attach:** contract/01_conventions.md, contract/04_api.md, contract/05_frontend_routes.md
**Creates:** `src/api/client.ts` (fetch wrapper, token header, `{detail}` errors, 401 → clear token and go to `/`), `src/api/types.ts` (TypeScript types for EVERY shape in contract/04), `src/api/auth.ts` (functions + hooks: login, createRoom, joinAdmin, joinStudent, me), `src/context/AuthContext.tsx`, `src/lib/format.ts` (date and deadline helpers using date-fns), `src/lib/nav.ts` (getNavItems per contract/05)
**Commit:** `feat: api client, types, auth context`

### F03 · UI components A
**Attach:** contract/06_design.md
**Creates:** `src/components/ui/Button.tsx`, `Input.tsx`, `Textarea.tsx`, `Select.tsx`, `FormField.tsx`, `Chip.tsx`, `Badge.tsx`, `Card.tsx`
**Commit:** `feat: ui components (forms, cards)`

### F04 · UI components B
**Attach:** contract/06_design.md
**Creates:** `src/components/ui/Modal.tsx`, `ConfirmDialog.tsx`, `SlideOver.tsx`, `Toast.tsx` (provider + `useToast`), `Skeleton.tsx`, `EmptyState.tsx`, `Avatar.tsx`, `Tabs.tsx`
**Commit:** `feat: ui components (overlays, states)`

### F05 · Landing and login pages
**Attach:** contract/05_frontend_routes.md, contract/06_design.md, `src/api/auth.ts`, `src/context/AuthContext.tsx`, `ui/Button.tsx`, `ui/Input.tsx`, `ui/FormField.tsx`
**Creates:** `src/layouts/PublicLayout.tsx`, `src/pages/public/Landing.tsx` (three big buttons: Login as Admin, Login as Student, Create a community), `src/pages/public/Login.tsx`
**Commit:** `feat: landing and login`

### F06 · Create community and join pages
**Attach:** same as F05
**Creates:** `src/pages/public/CreateCommunity.tsx` (3 steps with short hints explaining room password vs admin access password), `JoinAdmin.tsx`, `JoinStudent.tsx`, `Pending.tsx`, `src/layouts/ProtectedRoute.tsx` (props `roles?`)
**Check:** from the browser create a room and log in as master.
**Commit:** `feat: onboarding pages and route guards`

### F07 · App shell
**Attach:** contract/05_frontend_routes.md, contract/06_design.md, `src/lib/nav.ts`, `src/context/AuthContext.tsx`, `ui/Avatar.tsx`, `ui/Badge.tsx`
**Creates:** `src/layouts/AppShell.tsx`, `LeftSidebar.tsx`, `RightSidebar.tsx` (slots for AnnouncementBox, NotificationList, HelpPanel imported from components/features; until those exist, the agent renders simple placeholder boxes in the same file and you replace them in F15/F16)
**Commit:** `feat: three-column app shell`

### F08 · Feed and job card
**Attach:** contract/04_api.md (Postings, PostingCard), contract/06_design.md, `src/api/client.ts`, `src/api/types.ts`, `ui/Card.tsx`, `ui/Chip.tsx`, `ui/Badge.tsx`, `ui/Skeleton.tsx`, `ui/EmptyState.tsx`, `lib/format.ts`
**Creates:** `src/api/postings.ts` (functions + hooks: usePostings, usePosting, useCreatePosting, useUpdatePosting, useClosePosting, useDeletePosting, useToggleBookmark, useBookmarks), `src/components/features/JobCard.tsx`, `src/pages/app/Feed.tsx` (search box, filters open/eligible/saved, pagination "Load more")
**Commit:** `feat: job feed`

### F09 · Job detail and apply
**Attach:** contract/04_api.md (Postings, Applications, Eligibility), `src/api/postings.ts`, `src/api/types.ts`, ui components used
**Creates:** `src/api/applications.ts` (hooks: useApply, useMyApplications, useApplicants, useUpdateApplicationStatus, useWithdraw, useUpdateNotes, useApplicationHistory), `src/pages/app/JobDetail.tsx` (full info, custom fields, eligibility reasons, Apply with ConfirmDialog, admin buttons Edit/Close/Delete, external link)
**Commit:** `feat: job detail and apply`

### F10 · Posting form (add and edit)
**Attach:** contract/05_frontend_routes.md (Posting form rules), contract/04_api.md (PostingIn), `src/api/postings.ts`, ui components
**Creates:** `src/components/features/CustomFieldsEditor.tsx`, `src/components/features/PostingForm.tsx` (React Hook Form + Zod), `src/pages/app/PostingFormPage.tsx`
**Commit:** `feat: posting form with custom fields`

### F11 · Saved and Applied
**Attach:** `src/api/postings.ts`, `src/api/applications.ts`, `src/components/features/JobCard.tsx`, ui components
**Creates:** `src/pages/app/Saved.tsx`, `src/pages/app/Applied.tsx` (status chip, history timeline, notes editor, withdraw)
**Commit:** `feat: saved and applied pages`

### F12 · Profile
**Attach:** contract/04_api.md (Profile), `src/api/client.ts`, `src/api/types.ts`, ui components
**Creates:** `src/api/profile.ts`, `src/components/features/ProfileForm.tsx`, `src/pages/app/Profile.tsx` (shows "complete your profile" banner when incomplete; admins see read-only account info)
**Commit:** `feat: profile page`

### F13 · Users and Admins pages
**Attach:** contract/04_api.md (Users), `src/api/client.ts`, `src/api/types.ts`, ui components (Tabs, Modal, ConfirmDialog)
**Creates:** `src/api/users.ts`, `src/pages/app/Users.tsx` (tabs: Students, Pending approvals; search; approve/reject; remove; mark placed; add student modal; profile view modal), `src/pages/app/Admins.tsx`
**Commit:** `feat: user management pages`

### F14 · Applications tracker
**Attach:** `src/api/applications.ts`, `src/api/postings.ts`, contract/04_api.md (ApplicantOut)
**Creates:** `src/components/features/ApplicantsTable.tsx`, `src/pages/app/Applications.tsx` (pick a posting, table of applicants, status dropdown per row, counts per status)
**Commit:** `feat: applications tracker`

### F15 · Announcements and notifications
**Attach:** contract/04_api.md (Announcements, Notifications), contract/06_design.md, `src/api/client.ts`, `src/api/types.ts`, `src/layouts/RightSidebar.tsx`
**Creates:** `src/api/announcements.ts`, `src/api/notifications.ts`, `src/components/features/AnnouncementBox.tsx`, `src/components/features/NotificationList.tsx`, `src/layouts/RightSidebar.tsx` (complete replacement using the real components)
**Commit:** `feat: announcements and notifications`

### F16 · Help chat panel
**Attach:** contract/04_api.md (Help chat), `src/api/client.ts`, `src/api/types.ts`, `ui/SlideOver.tsx`, `ui/Tabs.tsx`, `src/layouts/RightSidebar.tsx`
**Creates:** `src/api/help.ts`, `src/components/features/HelpPanel.tsx` (student: ask + my questions; admin: Open/Resolved tabs, Answer, "Silence for me"), `src/layouts/RightSidebar.tsx` (complete replacement wiring the chat icon)
**Commit:** `feat: help chat`

### F17 · Calendar and reminders
**Attach:** contract/04_api.md (Reminders and calendar), `src/api/client.ts`, `src/api/types.ts`, `lib/format.ts`
**Creates:** `src/api/calendar.ts`, `src/components/features/CalendarGrid.tsx` (month grid built by hand with date-fns, dots on days with events, click a day to list events), `src/pages/app/Calendar.tsx`, `src/pages/app/Reminders.tsx`
**Commit:** `feat: calendar and reminders`

### F18 · Stats, Room, Audit pages
**Attach:** contract/04_api.md (Stats, Room, Audit), `src/api/client.ts`, `src/api/types.ts`, ui components
**Creates:** `src/api/stats.ts`, `src/api/room.ts` (also audit hooks), `src/components/features/StatBars.tsx` (simple div-based bars), `src/pages/app/Stats.tsx`, `src/pages/app/Room.tsx`, `src/pages/app/Audit.tsx`
(Five files; if the reply is cut, continue.)
**Commit:** `feat: stats, room settings, audit log`

### F19 · Final routing + responsive pass
**Attach:** contract/05_frontend_routes.md, current `src/App.tsx`, `src/layouts/AppShell.tsx`, `LeftSidebar.tsx`, `RightSidebar.tsx`
**Creates:** `src/App.tsx` (complete, all routes with ProtectedRoute and role limits), `src/layouts/AppShell.tsx`, `LeftSidebar.tsx`, `RightSidebar.tsx` (complete replacements adding the mobile behaviour from contract/06_design.md)
**Commit:** `feat: complete routing and mobile layout`

---

# DEVOPS AND DOCS PACKETS

### I01 · Dockerfiles and full compose
**Attach:** contract/01_conventions.md, `docker-compose.yml`, `backend/requirements.txt`
**Creates:** `backend/Dockerfile`, `frontend/Dockerfile` (build with Node, serve with nginx), `frontend/nginx.conf`, `docker-compose.yml` (complete replacement: db, redis, mailpit, api, worker, beat, frontend; env from `.env`; healthcheck for db; api runs `alembic upgrade head` before starting)
**Check:** `docker compose up --build` from a clean state serves the app at `localhost:8080` (or the port the agent states).
**Commit:** `feat: docker setup for whole stack`

### I02 · GitHub Actions CI
**Creates:** `.github/workflows/ci.yml` (on push/PR: Postgres service, install, Ruff, pytest for backend; npm ci, build for frontend)
**Attach:** `backend/requirements.txt`, `backend/pytest.ini`, `frontend/package.json`
**Check:** green check on GitHub after pushing.
**Commit:** `ci: add github actions`

### I03 · Deploy configuration
**Attach:** `08_DEPLOY_GUIDE.md` (the option you chose), `backend/Dockerfile`, `backend/app/core/config.py`
**Creates:** the deploy config files that guide names (e.g. `render.yaml` or the like) plus `docs/DEPLOY.md` (exact steps you followed)
**Commit:** `chore: deployment config`

### D01 · README, architecture, resume pack
**Attach:** `10_RESUME_AND_README.md`, contract/02_database.md, contract/04_api.md, contract/01_conventions.md
**Creates:** `README.md` (what it does, screenshots placeholders, features, tech stack table, architecture diagram in Mermaid, ER diagram in Mermaid, endpoint summary, local setup, demo credentials, tests, deploy link), `docs/ARCHITECTURE.md`
**Commit:** `docs: readme and architecture`

---
# Packet count: 21 backend + 19 frontend + 4 devops/docs = 44 packets. Plan about 3 per day (see 03_SCHEDULE_15_DAYS.md).
