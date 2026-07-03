# Gap Mining Platform — Architecture

> Source of truth: `plan_docs/development-plan.md` (§1 Strategic Context, §2 Agent Operating
> Principles, §4 Repository Layout, §5 Naming & Code Conventions, §9–§12 component responsibilities,
> §16 Parallel Execution Map). This document is the high-level architecture reference for the
> `create-app-plan` workflow. It documents the PLAN for structure only — no directories/files are
> created in this (planning) assignment.

**Status:** Planning
**Last updated:** 2026-07-03

---

## 1. Mission

The Gap Mining Platform is an **internal intelligence engine** — not a customer-facing product.
Its sole mission (development-plan.md §1):

1. Scrape 1–3 star reviews of competitor apps from digital marketplaces (Shopify App Store, Chrome
   Web Store, G2, Apple App Store).
2. Cluster and analyze negative reviews with LLMs to identify **substantial, monetizable feature
   gaps**.
3. Surface ranked opportunities via an internal Blazor dashboard for human strategic review.

> The platform does NOT build, ship, or monetize micro-SaaS applications. That is a downstream
> activity governed by the strategic feasibility document.

---

## 2. System Architecture (High-Level)

A distributed .NET Aspire application composed of a shared orchestrator, two background workers, a
gateway API, and a Blazor dashboard, all backed by PostgreSQL (with pgvector) and Redis.

```
                       ┌───────────────────────────┐
                       │   GapMiner.AppHost        │  Aspire orchestrator
                       │   (Postgres + pgvector,   │  (dev-run entry point,
                       │    Redis, project refs)   │   dashboard :18888)
                       └─────────────┬─────────────┘
              ┌──────────────────────┼──────────────────────┐
              │                      │                      │
   ┌──────────▼─────────┐ ┌──────────▼─────────┐ ┌──────────▼─────────┐
   │ GapMiner.Api       │ │ GapMiner.Web       │ │ Background Workers │
   │ Minimal API gateway│ │ Blazor Server UI   │ │  • ScraperWorker   │
   │ /api/v1/{targets,  │ │ Dashboard, Targets,│ │  • AIWorker         │
   │  gaps, jobs}       │ │ Jobs, Matrix       │ │                     │
   └──────────┬─────────┘ └──────────┬─────────┘ └──────────┬─────────┘
              │                      │                      │
              └──────────────────────┼──────────────────────┘
                                     │
          ┌──────────────────────────┴──────────────────────────┐
          │             GapMiner.Application + Domain           │
          │   Commands / Queries / DTOs  +  Pure entities       │
          └──────────────────────────┬──────────────────────────┘
                                     │
          ┌──────────────────────────┴──────────────────────────┐
          │            GapMiner.Infrastructure                   │
          │  Persistence (EF) │ Queueing (Redis) │ Scraping      │
          │                   │                  │ (Apify/Refit) │
          │                   │                  │ AI (Semantic  │
          │                   │                  │  Kernel)      │
          └──────┬───────────────────────┬───────┴───────────────┘
                 │                       │
        ┌────────▼────────┐     ┌────────▼────────┐
        │ PostgreSQL 16   │     │ Redis 7          │
        │ + pgvector 0.7  │     │ (job queues)     │
        └─────────────────┘     └──────────────────┘
```

External dependencies: Apify v2 API (scraping), Azure OpenAI / Anthropic (LLM + embeddings).

---

## 3. Core Components

### 3.1 `GapMiner.AppHost` — Aspire Orchestrator (T-0.2)
- Declares infrastructure resources: PostgreSQL (with pgvector extension) + Redis, with data
  volumes.
- Declares project references for Api, Web, ScraperWorker, AIWorker, wiring connection strings
  via `.WithReference(...)`.
- Launches Aspire dashboard on `https://localhost:18888`; connection strings reachable in
  downstream projects through `IConfiguration`.

### 3.2 `GapMiner.ServiceDefaults` — Shared Defaults (T-0.3)
- OpenTelemetry tracing + logging + health checks (`/health`, `/alive`).
- All downstream projects call `builder.AddServiceDefaults()`.

