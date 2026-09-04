# Getting Started

## Prerequisites

- Node.js `>=22 <23`.
- npm 10 or newer.
- Python 3.10 or newer.
- `uv` 0.4 or newer.
- A local TeX Live installation for source builds that compile resume PDFs.
- Docker Desktop only when using the source-build or GHCR Compose path.

## Source setup

```bash
git clone https://github.com/arfaouiahmed1/huntflow.git
cd huntflow
npm ci
cd scrapling-agent
uv sync --group dev
cd ..
cp .env.example .env
npm run doctor
```

Do not commit `.env`, SQLite databases, or agent run artifacts. Use `.env.docker.example` for the Docker environment shape.

## Run the development workspace

Combined process:

```bash
npm run dev
```

Separate processes:

```bash
npm run dev:scrapling  # terminal one
npx next dev           # terminal two
```

Open `http://localhost:3000`. The web API health endpoint is `/api/health`; the sidecar health endpoint is `http://127.0.0.1:8001/health`.

## Environment essentials

| Variable | Role |
| --- | --- |
| `HUNTFLOW_DATA_DIR` | Directory for the SQLite database and local files. |
| `HUNTFLOW_DB_PATH` | Specific SQLite path override. |
| `SCRAPLING_AGENT_URL` | Sidecar URL; defaults to `http://127.0.0.1:8001`. |
| `HUNTFLOW_AGENT_TOKEN` | Shared web-to-sidecar secret. |
| `HUNTFLOW_CRAWL_CONCURRENCY` | Sidecar crawl concurrency, bounded to the configured safe range. |
| Provider keys and model variables | Enable selected LLM and embedding providers. |
| Gmail OAuth variables | Enable Gmail connect/disconnect flows. |
| Cloudinary variables | Store agent screenshots externally when deliberately configured. |

Use [[Data and Privacy]] before adding keys or connecting external services.

## Run from source with Docker

```bash
cp .env.docker.example .env
docker compose up --build
```

To include the sidecar:

```bash
docker compose --profile agent up --build
docker compose --profile agent ps
```

The optional sidecar is not started by plain `docker compose up`. Ports are loopback-only: web `127.0.0.1:3000` and sidecar `127.0.0.1:8001`.

## Pull the hosted-built images

GitHub Actions builds images on hosted runners. Pull them instead of compiling locally on a constrained workstation:

```bash
echo "$GHCR_READ_TOKEN" | docker login ghcr.io -u arfaouiahmed1 --password-stdin
docker compose -f docker-compose.images.yml --profile agent pull
docker compose -f docker-compose.images.yml --profile agent up -d
docker compose -f docker-compose.images.yml --profile agent ps
```

The token used for a private GHCR package needs `read:packages`. The registry is not a hosted runtime; a cloud deployment still needs persistent storage for SQLite and enough memory for Chromium/Playwright.

## First-run checklist

1. Confirm `/api/health` is healthy.
2. If using the sidecar, confirm `/health` reports its source totals.
3. Open Settings and configure only the providers and integrations you intend to use.
4. Set a long random `HUNTFLOW_AGENT_TOKEN` when the sidecar is enabled.
5. Run a small crawler query and inspect source health before broad discovery.
6. Create or import a profile and upload only documents appropriate for the selected provider privacy terms.
7. Export a backup before destructive reset or restore operations.

## Verification commands

```bash
npm run check
npm test
npm run test:sidecar
npm run sources:validate
npm run check:env
```

For resume PDF work, also run the existing resume integration tests and verify the local TeX toolchain.