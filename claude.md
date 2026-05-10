# ModelOwl — Deviation Investigation Copilot for Pharma QA

## What This Is
AI-powered deviation investigation assistant for pharmaceutical manufacturers. Ingests deviation logs, CAPA records, SOPs, BMRs, and historical investigation reports. Uses hybrid RAG (BM25 + BGE-M3 dense + reranker) to find similar past deviations, then generates draft investigation reports with root cause analysis, CAPA recommendations, and ALCOA+ compliance flags.

## Architecture
- **Backend:** FastAPI (Python 3.11+), deployed on Railway
- **Frontend:** React 18 + TypeScript + Vite, deployed on Vercel
- **LLM:** Claude API (Anthropic) via `anthropic` Python SDK
- **Embeddings:** BGE-M3 via Jina AI API (or self-hosted)
- **Reranker:** BGE-reranker-v2-m3 via Jina AI API
- **Vector DB:** Qdrant Cloud (dense + sparse vectors in same collection)
- **Database:** PostgreSQL on Railway (metadata, audit logs)
- **OCR:** Surya (for scanned/handwritten pharma docs)
- **Monorepo:** backend/ and frontend/ in same repo

## Tech Stack Rules
- Python: use `uv` for dependency management, not pip
- Always use type hints in Python (strict mypy compliance)
- FastAPI: use Pydantic v2 models for all request/response schemas
- React: functional components + hooks only, no class components
- Styling: Tailwind CSS, no CSS modules or styled-components
- State management: React Query (TanStack Query) for server state, Zustand for client state
- API client: use generated TypeScript types from OpenAPI schema
- All API endpoints return structured JSON with consistent error format
- Environment variables: use `.env` files locally, never commit secrets

## Project Structure
```
modelowl/
├── CLAUDE.md                    # This file
├── README.md
├── .env.example                 # Template for env vars
├── .gitignore
├── backend/
│   ├── CLAUDE.md                # Backend-specific conventions
│   ├── pyproject.toml           # uv/Python project config
│   ├── app/
│   │   ├── main.py              # FastAPI app entry
│   │   ├── config.py            # Settings via pydantic-settings
│   │   ├── api/
│   │   │   ├── routes/          # API route handlers
│   │   │   └── deps.py          # Dependency injection
│   │   ├── core/
│   │   │   ├── llm.py           # Claude API client wrapper
│   │   │   ├── rag.py           # RAG pipeline (retrieve → rerank → generate)
│   │   │   ├── embeddings.py    # BGE-M3 embedding client
│   │   │   ├── reranker.py      # BGE reranker client
│   │   │   └── vectorstore.py   # Qdrant client wrapper
│   │   ├── ingestion/
│   │   │   ├── pipeline.py      # Document ingestion orchestrator
│   │   │   ├── chunker.py       # Section-aware document chunking
│   │   │   ├── ocr.py           # Surya OCR integration
│   │   │   └── parsers/         # Per-format parsers (PDF, DOCX, etc.)
│   │   ├── models/
│   │   │   ├── deviation.py     # Deviation data models
│   │   │   ├── investigation.py # Investigation report models
│   │   │   └── document.py      # Document/chunk models
│   │   └── services/
│   │       ├── entity_extractor.py  # Extract entities + classify severity + detect investigation type
│   │       ├── targeted_retriever.py # Multi-query filtered Qdrant retrieval (7 query groups)
│   │       ├── lab_investigator.py  # Phase I lab investigation (OOS/OOT only)
│   │       ├── scope_assessor.py    # Batch extension / scope assessment
│   │       ├── cqa_impact_assessor.py # CQA/CPP impact + batch disposition
│   │       ├── trend_analyzer.py    # Trend/recurrence + CAPA effectiveness + OOT projection
│   │       ├── investigation.py     # Main orchestrator (branches for OOS Phase I/II)
│   │       └── compliance.py        # ALCOA+ compliance checker
│   └── tests/
│       ├── conftest.py
│       ├── test_rag.py
│       ├── test_ingestion.py
│       └── test_investigation.py
├── frontend/
│   ├── CLAUDE.md                # Frontend-specific conventions
│   ├── package.json
│   ├── tsconfig.json
│   ├── vite.config.ts
│   ├── tailwind.config.ts
│   ├── index.html
│   └── src/
│       ├── App.tsx
│       ├── main.tsx
│       ├── api/                 # API client layer + TanStack Query hooks
│       ├── components/
│       │   ├── ui/              # Primitive UI components
│       │   └── investigation/   # Investigation-specific components
│       │       ├── ShouldVsDid.tsx
│       │       ├── FiveWhyChain.tsx
│       │       ├── FishboneDiagram.tsx
│       │       ├── CqaImpactTable.tsx
│       │       ├── ScopeAssessment.tsx
│       │       ├── BatchDisposition.tsx
│       │       ├── RiskMatrix.tsx
│       │       ├── CapaTable.tsx
│       │       ├── TrendChart.tsx
│       │       ├── AlcoaFlags.tsx
│       │       ├── EvidenceGaps.tsx
│       │       ├── SourceCitation.tsx
│       │       └── HeaderSummary.tsx
│       ├── pages/               # Page-level components
│       ├── hooks/               # Custom React hooks
│       ├── stores/              # Zustand stores
│       ├── types/               # TypeScript types (mirroring backend models)
│       └── lib/                 # Utility functions
└── docs/
    ├── architecture.md          # Detailed architecture docs
    ├── pharma-context.md        # Pharma domain knowledge for Claude Code
    └── api-spec.md              # API specification
```

