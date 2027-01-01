# Linenbook Application Updates & Upgrade Guide

This document defines how Linenbook updates safely across both public deployment models—**Linenbook Offline** and **Linenbook Self-Hosted**—from `v2.3.2` onward (`v2.3.3`, `v2.4`, `v2.5`, `v3.0`, and later releases).

---

## 1. Linenbook Offline (Public PWA)

### How updates work

1. **Uncached update checks:** The client registers `/sw.js` with `{ updateViaCache: 'none' }` and serves `/sw.js`, `/version.json`, and `/manifest.webmanifest` with `Cache-Control: no-cache`.
2. **Foreground & manual checks:** The shared PWA shell controller checks for updates on startup, when returning online, when returning to a foreground tab (throttled to at most once every 30 minutes), and on demand via **Settings → Health & Diagnostics → Check for updates**.
3. **Atomic precache swap:** A new Service Worker installs every shell file into a new content-hashed cache (`linenbook-offline-v<version>-<digest>`). Until installation finishes, the currently active shell keeps running cleanly without mixed-version asset mismatches.
4. **Active-edit & Focus session protection (no interrupted work):**
   - If an edit modal is open, an inline task/subtask edit is active, a drag is in progress, an unsaved draft exists in Quick Capture, List Add, Subtask Add, Heading Inline Add, Calendar Day Add, or Focus duration input, or a Focus countdown timer is actively running, Linenbook **defers** both the update prompt and cross-tab `controllerchange` reloads.
   - As soon as you finish or close the active edit or pause/finish your Focus session, Linenbook flushes any pending auto-backup and presents a calm update prompt (**Update available** or **App updated — reload when ready**).
   - Automatic reload never destroys unsaved input or interrupts an active Focus session.
5. **Client data preservation, migrations & rollback safety:**
   - Persistent domain data (`listbook.v6`, schema `v6`), dedicated local attachment binaries (`listbook-attachments` IndexedDB), rolling IndexedDB recovery snapshots (`listbook-snapshots`), and device-local appearance preferences (`listbook.ui.v1`) remain untouched across Service Worker cache rotations.
   - Upgrading from `v2.3.2` automatically migrates `listbook.v5` -> `listbook.v6` while keeping `listbook.v5` untouched for non-destructive rollback protection.
   - Future client schema versions run deterministic, tested forward migrations (`v1 → v2 → v3 → v4 → v5 → v6 → ...`) while leaving previous versioned keys untouched.
   - **Rollback safety:** If Cloudflare Pages ever rolls back Linenbook Offline to an older build after a user has already migrated to a newer schema version—whether stored inside `listbook.v6` (`version > CURRENT`) or in a newer versioned key (`listbook.v7`, ...)—Linenbook automatically locks storage read-only (`unsupported-version`), refuses to overwrite or silently diverge from the newer data, and preserves raw JSON download from **Settings → Data & Backups**.

### Origin continuity & domain changes

Browser storage (`localStorage` and `IndexedDB`) is strictly partitioned by **Web Origin** (`scheme + host + port`).

- The public Linenbook Offline application origin remains `https://linenbook-app.pages.dev`, paired with the official website at `https://linenbook.app` (`https://linenbook.pages.dev` redirects permanently to `https://linenbook.app` via HTTP `301`).
- Moving Linenbook Offline from `https://linenbook-app.pages.dev` to another domain via an automatic HTTP redirect (`301`/`302`/`308`) would **strand** existing users' local data on the original origin.
- **Policy:** If a future custom domain is ever adopted, **`https://linenbook-app.pages.dev` must remain live without blind redirects**, serving an interactive export/migration bridge that detects local data, lets users export a verified backup (plain or AES-256-GCM encrypted JSON), and links to the new origin to restore it safely.

### Safari / iOS storage durability note

On iOS and macOS Safari, browser tabs that are never installed to the Home Screen or Dock may be subject to Safari's script-writable storage eviction if left unopened for 7+ days. Installing Linenbook via **Add to Home Screen** (iOS/iPadOS) or **Add to Dock** (macOS Safari), optionally requesting browser persistent storage inside **Settings → Data & Backups**, and keeping occasional JSON backups protect your local data against browser storage cleanup.

---

## 2. Linenbook Self-Hosted (Cloudflare Workers + D1)

Self-hosted deployments do **not** phone home automatically. You control when your instance upgrades.

### Checking your running version

