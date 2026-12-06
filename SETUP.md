# KrishiLadger - Setup Guide

## Prerequisites
- **Node.js** >= 18.x (for frontend)
- **Python** >= 3.10 (for backend)
- **pip** (Python package manager)

---

## Backend Dependencies (Django)

Create a virtual environment and install:

```bash
cd backend
python -m venv venv
# Windows:
venv\Scripts\activate
# macOS/Linux:
source venv/bin/activate

pip install django==6.1.4
```

Or create `backend/requirements.txt`:
```
django==6.1.4
```

Then install:
```bash
pip install -r requirements.txt
```

---

## Frontend Dependencies (React + Vite)

```bash
cd frontend
npm install
```

**Dependencies** (from `package.json`):
- `react` ^19.3.1
- `react-dom` ^19.3.1

**Dev Dependencies**:
- `@eslint/js` ^10.0.1
- `@types/react` ^19.3.0
- `@types/react-dom` ^19.3.0
- `@vitejs/plugin-react` ^6.3.0
- `eslint` ^10.15.0
- `eslint-plugin-react-hooks` ^7.1.1
- `eslint-plugin-react-refresh` ^0.5.8
- `globals` ^17.14.0
- `vite` ^8.4.0

---

## Quick Start (All in One)

```bash
# 1. Backend
cd backend
python -m venv venv
venv\Scripts\activate  # Windows
pip install django==6.1.4
python manage.py migrate
python manage.py runserver

# 2. Frontend (new terminal)
cd frontend
npm install
npm run dev
```

---

## Project Structure
```
KrishiLadger/
├── backend/           # Django API
│   ├── config/        # Django settings
│   ├── api/           # API app
│   └── manage.py
└── frontend/          # React + Vite
    ├── src/
    ├── public/
    ├── package.json
    └── vite.config.js
```

---

## Database
- Uses **SQLite** (`db.sqlite3`) by default - no extra setup needed
- Run migrations: `python manage.py migrate`

---

## Environment Variables
Create `.env` files if needed (none required for default setup).