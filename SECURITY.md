# Security Policy

DevUnion takes the security of its software and its members seriously. This
document explains how to report vulnerabilities and what we commit to in return.

## Reporting a vulnerability

**Never report security vulnerabilities through public GitHub issues,
discussions, or pull requests.**

Please use one of these private channels:

1. **GitHub private vulnerability reporting** (preferred):
   open the repository's *Security* tab → *Report a vulnerability*.
   Available on every public repository in this organization.
2. **Direct contact**: the organization owner
   ([@hesam-oxe](https://github.com/hesam-oxe)) via a private channel.

## What to include

- A clear description of the issue and its impact
- Step-by-step reproduction (proof of concept, config, logs where relevant)
- Affected repository, version/commit, and component
- Any mitigation you have identified

## Our commitments

- **Acknowledgement** within 7 days of a private report.
- **Status updates** at least every 14 days until resolution or decline.
- **Credit** to reporters in advisories, unless anonymity is requested.
- **No legal action** against good-faith research that respects this policy,
  user privacy, and service availability.
- **Public disclosure** coordinated with the reporter after a fix ships.

## Scope

In scope: all repositories under the `devunionhq` organization and any deployed
DevUnion service once publicly announced.

Out of scope: social engineering, denial-of-service, spam, and anything
requiring access to private member data that was not granted for research.

## Supported versions

Security fixes target the latest release and the `main` branch of each
repository. Older tags receive fixes at the maintainers' discretion and as
feasibility allows.

## Security baseline

Our security expectations for all DevUnion repositories are documented in
[docs/engineering-standards.md](./docs/engineering-standards.md). Notably:
no secrets in source, least-privilege workflow tokens, SHA-pinned third-party
actions, and dependency scanning in CI.
