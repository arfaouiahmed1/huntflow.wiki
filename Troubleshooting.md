# Troubleshooting

## Web application is unavailable

Check the process and health endpoint:

```bash
curl http://127.0.0.1:3000/api/health
docker compose ps
```

If running from source, inspect the Next.js terminal. If running from Compose, inspect `docker compose logs web`. Do not delete the data volume while investigating.

## Sidecar is unavailable

```bash
curl http://127.0.0.1:8001/health
docker compose --profile agent ps
docker compose --profile agent logs agent
```

Confirm:

- The `agent` profile is enabled.
- `SCRAPLING_AGENT_URL` points to the service name in Compose or `127.0.0.1:8001` locally.
- `HUNTFLOW_AGENT_TOKEN` matches between web and sidecar.
- The sidecar health check is allowed enough startup time for browser dependencies.

## Crawler returns zero roles

A valid empty result is different from a failed source. Open the crawler feedback and source health views.

1. Confirm at least one source is enabled.
2. Check for `manual_only`, `disabled`, `unconfigured`, or degraded sources.
3. Remove overly narrow facets and retry one source.
4. Check sidecar health and source-level errors.
5. Validate the source registry with `npm run sources:validate`.
6. Confirm the source record has a canonical `attribution.url` or normalized URL.

## Unexpected end of JSON input

This usually means a client attempted to parse an empty or malformed upstream response. Current client boundaries use safe response parsing and should surface a structured error or fallback message instead of a raw parser exception.

Inspect the HTTP status and response body in the server log. Do not fix the symptom by blindly retrying a provider that is returning an HTML error page or empty body.

## PDF or Typst preview fails

Check the local compiler and source:

```bash
pdflatex --version
typst --version
```

Then inspect the generated source in Resume Studio. Verify escaping, optional fields, and the selected template. Use the HTML fallback while fixing the toolchain or compiler error.

Container builds include the supported LaTeX toolchain. A local source build still requires TeX Live and compatible packages.

## Provider errors

Check the provider's Settings entry, API key environment variable, selected model, JSON-mode support, and cooldown state. The LLM router can rotate across eligible providers, but an exhausted chain is a real configuration or provider failure.

Never paste provider keys into issue reports. Redact endpoint responses before sharing them.

## GHCR pull fails

Authenticate with a GitHub token that has `read:packages`:

```bash
echo "$GHCR_READ_TOKEN" | docker login ghcr.io -u arfaouiahmed1 --password-stdin
docker compose -f docker-compose.images.yml --profile agent pull
```

Inspect the workflow on its actual branch:

```bash
gh workflow view container-images.yml --ref main --yaml
gh run list --workflow container-images.yml --limit 3
```

A registry stores images; it does not provide a runtime or persistent database host.

## Data looks missing

Confirm the active database path and volume:

```bash
npm run doctor
docker volume ls
docker compose ps
```

Do not run `docker compose down -v` unless deleting local data is intended. Restore only from a known backup and validate the restored counts in the UI.

## Reset or restore concerns

Database reset and restore are destructive workspace operations. Export first, stop competing writers, and preserve the backup outside the repository. If a reset appears partial, stop and inspect the database rather than repeating it against the only copy.

## Report a defect

Include:

- The exact route or command.
- Reproduction input with secrets and personal data removed.
- Expected and observed behavior.
- Relevant HTTP status or run ID.
- Exact local checks already run.
- Whether the sidecar, provider, compiler, or container was involved.