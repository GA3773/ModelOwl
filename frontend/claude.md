# Frontend — React + TypeScript + Vite

## Stack
- React 18, TypeScript (strict mode), Vite
- Tailwind CSS for styling
- TanStack Query (React Query) for server state / API calls
- Zustand for client state
- React Router v6 for routing
- Lucide React for icons
- Recharts for trend charts and bar graphs
- react-to-print or @react-pdf/renderer for PDF export

## Code Style
- Functional components only, no class components
- Props interfaces defined above component: `interface DeviationCardProps { ... }`
- Use `const ComponentName = ({ prop1, prop2 }: Props) => { ... }` arrow function syntax
- Export components as named exports, not default exports
- One component per file, filename matches component name (PascalCase.tsx)
- Custom hooks in `src/hooks/`, prefixed with `use` (e.g., `useDeviations.ts`)
- API calls ONLY through TanStack Query hooks in `src/api/` — never fetch directly in components
- TypeScript strict mode — no `any` types, no `@ts-ignore`

## File Organization
- `src/api/` — API client functions + TanStack Query hooks (one file per resource)
- `src/components/` — reusable UI components (buttons, cards, modals, layouts)
- `src/components/ui/` — primitive UI components (shadcn/ui style)
- `src/components/investigation/` — investigation-specific components:
  - `ShouldVsDid.tsx` — two-column comparison with gap highlights
  - `FiveWhyChain.tsx` — vertical 5-Why flow diagram with evidence citations
  - `FishboneDiagram.tsx` — Ishikawa 6M diagram (Man, Machine, Material, Method, Measurement, Environment) rendered as SVG
  - `PhaseOneLabChecklist.tsx` — OOS/OOT Phase I lab investigation checklist table (analyst, instrument, method, sample, calculation, system suitability) with pass/fail/expired status badges
  - `OotTrendProjection.tsx` — Recharts line chart showing stability data points + specification limit line + projected future values as dashed line with projected OOS date highlighted
  - `CqaImpactTable.tsx` — CQA impact table with spec/actual/status columns, color-coded rows
  - `ScopeAssessment.tsx` — batch extension table with distributed-batch alerts
  - `BatchDisposition.tsx` — prominent release/reject/hold badge with rationale
  - `RiskMatrix.tsx` — SOD risk assessment matrix with RPN display
  - `CapaTable.tsx` — CAPA recommendations with owner, timeline, effectiveness criteria
  - `TrendChart.tsx` — Recharts bar chart of deviation counts over 12 months
  - `TrendSummary.tsx` — trend direction, repeat flag, CAPA effectiveness status
  - `AlcoaFlags.tsx` — ALCOA+ findings list, color-coded by severity
  - `RegulatoryNotification.tsx` — FAR/recall alert banner
  - `EvidenceGaps.tsx` — missing evidence table with recommended actions
  - `InvestigationTimeline.tsx` — progress bar showing days elapsed vs deadline
  - `SourceCitation.tsx` — clickable citation badge that opens popover with chunk text, file, page, section
  - `HeaderSummary.tsx` — top-of-report summary with severity, disposition, RPN, trend badges
  - `OperatorStatementInput.tsx` — text area for manually entering operator interview notes
- `src/pages/` — page-level components (one per route)
- `src/hooks/` — custom React hooks
  - `useInvestigation.ts` — TanStack Query hook for POST /investigations + polling
  - `useDocumentUpload.ts` — file upload with progress tracking
  - `useTrends.ts` — hook for GET /trends aggregate data
- `src/stores/` — Zustand stores
  - `investigationStore.ts` — current investigation state, operator statement draft
- `src/types/` — shared TypeScript type definitions
  - `investigation.ts` — InvestigationReport, DeviationEntities, ScopeAssessment, ImpactAssessment, TrendAnalysis types matching backend Pydantic models
- `src/lib/` — utility functions
  - `pdf-export.ts` — investigation report to PDF conversion
  - `severity.ts` — severity color/label helpers

## Design Language
- Professional pharma-industry aesthetic: clean whites, blues (#1e40af primary), structured layouts
- No startup-flashy gradients or emojis
- Dense information display — pharma QA people want data, not whitespace
- Tables and structured views over cards where data is tabular
- Fixed sidebar navigation, content area with breadcrumbs
- All text in Inter or system font stack
- Severity colors: Critical = red-600, Major = amber-500, Minor = green-600
- Disposition colors: Release = green-600, Reject = red-600, Hold = amber-500
- Source citations rendered as small blue clickable badges inline with text

## Key Pages
- `/` — Dashboard: recent investigations, open deviations, trend summary chart, aging investigations approaching deadline, CAPA effectiveness alerts
- `/investigate` — New investigation: deviation input form + optional operator statement + results display (12 scrollable sections, not tabs)
- `/investigate/:id` — Saved investigation detail view (same layout as results, but read-only with "Add Evidence & Re-generate" option)
- `/deviations` — Deviation history list with search, filters (by product, equipment, severity, date range, status), and sortable columns
- `/deviations/:id` — Single deviation detail + linked investigation
- `/documents` — Document library: list of all ingested documents with doc_type, chunk count, ingestion status, and "re-ingest" option
- `/upload` — Document upload: drag-and-drop zone, doc_type selector, ingestion progress tracker with per-file status
- `/trends` — Trend dashboard: deviation counts over time by category/equipment/product, CAPA effectiveness rates, repeat deviation rates

## Key UX Patterns
- Investigation results are ONE scrollable document, not hidden behind tabs. Auditors and QA heads want to see everything at once, not click through tabs to find what they need.
- Every source citation is a clickable blue badge. Clicking opens a popover showing: chunk text (the actual evidence), source file name, page number, section title. This is the #1 trust-builder.
- "Evidence Gaps" section is always visible, never hidden. Showing what the system doesn't know builds more trust than pretending it knows everything.
- Operator statement input can be added after initial generation. The UI shows a callout: "Operator interview not yet conducted. Add statement and re-generate for a more complete analysis."
- Investigation timeline progress bar turns amber at 75% elapsed and red at 90%. Never let an investigation silently age past its deadline.

## Common Commands
- `npm run dev` — Vite dev server (port 5173)
- `npm run build` — production build
- `npm run preview` — preview production build
- `npx tsc --noEmit` — type check
- `npm run lint` — ESLint
