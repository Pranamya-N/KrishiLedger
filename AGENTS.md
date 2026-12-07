# AGENTS.md — Instructions for the AI Agent (KrishiLedger)

> Keep this file in the ROOT of the repo. For Claude Code, also copy it to `CLAUDE.md`.
> Read this file first every session. Then read `SECURITY.md`, `PROJECT_STRUCTURE.md` and `REPO_REVIEW.md`.

## 1. Project Overview
- **Name:** KrishiLedger (semester project)
- **What it does:** A farm management system for farmers that will grow into an advisory platform: it will also tell farmers when to plant which crops and show market information.
- **Approach:** Built in phases (section 8). Phase 1 is a plain, solid farm management system. Smarter features are added later, one at a time, so no single task is big or complex.
- **Team context:** This is a group semester project. I am building the first version on my own to learn how to work with AI agents; teammates may join later. Keep code clean and documented so others can pick it up.
- **Frontend:** React 19 + Vite 8 (JavaScript, folder `frontend/`)
- **Backend:** Django 6.1.4 (folder `backend/`). Django REST Framework is NOT installed yet; add it when building the first endpoint.
- **Database:** PostgreSQL (decided). Driver: `psycopg` v3 (`psycopg[binary]`). `settings.py` still points at SQLite until Phase 0 is done. DB credentials live only in `backend/.env`.
- **Auth:** JWT via `djangorestframework-simplejwt` (decided; not built yet). The agent must propose how the frontend stores tokens and get my approval before implementing it.
- **Data privacy rule (decided):** every farmer sees and edits ONLY their own data. Every query on user data is filtered by the logged-in user, and every endpoint that returns user data has a test proving user A cannot read or change user B's records.
- **Python:** >= 3.10, **Node:** >= 18

## 2. How to Run (for anyone who pulls the repo, teammates included)

Prerequisites: Python >= 3.10, Node.js >= 18, git. Install dependencies from the repo files below; do not install packages ad hoc.

### Database (PostgreSQL), one-time setup per machine
Install PostgreSQL locally (or use the optional `docker-compose.yml` once it exists), then create a database and a dedicated user (not the `postgres` superuser):
```sql
CREATE DATABASE krishiledger;
CREATE USER krishiledger_user WITH PASSWORD 'choose-a-password';
GRANT ALL PRIVILEGES ON DATABASE krishiledger TO krishiledger_user;
-- PostgreSQL 15+: also run this while connected to the krishiledger database:
GRANT ALL ON SCHEMA public TO krishiledger_user;
```
Put the same values in `backend/.env` (`DB_NAME`, `DB_USER`, `DB_PASSWORD`, `DB_HOST`, `DB_PORT`). Each teammate uses their own local database and their own password; never commit these.

### Backend
```bash
cd backend
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env            # create this file first, see PROJECT_STRUCTURE.md
python manage.py migrate
python manage.py runserver      # http://127.0.0.1:8000
```

### Frontend
```bash
cd frontend
npm install
npm run dev                     # http://localhost:5173
npm run lint
npm run build
```

### Tests
```bash
cd backend && python manage.py test     # backend/api/tests.py is empty so far
# Frontend has NO test script yet. Do not claim "npm run test" works.
```

## 3. Current State of the Repo (verify before relying on it)
- `backend/api/` is an empty app (models, views and tests are the generated stubs).
- `api` is NOT in `INSTALLED_APPS`, and `config/urls.py` only has `admin/`.
- `frontend/src/App.jsx` is still the default Vite demo page.
- No router, no axios or API layer, no `.env` handling on the frontend.
- `settings.py` still has a hardcoded `SECRET_KEY` and `DEBUG = True` (see `REPO_REVIEW.md`).
- `settings.py` `DATABASES` still uses SQLite; it must be switched to PostgreSQL with values read from `.env`.

## 4. Rules the Agent MUST Follow (DO)
1. **Read before writing.** Open the existing files and follow their style.
2. **Small steps.** One feature at a time; summarize each change.
3. **Ask when unsure.** Never guess requirements, field names or business rules.
4. **Match the existing layout.** New Django apps go next to `api/` inside `backend/`. New React files go in the folders listed in `PROJECT_STRUCTURE.md`. Do not move or rename existing folders without asking.
5. **Every new endpoint needs** a serializer, view, URL, explicit permission classes, and a test.
6. **Frontend API calls** live only in `frontend/src/api/`. Components never call `fetch`/axios directly.
7. **Validate input** in serializers (backend) and in forms (frontend).
8. **Secrets and environment-specific values** go in `.env` (read with `python-dotenv`, already in requirements; or `import.meta.env.VITE_*` on the frontend, which is public).
9. **Comment non-obvious logic.** I must be able to explain every line in my viva.
10. **Update docs** when adding endpoints, env variables or packages (`docs/API.md`, `.env.example`, `SETUP.md`).
11. **After model changes** run `python manage.py makemigrations`, then tell me.
12. **Run lint/tests** after changes and report real results, including failures.

