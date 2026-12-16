# 00_START_HERE.md — Campfire 15-Day Sprint Pack

This pack **replaces** the earlier phase-by-phase documents. Ignore the older pack (`campfire-docs`) except as background; do not mix its files with these.

## The idea in 5 lines
1. The whole app is described precisely in the **contract** (tables, endpoints, names, design), so any AI agent in any chat produces files that fit together.
2. The app is cut into **44 small work packets**, each producing 1 to 5 files; each fits one free-model reply.
3. **You** do not code: you feed packets to free AI chats, save the files, run the checks, commit, and learn.
4. A **15-day schedule** puts about 3 packets plus a learning block on each day.
5. Tests, Docker, CI, deployment and a README make it resume-ready.

## Read in this order
| # | File | When |
|---|---|---|
| 1 | `01_YOUR_ROLE.md` | Now (10 min) |
| 2 | `03_SCHEDULE_15_DAYS.md` | Now (10 min) |
| 3 | `09_COMMANDS.md` section A to E | Before Day 1 |
| 4 | `06_WORK_PACKETS.md` + `07_PROMPT_CHEATSHEET.md` | Day 1 onwards, every day |
| 5 | `02_LEARNING_GUIDE.md` | The day's topics each morning |
| 6 | `04_FILE_STRUCTURE_MAP.md` | Whenever you wonder where a file goes or what it does |
| 7 | `05_PROGRESS_LOG.md` | Tick daily |
| 8 | `08_DEPLOY_GUIDE.md` | Day 14 |
| 9 | `10_RESUME_AND_README.md` | Day 15 |
Agent-facing files (attach to chats): `AGENT_RULES.md` and the files in `contract/`.

## What is in the app (scope for 15 days)
**In:** rooms, three roles, join keys and personal passwords, approval mode, student profiles, job postings with required/optional/custom fields, eligibility engine, placed-student policy, apply and track, saved jobs, announcements, notifications, help chat with per-admin snooze, calendar and reminders, placement stats, audit log, demo seed data, tests, Docker Compose, CI, deployment, README. Celery reminders and Redis cache come on Day 13.
**Left out to make 15 days possible:** AI features, CSV bulk import, resume file upload (students paste a resume link instead), login rate limiting, `.ics` calendar export, real-time chat. All are in the README roadmap.

## Honest expectations and risks
- **15 days is tight.** It works only if you follow packets in order, keep each one small, and use the cut list when behind.
- **Free models make mistakes.** Expect to use the FIX prompt on roughly a third of packets. Tests (B08, B12, B19) are what keep the project trustworthy; never skip them.
- **Names must match between chats.** That is what the contract is for. If a model invents names, restart the chat with the contract attached.
- **Python 3.14** may not work with some packages; use 3.13 or 3.12 for the venv if you see install errors.
- **Free hosting changes and sleeps.** The deploy guide has three options, and a recorded demo is a safe fallback.
- **Understanding matters.** Interviewers will ask how it works; the learning guide has the questions to prepare.

## Repo layout for these documents
```
campfire/
├─ AGENT_RULES.md
├─ contract/   (01 to 06)
└─ guide/      (00 to 10 numbered guides)
```

## Your first hour
1. Read `01_YOUR_ROLE.md` and `03_SCHEDULE_15_DAYS.md`.
2. Do `09_COMMANDS.md` sections A, B, C.
3. Start Day 1: the learning block, then packet B01.
