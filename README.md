# Job Tracker

A browser extension and a web dashboard for job seekers. Save a job posting in one click; the server extracts the title, company, salary, work format and required skills, then shows how well each posting matches your skills and which skills the market asks for most.

## Features

- **One-click save** from any job site via a Chrome / Yandex Browser extension.
- **Structured parsing.** hh.ru postings are fetched through the official hh.ru API; for other sites the page text is parsed by an LLM into JSON.
- **LLM fallback.** OpenRouter (any OpenAI-compatible API) is the primary provider, GigaChat is used automatically if it fails.
- **Skill normalization**: `ReactJS`, `React.js` → `React`.
- **Match score** for every posting: the share of required skills you already have. The table can be sorted by it.
- **Skill gap statistics**: missing skills ranked by how often postings require them.
- **Directions**: group postings by track (e.g. Frontend, DevOps, ML) and see statistics per track.
- **Resume generator** per direction: skills are selected from posting statistics by code, the LLM writes only the headline and the "About me" section. Export to PDF.
- **Application tracking**: statuses from "saved" to "offer", notes for each posting.

## Tech stack

| Part | Technologies |
|---|---|
| Backend | Go 1.24, `net/http`, PostgreSQL 17, pgx, goose (migrations) |
| Dashboard | React 19, TypeScript, Vite, React Router, TanStack Query, TanStack Table, Recharts, SCSS Modules |
| Extension | TypeScript, Chrome Extensions Manifest V3, Vite |
| LLM | OpenRouter (primary), GigaChat (fallback) |
| Infrastructure | Docker Compose |

## How it works

1. You open a job posting and click **Save** in the extension.
2. The server checks the URL. hh.ru postings are loaded from the hh.ru API; for any other site the page text goes to the LLM.
3. Skills are normalized and stored in PostgreSQL.
4. The dashboard shows the postings table, match scores and skill gap statistics.

## Getting started

Requirements: Docker, Node.js 20+.

### 1. Backend

```bash
cp server/.env.example server/.env
# set OPENROUTER_API_KEY and OPENROUTER_MODEL (and/or GIGACHAT_AUTH_KEY)
docker compose up --build
```

The API runs at http://localhost:8080 (health check: `GET /api/health`). Migrations are applied on startup.

- Without any LLM key the server still starts, but only hh.ru postings can be parsed.
- GigaChat requires the Russian Trusted Root CA certificate at `server/certs/russian_trusted_root_ca.pem`.

### 2. Dashboard

```bash
cd web
npm ci
cp .env.example .env
npm run dev
```

Open http://localhost:5173. With `VITE_USE_MOCKS=true` the dashboard runs on demo data without a backend.

To put your own contacts and education into the generated resume, copy `web/src/pages/Resume/profile.example.ts` to `profile.local.ts`; that file is git-ignored.

### 3. Extension

```bash
cd extension
npm ci
cp .env.example .env
npm run build
```

Open `chrome://extensions`, enable **Developer mode**, click **Load unpacked** and select `extension/dist`.

## Configuration

| Variable | Where | Description |
|---|---|---|
| `DATABASE_URL` | server | PostgreSQL connection string (required) |
| `PORT` | server | HTTP port, default `8080` |
| `CORS_ORIGINS` | server | Allowed origins, default `http://localhost:5173` |
| `OPENROUTER_BASE_URL` | server | OpenAI-compatible API URL, default `https://openrouter.ai/api/v1` |
| `OPENROUTER_API_KEY` / `OPENROUTER_MODEL` | server | Primary LLM provider |
| `GIGACHAT_AUTH_KEY` / `GIGACHAT_SCOPE` / `GIGACHAT_MODEL` / `GIGACHAT_CA_CERT` | server | Fallback LLM provider |
| `HH_USER_AGENT` | server | User-Agent for the hh.ru API (hh.ru asks for app name and contact) |
| `VITE_API_URL` | web, extension | Backend URL |
| `VITE_DASHBOARD_URL` | extension | Dashboard URL |
| `VITE_USE_MOCKS` | web | `true` — demo data without a backend |

## API

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/health` | Health check |
| `POST` | `/api/vacancies` | Save a posting |
| `GET` | `/api/vacancies` | List postings |
| `GET` / `PATCH` / `DELETE` | `/api/vacancies/{id}` | Get, update status/notes, delete |
| `GET` | `/api/skills` | All skills found in postings |
| `GET` / `PUT` | `/api/skills/me` | Your skills |
| `GET` | `/api/stats/gaps` | Skill gap statistics (`?direction=<id>` to filter) |
| `GET` / `POST` | `/api/directions` | List / create directions |
| `DELETE` | `/api/directions/{id}` | Delete a direction |
| `GET` / `PUT` | `/api/resumes/{id}` | Get / save the resume for a direction |
| `POST` | `/api/resumes/{id}/generate` | Generate a resume with the LLM |

## Project structure

```
server/      Go backend: handlers, storage, hh.ru client, LLM clients, migrations
web/         React dashboard
extension/   Browser extension (Manifest V3)
```

## Tests

```bash
cd server && go test ./...
```