## Commands
- Backend dev server: `cd backend && uv run uvicorn app.main:app --reload --port 8000`
- Backend tests: `cd backend && uv run pytest -v`
- Backend type check: `cd backend && uv run mypy app/`
- Backend lint: `cd backend && uv run ruff check app/`
- Frontend dev server: `cd frontend && npm run dev`
- Frontend build: `cd frontend && npm run build`
- Frontend type check: `cd frontend && npx tsc --noEmit`
- Frontend lint: `cd frontend && npm run lint`

## Domain Context
This is a pharma manufacturing product. Key terminology:
- **Deviation:** Any departure from approved procedures, specifications, or standards during manufacturing
- **CAPA:** Corrective and Preventive Action — formal process to fix root causes
- **BMR:** Batch Manufacturing Record — the master production document for each batch
- **SOP:** Standard Operating Procedure
- **ALCOA+:** Data integrity framework (Attributable, Legible, Contemporaneous, Original, Accurate, Complete, Consistent, Enduring, Available)
- **21 CFR Part 11:** FDA regulation for electronic records and signatures
- **GAMP 5:** Good Automated Manufacturing Practice — framework for validating computerized systems in pharma
- **483:** FDA Form 483 — inspectional observations issued after an FDA audit
- **OOS:** Out of Specification — test results outside approved limits

For deeper pharma context, see docs/pharma-context.md.

## Git Conventions
- Branch naming: `feat/`, `fix/`, `chore/`, `docs/` prefixes
- Commit messages: conventional commits (feat:, fix:, chore:, docs:, refactor:, test:)
- Never commit `.env`, API keys, or secrets
- Always run tests before committing

## Key Design Decisions
1. **Three investigation types:** Process Deviation (should-vs-did → root cause), OOS (mandatory Phase I lab investigation before Phase II manufacturing investigation), OOT (trend evaluation with stability projection). The pipeline branches based on investigation type detected by entity extraction.
2. **Should-vs-Did investigation methodology:** For process deviations and OOS Phase II, the investigation compares what SHOULD have happened against what DID happen. The gap = root cause. Past similar deviations are supplementary reference, not the primary basis.
3. **OOS Phase I before Phase II:** For OOS, FDA mandates a lab investigation (analyst, instrument, method, sample, calculation) before any manufacturing investigation. If Phase I identifies a lab error (e.g., expired instrument calibration), the investigation closes with lab-specific CAPAs. Phase II only triggers if Phase I is negative or inconclusive.
4. **Entity extraction → multi-query targeted retrieval:** Deviation text is parsed into structured entities, then 7 parallel filtered Qdrant queries retrieve documents by category (SOPs, BMRs, maintenance, environmental, past deviations, batch extension scope, lab context).
5. **9-step audit-ready investigation:** Every investigation covers: (1) containment check, (2) severity classification, (3) scope/batch extension, (4) root cause with 5-Why and Fishbone, (5) CQA/CPP impact assessment, (6) batch disposition recommendation, (7) CAPA with owner/deadline/effectiveness criteria, (8) trend/recurrence analysis with CAPA effectiveness check, (9) regulatory notification flag. Missing any = potential 483.
4. **Hybrid RAG, not pure semantic:** BM25 sparse + BGE-M3 dense + reranker. Pharma docs have exact terminology (product codes, SOP numbers, deviation IDs) that dense-only retrieval misses.
5. **Section-aware chunking:** Pharma documents have rigid structure. Chunks respect section boundaries and carry rich metadata (doc_type, process_area, equipment_id, batch_number, product).
6. **Deterministic rule engine + LLM:** 80% of compliance checks are pure pattern matching. LLM handles 20% nuance.
7. **Every AI output carries provenance:** Source chunk IDs, page numbers, retrieval scores, model version. No provenance = no output. Hallucination firewall validates all citations resolve to real chunks.
8. **"Human error" is never an acceptable root cause.** The system prompt explicitly instructs: always find the systemic cause (training gap, SOP gap, alarm gap, workload issue). This alone differentiates ModelOwl from lazy investigations.
9. **Evidence gaps are a feature, not a bug:** The system explicitly lists what it couldn't find and what the investigator should request. This honesty builds trust with QA heads.
10. **Claude API for demo, Qwen for on-prem:** SaaS demo uses Claude. Customer on-prem deployments swap to Qwen 2.5 72B. Keep the LLM layer abstracted behind an interface.
