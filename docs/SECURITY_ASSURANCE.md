# Linenbook v2.3.3 (Foundation) — Security & Supply Chain Assurance

This document summarizes the engineering security self-assessment, passive defensive verification, cryptographic inventory, release integrity practices, and continuous public verification controls for **Linenbook `v2.3.3` (Foundation)** (`schema v6`, `Sync Protocol v5`, `D1 schema v5`).

> **Assurance & Non-Certification Notice:** Every measure below is published so users and self-hosters can inspect Linenbook's real controls, verify official distributions independently, and see explicit boundaries and gaps. **Linenbook does not claim formal OWASP certification, third-party penetration testing, SLSA build provenance, or absolute security.**

---

## 1. OWASP ASVS 5.0.0 Self-Assessment

Linenbook `v2.3.3` was self-assessed against all **253 Level 1 and Level 2 requirements** (`70` L1 + `183` L2; `92` L3 requirements not assessed) of the official **[OWASP Application Security Verification Standard (ASVS) 5.0.0](https://owasp.org/www-project-application-security-verification-standard/)** (`v5.0.0_release`, 17 chapters `V1–V17`) on **December 31, 2026**.

**Assessed distribution boundaries:** Internal Standalone HTML reference, Public Linenbook Offline PWA (`linenbook-app.pages.dev`), Self-Hosted PWA, Cloudflare Worker API, Authentication & Sessions, D1 Persistence, Synchronization, Rich-Text Handling & Clipboard Imports, Local Attachments, Encrypted Backups & Recovery, Data Lifecycle, and Distribution Integrity.

| Level Scope | Official Reqs | Applicable | Verified | Implemented *(not indep. verified)* | Partially Satisfied | Not Satisfied | Not Tested | Not Applicable | Verified % of Applicable |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **Level 1 (L1)** | 70 | 50 | **44** | 1 | 5 | 0 | 0 | 20 | **88.0%** |
| **Level 2 (L2)** | 183 | 106 | **87** | 5 | 8 | 5 | 1 | 77 | **82.1%** |
| **Combined L1 + L2** | **253** | **156** | **131** | **6** | **13** | **5** | **1** | **97** | **84.0%** |

### Key Gaps, Accepted Trade-Offs & Planned Hardening (`v2.3.4 Fortress`)

- **Cookie prefixes (`V3.3.1` Partially satisfied; `V3.3.3` Not satisfied):** Self-hosted `lb_session` emits `HttpOnly; SameSite=Strict; Path=/api; Secure` (on HTTPS) without `__Secure-` / `__Host-` prefixes; deferred to `v2.3.4 Fortress` to preserve runtime stability during `v2.3.3` freeze.
- **HSTS `includeSubDomains` (`V3.4.1` Partially satisfied):** One-year HSTS (`max-age=31536000`) satisfies L1 across all surfaces; L2 `includeSubDomains` is intentionally omitted on shared Public Suffix List hostnames (`pages.dev` / `workers.dev`).
- **Recovery-code entropy vs. non-KDF hash threshold (`V6.5.2`, `V11.2.3`, `V11.5.1` Partially satisfied):** Single-use recovery codes carry `80` bits of CSPRNG entropy stored with per-code salted SHA-256 (to stay within Cloudflare Workers Free `10 ms` CPU budgets) rather than ASVS 5.0.0's `>= 112`-bit threshold for non-KDF hashing; raising recovery codes to `>= 120` bits is planned for `v2.3.4 Fortress`.
- **Step-up token rotation & session controls (`V7.2.4`, `V7.1.2`, `V7.4.2`, `V7.5.2` Partially satisfied):** Login/bootstrap/recovery rotate session tokens cleanly; step-up `reauth/verify` currently updates `reauth_at` on the active session rather than rotating the token, and no hard concurrent-session cap or step-up prompt on session termination is enforced yet (tracked for `v2.3.4 Fortress`).
- **Selective Cloudflare Turnstile evaluation (`v2.3.4 Fortress` backlog):** Evaluate targeted, abuse-triggered Cloudflare Turnstile verification strictly for future high-abuse authentication/account surfaces — explicitly avoiding blanket challenges on ordinary local/offline use and leaving production Cloudflare settings unchanged during `v2.3.3`.
- **Local-first offline storage & logging trade-offs (`V5.4.3`, `V14.3.1`, `V14.3.3`, `V16.2.1`, `V16.3.2`, `V16.3.3`, `V16.3.4`, `V16.4.3`):** Local-first browser persistence (`localStorage` / `IndexedDB` without server-side AV scanning), logout preservation of offline workspaces, privacy-minimized IP-free `security_events` stored in the owner's D1 rather than a paid external SIEM, and avoiding D1 write amplification on unauthenticated non-auth `401`/`403` rejections are documented architectural trade-offs.
- **Cloudflare-managed transport & framing (`V4.2.1` Not tested; `V4.1.2`, `V12.1.1`, `V12.1.2`, `V13.3.1`, `V13.3.2`, `V6.4.4` Implemented, not independently verified):** HTTP/1.x–HTTP/3 smuggling framing, TLS cipher negotiation, and self-hoster secret custody rely on Cloudflare's edge platform or operator configuration and are not independently tested in local suites.

Read the complete 253-requirement assessment table in **[docs/ASVS_5_0_MATRIX.md](./ASVS_5_0_MATRIX.md)**.

---

## 2. OWASP ZAP Passive Assessment

A strictly **passive** assessment was conducted on **December 31, 2026** using official **[OWASP ZAP 2.17.1](https://www.zaproxy.org/)** (Automation Framework: passive spider + explicit GET inspection + `passiveScan-wait`; zero active scanning, zero attack payloads, zero exploitation) against three disposable local `127.0.0.1` environments populated solely with synthetic data and full production `_headers` CSP:

| Local Disposable Target | URLs Crawled + Checked | High | Medium | Low | Info | Manual Triage Disposition |
|---|---:|---:|---:|---:|---:|---|
| **Official Website** (`website/`) | 42 crawled + 10 explicit | **0** | **0** | **0** | **0** | Clean — zero passive alerts across all pages, headers, and assets. |
| **Linenbook Offline PWA** (`dist/offline-pwa/`) | 13 crawled + 7 explicit | **0** | **0** | 1 *(5 inst.)* | 2 *(3 inst.)* | **False positives / expected info only** (see disposition below). |
| **Linenbook Self-Hosted PWA + Synthetic Worker API** (`dist/pwa/` + `server/src/worker.js`) | 13 crawled + 9 explicit *(incl. `/api/auth/status`, `/.well-known/webauthn`, `/api/sync/v5`)* | **0** | **0** | 1 *(5 inst.)* | 2 *(3 inst.)* | **False positives / expected info only** (see disposition below). |

### Manual Disposition of Reported Passive Observations

1. **`Timestamp Disclosure - Unix` (Plugin `10096`, Low — 5 instances in `/app.js`):** Manually verified as **false positives**. The five 10-digit integers (`1508970993`, `1555081692`, `1899447441`, `1925078388`, `1996064986`) are standard NIST FIPS 180-4 SHA-256 round constants (`0x59f111f1`, `0x5cb0a9dc`, `0x71374491`, `0x72be5d74`, `0x76f988da`) in the client fallback SHA-256 helper whose decimal values happen to fall inside the Unix epoch range.
2. **`Information Disclosure - Suspicious Comments` (Plugin `10027`, Informational — 1 instance in `/sw.js`):** Manually verified as a **false positive**. Matched the English word `from` (`\bFROM\b`) inside a benign Service Worker comment explaining browser redirect handling; zero secrets or sensitive internals disclosed.
3. **`Modern Web Application` (Plugin `10109`, Informational — 2 instances on `/`):** Expected informational note confirming a client-rendered PWA shell.

> **Assessment Limitations:** A passive OWASP ZAP scan inspects static HTTP responses, headers, and unauthenticated local endpoints only. It does **not** perform active exploitation, authenticated interactive fuzzing, or manual penetration testing, and does **not** prove the absence of vulnerabilities.

---

## 3. External HTTP Security Header Assessments

Both live Cloudflare Pages production surfaces were assessed on **December 30, 2026** (HTTP response header & transport scope only; not comprehensive security certification):

- **Official Website (`linenbook.pages.dev`):** SecurityHeaders.com **A+ · `6/6`** ([Report](https://securityheaders.com/?q=https%3A%2F%2Flinenbook.pages.dev%2F&followRedirects=on)) · Mozilla HTTP Observatory **A+ · `145/100`** (`12/12` checks passed, [Report](https://developer.mozilla.org/en-US/observatory/analyze?host=linenbook.pages.dev))
- **Public Offline PWA (`linenbook-app.pages.dev`):** SecurityHeaders.com **A+ · `6/6`** ([Report](https://securityheaders.com/?q=https%3A%2F%2Flinenbook-app.pages.dev%2F&followRedirects=on)) · Mozilla HTTP Observatory **A+ · `140/100`** (`12/12` checks passed, [Report](https://developer.mozilla.org/en-US/observatory/analyze?host=linenbook-app.pages.dev))

See [docs/BENCHMARKS.md](./BENCHMARKS.md#5-external-http-security-header-assessments-december-30-2026) for the exact automated vs. founder-observed methodology and CSP modifier comparison.

---

## 4. Cryptographic Inventory

| Use Case | Algorithm & Parameters | Implementation | Scope / Limitation |
|---|---|---|---|
| **Encrypted Backups** (`.enc.json`, `LNBKENC1` `.enc.linenbook`) | `AES-256-GCM` (fresh 96-bit CSPRNG IV, header AAD binding) + `PBKDF2-HMAC-SHA256` (`600,000` iterations, fresh 128-bit CSPRNG salt) | Browser native Web Crypto API | Protects exported backup files at rest; forgotten passphrases cannot be recovered. |
| **Backup & Release Integrity Digests** | `SHA-256` (`256`-bit) | Web Crypto / Node `node:crypto` | `CHECKSUMS.txt`, `ARCHIVE_CHECKSUMS.txt`, Complete Backup `bookSha256` and per-attachment digests. |
| **Self-Hosted Passkey Auth** | WebAuthn (`ES256` / `RS256`, `userVerification: 'required'`, 5-min single-use CSPRNG challenges) | `@simplewebauthn/server@13.3.3` | Phishing-resistant origin-bound auth in self-hoster's Cloudflare Worker. |
| **Self-Hosted Session & Recovery Storage** | 256-bit CSPRNG session tokens (`SHA-256` hashed); 80-bit CSPRNG single-use recovery codes (salted `SHA-256`) | Worker Web Crypto API | Sync data itself is encrypted in transit (TLS) and at rest by Cloudflare D1 (not server-blind E2EE). |
| **Release Manifest Signing** | `Minisign` Ed25519 (`.minisig`, BLAKE2b prehashed + signed trusted comments) | Offline founder key custody (`Key ID C62309F9FD856A01`) | Active for `v2.3.3` (`ARCHIVE_CHECKSUMS.txt.minisig`, `CHECKSUMS.txt.minisig`). Proves publisher authenticity and manifest integrity; see [docs/RELEASE_SECURITY.md](./RELEASE_SECURITY.md). |

---

## 5. Release Integrity, Signing & Continuous Public Verification

- **Release Integrity & Signing:** All 10 published `v2.3.3` GitHub Release assets were reconciled byte-for-byte against deterministic local builds on December 31, 2026, and both checksum manifests (`ARCHIVE_CHECKSUMS.txt`, `CHECKSUMS.txt`) are cryptographically signed with the founder's offline Minisign Ed25519 key (**Key ID `C62309F9FD856A01`**, public key `RWQBaoX9+QkjxqSWxwC6+RP2arsrxwL4sYL2DOIV7HzgpBEJSAqFlaJ+`, `LINENBOOK_SIGNING_KEY.pub` SHA-256 `6bf1fbe19d2b25f2653220e657c4b102f4e774453ce3b824dfa9059d03d04c8f`). GitHub Immutable Releases is enabled for future (`v2.3.4+`) releases. Complete cross-platform verification steps, key custody/rotation/compromise policies, and the draft-first publication workflow are published in **[docs/RELEASE_SECURITY.md](./RELEASE_SECURITY.md)**.
- **Software Bill of Materials (SBOM):** Shipped client distributions contain **`0`** third-party runtime dependencies. The exact-pinned CycloneDX 1.5 dependency inventory is published in **[docs/SBOM.json](./SBOM.json)** alongside **[THIRD_PARTY_NOTICES.md](../THIRD_PARTY_NOTICES.md)**.
- **Continuous Public Verification (GitHub Actions):** The read-only workflow [`.github/workflows/verify-public-release.yml`](../.github/workflows/verify-public-release.yml) runs on free standard GitHub-hosted runners (`permissions: contents: read`, pinned action commit SHA, no credentials) on pushes, pull requests, and weekly schedule to verify:
  1. Published GitHub Release archive and 61-file inner `CHECKSUMS.txt` SHA-256 integrity.
  2. Fail-closed detached Minisign cryptographic signatures against the pinned official public key (`Key ID C62309F9FD856A01`) — CI fails immediately if `docs/LINENBOOK_SIGNING_KEY.pub` or either `.minisig` signature is missing, altered, or invalid.
  3. Release manifest, version, and public documentation consistency.
  4. Offline PWA zero-dependency / `connect-src 'none'` invariants and Self-Hosted `server/package-lock.json` SHA-512 parity against `docs/SBOM.json`.
  5. Public distribution confidentiality hygiene and ASVS 5.0.0 matrix integrity.
- **Explicit CI Scope Boundary & Fortress Path:** Public GitHub Actions verifies **published public release artifacts and public documentation only**; it does **not** run full-source SAST scanning, reproduce the private engineering test suite, or provide SLSA build provenance (the development repository remains private). Full-source CodeQL static analysis, SLSA Build Level 2/3 provenance, and selective Cloudflare Turnstile evaluation are documented as deferred `v2.3.4 Fortress` backlog evaluations contingent on private-source boundaries and zero recurring cost constraints.

---

## 6. Responsible Vulnerability Disclosure

Report suspected security vulnerabilities privately via GitHub Private Vulnerability Reporting (**Security → Advisories → Report a vulnerability**) or by emailing **`linenbook.official@outlook.com`**. See **[SECURITY.md](../SECURITY.md)** for supported versions, scope, safe testing rules, and realistic response expectations.
