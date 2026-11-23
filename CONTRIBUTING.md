# Contributing to DevUnion

Thank you for considering a contribution. DevUnion is an independent, long-term
project, and we treat every contribution — code, documentation, design, or
careful criticism — with respect. This guide explains how to participate
effectively.

## Our promise to contributors

- Every submission gets a response, even if the answer is "not now" — with a reason.
- Feedback is actionable and respectful; rejections explain the decision.
- Requirements stay proportionate: fixing a typo should not require a five-section form.
- Meaningful contributions are credited in release notes and decision logs.

## First-time contributors

Start small and start real:

1. Read the [Code of Conduct](./CODE_OF_CONDUCT.md) — it is enforced.
2. Pick an issue labeled `good first issue` or `help wanted` in a repository,
   or open a documentation improvement.
3. Comment on the issue before starting larger work, so we can align on scope.

## Prerequisites

Depending on the repository:

- **`platform`**: Go 1.23+ · Node.js 22+ · npm · Docker with Compose v2 · PostgreSQL 17 (via compose)
- **Documentation and templates**: any Markdown editor and a careful eye

## Local setup (platform)

> The `platform` repository is planned but not published yet. The commands below
> apply once it is available.

```sh
git clone https://github.com/devunionhq/platform && cd platform
cp .env.example .env
make up        # PostgreSQL (loopback only)
make api       # Go API on :8080
make web       # Next.js on :3000
make test      # unit tests
make test-integration
```

## Branch naming

| Pattern | Use |
|---|---|
| `feature/<short-name>` | New capability |
| `fix/<short-name>` | Bug fix |
| `docs/<topic>` | Documentation |
| `chore/<topic>` | Tooling, deps, housekeeping |

## Commit conventions

Use [Conventional Commits](https://www.conventionalcommits.org/): `feat:`, `fix:`,
`docs:`, `chore:`, `refactor:`. One logical change per commit. Do not commit
secrets, generated artifacts, or unrelated files.

## Pull requests

1. Fill the PR template honestly — especially the **tests performed** section.
2. Keep PRs reviewable: one purpose per PR; split large work into a stack.
3. CI must pass (build, lint, tests). A maintainer will comment if infrastructure
   issues (not your fault) block it.
4. Reviews target the code and the decision, never the person.

## Testing expectations

- Behavior changes need tests. Bug fixes need a test that fails before the fix.
- `platform` requires: `go build ./... && go vet ./... && go test ./...` for the
  API, and `npm run lint && npm run build` for the web app.
- Integration tests run against the local compose database (`make test-integration`).

## Code review expectations

- First response within a few days is the norm; if you have waited longer,
  a polite ping is welcome and appropriate.
- Approval requires: tests pass, the change matches its description, no secrets,
  no invented product claims (see our transparency rules).
- "Request changes" always comes with a concrete, actionable alternative.

## Asking for help

- Technical questions: open a GitHub Discussion or an issue with the `question`
  label in the relevant repository.
- Security concerns: **never in public** — see [SECURITY.md](./SECURITY.md).
- Anything else: open an issue with the `question` label here in `.github`.

## Licensing note

By contributing, you agree that your contributions are provided under the
repository's license. No contribution creates employment, compensation, or
membership entitlements — DevUnion membership processes are separate and
announced only when they exist.
