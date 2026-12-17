# 02_LEARNING_GUIDE.md — what you need to learn (and how deep)

You are not learning to write the code. You are learning enough to **read it, run it, debug it with an agent, and explain it**. Each topic has a time box, what to learn, and an **"explain it" test**: if you can answer it in your own words, move on. Use official docs and free tutorials; prefer the "tutorial / getting started" pages and stop at the time box.

## How to learn quickly
1. Read or watch the basics first (time box).
2. Open the generated file for that topic and find the concept in it.
3. Ask an agent: "Explain this file line by line for a beginner" (short, paste only that file).
4. Answer the "explain it" questions without looking.

---
## Topics by day (matches the schedule)

### Day 1 · How a web app fits together (90 min)
Learn: client vs server; what an API is; HTTP methods (GET/POST/PUT/PATCH/DELETE); JSON; status codes 200, 201, 204, 400, 401, 403, 404, 409, 422; what REST means.
Explain it: What happens when you click "Apply"? Which method and status code come back if you apply twice? Why 401 vs 403?

### Day 1 · Git basics (45 min)
Learn: init/clone, add, commit, branch, push, `.gitignore`, reading `git log`.
Explain it: What is a commit? Why never commit `.env`? How do you undo changes since the last commit?

### Day 1-2 · Python and FastAPI basics (2 h total)
Learn: what a function, class, dict/list and type hint is (just enough to read); FastAPI official tutorial: first steps, path/query parameters, request body, response model, dependencies.
Explain it: What does `Depends(get_db)` do? What is `response_model` for? Where do you see all endpoints? (`/docs`).

### Day 2 · Databases and SQL (2 h)
Learn: tables, rows, primary/foreign keys, one-to-many, many-to-many; SELECT, WHERE, JOIN, ORDER BY, GROUP BY; indexes and unique constraints. Practice in pgAdmin on the seeded data.
Explain it: Why does `applications` have unique(posting_id, student_id)? Write a query listing students with CGPA >= 7. What is a foreign key?

### Day 2-3 · SQLAlchemy and migrations (1 h)
Learn: ORM idea (a class = a table); a "session"; what a migration is and why we don't edit tables by hand; `alembic revision --autogenerate` and `upgrade`.
Explain it: What is the difference between a model and a table? What does `alembic upgrade head` do?

### Day 3 · Authentication (90 min)
Learn: password hashing vs encryption; why bcrypt; what a JWT contains (user id, room id, role, expiry) and how it is verified; Bearer header; roles and permissions.
Explain it: Why store a hash, not the password? What stops a student calling an admin endpoint? Why do we reload the user from the database on each request?

### Day 3-4 · Pydantic and validation (45 min)
Learn: schemas, required vs optional, validation errors (422), separate input and output schemas.
Explain it: How does the API refuse a CGPA of 12? How do we avoid leaking the password hash?

### Day 4 · Multi-tenancy (30 min)
Learn: what "multi-tenant" means; shared tables with a `room_id` column; why we return 404 for other rooms' data.
Explain it: How does the app stop College A seeing College B's jobs? Where is that checked?

### Day 4-5 · Testing with pytest (60 min)
Learn: what a test is, fixtures, test client, arrange/act/assert; reading a failure message.
Explain it: Name three things the permission tests protect. Why test the eligibility rules separately from the API?

### Day 5 · The eligibility engine (30 min)
Learn: read `services/eligibility.py` and its tests; the idea of a pure function.
Explain it: Walk through why a student with CGPA 7.0 is eligible for a 7.0 cutoff. What does "collect all reasons" mean?

### Day 7 · React and TypeScript basics (3 h across Day 7-8)
Learn (react.dev "Learn" first sections): components, props, state (`useState`), effects (just the idea), lists and keys, conditional rendering, forms; TypeScript basics: types, interfaces, optional fields.
Explain it: What is a component? What is state? Why does a page re-render when state changes?

### Day 7 · Tailwind CSS (45 min)
Learn: utility classes, spacing/colour/flex/grid basics, responsive prefixes (`lg:`), theme tokens.
Explain it: Where are the cream/ink/burnt colours defined? How does the layout change on mobile?

### Day 8-9 · Data fetching with TanStack Query and routing (90 min)
Learn: query vs mutation, caching, invalidation, polling (`refetchInterval`); React Router basics (routes, links, protected routes).
Explain it: How does the bell count update every 30 seconds? What happens after "Apply" succeeds? How are admin-only pages protected, and is that enough?

### Day 9-10 · Forms (30 min)
Learn: controlled forms, React Hook Form and Zod validation idea.
Explain it: Where is "company name is required" enforced, in the browser and on the server?

### Day 11 · Product thinking (30 min)
Learn: walk every feature as each of the 3 roles; list bugs you find.
Explain it: Why do students not see the Add button? Is hiding enough? (No: the backend enforces it.)

### Day 13 · Docker and Compose (2 h)
Learn: image vs container, Dockerfile, volumes, ports, environment variables; Compose services and how they find each other by name; `docker compose up/down/logs`.
Explain it: What services does Campfire run and why? What is in the Dockerfile? What is a volume?

### Day 13 · Redis and Celery (90 min)
Learn: Redis as a fast key-value store; cache with expiry; Celery = run jobs in the background; beat = a scheduler; why emails should not block API requests.
Explain it: What is cached and for how long? How is a reminder sent without the user waiting? What stops duplicate reminders (dedupe key)?

### Day 14 · CI/CD and deployment (90 min)
Learn: what CI is (tests run on every push); GitHub Actions file anatomy; environment variables and secrets in hosting; what HTTPS does; why free hosts "sleep".
Explain it: What happens on `git push`? Where do secrets live? Why can the first request after idle be slow?

### Day 15 · Architecture and system design (60 min)
Learn: draw your system (browser → API → database/cache/worker); why each piece exists; what you'd change at 10x scale (load balancer, read replicas, rate limits).
Explain it: Draw Campfire on paper in 2 minutes and explain every arrow.

---
## 15 interview questions you must be able to answer
1. What does Campfire do and who uses it?
2. Why FastAPI? Why PostgreSQL?
3. How does login work end to end?
4. How do you keep one college's data private?
5. Explain roles and how they're enforced.
6. How does eligibility checking work? Give an edge case.
7. What happens when a TPO changes an application to "selected"?
8. How does the help chat's "answer removes it for everyone, snooze only for me" work?
9. Why Redis? What is cached and invalidated when?
10. How do reminders get sent?
11. What tests do you have and what do they protect?
12. How is the app deployed and how do secrets stay safe?
13. What would break first with 10,000 students, and how would you fix it?
14. What security mistakes did you avoid (plaintext passwords, SQL injection, leaking hashes, trusting the client)?
15. How did you build this with AI agents? (Answer: contract-first specs, small verifiable work packets, tests as the safety net, I reviewed and tested everything.)

## Free resources to look up (search these names)
FastAPI official tutorial · SQLAlchemy 2.0 "Unified Tutorial" (skim) · PostgreSQL tutorial / pgAdmin practice · react.dev Learn · TanStack Query overview · Tailwind docs "Utility-first" · Docker "Get started" · GitHub Actions "Quickstart" · Alembic tutorial (skim).
