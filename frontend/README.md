# KrishiLedger Frontend

React 19 + Vite 8 (JavaScript) web client for KrishiLedger, a farm management system. It talks to the Django REST API in `../backend`.

## Run it

Requires Node.js >= 18.

```bash
cd frontend
npm install
npm run dev        # http://localhost:5173
```

Other commands:

```bash
npm run build      # production build into dist/
npm run preview    # serve the production build locally
npm run lint       # ESLint
```

There is no test script yet.

## Configuration

The API address comes from an environment variable. Create `frontend/.env` (copy `.env.example` once it exists):

```
VITE_API_URL=http://127.0.0.1:8000/api
```

Anything in a `VITE_*` variable is visible to anyone using the site. Never put secrets here.

The backend must be running (see the root `SETUP.md`) for the app to load real data.

## Planned folder layout (`src/`)

| Folder | Purpose |
|---|---|
| `api/` | All calls to the backend, and nothing else calls it directly |
| `components/` | Reusable UI pieces |
| `pages/` | One file per screen |
| `hooks/` | Custom React hooks (e.g. `useAuth`) |
| `context/` | Shared state, such as the logged-in user |
| `routes/` | Route setup and protected routes |
| `utils/` | Small helpers |

The current `App.jsx` is still the default Vite demo page and will be replaced.

## Working on this project

Project rules, security checklist and build phases are in the repo root: `AGENTS.md`, `SECURITY.md`, `PROJECT_STRUCTURE.md`. The frontend uses plain JavaScript (not TypeScript).