### 3.3 `GapMiner.Domain` — Pure Domain Layer (T-1.1)
- Pure entities, no EF dependencies. Entities: `CompetitorTarget`, `Review`, `FeatureGap`.
- Value object: `SeverityScore` (range [1.0, 10.0] enforced via factory).
- Enum: `MarketplaceKind` (ShopifyAppStore, ChromeWebStore, AppleAppStore, G2).
- Immutable where possible (init-only setters); `record` for DTOs, `class` for EF entities.

### 3.4 `GapMiner.Infrastructure` — Persistence + Integrations
- **Persistence** (T-1.2, T-1.3): `GapMinerDbContext`, `IEntityTypeConfiguration` classes,
  `pgvector` extension (`vector(3072)` for `Review.Embedding`), migrations, repositories
  (`ICompetitorTargetRepository`, `IReviewRepository` with `BulkInsertIgnoreDuplicatesAsync`,
  `IFeatureGapRepository`).
- **Queueing** (T-1.4): generic `IJobQueue<TCommand>` over Redis lists (FIFO `RPUSH`/`LPOP`,
  blocking `BRPOP`-style polling), JSON serialization.
- **Scraping** (T-2.1, T-2.2): `IApifyClient` Refit interface + `ApifyClient`; marketplace actor
  registry mapping `MarketplaceKind` → Apify Actor ID + field mapping.
- **AI** (T-3.1, T-3.3, T-3.4): `SemanticKernelGapAnalyzer`, semantic clustering (pgvector KNN +
  k-means), map-reduce gap analysis, prompt library stored as `.txt` resources.

### 3.5 `GapMiner.Application` — Use Cases
- Commands: `IngestTarget`, `RunScraper`, `AnalyzeReviews`.
- Queries: `GetFeatureGaps`.
- DTOs.

### 3.6 `GapMiner.Api` — Minimal API Gateway (T-4.1)
- Endpoints: `POST/GET /api/v1/targets`, `GET /api/v1/targets/{id}`,
  `POST /api/v1/targets/{id}/reanalyze`, `GET /api/v1/gaps` (sortable/filterable),
  `GET /api/v1/jobs` (Hangfire history), `/health`, `/alive`.
- Swagger/OpenAPI via Swashbuckle; FluentValidation; consistent `ProblemDetails` error shape.

### 3.7 `GapMiner.ScraperWorker` — Background Scraper (T-2.3)
- `ScrapeReviewsJob` (Hangfire): dequeue → resolve actor → trigger Apify → poll → download →
  map → bulk-insert (idempotent) → enqueue analysis command → update `LastScrapedAt`.

### 3.8 `GapMiner.AIWorker` — Background Intelligence (T-3.2, T-3.4)
- `EmbedReviewsJob`: batch-embed unembedded reviews (≤100/API call), store 3072-dim vectors.
- `AnalyzeGapsJob`: map-reduce over clusters → ranked `FeatureGap` records (strict JSON schema,
  retry-once on validation failure, dead-letter on second failure).

### 3.9 `GapMiner.Web` — Blazor Dashboard (T-5.1–T-5.4)
- Interactive Server render mode; sidebar nav (Dashboard, Targets, Jobs, Opportunity Matrix).
- Component library: MudBlazor or Radzen.Blazor.
- Pages: `Targets` (CRUD + status badges), `Jobs` (live Hangfire view), `OpportunityMatrix`
  (scatter Severity×Frequency via Blazor-ApexCharts/AntDesign.Charts, CSV export).

---

## 4. Repository Layout (Planned)

Exact structure from development-plan.md §4. Documented here as the PLAN; actual creation happens
in the `create-application-foundation` / `create-application-structure` assignments.

