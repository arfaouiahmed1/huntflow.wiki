# Agent Operations

## Operating model

HUNTFLOW separates analysis, drafting, and external action:

1. **Analysis** reads and compares local records or fetched job information.
2. **Drafting** creates a proposed resume, message, answer, or workflow artifact.
3. **External action** sends, submits, publishes, or modifies a third-party system.

External action requires an explicit, informed user decision. A prepared draft or failed provider request must never be labelled as a completed application or sent message.

## Agent families

The application contains workflows for job enrichment, profile and resume tailoring, outreach, interview preparation, memory, vault retrieval, and application staging. LangGraph state and checkpoints support resumable work where the workflow requires human input.

The agent layer should preserve:

- Typed input and output contracts.
- Deterministic fallback behavior when providers are unavailable.
- Human-readable status and next actions.
- Durable run IDs and audit history for important operations.
- A clear distinction between generated content and user-approved content.

## Provider routing

The provider router considers the configured database chain, environment-backed providers, legacy settings, and defaults. A provider must be enabled and eligible for the requested mode. JSON requests require a provider that supports the needed structured output behavior.

Provider failures can be retried or rotated according to the error class. The UI should show the effective provider/model and a useful recovery path without exposing credentials.

Recommended operator practice:

- Keep a local provider available for deterministic or privacy-sensitive work.
- Use the smallest context that answers the task.
- Review generated artifacts before using them externally.
- Record provider and model choices when comparing outputs.
- Avoid sending a full vault or profile when a focused excerpt is sufficient.

## Tool contracts

Agent tools should return deterministic, machine-readable observations alongside their domain result when the caller benefits from recovery information:

```json
{
  "status": "success | warning | error",
  "summary": "one-line result",
  "next_actions": ["actionable follow-up"],
  "artifacts": ["created or referenced artifact"]
}
```

Existing result properties must remain backward compatible when an observation envelope is added. A failure observation should include the root-cause hint, safe retry instruction, and an explicit stop condition.

## Memory and vault

Short-term memory uses expiration timestamps; long-term memory has no expiration timestamp. Embeddings are labelled by model space so local and provider-generated vectors are not mixed accidentally.

Vault documents are extracted, chunked, ranked, and optionally embedded. Retrieval should be grounded in the returned chunks. If no relevant evidence is found, the workflow should say so rather than inventing a citation.

## Scraping and auto-apply boundaries

The optional sidecar handles browser-assisted operations and persists run artifacts. It is not a permission grant to act on behalf of the user. LinkedIn session work, screenshots, and application staging require explicit local configuration and should remain visible in the UI.

The crawler discovers and ranks opportunities. It does not submit applications automatically without an explicit user action.

## Sidecar operations

```bash
curl http://127.0.0.1:8001/health
npm run dev:scrapling
npm run test:sidecar
```

When `HUNTFLOW_AGENT_TOKEN` is set, include `X-Huntflow-Token` on every sidecar request. Keep the token in environment configuration, never in source, screenshots, or chat logs.

## Human-in-the-loop checklist

Before approving an external action:

- Confirm the target job, company, recipient, and destination.
- Review the generated resume, CV, message, or form values.
- Confirm the source and freshness of the job posting.
- Check for sensitive or discriminatory information that should not be submitted.
- Verify the action result from the third-party system, not only from a local optimistic state.
- Preserve the run ID and any evidence needed to explain what happened.