# Linenbook v2.3.3 (Foundation) — Verification & Benchmarks

This document records the automated verification results, performance measurements, artifact footprint, build reproducibility checks, test environments, and known limitations for **Linenbook `v2.3.3` (Foundation)** (`schema v6`, `Sync Protocol v5`, `D1 schema v5`).

All measurements below reflect controlled laboratory verification against the `v2.3.3` release candidate. They are published so users and self-hosters can inspect how Linenbook is tested, verify official release files independently, and understand where automated testing ends.

---

## 1. Verification Progression

The table below tracks how automated verification expanded across `v2.3.3` development checkpoints. **Earlier checkpoint columns (`Engineering baseline` and `Interim verification`) are historical development measurements from prior `v2.3.3` milestones, not additional tests run on top of `Final v2.3.3`.**

| Verification | Engineering baseline | Interim verification | Final v2.3.3 |
|---|---:|---:|---:|
| Automated regression tests | 243/243 | 255/255 | 261/261 |
| Mutations detected *(selected guards)* | 35/35 | 37/37 | 43/43 |
| Static quality gates | 9/9 | 10/10 | 10/10 |
| Browser verification | 15/15 | 15/15 | 15/15 |
| D1 integration | 12/12 | 12/12 | 12/12 |
| Capacity checks | — | 9/9 | 9/9 |
| Branch coverage *(Node V8 suite)* | 73.84% | 73.96% | 74.27% |
| Reproducible build files | — | 209/209 | 210/210 |

*Note on reproducible build files:* Historical checkpoint counts are preserved verbatim (`209/209` at interim verification; `210/210` in the published `v2.3.3` Foundation release after adding `docs/BENCHMARKS.md`). The subsequent December 31, 2026 Security & Supply Chain Assurance update added eight sanitized public repository files (`docs/SECURITY_ASSURANCE.md`, `docs/ASVS_5_0_MATRIX.md`, `docs/RELEASE_SECURITY.md`, `docs/SBOM.json`, `.github/workflows/verify-public-release.yml`, `docs/LINENBOOK_SIGNING_KEY.pub`, `releases/v2.3.3/ARCHIVE_CHECKSUMS.txt.minisig`, `releases/v2.3.3/CHECKSUMS.txt.minisig`), bringing the clean two-build byte-identical tree inventory to **`218/218` files** (`1` standalone HTML + `16` Offline PWA + `16` Self-Hosted PWA + `62` packaged release tree [`61` checksummed files + `CHECKSUMS.txt`] + `5` archive directory [`4` deterministic archives + `ARCHIVE_CHECKSUMS.txt`] + `25` staged public repository files + `93` sanitized public source export files = `218`), with all `100` built application and packaged release files unchanged byte-for-byte from `v2.3.3`.

### What each verification gate covers

