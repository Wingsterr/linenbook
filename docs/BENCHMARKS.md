# Linenbook v2.3.3-r2 — Verification & Benchmarks

This document summarizes the automated verification results, performance measurements, artifact sizes, reproducibility checks, test environments, and known limitations for **Linenbook `v2.3.3-r2` (Foundation)** (`schema v6`, `Sync Protocol v5`, `D1 schema v5`).

All measurements below reflect controlled local verification against the `v2.3.3-r2` release build. They are published so users and self-hosters can inspect how Linenbook is verified, check official release files independently, and understand where automated testing ends.

---

## 1. Automated Verification Summary

| Verification Gate | Result | Scope |
|---|---:|---|
| Automated regression & security tests | **301 / 301** | Schema `v1 → v6` migrations, checklists, schedules, search, `NoteDocument v1` AST & native Toggle blocks, structural relocation, compact Space overview expansion, dismissible security notices, attachments, metadata stripping, ZIP/encrypted backups, outbox durability, sync convergence, WebAuthn/sessions/CSRF/framing/logging, domain redirect middleware, fuzzing, and release sanitization |
| Selected mutation checks *(fail-closed)* | **67 / 67** | Targeted mutations against URL allowlists, prototype-pollution guards, encryption AAD, session/cookie/HSTS/HTTPS/framing/logging rules, CSRF/Fetch Metadata, sync protocol `426` guards, tombstone persistence, CSP report pre-read limits, Toggle & AST allowlists, attachment magic bytes/metadata stripping, zip-slip/symlinks, backup SHA-256, and static path allowlists |
| Static quality gates | **11 / 11** | Syntax check, JSDoc `strictNullChecks`, DOM sink allowlist (`0` dynamic HTML sinks; static first-party SVG icons only), security doc & limit contracts, dead-export check, exact dependency pinning & CycloneDX 1.5 SBOM, strict CSP & offline isolation, secret/file hygiene, immutable `v1.0.0` baseline, canonical version consistency, and cryptographic discovery + npmjs SHA-512 lockfile integrity |
| Browser end-to-end verification | **15 / 15** | Headless Chrome across Standalone HTML (`file://`, HTTP, Web Crypto fallback), Offline PWA (`connect-src 'none'`, offline reload, edit-safe updates), Self-Hosted PWA (`1,000`-task cold-load LCP `88 ms`, `CLS = 0`), multi-version SW upgrades (`v2.1.0–v2.3.2`), Spaces, Pages, Toggle blocks, attachments, encrypted backups, and Settings; supplemented by Firefox Gecko verification |
| Local D1 integration | **13 / 13** | Real Cloudflare `workerd`/Miniflare D1 validating `100`-bound-param SQL limits, atomic single-batch sync (`POST /api/sync/v5`), HTTP `426` legacy & Toggle guards on sync and export, atomic rollback, `2`-query write+pull budget, `503` reconciliation barrier, `docUpdatedAt` LWW, JSON1 attachment merge, and HTTP `409` capacity caps |
| Capacity boundary checks | **9 / 9** | Isolated `-1` / `0` / `+1` byte checks around `25 MiB` JSON import, `180 MiB` Complete Backup ZIP, and `150 MiB` local attachment limits confirming fail-closed rejection and zero network requests |
| Node V8 test coverage | **74.70% branches** | `65.09%` lines / `74.70%` branches / `72.31%` functions across the Node suite (interactive browser UI paths are covered separately by browser end-to-end checks) |
| Clean two-build reproducibility | **222 / 222 files (100% identical)** | Byte-identical across two clean `git archive HEAD` builds (`1` Standalone HTML + `17` Offline PWA + `17` Self-Hosted PWA + `64` release bundle incl. `CHECKSUMS.txt` + `5` archives incl. `ARCHIVE_CHECKSUMS.txt` + `93` sanitized public-source export + `25` staged public-repo files = `222` files); `0` extraneous image metadata chunks in shipped PNG/WebP assets |

---

## 2. Controlled Performance Measurements

