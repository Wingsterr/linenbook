# Linenbook

**Your tasks and writing, together.**

Linenbook is a calm, offline-first personal productivity application for Mac, iPad, tablet, web, and phone. Organize Checklists and mixed-content Pages inside Spaces, work offline without an account, export portable encrypted backups, and optionally deploy your own passkey-protected Cloudflare sync server.

![Linenbook Home](./screenshots/home.webp)

- **Website:** https://linenbook.pages.dev
- **Public Offline PWA:** https://linenbook-app.pages.dev
- **Verification & Benchmarks:** [docs/BENCHMARKS.md](./docs/BENCHMARKS.md)
- **Help & Support (FAQ):** https://linenbook.pages.dev/install#support
- **Contact & Support:** linenbook.official@outlook.com
- **Current public release:** `v2.3.3` (Foundation)

> This repository hosts official Linenbook public releases, installation and self-hosting documentation, verification and benchmark reports, release checksums, changelogs, licensing, and issue reporting. The private development repository and internal commit history remain private.

## Key Capabilities

- **Spaces, Checklists, and Pages:** Group projects inside Spaces with 64 personal icons, contextual statistics (with overdue distinguished from due today), 7-day calendar strips, scoped Universal Capture, and direct Checklist and Page creation.
- **Structured Checklists:** Two-level collapsible headings, single-level subtasks, Tracked and Reusable modes, recurring schedules, Month and 30-day Agenda Calendar, Focus Mode, saved filters, and templates.
- **Mixed-Content Pages:** Zero-dependency structured rich-text canvas with floating selection formatting, six application and writing typefaces, ten-color palettes, editable tables with one-click row/column controls, syntax-highlighted code blocks, embedded checklists and linked tasks, `[[` internal links with backlinks, and local image/PDF attachments.
- **Seven Coordinated Appearances:** Quiet Desk, Aurora, Twilight, Dawn, Glacier, Bordeaux, and Monolith in Light, Dark, and System modes.
- **Portable Backups & Ownership:** Complete `.zip` and passphrase-encrypted AES-256-GCM `.enc.linenbook` backups (including local attachments), lightweight JSON backups, and Markdown export.

## Public Editions

1. **Linenbook Offline (PWA)** — Open or install directly from https://linenbook-app.pages.dev with no account required. All Spaces, Checklists, Pages, local attachments, templates, saved filters, and history stay locally on your device under a strict offline Content Security Policy (`connect-src 'none'` on app pages), with automatic edit-safe updates, rolling local snapshots, and portable backups.
2. **Linenbook Self-Hosted** — Download the verified `linenbook-self-hosted-v2.3.3` release package from **GitHub Releases** (see [`releases/v2.3.3/`](./releases/v2.3.3/) for archived manifests and SHA-256 checksums) to deploy your own private single-owner Cloudflare Worker + D1 sync backend in your own Cloudflare account, protected by WebAuthn passkeys, step-up confirmation, and single-use recovery codes. See [docs/SELF_HOSTING.md](./docs/SELF_HOSTING.md) and [docs/UPGRADES.md](./docs/UPGRADES.md).

## Verification & Benchmarks

Linenbook `v2.3.3` is backed by automated regression, browser, D1 integration, capacity-boundary, selected mutation, and clean-build reproducibility verification:

- **76 ms** controlled browser LCP (`CLS 0.0151`, 1,000-task cold-load PWA on desktop localhost)
- **261/261** automated regression tests passed · **43/43** selected security & integrity mutations detected
- **725 KB** complete standalone application (`725,166` bytes raw / `213,862` bytes gzip) · **0** production client dependencies
- **210/210** byte-identical files across two clean builds · **61** checksummed release files & **4** deterministic archives

### External HTTP Security Header Assessments (December 30, 2026)

Separate from application benchmarks, live HTTPS transport and browser security response headers were assessed across both public Cloudflare Pages surfaces (HTTP header scope only; not a comprehensive security certification):

| Assessment | Website (`linenbook.pages.dev`) | Application (`linenbook-app.pages.dev`) |
|---|---|---|
| **SecurityHeaders.com** | **A+ · 6/6** ([Report](https://securityheaders.com/?q=https%3A%2F%2Flinenbook.pages.dev%2F&followRedirects=on)) | **A+ · 6/6** ([Report](https://securityheaders.com/?q=https%3A%2F%2Flinenbook-app.pages.dev%2F&followRedirects=on)) |
| **Mozilla HTTP Observatory** | **A+ · 145/100** ([Report](https://developer.mozilla.org/en-US/observatory/analyze?host=linenbook.pages.dev)) | **A+ · 140/100** ([Report](https://developer.mozilla.org/en-US/observatory/analyze?host=linenbook-app.pages.dev)) |
| **Observatory checks** | **12/12** | **12/12** |

*Verification note:* Mozilla HTTP Observatory scores and live HTTPS response headers were verified programmatically on December 30, 2026; SecurityHeaders.com `A+ · 6/6` results (behind a non-browser anti-bot challenge) were personally confirmed in a standard browser on the same date. See **[docs/BENCHMARKS.md](./docs/BENCHMARKS.md)** for the full methodology, verification progression, size breakdown, environments, independent verification steps, and known limitations.

## Verifying Official Releases

Every official release ships with a sorted SHA-256 `CHECKSUMS.txt` manifest (also archived under `releases/v2.3.3/CHECKSUMS.txt`) and `ARCHIVE_CHECKSUMS.txt` for the four `.tar.gz` and `.zip` release archives:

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
# Linenbook Self-Hosted (40 files):
grep 'linenbook-self-hosted-v2.3.3/' CHECKSUMS.txt | shasum -a 256 -c -

# Linenbook Offline PWA (17 files):
grep 'linenbook-offline-pwa-v2.3.3/' CHECKSUMS.txt | shasum -a 256 -c -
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

Crafted by Khaled Shehadeh · Linenbook `v2.3.3`