- **Automated regression tests (`261/261`):** Node.js built-in test runner (`node:test`) covering schema validation, `v1 → v6` migrations, flat-array section modeling, recurring schedules, civil-date calendars, search, rich-text `NoteDocument v1` AST validation and intelligent paste consolidation, inline `page_ref` hierarchy integrity, multi-selection deduplication, local attachment magic-byte filtering, ZIP and AES-256-GCM encrypted Complete Backups, outbox durability, multi-device conflict resolution, WebAuthn/session/CSRF/rate-limit policy enforcement, property/fuzz/soak tests, and public distribution sanitization.
- **Selected mutation testing (`43/43`):** Fail-closed isolated mutation runner executing 43 targeted mutations against critical security, URL allowlist, prototype-pollution, encryption AAD, session lifetime, CSRF origin, sync protocol version, attachment magic-byte, zip-slip, backup SHA-256, hierarchy cycle, and clipboard depth guards. Every target test file must pass unmutated first; mutated code must remain syntactically valid; only failing test assertions count as detections. This measures test sensitivity to 43 selected security and integrity regressions, **not** exhaustive defect detection.
- **Static quality gates (`10/10`):** Node syntax check across all source/script/test files, TypeScript JSDoc `strictNullChecks` verification on critical boundary modules, DOM/JS sink allowlist check (`0` dynamic HTML sinks; static SVG icon constants only), security documentation and storage-limit contract check, dead-export audit, exact dependency pinning and CycloneDX 1.5 hex-hash SBOM validation, strict CSP and viewport accessibility check, secret/tracked-file hygiene scan, immutable `v1.0.0` baseline check, and canonical release-version consistency check.
- **Browser verification (`15/15`):** Real Headless Chrome end-to-end verification across the internal standalone HTML build (HTTP, `file://`, and unsupported Web Crypto fallback), `Linenbook Offline` PWA (`connect-src 'none'`, Service Worker caching, genuine offline reload, edit-safe update deferral), `Linenbook Self-Hosted` PWA (`1,000`-task cold-load LCP/CLS, scoped `/icon.svg` dark/light CSP), genuine multi-version Service Worker upgrades (`v2.1.0`..`v2.3.2 → v2.3.3`), Spaces, rich-text Pages, attachments, encrypted backups, and Unified Settings.
- **D1 integration (`12/12`):** Local Cloudflare `workerd`/Miniflare D1 verification validating real Cloudflare 100-bound-parameter SQL limits, atomic single-batch sync (`POST /api/sync/v5`), HTTP `426 Upgrade Required` rejection of older `v4` clients, HTTP `503` reconciliation cutover barrier, `docUpdatedAt` note LWW, SQLite JSON1 attachment metadata merge, and HTTP `409` attachment capacity triggers.
- **Capacity checks (`9/9`):** Isolated boundary process runs testing `-1`, `0`, and `+1` byte inputs around the three enforced client import and storage limits (`25 MiB` JSON import, `180 MiB` Complete Backup ZIP archive, and `150 MiB` total local attachments), verifying fail-closed rejection above the cap, zero network requests, and bounded elapsed time and peak RSS.
- **Branch coverage (`74.27%`):** Node V8 branch coverage measured across the unit and integration test suite. Browser-only DOM interaction paths are exercised separately in the Headless Chrome end-to-end suites.

---

## 2. Controlled Performance Measurements

> **Laboratory vs. real-world note:** All timings below were captured on a local Apple Silicon desktop (`darwin/arm64`) under localhost serving with zero simulated network latency. Real-world latency depends on device CPU, browser engine, storage contention, network round-trip time, and workspace size.

### Browser Load & Interaction Performance

| Metric | Measurement | Workload & Context |
|---|---:|---|
| Controlled browser LCP | **76 ms** | Cold-load PWA (`ignoreCache: true`) seeded with `1,000` synthetic tasks across `10` lists in Headless Chrome (`1280×820`, localhost); repeat final release-gate run on the byte-identical build measured `80 ms` |
| Cumulative Layout Shift (CLS) | **0.0151** | Same `1,000`-task cold-load PWA run (`<= 0.1` Good threshold; repeat final release-gate run measured `0.0000`) |
| Startup first paint | **40 → 24 ms** | Cold startup paint optimization across `v2.3.3` (`-40.0%`) |
| Navigation first paint (median) | **13.9 ms** | Click-to-first-paint switching across Spaces, Checklists, and rich-text Pages on a representative workspace (`6` Spaces, `40` Pages/Checklists, `~1,200` tasks, `150`-block document, `150`-task checklist; `0` sidebar DOM rebuilds per switch) |
| Multi-item deletion first paint | **75.5 → 37.2 ms** | Controlled Headless Chrome 5-item sidebar deletion paint improvement (`-50.7%`) |

### Core Data & Synchronization Engine Benchmarks (Node.js)

| Metric | Measurement | Workload & Context |
|---|---:|---|
| Search across 10,000 tasks | **5.34 ms** | Median diacritic-insensitive search across `10,000` tasks (`25` lists, `~6.24 MB` JSON book, including archived items) |
| Sync diff across 10,000 tasks | **15.43 → 8.96 ms** | Median `diffBooksToOps()` comparison across `10,000` tasks (`-41.9%` via zero-allocation structural equality diffing) |
| Bulk hierarchy deletion & sync diff | **33.40 → 12.74 ms** | CPU time for multi-selection hierarchy deletion + outbox diff on a `60`-page, `3`-space (`1.55 MB`) workspace (`-61.9%` via single-pass batched deletion and key-only snapshot pruning) |

