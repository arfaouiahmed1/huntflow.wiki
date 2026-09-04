# Development and Pull Requests

## Protected main policy

`main` is protected through GitHub branch protection. The configured policy requires:

- One approving pull request review.
- Stale review dismissal after new pushes.
- The last push must be approved by a reviewer other than the pusher.
- Strict required status checks and an up-to-date branch.
- `CI / Gate` to pass.
- `Publish Container Images to GHCR` to pass.
- Linear history.
- Force pushes disabled.
- Branch deletion disabled.
- Administrator enforcement.

The repository default branch is intentionally managed separately by the repository owner. The workflow and PR base are `main`; use `--ref main` when inspecting workflows if GitHub CLI is pointed at another default branch.

## Branch naming

Start every change from an up-to-date `main` branch:

```bash
git switch main
git pull --ff-only origin main
git switch -c feat/<short-description>
```

Use `fix/*` for a narrowly scoped defect fix and `docs/*` for documentation-only changes when that is clearer. The normal path for product and infrastructure work is `feat/*`.

## Pull request contract

A clean PR contains one coherent change set and includes:

1. A concise summary of the problem and decision.
2. The affected runtime surfaces and any migration or security impact.
3. Exact verification commands and observed results.
4. A browser, CLI, API, or container smoke-test result when applicable.
5. Source-policy evidence for crawler changes.
6. A note about deferred checks or known environmental limitations.

The repository PR template includes the summary, type-of-change, source-policy, verification, and branch-readiness sections. Do not leave verification claims ungrounded.

## Local quality commands

```bash
npm run check
npm test
npm run test:crawler
npm run test:sidecar
npm run sources:validate
npm run check:env
npm run build
```

Run the smallest relevant checks during iteration, then run the full applicable suite before requesting review.

## GitHub CLI workflow

```bash
git push --set-upstream origin feat/<short-description>
gh pr create --base main --head feat/<short-description>
gh pr checks <number> --watch
```

Address review feedback on the same focused branch. Merge only after review and all required checks pass:

```bash
gh pr merge <number> --rebase --delete-branch
```

Do not bypass branch protection, force-push `main`, or merge around a failed required check. If a workflow is unavailable, repair the workflow or document the external blocker.

## CI gates

The CI workflow runs secret scanning, Node quality and tests, Python quality and sidecar tests, and the Next.js production build. `CI / Gate` is an aggregator job that fails if any prerequisite does not succeed.

The container workflow runs image builds for pull requests without publishing. On a `main` push or manual dispatch it authenticates to GHCR and publishes:

- `ghcr.io/arfaouiahmed1/huntflow-web:main`
- `ghcr.io/arfaouiahmed1/huntflow-agent:main`
- An immutable commit-SHA tag for each image.

The `Publish Container Images to GHCR` job is the required container status gate. It prevents a green merge when either image build fails.

## Review focus

Review generated code for behavior, failure handling, data integrity, security assumptions, and rollout safety. Automation covers syntax and much of the style surface; reviewers should spend time on boundary behavior and user-visible outcomes.