> **Laboratory vs. real-world note:** Timings below were measured on an Apple Silicon desktop (`darwin/arm64`, Node `v26.15.1`) against localhost with zero simulated network latency. Real-world latency depends on device CPU, browser engine, storage contention, network round-trip time, and workspace size.

### Core Data, Document & Synchronization Engine (Node.js)

| Metric | Median (p95) | Workload & Context |
|---|---:|---|
| Search across `10,000` tasks | **5.16 ms** *(p95 7.28 ms)* | Diacritic-insensitive search across `10,000` tasks (`~6.24 MB` JSON book) |
| Home insights across `10,000` tasks | **2.99 ms** *(p95 3.54 ms)* | Computing dashboard progress and momentum across `10,000` tasks |
| Calendar Month / 30-day Agenda (`10,000` tasks) | **1.73 ms / 1.44 ms** | Generating calendar views across `10,000` tasks |
| Sync diff across `10,000` tasks | **8.78 ms** *(p95 9.56 ms)* | `diffBooksToOps()` comparison across `10,000` tasks |
| Single-list outline / visibility (`2,000` tasks) | **0.07 ms / 0.51 ms** | Flat-array heading outline and visible-row computation |
| Large 500-block Page validation & normalize | **0.48 ms / 0.45 ms** | `123.5 KB` `NoteDocument v1` (40×8 table, code, embedded checklist, rich blocks) with strict key allowlists |
| Large 500-block Page Markdown export / search | **0.15 ms / 2.66 ms** | Full Markdown serialization and text search on a 500-block Page |
| Rich-text paste consolidation (`152 → 4` blocks) | **0.58 ms** *(p95 1.34 ms)* | HTML-to-AST parse and flow consolidation |

### Browser Load & Responsiveness

- **Cold-load PWA (`1,000` synthetic tasks across `10` lists, Headless Chrome `1280×820`, `ignoreCache: true`):** Measured `LCP = 88 ms` and `CLS = 0` (`<= 0.1` Good threshold).
- **Interactive responsiveness:** Health & Diagnostics panel renders in `< 5 ms`; Space/Checklist/Page navigation avoids full sidebar rebuilds; multi-item deletion runs in a single batched pass with key-only snapshot pruning.

---

## 3. Footprint, Dependencies & Reproducible Packaging

Sizes below distinguish **raw uncompressed size**, **gzip-compressed transfer size** (level 9), **installed Service Worker precache size**, and **packaged release archive size**.

### Build & Installed Footprint

| Artifact / Scope | Files | Raw Size | Gzip (level 9) | Notes |
|---|---:|---:|---:|---|
| Standalone HTML *(internal/recovery reference)* | 1 | **769,593 bytes** (`770 KB`) | **226,949 bytes** (`227 KB`) | Self-contained HTML with inline CSS/JS; zero network/sync code; not published as a web download |
| **Linenbook Offline PWA** — installed app shell *(Service Worker precache)* | 9 | **791,009 bytes** | **239,192 bytes** | Assets stored in Cache Storage (`index.html`, `styles.css`, `app.js`, `manifest.webmanifest`, SVG + 4 PNG icons) |
| **Linenbook Offline PWA** — full static directory | 17 | **1,090,307 bytes** | **522,993 bytes** | Includes `404.html`, 4 uncached PWA install screenshots, `sw.js`, `_headers`, `version.json` |
| **Linenbook Self-Hosted PWA** — installed app shell *(Service Worker precache)* | 9 | **871,721 bytes** | **260,987 bytes** | Includes passkey auth & Sync Protocol v5 client; zero third-party client runtime packages |
| **Linenbook Self-Hosted PWA** — full static directory | 17 | **1,170,881 bytes** | **544,784 bytes** | Includes `404.html`, 4 uncached PWA install screenshots, `sw.js`, `_headers`, `version.json` |

### Official Release Archives & Checksum Inventory

Packaging `v2.3.3-r2` produces **63 checksummed release files** (`18` Offline PWA + `41` Self-Hosted + `4` root release metadata files; `64` total including `CHECKSUMS.txt`) and **4 deterministic release archives** (`ARCHIVE_CHECKSUMS.txt`):

