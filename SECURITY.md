# SECURITY.md — Security Checklist for the AI Agent (KrishiLedger)

The agent checks this list whenever it touches authentication, user input, file uploads, settings or the database, and reports what it checked.

## Status of This Repo Right Now
| Item | Status |
|---|---|
| `SECRET_KEY` out of source code | ❌ hardcoded in `backend/config/settings.py` (public repo) |
| `DEBUG` controlled by env | ❌ hardcoded `True` |
| `ALLOWED_HOSTS` | ❌ empty (fine locally, must be set for deployment) |
| Database | ⏳ code still points at SQLite; switching to PostgreSQL with credentials from `.env` |
| `.env` gitignored | ✅ |
| `*.sqlite3` gitignored | ✅ |
| Password validators | ✅ default four enabled |
| CSRF / Security / XFrame middleware | ✅ present |
| DRF default permissions | ⏳ DRF not installed yet |
| CORS configured | ⏳ not installed yet |
| Dependencies pinned | ⚠️ pinned, but the file is a messy full `pip freeze` |
| `pip audit` / `npm audit` run | ⏳ not run yet |

## A. Secrets & Configuration
- [ ] `SECRET_KEY`, DB credentials and API keys are read from `.env` (`python-dotenv`)
- [ ] `.env` is gitignored; `.env.example` has placeholders only
- [ ] No secrets in code, comments, commit history or frontend code (`VITE_*` values are PUBLIC)
- [ ] `DEBUG` comes from env and is `False` in production
- [ ] `ALLOWED_HOSTS` lists only real domains in production
- [ ] A secret that was ever committed is rotated, not just deleted. The current `SECRET_KEY` is already public, so never reuse it.

## B. Authentication & Authorization
- [ ] Passwords use Django's built-in hashing
- [ ] `AUTH_PASSWORD_VALIDATORS` stay enabled
- [ ] DRF default permission set to `IsAuthenticated`; public endpoints opt out explicitly
- [ ] Users only see and edit THEIR OWN records (filter by `request.user`, check object permissions). This is critical for a ledger app: one user must never read another user's entries.
- [ ] Admin-only actions use `IsAdminUser`
- [ ] JWT (decided): short-lived access token, refresh rotation, blacklist on logout (`rest_framework_simplejwt.token_blacklist`)
- [ ] Every user-data endpoint has a test that user A cannot read, edit or delete user B's records (expect 404 or 403)
- [ ] Login endpoint is throttled

## C. Input Validation & Injection
- [ ] All input validated in DRF serializers
- [ ] Only the ORM; no raw SQL with f-strings or `%`
- [ ] Serializers list fields explicitly; no `fields = '__all__'` on models with sensitive data
- [ ] `password`, `is_staff`, `is_superuser` are `write_only` / `read_only` as appropriate
- [ ] Money and quantity fields use `DecimalField` with min/max validators (never float)
- [ ] File uploads: check type, extension and size; never trust the filename
- [ ] No `eval`, `exec`, `pickle.loads` or `os.system` on user input

## D. Django Web Security
- [ ] `CORS_ALLOWED_ORIGINS` = only the frontend origin(s), e.g. `http://localhost:5173`
- [ ] `CSRF_TRUSTED_ORIGINS` set if cookies are used
- [ ] Production: `SECURE_SSL_REDIRECT`, `SESSION_COOKIE_SECURE`, `CSRF_COOKIE_SECURE` = True; `SECURE_HSTS_SECONDS` set
- [ ] Security, CSRF and XFrame middleware stay enabled
- [ ] No stack traces leaked to clients
- [ ] `python manage.py check --deploy` is clean

## E. Frontend (React + Vite)
- [ ] No `dangerouslySetInnerHTML` (sanitize with DOMPurify if ever needed)
- [ ] No secrets in `VITE_*` or source
- [ ] Prefer httpOnly cookies for tokens; `localStorage` only with approval
- [ ] Protected routes are UX only; the backend enforces access
- [ ] User-supplied URLs are validated before use in `href`/`src`
- [ ] API URL comes from `import.meta.env.VITE_API_URL`
- [ ] Client-side validation exists but is never trusted alone

## F. Dependencies
- [ ] `requirements.txt` is minimal and pinned; `package-lock.json` committed
- [ ] `pip audit` and `npm audit` run before submission
- [ ] Only well-known packages; check spelling (typosquatting)
- [ ] Unused packages removed

## G. Data & Logging
- [ ] No passwords, tokens or personal data in logs
- [ ] `db.sqlite3` and uploaded media gitignored
- [ ] List endpoints paginated
- [ ] API returns only the fields the client needs

## G2. PostgreSQL
- [ ] DB credentials (`DB_*`) only in `backend/.env`, never in code or commits
- [ ] The app connects with a dedicated user (`krishiledger_user`), not the `postgres` superuser
- [ ] The DB port (5432) is not exposed to the internet; local or private network only
- [ ] Each teammate has their own local database and password; no shared production credentials in chat or git
- [ ] Never run `flush`, `migrate <app> zero`, `DROP DATABASE` or similar without my explicit approval
- [ ] Database dumps (`.sql`, `.dump`) contain real data: gitignore them and never commit them

## H. Git Safety
- [ ] `.gitignore` also covers `.env.*` (except `.env.example`), `backend/media/`, `.DS_Store`, `.vscode/`, `.idea/`, `*.pem`
- [ ] Check `git diff` for secrets before every commit

## I. Before Submission / Demo
- [ ] Run once with `DEBUG=False`
- [ ] `check --deploy`, `pip audit`, `npm audit` done
- [ ] Test accounts and sample passwords removed
- [ ] SETUP.md / README explain `.env` setup

## Agent Reporting Format
```
Security check:
- Applies: [sections that applied]
- Verified: [what was checked]
- Concerns: [risks or decisions left for the human]
```