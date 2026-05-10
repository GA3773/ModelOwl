# Backend — FastAPI + RAG Pipeline

## Stack
- Python 3.11+, FastAPI, Pydantic v2
- `uv` for dependency management (NOT pip)
- `anthropic` SDK for Claude API calls
- `qdrant-client` for vector DB operations
- `httpx` for external API calls (Jina embeddings, reranker)
- SQLAlchemy 2.0 + asyncpg for PostgreSQL
- Alembic for database migrations
- Surya for OCR, Unstructured for document parsing

## Code Style
- All functions must have type hints (parameters AND return types)
- Use `async def` for all route handlers and I/O-bound operations
- Pydantic models for ALL request/response schemas — never return raw dicts
- Use dependency injection via FastAPI's `Depends()` for services
- Config via pydantic-settings (`app/config.py`), loaded from env vars
- Raise `HTTPException` with structured error detail, never bare exceptions
- Logging: use `structlog` with JSON output, not print statements

## RAG Pipeline Rules
- Embeddings: call Jina API for BGE-M3, returns both dense and sparse vectors
- Store BOTH dense and sparse in Qdrant (named vectors: "dense" and "sparse")
- Retrieval: query Qdrant with both vectors, use RRF (Reciprocal Rank Fusion) for combining
- Reranking: top-k results go through BGE-reranker-v2-m3 via Jina API
- Context assembly: collect reranked chunks + metadata, format for Claude prompt
- Claude call: structured system prompt with pharma QA expert persona + investigation template
- Response parsing: Claude returns structured JSON (enforce via tool_use or response_format)
- Every response must include `source_chunks` array with chunk IDs, page numbers, scores

## File Organization
- `app/api/routes/` — one file per resource (deviations.py, documents.py, investigations.py, trends.py)
- `app/core/` — infrastructure clients (LLM, embeddings, vector store)
- `app/services/` — business logic:
  - `entity_extractor.py` — deviation text → structured entities + severity + investigation type (process_deviation/oos/oot)
  - `targeted_retriever.py` — entities → 7 parallel filtered Qdrant queries (including lab context for OOS/OOT)
  - `lab_investigator.py` — Phase I lab investigation for OOS/OOT (analyst, instrument, method, sample checks)
  - `scope_assessor.py` — batch extension / which other batches are affected
  - `cqa_impact_assessor.py` — CQA/CPP impact table + batch disposition recommendation
  - `trend_analyzer.py` — deviation trending + CAPA effectiveness + OOT stability projection
  - `investigation.py` — main orchestrator with branching: OOS runs Phase I before Phase II
  - `compliance.py` — ALCOA+ compliance flagging
- `app/models/` — Pydantic data models (NOT SQLAlchemy models here)
  - Key models: DeviationEntities, ScopeAssessment, ImpactAssessment, TrendAnalysis, InvestigationReport
- `app/db/` — SQLAlchemy models, session management, migrations
- `app/ingestion/` — document processing pipeline

## Testing
- Use pytest + pytest-asyncio for async tests
- Test files mirror source structure: `app/services/investigation.py` → `tests/test_services/test_investigation.py`
- Use fixtures in `conftest.py` for shared test data (sample deviations, mock chunks, mock retrieval results)
- Mock external APIs (Claude, Jina, Qdrant) in unit tests — never call real APIs in CI
- Integration tests can use real APIs but are marked with `@pytest.mark.integration`
- Key test scenarios for investigation service:
  - Happy path: deviation with all docs available → complete report
  - Missing BMR: deviation with no batch record → report flags evidence gap
  - Equipment deviation: scope assessment finds other affected batches
  - Repeat deviation: trend analyzer detects CAPA effectiveness failure
  - OOS result: CQA impact assessment recommends batch rejection
  - Hallucination check: verify all citations resolve to real chunk IDs

## Common Commands
- `uv run uvicorn app.main:app --reload --port 8000` — dev server
- `uv run pytest -v` — run tests
- `uv run pytest -v -m "not integration"` — unit tests only
- `uv run mypy app/` — type check
- `uv run ruff check app/` — lint
- `uv run ruff format app/` — auto-format
- `uv run alembic upgrade head` — run DB migrations
- `uv run alembic revision --autogenerate -m "description"` — create migration

## Environment Variables (see .env.example)
- `ANTHROPIC_API_KEY` — Claude API key
- `JINA_API_KEY` — Jina AI API key for embeddings + reranker
- `QDRANT_URL` — Qdrant Cloud endpoint
- `QDRANT_API_KEY` — Qdrant Cloud API key
- `DATABASE_URL` — PostgreSQL connection string (Railway provides this)
- `ENVIRONMENT` — "development" | "production"
