# Security Policy

## Supported Versions

Security fixes and advisories target the current public release line:

| Version | Supported | Notes |
|---|---:|---|
| `v2.3.3` (Foundation) | **Yes** | Current public release (Linenbook Offline PWA, Linenbook Self-Hosted, and `linenbook.pages.dev`) |
| `<= v2.3.2` | No | Upgrade to `v2.3.3` following [docs/UPGRADES.md](./docs/UPGRADES.md) |

## Reporting a Vulnerability

Please **do not** report suspected security vulnerabilities in public GitHub issues, pull requests, or public forums.

Use one of the two private reporting channels:

1. **GitHub Private Vulnerability Reporting (Preferred):** Open the **Security** tab on this repository and select **Advisories → Report a vulnerability** (`https://github.com/Linenbook/linenbook/security/advisories/new`).
2. **Official Security Email:** Send details to **linenbook.official@outlook.com** (also published at https://linenbook.pages.dev/legal#privacy-policy).

### What to Include

- Affected surface (**Linenbook Offline PWA** at `linenbook-app.pages.dev`, **Linenbook Self-Hosted** Worker/D1 package, **Official Website** at `linenbook.pages.dev`, or **Release Artifacts**).
- Exact version (from `/version.json` or Settings → About & Support) and browser/OS environment.
- Clear step-by-step reproduction instructions or a minimal proof of concept using synthetic test data.
- Expected impact on confidentiality, integrity, or availability.

## Scope Clarification

### In Scope
- Client-side XSS, DOM injection, rich-text/clipboard parsing bypasses, attachment validation bypasses, or CSP weaknesses in **Linenbook Offline PWA** (`linenbook-app.pages.dev`), **Linenbook Self-Hosted PWA**, or **`linenbook.pages.dev`**.
- Authentication, passkey/WebAuthn verification, step-up re-authentication, recovery-code handling, session management, CSRF, authorization, rate-limiting, or SQL/sync integrity flaws in the packaged **Linenbook Self-Hosted** Worker and D1 schema.
- Cryptographic defects in optional AES-256-GCM encrypted backups (`.enc.json` / `.enc.linenbook`) or Complete Backup archive validation (zip-slip, SHA-256 integrity bypass).
- Supply-chain, manifest, checksum, or release signature integrity discrepancies in official releases.

### Out of Scope
- Accessing or testing any real user's data, personal production sync server, or third-party self-hosted deployment.
- Denial-of-service (DoS), volumetric traffic flooding, or exhausting Cloudflare Free Tier quotas.
- Vulnerabilities in third-party Cloudflare infrastructure, browser vendors, or operating systems outside Linenbook's code and configuration.
- Misconfigurations introduced by an independent self-hoster (such as exposing `BOOTSTRAP_TOKEN`, weak passphrases, or altered `wrangler.toml` security settings).
- Physical access to an already unlocked device/browser profile (documented accepted local-first boundary in [docs/SECURITY_ASSURANCE.md](./docs/SECURITY_ASSURANCE.md)).
- Social engineering, phishing, spam, or automated scanner reports without a concrete reproducible security impact.

## Responsible Disclosure & Safe Testing Rules

- **Test strictly against synthetic data** on your own local or disposable instance. Never access, modify, or exfiltrate real user data.
- **Do not disrupt availability** of `linenbook.pages.dev`, `linenbook-app.pages.dev`, or any hosted service.
- **Allow reasonable time for triage and remediation** before public disclosure. Coordinated disclosure helps protect self-hosters who must manually update their Cloudflare Workers and D1 schemas.

## Realistic Response Expectations

Linenbook is maintained by an independent solo creator:

- **Acknowledgement:** Best-effort initial acknowledgement within **7 days** of receiving a clear private report.
- **Triage & Remediation:** Confirmed critical or high-severity issues are prioritized for coordinated fixes and release advisories; however, Linenbook does **not** guarantee fixed remediation deadlines or commercial SLAs.
- **No Paid Bug Bounty:** Linenbook is free, local-first personal software and does **not** currently operate a paid bug bounty program. With your permission, valid reports will be credited in release notes and GitHub Security Advisories.

## Additional Security Documentation

- **Security & Supply Chain Assurance (ASVS 5.0.0 & Passive ZAP):** [docs/SECURITY_ASSURANCE.md](./docs/SECURITY_ASSURANCE.md)
- **Full OWASP ASVS 5.0.0 Self-Assessment Matrix:** [docs/ASVS_5_0_MATRIX.md](./docs/ASVS_5_0_MATRIX.md)
- **Release Signing & Verification Guide:** [docs/RELEASE_SECURITY.md](./docs/RELEASE_SECURITY.md)
- **Software Bill of Materials (CycloneDX 1.5):** [docs/SBOM.json](./docs/SBOM.json)