Every self-hosted deployment exposes same-origin static version metadata at `/version.json`:

```json
{
  "name": "Linenbook",
  "edition": "self-hosted",
  "version": "2.3.3",
  "schemaVersion": 6,
  "syncProtocolVersion": 5,
  "shellDigest": "..."
}
```

Compare your running `version` against the latest signed release's `release-manifest.json` and `RELEASE_NOTES.md`.

### Planning an upgrade

Inside the new release package (or repository root), inspect the exact migration requirements from your currently deployed version:

```bash
npm run selfhost:upgrade-plan -- --from=2.3.2 --to=2.3.3
```

The planner reads `server/migrations/manifest.json` and reports:

- Required D1 SQL migrations (if any) in exact order
- Whether a post-deploy reconciliation SQL file and barrier flag are required
- Whether the Sync Protocol version changes (which rejects stale clients with HTTP `426 Upgrade Required` without losing their queued offline edits)
- Whether instant `wrangler rollback` is safe or requires a write-freeze / forward-repair procedure

### Standard upgrade sequence

#### Case A — No D1 schema or protocol change (e.g. `2.2.0 → 2.3.2`)

1. Verify your private `server/wrangler.toml` is preserved (never overwrite it from a release archive).
2. Export fresh backups (application Complete Backup + `wrangler d1 export`).
3. Install dependencies and validate:
   ```bash
   npm ci --prefix server
   npm run selfhost:preflight
   npm run selfhost:check-migrations
   ```
4. Deploy the new Worker + PWA shell:
   ```bash
   npx wrangler@4.176.0 deploy --config server/wrangler.toml
   ```
5. Verify `/version.json` returns the new `version` and `/api/auth/status` returns `"configured": true`.
6. Open the app on your devices and accept the calm **Update ready** prompt.

**Rollback (Case A):** Instant `npx wrangler@4.176.0 rollback --config server/wrangler.toml` is safe with zero data loss.

#### Case B — Upgrade includes D1 schema migration or Sync Protocol bump (e.g. `2.3.2 → 2.3.3`, `v2.4+`, `v3.0`)

1. Finish or flush pending offline edits on your devices where convenient (queued edits are still preserved across HTTP `426` upgrades, but syncing first simplifies verification).
2. Create and verify **both** an application Complete Backup (`.zip` / `.enc.linenbook` or `.json`) and a D1 SQL export outside Git.
3. Run `npm run selfhost:upgrade-plan -- --from=2.3.2 --to=2.3.3` and follow the exact migration order in `server/migrations/manifest.json`:
   - Apply additive pre-deploy SQL migration `server/migrations/0005_v2_3_3.sql` to D1 (`npx wrangler@4.176.0 d1 execute <db> --remote --config server/wrangler.toml --file server/migrations/0005_v2_3_3.sql`).
   - Deploy the upgraded Worker (`npx wrangler@4.176.0 deploy --config server/wrangler.toml`).
   - Immediately apply `server/migrations/0005_post_deploy_reconcile.sql` to backfill named groups into Spaces and clear the `v2_3_3_reconciled` barrier (`503 Service Unavailable` until reconciled, preventing mixed-version drift).
4. Verify `/version.json` (`schemaVersion: 6`, `syncProtocolVersion: 5`), `/api/auth/status`, passkey authentication, and synchronization.

**Rollback (Case B):**

- **Before** any client writes new schema or protocol data, rolling back the Worker (`wrangler rollback`) is safe only if the previous Worker does not silently ignore new client protocol versions.
- **After** new schema or protocol data has been written, **do not perform a blind destructive D1 rollback** or downgrade to a Worker that drops new columns. Enable a write freeze, preserve the D1 export and client JSON backups, and perform a forward repair or an explicitly verified restoration.

### Multi-release upgrade path (`v2.4` → `v3.0`+)

`server/migrations/manifest.json` is the single machine-readable source of truth for:

- `currentAppVersion`
- `currentClientSchemaVersion`
- `currentSyncProtocolVersion`
- `currentD1SchemaVersion`
- Ordered `migrations[]` with idempotent SQL files, optional post-deploy reconciliation files, and explicit `rollbackSafety` classifications

Every future Linenbook release appends to `server/migrations/manifest.json` and is verified locally against both a fresh `server/schema.sql` install and the full incremental chain from `v2.0.0` via `npm run selfhost:check-migrations`.
