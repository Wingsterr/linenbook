# Linenbook

**A quiet desk for what matters today.**

Linenbook is a calm, offline-first personal checklist and daily focus Progressive Web App for Mac, iPad, tablet, web, and phone.

- **Website:** https://linenbook.pages.dev
- **Public Offline PWA:** https://linenbook-app.pages.dev
- **Help & Support (FAQ):** https://linenbook.pages.dev/install#support
- **Contact & Support:** linenbook.official@outlook.com
- **Current public release:** `v2.3.2` (Welcome)

> This repository hosts official Linenbook public releases, installation and self-hosting documentation, release checksums, changelogs, licensing, and issue reporting. The private development repository and historical commit log remain private.

## Public Editions

1. **Linenbook Offline (PWA)** — Install directly from https://linenbook-app.pages.dev with no Linenbook account required. All lists, subtasks, notes, templates, saved filters, and history stay locally on your device under a strict offline Content Security Policy (`connect-src 'none'` on app pages), with automatic edit-safe updates, rolling local snapshots, plain and AES-256-GCM encrypted JSON backups, and Markdown export.
2. **Linenbook Self-Hosted** — Download the verified `linenbook-self-hosted-v2.3.2` release package from **GitHub Releases** (see [`releases/v2.3.2/`](./releases/v2.3.2/) for archived manifests and SHA-256 checksums) to deploy your own private single-owner Cloudflare Worker + D1 sync backend in your own Cloudflare account, protected by WebAuthn passkeys, step-up confirmation, and single-use recovery codes. See [docs/SELF_HOSTING.md](./docs/SELF_HOSTING.md) and [docs/UPGRADES.md](./docs/UPGRADES.md).

## Verifying Official Releases

Every official release ships with a sorted SHA-256 `CHECKSUMS.txt` manifest (also archived under `releases/v2.3.2/CHECKSUMS.txt`):

- **Full unpacked release directory** (containing both editions and root metadata files):

```bash
shasum -a 256 -c CHECKSUMS.txt
```

- **Single unpacked edition** (run from the directory containing `CHECKSUMS.txt` and the unpacked edition folder):

```bash
# Linenbook Self-Hosted (33 files):
grep 'linenbook-self-hosted-v2.3.2/' CHECKSUMS.txt | shasum -a 256 -c -

# Linenbook Offline PWA (12 files):
grep 'linenbook-offline-pwa-v2.3.2/' CHECKSUMS.txt | shasum -a 256 -c -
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

Crafted by Khaled Shehadeh · Linenbook `v2.3.2`