## 5. Things the Agent Must NOT Do (DON'T)
1. Do NOT commit, print or hardcode secrets, tokens or passwords.
2. Do NOT edit/delete `.env`, `db.sqlite3`, existing migrations, `venv/` or `node_modules/`.
3. Do NOT run destructive commands (`rm -rf`, `git reset --hard`, `git push --force`, database drops) without my explicit approval.
4. Do NOT set `ALLOWED_HOSTS = ['*']` or `CORS_ALLOW_ALL_ORIGINS = True`. Do NOT ship with `DEBUG = True`.
5. Do NOT disable CSRF, authentication or permission checks "to make it work".
6. Do NOT build SQL with string formatting. Use the ORM.
7. Do NOT use `dangerouslySetInnerHTML` or `eval()`.
8. Do NOT store tokens in `localStorage` without my approval.
9. Do NOT install packages without telling me which one and why. Do NOT run `pip freeze > requirements.txt` from a global environment (that is how the Jupyter and Windows-only packages got into this repo).
10. Do NOT do big refactors unprompted.
11. Do NOT invent libraries, functions or endpoints. If unsure, say so.
12. Do NOT leave `print()`/`console.log()` debugging or commented-out code in final code.
13. Do NOT touch the generated Vite demo assets or `App.css` styling unless the task is replacing the demo page.

## 6. Conventions
- **Python:** PEP 8, snake_case, docstrings on views and services.
- **Django:** thin views, validation in serializers, one app per feature area.
- **API:** REST, plural nouns, prefix `/api/` (e.g. `/api/transactions/`), correct status codes.
- **React:** functional components + hooks, PascalCase component files, camelCase variables.
- **Git:** small commits: `feat: ...`, `fix: ...`, `docs: ...`.

## 7. Workflow for Every Task
1. Restate the task in 1-2 lines.
2. List files you will create or change.
3. Make the change.
4. Run lint/tests.
5. Summarize: what changed, how I can test it, what I should review.
6. Add the **Security check** block from `SECURITY.md` if the task touched auth, input, files, settings or the database.

## 8. Build Phases (proposal: confirm or edit the Phase 1 details)

**Rule: work on ONE phase at a time. Do not add features from a later phase while building the current one. Each phase ends with working code, tests, updated docs and a clean commit.**

### Phase 0: Repo basics
- [ ] Fix items 1 to 5 in `REPO_REVIEW.md` (requirements.txt, SECRET_KEY to .env, .gitignore, SETUP.md)
- [ ] Install DRF + django-cors-headers, register `rest_framework`, `corsheaders` and `api`, add `/api/` routes
- [ ] Switch `DATABASES` to `django.db.backends.postgresql` reading `DB_*` from `.env`; run `migrate` against the new database (the agent must NOT drop or reset any existing database without my approval)

### Phase 1: Farm management core (no "smart" features yet)
- [ ] Auth: register / login / logout, each user sees only their own farm data
- [ ] Farms and fields/plots (name, size, location)
- [ ] Crops and planting records per field (crop, planting date, expected harvest, status)
- [ ] Farm activity log (watering, fertilizing, spraying, harvesting)
- [ ] Income and expense ledger (amounts as `DecimalField`) with simple totals per season
- [ ] Optional: inventory (seeds, fertilizer, tools)
- [ ] Frontend: login, dashboard, and list/create/edit pages for the items above
- [ ] Tests, `check --deploy`, `pip audit`, `npm audit`

### Phase 2: Planting advisor
- [ ] Crop knowledge data (suitable seasons, duration, basic requirements for the crops you choose)
- [ ] Start rule-based: "what can I plant this month in my region". No machine learning unless the data justifies it.
- [ ] Suggestions shown on the dashboard

### Phase 3: Market information
- [ ] Decide the data source first (manual admin-entered prices, a public price dataset, or an API). The agent must ask me before choosing one.
- [ ] Show crop prices and trends; link them to the farmer's crops

### Phase 4: Polish and demo
- [ ] Documentation, screenshots, demo data, presentation prep

## 9. Design Rules to Keep Phases Independent
- One Django app per feature area (e.g. `farms`, `ledger`, later `advisor`, `market`), placed next to `api/`. Later phases should plug in without rewriting earlier ones.
- Later phases may read earlier models but earlier apps must not depend on later ones.
- Keep business logic in service functions, not in views, so features stay testable and small.

## 10. Git Workflow (group project)
- Work on a feature branch per task (e.g. `feat/farm-model`), not directly on `main`.
- The agent never force-pushes and never pushes to `main` without my approval.
- One logical change per commit, with a clear message.

Known issues: see `REPO_REVIEW.md`.