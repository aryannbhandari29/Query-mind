# QueryMind

Convert plain-English questions into validated, executable SQLite queries using **FastAPI**, **LangGraph**, and **Groq**.

## Features

- **Natural Language → SQL** — Generates SQLite queries from plain English with ambiguity detection and clarification prompts.
- **Self-Correcting Workflow** — LangGraph validates safety and syntax (`EXPLAIN QUERY PLAN`) and automatically revises invalid SQL (up to `MAX_RETRIES`, default `3`).
- **Query Explanations** — Produces structured plain-English breakdowns (tables used, operations, filters, sorting/grouping).
- **Manual SQL Editor** — Switch between AI generation and direct SQL execution.
- **Safe Read-Only Execution** — Blocks mutating/DDL statements, SQL comments, multiple statements, unknown tables, and internal system tables.
- **Schema Explorer & SQL Import** — Inspect tables, columns, and foreign keys, or upload a `.sql` file to extend the database.
- **Persistent Query History** — Stores executed queries in SQLite (`query_history`) with create, list, delete, and clear operations.

## Tech Stack

| Layer | Technology |
| --- | --- |
| Frontend | React 19, Vite 8, TypeScript 6, Lucide React, custom CSS |
| Backend | Python 3.11+, FastAPI, Uvicorn, Pydantic v2 |
| AI / Orchestration | Groq API (`langchain-groq`), `langchain-core`, LangGraph |
| Database | SQLite (`sqlite3`, auto-initialized and seeded) |

## Workflow

```text
START
  → retrieve_schema   (live SQLite schema + foreign keys)
  → generate_sql      (Groq JSON output: SQL, ambiguity check, reasoning)
  → validate_safety   (SELECT/WITH only, keyword blocklist, table whitelist)
      ├── unsafe / ambiguous → END
      └── safe → validate_syntax (SQLite EXPLAIN QUERY PLAN)
                    ├── invalid & retries left → correct_sql → validate_safety
                    ├── invalid & max retries  → END
                    └── valid → explain_query → END
```

## Project Structure

```text
QueryMind/
├── package.json              # Combined dev runner (concurrently)
├── backend/
│   ├── api/index.py          # Vercel Python entrypoint
│   ├── vercel.json
│   ├── requirements.txt
│   ├── .env.example
│   └── app/
│       ├── main.py           # FastAPI app + CORS + startup seeding
│       ├── config.py         # Pydantic settings
│       ├── database.py       # SQLite path resolution + schema + seed data
│       ├── schemas.py        # Request/response models
│       ├── ai/               # Groq client, prompts, LangGraph workflow
│       ├── api/              # health, schema, query, execute, history, import_sql
│       └── services/         # schema inspection, SQL validator, query orchestration
├── frontend/
│   ├── .env.example
│   ├── vite.config.ts
│   └── src/
│       ├── pages/Dashboard.tsx
│       ├── components/       # Sidebar, composer, editors, schema, results, history
│       ├── lib/api.ts        # Fetch API client
│       └── types/index.ts
└── test_results/             # 20-case NL-to-SQL benchmark scripts and cases
```

## Quick Start

### Prerequisites

