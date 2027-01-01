# Linenbook v2.3.3-r1 — Security & Supply Chain Assurance

This document summarizes Linenbook's current security controls, OWASP ASVS 5.0.0 self-assessment, passive verification results, cryptographic inventory, release signing practices, and explicit architectural boundaries for **Linenbook `v2.3.3-r1` (Foundation)** (`schema v6`, `Sync Protocol v5`, `D1 schema v5`).

> **Assurance & Non-Certification Notice:** Every measure below is published so users and self-hosters can inspect Linenbook's real controls, verify official releases independently, and see explicit limitations. **Linenbook does not claim formal OWASP certification, third-party penetration testing, SLSA build provenance, or absolute security.**

---

## 1. OWASP ASVS 5.0.0 Self-Assessment (All 345 Requirements)

Linenbook `v2.3.3-r1` was self-assessed against all **345 official requirements** (`70` Level 1, `183` Level 2, and `92` Level 3) of the **[OWASP Application Security Verification Standard (ASVS) 5.0.0](https://owasp.org/www-project-application-security-verification-standard/)** (`v5.0.0_release`, chapters `V1–V17`), updated **January 1, 2027**.

**Assessed boundaries:** Standalone HTML reference, Public Offline PWA (`linenbook-app.pages.dev`), Self-Hosted PWA, Cloudflare Worker API, Authentication & Sessions, D1 Persistence, Synchronization, Rich-Text & Toggle AST Handling, Clipboard Imports, Local Attachments, Encrypted Backups & Recovery, Data Lifecycle, and Software Distribution Integrity.

| Level Scope | Official Reqs | Applicable | Verified | Implemented *(not indep. verified)* | Partially Satisfied | Not Satisfied | Not Tested | Not Applicable | Verified % of Applicable |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **Level 1 (L1)** | 70 | 50 | **48** | 0 | 2 | 0 | 0 | 20 | **96.0%** |
| **Level 2 (L2)** | 183 | 106 | **102** | 0 | 1 | 3 | 0 | 77 | **96.2%** |
| **Cumulative L1 + L2** | **253** | **156** | **150** | **0** | **3** | **3** | **0** | **97** | **96.2%** |
| **Level 3 (L3)** | 92 | 65 | **50** | 0 | 10 | 5 | 0 | 27 | **76.9%** |
| **Cumulative L1 + L2 + L3** | **345** | **221** | **200** | **0** | **13** | **8** | **0** | **124** | **90.5%** |

*Historical baseline:* The initial `v2.3.3` self-assessment (Levels 1 and 2) verified `131 / 156` applicable requirements (`84.0%`). Applicability denominators for Levels 1 and 2 (`50` L1, `106` L2) remain unchanged.

### Key Implemented Protections

- **Passkey Authentication & Hardened Sessions:** WebAuthn passkeys (`userVerification: 'required'`), single-use `140`-bit CSPRNG recovery codes (preserving backward compatibility with earlier 80-bit codes until rotated), `__Host-lb_session` HTTPS cookies (`Path=/; HttpOnly; SameSite=Strict; Secure`, zero `Domain`), atomic session token rotation on step-up re-authentication, a `20`-session per-owner LRU cap, step-up confirmation on remote session revocation, and proactive in-app cross-device alerts for recent auth failures and credential updates (`passkey_added`, `passkey_removed`, `recovery_codes_regenerated`, `sessions_revoked_others`).
- **Strict Browser, Transport & Framing Defenses:** Non-inline Content Security Policy across both PWAs (`connect-src 'none'` on Offline PWA; same-origin privacy-safe `report-uri /api/csp-report` with pre-read `4 KiB` UTF-8 byte cap on Self-Hosted PWA), one-year HSTS with `includeSubDomains` (safe on PSL-isolated `*.pages.dev` / `*.workers.dev`; self-hosters on custom domains should confirm all subdomains serve HTTPS), static `404.html` pages and a strict Worker static file-extension allowlist, plain-HTTP rejection (`426`) on API routes, HTTP request framing and CR/LF header rejection (preserving Cloudflare's edge-normalized `Connection: Keep-Alive` while rejecting disallowed hop-by-hop headers), `Sec-Fetch-Site: cross-site` blocking, and explicit `405` method enforcement. *Local-vs-live boundary:* HSTS `; includeSubDomains` and `404.html` on `linenbook-app.pages.dev` are verified in the `v2.3.3-r1` release candidate and take effect live upon deployment.
- **Rich-Text, Attachment & Backup Integrity:** Inert `DOMParser` HTML sanitization into a strict key-allowlisted `NoteDocument v1` JSON AST (zero raw HTML rendered), magic-byte and dimension validation for local attachments, lossless client-side PNG/JPEG/WebP metadata stripping on new imports (preserving ICC profiles and rotated JPEG `Orientation 2..8` EXIF so portrait photos stay upright while still stripping separate XMP segments), ZIP zip-slip and Unix symlink rejection, mandatory SHA-256 verification, and optional `AES-256-GCM` encrypted backups.
- **Privacy-Safe Security Observability:** Bounded IP-free D1 `security_events` for owner review plus structured Worker runtime logs (`console.log`/`warn`/`error`, zero D1 write amplification) covering denied and sensitive-read authorization decisions, security-control rejections, and redacted server errors.
- **Live Transport & Operator Verification *(Cloudflare-Managed Edge)*:** Passive `openssl` and DNS verification on `linenbook.app`, `linenbook.pages.dev`, and `linenbook-app.pages.dev` confirmed TLS 1.3 preferred (TLS 1.0/1.1 rejected), active Encrypted Client Hello (`ech` HTTPS DNS records), active Let's Encrypt CRL revocation distribution, and `.app`/`.dev` HSTS preloading. A live Cloudflare account audit (January 1, 2027) confirmed sole-administrator access, 2FA enabled, zero personal or account API tokens, and reviewed OAuth permissions (closing `V13.3.1` and `V13.3.2` for the primary deployment; independent self-hosters remain responsible for their own Cloudflare accounts).

### Explicit Limitations & Architectural Boundaries

- **Local-First Device Storage (`V7.4.2`, `V14.3.1`, `V14.3.3`):** Offline workspaces intentionally persist in browser `localStorage` and `IndexedDB`. Signing out of sync intentionally preserves local notes unless the user chooses **Clear Local Data**. On shared computers, use a separate OS user or private browser profile.
- **Local Attachments (`V5.4.3`, `V14.2.8`):** Attachments stay strictly device-local and are never uploaded to a server; there is no server-side antivirus scanner. New PNG, unrotated JPEG, and WebP imports strip EXIF/XMP/comment chunks losslessly, whereas rotated JPEGs (`Orientation 2..8`) keep their EXIF `APP1` segment to preserve upright display (separate XMP segments are still stripped), and GIF/PDF files are kept byte-for-byte on device without metadata rewriting.
- **In-App Auth Alerts Only (`V6.3.5`, `V6.3.7`):** By privacy-first zero-PII design, Linenbook collects no email address, phone number, IP geolocation, or device-posture history. Signed-in devices display in-app notices for failed logins, recovery-code use, passkey changes, recovery-code regeneration, and session evictions/revocations, without out-of-band email/SMS alerts or location/device anomaly detection.
- **Cloudflare Free Tier & Operator Custody (`V12.1.2`, `V13.3.3–V13.3.4`, `V16.4.3`):** Live probes confirmed Cloudflare Free Tier Universal SSL still allows fallback TLS 1.2 `ECDHE-ECDSA-AES128-SHA` (disabling CBC fallbacks requires TLS 1.3 minimum enforcement on a custom zone or paid Advanced Certificate Manager). Independent self-hosters manage their own Cloudflare Secrets (`BOOTSTRAP_TOKEN` deletion and recovery-code rotation warnings are surfaced in status), Cloudflare Workers Logs retention, and optional paid log shipping (no external SIEM is required by default).
- **Zero-Telemetry, Browser & Hardware Boundaries (`V2.4.2`, `V3.4.7`, `V3.7.3`, `V3.7.4`, `V4.1.5`, `V8.1.3`, `V8.1.4`, `V8.2.4`, `V11.7.1`, `V11.7.2`):** Offline PWA omits CSP reporting to preserve `connect-src 'none'`; Linenbook deliberately avoids IP/geolocation/device profiling; external links open with `rel="noopener noreferrer"` without an interstitial dialog; JavaScript strings cannot guarantee deterministic memory zeroization; and confidential-computing full-memory encryption is outside browser/Workers control.

Read the complete 345-requirement table in **[docs/ASVS_5_0_MATRIX.md](./ASVS_5_0_MATRIX.md)**.

---

## 2. Browser Security Expectations & Fallback Behavior

Linenbook expects a modern browser supporting **HTTPS**, **HSTS**, **CSP Level 2/3**, **COOP/CORP**, **`SameSite=Strict` cookies**, **Web Crypto (`crypto.subtle` & `crypto.getRandomValues`)**, **IndexedDB**, and (for optional self-hosted sync) **WebAuthn (`PublicKeyCredential`)**.

- **Missing Web Crypto:** Creating or decrypting encrypted `.enc.json` / `.enc.linenbook` backups fails closed with a clear notice; normal offline editing remains available.
- **Missing WebAuthn or Non-HTTPS Context:** Self-hosted passkey sign-in and enrollment are blocked cleanly without affecting offline use.
- **Missing File System Access API:** Automatic disk backup gracefully falls back to manual JSON and Complete Backup downloads.
- **Future Schema (`version > 6`) or Missing Sync Capability (`HTTP 426`):** The client fails closed without mutating stored data and prompts you to update safely.

---

## 3. OWASP ZAP Passive Assessment

A strictly **passive** assessment was conducted on **December 31, 2026** using **[OWASP ZAP 2.17.1](https://www.zaproxy.org/)** (passive spider + explicit GET inspection; zero active payloads or exploitation) against three disposable local `127.0.0.1` targets with synthetic data and production `_headers` CSP:

| Local Disposable Target | URLs Checked | High | Medium | Low | Info | Triage Disposition |
|---|---:|---:|---:|---:|---:|---|
| **Official Website** (`website/`) | 42 crawled + 10 explicit | **0** | **0** | **0** | **0** | Clean — zero passive alerts. |
| **Linenbook Offline PWA** (`dist/offline-pwa/`) | 13 crawled + 7 explicit | **0** | **0** | 1 *(5 inst.)* | 2 *(3 inst.)* | False positives / expected info only. |
| **Linenbook Self-Hosted PWA + Synthetic Worker** | 13 crawled + 9 explicit | **0** | **0** | 1 *(5 inst.)* | 2 *(3 inst.)* | False positives / expected info only. |

**Disposition of observations:**
1. **`Timestamp Disclosure - Unix` (Plugin `10096`, Low — 5 instances in `/app.js`):** False positive — matches five standard NIST FIPS 180-4 SHA-256 round constants in the fallback SHA-256 helper.
2. **`Information Disclosure - Suspicious Comments` (Plugin `10027`, Info — 1 instance in `/sw.js`):** False positive — matched the word `from` in a Service Worker comment about redirect handling.
3. **`Modern Web Application` (Plugin `10109`, Info — 2 instances on `/`):** Expected notice confirming a client-rendered PWA shell.

> **Limitation:** Passive ZAP inspection checks static HTTP responses and headers only; it does not perform active fuzzing or penetration testing.

---

## 4. External HTTP Security Header Assessments

Both live Cloudflare Pages production surfaces were assessed on **December 30, 2026** (HTTP response headers and transport only; not comprehensive security certification):

- **Official Website (`linenbook.pages.dev`):** SecurityHeaders.com **A+ · `6/6`** ([Report](https://securityheaders.com/?q=https%3A%2F%2Flinenbook.pages.dev%2F&followRedirects=on)) · Mozilla HTTP Observatory **A+ · `145/100`** (`12/12` checks passed, [Report](https://developer.mozilla.org/en-US/observatory/analyze?host=linenbook.pages.dev))
- **Public Offline PWA (`linenbook-app.pages.dev`):** SecurityHeaders.com **A+ · `6/6`** ([Report](https://securityheaders.com/?q=https%3A%2F%2Flinenbook-app.pages.dev%2F&followRedirects=on)) · Mozilla HTTP Observatory **A+ · `140/100`** (`12/12` checks passed, [Report](https://developer.mozilla.org/en-US/observatory/analyze?host=linenbook-app.pages.dev))

See [docs/BENCHMARKS.md](./BENCHMARKS.md#5-external-http-security-header-assessments-december-30-2026) for methodology details.

---

## 5. Cryptographic Inventory & Post-Quantum Path

| Use Case | Algorithm & Parameters | Implementation | Scope / Limitation |
|---|---|---|---|
| **Encrypted Backups** (`.enc.json`, `LNBKENC1` `.enc.linenbook`) | `AES-256-GCM` (fresh 96-bit CSPRNG IV, header AAD) + `PBKDF2-HMAC-SHA256` (`600,000` iterations, 128-bit CSPRNG salt) | Browser Web Crypto API | Protects exported backups at rest; forgotten passphrases cannot be recovered. |
| **Integrity Digests** | `SHA-256` | Web Crypto / Node `node:crypto` | Release checksums, Complete Backup `bookSha256`, and per-attachment digests. |
| **Self-Hosted Passkey Auth** | WebAuthn (`ES256` / `RS256`, `userVerification: 'required'`, `>= 256`-bit 5-min single-use challenges) | `@simplewebauthn/server@13.3.3` | Phishing-resistant origin-bound auth in the self-hoster's Cloudflare Worker. |
| **Session & Recovery Storage** | `256`-bit CSPRNG session tokens (`SHA-256` hashed); `140`-bit CSPRNG recovery codes (28-char Base32, 128-bit salted `SHA-256`; legacy 80-bit codes accepted until rotated) | Worker Web Crypto API | Sync rows are encrypted in transit (TLS) and at rest by Cloudflare D1 (not server-blind E2EE). |
| **Release Manifest Signing** | `Minisign` Ed25519 (`.minisig`, signed trusted comments) | Offline publisher key (`Key ID C62309F9FD856A01`) | Verifies publisher authenticity and manifest integrity; see [docs/RELEASE_SECURITY.md](./RELEASE_SECURITY.md). |

- **Automated Crypto Hygiene:** Static gates verify that cryptographic operations stay inside inventoried modules and forbid legacy primitives (`MD5`, `SHA-1`, `DES`, `RC4`, `AES-ECB`, `RSAES-PKCS1`).
- **Post-Quantum Path:** `AES-256-GCM` and `SHA-256` retain `>= 128`-bit post-quantum margins with versioned envelope metadata; Cloudflare Edge TLS 1.3 supports hybrid `X25519MLKEM768`; release signing and WebAuthn can adopt post-quantum algorithms as ecosystem verifiers standardize.

---

## 6. Third-Party Components & Isolation

- **Client Editions (Standalone HTML, Offline PWA, Self-Hosted PWA):** **`0`** third-party runtime dependencies.
- **Optional Self-Hosted Worker (`server/`):** Exact-pinned `@simplewebauthn/server@13.3.3` (+ `22` transitive packages), isolated exclusively inside `server/package.json` and excluded from Offline PWA and Standalone HTML. Lockfile entries are verified against `registry.npmjs.org` and `SHA-512` hashes in **[docs/SBOM.json](./SBOM.json)**.
- **Structural Isolation of Complex Parsers:** Clipboard HTML parsing (`DOMParser` → JSON AST), local ZIP/image/PDF validation, and `AES-256-GCM` backup encryption run strictly client-side; zero binary uploads reach the sync Worker.

---

## 7. Release Integrity, Signing & Continuous Verification

- **Cryptographic Release Signing:** Official checksum manifests (`ARCHIVE_CHECKSUMS.txt`, `CHECKSUMS.txt`) are signed with Linenbook's offline Minisign Ed25519 key (**Key ID `C62309F9FD856A01`**, public key `RWQBaoX9+QkjxqSWxwC6+RP2arsrxwL4sYL2DOIV7HzgpBEJSAqFlaJ+`, `docs/LINENBOOK_SIGNING_KEY.pub` SHA-256 `6bf1fbe19d2b25f2653220e657c4b102f4e774453ce3b824dfa9059d03d04c8f`). GitHub Immutable Releases is enabled for new releases while historical `v2.3.3` manifests and signatures remain untouched. See **[docs/RELEASE_SECURITY.md](./RELEASE_SECURITY.md)** for verification steps and key custody policies.
- **SBOM & Notices:** Exact-pinned CycloneDX 1.5 dependency inventory in **[docs/SBOM.json](./SBOM.json)** and full license attributions in **[THIRD_PARTY_NOTICES.md](../THIRD_PARTY_NOTICES.md)**.
- **Continuous Public Verification:** [`.github/workflows/verify-public-release.yml`](../.github/workflows/verify-public-release.yml) runs on free read-only GitHub Actions runners (`permissions: contents: read`, pinned action commit SHA, no secrets) to verify published release SHA-256 checksums, fail-closed Minisign signatures, manifest/documentation consistency, Offline PWA isolation, and `server/package-lock.json` SHA-512 parity against `docs/SBOM.json`. It verifies published public release artifacts only (not private-source SAST or SLSA build provenance).

---

## 8. Responsible Vulnerability Disclosure

Report suspected security vulnerabilities privately via GitHub Private Vulnerability Reporting (**Security → Advisories → Report a vulnerability**) or by emailing **`linenbook.official@outlook.com`**. See **[SECURITY.md](../SECURITY.md)** for supported versions, scope, safe testing rules, and response expectations.
