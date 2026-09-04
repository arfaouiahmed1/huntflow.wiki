# Frequently Asked Questions

## What is HUNTFLOW?

A local-first, single-user career workspace: job discovery across public sources, tailored resumes and outreach, application tracking, and reviewable agent workflows. See [[Home]] and [[Architecture]].

## Is it a hosted service or multi-user app?

Neither. It runs on your machine for one operator. There is no authentication, tenant isolation, or encrypted secret storage. Do not expose it to the public internet; see [[Data and Privacy]].

## What do I need to run it?

Node.js `>=22 <23`, npm 10+, Python 3.10+, `uv` 0.4+, and a local TeX Live install for source-build PDF compiles. Docker Desktop only for the container path. Full steps: [[Getting Started]].

## How do I start it?

```bash
npm ci
cd scrapling-agent && uv sync --group dev && cd ..
cp .env.example .env
npm run doctor
npm run dev
```

Open `http://localhost:3000`. Run the sidecar separately with `npm run dev:scrapling` when needed.

## What is the Python sidecar and do I need it?

The optional Scrapling FastAPI service on port 8001 handles browser-assisted crawling, screenshots, LinkedIn sessions, and application staging. Without it, supported scrape paths fall back to a built-in extractor, but browser-assisted runs fail safely. Enable it with the `agent` Compose profile and a shared `HUNTFLOW_AGENT_TOKEN`.

## How does job discovery work?

Demand-driven: you search, the crawler queries registered sources, normalizes deterministically, deduplicates into canonical jobs, ranks them, and stores provenance. Details and channel policies: [[Crawler and Source Policy]].

## Why did my crawl return zero roles?

Usually over-narrow facets, disabled sources, or a source failure — not necessarily an empty market. Work through the checklist in [[Troubleshooting]]: check source health, retry one source, verify the sidecar and token.

## Which sources are supported?

Direct ATS (Greenhouse, Lever, Ashby, SmartRecruiters, Personio), open aggregators (Arbeitnow, Jobicy, Remotive, Himalayas, ReliefWeb), regional portals (disabled until canary-approved), community hiring threads, and manual-only directories. The registry is `scrapling-agent/sources.json`.

## Can I add a new job source?

Yes, if it is a public ATS API, open RSS/XML feed, or terms-approved. You must document the endpoint, terms URL, rate limits, response shape, attribution fields, and add a contract test. Never add authenticated scraping or CAPTCHA/WAF bypasses.

## How do LLM providers work?

`src/lib/llm/router.ts` routes every call across your configured chain (DB settings, env keys, legacy settings, default). Failures rotate providers; rate limits retry with backoff. Chat needs a compatible configured model, but heuristics and local embeddings keep parts working offline. See [[Agent Operations]].

## Will my data be sent to third parties?

Only through integrations you enable: prompts and excerpts go to the selected LLM, Gmail data to Google when connected, screenshots to Cloudinary only when configured. Provider keys live as plaintext SQLite — protect the machine and data directory. Full inventory: [[Data and Privacy]].

## How do Resume Studio engines differ?

LaTeX compiles via the local TeX toolchain or container image; Typst renders fast with zero dependencies through `renderTypstResume(templateId, content)`. Both escape user text; Source Inspector shows the active engine's source. Workflow: [[Resume Studio]].

## PDF preview fails — what now?

Check the compiler binary, inspect the generated source at the reported line, and use the HTML fallback while fixing the toolchain. Steps: [[Troubleshooting]].

## How do I run with Docker?

From source: `cp .env.docker.example .env && docker compose up --build` (add `--profile agent` for the sidecar). Or pull hosted-built images: `docker compose -f docker-compose.images.yml --profile agent pull && ... up -d`. Ports are loopback-only; data lives in named volumes. See [[Getting Started]].

## Where are the container images built?

GitHub Actions builds `ghcr.io/arfaouiahmed1/huntflow-web:main` and `huntflow-agent:main` (plus SHA tags) on `main` pushes. PRs build without publishing.

## How do I contribute?

Branch `feat/*` from `main`, open a PR with summary and exact verification evidence, keep `CI / Gate` and `Publish Container Images to GHCR` green, get a review, merge via rebase. Full contract: [[Development and PRs]].

## What checks must pass before merge?

`npm run check`, `npm test`, sidecar `ruff` + `pytest`, `sources:validate`, `check:env`, the Next.js production build, and the container image builds — enforced by branch protection on `main`.

## Where is my data stored?

SQLite at `data/huntflow.db` (override with `HUNTFLOW_DATA_DIR` / `HUNTFLOW_DB_PATH`), vault files alongside, sidecar runs in `.agent_runs/`. In Docker: `huntflow-data` and `huntflow-agent-runs` volumes. `docker compose down -v` deletes them.

## How do I back up or restore?

Export from Settings → Data before destructive operations, store backups outside the repo, and validate restores on a disposable copy first.

## I found a bug — what should I include in the report?

Route or command, redacted reproduction input, expected vs observed behavior, HTTP status or run ID, checks already run, and whether the sidecar, provider, compiler, or container was involved.