```
GapMiner/
├── GapMiner.sln
├── Directory.Build.props        # shared MSBuild props
├── Directory.Packages.props     # Central Package Management
├── .editorconfig
├── global.json                  # pinned SDK
├── README.md
├── src/
│   ├── GapMiner.AppHost/        # Aspire orchestrator
│   ├── GapMiner.ServiceDefaults/# shared Aspire defaults
│   ├── GapMiner.Domain/         # pure entities (Entities/ ValueObjects/ Enums/)
│   ├── GapMiner.Infrastructure/ # Persistence/ Queueing/ Scraping/ AI/
│   ├── GapMiner.Application/    # Commands/ Queries/ DTOs/
│   ├── GapMiner.Api/            # Minimal API (Endpoints/ Middleware/)
│   ├── GapMiner.ScraperWorker/  # Jobs/ScrapeReviewsJob
│   ├── GapMiner.AIWorker/       # Jobs/EmbedReviewsJob, AnalyzeGapsJob
│   └── GapMiner.Web/            # Blazor (Components/Pages/, wwwroot/)
├── tests/
│   ├── GapMiner.Domain.Tests/
│   ├── GapMiner.Infrastructure.Tests/
│   ├── GapMiner.Application.Tests/
│   ├── GapMiner.Api.Tests/
│   └── GapMiner.Integration.Tests/   # end-to-end with Testcontainers
└── docs/
    ├── prompts/                 # version-controlled prompt library
    └── adr/                     # Architecture Decision Records
```

**9 source projects + 5 test projects** (development-plan.md §4).

---

## 5. Naming & Code Conventions (development-plan.md §5)

| Element | Convention | Example |
|---|---|---|
| Namespace | `GapMiner.{Layer}.{Feature}` | `GapMiner.Infrastructure.Persistence` |
| Entity class | PascalCase, singular | `CompetitorTarget` |
| Repository | `I{Entity}Repository` / `{Entity}Repository` | `ICompetitorTargetRepository` |
| Command | `{Verb}{Noun}Command` | `IngestTargetCommand` |
| Command Handler | `{Verb}{Noun}Handler` | `IngestTargetHandler` |
| Endpoint route | kebab-case, plural nouns | `/api/v1/targets` |
| Database column | snake_case (EF mapping) | `marketplace_url` |
| Redis queue key | `gapminer:{domain}:{action}` | `gapminer:scrape:pending` |

### Agent Operating Principles (§2.1)
- R1 Stay in scope; R2 no invented versions; R3 XML docs + unit tests on every public method;
  R4 `CancellationToken` on all async I/O; R5 no hardcoded secrets; R6 record DTOs / class
  entities / interface contracts; R7 Conventional Commits; R8 stop-and-ask on ambiguity.

---

## 6. Key Design Decisions

1. **Internal tool, not a product.** No end-user monetization logic in this codebase.
2. **Map-Reduce intelligence pipeline.** Per-cluster LLM extraction (`MapReviewsPrompt.txt`) →
   cross-cluster dedup + ranking (`ReduceGapsPrompt.txt`) → strict JSON schema validation.
3. **Idempotency everywhere.** Unique composite index on
   `Review(CompetitorTargetId, SourceReviewId)` + `ON CONFLICT DO NOTHING`; re-scrape and
   re-analyze must never duplicate records.
4. **pgvector in-process.** Semantic similarity stays in Postgres (KNN with `<=>` cosine) — no
   separate vector DB.
5. **Queues over direct calls.** Workers communicate via Redis FIFO queues, enabling independent
   scaling and resumability.
6. **Prompts as files.** LLM prompts stored as `.txt` (EmbeddedResource/`IConfiguration`), never
   inline strings (development-plan.md §13, §17).
7. **Test-driven Definition of Done.** Zero warnings, ≥80% coverage on Application/Infrastructure,
   integration tests via Testcontainers (§15, §17).

---

## 7. Parallel Execution Map (development-plan.md §16)

- **Gate 1 (Day 8):** Group A (Data: T-0.1→T-1.3), Group B (Queue: T-0.1→T-1.4), Group C (AI
  Setup: T-0.3→T-3.1) merge.
- **Gate 2 (Day 22):** Group D (Scrape: T-2.1→T-2.3), Group E (Analyze: T-3.1→T-3.4) merge.
- **Gate 3 (Day 28):** Group F (API: T-4.1), Group G (UI: T-5.1→T-5.4) merge → T-6.x hardening.

See `development-plan.md` §6–§12 for the full 7-phase, 16-task breakdown (Phase 0 → Phase 6).
