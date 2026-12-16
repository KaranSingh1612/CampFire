# 04_FILE_STRUCTURE_MAP.md — where every file lives and what it is for

Packet = the packet in `06_WORK_PACKETS.md` that creates the file. Use this when you wonder "where does this go?" or "what does this do?".

## Whole repo at a glance
```
campfire/
├─ AGENT_RULES.md          rules attached to every agent chat
├─ README.md               public front page (D01)
├─ docker-compose.yml      runs all services (B01 first, I01 final)
├─ .gitignore              files Git must ignore
├─ .github/workflows/ci.yml  runs tests on every push (I02)
├─ contract/               the "agreement" all agents follow (names, tables, endpoints)
├─ guide/                  these guide documents for YOU
├─ docs/                   project docs shown to others (architecture, deploy, screenshots)
├─ backend/                FastAPI server (Python)
└─ frontend/               React website (TypeScript)
```
Think of it like a restaurant: `frontend` is the dining room, `backend` is the kitchen, the database is the pantry, `contract` is the menu both sides agree on.

---
## contract/ and guide/ (documents, not code)
| File | Purpose |
|---|---|
| `contract/01_conventions.md` | Libraries allowed, naming, status codes, rules everyone follows |
| `contract/02_database.md` | Every table and column |
| `contract/03_core_interfaces.md` | Names and signatures of shared functions |
| `contract/04_api.md` | Every endpoint, request and response |
| `contract/05_frontend_routes.md` | Pages, routes, sidebar items per role |
| `contract/06_design.md` | Colours, fonts, layout |
| `guide/00_START_HERE.md` … `10_RESUME_AND_README.md` | Your guides (role, learning, schedule, packets, commands, deploy, resume) |

## backend/ — the server
| Path | Purpose | Packet |
|---|---|---|
| `requirements.txt` | List of Python packages | B01 |
| `.env.example` | Template for secrets/settings (copy to `.env`, never commit `.env`) | B01 |
| `pytest.ini` | Tells pytest where tests are | B08 |
| `Dockerfile` | Recipe to package the backend into a container | I01 |
| `alembic.ini`, `alembic/` | Database migration tool; `alembic/env.py` connects it to our models; `alembic/versions/` holds generated migration files | B05 |
| `scripts/seed.py` | Fills the database with demo data (room DEMO, 25 students, 8 jobs) | B18 |

### backend/app/ — the application
| Path | Purpose | Packet |
|---|---|---|
| `main.py` | Creates the FastAPI app, CORS, includes all routers, `/health` | B01, B18 |

