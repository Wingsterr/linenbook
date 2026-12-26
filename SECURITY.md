# Security Policy

## Reporting a Vulnerability

Please **do not** disclose security vulnerabilities in public GitHub issues.

Report suspected security vulnerabilities privately via GitHub Security Advisories (**Security → Advisories → Report a vulnerability**) on this repository, or by emailing **linenbook.official@outlook.com** (also published on https://linenbook.pages.dev/legal).

Please include:
- The affected edition (**Linenbook Offline PWA** or **Linenbook Self-Hosted**) and release version (`/version.json`).
- Clear reproduction steps or a minimal proof of concept.
- Potential impact on confidentiality, integrity, or availability.

## Security Model Summary

- **Linenbook Offline (PWA):** Enforces strict non-inline CSP with `connect-src 'none'` on app documents and contains zero sync, account, or telemetry code. All checklist data stays in browser storage (`localStorage` / `IndexedDB`). Client-side encrypted backups use Web Crypto AES-256-GCM with PBKDF2-HMAC-SHA256 (600,000 iterations) and random per-file salt and IV.
- **Linenbook Self-Hosted:** Runs inside each user's own Cloudflare account (Workers + D1). Authentication uses WebAuthn passkeys, step-up confirmation for sensitive actions, hashed single-use recovery codes, `SameSite=Strict` `HttpOnly` sessions (90-day absolute / 30-day idle caps), and Cloudflare Free Tier edge rate limiting. Synced data is encrypted in transit (HTTPS/TLS) and at rest by Cloudflare D1; it is **not** server-blind end-to-end encrypted.
- **Supported Versions:** Security fixes target the latest published `v2.3.x` public release.
