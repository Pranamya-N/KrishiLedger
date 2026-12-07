KrishiLedger/
├── AGENTS.md                  🆕 Agent rules (copy to CLAUDE.md for Claude Code)
├── SECURITY.md                🆕 Security checklist
├── PROJECT_STRUCTURE.md       🆕 This file
├── REPO_REVIEW.md             🆕 Problems found in the current repo
├── SETUP.md                   ✅ Needs updating (see REPO_REVIEW.md)
├── README.md                  🆕 Short intro for your teacher
├── .gitignore                 ✅ Needs a few additions
│
├── docs/                      🆕
│   ├── API.md                 Every endpoint: method, URL, auth, request, response
│   └── DECISIONS.md           Why you chose X over Y (useful for the viva)
│
├── backend/
│   ├── manage.py              ✅
│   ├── requirements.txt       ✅ Replace with a minimal list
│   ├── .env                   🆕 SECRET, gitignored
│   ├── .env.example           🆕 Placeholders only, committed
│   ├── docker-compose.yml     🆕 Optional: one-command local PostgreSQL for the whole team
│   │
│   ├── config/                ✅ Project package
│   │   ├── settings.py        ✅ Single settings file; read secrets from .env
│   │   ├── urls.py            ✅ Add path('api/', include('api.urls'))
│   │   ├── asgi.py            ✅
│   │   └── wsgi.py            ✅
│   │
│   ├── api/                   ✅ First app (currently empty stubs)
│   │   ├── models.py          ✅
│   │   ├── views.py           ✅
│   │   ├── admin.py           ✅
│   │   ├── apps.py            ✅
│   │   ├── tests.py           ✅ (switch to a tests/ package once there are many tests)
│   │   ├── migrations/        ✅
│   │   ├── serializers.py     🆕
│   │   ├── urls.py            🆕
│   │   └── permissions.py     🆕
│   │
│   └── <new_app>/             🆕 Further feature apps sit NEXT TO api/, same file pattern
│
└── frontend/
    ├── README.md              ✅ Replace the stock Vite text with a short frontend guide
    ├── package.json           ✅
    ├── package-lock.json      ✅ commit it
    ├── vite.config.js         ✅ Optionally add a dev proxy to Django
    ├── eslint.config.js       ✅
    ├── index.html             ✅
    ├── .env.example           🆕 VITE_API_URL=http://127.0.0.1:8000/api
    ├── public/                ✅ favicon.svg, icons.svg
    └── src/
        ├── main.jsx           ✅
        ├── App.jsx            ✅ Still the Vite demo. Replace with routes.
        ├── App.css            ✅ Demo styles
        ├── index.css          ✅
        ├── assets/            ✅ (hero.png, react.svg, vite.svg are demo files; remove when replacing the demo)
        ├── api/               🆕 ALL backend calls: client.js, auth.js, <feature>.js
        ├── components/        🆕 Reusable UI
        ├── pages/             🆕 One file per screen
        ├── hooks/             🆕 Custom hooks (useAuth)
        ├── context/           🆕 AuthContext
        ├── routes/            🆕 ProtectedRoute.jsx
        └── utils/             🆕 Helpers, validators