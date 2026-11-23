# DevUnion Engineering Standards

The quality baseline for every production repository in this organization.
These standards are progressive: new repositories adopt them as they grow, but
**no repository may claim a practice it does not actually perform** — the same
honesty rule that governs the product applies to engineering.

## Approved platform architecture (binding)

- Go backend · Next.js + TypeScript frontend · PostgreSQL (source of truth)
- REST + OpenAPI (contract-first) · Modular Monolith · Monorepo (`platform`)
- Docker Compose (dev) · Single-VPS Compose deployment (staging/release)
- **Excluded**: microservices, Kubernetes, Kafka, Redis (until re-approved via ADR)

## The ten baseline practices

| # | Practice | Minimum expectation |
|---|---|---|
| 1 | Automated CI | Build + lint + test on every push and PR |
| 2 | Formatting & lint | Enforced in CI; formatting is never debated in review |
| 3 | Unit tests | Behavior changes come with tests; bug fixes with a failing test first |
| 4 | Integration tests | Where data or multi-component behavior matters (e.g. API + DB) |
| 5 | Build verification | `go build ./... && go vet ./...`; `npm run lint && npm run build` |
| 6 | Dependency security | Dependabot alerts on; automated updates where configured |
| 7 | Documentation | README truthfulness rule (below) + ADRs for significant decisions |
| 8 | Reviewable PRs | One purpose per PR; PR template completed honestly |
| 9 | Explicit error handling | No silent catches; structured error responses at boundaries |
| 10 | No committed secrets | `.env` git-ignored; `.env.example` placeholders only; push protection on |

## Pull request quality

The organization PR template requires: purpose, problem, implementation summary,
**tests performed**, security implications, breaking changes, documentation
changes, screenshots where applicable.

**Proportionality rule:** trivial documentation fixes need only Purpose, Tests
(`n/a` acceptable), and Security implications. We do not impose bureaucracy on
small, honest contributions.

## Branch and release policy (for `platform`, applied at migration)

- `main` protected: no force pushes, no deletion, CI must pass before merge.
- PR review required **when additional maintainers exist**; before that, CI is the gate.
- Signed/verified commits: recommended, not an unconditional blocker.
- Semantic versioning begins when release management begins — not before.
- Branch protection is never configured on nonexistent repositories.

## Security expectations

1. Least-privilege `GITHUB_TOKEN`: workflows declare the permissions they need;
   default is read-only once org policy permits.
2. Third-party GitHub Actions are pinned to **full commit SHA**, not tags.
3. No secrets exposed to `pull_request_target` or fork PR contexts; secrets are
   never echoed or logged.
4. PostgreSQL is never publicly reachable in any environment definition.
5. Security issues go through SECURITY.md — private reporting only.

## Documentation honesty rules (organization-wide)

- No repository or profile may claim services, metrics, members, partnerships,
  certifications, or capabilities that do not exist.
- Deferred services (payment custody, arbitration, certification) must not
  appear as available, and must be marked as legally gated when mentioned.
- Future/planned repositories are labeled *(planned)* and never linked.

## Reviewer covenant

- Response to every PR and issue, even to decline.
- Rejections explain why, and when possible, what would change the answer.
- Feedback targets decisions, not people.
- Contributor count is never a quality metric; substance is.