**core/** (basics every part uses)
| File | Purpose | Packet |
|---|---|---|
| `config.py` | Reads settings from `.env` | B01 |
| `db.py` | Database connection and session | B01 |
| `security.py` | Password hashing and login tokens (JWT) | B06 |
| `deps.py` | "Who is logged in?" and role guards (student/admin/master) | B06 |

**models/** (one class per table; describes the database)
| File | Tables | Packet |
|---|---|---|
| `enums.py` | Fixed value lists (roles, statuses) | B02 |
| `room.py` | rooms | B02 |
| `user.py` | users | B02 |
| `profile.py` | student_profiles | B02 |
| `posting.py` | job_postings | B03 |
| `application.py` | applications, application_history | B03 |
| `bookmark.py` | bookmarks (saved jobs) | B03 |
| `notification.py` | notifications | B04 |
| `announcement.py` | announcements | B04 |
| `help.py` | help_questions, help_answers, help_snoozes | B04 |
| `reminder.py` | reminders | B04 |
| `audit.py` | audit_logs | B04 |
| `__init__.py` | Imports all models so migrations see them | B04 |

**schemas/** (the shape of data going in and out of the API; also validation)
| File | Purpose | Packet |
|---|---|---|
| `common.py` | Page (list with total) wrapper | B06 |
| `auth.py` | Login/register inputs and outputs | B07 |
| `room.py` | Room info and settings | B07 |
| `user.py` | User list items and updates | B10 |
| `profile.py` | Profile input/output | B11 |
| `posting.py` | Job posting input/output, cards | B13 |
| `application.py` | Application and applicant shapes | B14 |
| `notification.py` | Notification shapes | B15 |
| `announcement.py` | Announcement shapes | B16 |
| `help.py` | Help question/answer shapes | B16 |
| `stats.py` | Stats shapes | B17 |
| `reminder.py` | Reminder and calendar shapes | B17 |

**routers/** (the URLs; thin, call services)
| File | URLs | Packet |
|---|---|---|
| `auth.py` | /auth/* | B07 |
| `room.py` | /room, /room/passwords | B09 |
| `users.py` | /users/* | B10 |
| `profile.py` | /profile | B11 |
| `postings.py` | /postings/* | B13 |
| `applications.py` | apply, status, notes, withdraw, applicants | B14 |
| `bookmarks.py` | /bookmarks, bookmark toggle | B15 |
| `notifications.py` | /notifications/* | B15 |
| `announcements.py` | /announcements/* | B16 |
| `help.py` | /help/* | B16 |
| `stats.py` | /stats/* | B17 |
| `audit.py` | /audit-logs | B17 |
| `reminders.py` | /reminders, /calendar | B17 |

**services/** (the real logic)
| File | Purpose | Packet |
|---|---|---|
| `audit_service.py` | Writes audit log rows | B07 |
| `auth_service.py` | Create room, register, login logic | B07 |
| `notification_service.py` | Creates notifications | B10 |
| `user_service.py` | Approve/remove/placed logic | B10 |
| `eligibility.py` | The eligibility rules (pure, no database) | B12 |
| `posting_service.py` | Feed, create, update postings (cache added later) | B13, B21 |
| `application_service.py` | Apply, status change, placed flag | B14 |
| `help_service.py` | Help inbox, answer, snooze logic | B16 |
| `stats_service.py` | Stats numbers | B17 |
| `cache.py` | Redis cache helpers | B21 |
| `email_service.py` | Sends emails | B20 |

**tasks/** (background jobs)
| File | Purpose | Packet |
|---|---|---|
| `celery_app.py` | Background worker setup and schedule | B20 |
| `reminders.py` | Finds upcoming deadlines/reminders, creates notifications | B20 |
| `emails.py` | Sends emails with retries | B20 |

**tests/**
| File | Purpose | Packet |
|---|---|---|
| `conftest.py` | Test database and helper functions | B08 |
| `test_auth.py` | Login and registration tests | B08 |
| `test_eligibility.py` | Eligibility rule tests | B12 |
| `test_postings.py` | Posting tests | B19 |
| `test_applications.py` | Application tests | B19 |
| `test_permissions.py` | Role and cross-college safety tests | B19 |

Every folder inside `app/`, plus `tests/` and `scripts/`, also has an empty `__init__.py` (created by the command in 09_COMMANDS.md).

## frontend/ — the website
| Path | Purpose | Packet |
|---|---|---|
| `package.json` | List of JS packages (created by Vite/npm) | you |
| `tailwind.config.js`, `postcss.config.js` | Styling setup and the Campfire colours | F01 |
| `index.html` | The single HTML page; loads fonts | F01 |
| `Dockerfile`, `nginx.conf` | Package and serve the built site | I01 |

**frontend/src/**
| Path | Purpose | Packet |
|---|---|---|
| `main.tsx` | Starts React | F01 |
| `App.tsx` | All the routes (which URL shows which page) | F01, updated through F18, F19 |
| `index.css` | Tailwind and base styles | F01 |

**api/** (all talking to the backend; one file per area; each has functions + hooks)
| File | Purpose | Packet |
|---|---|---|
| `client.ts` | Sends requests with the login token, handles errors | F02 |
| `types.ts` | TypeScript types for all API data | F02 |
| `auth.ts` | Login/register calls | F02 |
| `postings.ts` | Jobs and bookmarks | F08 |
| `applications.ts` | Apply, track, applicants | F09 |
| `profile.ts` | Profile | F12 |
| `users.ts` | User management | F13 |
| `announcements.ts`, `notifications.ts` | Right sidebar data | F15 |
| `help.ts` | Help chat | F16 |
| `calendar.ts` | Calendar and reminders | F17 |
| `stats.ts`, `room.ts` | Stats, room settings, audit | F18 |

**context/, lib/, layouts/**
| File | Purpose | Packet |
|---|---|---|
| `context/AuthContext.tsx` | Remembers who is logged in | F02 |
| `lib/format.ts` | Date and "closes in 2 days" helpers | F02 |
| `lib/nav.ts` | Which sidebar items each role sees | F02 |
| `layouts/PublicLayout.tsx` | Frame for login/create pages | F05 |
| `layouts/ProtectedRoute.tsx` | Blocks pages if not logged in or wrong role | F06 |
| `layouts/AppShell.tsx` | The 3-column frame | F07 |
| `layouts/LeftSidebar.tsx` | Profile, bars, cubes | F07 |
| `layouts/RightSidebar.tsx` | Chat icon, announcements, notifications, add button | F07, F15, F16, F19 |

**components/ui/** (small reusable pieces): `Button`, `Input`, `Textarea`, `Select`, `FormField`, `Chip`, `Badge`, `Card` (F03); `Modal`, `ConfirmDialog`, `SlideOver`, `Toast`, `Skeleton`, `EmptyState`, `Avatar`, `Tabs` (F04).

**components/features/** (Campfire-specific pieces)
| File | Purpose | Packet |
|---|---|---|
| `JobCard.tsx` | One job in the stack | F08 |
| `CustomFieldsEditor.tsx` | Add/remove extra fields on a posting | F10 |
| `PostingForm.tsx` | The job posting form | F10 |
| `ProfileForm.tsx` | Student profile form | F12 |
| `ApplicantsTable.tsx` | Applicants of one job | F14 |
| `AnnouncementBox.tsx` | WhatsApp-style announcements | F15 |
| `NotificationList.tsx` | Notifications box | F15 |
| `HelpPanel.tsx` | Help chat slide-over | F16 |
| `CalendarGrid.tsx` | Month calendar | F17 |
| `StatBars.tsx` | Simple bar charts | F18 |

**pages/** (one file per screen)
| Folder | Files | Packets |
|---|---|---|
| `pages/public/` | `Landing`, `Login` (F05); `CreateCommunity`, `JoinAdmin`, `JoinStudent`, `Pending` (F06) | F05-F06 |
| `pages/app/` | `Feed` (F08), `JobDetail` (F09), `PostingFormPage` (F10), `Saved`, `Applied` (F11), `Profile` (F12), `Users`, `Admins` (F13), `Applications` (F14), `Calendar`, `Reminders` (F17), `Stats`, `Room`, `Audit` (F18) | F08-F18 |

## docs/
`docs/ARCHITECTURE.md` (D01), `docs/DEPLOY.md` (I03), `docs/screenshots/` (you add images on Day 15).

## Where the data lives while running
Browser holds the login token (localStorage). Backend holds logic. PostgreSQL (in Docker) holds all data. Redis (Docker) holds the temporary feed cache and the job queue. Mailpit (Docker) catches test emails at `http://localhost:8025`.
