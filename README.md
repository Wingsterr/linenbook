# Linenbook

[![Public Release Verification](https://github.com/Linenbook/linenbook/actions/workflows/verify-public-release.yml/badge.svg)](https://github.com/Linenbook/linenbook/actions/workflows/verify-public-release.yml)

**Your tasks and writing, together.**

Linenbook is a calm, offline-first personal productivity application for Mac, iPad, tablet, web, and phone. Organize Checklists and mixed-content Pages inside Spaces, work offline without an account, export portable encrypted backups, and optionally deploy your own passkey-protected Cloudflare sync server.

![Linenbook Home](./screenshots/home.webp)

- **Website:** https://linenbook.app
- **Public Offline PWA:** https://linenbook-app.pages.dev
- **Security & Supply Chain Assurance:** [docs/SECURITY_ASSURANCE.md](./docs/SECURITY_ASSURANCE.md) · [OWASP ASVS 5.0.0 Matrix](./docs/ASVS_5_0_MATRIX.md)
- **Release Signing & Verification Guide:** [docs/RELEASE_SECURITY.md](./docs/RELEASE_SECURITY.md) · [CycloneDX 1.5 SBOM](./docs/SBOM.json)
- **Verification & Benchmarks:** [docs/BENCHMARKS.md](./docs/BENCHMARKS.md)
- **Responsible Vulnerability Disclosure:** [SECURITY.md](./SECURITY.md)
- **Help & Support (FAQ):** https://linenbook.app/install#support
- **Contact & Support:** linenbook.official@outlook.com
- **Current public release:** `v2.3.3-r1` (Foundation)

> This repository hosts official Linenbook public releases, installation and self-hosting documentation, security self-assessments, verification and benchmark reports, SBOMs, release checksums, changelogs, licensing, and issue reporting. The private development repository and internal commit history remain private.

## Key Capabilities

- **Spaces, Checklists, and Pages:** Group projects inside Spaces with 64 personal icons, compact overview dashboards (expanding discreetly past six items with `Show more`/`Show less`), 7-day calendar strips, scoped Quick Capture, compact Home Spaces shortcuts, structural relocation of existing Checklists and Pages, and inline nested subpages.
- **Structured Checklists:** Two-level collapsible headings, single-level subtasks, Tracked and Reusable modes, recurring schedules, Month and 30-day Agenda Calendar, Focus Mode, saved filters, and templates.
- **Mixed-Content Pages:** Structured rich-text canvas with native collapsible Toggle blocks (nested up to 3 levels deep), floating selection formatting, six application and writing typefaces, ten-color palettes, editable tables, syntax-highlighted code blocks, embedded checklists and linked tasks, `[[` internal links with backlinks, and device-local image and PDF attachments.
- **Seven Coordinated Appearances:** Quiet Desk, Aurora, Twilight, Dawn, Glacier, Bordeaux, and Monolith in Light, Dark, and System modes.
- **Portable Backups & Ownership:** Complete `.zip` and passphrase-encrypted AES-256-GCM `.enc.linenbook` backups (including local attachments), lightweight JSON backups, and Markdown export.

## Public Editions

1. **Linenbook Offline (PWA)** — Open or install from https://linenbook-app.pages.dev with no account required. All data stays locally on your device under a strict offline Content Security Policy (`connect-src 'none'`), with automatic edit-safe updates, rolling local snapshots, and portable backups.
2. **Linenbook Self-Hosted** — Download `linenbook-self-hosted-v2.3.3-r1` from **GitHub Releases** (manifests archived in [`releases/v2.3.3-r1/`](./releases/v2.3.3-r1/)) to run your own private single-owner Cloudflare Worker + D1 sync server protected by WebAuthn passkeys, `__Host-` HTTPS cookies, step-up re-authentication, and 140-bit single-use recovery codes. See [docs/SELF_HOSTING.md](./docs/SELF_HOSTING.md) and [docs/UPGRADES.md](./docs/UPGRADES.md).

## Verification & Benchmarks

Linenbook `v2.3.3-r1` is verified with automated regression, real local D1, browser, capacity, selected mutation, and clean two-build reproducibility checks:

- **769 KB** complete standalone build (`768,866` bytes raw / `226,758` bytes gzip) · **0** production client dependencies
- **100% byte-identical** reproducible builds · **63** checksummed release files & **4** deterministic archives
- Full verification results, performance measurements, and limitations: **[docs/BENCHMARKS.md](./docs/BENCHMARKS.md)**

### External HTTP Security Header Assessments (December 30, 2026)

Live HTTPS response headers on both public Cloudflare Pages surfaces (header & transport scope only; not a comprehensive security audit):

| Assessment | Website (`linenbook.pages.dev`) | Application (`linenbook-app.pages.dev`) |
|---|---|---|
| **SecurityHeaders.com** | **A+ · 6/6** ([Report](https://securityheaders.com/?q=https%3A%2F%2Flinenbook.pages.dev%2F&followRedirects=on)) | **A+ · 6/6** ([Report](https://securityheaders.com/?q=https%3A%2F%2Flinenbook-app.pages.dev%2F&followRedirects=on)) |
| **Mozilla HTTP Observatory** | **A+ · 145/100** ([Report](https://developer.mozilla.org/en-US/observatory/analyze?host=linenbook.pages.dev)) | **A+ · 140/100** ([Report](https://developer.mozilla.org/en-US/observatory/analyze?host=linenbook-app.pages.dev)) |
| **Observatory checks** | **12/12** | **12/12** |

### Security Assurance & Release Integrity

- **OWASP ASVS 5.0.0 self-assessment (all 345 L1–L3 requirements):** `150/156` applicable L1–L2 (`96.2%`) and `200/221` applicable L1–L3 (`90.5%`) verified in self-assessment, with `0` unverified implementations and explicit local-first boundaries (not formal certification). See **[docs/SECURITY_ASSURANCE.md](./docs/SECURITY_ASSURANCE.md)** and **[docs/ASVS_5_0_MATRIX.md](./docs/ASVS_5_0_MATRIX.md)**.
- **OWASP ZAP 2.17.1 passive scan:** **0** high and **0** medium alerts across local synthetic website, Offline PWA, and Self-Hosted targets (passive inspection only). See **[docs/SECURITY_ASSURANCE.md](./docs/SECURITY_ASSURANCE.md#3-owasp-zap-passive-assessment)**.
- **Release signing & automated checks:** Official manifests are signed with Linenbook's offline Ed25519 Minisign key (`Key ID C62309F9FD856A01`, [`docs/LINENBOOK_SIGNING_KEY.pub`](./docs/LINENBOOK_SIGNING_KEY.pub), SHA-256 `6bf1fbe19d2b25f2653220e657c4b102f4e774453ce3b824dfa9059d03d04c8f`) and continuously checked by [Public Release Verification](./.github/workflows/verify-public-release.yml). Full verification instructions and key policy: **[docs/RELEASE_SECURITY.md](./docs/RELEASE_SECURITY.md)**.

## Verifying Official Releases

Every official release ships with a sorted SHA-256 `CHECKSUMS.txt` manifest (also archived under `releases/v2.3.3-r1/CHECKSUMS.txt`), `ARCHIVE_CHECKSUMS.txt` for the four `.tar.gz` and `.zip` release archives, and detached Minisign Ed25519 signatures (`ARCHIVE_CHECKSUMS.txt.minisig`, `CHECKSUMS.txt.minisig`):

- **Cryptographic publisher signature (Minisign):**

```bash
minisign -Vm ARCHIVE_CHECKSUMS.txt -P RWQBaoX9+QkjxqSWxwC6+RP2arsrxwL4sYL2DOIV7HzgpBEJSAqFlaJ+
minisign -Vm CHECKSUMS.txt -P RWQBaoX9+QkjxqSWxwC6+RP2arsrxwL4sYL2DOIV7HzgpBEJSAqFlaJ+
```

- **Downloaded release archives:**

```bash
shasum -a 256 -c ARCHIVE_CHECKSUMS.txt
```

- **Full unpacked release directory** (containing both editions and root metadata files):

```bash
shasum -a 256 -c CHECKSUMS.txt
```

- **Single unpacked edition** (run from the directory containing `CHECKSUMS.txt` and the unpacked edition folder):

```bash
# Linenbook Self-Hosted (41 files):
grep 'linenbook-self-hosted-v2.3.3-r1/' CHECKSUMS.txt | shasum -a 256 -c -

# Linenbook Offline PWA (18 files):
grep 'linenbook-offline-pwa-v2.3.3-r1/' CHECKSUMS.txt | shasum -a 256 -c -
```

## License & Brand Notice

Linenbook is **source-available** under the [PolyForm Shield License 1.0.0](./LICENSE). It is not an OSI-approved open-source license.

- **Permitted:** Free personal and workplace use, inspecting the distributed artifacts, personal customization and noncompeting modifications/redistribution with required notices, and independently self-hosting your own personal sync instance in your own Cloudflare account.
- **Not Permitted Without Written Permission:** Using Linenbook to provide any competing product or service (free or paid), including repackaging Linenbook as a competing application or offering Linenbook as a competing hosted or managed service.
- **No Ownership Transfer / Independent Development:** This license preserves Khaled Nader Jalal Shehadeh's copyright and commercial licensing rights; it does not transfer ownership and does not restrict independent competing software written without Linenbook's software.
- **Trademarks:** No license is granted to the **Linenbook** name, the Linen Cover icon, or related brand assets except for truthful attribution and identifying unmodified copies of the software.
- **Third-Party Software:** Client browser builds have **0** third-party runtime dependencies. See [THIRD_PARTY_NOTICES.md](./THIRD_PARTY_NOTICES.md) for the audited third-party open-source packages used exclusively in the optional self-hosted `server/` Worker.

## Support, Bug Reports & Security

- For bugs or feature feedback, open an issue using the templates in `.github/ISSUE_TEMPLATE/`.
- For general questions, support, or licensing inquiries, email **linenbook.official@outlook.com**.
- For security vulnerabilities, please report privately following [SECURITY.md](./SECURITY.md) (via GitHub Security Advisories or **linenbook.official@outlook.com**) rather than filing a public issue.

---

Crafted by Khaled Shehadeh · Linenbook `v2.3.3-r1`