| Release Archive | Included Files | Archive Size (bytes) |
|---|---:|---:|
| `linenbook-offline-pwa-v2.3.3-r2.tar.gz` | 18 | **526,947** |
| `linenbook-offline-pwa-v2.3.3-r2.zip` | 18 | **528,304** |
| `linenbook-self-hosted-v2.3.3-r2.tar.gz` | 41 | **614,985** |
| `linenbook-self-hosted-v2.3.3-r2.zip` | 41 | **626,646** |

*Note:* Summary kilobyte displays use `1 KB = 1,000 bytes` (`769,593 bytes ≈ 770 KB`, or `751.6 KiB`).

### Dependencies & Supply Chain

- **Production client runtime dependencies:** **`0`** across Standalone HTML, Linenbook Offline PWA, and Linenbook Self-Hosted PWA.
- **Optional Self-Hosted server dependencies (`server/`):** `1` direct exact-pinned dependency (`@simplewebauthn/server@13.3.3`) with `22` exact-pinned transitive packages (`23` total in `server/package-lock.json`), attributed with verbatim licenses in **[THIRD_PARTY_NOTICES.md](../THIRD_PARTY_NOTICES.md)** and inventoried in **[docs/SBOM.json](./SBOM.json)**.
- **Dependency vulnerability audit:** **`0` known vulnerabilities** reported by `npm audit --omit=optional` across root dev tooling and `server/` at verification time.

---

## 4. Compatibility, Migration, Recovery & Offline Isolation

- **Historical backup migrations:** Verified lossless forward migration from `v1 → v2 → v3 → v4 → v5 → v6`, preserving legacy `listbook.v1`–`v5` keys untouched for rollback safety. Future schema versions (`version > 6`) lock read-only without mutating data.
- **Local attachments & Complete Backups:** Magic-byte validated PNG, JPEG, WebP, GIF images and PDFs (`<= 8192×8192 px`, `10 MiB` image / `15 MiB` PDF / `30` per page / `150 MiB` total), lossless EXIF/XMP metadata stripping on new image imports, ZIP zip-slip and Unix symlink rejection, mandatory SHA-256 verification, optional `AES-256-GCM` encryption (`PBKDF2-HMAC-SHA256`, `600,000` iterations, AAD header binding), and atomic restore rollback.
- **Offline isolation:** `Linenbook Offline` enforces strict non-inline CSP (`connect-src 'none'` on documents, scoped `/sw.js` `connect-src 'self'`, static `404.html`), contains zero `/api/` or WebAuthn symbols, and reloads cleanly offline under Service Worker control.
- **Self-Hosted D1 & mixed-version sync safety:** Additive D1 migration `0005` matches a fresh 15-table `server/schema.sql` install across the full chain from `v2.0.0`. Older `v4` clients and non-Toggle clients encountering Toggle documents receive HTTP `426 Upgrade Required` with atomic rollback while preserving queued local edits.

---

## 5. External HTTP Security Header Assessments (December 30, 2026)

Both live Cloudflare Pages production surfaces were assessed independently for HTTP transport and browser security response headers on **December 30, 2026** (header and transport scope only; not comprehensive security certification):

