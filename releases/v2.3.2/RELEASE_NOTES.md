# Linenbook v2.3.2 — Welcome

## Public Editions

- **Linenbook Offline (`linenbook-offline-pwa-v2.3.2/`):** Installable, zero-account Progressive Web App with strict offline Content Security Policy (`connect-src 'none'` on app pages), zero third-party client runtime dependencies, calm five-stage first-time Welcome onboarding, About Linenbook in Preferences, automatic edit-safe Service Worker updates, future-schema rollback protection, rolling IndexedDB recovery snapshots, plain and AES-256-GCM encrypted JSON backups, and Markdown export.
- **Linenbook Self-Hosted (`linenbook-self-hosted-v2.3.2/`):** Independent single-owner Cloudflare Workers + D1 deployment package with WebAuthn passkey authentication, step-up confirmation, single-use recovery codes, atomic field-level synchronization (Protocol v4), and CLI setup/preflight/upgrade helpers (`scripts/self-host.mjs`).

## Licensing

Distributed under the **PolyForm Shield License 1.0.0** (`LICENSE`). See `THIRD_PARTY_NOTICES.md` for audited third-party open-source dependencies used solely in the optional self-hosted `server/` Worker.

## Compatibility & Upgrades

- **Client schema:** v5 (lossless forward migration from historical v1–v4 backups).
- **D1 schema:** v4 (no new D1 migrations required when upgrading from v2.2.0, v2.2.1, v2.3.0, or v2.3.1).
- **Sync protocol:** v4.
- **Existing users:** Existing v2.3.1 installations, restored backups, and synced workspaces upgrade seamlessly without data loss and are never forced through first-time onboarding.

## Support & Security Contact

- Help & Support FAQ: https://linenbook.pages.dev/install#support
- General inquiries & support: `linenbook.official@outlook.com`
- Security vulnerabilities: Report privately via GitHub Security Advisories or `linenbook.official@outlook.com`.

## Verification

Verify artifact integrity against `CHECKSUMS.txt` (and `ARCHIVE_CHECKSUMS.txt` for `.tar.gz` / `.zip` release archives):

- Release archives: `shasum -a 256 -c ARCHIVE_CHECKSUMS.txt`
- Full unpacked release directory: `shasum -a 256 -c CHECKSUMS.txt`
- Single unpacked Self-Hosted bundle: `grep 'linenbook-self-hosted-v2.3.2/' CHECKSUMS.txt | shasum -a 256 -c -`
- Single unpacked Offline PWA bundle: `grep 'linenbook-offline-pwa-v2.3.2/' CHECKSUMS.txt | shasum -a 256 -c -`
