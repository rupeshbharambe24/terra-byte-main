# 🌾 TerraByte – The Ultimate Unified Agriculture Platform

![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-Vite-3178C6?logo=typescript&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-backend-009688?logo=fastapi&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-Postgres--ready-003B57?logo=sqlite&logoColor=white)
![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)
![Status](https://img.shields.io/badge/status-alpha-orange)

**TerraByte** is a web platform for farmers in Maharashtra with five roles: farmers, agri-input vendors,
equipment rental vendors, agriculture experts and admins. The UI is available in **English, Hindi and Marathi**.

> **Status: alpha (Phases 1-3 of 4 done).** Every workflow, model and number is real; only the users are
> test accounts (`backend/DEMO_ACCOUNTS.md`).
>
> - **Workflows:** own FastAPI backend and local SQLite database, sign-in with server-side roles and admin
>   approvals; marketplace (vendor products → farmer orders → accept/ship/deliver, stock and totals on the
>   server); equipment rentals (bookings with overlap checks, calendar); expert consultations, articles and
>   the 50 Maharashtra KVKs; forum with moderation; notifications; farm accounts with CSV export; dashboards
>   and analytics computed from the database.
> - **Farm data:** Open-Meteo weather with rule-based advisories; FAO-56 irrigation water balance; Soil Health
>   Card ratings → fertilizer dose in bags (MPKV Krishi Darshani 2026); crop calendar; 26 schemes and MSP
>   tables (PIB). Every figure shows its source and verification date.
> - **Models:** disease model v1 (11 crops; 95-100 % top-1 on held-out images from its training sources,
>   31-80 % on photos from unseen sources, non-leaf photos rejected; see `backend/models/disease/MODEL_CARD.md`);
>   mandi prices from data.gov.in with forecasts shown only where they beat a naive baseline, always as a range.
> - **Not yet:** onion, okra, brinjal, pomegranate, banana, wheat and chickpea diseases; full daily price
>   ingestion needs a personal data.gov.in key; Hindi/Marathi agronomy text and the treatment table await
>   native-speaker and agronomist review.

---

## 📁 Project Structure

```text
terra-byte-main/
├── backend/                 # FastAPI API (uv project)
│   ├── terrabyte/           # app: config, db, models/, schemas/, routers/, services/, security, seed
│   ├── tests/               # pytest
│   ├── datasets/            # Pune APMC price history 2021-2025 (imported by terrabyte-import-legacy-prices)
│   ├── DEMO_ACCOUNTS.md     # demo logins created by the seed command
│   └── .env.example         # backend settings (copy to backend/.env)
├── src/                     # React + TypeScript frontend
│   ├── lib/api.ts           # the single API client
│   ├── context/             # AuthContext (backend auth), ThemeContext
│   ├── locales/{en,hi,mr}/  # translations
│   └── pages/               # pages (lazy-loaded per route)
├── .github/workflows/ci.yml # backend + frontend CI
└── .env.example             # frontend settings
```

---

## 🚀 Getting Started

Requirements: [uv](https://docs.astral.sh/uv/) (installs Python 3.12 for you) and Node.js 20+.

### 1️⃣ Backend (FastAPI, http://127.0.0.1:8000)

```bash
cd backend
uv sync
uv run terrabyte-seed     # creates backend/data/terrabyte.db, demo accounts and a demo walkthrough (safe to re-run)
uv run terrabyte-api      # or: uv run uvicorn terrabyte.main:app --port 8000
```

Settings are optional in development; copy `backend/.env.example` to `backend/.env` to change them
(database URL, JWT secret, CORS origins, upload size, data.gov.in key). API docs: http://127.0.0.1:8000/api/docs.

Create a real admin (admins cannot self-register): `uv run terrabyte-admin create-admin --name "..." --phone 9XXXXXXXXX`.
`uv run terrabyte-seed --reset` wipes and recreates the development database; `uv run terrabyte-import-kvk
file.json` imports the KVK directory. See [`backend/README.md`](backend/README.md) for endpoints and formats.

### 2️⃣ Frontend (Vite, http://localhost:8080)

```bash
npm ci
npm run dev               # proxies /api to the backend on :8000
```

### 🔑 Demo accounts

See [`backend/DEMO_ACCOUNTS.md`](backend/DEMO_ACCOUNTS.md): one or more test accounts per role (admin,
2 farmers, 2 vendors + 1 pending vendor, 2 equipment rental vendors, 1 expert). They are for local testing only.

### ✅ Checks

```bash
cd backend && uv run ruff check . && uv run pytest
npm run typecheck && npm run lint && npm test && npm run build
```

---

## 🔧 Tech Stack

| Layer     | Technology                                                                 |
| --------- | -------------------------------------------------------------------------- |
| Frontend  | React 18, TypeScript, Vite, Tailwind CSS, shadcn/ui, TanStack Query, i18next |
| Backend   | Python 3.12, FastAPI, SQLAlchemy 2, Pydantic, Argon2 passwords, JWT         |
| Database  | SQLite (default), Postgres via `DATABASE_URL`                               |
| Tests/CI  | pytest, ruff, Vitest, Testing Library, GitHub Actions                       |

---

## 🗺️ Roadmap

1. **Foundation** (done): backend, data model, auth, roles, approvals, seed users, i18n, mobile layout, CI.
2. **Workflows** (done): marketplace orders, equipment bookings, consultations and KVKs, forum and moderation,
   notifications, farm accounts, real admin analytics.
3. **Real data and models** (done): weather (Open-Meteo), FAO-56 irrigation, soil-test fertilizer doses from official
   recommendations, mandi prices from data.gov.in, honestly benchmarked price forecasts, a retrained disease
   model that can say "not sure", curated schemes and KVK directory, model metrics from held-out evaluations.
4. **Polish:** full Hindi/Marathi coverage, accessibility, performance, deployment notes.

---

## 📘 License

[MIT License](LICENSE).
Feel free to use, extend, and contribute to this project with credits.

---

## 👥 Contributors

* **Rupesh Bharambe** — Full Stack, AI/ML & System Design
* **Harshal More** - AI/ML, Data Analytics
* **Onkar Kalyankar** - AI/ML, Data Analytics
* **Aniket Wahul** - Web Development
* **Sanket Sarode** - Web Development

---

## 🌍 Let’s Cultivate Smarter, Together

> "TerraByte brings together technology and tradition—empowering the next generation of agriculture."