| Assessment | Website (`linenbook.pages.dev`) | Application (`linenbook-app.pages.dev`) |
|---|---|---|
| **SecurityHeaders.com** *(browser-confirmed)* | **A+ · `6/6`** — [View report](https://securityheaders.com/?q=https%3A%2F%2Flinenbook.pages.dev%2F&followRedirects=on) | **A+ · `6/6`** — [View report](https://securityheaders.com/?q=https%3A%2F%2Flinenbook-app.pages.dev%2F&followRedirects=on) |
| **Mozilla HTTP Observatory** *(algorithm v6, API-verified)* | **A+ · `145/100`** — [View report](https://developer.mozilla.org/en-US/observatory/analyze?host=linenbook.pages.dev) | **A+ · `140/100`** — [View report](https://developer.mozilla.org/en-US/observatory/analyze?host=linenbook-app.pages.dev) |
| **Observatory checks passed** | **`12/12`** (`0` failed; scan `#143554867`) | **`12/12`** (`0` failed; scan `#143554868`) |

- **Methodology:** Mozilla HTTP Observatory scores and live HTTPS response headers were verified programmatically via API and `curl -sI`; SecurityHeaders.com `A+ · 6/6` reports (behind a non-browser anti-bot challenge) were observed directly in a standard browser on the same date.
- **Why `140/100` vs. `145/100`:** Both pass `12/12` checks. `linenbook.pages.dev` declares `default-src 'none'` (`+10` CSP bonus), while `linenbook-app.pages.dev` uses `default-src 'self'` with `connect-src 'none'` and `img-src 'self' data: blob:` for local attachment previews (`+5` CSP bonus).

---

## 6. Verification Environment

- **Host:** Apple Silicon macOS (`darwin/arm64`), Node.js `v26.15.1`, npm `11.21.3`.
- **Browsers:** Headless Google Chrome (`1280×820` desktop & `390×844` mobile viewports) and Headless Mozilla Firefox Gecko against a local static server replicating strict production headers.
- **Self-Hosted D1:** Real local Cloudflare `workerd`/Miniflare runtime executing SQLite/D1 queries with Cloudflare's `100`-bound-parameter limit.

---

## 7. Independently Verifying Official Releases

Download release archives, checksum manifests, and detached Minisign signatures from GitHub Releases (see **[docs/RELEASE_SECURITY.md](./RELEASE_SECURITY.md)** for full cross-platform signing verification):

```bash
# 1. Verify cryptographic publisher signatures (Minisign)
minisign -Vm ARCHIVE_CHECKSUMS.txt -P RWQBaoX9+QkjxqSWxwC6+RP2arsrxwL4sYL2DOIV7HzgpBEJSAqFlaJ+
minisign -Vm CHECKSUMS.txt -P RWQBaoX9+QkjxqSWxwC6+RP2arsrxwL4sYL2DOIV7HzgpBEJSAqFlaJ+

# 2. Verify downloaded release archives
shasum -a 256 -c ARCHIVE_CHECKSUMS.txt

# 3. Verify an unpacked edition against CHECKSUMS.txt
grep 'linenbook-offline-pwa-v2.3.3-r2/' CHECKSUMS.txt | shasum -a 256 -c -
grep 'linenbook-self-hosted-v2.3.3-r2/' CHECKSUMS.txt | shasum -a 256 -c -
```

Inside an unpacked `linenbook-self-hosted-v2.3.3-r2` directory (Node.js `22.13+`):

```bash
cd linenbook-self-hosted-v2.3.3-r2
npm ci --prefix server
npm audit --prefix server
npm run selfhost:check-migrations
npm run selfhost:upgrade-plan -- --from=2.3.2 --to=2.3.3
```

---

## 8. Known Limitations & Scope Boundaries

- **Laboratory measurements are not universal guarantees:** Local desktop timings cannot predict performance on every phone, tablet, or network condition.
- **Selected mutation testing is not exhaustive:** Detecting `67/67` targeted mutations confirms strong coverage on `67` specific security and data-integrity invariants; it does not prove the absence of defects elsewhere.
- **No formal certification or absolute security claim:** OWASP ASVS 5.0.0 self-assessment ([docs/ASVS_5_0_MATRIX.md](./ASVS_5_0_MATRIX.md)), passive OWASP ZAP scans ([docs/SECURITY_ASSURANCE.md](./SECURITY_ASSURANCE.md)), and external HTTP header checks do not constitute formal third-party certification or active penetration testing.
- **Untested browsers & physical hardware:** Automated browser tests ran in macOS Headless Chrome and Firefox Gecko. Physical Safari (macOS/iOS/iPadOS), Microsoft Edge/MSIX packaging, assistive-technology screen readers (VoiceOver, NVDA, Narrator), physical touchscreens, hardware WebAuthn authenticators, and individual self-hoster Cloudflare deployments remain outside local automated coverage.
