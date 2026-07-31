# Security Policy

## Scope

This policy covers the current TreeFactory source snapshot (`0.1.0` in `package.json`) and the static site built from it. Security-relevant areas include:

- Browser UI, preset import, and JSON, GLB, and PNG export.
- TreeFactory domain and adapter code under `src/`.
- Runtime module loading under `src/vendor/`.
- The GitHub Pages workflow under `.github/workflows/`.

The app loads Three.js and pinned NexusEngine modules at runtime. Report suspected dependency or module-loading issues when they affect this application; upstream remediation and support policies are outside this repository.

## Reporting a Vulnerability

This repository does not document a private security contact, a confirmed private-reporting feature, or a response-time commitment.

If the repository host offers private vulnerability reporting, use that channel. Otherwise, avoid publishing exploit details, credentials, personal data, or other sensitive material in a public issue; request a safe reporting route from the maintainers first.

Include, where safe to share:

- The affected source version or revision.
- Affected repository-relative files or user-visible feature.
- Reproduction steps and prerequisites.
- Expected and observed behavior, impact, and suggested mitigation.

## Policy Gaps

Before this repository claims a formal vulnerability-disclosure process, maintainers should document a private reporting channel, supported versions, acknowledgement expectations, and update process.
