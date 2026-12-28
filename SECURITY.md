# Security policy

## Reporting a vulnerability

Email **hqvola@gmail.com** with details and reproduction steps. Please do not open a public issue for security reports. We aim to acknowledge within 3 business days.

## Supported versions

Only the latest GitHub Release is supported with security fixes. The desktop app is local-first: audio analysis happens on the user's machine, and telemetry/product analytics are opt-in (app Settings) or consent-gated (website cookie banner).

Secrets never belong in this repository: `.env*` files are gitignored, and CI uses repository secrets only for optional code-signing certificates.
