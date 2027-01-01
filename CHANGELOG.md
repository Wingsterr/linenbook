# Changelog

All notable public releases of **Linenbook** are documented here.

## [2.3.3-r3] — Foundation (Hotfix)

### Highlights
- **Full-Bleed macOS & Adaptive PWA Icon:** Replaced the padded maskable icon with a full-bleed Linen Cover design so macOS Dock squircles and Android adaptive masks display at native size without an outer double frame.

## [2.3.3-r2] — Foundation (Hotfix)

### Highlights
- **Dismissible Security Notifications:** Security alert notices now appear in a dedicated dismissible banner separate from critical storage and synchronization warnings, while preserving the complete security event history in Settings.

## [2.3.3-r1] — Foundation (Polish & Security Hardening)

### Highlights
- **Move Checklists & Pages Anywhere:** Relocate existing Checklists and Pages across Spaces, Pages, and top-level locations while preserving IDs, tasks, attachments, links, and Undo history.
- **Native Toggle Blocks:** Add collapsible Toggle sections inside Pages (nested up to 3 levels deep) with full keyboard and screen-reader support, collapsed-content search, lossless block conversions, and safe HTTP `426` protection for older sync clients.
- **Navigation & Calm UI Refinements:** Compact Home Spaces shortcuts (working seamlessly when the sidebar is collapsed), compact single-row Space overview cards (capped at six with discreet `Show more`/`Show less` expansion), contextual resting-hidden drag handles across desktop and touch, refined floating formatting controls, fixed-geometry Settings, and fast Health & Diagnostics.
- **Security Hardening:** `__Host-lb_session` HTTPS cookies with automatic migration, step-up session token rotation, 140-bit single-use recovery codes (preserving legacy codes until rotated), 20-session LRU cap, step-up remote session revocation, proactive cross-device auth alerts, lossless EXIF/XMP stripping on new local image imports, HSTS `includeSubDomains`, static `404.html` pages, strict HTTP framing and static-extension guards, and a full 345-requirement OWASP ASVS 5.0.0 self-assessment.

## [2.3.3] — Foundation

### Highlights
- **Spaces, Checklists, and Mixed-Content Pages:** Organize Checklists and rich-text Pages inside Spaces with contextual dashboards (separate overdue and due-today indicators, rich Page metadata, direct `+ Checklist` and `+ Page` actions, 7-day calendar strip, scoped search, and 64 personal icons) plus inline positionable Page and Checklist blocks nested up to 6 levels deep.
- **Natural Page Editing & Unified Multi-Selection:** Intelligent rich-text paste keeping formatted prose together while separating tables, code, and interactive blocks, Split/Merge blocks, compact progressive-disclosure formatting toolbar (Typography menu, direct Bold/Italic/Underline/Link, grouped ten-color palette, and More menu), unobtrusive reading-mode gutters, unified Cmd/Ctrl-click, Shift-range, Cmd/Ctrl+A, marquee edge-scrolling, and keyboard Delete/Backspace with Undo across Page blocks, sidebar Spaces/Pages, dashboard cards, and Checklist tasks, plus syntax-highlighted code blocks, embedded checklists, `[[` internal links with backlinks, and app-first contextual menus.
- **Seven Coordinated Appearances & Typography:** Expanded from four to seven Light/Dark appearances (Quiet Desk, Aurora, Twilight, Dawn, Glacier, Bordeaux, Monolith) alongside independent application and writing font selection rendered visually in actual typefaces.
- **Local Image & PDF Attachments + Complete Backups:** Store validated PNG, JPEG, WebP, GIF images and PDFs locally in IndexedDB with lightbox preview and safe PDF open/download, and export or restore portable Complete Backups (`.zip` and passphrase-encrypted AES-256-GCM `.enc.linenbook`).
- **Unified Settings, PWA & Self-Hosted Sync Protocol v5:** Consolidated six-section Settings, canonical Web App Manifest with maskable icons and four OS app shortcuts (**Today**, **Inbox**, **Focus**, **Quick Capture**), edit-safe Service Worker updates, schema v6 forward migration, and additive D1 migration `0005` for self-hosted sync.

## [2.3.2] — Welcome (First Official Public Release)

### Highlights
- **First-time Welcome experience:** Calm five-stage introduction (`Welcome`, optional `Personalization`, live `Appearance` preview across Quiet Desk, Aurora, Twilight, and Dawn in System/Light/Dark modes, edition-accurate `Discover Linenbook` overview, and `Completion`) that is skippable, resumable, non-destructively revisit-able from Settings, and strictly suppressed for existing or restored spaces.
- **About Linenbook:** Restrained Settings section with version info, links to https://linenbook.app and Help & Support (https://linenbook.app/install#support), official contact (`linenbook.official@outlook.com` with copy action), and `Rediscover Linenbook`.
- **Two Public Editions:**
  - **Linenbook Offline (PWA):** Zero-account, zero-dependency local-first PWA (`connect-src 'none'` document CSP, scoped `/sw.js` `connect-src 'self'`, edit-safe automatic updates, future-schema rollback protection, plain & AES-256-GCM encrypted JSON backups, Markdown export).
  - **Linenbook Self-Hosted:** Independent single-owner Cloudflare Workers + D1 package with WebAuthn passkeys, step-up authentication, single-use recovery codes, atomic field-level sync, and zero-dependency CLI helpers (`scripts/self-host.mjs`).
- **Licensing & Notices:** Distributed under the PolyForm Shield License 1.0.0 with complete audited third-party notices for the optional self-hosted Worker.