---

## 3. Footprint, Dependencies & Reproducible Packaging

Sizes below distinguish **raw uncompressed size**, **gzip-compressed transfer size** (level 9), **installed Service Worker precache size**, and **packaged release archive size** so different packaging formats are never conflated.

### Build & Installed Footprint

| Artifact / Scope | Files | Raw Size | Gzip (level 9) | Notes |
|---|---:|---:|---:|---|
| Complete standalone application *(internal/recovery reference)* | 1 | **725,166 bytes** (`725 KB`) | **213,862 bytes** (`214 KB`) | Single self-contained HTML file with inline CSS/JS; zero network/sync code; not published as a public web download |
| **Linenbook Offline PWA** — installed app shell *(Service Worker precache)* | 9 | **746,602 bytes** | **225,944 bytes** | Exact assets stored in Cache Storage (`index.html`, `styles.css`, `app.js`, `manifest.webmanifest`, SVG + 4 PNG icons) |
| **Linenbook Offline PWA** — full deployed static directory | 16 | **1,032,845 bytes** | **495,446 bytes** | Includes `281,410 bytes` of 4 PWA install screenshots (excluded from Service Worker precache), `sw.js`, `_headers`, `version.json` |
| **Linenbook Self-Hosted PWA** — installed app shell *(Service Worker precache)* | 9 | **825,927 bytes** | **247,173 bytes** | Includes passkey auth & Protocol v5 sync client; zero third-party client runtime packages |
| **Linenbook Self-Hosted PWA** — full client static directory | 16 | **1,112,004 bytes** | **516,651 bytes** | Includes `281,410 bytes` of 4 uncached PWA install screenshots, `sw.js`, `_headers`, `version.json` |

### Official Release Archives & Checksum Inventory

Running the deterministic packager produces **61 checksummed release files** (`17` Offline PWA + `40` Self-Hosted + `4` root release metadata files; `62` total including `CHECKSUMS.txt`) and **4 deterministic release archives** (`ARCHIVE_CHECKSUMS.txt`):

| Release Archive | Included Files | Archive Size (bytes) |
|---|---:|---:|
| `linenbook-offline-pwa-v2.3.3.tar.gz` | 17 | **499,886** |
| `linenbook-offline-pwa-v2.3.3.zip` | 17 | **500,510** |
| `linenbook-self-hosted-v2.3.3.tar.gz` | 40 | **579,451** |
| `linenbook-self-hosted-v2.3.3.zip` | 40 | **591,100** |

*Note:* Binary sizes use `1 KB = 1,000 bytes` in summary displays (`725,166 bytes ≈ 725 KB`, or `708.2 KiB`).

### Dependencies & Supply Chain

- **Production client runtime dependencies:** **`0`** across Standalone HTML, Linenbook Offline PWA, and Linenbook Self-Hosted PWA (verified automatically against the bundler import graph).
- **Optional Self-Hosted server dependencies (`server/`):** `1` direct exact-pinned dependency (`@simplewebauthn/server@13.3.3`) with `22` exact-pinned transitive packages (`23` total in `server/package-lock.json`), fully attributed with verbatim license texts in [THIRD_PARTY_NOTICES.md](../THIRD_PARTY_NOTICES.md). Installed exclusively inside the self-hoster's own Cloudflare Worker, never in client browsers.
- **Dependency vulnerability audit:** **`0` known dependency vulnerabilities** reported by `npm audit` across root development tooling and `server/` dependencies at the time of `v2.3.3` verification.
- **Build reproducibility:** **`210/210` byte-identical files** across two clean builds from scratch (including all built editions, release bundles, archives, checksums, and staged public files), with `0` extraneous image metadata chunks (EXIF, XMP, `tIME`, `tEXt`, `iTXt`, `zTXt`) detected in shipped PNG/WebP assets.

---

## 4. Compatibility, Migration, Recovery & Offline Isolation Verification

