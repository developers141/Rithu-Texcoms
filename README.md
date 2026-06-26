# Texcoms Recruitment Pipeline v6.2 — IT-Digitalwing Division 🚀

![Python 3.11](https://img.shields.io/badge/Python-3.11-blue) ![React 18](https://img.shields.io/badge/React-18-blue) ![FastAPI](https://img.shields.io/badge/FastAPI-0.109+-green) ![Tests](https://img.shields.io/badge/Tests-582%20passing-brightgreen) ![Docker](https://img.shields.io/badge/Docker-Ready-blue)

> **AI-Powered Resume Processing, RAG-Powered Search & Intelligent Candidate Matching**
>
> End-to-end recruitment intelligence pipeline that extracts, analyzes, and classifies resumes
> using GPT-5.4-nano, Docling OCR, Qdrant vector search, and a full-stack web dashboard.
> Features hybrid semantic + keyword retrieval, dynamic job-candidate matching, and real-time analytics.

---

## Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Quick Start](#quick-start)
  - [Prerequisites](#prerequisites)
  - [1. Clone & Install Backend](#1-clone--install-backend)
  - [2. Environment Setup](#2-environment-setup)
  - [3. Database Setup](#3-database-setup)
  - [4. Run the Backend](#4-run-the-backend)
  - [5. Run the Frontend](#5-run-the-frontend)
- [Login Credentials](#login-credentials)
- [API Documentation](#api-documentation)
- [Google Drive Integration](#google-drive-integration)
  - [How File Tracking Works](#how-file-tracking-works)
  - [Avoiding Duplicate Processing](#avoiding-duplicate-processing)
- [Reusing the API in Other Projects](#reusing-the-api-in-other-projects)
- [Project Structure](#project-structure)
- [Division Codes Reference](#division-codes-reference)
- [Cost Analysis](#cost-analysis)
- [Configuration](#configuration)
- [Docker Deployment](#docker-deployment)
- [CI/CD Pipeline](#cicd-pipeline)
- [Testing](#testing)
- [Security Checklist](#security-checklist)
- [Troubleshooting](#troubleshooting)
- [License & Credits](#license--credits)

---

## Overview

The Texcoms Recruitment Pipeline automates the end-to-end resume processing workflow:

1. **Intake** — Resumes arrive via Google Drive folder upload or manual UI upload
2. **Extraction** — Text is extracted using Docling (primary) with PyPDF/pdfplumber fallback and Vision OCR for scanned documents
3. **Analysis** — GPT-5.4-nano analyzes extracted text to classify candidates by division, experience, skills, education, etc.
4. **Storage** — Results are stored in PostgreSQL with full JSONB metadata
5. **Vectorization** — Resume chunks are embedded (text-embedding-3-small, 1536-dim) and indexed in Qdrant
6. **Dashboard** — React frontend provides real-time monitoring, candidate management, semantic search, and an AI recruitment agent

### Key Features

- 🤖 **AI-Powered Analysis** — GPT-5.4-nano for resume classification with 43-field extraction
- 📄 **Multi-Format Support** — PDF, DOCX, DOC, TXT, RTF, PNG, JPEG, TIFF, BMP
- 🔍 **Docling OCR** — IBM's advanced document parser for scanned resumes
- 🔍 **RAG-Powered Semantic Search** — Qdrant vector database with OpenAI embeddings (text-embedding-3-small, 1536-dim)
- 🧩 **Hybrid Retrieval** — Dense vector search + BM25 keyword search with Reciprocal Rank Fusion (RRF)
- 📊 **Intelligent Matching Engine** — Dynamic weight scoring with 5 components (semantic, experience, division, quality, freshness)
- 🎯 **Job-Candidate Matching** — Bidirectional matching between job desks and candidates with scoring breakdown
- 📤 **5-Output Pipeline** — Every resume produces Google Drive original, Drive .txt extraction, PostgreSQL structured data, JSON export, and Qdrant vectors
- 📊 **Analytics Dashboard** — Cost KPIs, daily upload trends, AI engine breakdown, processing time tracking
- 🌐 **Google Drive Watch** — Push-notification based auto-detection of new files
- 📤 **Manual Upload** — Drag-and-drop resume upload with real-time SSE progress tracking
- 🔄 **Deduplication** — Find and merge duplicate candidates by email/phone
- 🔐 **Role-Based Access** — Editor (full access) and Viewer (read-only) roles with scoped API keys
- 🔐 **Rate Limiting** — Nginx-level rate limiting (30r/s API, 5r/s upload, 10r/m auth)
- 🧠 **AI Recruitment Agent** — Natural language queries about candidates with RAG-powered answers
- 📈 **Real-Time Dashboard** — Pipeline stats, failure tracking, candidate management

---

## Architecture

```
                     Internet
                        │
                        ▼
              ┌───────────────────┐
              │  Nginx Reverse    │
              │  Proxy (SSL +     │
              │  Rate Limiting)   │
              │  :80/:443         │
              └────────┬──────────┘
                       │
                       ▼
              ┌───────────────────┐
              │   FRONTEND        │
              │   React + Vite +  │
              │   TypeScript      │
              │   :5173 (dev)     │
              ├───────────────────┤
              │   BACKEND         │
              │   FastAPI +       │
              │   SQLAlchemy 2.x  │
              │   :8000           │
              └───┬─────┬────┬────┘
                  │     │    │
        ┌─────────▼──┐  │  ┌─▼──────────────┐
        │ PostgreSQL │  │  │  Qdrant         │
        │ 16         │  │  │  (Vector DB)    │
        │ :5432      │  │  │  :6333/:6334    │
        │ (Internal) │  │  │  (Standalone,   │
        └────────────┘  │  │   shared        │
                        │  │   network)      │
               ┌────────▼┐ └────────────────┘
               │  Redis 7│
               │ :6379   │
               │(Internal)│
               └─────────┘
                  │
        ┌─────────┼──────────┐
        ▼         ▼          ▼
   Google     OpenAI      Google
   Drive      GPT-5.4-nano  Sheets
              + Embeddings
```

### Backend Stack

| Component | Technology | Purpose |
|-----------|-----------|---------|
| Web Framework | FastAPI 0.109+ | REST API with auto-generated OpenAPI docs |
| ORM | SQLAlchemy 2.x (Mapped types) | Database models and queries |
| Database | PostgreSQL 16 | Primary data store with JSONB, UUID, full-text search |
| Vector DB | Qdrant (self-hosted, centralized on VPS) | Semantic search & embeddings |
| Cache | Redis 7 | Caching, task queues, semantic search cache |
| Migrations | Alembic | Database schema versioning |
| Auth | Token-based (Bearer / X-API-Key) | Scoped API key authentication |
| Document Parsing | Docling 2.3+ | Primary extraction engine with OCR |
| AI Analysis | GPT-5.4-nano | Resume classification and scoring |
| Embedding | text-embedding-3-small (1536-dim) | Resume chunk vectorization |

### Frontend Stack

| Component | Technology | Purpose |
|-----------|-----------|---------|
| Framework | React 18 + TypeScript | UI components |
| Build Tool | Vite 6.x | Development server + production builds |
| Routing | TanStack Router | Type-safe file-based routing |
| Data Fetching | TanStack Query | Server state management |
| Styling | Tailwind CSS v4 | Utility-first styling |
| UI Components | Radix UI + shadcn/ui patterns | Accessible component primitives |
| Charts | Recharts | Dashboard visualizations |

---

## Quick Start

### Prerequisites

- **Python 3.10+** (3.11 recommended)
- **Node.js 20+** with npm
- **PostgreSQL 16** (local or Docker)
- **Google Service Account** JSON key (for Drive integration)
- **OpenAI API Key** (for resume analysis)

### 1. Clone & Install Backend

```path/to/dev/null/bash
# Clone the repository
git clone https://github.com/SyaefulAxl/texcoms-recruitment.git
cd texcoms-recruitment

# Create virtual environment (uv recommended, or use venv)
# Option A: Using uv
uv venv .venv
.venv\Scripts\activate        # Windows
source .venv/bin/activate     # Linux/macOS
uv pip install -r requirements.txt -r requirements-dev.txt

# Option B: Using standard venv
python -m venv .venv
.venv\Scripts\activate        # Windows
source .venv/bin/activate     # Linux/macOS
pip install -r requirements.txt -r requirements-dev.txt
# (Use only requirements.txt for production — requirements-dev.txt adds pytest/ruff/basedpyright)
```

### 2. Environment Setup

Copy the example env file and fill in your values:

```path/to/dev/null/bash
cp .env.example .env
```

**Required environment variables:**

| Variable | Description | Default |
|----------|-------------|---------|
| `DATABASE_URL` | PostgreSQL connection string | `postgresql://recruitment:recruitment@localhost:5432/recruitment` |
| `OPENAI_API_KEY` | Your OpenAI API key | *(required for AI analysis)* |
| `GOOGLE_APPLICATION_CREDENTIALS` | Path to service account JSON | `credentials/service-account.json` |
| `GDRIVE_RESUME_FOLDER_ID` | Google Drive folder ID to watch | `19mCGBP-e8OxLrw2C3M7Srypc-hff5112` |
| `QDRANT_URL` | Qdrant vector database URL | `http://localhost:6333` |
| `AUTH_REQUIRED` | Enable/disable authentication | `true` |
| `DEV_EDITOR_TOKEN` | Development editor API token | `dev-editor-token` |
| `DEV_VIEWER_TOKEN` | Development viewer API token | `dev-viewer-token` |

### 3. Database Setup

```path/to/dev/null/bash
# Option A: Docker (easiest)
docker run -d --name texcoms-postgres \
  -e POSTGRES_DB=recruitment \
  -e POSTGRES_USER=recruitment \
  -e POSTGRES_PASSWORD=recruitment \
  -p 5432:5432 \
  postgres:16-alpine

# Option B: Local PostgreSQL
createdb recruitment
psql recruitment -c "CREATE USER recruitment WITH PASSWORD 'recruitment';"
psql recruitment -c "GRANT ALL PRIVILEGES ON DATABASE recruitment TO recruitment;"
```

Place your Google service account JSON key at:

```path/to/dev/null/bash
credentials/service-account.json
```

> ⚠️ This directory is gitignored. **Never commit your service account JSON key.**  
> See `credentials/README.md` for full setup instructions.

Initialize the database tables using Alembic migrations:

```path/to/dev/null/bash
# Apply all migrations (creates all 8 tables)
alembic -c backend/alembic.ini upgrade head

# OR: create tables directly (skips migration tracking)
python -m backend.db.engine create

# (Optional) Seed with sample data
python -m backend.db.seed --create-tables
```

### 4. Run the Backend

**⚠️ The backend must be started separately from the frontend.**

```path/to/dev/null/bash
# Terminal 1 — Start the FastAPI backend on port 8000
python -m backend.api.main

# Or using uvicorn directly with auto-reload:
uvicorn backend.api.main:app --host 0.0.0.0 --port 8000 --reload
```

You should see:

```path/to/dev/null/bash
INFO:     Uvicorn running on http://0.0.0.0:8000
INFO:     Started reloader process
🚀 Texcoms Recruitment API starting up…
```

Verify the backend is running:

- Health check: http://localhost:8000/api/health/ping
- API docs: http://localhost:8000/api/docs
- ReDoc: http://localhost:8000/api/redoc

### 5. Run the Frontend

```path/to/dev/null/bash
# Terminal 2 — Start the Vite dev server on port 5173
cd frontend
npm install
npm run dev
```

Open your browser at **http://localhost:5173**

> **Note:** The frontend's Vite dev server proxies all `/api/*` requests to
> `http://localhost:8000` (configured in `frontend/vite.config.ts`). If you see
> `ECONNREFUSED` errors, it means the backend is not running.

> **Mock Mode:** The frontend ships with a `USE_MOCK = true` flag in
> `frontend/src/lib/api.ts`. Set it to `false` to connect to the real backend.

---

## Login Credentials

### Development Mode (default when `AUTH_USERS` is not set)

| Role | Username | Password | API Token | Access Level |
|------|----------|----------|-----------|-------------|
| **Editor** | `admin` | `admin123` | `dev-editor-token` | Full read/write access |
| **Viewer** | `viewer` | `viewer123` | `dev-viewer-token` | Read-only access |

### Using API Tokens Directly

Instead of logging in via the UI, you can authenticate API requests directly:

```path/to/dev/null/bash
# Using Authorization header
curl -H "Authorization: Bearer dev-editor-token" http://localhost:8000/api/dashboard/stats

# Using X-API-Key header
curl -H "X-API-Key: dev-viewer-token" http://localhost:8000/api/candidates
```

### Production Authentication

Set the `AUTH_USERS` environment variable:

```path/to/dev/null/bash
AUTH_USERS=admin:strongpassword123:editor:Admin User,viewer1:viewerpass:viewer:Viewer One
```

Format: `username:password:role:display_name` (comma-separated for multiple users)

### Permissions by Role

| Permission | Editor ✅ | Viewer 👁️ |
|-----------|----------|----------|
| View dashboard, candidates, pipeline | ✅ | ✅ |
| Query AI agent | ✅ | ✅ |
| Semantic search & RAG queries | ✅ | ✅ |
| Edit/delete candidates | ✅ | ❌ |
| Trigger pipeline runs | ✅ | ❌ |
| Upload resumes | ✅ | ❌ |
| Manage settings | ✅ | ❌ |
| Resolve failures | ✅ | ❌ |
| Manage API keys | ✅ | ❌ |

---

## API Documentation

When the backend is running, full interactive API documentation is available at:

- **Swagger UI**: http://localhost:8000/api/docs
- **ReDoc**: http://localhost:8000/api/redoc
- **OpenAPI JSON**: http://localhost:8000/api/openapi.json

### API Endpoints Summary

| Prefix | Router | Description |
|--------|--------|-------------|
| `GET /api/health/*` | Health | Ping, full health check, system info |
| `POST /api/auth/login` | Auth | Login with username/password |
| `GET /api/auth/me` | Auth | Get current user info |
| `POST /api/auth/api-keys` | Auth | Create/manage scoped API keys |
| `GET /api/dashboard/*` | Dashboard | Stats, summaries, charts data |
| `GET /api/candidates` | Candidates | List, filter, paginate candidates |
| `GET /api/candidates/{id}` | Candidates | Get candidate detail |
| `PATCH /api/candidates/{id}` | Candidates | Update candidate |
| `DELETE /api/candidates/{id}` | Candidates | Delete candidate |
| `GET /api/candidates/duplicates` | Candidates | Find duplicate candidates |
| `POST /api/candidates/duplicates/merge` | Candidates | Merge duplicates |
| `POST /api/pipeline/trigger` | Pipeline | Trigger a processing run |
| `GET /api/pipeline/runs` | Pipeline | List pipeline runs |
| `GET /api/failures` | Failures | List processing failures |
| `PATCH /api/failures/{id}/resolve` | Failures | Mark failure as resolved |
| `POST /api/upload/single` | Upload | Upload a single resume |
| `POST /api/upload/bulk` | Upload | Bulk upload resumes |
| `GET /api/upload/progress/{session_id}` | Upload | SSE progress stream |
| `POST /api/search/semantic` | Search | Semantic vector search |
| `POST /api/search/hybrid` | Search | Hybrid (dense + BM25) search |
| `POST /api/search/rag` | Search | RAG natural language query |
| `POST /api/match/job-to-candidates` | Matching | Match job → top candidates |
| `POST /api/match/candidate-to-jobs` | Matching | Match candidate → top jobs |
| `POST /api/jobs` | Jobs | Job desk CRUD operations |
| `GET /api/analytics/summary` | Analytics | Analytics summary dashboard |
| `GET /api/analytics/daily-uploads` | Analytics | Upload trends over time |
| `GET /api/analytics/cost-per-candidate` | Analytics | Cost tracking per candidate |
| `POST /api/export` | Export | Export candidates (JSON/CSV/XLSX) |
| `POST /api/agent/query` | Agent | Query AI recruitment agent |
| `GET /api/settings` | Settings | Get/update application settings |
| `POST /api/webhooks/gdrive/register` | Webhooks | Register Google Drive watch |
| `POST /api/webhooks/gdrive/notify` | Webhooks | Handle Drive notifications |
| `POST /api/webhooks/gdrive/scan` | Webhooks | Manual folder scan |

---

## Google Drive Integration

### How File Tracking Works

The system uses Google Drive's **push notifications** (Changes API) to auto-detect new files:

```
┌──────────────────┐     ┌─────────────────────┐     ┌──────────────────┐
│   Google Drive    │────▶│   Webhook Endpoint   │────▶│  Pipeline Queue  │
│  Resume Folder    │     │ /api/webhooks/gdrive │     │  (Processing)    │
│                   │     │      /notify         │     │                  │
└──────────────────┘     └─────────────────────┘     └──────────────────┘
        │                          │                          │
   1. New file                2. Detect via              3. Extract text
      uploaded                   Changes API            4. AI analysis
                              Compare known IDs         5. Embed + Index
```

**Setup Flow:**

1. **Register a watch** — `POST /api/webhooks/gdrive/register`
   - The backend registers a watch channel with Google Drive API
   - Google will send POST notifications to your callback URL
   - Watch expires after ~7 days (re-register periodically)

2. **Receive notifications** — Google POSTs to `/api/webhooks/gdrive/notify`
   - The backend verifies the webhook secret
   - Queries the Changes API for new files in the target folder
   - Compares against `known_file_ids` to find truly new files

3. **Queue for processing** — New files are queued for the pipeline
   - Downloads the file from Drive
   - Runs Docling extraction → GPT analysis → embedding → Qdrant indexing → saves to database

4. **Manual scan** — `POST /api/webhooks/gdrive/scan`
   - Manually trigger a folder scan without waiting for notifications
   - Useful for initial sync or catch-up

### Webhook Requirements (Production)

- **HTTPS callback URL** — Google requires HTTPS for push notifications
- **Public accessibility** — Your server must be reachable from the internet
- **Service account** — With access to the target Drive folder
- Set `GDRIVE_WEBHOOK_CALLBACK_URL` to your production URL

### Avoiding Duplicate Processing

The system prevents double-processing of files through multiple layers:

| Layer | Mechanism | Scope |
|-------|-----------|-------|
| **GDrive Webhook** | `known_file_ids` set in memory | Tracks all file IDs seen via webhook |
| **Changes API** | `start_page_token` tracking | Only processes changes since last check |
| **Database** | `Candidate.drive_file_id` unique constraint | Rejects duplicate inserts at DB level |
| **Pipeline State** | `StateManager.is_processed()` | Checks if file hash was already processed |
| **Upload Router** | File hash comparison | Detects duplicate uploads via content hash |

**Scenario: File uploaded via UI, then same file appears in Drive:**

- The UI upload creates a `Candidate` record with a content hash
- When the Drive webhook detects the same file, the pipeline checks:
  1. Is the `drive_file_id` already in the database? → Skip
  2. Does the content hash match an existing candidate? → Skip
- Result: **The file is NOT processed twice**

**Scenario: File uploaded to Drive, webhook fires:**

- First webhook notification: file is new → queued for processing
- Subsequent notifications (e.g., metadata update): `known_file_ids` already contains the ID → skipped

> **⚠️ Important:** The current `known_file_ids` is stored **in-memory** and resets on
> server restart. For production, migrate this to Redis or PostgreSQL for persistence.
> This is tracked as a production hardening item.

---

## Reusing the API in Other Projects

The backend API is designed as a standalone RESTful service. Any external application can integrate with it by calling the HTTP endpoints directly.

### Authentication

Include one of these headers with every request:

```path/to/dev/null/bash
Authorization: Bearer <your-api-token>
# OR
X-API-Key: <your-api-token>
```

### Example: Fetch Dashboard Stats from Another Project

**Python:**

```path/to/dev/null/python
import requests

API_BASE = "http://localhost:8000/api"
TOKEN = "dev-editor-token"
HEADERS = {"Authorization": f"Bearer {TOKEN}"}

# Get dashboard stats
response = requests.get(f"{API_BASE}/dashboard/stats", headers=HEADERS)
stats = response.json()
print(f"Total candidates: {stats['totalCandidates']}")

# Semantic search for candidates
response = requests.post(
    f"{API_BASE}/search/semantic",
    headers=HEADERS,
    json={"query": "experienced spinning manager", "top_k": 10}
)
results = response.json()
for r in results["results"]:
    print(f"{r['name']} — Score: {r['similarity_score']:.2f}")

# Match job to candidates
response = requests.post(
    f"{API_BASE}/match/job-to-candidates",
    headers=HEADERS,
    json={"job_id": "job_xyz789", "top_k": 10}
)
matches = response.json()
```

**JavaScript / Node.js:**

```path/to/dev/null/javascript
const API_BASE = "http://localhost:8000/api";
const TOKEN = "dev-editor-token";

const response = await fetch(`${API_BASE}/dashboard/stats`, {
  headers: { "Authorization": `Bearer ${TOKEN}` }
});
const stats = await response.json();
console.log(`Total candidates: ${stats.totalCandidates}`);
```

**cURL:**

```path/to/dev/null/bash
# Get all candidates
curl -H "X-API-Key: dev-editor-token" http://localhost:8000/api/candidates

# Semantic search
curl -X POST -H "Authorization: Bearer dev-editor-token" \
  -H "Content-Type: application/json" \
  -d '{"query": "spinning manager with Rieter experience", "top_k": 5}' \
  http://localhost:8000/api/search/semantic

# Trigger a pipeline run
curl -X POST -H "Authorization: Bearer dev-editor-token" \
  -H "Content-Type: application/json" \
  -d '{"processingLimit": 10}' \
  http://localhost:8000/api/pipeline/trigger

# Upload a resume
curl -X POST -H "Authorization: Bearer dev-editor-token" \
  -F "file=@resume.pdf" \
  http://localhost:8000/api/upload/single
```

### Deploying as a Shared API Service

To expose the API for multiple projects:

1. Deploy the backend on a server with a public URL or internal network
2. Configure `CORS_ORIGINS` to allow your other applications:
   ```
   CORS_ORIGINS=http://localhost:3000,https://other-app.example.com
   ```
3. Create dedicated API tokens for each consuming application:
   ```
   AUTH_TOKENS=token-app1:app1-user:viewer,token-app2:app2-user:editor
   ```
4. Each application authenticates with its own token
5. All responses use **camelCase** keys (compatible with JavaScript conventions)

---

## Project Structure

```
texcoms-recruitment/
├── backend/                    # FastAPI backend (Python)
│   ├── api/
│   │   ├── main.py             # FastAPI app factory, CORS, routing
│   │   ├── deps.py             # Dependencies: DB session, auth, CamelModel
│   │   └── routers/
│   │       ├── auth.py         # Login, user info, token validation, API keys
│   │       ├── dashboard.py    # Stats, summaries, charts data
│   │       ├── candidates.py   # CRUD operations, deduplication, merge
│   │       ├── pipeline.py     # Trigger/manage processing runs
│   │       ├── failures.py     # Processing failure tracking
│   │       ├── upload.py       # File upload (single + bulk + SSE progress)
│   │       ├── agent.py        # AI recruitment agent (chat)
│   │       ├── settings.py     # App configuration management
│   │       ├── search.py       # Semantic, hybrid, RAG search endpoints
│   │       ├── matching.py     # Job-candidate bidirectional matching
│   │       ├── jobs.py         # Job desk CRUD operations
│   │       ├── analytics.py    # Dashboard analytics, cost tracking, trends
│   │       ├── export.py       # Candidate export (JSON/CSV/XLSX)
│   │       ├── gdrive_webhook.py  # Google Drive push notifications
│   │       └── health.py       # Health checks and system info
│   ├── db/
│   │   ├── engine.py           # SQLAlchemy engine + table creation
│   │   ├── models.py           # 8+ SQLAlchemy ORM models
│   │   └── seed.py             # Database seeding script
│   ├── embeddings/             # RAG & vector search modules
│   │   ├── chunker.py          # Multi-strategy resume chunking
│   │   ├── embedder.py         # OpenAI embedding generation
│   │   ├── indexer.py          # Qdrant collection management & indexing
│   │   ├── searcher.py         # Hybrid search (dense + sparse + RRF)
│   │   └── scoring.py          # Dynamic matching & scoring formula
│   ├── extractors/             # Document extraction modules
│   ├── knowledge.py            # Knowledge base & domain configuration
│   ├── alembic/                # Database migrations
│   └── alembic.ini             # Alembic configuration
│
├── frontend/                   # React frontend (TypeScript)
│   ├── src/
│   │   ├── routes/             # TanStack Router file-based routes
│   │   │   ├── index.tsx       # Dashboard (/)
│   │   │   ├── pipeline.tsx    # Pipeline management
│   │   │   ├── upload.tsx      # Resume upload
│   │   │   ├── agent.tsx       # AI agent chat
│   │   │   ├── failures.tsx    # Failure tracking
│   │   │   ├── settings.tsx    # Settings page
│   │   │   └── candidates/     # Candidate list + detail
│   │   ├── components/         # Reusable UI components
│   │   ├── lib/
│   │   │   ├── api.ts          # API client (live mode — USE_MOCK=false)
│   │   │   ├── auth.tsx        # AuthProvider, LoginForm, useAuth hook
│   │   │   ├── mockData.ts     # Mock candidate data (dev reference only)
│   │   │   ├── theme.tsx       # ThemeProvider, dark/light mode
│   │   │   └── utils.ts        # cn() and shared helpers
│   │   ├── types/index.ts      # All TypeScript type definitions
│   │   └── pages/              # Page-level components
│   ├── eslint.config.js        # ESLint v9 flat config
│   ├── vite.config.ts          # Vite config with /api proxy
│   └── package.json
│
├── tests/                      # pytest test suite (582 tests)
│   ├── conftest.py             # Fixtures, SQLite JSONB/UUID patches
│   ├── test_auth.py            # 29 auth tests
│   ├── test_candidates.py      # 55 candidate tests
│   ├── test_dashboard.py       # 35 dashboard tests
│   ├── test_health.py          # 14 health tests
│   ├── test_settings.py        # 61 settings tests
│   ├── test_pipeline.py        # 60 pipeline tests
│   ├── test_failures.py        # 101 failure tests
│   ├── test_upload.py          # Upload + SSE progress tests
│   ├── test_agent.py           # AI agent tests
│   ├── test_gdrive_webhook.py  # Google Drive webhook tests
│   ├── test_dedup.py           # Candidate deduplication tests
│   ├── test_rate_limit.py      # Rate limiting tests
│   ├── test_sse_progress.py    # Server-Sent Events progress tests
│   ├── test_api_keys.py        # API key management tests
│   ├── test_event_webhooks.py  # Event webhook tests
│   ├── test_export.py          # Export (JSON/CSV/XLSX) tests
│   ├── test_jobs.py            # Job desk CRUD tests
│   ├── test_search.py          # Semantic + hybrid search tests
│   ├── test_matching.py        # Job-candidate matching tests
│   ├── test_analytics.py       # Analytics & cost tracking tests
│   ├── test_scoring.py         # Dynamic scoring formula tests
│   ├── test_scoring_simulation.py  # Scoring simulation with real data
│   ├── test_e2e_smoke.py       # End-to-end smoke tests
│   └── test_docker_compose.py  # Docker Compose config validation
│
├── credentials/                # Gitignored — place service account JSON here
│   └── README.md               # Setup instructions for credentials
│
├── docs/                       # Documentation
│   ├── DEPLOY.md               # Deployment guide (VPS + CI/CD)
│   ├── PIPELINE_ARCHITECTURE.md # 8-stage pipeline architecture
│   ├── API_DOCUMENTATION.md    # External API reference with security
│   ├── TASKS.md                # Master task tracker
│   ├── CHANGELOG.md            # Chronological change log
│   └── DATABASE_SETUP.md       # PostgreSQL setup guide
│
├── main.py                     # Legacy standalone pipeline runner (v5 CLI)
├── config.py                   # Pipeline configuration (divisions, AI prompts)
├── utils.py                    # Pipeline utilities (rate limiter, cost calc, etc.)
│
├── .env.example                # Environment variable template
├── .github/workflows/
│   └── deploy.yml              # CI/CD: lint → build → test → push image → deploy
├── docker-compose.yml          # Full stack: app + postgres + redis + nginx
├── Dockerfile                  # Multi-stage: Node build + Python runtime
├── nginx/                      # Nginx reverse proxy config + rate limiting
├── requirements.txt            # Python production dependencies
├── requirements-dev.txt        # Dev/test tools (pytest, ruff, basedpyright)
├── pyrightconfig.json          # Type checker configuration
└── .gitignore                  # Comprehensive ignore rules
```

---

## Division Codes Reference

The AI analysis classifies candidates into textile and non-textile divisions:

### Textile Divisions

| Code | Division Name |
|------|-------------|
| `SPG` | Spinning |
| `WVG` | Weaving |
| `DFP` | Dyeing / Finishing / Processing |
| `KNT` | Knitting |
| `GARM` | Garment |
| `GIN` | Ginning |
| `TT` | Technical Textile |
| `MMF` | Man-Made Fibers |
| `OTH` | Others (Textile) |

### Non-Textile / Corporate Divisions

| Code | Division Name |
|------|-------------|
| `ITD` | IT-Digitalwing |
| `HRD` | Human Resources & Development |
| `FIN` | Finance & Accounting |
| `MKT` | Marketing & Communications |
| `OPS` | Operations & Logistics |
| `ENG` | Engineering & Technical |
| `ADM` | Administration & General Affairs |
| `LEG` | Legal & Compliance |
| `SAL` | Sales & Business Development |
| `CSR` | Customer Service & Support |
| `RND` | Research & Development |
| `SCM` | Supply Chain Management |
| `QAS` | Quality Assurance |
| `PRD` | Production & Manufacturing |
| `UNK` | Unknown / Unclassified |

---

## Cost Analysis

The pipeline is designed for cost efficiency at scale:

| Cost Component | Per Resume | Notes |
|---------------|-----------|-------|
| **GPT Extraction & Analysis** | ~$0.010 | GPT-5.4-nano (43-field extraction) |
| **Embedding Generation** | ~$0.00001 | text-embedding-3-small (~6.6 chunks/resume avg) |
| **Total AI Cost per Resume** | **~$0.010** | Combined extraction + analysis + embedding |
| **OCR (scanned docs)** | ~$0.005 | GPT-5.4-nano Vision (only for image-based PDFs) |

### Monthly Estimate (200 resumes)

| Item | Cost |
|------|------|
| OpenAI API (200 resumes) | ~$4.00 |
| VPS Hosting (DigitalOcean/Hetzner) | ~$30.00 |
| Qdrant (self-hosted, included in VPS) | $0 |
| **Total Monthly** | **~$34** |

> The system processes resumes at under **$0.03 each** including all AI services, making it viable for high-volume recruitment operations.

---

## Configuration

### Application Settings

Settings are managed via the `/api/settings` endpoints and stored in-memory (with defaults loaded from environment):

| Setting | Default | Description |
|---------|---------|-------------|
| `AI_MODEL` | `gpt-5.4-nano` | OpenAI model for analysis |
| `EMBEDDING_MODEL` | `text-embedding-3-small` | Embedding model for vectorization |
| `EMBEDDING_DIM` | `1536` | Embedding vector dimensions |
| `PROCESSING_LIMIT` | `0` (unlimited) | Max files per pipeline run |
| `MAX_UPLOAD_SIZE_MB` | `50` | Maximum upload file size |
| `AUTH_REQUIRED` | `true` | Enforce authentication |
| `CORS_ORIGINS` | `http://localhost:5173,...` | Allowed CORS origins |
| `QDRANT_URL` | `http://localhost:6333` | Qdrant vector database URL |
| `QDRANT_COLLECTION_RESUMES` | `resume_embeddings` | Qdrant collection for resume vectors |
| `QDRANT_COLLECTION_JOBS` | `job_desk_embeddings` | Qdrant collection for job desk vectors |

### Division Configuration

Division codes, keywords, and classification rules are configured in `config.py` (~680 lines).

---

## Docker Deployment

### Quick Start with Docker Compose

```path/to/dev/null/bash
# Build and start all services
docker compose up -d --build

# View logs
docker compose logs -f app

# Initialize the database
docker compose exec app python -m backend.db.engine create
docker compose exec app python -m backend.db.seed --create-tables
```

### Services

| Service | Image | Port | Purpose |
|---------|-------|------|---------|
| `app` | Custom (Dockerfile) | 8000 | FastAPI + built frontend |
| `postgres` | postgres:16-alpine | 5432 | Database (internal only) |
| `redis` | redis:7-alpine | 6379 | Caching & task queues (internal only) |
| `nginx` | nginx:1.27-alpine | 80, 443 | Reverse proxy + SSL + rate limiting |
| `certbot` | certbot/certbot | — | SSL certificate management |

> **ℹ️ Qdrant runs as a standalone centralized service** at `/home/syaef/Services/qdrant/docker-compose.yml` on the VPS. It is NOT included in the project's `docker-compose.yml`. The app connects to it via the shared `texcoms-network` Docker network at `http://qdrant:6333` using Docker DNS. This architecture allows multiple projects (e.g., n8n workflows, other microservices) to share the same Qdrant instance.

### VPS Infrastructure

```
VPS Services:
  texcoms-app       ✅ FastAPI + Frontend         :8000
  texcoms-postgres  ✅ PostgreSQL 16              :5432 (internal)
  texcoms-redis     ✅ Redis 7                    :6379 (internal)
  texcoms-nginx     ✅ Nginx Reverse Proxy        :8080/:8443
  qdrant            ✅ Vector DB (standalone)     :6333/:6334
```

### Production URL

The deployment targets: **https://recruitment.syaefulaz.online**

---

## CI/CD Pipeline

The project includes a GitHub Actions workflow (`.github/workflows/deploy.yml`) that:

1. **Lint & Type Check** (`check` job) — TypeScript check, ESLint, frontend build, Ruff lint/format — **all are hard gates** (no `continue-on-error`)
2. **Test Suite** (`test` job) — Runs all **582 pytest tests** in parallel with the check job; uploads `coverage.xml` artifact
3. **Build Docker Image** — Multi-stage build, pushes to GHCR — **only runs if both check AND test pass**
4. **Deploy to VPS** — SSH deployment with docker-compose + `alembic upgrade head`
5. **Post-Deploy Verification** — Health check and API docs verification
6. **Cleanup** — Removes old container images

### Required GitHub Secrets

| Secret | Description |
|--------|-------------|
| `VPS_HOST` | Server hostname/IP |
| `VPS_USER` | SSH username |
| `VPS_SSH_KEY` | SSH private key |
| `VPS_DEPLOY_PATH` | Deployment directory on server |
| `DB_PASSWORD` | PostgreSQL password |
| `REDIS_PASSWORD` | Redis password |
| `OPENAI_API_KEY` | OpenAI API key |
| `AUTH_TOKENS` | Production auth tokens |
| `GDRIVE_WEBHOOK_SECRET` | Webhook verification secret |
| `QDRANT_API_KEY` | Qdrant vector DB authentication key |

---

## Testing

### Run the Test Suite

```path/to/dev/null/bash
# Activate your virtual environment first
# Run all 582 tests
pytest tests/ -v

# Run with verbose output
pytest -v

# Run a specific test file
pytest tests/test_search.py -v
pytest tests/test_matching.py -v

# Run with coverage
pytest --cov=backend --cov-report=html
```

### Test Architecture

- Tests use **SQLite in-memory** with compile rules that map PostgreSQL types:
  - `JSONB` → `JSON`
  - `UUID` → `CHAR(36)`
- Authentication is overridden in test fixtures (no real tokens needed)
- Each test file has its own fixtures for data setup
- Settings store is reset between tests to prevent state leakage

### Test Coverage

| Module | Tests | Status |
|--------|-------|--------|
| Auth + API Keys | 29+ | ✅ Passing |
| Candidates + Dedup | 55+ | ✅ Passing |
| Dashboard | 35 | ✅ Passing |
| Health | 14 | ✅ Passing |
| Settings | 61 | ✅ Passing |
| Pipeline | 60 | ✅ Passing |
| Failures | 101 | ✅ Passing |
| Search (Semantic/Hybrid/RAG) | — | ✅ Passing |
| Matching + Scoring | — | ✅ Passing |
| Jobs | — | ✅ Passing |
| Analytics | — | ✅ Passing |
| Export | — | ✅ Passing |
| Upload + SSE Progress | — | ✅ Passing |
| Agent | — | ✅ Passing |
| Rate Limiting | — | ✅ Passing |
| Webhooks | — | ✅ Passing |
| E2E Smoke | — | ✅ Passing |
| Docker Compose Config | — | ✅ Passing |
| **Total** | **582** | ✅ Passing |

---

## Security Checklist

- [x] Qdrant API key authentication enabled
- [x] Redis password-protected with non-default credentials
- [x] Rate limiting configured (Nginx zones: 30r/s API, 5r/s upload, 10r/m auth)
- [x] Google service account JSON never committed to Git (verified)
- [x] PostgreSQL and Redis NOT exposed to host network (Docker-internal only)
- [ ] Remove `aiautomationgenapi-*.json` from Git history (use `git filter-branch` or BFG)
- [x] Set `AUTH_REQUIRED=true` in production
- [x] Configure strong passwords via `AUTH_USERS` env var
- [x] Use HTTPS for the webhook callback URL
- [x] Set a strong `GDRIVE_WEBHOOK_SECRET`
- [x] Never commit `.env` files (already in `.gitignore`)
- [ ] Rotate API tokens periodically
- [x] Set specific `CORS_ORIGINS` (avoid `*`)

---

## Troubleshooting

### `ECONNREFUSED` errors in frontend console

**Cause:** The backend is not running on port 8000.

**Fix:** Open a separate terminal and start the backend:
```path/to/dev/null/bash
python -m backend.api.main
```

### Frontend shows mock data instead of real data

**Cause:** `USE_MOCK` is set to `true` in `frontend/src/lib/api.ts`.

**Fix:** Edit `frontend/src/lib/api.ts` and change:
```path/to/dev/null/javascript
const USE_MOCK = false;
```

### `ModuleNotFoundError: No module named 'backend'`

**Cause:** Python can't find the backend package.

**Fix:** Run from the project root directory, or set `PYTHONPATH`:
```path/to/dev/null/bash
export PYTHONPATH=/path/to/texcoms-recruitment
```

### Database connection errors

**Cause:** PostgreSQL is not running or credentials are wrong.

**Fix:** Verify PostgreSQL is running and check your `DATABASE_URL`:
```path/to/dev/null/bash
psql postgresql://recruitment:recruitment@localhost:5432/recruitment -c "SELECT 1"
```

### Google Drive webhook not receiving notifications

**Cause:** Callback URL is not HTTPS or not publicly accessible.

**Fix:**
1. Ensure your server has a valid SSL certificate
2. Set `GDRIVE_WEBHOOK_CALLBACK_URL` to your public HTTPS URL
3. Re-register the watch: `POST /api/webhooks/gdrive/register`

### Tests fail with JSONB errors

**Cause:** SQLite compile rules not loaded.

**Fix:** Ensure `tests/conftest.py` is present and contains the JSONB/UUID compile rules. Run tests from the project root:
```path/to/dev/null/bash
pytest tests/ -v
```

---

## Pushing to GitHub

```path/to/dev/null/bash
# Initialize git (if not already)
git init

# Add the remote
git remote add origin https://github.com/SyaefulAxl/texcoms-recruitment.git

# Stage all files
git add .

# Commit
git commit -m "Initial commit: Texcoms Recruitment Pipeline v6.2"

# Push to main branch
git push -u origin main
```

> **⚠️ Before pushing:** Ensure the `.gitignore` is properly excluding:
> - `.env` files (secrets)
> - `aiautomationgenapi-*.json` (service account key)
> - `node_modules/`, `.venv/`, `__pycache__/`
> - `frontend/dist/`, `*.xlsx`, `*.csv`

---

## License & Credits

**Texcoms Recruitment Pipeline v6.2** — IT-Digitalwing Division

- Built with FastAPI, React, SQLAlchemy, Docling, Qdrant, and OpenAI
- Database: PostgreSQL 16 with JSONB and native UUID support
- Vector Search: Qdrant with text-embedding-3-small (1536-dim)
- Deployment: Docker Compose + Nginx + GitHub Actions CI/CD

© 2026 Texcoms IT-Digitalwing Division. All rights reserved.
