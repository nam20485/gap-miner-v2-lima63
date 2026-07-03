# Gap Mining Platform — Technology Stack

> Source of truth: `plan_docs/development-plan.md` §3 (Technology Stack). Do not deviate from the
> versions listed here. All package versions are centralized via Central Package Management
> (`Directory.Packages.props`) — see `development-plan.md` §6, T-0.1.

**Status:** Planning
**Last updated:** 2026-07-03

---

## 1. Core Technology Stack (Exact Versions)

| Component | Technology | Version |
|---|---|---|
| Runtime | .NET SDK | 8.0.x (LTS) |
| Orchestration | .NET Aspire | 8.2.x |
| Web UI | Blazor Web App (Interactive Server) | 8.0 |
| API | ASP.NET Core Minimal API | 8.0 |
| Database | PostgreSQL | 16.x |
| Vector Extension | pgvector | 0.7.x |
| ORM | Entity Framework Core | 8.0.x |
| Queue / Cache | Redis (StackExchange.Redis) | 7.x |
| Job Scheduling | Hangfire | 1.8.x |
| AI Orchestration | Microsoft.SemanticKernel | 1.20.x |
| LLM Provider | Azure OpenAI (GPT-4o) **or** Anthropic Claude 3.5 Sonnet | Latest stable |
| Embeddings | `text-embedding-3-large` (OpenAI) or `voyage-3` | Latest stable |
| Scraping | Apify API | v2 REST |
| HTTP Client | Refit | 7.x |
| Validation | FluentValidation | 11.x |
| Testing | xUnit + NSubstitute + Testcontainers | Latest stable |
| Code Quality | SonarAnalyzer.CSharp + StyleCop.Analyzers | Latest stable |

---

## 2. NuGet Package Versions (Central Package Management)

The following pinned package versions are declared once in `Directory.Packages.props` (Central
Package Management) and referenced by `PackageReference` (without `Version`) across the 9 source
projects. **Agents MUST NOT invent or float versions** (development-plan.md R2).

| Package | Version | Used by |
|---|---|---|
| `Aspire.Hosting` | 8.2.2 | AppHost |
| `Aspire.Hosting.PostgreSQL` | 8.2.2 | AppHost |
| `Aspire.Hosting.Redis` | 8.2.2 | AppHost |
| `Microsoft.SemanticKernel` | 1.20.0 | AIWorker, Infrastructure |
| `Npgsql.EntityFrameworkCore.PostgreSQL` | 8.0.10 | Infrastructure |
| `Pgvector.EntityFrameworkCore` | 0.2.0 | Infrastructure |
| `Hangfire.Core` | 1.8.14 | ScraperWorker, AIWorker |
| `Refit.HttpClientFactory` | 7.2.1 | Infrastructure |
| `FluentValidation` | 11.10.0 | Application, Api |

> Additional runtime/platform packages (EF Core design-time, OpenTelemetry exporters via Aspire
> ServiceDefaults, Swashbuckle/OpenAPI, MudBlazor or Radzen.Blazor for the dashboard,
> Blazor-ApexCharts/AntDesign.Charts for the Opportunity Matrix, Polly for resilient HTTP,
> Serilog for structured logging, StackExchange.Redis) are pinned to the latest stable releases
> compatible with the .NET 8.0.x SDK at bootstrap time (T-0.1) and locked thereafter.

---

## 3. Solution-Wide MSBuild Configuration

Enforced via `Directory.Build.props` (development-plan.md §6, T-0.1):

- .NET SDK pinned in `global.json` to `8.0.x` with `rollForward: latestFeature`.
- `<TreatWarningsAsErrors>true</TreatWarningsAsErrors>`.
- Nullable reference types enabled.
- Implicit usings enabled.
- `.editorconfig`: file-scoped namespaces, 4-space indentation, CRLF line endings.

---

## 4. External Services & Providers

| Service | Purpose | Provisioning |
|---|---|---|
| PostgreSQL 16 + pgvector 0.7 | Primary data store + vector similarity | Aspire `AddPostgres`, image `pgvector/pgvector:pg16` |
| Redis 7 | Job queue (FIFO lists) + cache | Aspire `AddRedis` |
| Apify v2 API | Marketplace review scraping | Bearer token via `IConfiguration["Apify:Token"]` |
| Azure OpenAI / Anthropic | LLM chat completion + embeddings | Provider switch via `IConfiguration["AI:Provider"]` |

---

## 5. Secrets Handling (R5)

- Secrets NEVER in `appsettings.json`. Sourced from environment variables / Aspire secret
  parameters / `IConfiguration`.
- Serilog configuration scrubs `*Password*`, `*Token*`, `*Key*` properties (§14).
