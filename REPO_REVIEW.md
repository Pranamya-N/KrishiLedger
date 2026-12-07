# REPO_REVIEW.md — KrishiLedger as of today

Reviewed: every tracked file in the repo (it is a fresh scaffold: generated Django project + generated Vite/React template). Nothing here is a disaster; these are the things to fix before building features. Step 0 of the build order = items 1 to 5.

## Fix first (priority order)

1. **`backend/requirements.txt` is a full `pip freeze` from a global environment.**
   It contains JupyterLab, notebook, ipykernel, matplotlib-inline, PyOpenGL, and Windows-only packages (`pywin32`, `pywinpty`, `colorama`). On macOS/Linux, `pip install -r requirements.txt` will likely fail, and it bloats the project. It also does not list what the project actually needs (DRF, CORS).
   → Replace with the minimal list in `PROJECT_STRUCTURE.md`. Always create requirements from a clean venv.

2. **`SECRET_KEY` is hardcoded and committed; `DEBUG = True` is hardcoded** (`backend/config/settings.py`, lines 23 and 26).
   It's the generated `django-insecure-...` development key, so the real-world risk today is low, but the repo is public. Never reuse that key anywhere real.
   → Load `SECRET_KEY`, `DEBUG`, `ALLOWED_HOSTS` from `backend/.env` with `python-dotenv` (already in requirements), add `backend/.env.example`, generate a new key.

3. **`api` app is not wired in.**
   `api` is missing from `INSTALLED_APPS`, and `config/urls.py` only has `admin/`. DRF and django-cors-headers are not installed.
   → Install both, add `rest_framework`, `corsheaders`, `api` to `INSTALLED_APPS`, add `corsheaders.middleware.CorsMiddleware` near the top of `MIDDLEWARE`, set `CORS_ALLOWED_ORIGINS`, add `path('api/', include('api.urls'))`.

4. **`SETUP.md` is out of date.**
   It says "KrishiLadger" (the repo is KrishiLedger), tells people to install only Django, and says no env vars are needed. → Update after items 1 to 3.

5. **`.gitignore` gaps.**
   Missing `.env.*` variants (e.g. `.env.local`), `backend/media/`, `.DS_Store`, `.vscode/`, `.idea/`, `*.pem`. (`.env`, `*.sqlite3`, `venv/`, `node_modules/` and `dist/` are already covered, good.)

## Fix soon

6. **Frontend is still the default Vite demo.** No router, no API layer, no `.env` usage. Replace `App.jsx`, delete unused demo assets (`hero.png`, `react.svg`, `vite.svg`, `App.css` demo styles) when you do.
7. **No frontend test script** and `backend/api/tests.py` is empty. Add tests as each endpoint is built.
8. **`MAILERS` block at the bottom of `settings.py`.** Classic Django uses `EMAIL_BACKEND` for email. This may be a new Django 6.1 setting, but I couldn't confirm it; check the Django 6.1 release notes before relying on it.
9. **No `README.md`.** Add a short one for your teacher (what the app is, how to run it, screenshots later).

10. **Database is still SQLite in code, but the plan is PostgreSQL.** `DATABASES` in `settings.py` and the "Database" section of `SETUP.md` still say SQLite. `psycopg` is already in requirements, so the driver is covered. Switch settings to PostgreSQL with `DB_*` values from `.env`, and update `SETUP.md`.

## Things already done well
- Django security middleware, CSRF and clickjacking protection are all still enabled.
- Password validators are on.
- `.env` and SQLite files are gitignored.
- `package-lock.json` is committed.
- Clear `backend/` and `frontend/` separation.

## Decisions made (now recorded in AGENTS.md)
- App: farm management first, then planting advisor, then market info
- Auth: JWT (simplejwt); each farmer sees only their own data
- Database: PostgreSQL
- Team: solo first, teammates join later via GitHub