# Linenbook v2.3.3 — Foundation

## Highlights

- **Spaces & inline nested Checklists/Pages:** Organize Checklists and mixed-content Pages inside Spaces with contextual dashboards (separate overdue and due-today counts, rich Page metadata, direct `+ Checklist` and `+ Page` actions, 7-day calendar strip, scoped Universal Capture and Search, and 64 personal icons), plus inline positionable Page and Checklist blocks (compact or heading presentation) nested up to 6 levels deep, breadcrumbs, Move/Reparent, collapsible **Views**, and a genuinely empty blank-slate start.
- **Mixed-content Pages, intelligent paste & unified selection:** Zero-dependency structured JSON AST (`NoteDocument v1`, zero raw HTML persisted or injected) with intelligent rich-text paste consolidation (`rich_text` flow blocks + Split/Merge), compact progressive-disclosure floating formatting toolbar, six actual-typeface writing fonts, ten-color text/highlight/background/frame palettes, unobtrusive reading-mode gutters, unified multi-selection with marquee and group-drag edge auto-scrolling and direct Delete/Backspace across Page blocks, sidebar items, cards, and tasks, one-click table row/column edge controls, syntax-highlighted code blocks, embedded checklists and linked tasks, `[[` internal links with backlinks, and app-first contextual menus.
- **Seven Coordinated Appearances:** Quiet Desk, Aurora, Twilight, Dawn, Glacier, Bordeaux, and Monolith across Light, Dark, and System modes, plus visual application font selection.
- **Device-local Image & PDF attachments + Complete Backups:** Attach PNG, JPEG, WebP, GIF images and PDF files via file picker, Universal Capture, drag-and-drop, or paste; stored in local IndexedDB (`listbook-attachments`, magic-byte validated, rejecting SVG/HTML/JS/polyglots, bounded to 10 MB/image, 15 MB/PDF, 30/page, 150 MB total) with inline image lightbox, safe PDF open/download, and portable **Complete Backups** (standard `.zip` and `LNBKENC1` AES-256-GCM encrypted `.enc.linenbook` archives with per-file SHA-256 verification and atomic restore rollback).
- **PWA & Microsoft Store readiness:** Unified canonical manifest identity (`id: "/"`), separate standard (`any`) and safe-zone-padded `maskable` Linen Cover icons (`/icon-maskable-512.png`), refreshed desktop & mobile installation screenshots, four edit-safe OS shortcuts (**Today**, **Inbox**, **Focus**, **Quick Capture**), Unified Six-Section Settings, explicit storage persistence controls, and context-aware subheading placement.
- **Self-Hosted Sync Protocol v5 & D1 Migration `0005`:** Additive migration (`0005_v2_3_3.sql` + `0005_post_deploy_reconcile.sql`) synchronizing Spaces, hierarchical Checklists and Pages (with independent `docUpdatedAt` LWW), internal links, and attachment metadata (`localOnly: true`; binary bytes remain strictly device-local in v2.3.3).

## Public Editions

- **Linenbook Offline (`linenbook-offline-pwa-v2.3.3/`):** Installable, zero-account Progressive Web App with strict offline Content Security Policy (`connect-src 'none'` on app pages), zero third-party client runtime dependencies, Spaces, Checklists, mixed-content Pages, internal linking, local Image/PDF attachments, complete `.zip` and encrypted `.enc.linenbook` backups, five-stage first-time Welcome onboarding, OS app shortcuts, automatic edit-safe Service Worker updates, and rolling IndexedDB recovery snapshots.
- **Linenbook Self-Hosted (`linenbook-self-hosted-v2.3.3/`):** Independent single-owner Cloudflare Workers + D1 deployment package with WebAuthn passkey authentication, step-up confirmation, single-use recovery codes, atomic field-level synchronization (Protocol v5, `/api/sync/v5`), and CLI setup/preflight/upgrade helpers (`scripts/self-host.mjs`).

## Licensing

Distributed under the **PolyForm Shield License 1.0.0** (`LICENSE`). See `THIRD_PARTY_NOTICES.md` for audited third-party open-source dependencies used solely in the optional self-hosted `server/` Worker.

## Compatibility & Upgrades

- **Client schema:** v6 (lossless forward migration from historical v1–v5 backups, upgrading named groups into Spaces while leaving legacy storage keys untouched).
- **D1 schema:** v5 (upgrading from v2.2.0–v2.3.2 requires applying `server/migrations/0005_v2_3_3.sql`, deploying the v2.3.3 Worker, and immediately running `server/migrations/0005_post_deploy_reconcile.sql`).
- **Sync protocol:** v5 (`/api/sync/v5`; older clients receive HTTP 426 Upgrade Required and keep all queued offline edits safely until reloaded).
- **Before upgrading:** Save a Complete Backup on each device and review `docs/UPGRADES.md` for migration order and recovery guidance.

## Support & Security Contact

- Help & Support FAQ: https://linenbook.pages.dev/install#support
- General inquiries & support: `linenbook.official@outlook.com`
- Security vulnerabilities: Report privately via GitHub Security Advisories or `linenbook.official@outlook.com`.

## Verification

Full verification progression, performance measurements, artifact sizes, methodology, and limitations are documented in **[docs/BENCHMARKS.md](https://github.com/Linenbook/linenbook/blob/main/docs/BENCHMARKS.md)**.

Verify artifact integrity against `CHECKSUMS.txt` (and `ARCHIVE_CHECKSUMS.txt` for `.tar.gz` / `.zip` release archives):

- Release archives: `shasum -a 256 -c ARCHIVE_CHECKSUMS.txt`
- Full unpacked release directory: `shasum -a 256 -c CHECKSUMS.txt`
- Single unpacked Self-Hosted bundle: `grep 'linenbook-self-hosted-v2.3.3/' CHECKSUMS.txt | shasum -a 256 -c -`
- Single unpacked Offline PWA bundle: `grep 'linenbook-offline-pwa-v2.3.3/' CHECKSUMS.txt | shasum -a 256 -c -`
