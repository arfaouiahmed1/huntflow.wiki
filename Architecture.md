# Architecture

## System context

HUNTFLOW has a browser-first UI and a local server boundary. Browser code talks to Next.js route handlers under `/api/*`; route handlers own persistence and provider orchestration.

```mermaid
flowchart LR
  U[Job seeker browser] --> SPA[Next.js App Router UI]
  SPA --> API[Next.js API route handlers]
  API --> DB[(SQLite DatabaseSync\nWAL + foreign keys)]
  API --> LLM[LLM provider router]
  API --> SIDE[Scrapling FastAPI sidecar\noptional :8001]
  SIDE --> SOURCES[ATS APIs, open feeds,\napproved browser-assisted sources]
  API --> MAIL[IMAP / SMTP / Gmail OAuth]
  API --> PDF[LaTeX and Typst renderers]
```

## Runtime components

### Web application

- `src/app/(app)/` contains the authenticated-shaped local workspace routes and client screens.
- `src/app/api/` contains route handlers for data, jobs, crawler operations, resume compilation, LLM calls, mail, vault, LinkedIn, and agent actions.
- `src/context/AppContext.tsx` is the client data hub for hydration, optimistic updates, and shared actions.
- `src/components/` contains domain components and design-system primitives.
- `src/lib/` contains persistence, provider routing, normalization, rendering, security helpers, and shared utilities.

The application is a Next.js standalone build. It uses React 19, TypeScript strict mode, Tailwind 4, and the `@/*` alias mapped to `src/*`.

### Database

`src/lib/db.ts` owns the schema, idempotent migrations, repositories, seed data, export/import, and reset behavior. The default database path is `data/huntflow.db`; `HUNTFLOW_DATA_DIR` and `HUNTFLOW_DB_PATH` can override it.

SQLite is configured with:

- WAL journaling for concurrent readers.
- Foreign-key enforcement.
- A five-second busy timeout.
- A single local data volume in container deployments.

Important table groups:

| Group | Tables | Purpose |
| --- | --- | --- |
| Jobs | `jobs`, `job_source_edges` | Canonical opportunities and provenance. |
| Crawler | `crawler_sources`, `crawler_source_state`, `crawler_runs`, `crawler_jobs_staging` | Source catalog, health, incremental sync, and staging. |
| People and outreach | `contacts`, `emails`, `interviews`, `reminders` | Relationship and application follow-up records. |
| Documents | `vault_docs`, `vault_chunks`, `resume_docs` | Uploaded knowledge and generated resume documents. |
| Agents | `agent_state`, `agent_run_history`, `agent_checkpoints`, `agent_checkpoint_writes` | Durable workflow state and audit history. |
| Settings and usage | `settings`, `meta`, `usage_log`, `notifications` | Local configuration, seed state, cost ledger, and UI notifications. |

Migrations add columns idempotently so existing local databases can upgrade in place. Back up before destructive operations.

### LLM router

`src/lib/llm/router.ts` is the funnel for completion and embedding calls. Provider selection combines the database chain, environment configuration, legacy settings, and a default provider entry. Eligibility checks include enabled state, key availability, JSON-mode support, and cooldown state.

Failures are classified and can move to the next provider. Rate-limit and timeout paths use bounded retries; exhausted chains record usage and surface an actionable error. Deterministic heuristics and local embeddings keep selected workflows useful without a remote provider, but chat workflows still require a compatible configured model.

### Scrapling sidecar

The optional sidecar is a separate FastAPI service under `scrapling-agent/`. It runs on port 8001 and is managed with `uv`.

- The web app calls the sidecar through `SCRAPLING_AGENT_URL`.
- When `HUNTFLOW_AGENT_TOKEN` is configured, requests require `X-Huntflow-Token`.
- The sidecar owns browser-assisted crawling, screenshots, LinkedIn session work, and application staging.
- Sidecar run artifacts live in `.agent_runs/` or the named `huntflow-agent-runs` volume.
- Cloudinary is optional external screenshot storage.

## Data-flow rules

1. Deterministic extraction runs before LLM enrichment.
2. Canonical jobs retain every known source edge.
3. Failed or partial source syncs never close jobs.
4. External actions remain visibly distinct from analysis and drafting.
5. User-controlled document text is escaped before LaTeX or Typst output.
6. API boundaries return structured JSON errors rather than leaking parser exceptions.

## Container shape

The source Compose file builds the images locally. `docker-compose.images.yml` pulls the published GHCR images:

- `ghcr.io/arfaouiahmed1/huntflow-web:main`
- `ghcr.io/arfaouiahmed1/huntflow-agent:main`

Both Compose files bind ports to loopback. The web service uses `huntflow-data`; the optional sidecar uses `huntflow-agent-runs`.