- Python 3.11+
- Node.js 20+ and [pnpm](https://pnpm.io/) 9+
- A [Groq API key](https://console.groq.com/)

### 1. Clone and configure

```bash
git clone https://github.com/aryannbhandari29/Query-mind.git
cd Query-mind
```

**Backend setup:**

```bash
cd backend
python -m venv .venv

# Windows
.venv\Scripts\activate
# Linux / macOS
source .venv/bin/activate

pip install -r requirements.txt
cp .env.example .env
```

Set `GROQ_API_KEY` in `backend/.env`.

**Frontend setup:**

```bash
cd ../frontend
pnpm install
cp .env.example .env
```

### 2. Run locally

**Windows (both servers together from repo root):**

```bash
pnpm install
pnpm dev
```

**Manual / cross-platform (two terminals):**

```bash
# Terminal 1 — Backend (http://localhost:8000, docs at /docs)
cd backend
uvicorn app.main:app --reload --port 8000

# Terminal 2 — Frontend (http://localhost:5173)
cd frontend
pnpm dev
```

> The root `pnpm dev` script invokes `backend\.venv\Scripts\python.exe`, so use the manual commands above on Linux/macOS.

## Environment Variables

### Backend (`backend/.env`)

| Variable | Default | Notes |
| --- | --- | --- |
| `GROQ_API_KEY` | `""` | Required for SQL generation and explanations |
| `GROQ_MODEL` | `openai/gpt-oss-120b` | Groq chat model name |
| `GROQ_TEMPERATURE` | `0.0` | LLM sampling temperature |
| `MAX_RETRIES` | `3` | Max LangGraph correction attempts |
| `ALLOWED_ORIGINS` | localhost + Vercel URLs | JSON array of allowed CORS origins |
| `SQLITE_DB_PATH` | `backend/querymind.db` (`/tmp/querymind.db` on Vercel) | Optional database path override |

### Frontend (`frontend/.env`)

| Variable | Default | Notes |
| --- | --- | --- |
| `VITE_API_URL` | `http://localhost:8000` (dev) | Required at build time in production |

## API Reference

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/api/health` | Service status, version, and active model |
| `GET` | `/api/schema` | Tables, columns, types, and foreign keys |
| `POST` | `/api/import-sql` | Upload and execute a `.sql` file against SQLite |
| `POST` | `/api/generate` | Generate and validate SQL from natural language |
| `POST` | `/api/explain` | Generate a structured explanation for a SQL query |
| `POST` | `/api/execute` | Execute a validated read-only SQL query |
| `GET` | `/api/history` | List query history (newest first) |
| `POST` | `/api/history` | Save a query history entry |
| `DELETE` | `/api/history/{id}` | Delete one history entry |
| `DELETE` | `/api/history` | Clear all history |

## SQL Safety Rules

`/api/execute` and the AI workflow enforce:

- Statements must start with `SELECT` or `WITH`.
- Blocks `INSERT`, `UPDATE`, `DELETE`, `DROP`, `ALTER`, `CREATE`, `ATTACH`, `DETACH`, `PRAGMA`, `TRUNCATE`, `REPLACE`, `MERGE`, `EXEC`, `EXECUTE`, `xp_*`, and SQL comments (`--`, `/*`).
- Blocks multiple semicolon-separated statements.
- Verifies referenced tables exist in the live schema and blocks internal tables (`query_history`, `sqlite_master`, `sqlite_sequence`).

> `POST /api/import-sql` intentionally executes uploaded `.sql` DDL/DML statements so you can load custom schemas and seed data into the local/demo SQLite database.

## Demo Database

On startup, `app.database.init_db()` creates and seeds four demo tables (only if `students` is empty):

- **`students`** (20 rows) — `id`, `name`, `email`, `department`, `cgpa`, `year`, `admission_year`
- **`courses`** (18 rows) — `id`, `name`, `code`, `credits`, `department`, `semester`
- **`professors`** (5 rows) — `id`, `name`, `email`, `department`, `designation`
- **`enrollments`** (50 rows) — `id`, `student_id` → `students.id`, `course_id` → `courses.id`, `semester`, `grade`

Query history is stored separately in `query_history`.

## Deployment (Vercel)

Deploy `backend/` and `frontend/` as separate Vercel projects:

- **Backend** (Root Directory: `backend`): uses `api/index.py` and `vercel.json`. Set `GROQ_API_KEY` and `ALLOWED_ORIGINS` (including your frontend URL). SQLite runs in `/tmp/querymind.db`, so data is ephemeral across cold starts.
- **Frontend** (Root Directory: `frontend`): set `VITE_API_URL` to your deployed backend URL.

## Benchmarks

With the backend running on port `8000` and `querymind.db` available in the working directory:

```bash
python test_results/benchmark.py
python test_results/compare_normalized.py
```

Runs 20 ground-truth questions from `test_results/benchmark_cases.json` against `/api/generate`, writes results to `test_results/benchmark_raw.json`, and evaluates normalized semantic row equivalence.
