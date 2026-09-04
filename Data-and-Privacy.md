# Data and Privacy

## Local-first boundary

HUNTFLOW stores primary records locally, but external integrations create deliberate data flows. Treat the machine, database, environment files, and named Docker volumes as sensitive.

| Data | Local storage | May leave the machine |
| --- | --- | --- |
| Profiles and jobs | SQLite and local runtime files | Relevant prompt context may go to the selected LLM. |
| Vault documents | Files, chunks, and optional embeddings | Text may go to remote embeddings or grounded generation. |
| Resumes and letters | SQLite/document outputs and compiler artifacts | Only through selected providers or user-approved integrations. |
| Provider credentials | `settings.value` SQLite JSON blobs | Sent to configured provider endpoints when used. |
| Gmail data | Cached or processed as required | Exchanged with Google after Gmail authorization. |
| Screenshots | `.agent_runs/` or named volume | Cloudinary only when configured. |

## Secret storage status

Current provider keys and integration settings are stored as plaintext values in the local `settings` table. UI masking and export redaction do not provide encryption at rest. Protect the operating-system account and restrict access to `HUNTFLOW_DATA_DIR`.

Never commit:

- `.env`, `.env.local`, or provider credential files.
- SQLite databases or backup exports containing personal records.
- LinkedIn cookies or Gmail OAuth tokens.
- Screenshots that contain secrets or private documents.
- Logs containing authorization headers or full provider responses.

## Backups and restore

Use the Settings Data tab or the data export route to create a backup before destructive maintenance. Restore is a full local workspace operation and should be treated as a transaction across the application tables.

Operational rules:

1. Store backups outside the repository.
2. Encrypt backups using an operating-system or approved vault mechanism.
3. Test a restore on a disposable database before relying on it.
4. Do not upload a backup to an issue, pull request, or public artifact.
5. Remember that `docker compose down -v` deletes named volumes.

## Gmail and OAuth

Gmail integration requires careful redirect URI and credential configuration. A connected account can expose mail metadata and message content to the local app. Use the minimum scopes required and disconnect the account when it is no longer needed.

A hosted deployment must verify OAuth identity tokens cryptographically, validate issuer, audience, expiry, nonce/state, and support revocation. The local-first trust model is not a substitute for hosted authorization.

## LLM provider choices

Before enabling a remote model:

- Confirm the provider's retention and training terms.
- Confirm the processing region is acceptable.
- Select the narrowest context needed for the task.
- Avoid including unrelated vault documents or secrets.
- Review generated outputs for accidental sensitive-data reproduction.

The local embedding fallback avoids provider egress for that retrieval step but provides weaker semantic retrieval than a configured embedding model.

## Public deployment warning

The current application is not a hardened public multi-tenant service. A hosted deployment needs authenticated sessions, per-route authorization, encrypted secrets, tenant isolation, CSRF and abuse controls, resource limits, sandboxed document processing, TLS, backups, observability, and deletion guarantees.

Changing container bindings from loopback to a public interface is a security decision, not a convenience setting.