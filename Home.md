# HUNTFLOW

HUNTFLOW is a local-first, single-user career workspace for discovering opportunities, preparing tailored application materials, tracking outreach, and running reviewable agent workflows.

The application combines a Next.js 16 web UI, a SQLite data layer, an optional Python Scrapling sidecar, deterministic job normalization, and a configurable LLM provider chain.

## Start here

- [[Getting Started]] — install, configure, and run the workspace.
- [[Architecture]] — understand the web app, database, sidecar, and data flows.
- [[Crawler and Source Policy]] — operate discovery safely and add sources responsibly.
- [[Agent Operations]] — understand agent boundaries, provider routing, memory, and human approval.
- [[Resume Studio]] — compile and inspect LaTeX and Typst resume documents.
- [[Data and Privacy]] — storage, backups, secret handling, and external data flows.
- [[Development and PRs]] — protected-main workflow, required checks, and GHCR images.
- [[Troubleshooting]] — recover from common local, crawler, build, and provider failures.

## Product boundaries

HUNTFLOW is designed for a trusted machine and one operator. It is not a hosted multi-tenant service. Local-first means the primary records live in SQLite and local files; it does not mean that no data leaves the machine.

- LLM prompts and document excerpts may be sent to the selected provider.
- Gmail data leaves the machine when Gmail is connected.
- Screenshots leave the machine only when Cloudinary is configured.
- Agent application workflows prepare or stage actions; external submission requires explicit user confirmation.
- The current settings store is plaintext SQLite. Protect the operating-system account and data directory.

Do not expose the current container directly to the public internet. Hosted deployment requires authentication, authorization, encrypted secrets, tenant isolation, sandboxed document processing, rate limiting, and persistent storage.

## Supported shape

```text
Browser
  -> Next.js App Router and API routes
      -> SQLite database and local files
      -> LLM provider router
      -> optional Scrapling FastAPI sidecar on port 8001
          -> public ATS APIs, feeds, and approved browser-assisted sources
```

## Quick local path

```bash
npm ci
cd scrapling-agent && uv sync --group dev && cd ..
cp .env.example .env
npm run doctor
npm run dev
```

Open `http://localhost:3000`. Start the sidecar separately with `npm run dev:scrapling` when the combined command is not suitable.

## Quality baseline

Before opening a pull request, run the checks applicable to the change. The protected `main` branch requires a reviewed pull request and the exact status checks `CI / Gate` and `Publish Container Images to GHCR`.

```bash
npm run check
npm test
npm run test:sidecar
npm run sources:validate
npm run check:env
```

See [[Development and PRs]] for the full contribution path and merge rules.