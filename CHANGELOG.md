# Changelog

All notable public releases of **Linenbook** are documented here.

## [2.3.2] — Welcome (First Official Public Release)

### Highlights
- **First-time Welcome experience:** Calm five-stage introduction (`Welcome`, optional `Personalization`, live `Appearance` preview across Quiet Desk, Aurora, Twilight, and Dawn in System/Light/Dark modes, edition-accurate `Discover Linenbook` overview, and `Completion`) that is skippable, resumable, non-destructively revisit-able from Preferences, and strictly suppressed for existing or restored workspaces.
- **About Linenbook:** Restrained Preferences section with version info (`v2.3.2`), links to https://linenbook.pages.dev and Help & Support (https://linenbook.pages.dev/install#support), official contact (`linenbook.official@outlook.com` with copy action), and `Rediscover Linenbook`.
- **Two Public Editions:**
  - **Linenbook Offline (PWA):** Zero-account, zero-dependency local-first PWA (`connect-src 'none'` document CSP, scoped `/sw.js` `connect-src 'self'`, edit-safe automatic updates, future-schema rollback protection, plain & AES-256-GCM encrypted JSON backups, Markdown export).
  - **Linenbook Self-Hosted:** Independent single-owner Cloudflare Workers + D1 package with WebAuthn passkeys, step-up authentication, single-use recovery codes, atomic Protocol v4 field-level sync, and zero-dependency CLI helpers (`scripts/self-host.mjs`).
- **Licensing & Notices:** Distributed under the PolyForm Shield License 1.0.0 with complete audited third-party notices for the optional self-hosted Worker.
