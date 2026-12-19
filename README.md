<div align="center">

# FindJob.lat

**ES:** Agregador de empleo en LATAM con búsqueda y matching semántico de CVs impulsado por IA.<br />
**EN:** AI-powered LATAM job aggregator with semantic search, embeddings, and CV-to-job matching.

<p>
  <a href="https://findjob.lat">
    <img src="https://img.shields.io/badge/Live_Demo-findjob.lat-00ff88?style=for-the-badge&labelColor=0a0a0f" alt="Live Demo — findjob.lat" />
  </a>
  <img src="https://img.shields.io/badge/Python-3.11%2B-00f0ff?style=for-the-badge&logo=python&logoColor=00f0ff&labelColor=0a0a0f" alt="Python 3.11+" />
  <img src="https://img.shields.io/badge/FastAPI-Backend-00ff88?style=for-the-badge&logo=fastapi&logoColor=00ff88&labelColor=0a0a0f" alt="FastAPI" />
  <img src="https://img.shields.io/badge/pgvector-PostgreSQL_16-00f0ff?style=for-the-badge&logo=postgresql&logoColor=00f0ff&labelColor=0a0a0f" alt="pgvector" />
  <img src="https://img.shields.io/badge/Next.js_15-Frontend-f0f0f5?style=for-the-badge&logo=nextdotjs&logoColor=f0f0f5&labelColor=0a0a0f" alt="Next.js 15" />
</p>

<p>
  <img src="https://img.shields.io/badge/14%2C149%2B-Active_Job_Postings-00f0ff?style=flat-square&labelColor=12121a" alt="14,149+ active postings" />
  <img src="https://img.shields.io/badge/3%2C625%2B-Companies_Indexed-a855f7?style=flat-square&labelColor=12121a" alt="3,625+ companies" />
  <img src="https://img.shields.io/badge/7_Portals-LATAM_Scrapers-00ff88?style=flat-square&labelColor=12121a" alt="7 LATAM portals" />
</p>

</div>

---

## `// overview · descripción`

- **ES:** FindJob.lat centraliza ofertas laborales de 7 portales de LATAM (Computrabajo, Bumeran, Remote OK, ZonaJobs y otros), genera embeddings vectoriales de forma asíncrona con Celery + Redis y permite hacer matching semántico entre el CV del usuario y las vacantes usando **pgvector** y la **API de Gemini**. Además incluye reputación de empresas y alertas comunitarias.
- **EN:** FindJob.lat aggregates job listings from 7 LATAM portals (Computrabajo, Bumeran, Remote OK, ZonaJobs, and more), generates vector embeddings asynchronously with Celery + Redis, and matches candidate CVs against postings using **pgvector** and the **Gemini API**. It also tracks company reputation scores and community red flags.

## `// key features · funcionalidades`

- **Semantic Search & CV Matching / Búsqueda semántica y matching de CV:** Vector embeddings stored in PostgreSQL (`pgvector`) + Gemini API fit analysis with PDF CV parsing (`pypdf`).
- **Automated Scraping Pipeline / Pipeline de scraping:** Multi-portal ingestion and normalization using `Playwright`, `httpx`, `BeautifulSoup4`, and `Celery` workers.
- **Company Reputation & Community Signals / Reputación de empresas:** Karma-based reporting, company warnings, and crowd verification.
- **Authentication & API / Autenticación y API:** Async REST API with FastAPI, JWT auth (`python-jose` / `bcrypt`), Google OAuth, and OpenAPI docs.
- **Modern Frontend / Interfaz web:** Next.js 15, React 19, Tailwind CSS, and Recharts dashboards inside `frontend/`.

## `// tech stack`

| Layer | Technologies |
| :--- | :--- |
| **Backend API** | Python 3.11+, FastAPI, Uvicorn, SQLAlchemy (asyncio), asyncpg, Alembic, Pydantic v2 |
| **AI & Vector Search** | PostgreSQL 16 + `pgvector`, Google Gemini API (`google-genai`), `pypdf` |
| **Async Jobs & Scraping** | Celery, Redis 7, Playwright, httpx, BeautifulSoup4, lxml |
| **Frontend** | Next.js 15, React 19, TypeScript, Tailwind CSS, Recharts, Lucide React |
| **Infra & Tooling** | Docker Compose, Ruff, Mypy, Pytest, structlog |

## `// quick start · instalación`

```bash
# 1. Start PostgreSQL (pgvector) & Redis
docker compose up -d

# 2. Create virtual environment & install backend dependencies
python -m venv .venv && source .venv/bin/activate
pip install -e ".[dev]"

# 3. Configure environment variables
cp .env.example .env

# 4. Run database migrations
alembic upgrade head

# 5. Start the frontend (optional)
cd frontend && npm install && npm run dev
```

---

<div align="center">
  <sub>Built by <a href="https://jzepoldev.com">Juan Manuel López Garcias</a> · Live at <a href="https://findjob.lat">findjob.lat</a></sub>
</div>
