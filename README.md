# Desk Booking App

A web application for reserving desks in a shared office space. Users view desk
availability, book time slots, and manage their own reservations. The system
prevents double bookings and enforces booking rules.

This is the homework assignment for **AI Assisted Software Development** (BME).
See [`SPEC.md`](./SPEC.md) for the approved specification and acceptance criteria.

## Tech stack

| Layer | Technology | Purpose |
|---|---|---|
| Backend runtime | Node.js 20+ | Server-side JavaScript |
| Backend framework | Express | REST API routing |
| Database | SQLite (better-sqlite3) | Persistent storage, single file |
| Authentication | Session tokens + node:crypto (scrypt) | No external auth library needed |
| Frontend framework | React 18 | Single-page app |
| Frontend build | Vite | Dev server and production build |
| Testing | node:test (built-in) | No extra test framework needed |
| Deployment | Render | Hosts backend + serves React build as static files |

## Project structure

```
backend/    Express REST API + SQLite (business rules live here)
frontend/   React single-page app
docs/        AI decision log and supporting docs
SPEC.md      Approved specification and acceptance criteria (AC1–AC8)
AGENTS.md    Guidance for AI coding tools
```

## Setup

Requires Node.js 20+ and npm.

### Backend

```bash
cd backend
npm install
npm run dev        # starts the API (default http://localhost:3001)
```

### Frontend

```bash
cd frontend
npm install
npm run dev        # starts the SPA (default http://localhost:5173)
```

## Running tests

```bash
cd backend
npm test
```

Tests are mapped to the acceptance criteria in `SPEC.md` (test names reference
AC1–AC8).

## AI-assisted development

AI tools were used across requirements analysis, implementation, and testing.
Specific decisions and how they were verified are documented in
[`docs/AI-DECISIONS.md`](./docs/AI-DECISIONS.md). Guidance given to AI tools is in
[`AGENTS.md`](./AGENTS.md).

## Deployment (Render)

The app is configured to deploy on [Render](https://render.com) via `render.yaml`.
Build runs the React frontend, then starts the Express backend which serves the
compiled SPA as static files. SQLite data is persisted on a Render disk.

To deploy:
1. Push this repo to GitHub (public or private).
2. On Render, create a new **Web Service** → **Connect a repository** → select this repo.
3. Render picks up `render.yaml` automatically.
4. First deploy seeds `admin / admin123` and three desks.

## Status

Final version — all 8 acceptance criteria implemented and tested.