- **Historical backup migrations:** Automated tests verify lossless forward migration across every historical backup schema (`v1 → v2 → v3 → v4 → v5 → v6`), promoting named groups to Spaces while keeping legacy `listbook.v1`–`v5` keys untouched for rollback safety. Future schema versions (`version > 6`) are rejected cleanly without mutating local data.
- **Rollback protection:** If a rolled-back application build encounters a newer local schema or future versioned storage key (`listbook.v7+`), storage locks read-only and preserves raw JSON download rather than silently overwriting data.
- **Backup & attachment integrity:** Local PNG, JPEG, WebP, GIF images and PDF files are magic-byte validated (rejecting SVG, HTML, XML, JavaScript, executables, and polyglots), stored strictly in local IndexedDB (`listbook-attachments`), and bounded to `10 MiB` per image (`8192×8192 px`), `15 MiB` per PDF, `30` per page, and `150 MiB` total. Complete Backups (`.zip` and `LNBKENC1` AES-256-GCM `.enc.linenbook` with PBKDF2-HMAC-SHA256 `600,000` iterations and header AAD binding) enforce mandatory `bookSha256` and per-attachment SHA-256 checks, zip-slip protection, and atomic restore rollback.
- **Offline isolation:** `Linenbook Offline` enforces strict non-inline CSP (`default-src 'self'; connect-src 'none'; img-src 'self' data: blob:; script-src 'self'; style-src 'self'; object-src 'none'; form-action 'none'; base-uri 'none'; frame-ancestors 'none'`) with scoped `/sw.js` `connect-src 'self'` solely for app-shell updates, contains zero `/api/` or WebAuthn symbols, and reloads cleanly while offline under Service Worker control.
- **Self-Hosted D1 migrations & protocol safety:** `0005_v2_3_3.sql` plus idempotent `0005_post_deploy_reconcile.sql` match a fresh 15-table `server/schema.sql` install across the full incremental chain from `v2.0.0 → v2.3.3`. Stale `v2.3.2` (`Sync Protocol v4`) clients receive HTTP `426 Upgrade Required` before any read or write while retaining queued offline edits safely until reloaded.

---

## 5. External HTTP Security Header Assessments (December 30, 2026)

In addition to the controlled application benchmarks above, both live Cloudflare Pages production surfaces were assessed independently for HTTP transport and browser security response headers on **December 30, 2026**.

> **Scope note:** External header scanners evaluate live HTTPS response headers (`Content-Security-Policy`, `Strict-Transport-Security`, `X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`, `Permissions-Policy`, `Cross-Origin-Opener-Policy`, `Cross-Origin-Resource-Policy`) and redirect/HSTS posture. They are separate from application runtime benchmarks and do **not** constitute a comprehensive application security audit or formal security certification.

