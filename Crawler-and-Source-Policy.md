# Crawler and Source Policy

## Discovery model

HUNTFLOW uses demand-driven discovery. A crawl is a user-requested search over registered sources; it is not a mirror of the public internet.

```mermaid
flowchart LR
  Q[Search terms and facets] --> API[POST /api/crawl]
  API --> SIDE[Scrapling sidecar]
  SIDE --> REG[Source registry]
  REG --> CON[Connector SDK or approved fetcher]
  CON --> NORM[Deterministic normalization]
  NORM --> DEDUP[Canonical deduplication]
  DEDUP --> RANK[Candidate ranking]
  RANK --> DB[(SQLite jobs and provenance)]
```

The web crawler UI reports source-level successes, warnings, failures, offline state, and zero-result explanations. A zero-result run is not silently presented as a healthy successful search.

## Source channels

| Channel | Default policy | Examples | Operator intent |
| --- | --- | --- | --- |
| Direct ATS | Automatic | Greenhouse, Lever, Ashby, SmartRecruiters, Personio | Structured company career systems. |
| Aggregator | Automatic | Arbeitnow, Jobicy, Remotive, Himalayas, ReliefWeb | Public job feeds and APIs. |
| Regional | Disabled until canary-approved | Regional portals and public feeds | Enable deliberately after drift and legal review. |
| Community | Automatic | Structured hiring discussions and public forums | Parse only explicit hiring posts. |
| Directory | Manual-only | Career panel and job-board directories | Discover candidate sources for operator review. |

The source registry is `scrapling-agent/sources.json` and is validated by `npm run sources:validate`. The runtime also persists operator overrides in `crawler_sources` and health state in `crawler_source_state`.

## Connector and fetch behavior

A source with a supported connector uses the connector SDK first. Legacy static, stealth, or post-extraction strategies are used only when no connector is registered. Registry records may store the canonical location under `attribution.url`; runtime normalization exposes that as the crawl URL.

Every normalized job should have:

- A stable external ID or canonical URL.
- Title and company fields.
- A source ID and source URL.
- A description or structured summary when available.
- Deterministically extracted location, work mode, seniority, employment type, salary, visa evidence, and technology tags where present.

## Rate limits and recovery

- Per-host token buckets use source `perDomainRps` limits.
- Three consecutive failures open a host circuit for a bounded cooldown.
- A partial or failed run does not close existing jobs.
- A missing job is closed only after the source's two-strike policy is satisfied.
- Concurrency is bounded by configuration and should remain conservative for browser-assisted sources.

When a source fails, inspect the source health drawer and the sidecar run output before increasing concurrency. More parallelism is not a substitute for a broken endpoint or a changed source contract.

## Legal and safety rules

Only use public ATS APIs, open RSS/XML feeds, or sources approved under their terms. Preserve source attribution and terms URLs. Do not add unauthorized authenticated scraping, CAPTCHA bypasses, or WAF evasion logic.

A connector change must document:

1. The public endpoint and terms or policy URL.
2. The expected response shape and pagination behavior.
3. Rate-limit assumptions.
4. A deterministic fixture or contract test.
5. The failure mode when the provider is unavailable.
6. The fields used for source attribution and deduplication.

## Operator workflow

1. Start with a narrow search term.
2. Review enabled source channels and health states.
3. Run discovery and inspect per-source results.
4. Verify that returned roles have provenance and usable URLs.
5. Adjust facets or source overrides only after understanding the result set.
6. Treat directory results as review leads, not as automatically trusted jobs.
7. Never submit an application merely because a crawl found a posting.

## Troubleshooting zero results

- Confirm at least one source is enabled and not `manual_only` or `disabled`.
- Check the source health drawer for degraded or unconfigured sources.
- Verify that the query terms are not over-filtered by region, salary, visa, or seniority.
- Check the sidecar `/health` endpoint and shared token.
- Inspect source-level error text; an HTTP or parser failure is not the same as a valid empty feed.
- Retry one source at a time before broadening the crawl.