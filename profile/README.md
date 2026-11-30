# Trinetra — Indian Political Ontology & Electoral Intelligence Platform

**Trinetra** is a booth-level political intelligence and campaign command platform for Indian assembly constituencies and municipal wards. It ingests electoral rolls, election results, candidate affidavits, welfare/development data, and live news/YouTube sentiment into a unified **PostgreSQL (`pgvector`) + Neo4j Knowledge Graph** backend, powering a **FastAPI** intelligence API and a **Next.js** executive dashboard.

---

## Core Capabilities

- **Booth-Level Intelligence & Maps:** Interactive booth territory/hex maps with risk, sentiment, pain-point, and margin lenses (`client_end/`).
- **Multilingual NLP & Live Signals:** Ingests Google News RSS, YouTube Data API, and local civic sources across English, Hindi, and regional languages (`ingestion/`, `nlp/`, `scripts/scrape/`).
- **Candidate Dossiers (MyNeta):** Affidavit declarations, criminal cases, assets/liabilities, education, and historical election performance.
- **Knowledge Graph & AI Reasoning:** Neo4j ontology (`State → District → AC/Ward → Booth → Candidate/Party/Issue/Narrative`) paired with hybrid SQL + pgvector + Cypher reasoning and ReAct agent tools (`api/reasoning.py`, `graph/`).
- **Campaign & Ground Operations:** Booth grading (`A+` / `A` / `B` / `C`), swing/opportunity targeting, action items, scheme delivery gaps, and ward ground-data tracking.

---

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Frontend** | Next.js (App Router), React, TypeScript, Tailwind CSS, Zustand, Leaflet, Recharts |
| **Backend API** | Python 3.11, FastAPI, Pydantic, Uvicorn, SlowAPI, Prometheus (`/metrics`) |
| **Databases** | PostgreSQL 16 + `pgvector`, PgBouncer, Neo4j 5.x (with APOC) |
| **Orchestration** | Apache Airflow (`dags/`) |
| **AI & NLP** | Gemini (`google-genai`), `sentence-transformers` (`multilingual-e5-small`), `indic-nlp-library` |
| **Infrastructure** | Docker & Docker Compose (`docker-compose.yml`, `docker-compose.vpc.yml`), Nginx |

---

## Repository Structure

```text
Mother-Repo/
├── api/               # FastAPI routers, auth/RBAC, reasoning agent, DB queries
├── analytics/         # Booth grading, metrics, vote targets, narrative & scheme analysis
├── client_end/        # Next.js executive & analyst dashboard
├── config/            # Constituency configs, gazetteers, rules, source catalog
├── dags/              # Airflow DAGs & dynamic state DAG factories
├── data/              # Curated geo outlines, election datasets, news/YT feeds
├── db/                # SQL schema squash & forward migrations
├── deploy/            # Nginx & PgBouncer production configs
├── embeddings/        # Multilingual embedding generation & backfill
├── etl/               # Electoral roll, Form-20, and enrichment ETL pipelines
├── graph/             # Neo4j ontology, loaders, constraints, validators
├── ingestion/         # Scrapers (MyNeta, ECI, GDELT, Telegram, welfare portals)
├── nlp/               # Language detection, entity/geo resolution, sentiment extraction
├── scripts/           # Ops, scraping, diagnostics, and seeding scripts
└── tests/             # Unit & integration test suites
```

---

## Quick Start (Local Development)

### 1. Clone & Configure Environment
```bash
git clone https://github.com/Trinetra-Ontology-Engine/Mother-Repo.git
cd Mother-Repo
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt -r requirements-dev.txt
cp .env.example .env   # Configure POSTGRES_URL, NEO4J_URI, GOOGLE_API_KEY, YOUTUBE_API_KEY
```

### 2. Start Infrastructure (PostgreSQL, Neo4j, Airflow)
```bash
docker-compose up -d
```

### 3. Run Database Migrations
```bash
bash db/migrate.sh
```

### 4. Start Backend API & Frontend
```bash
# Backend (FastAPI on port 8001)
.venv/bin/uvicorn api.main:app --reload --port 8001

# Frontend (Next.js on port 3000)
cd client_end && npm install && npm run dev
```

- **Dashboard:** `http://localhost:3000`
- **API Docs (Swagger):** `http://localhost:8001/docs`
- **Airflow UI:** `http://localhost:8080`

---

## Production Self-Hosting (Docker VPC Stack)

For single-VPS deployment (PostgreSQL + PgBouncer + Neo4j + FastAPI + Next.js + Nginx):

```bash
docker compose -f docker-compose.vpc.yml --profile ui up -d --build
```

---

## Testing

```bash
# Python unit tests
python -m pytest tests/unit/ -v -m "not integration"

# Frontend typecheck & tests
cd client_end && npx tsc --noEmit && npm test
```
