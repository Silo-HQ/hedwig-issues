# Hedwig Issues & Beta Feedback

> **WARNING: Never paste real API keys, secrets, `.env` contents, or vault screenshots into an issue. Always redact logs and screenshots before posting. For security vulnerabilities, never open a public issue — use [Private Vulnerability Reporting](https://github.com/Silo-HQ/hedwig-issues/security/advisories/new) or follow [SECURITY.md](./SECURITY.md).**

Public issue tracker for **Hedwig**, the native macOS API key vault by [Silo HQ](https://hedwig.silohq.tech). This repository holds no application source code; it serves as a public feedback log for bug reports and feature requests.

## What is Hedwig?

Hedwig is a native macOS app that stores API keys and secrets in macOS Keychain behind Touch ID, with quick menu bar access, Heartbeat health checks, and scoped exports (`.env`, `env.sh`, `keys.json`, `docker.env`).

## Join the Beta

Request early access on the waitlist at [hedwig.silohq.tech](https://hedwig.silohq.tech/#waitlist).

## How to Report

- **Bugs:** Open a [Bug Report](https://github.com/Silo-HQ/hedwig-issues/issues/new?template=bug_report.yml)
- **Feature Requests:** Open a [Feature Request](https://github.com/Silo-HQ/hedwig-issues/issues/new?template=feature_request.yml)
- **Questions & Ideas:** Start a thread in [GitHub Discussions](https://github.com/Silo-HQ/hedwig-issues/discussions)
- **Security Vulnerabilities:** Use [Private Vulnerability Reporting](https://github.com/Silo-HQ/hedwig-issues/security/advisories/new) or see [SECURITY.md](./SECURITY.md)

Blank issues are disabled so every report includes the details needed to reproduce and triage it.

## What to Include

When filing a bug report, please include:
- **Hedwig version and build number** (listed in Hedwig's About window and release notes)
- **macOS version and Mac model** (Apple Silicon or Intel)
- **Clear steps to reproduce**, what happened, and what you expected
- **Affected area** (Touch ID, Keychain, menu bar, Heartbeat, export, or updates)
- **Redacted logs or screenshots** with all keys, tokens, and secrets removed

## Triage Workflow

1. **Triage (within 2 days):** We review new issues, apply type and area labels, and ask for more details (`needs-info`) if needed.
2. **Confirm:** Once reproduced, the issue is labeled `confirmed`.
3. **Fix:** Fixed issues are labeled `fixed-in-next-build` and noted with their build number in the release notes.
4. **Close:** Issues are closed once the build ships and the fix is verified.
