# KrishiLedger

A farm management system for farmers, designed to grow into an advisory platform that also suggests what to plant and when, and shows market information.

> **Status:** early development (repository setup). Nothing user-facing is built yet.
> This is a group semester project.

## Tech stack

- **Frontend:** React 19 + Vite 8 (JavaScript)
- **Backend:** Django 6.1 + Django REST Framework
- **Database:** PostgreSQL
- **Auth:** JWT (djangorestframework-simplejwt), each farmer sees only their own data

## Roadmap

1. **Phase 0: Repo basics.** Clean dependencies, environment variables, API wiring, PostgreSQL.
2. **Phase 1: Farm management core.** Login, farms and fields, crop planting records, activity log, income and expense ledger.
3. **Phase 2: Planting advisor.** Rule-based suggestions for what to plant and when.
4. **Phase 3: Market information.** Crop prices and trends.
5. **Phase 4: Polish and demo.**

## Getting started

Requirements: Python >= 3.10, Node.js >= 18, PostgreSQL, git.

1. Clone the repo.
2. Set up PostgreSQL and `backend/.env`, then run the backend. Follow the steps under "How to Run" in [`AGENTS.md`](AGENTS.md) (and [`SETUP.md`](SETUP.md) once updated).
3. Run the frontend: see [`frontend/README.md`](frontend/README.md).

Never commit `.env` files or database credentials.

## Repository layout

```
KrishiLedger/
├── backend/     Django project (config/ + api/ app, more apps to come)
├── frontend/    React + Vite client
└── docs/        API notes and design decisions (to be added)
```

Full layout and where new files go: [`PROJECT_STRUCTURE.md`](PROJECT_STRUCTURE.md).

## Project documents

- [`AGENTS.md`](AGENTS.md): rules and build phases (for contributors and AI coding agents)
- [`SECURITY.md`](SECURITY.md): security checklist
- [`PROJECT_STRUCTURE.md`](PROJECT_STRUCTURE.md): file layout
- [`REPO_REVIEW.md`](REPO_REVIEW.md): known issues to fix first

## Team

- <FILL IN: names and roles>