| Assessment | Website (`linenbook.pages.dev`) | Application (`linenbook-app.pages.dev`) |
|---|---|---|
| **SecurityHeaders.com** *(founder browser-confirmed)* | **A+ · `6/6`** assessed headers present — [View report](https://securityheaders.com/?q=https%3A%2F%2Flinenbook.pages.dev%2F&followRedirects=on) | **A+ · `6/6`** assessed headers present — [View report](https://securityheaders.com/?q=https%3A%2F%2Flinenbook-app.pages.dev%2F&followRedirects=on) |
| **Mozilla HTTP Observatory** *(algorithm v6, API-verified)* | **A+ · `145/100`** (maximum achievable score) — [View report](https://developer.mozilla.org/en-US/observatory/analyze?host=linenbook.pages.dev) | **A+ · `140/100`** — [View report](https://developer.mozilla.org/en-US/observatory/analyze?host=linenbook-app.pages.dev) |
| **Observatory checks passed** | **`12/12`** (`0` failed; scan `#143554867`) | **`12/12`** (`0` failed; scan `#143554868`) |

### Verification methodology (automated vs. founder-observed)

- **Automated verification (December 30, 2026):** Both Mozilla HTTP Observatory scores (`145/100` for `linenbook.pages.dev` and `140/100` for `linenbook-app.pages.dev`, `12/12` checks passed on each) were independently verified programmatically via the official Mozilla HTTP Observatory v2 API (`observatory-api.mdn.mozilla.net/api/v2/scan` and `/api/v2/analyze`). Direct HTTPS response-header inspection (`curl -sI`) also independently confirmed all six security headers (`Strict-Transport-Security`, `Content-Security-Policy`, `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, `Referrer-Policy: no-referrer`, and `Permissions-Policy`) served live on both origins.
- **Founder browser observation (December 30, 2026):** Because `securityheaders.com` gates automated non-browser clients behind an anti-bot challenge (`HTTP 403`), both SecurityHeaders.com **`A+ · 6/6`** reports (as well as the live Mozilla HTTP Observatory web views for both hostnames) were personally observed and confirmed by the founder in a standard browser on December 30, 2026.

### Why `linenbook-app.pages.dev` scores `140/100` vs. `145/100`

Both hostnames pass all **`12/12`** Mozilla HTTP Observatory checks (`0` failed) and earn identical modifiers on `Strict-Transport-Security` (`+5`, preloaded), `Cross-Origin-Opener-Policy: same-origin` (`+10`), `Cross-Origin-Resource-Policy: same-origin` (`+10`), `Referrer-Policy: no-referrer` (`+5`), `X-Frame-Options` via CSP `frame-ancestors 'none'` (`+5`), and `X-Content-Type-Options: nosniff` (`0`).

The 5-point difference comes solely from Mozilla's CSP extra-credit tier:

- **`linenbook.pages.dev`** earns `+10` (`csp-implemented-with-no-unsafe-default-src-none`) using `default-src 'none'; img-src 'self'; style-src 'self'; script-src 'self'; font-src 'none'; connect-src 'none'; object-src 'none'; form-action 'none'; base-uri 'none'; frame-ancestors 'none'`.
- **`linenbook-app.pages.dev`** earns `+5` (`csp-implemented-with-no-unsafe`) because its Offline PWA shell declares `default-src 'self'` (alongside `connect-src 'none'`, `script-src 'self'`, `style-src 'self'`, `worker-src 'self'`, `manifest-src 'self'`, `img-src 'self' data: blob:` for local IndexedDB attachment previews, `object-src 'none'`, `form-action 'none'`, `base-uri 'none'`, and `frame-ancestors 'none'`). Application security policies were intentionally left unchanged.

---

## 6. Verification Environment & Methodology

- **Host environment:** Apple Silicon macOS (`darwin/arm64`), Node.js `v26.15.1` (LTS), npm `11.21.3`.
- **Browser environment:** Headless Google Chrome (`1280×820` desktop viewport and `390×844` mobile viewport checks) against a local static HTTP server replicating Cloudflare Pages headers and strict CSP.
- **LCP & CLS measurement:** Measured with standard `PerformanceObserver` entries (`largest-contentful-paint` and `layout-shift` excluding `hadRecentInput`) after seeding `localStorage['listbook.v6']` with `1,000` synthetic tasks across `10` lists and executing a cache-bypassing reload (`ignoreCache: true`).
- **Node benchmarks:** Each scale (`100`, `1,000`, `5,000`, `10,000` tasks) runs a warm-up pass followed by repeated timed iterations (`15` runs for `<= 1,000`, `7` runs for `>= 5,000`) reporting median and p95 latency via `performance.now()`.
- **Self-hosted D1 simulation:** Real local Cloudflare `workerd`/Miniflare runtime executing actual SQL statements against SQLite/D1 with Cloudflare's `100`-bound-parameter enforcement.

---

## 7. Independently Verifying Official Releases

Anyone can verify the integrity, offline isolation, and self-hosted packaging of `v2.3.3` directly from the official release assets:

### Verify release archive & file checksums

Download the archives and checksum manifests from the [Linenbook `v2.3.3` GitHub Release](https://github.com/Linenbook/linenbook/releases/tag/v2.3.3) (manifests are also archived in [`releases/v2.3.3/`](../releases/v2.3.3/)):

```bash
# 1. Verify the downloaded .tar.gz and .zip archives
shasum -a 256 -c ARCHIVE_CHECKSUMS.txt

# 2. Verify an unpacked edition against CHECKSUMS.txt
grep 'linenbook-offline-pwa-v2.3.3/' CHECKSUMS.txt | shasum -a 256 -c -
grep 'linenbook-self-hosted-v2.3.3/' CHECKSUMS.txt | shasum -a 256 -c -
```

### Verify Self-Hosted migrations, upgrade plan & dependencies

Inside an unpacked `linenbook-self-hosted-v2.3.3` directory (requires Node.js `22.13+`):

```bash
cd linenbook-self-hosted-v2.3.3
npm ci --prefix server
npm audit --prefix server
npm run selfhost:check-migrations
npm run selfhost:upgrade-plan -- --from=2.3.2 --to=2.3.3
```

### Verify Offline PWA headers & zero-network runtime

Inspect `https://linenbook-app.pages.dev` in browser DevTools (Network tab) or via `curl -sI`:

- Confirm `Content-Security-Policy` includes `connect-src 'none'`, `script-src 'self'`, `style-src 'self'`, `object-src 'none'`, and `frame-ancestors 'none'`.
- Confirm `/version.json` reports `"version": "2.3.3"`, `"edition": "offline-pwa"`, `"schemaVersion": 6`, and `"syncProtocolVersion": null`.
- Switch the browser to **Offline** mode in DevTools after initial load and confirm full reload, task/page editing, and backup export continue without network access.

*(Note: The internal unit, mutation, browser-smoke, and microbenchmark test harness resides in the private development repository alongside the original source tree.)*

---

## 8. Known Limitations & Scope Boundaries

- **Laboratory results are not universal guarantees:** Local desktop measurements cannot predict performance on every phone, tablet, low-memory browser, or constrained mobile network.
- **Selected mutation testing is not exhaustive:** Detecting `43/43` targeted mutations verifies strong test coverage on 43 specific security and integrity invariants; it does not prove that no undetected bugs exist elsewhere.
- **Coverage is incomplete by design in Node:** `74.27%` V8 branch coverage covers pure logic, schema, sync, storage, and security modules exercised in Node.js; interactive UI paths are verified through browser end-to-end checks rather than synthetic DOM unit mocks.
- **Cryptographic release verification, OWASP ASVS 5.0.0 self-assessment & passive ZAP summary:** See **[docs/SECURITY_ASSURANCE.md](./SECURITY_ASSURANCE.md)**, **[docs/ASVS_5_0_MATRIX.md](./ASVS_5_0_MATRIX.md)**, **[docs/RELEASE_SECURITY.md](./RELEASE_SECURITY.md)**, **[docs/SBOM.json](./SBOM.json)**, and **[SECURITY.md](../SECURITY.md)**.
- **No formal certification or absolute security claim:** OWASP ASVS 5.0.0 (self-assessment across all 253 L1 & L2 requirements; see [docs/ASVS_5_0_MATRIX.md](./ASVS_5_0_MATRIX.md)) and NIST SSDF practices are used as ongoing engineering references, not as formal third-party certification. External HTTP header scans (`SecurityHeaders.com`, `Mozilla HTTP Observatory`) verify response-header and transport configuration only, and passive OWASP ZAP scans do not constitute penetration testing. No software can guarantee absolute security, and a `0`-vulnerability audit reflects advisories known at the time of verification only.
- **External managed security scanning:** An external hosted/managed automated security scan requiring separate third-party service authorization could not be completed during release verification and is not claimed.
- **Manual physical-device & operator verification boundaries:** Automated browser verification ran in macOS Headless Chrome. Physical Safari on iOS/iPadOS/macOS, Firefox desktop, Android Chrome, Windows Edge/MSIX packaging, assistive-technology screen readers (VoiceOver, NVDA, Narrator), third-party passkey provider sync behavior, and individual self-hoster Cloudflare configurations remain outside automated test coverage.
- **No competitor superiority claims:** These measurements describe Linenbook's own engineering characteristics and progression across versions; they make no claim of independently established superiority over other products.
