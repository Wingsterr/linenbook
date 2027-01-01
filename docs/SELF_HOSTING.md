# Self-Hosting Linenbook

Linenbook Self-Hosted deploys a private, single-owner Linenbook PWA, WebAuthn passkey authenticator, and atomic field-level synchronization service directly into **your own Cloudflare account** using Cloudflare Workers and Cloudflare D1.

There is no central Linenbook account, no shared multi-user backend, and no telemetry. Your data stays on your devices and in your own Cloudflare D1 database.

## Prerequisites

- A free [Cloudflare](https://dash.cloudflare.com/) account (Workers Free + D1 Free plans are sufficient for personal single-owner usage; see [Cloudflare Workers Pricing](https://developers.cloudflare.com/workers/platform/pricing/) and [D1 Pricing](https://developers.cloudflare.com/d1/platform/pricing/) for current limits, which are controlled by Cloudflare and may change).
- **Node.js 22.13+** (tested on Node 22–26; zero extra root runtime dependencies).
- **Wrangler CLI** (verified pinned version `wrangler@4.176.0`; `npx wrangler@4.176.0 login` authenticates against your Cloudflare account).
- A passkey-capable device (Touch ID, Face ID, Windows Hello, Android passkeys, or a FIDO2 security key).

## Architecture Overview

- **Static PWA shell (`dist/pwa/`):** Served by Cloudflare Workers Static Assets with strict non-inline Content Security Policy (`default-src 'self'`), same-origin cookies, and offline-first caching.
- **Worker API (`server/src/worker.js`):** Handles WebAuthn passkey authentication (`@simplewebauthn/server`), step-up re-authentication, single-use recovery codes, edge rate limiting (`AUTH_RATE_LIMIT`), and Protocol v5 field-level sync (`/api/sync/v5`) covering Spaces, hierarchical Checklists and Pages (`NoteDocument v1`), and attachment metadata (`localOnly: true`; attachment binaries remain device-local and travel via Complete Backups).
- **D1 Database (`server/schema.sql`):** Stores your single-owner account, passkey public keys, hashed recovery codes, bounded sessions (90-day absolute / 30-day idle), and synchronized entities. **Keep D1 Read Replication disabled** so atomic sequence allocation and monotonic cursors remain consistent.

## Fresh Deployment Procedure

### 1. Install Worker dependencies

Inside the unpacked `linenbook-self-hosted-v2.3.3-r1` release package directory:

```bash
cd linenbook-self-hosted-v2.3.3-r1
npm ci --prefix server
```

*(Note: the release package ships pre-built `dist/pwa/` assets, `LICENSE`, `docs/THIRD_PARTY_NOTICES.md`, `server/`, and `scripts/self-host.mjs` ready for deployment without requiring root build tooling.)*

### 2. Authenticate Wrangler with your Cloudflare account

```bash
npx wrangler@4.176.0 login
```

### 3. Create your private D1 database

```bash
npx wrangler@4.176.0 d1 create linenbook-db
```

Copy the `database_id` printed by Wrangler.

### 4. Generate `server/wrangler.toml` and a one-time bootstrap token

```bash
npm run selfhost:init
```

The CLI prompts for:

- **Worker name** (default `linenbook-sync`)
- **Exact deployment HTTPS origin** (for example `https://linenbook-sync.<your-subdomain>.workers.dev` or a custom domain such as `https://tasks.example.com`)
- **D1 database name** (default `linenbook-db`)
- **D1 `database_id`** from Step 3

It writes `server/wrangler.toml` with `0600` permissions (gitignored; never commit this file) and prints a cryptographically random `BOOTSTRAP_TOKEN` in memory only.

> **Why `RP_ID` must match your exact origin hostname:** `workers.dev` is on the Public Suffix List. Browsers reject WebAuthn passkeys if `RP_ID` does not exactly match the hostname in `ALLOWED_ORIGIN`.

### 5. Initialize the D1 schema

```bash
npx wrangler@4.176.0 d1 execute linenbook-db --remote --config server/wrangler.toml --file server/schema.sql
```

### 6. Run local preflight validation

```bash
npm run selfhost:preflight
npm run selfhost:check-migrations
```

Preflight verifies HTTPS origin formatting, `RP_ID` parity, `ALLOW_SIGNUP = "false"`, `AUTH_RATE_LIMIT` binding, disabled D1 read replication, absence of secrets inside `wrangler.toml`, and `dist/pwa/version.json` alignment.

### 7. Set the one-time `BOOTSTRAP_TOKEN` secret

```bash
npx wrangler@4.176.0 secret put BOOTSTRAP_TOKEN --config server/wrangler.toml
```

Paste the bootstrap token generated in Step 4. Never store this token inside `wrangler.toml` or commit it to Git.

### 8. Deploy to Cloudflare

```bash
npx wrangler@4.176.0 deploy --config server/wrangler.toml
```

### 9. Enroll your first passkey and lock down bootstrap

1. Open your deployed HTTPS URL in Safari, Chrome, or Edge.
2. Open **Settings → Sync & Security → Set up owner passkey** and enter your one-time bootstrap token.
3. Register your primary passkey (for example Mac Touch ID or iPhone Face ID).
4. **Immediately save all 8 single-use recovery codes** in a password manager or offline secure vault.
5. Delete the bootstrap secret so nobody can ever replay first-owner enrollment:

```bash
npx wrangler@4.176.0 secret delete BOOTSTRAP_TOKEN --config server/wrangler.toml
```

6. Install Linenbook on your devices (Add to Home Screen / Install App) and enroll at least one backup passkey on a second device.

## Backups & Recovery

Even with cloud sync, maintain independent backups:

- **Application backup:** Open **Settings → Data & Backups** and export a **Complete Backup** (`.zip` or passphrase-encrypted AES-256-GCM `.enc.linenbook`, bundling all Spaces, Checklists, Pages, and local image/PDF attachments) or a lightweight metadata-only JSON / `.enc.json` backup.
- **D1 SQL snapshot:** Before any upgrade or maintenance:

```bash
npx wrangler@4.176.0 d1 export linenbook-db --remote --config server/wrangler.toml --output ./linenbook-d1-backup.sql
```

Store SQL and JSON backups outside any Git repository with restrictive file permissions (`chmod 600`).

## Upgrading & Rollback

See [`docs/UPGRADES.md`](./UPGRADES.md) for the complete version discovery, `selfhost:upgrade-plan`, D1 migration ordering, reconciliation barrier, and rollback procedures.

## Known Self-Hosting Limitations

- **Single-owner architecture:** Linenbook Self-Hosted is intentionally designed for one owner per instance (`ALLOW_SIGNUP = "false"`). It is not a multi-tenant SaaS server.
- **No blind one-click web deploy button:** Because WebAuthn `RP_ID` and `ALLOWED_ORIGIN` must match your exact provisioned hostname and `BOOTSTRAP_TOKEN` must remain private before first enrollment, initial setup uses the guided Wrangler CLI above rather than an unconfigured template clone.
- **Passkey origin binding:** Passkeys are cryptographically bound to your instance hostname (`RP_ID`). If you plan to use a custom domain, configure it from day one or set `RELATED_ORIGINS` before migrating domains.
- **D1 Read Replication must remain off:** Enabling D1 Read Replication can cause stale reads during sync pulls and is unsupported.
- **License & notices:** Linenbook is licensed under the **PolyForm Shield License 1.0.0** (see `LICENSE`) and bundles third-party notices for server dependencies in [`docs/THIRD_PARTY_NOTICES.md`](./THIRD_PARTY_NOTICES.md).
- **Support & security contact:** General support, feedback, or private security vulnerability disclosures can be sent to `linenbook.official@outlook.com`.
- **Third-party free-tier terms:** Cloudflare Free Tier limits (currently 100,000 Worker requests/day, 5M D1 row reads/day, 100k D1 row writes/day, 5 GB D1 storage, and Workers Free `[[ratelimits]]`) are governed by Cloudflare and subject to change.
