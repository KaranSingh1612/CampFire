# 08_DEPLOY_GUIDE.md — going live for free (checked December 2026)

Free-tier rules change often. **Re-check each service's current free limits on Day 14 before signing up.** Never put a card on a service unless you set a spending alert.

## What I found
- **AWS:** new accounts (opened after 15 Jul 2025) get $100 credits plus up to $100 more for activities, on a "Free plan" that ends after 6 months or when credits run out; the old "12 months free" no longer exists. Only for brand-new AWS customers. At the end of the Free plan the account is closed (there is a short recovery window). So AWS works for learning, but your live link could vanish in 6 months.
- **Render, Neon, Supabase, others:** free tiers exist for web services, static sites and Postgres. Free web services typically **sleep when idle**, so the first request can be slow. Some free databases expire; Neon and Supabase were described as having free Postgres without expiry. Verify.

## Recommended: Option A — Render + Neon (free, lasts longer, easiest)
| Part | Where | Notes |
|---|---|---|
| Database | Neon (free Postgres) | Copy its connection string; convert to `postgresql+psycopg://...` form for our app |
| Backend | Render "Web Service" from the repo using `backend/Dockerfile` | Set env vars: `DATABASE_URL`, `JWT_SECRET` (long random text), `CORS_ORIGINS` (your frontend URL), `REDIS_URL` (leave empty/unset; the cache silently turns off) |
| Frontend | Render "Static Site" | Build `npm ci && npm run build`, publish `dist`, env `VITE_API_URL=https://<your-backend>/api/v1`, add a rewrite `/*` → `/index.html` |
| HTTPS | automatic | Both get https URLs |
| Celery/Redis | not deployed | Free tiers don't suit a worker. Show reminders in the README via screenshots/video from local Docker |
Steps: push to GitHub → create Neon DB → create Render backend (it runs `alembic upgrade head` on start via the Dockerfile CMD) → open `/health` → run the seed once (Render shell, or run `python -m scripts.seed` locally against the Neon URL) → create the static site → set CORS → test login.
Because free services sleep, put in the README: "First load may take ~30-60 seconds."

## Option B — AWS (only if you have a brand-new AWS account)
Good for the "AWS" line on your resume and for learning EC2/Docker/Nginx.
1. Create account, choose the Free plan, **create a budget alert first**, use an IAM user (not root) for daily work.
2. Launch one small EC2 instance (Ubuntu), open ports 22, 80, 443 in its security group.
3. Install Docker, clone the repo, copy your `.env` (secrets), run `docker compose up -d --build`.
4. Nginx (already in `frontend/nginx.conf`) serves the site on port 80.
5. HTTPS: needs a domain name. Use a free subdomain service (e.g. DuckDNS) then Let's Encrypt via certbot. Optional; HTTP-only is acceptable for a demo.
6. **Stop or terminate the instance** when not demoing. Credits expire; note the date.
Risk: the link may die when the free plan ends. Keep screenshots and a demo video in the README regardless.

## Option C — Local only (fallback)
`docker compose up --build` on your own machine, plus a 3-minute screen-recorded demo and screenshots in the README. Fully acceptable for resumes when hosting is a problem.

## Secrets checklist
`JWT_SECRET` long and random; `.env` never in Git; demo passwords only on seeded demo data; set CORS to the real frontend URL only.

## After deploying
Open the live link in a private window; create a room; log in as each role; apply to a job; check there are no console errors. Put the link at the top of the README.
