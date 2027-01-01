# Linenbook v2.3.3-r3 — Foundation

## Highlights

- **Full-Bleed macOS & Adaptive PWA Icon + Dismissible Security Notices:** Full-bleed Linen Cover maskable icon eliminates double-frame Dock sizing on macOS while staying inside the 80% adaptive-icon safe zone; security alerts appear in a dedicated dismissible banner separate from critical storage and sync warnings while preserving full security event history in Settings.
- **Structural Relocation & Native Toggle Blocks:** Move existing Checklists and Pages across Spaces, Pages, and top-level locations while preserving permanent IDs, attachments, links, and Undo history; organize Pages with native collapsible Toggle blocks (up to 3 levels deep) with keyboard/screen-reader support, collapsed-content search, lossless conversions, and fail-closed HTTP `426` backward-compatibility guards on sync and export.
- **Navigation, Layout & Security Hardening:** Compact Home Spaces shortcuts, single-row Space overview cards with discreet `Show more`/`Show less` expansion past six items, contextual drag handles across desktop and touch, fixed-geometry Settings with fast Health & Diagnostics, `__Host-lb_session` HTTPS cookies with transparent migration, step-up session token rotation, 140-bit single-use recovery codes, 20-session LRU cap, proactive cross-device auth alerts, lossless EXIF/XMP metadata stripping on new local image imports, HSTS `includeSubDomains`, static `404.html` pages, and strict HTTP framing and static-extension guards.
- **Spaces & inline nested Checklists/Pages:** Organize Checklists and mixed-content Pages inside Spaces with overview dashboards, 7-day calendar strips, scoped Quick Capture and Search, 64 personal icons, inline Page and Checklist blocks nested up to 6 levels deep, breadcrumbs, and a clean blank-slate start.
- **Mixed-Content Pages & Unified Selection:** Structured JSON AST (`NoteDocument v1`, zero raw HTML stored or injected) with intelligent paste consolidation, compact floating formatting controls, six writing typefaces, ten-color palettes, editable tables, syntax-highlighted code blocks, embedded checklists, `[[` internal links with backlinks, and unified multi-selection with Undo.
- **Seven Coordinated Appearances:** Quiet Desk, Aurora, Twilight, Dawn, Glacier, Bordeaux, and Monolith across Light, Dark, and System modes.
- **Device-Local Image & PDF Attachments + Complete Backups:** Magic-byte validated PNG, JPEG, WebP, GIF images and PDFs stored locally in IndexedDB (`10 MiB`/image, `15 MiB`/PDF, `30`/page, `150 MiB` total) with lossless image metadata stripping on import and portable `.zip` / `AES-256-GCM` `.enc.linenbook` Complete Backups with mandatory SHA-256 verification and atomic restore rollback.
- **Self-Hosted Sync Protocol v5 & D1 Migration `0005`:** Additive migration (`0005_v2_3_3.sql` + `0005_post_deploy_reconcile.sql`) synchronizing Spaces, hierarchical Checklists and Pages (with independent `docUpdatedAt` LWW), internal links, and attachment metadata (`localOnly: true`; binaries stay strictly device-local).

## Public Editions

- **Linenbook Offline (`linenbook-offline-pwa-v2.3.3-r3/`):** Installable, zero-account Progressive Web App with strict offline Content Security Policy (`connect-src 'none'` on app pages), zero third-party client runtime dependencies, edit-safe Service Worker updates, rolling IndexedDB recovery snapshots, and portable backups.
- **Linenbook Self-Hosted (`linenbook-self-hosted-v2.3.3-r3/`):** Independent single-owner Cloudflare Workers + D1 package with WebAuthn passkeys, step-up authentication, 140-bit single-use recovery codes, atomic field-level synchronization (`/api/sync/v5`), and CLI setup/preflight/upgrade helpers (`scripts/self-host.mjs`).

## Licensing

Distributed under the **PolyForm Shield License 1.0.0** (`LICENSE`). See `THIRD_PARTY_NOTICES.md` for audited third-party open-source dependencies used solely in the optional self-hosted `server/` Worker.

## Compatibility & Upgrades

- **Client schema:** v6 (lossless forward migration from historical v1–v5 backups while leaving legacy storage keys untouched).
- **D1 schema:** v5 (upgrading from v2.2.0–v2.3.2 requires applying `server/migrations/0005_v2_3_3.sql`, deploying the Worker, and immediately running `server/migrations/0005_post_deploy_reconcile.sql`). Existing self-hosted operators on `v2.3.3` can optionally regenerate recovery codes in Settings once after updating to upgrade pre-existing 80-bit codes to 140-bit codes (existing codes continue working until rotated).
- **Sync protocol:** v5 (`/api/sync/v5`; older clients receive HTTP 426 Upgrade Required and preserve queued offline edits safely until reloaded).
- **Before upgrading:** Save a Complete Backup on each device and review `docs/UPGRADES.md`.

## Support & Security Contact

- Help & Support FAQ: https://linenbook.app/install#support
- General inquiries & support: `linenbook.official@outlook.com`
- Security vulnerabilities: Report privately via GitHub Security Advisories or `linenbook.official@outlook.com`.

## Verification

Verification results, performance measurements, artifact sizes, methodology, and limitations are documented in **[docs/BENCHMARKS.md](https://github.com/Linenbook/linenbook/blob/main/docs/BENCHMARKS.md)** and **[docs/SECURITY_ASSURANCE.md](https://github.com/Linenbook/linenbook/blob/main/docs/SECURITY_ASSURANCE.md)**.

Verify artifact integrity against `CHECKSUMS.txt` and `ARCHIVE_CHECKSUMS.txt`:

- Release archives: `shasum -a 256 -c ARCHIVE_CHECKSUMS.txt`
- Full unpacked release directory: `shasum -a 256 -c CHECKSUMS.txt`
- Single unpacked Self-Hosted bundle: `grep 'linenbook-self-hosted-v2.3.3-r3/' CHECKSUMS.txt | shasum -a 256 -c -`
- Single unpacked Offline PWA bundle: `grep 'linenbook-offline-pwa-v2.3.3-r3/' CHECKSUMS.txt | shasum -a 256 -c -`
