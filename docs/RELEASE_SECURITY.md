# Linenbook — Release Integrity, Signing & Verification Guide

This document defines how official **Linenbook** releases are checksummed, cryptographically signed, published, and independently verified across **macOS**, **Windows**, and **Linux**.

---

## 1. Three Distinct Layers of Release Assurance

Linenbook separates release assurance into three explicit, non-overlapping layers so users know exactly what each check proves and what it does **not** prove:

| Layer | Mechanism | What It Proves | What It Does **Not** Prove |
|---|---|---|---|
| **1. Integrity Checksums** | SHA-256 manifests (`CHECKSUMS.txt`, `ARCHIVE_CHECKSUMS.txt`) | Downloaded archives and unpacked files match the published manifest hashes without corruption or accidental mismatch. | Alone, checksums hosted on the same origin do not prove who created the manifest if a hosting account were compromised. |
| **2. Publisher Signatures *(Minisign Ed25519)*** | Detached `.minisig` signatures created with the founder's offline private key (`minisign -G -E`) | Cryptographically proves that the checksum manifests (and signed trusted comment) were approved by Linenbook's publisher key, independently of GitHub's transport or account layer. | Does not prove that binaries were built inside an isolated third-party CI environment (that requires full build provenance). |
| **3. GitHub Immutable Releases & Automatic Attestations** *(enabled for `v2.3.3-r1+`)* | GitHub repository immutability lock + GitHub-signed Sigstore release attestation (`gh release verify`) | Prevents post-publish modification or deletion of release assets and tags on GitHub, and attests that a given asset belonged to that exact published GitHub release and commit SHA. | **Not** full SLSA build provenance for private source builds, and **does not retroactively lock** previously published mutable releases (`v2.3.2`, `v2.3.3`). |

> **SLSA Build Provenance Distinction:** Because Linenbook's development source repository remains private under the PolyForm Shield 1.0.0 distribution model, public CI verifies published release artifacts rather than building from source. Full SLSA Build Level 2/3 provenance and full-source CodeQL scanning are evaluated for future Fortress architecture only if compatible with private-source boundaries and zero recurring cost constraints.

---

## 2. Official `v2.3.3` Reconciled Release Inventory & Signing Status

All 10 assets published on the official [`v2.3.3` GitHub Release](https://github.com/Linenbook/linenbook/releases/tag/v2.3.3) were reconciled byte-for-byte against deterministic local release builds on **December 31, 2026**:

| Release Asset | Size (bytes) | Verified SHA-256 Digest |
|---|---:|---|
| `ARCHIVE_CHECKSUMS.txt` | 402 | `f3386960ddb40e44b55e28ad1858937d7a2afc1221bcae34fa1a4876b940474b` |
| `CHECKSUMS.txt` | 7,085 | `1342bc3962822c35a284f49a7eca7739604173aa94a99657f0dd560b98ec568e` |
| `LICENSE` | 6,076 | `ca891972d65984d8f06c5859931d26f21e62f0f6e88461417e8233efbe49ebf9` |
| `RELEASE_NOTES.md` | 5,651 | `1f8b3ca60e8b802cde1d57c27f5ba7c5747c2df5313c1aa1d3930ec523dd74a0` |
| `THIRD_PARTY_NOTICES.md` | 19,022 | `1a9911f7a209c6cdf5f7df010a0e2c0f938d480f5d4922a6b02bbdd29885a85b` |
| `release-manifest.json` | 724 | `7bf28a02a6f37f03bc469e0a15cdf25dc5e20562aff45a6f15eb54e2f692f089` |
| `linenbook-offline-pwa-v2.3.3.tar.gz` | 499,886 | `3198d409dd5cf08da84856cfbc7ebd1c7e2fcb516ea471d8aa380a6aa15ecbfd` |
| `linenbook-offline-pwa-v2.3.3.zip` | 500,510 | `d241ab4184746dbfa10dbbd2280f3d5f1c75103a4399128636631bc1459e501c` |
| `linenbook-self-hosted-v2.3.3.tar.gz` | 579,451 | `00c8cbff6b17caa48769e8be57fa403509ecdc752e3c42744e4ac1a5efa54644` |
| `linenbook-self-hosted-v2.3.3.zip` | 591,100 | `e78ce18d0a32eb9fe2c40c9b2c59b3ca5ddb3e950f436d68b65dd45bb7c37a72` |

### Supplemental Detached Signatures (`v2.3.3`, Non-Mutating)

Added alongside the untouched `v2.3.3` manifests and archives on **December 31, 2026** (existing release assets and tags were never modified or recreated):

| Signature File | Size (bytes) | Verified SHA-256 Digest | Signed Trusted Comment |
|---|---:|---|---|
| `ARCHIVE_CHECKSUMS.txt.minisig` | 306 | `19160d773a89b01b8a60b50116202d10eed8767f513eb4f6706a229eeb48d81a` | `Linenbook v2.3.3 Foundation archive manifest` |
| `CHECKSUMS.txt.minisig` | 306 | `f43f1f32abd0bf7c180954ab2b9d1e5f2f8bc2f4ac0635992c2a951b16da268e` | `Linenbook v2.3.3 Foundation release manifest` |

### Revision `v2.3.3-r1` Separation Guarantee

Any published `v2.3.3-r1` Foundation revision is packaged, archived, signed, and verified strictly under its own distinct release identity (`releases/v2.3.3-r1/`, `linenbook-*-v2.3.3-r1.{tar.gz,zip}`, and distinct `v2.3.3-r1` Minisign trusted comments). The historical `v2.3.3` release assets, manifests, detached signatures, and Git tag remain permanently untouched.

### Official Public Signing Key & Fingerprint

- **Selected signing tool:** **[Minisign](https://jedisct1.github.io/minisign/)** using classic **Ed25519 (`.minisig`)** keys (`minisign -G -E`), chosen for minimal attack surface, zero GPG web-of-trust complexity, cryptographically signed trusted comments, and universal verification across macOS (`minisign 2.x`), Linux (`minisign 0.11/0.12/2.x`), Windows, and OpenBSD `signify`.
- **Non-mutation guarantee:** Existing `v2.3.3` release binaries, archives, `CHECKSUMS.txt`, and `ARCHIVE_CHECKSUMS.txt` are **never modified or replaced** to add signatures. Detached signature files (`CHECKSUMS.txt.minisig` and `ARCHIVE_CHECKSUMS.txt.minisig`) are published strictly as supplemental files alongside the untouched manifests.
- **Current `v2.3.3` signature status:** **Signed & independently verified (December 31, 2026).** The founder retains exclusive offline custody of the passphrase-protected private signing key and its encrypted offline backups.
- **Official Minisign Public Key (`-P`):**
  ```text
  RWQBaoX9+QkjxqSWxwC6+RP2arsrxwL4sYL2DOIV7HzgpBEJSAqFlaJ+
  ```
- **Minisign Key ID:** `C62309F9FD856A01`
- **`docs/LINENBOOK_SIGNING_KEY.pub` SHA-256:** `6bf1fbe19d2b25f2653220e657c4b102f4e774453ce3b824dfa9059d03d04c8f`
- **Raw 32-byte Ed25519 Public Key SHA-256:** `0803f805f954c831b9365df63c8db7b8c80ad44ddb8cd14427bc0359bb15b5e5`
- **Official publication channels for out-of-band cross-checking:**
  1. [`docs/LINENBOOK_SIGNING_KEY.pub`](./LINENBOOK_SIGNING_KEY.pub) in this repository
  2. This document (`docs/RELEASE_SECURITY.md`)
  3. The official Linenbook documentation page (`https://linenbook.app/docs#signing-key`)

---

## 3. Verifying Official Releases (macOS, Windows & Linux)

Download the desired release archive(s), `ARCHIVE_CHECKSUMS.txt`, `CHECKSUMS.txt`, and their detached `.minisig` signatures from the official GitHub Release page.

### Step 1 — Install Minisign

- **macOS (Homebrew):**
  ```bash
  brew install minisign
  ```
- **Windows (WinGet or Scoop):**
  ```powershell
  winget install jedisct1.minisign
  # or: scoop install minisign
  ```
- **Linux (Debian/Ubuntu/Fedora/Arch):**
  ```bash
  # Debian / Ubuntu
  sudo apt-get update && sudo apt-get install -y minisign
  # Fedora
  sudo dnf install -y minisign
  # Arch Linux
  sudo pacman -S minisign
  ```

### Step 2 — Verify Detached Cryptographic Signatures

Cross-check the official Linenbook public key (`RWQBaoX9+QkjxqSWxwC6+RP2arsrxwL4sYL2DOIV7HzgpBEJSAqFlaJ+`, Key ID `C62309F9FD856A01`) across both GitHub (`docs/LINENBOOK_SIGNING_KEY.pub`) and `https://linenbook.app/docs#signing-key`, then verify both manifests:

```bash
# Verify the archive checksum manifest
minisign -Vm ARCHIVE_CHECKSUMS.txt -P RWQBaoX9+QkjxqSWxwC6+RP2arsrxwL4sYL2DOIV7HzgpBEJSAqFlaJ+

# Verify the inner release checksum manifest
minisign -Vm CHECKSUMS.txt -P RWQBaoX9+QkjxqSWxwC6+RP2arsrxwL4sYL2DOIV7HzgpBEJSAqFlaJ+
```

Confirm that Minisign outputs `Signature and comment signature verified` and inspect the signed `Trusted comment` line matching your downloaded release (for example, `Linenbook v2.3.3-r1 Foundation archive manifest` / `Linenbook v2.3.3-r1 Foundation release manifest`, or `v2.3.3` for the original baseline).

### Step 3 — Verify SHA-256 Checksums of Archives and Unpacked Files

#### macOS

```bash
# Verify downloaded .tar.gz and .zip archives
shasum -a 256 -c ARCHIVE_CHECKSUMS.txt

# Unpack and verify every file inside the chosen edition
tar -xzf linenbook-self-hosted-v2.3.3.tar.gz
grep 'linenbook-self-hosted-v2.3.3/' CHECKSUMS.txt | shasum -a 256 -c -
```

#### Linux

```bash
# Verify downloaded .tar.gz and .zip archives
sha256sum -c ARCHIVE_CHECKSUMS.txt

# Unpack and verify every file inside the chosen edition
tar -xzf linenbook-self-hosted-v2.3.3.tar.gz
grep 'linenbook-self-hosted-v2.3.3/' CHECKSUMS.txt | sha256sum -c -
```

#### Windows (PowerShell)

```powershell
# Verify downloaded archive SHA-256 digests against ARCHIVE_CHECKSUMS.txt
Get-Content ARCHIVE_CHECKSUMS.txt | ForEach-Object {
  $parts = $_ -split '\s+'
  $expected = $parts[0].ToLowerInvariant()
  $file = $parts[1]
  if (Test-Path $file) {
    $actual = (Get-FileHash -Algorithm SHA256 $file).Hash.ToLowerInvariant()
    if ($actual -eq $expected) { Write-Host "OK   $file" }
    else { Write-Error "FAIL $file (expected $expected, got $actual)" }
  }
}
```

### Step 4 — Verify GitHub Release Attestations *(Immutable Releases: `v2.3.3-r1+`)*

For releases published **after** GitHub Immutable Releases was enabled on the repository (`v2.3.3-r1+`), you can additionally verify GitHub's automatic release attestation via the GitHub CLI:

```bash
gh release verify v<VERSION> --repo Linenbook/linenbook
gh release verify-asset v<VERSION> linenbook-self-hosted-v<VERSION>.tar.gz --repo Linenbook/linenbook
```

*(Note: GitHub Immutable Releases protects releases published after enablement; it does not retroactively lock earlier mutable releases such as `v2.3.2` and `v2.3.3`.)*

---

## 4. Future Release Publication Workflow (GitHub Immutable Releases)

GitHub Immutable Releases is enabled on `Linenbook/linenbook`, so published release assets and tags (`v2.3.3-r1+`) become permanently locked and cannot be modified, appended, or deleted. All new releases must follow this strict **draft-first** workflow:

1. **Build & Package Reproducibly:** Run clean-build verification (`2`-clean-build byte-identical check) and `release:package` to produce deterministic archives, `CHECKSUMS.txt`, `ARCHIVE_CHECKSUMS.txt`, and `release-manifest.json`.
2. **Sign Offline Under Founder Custody:** Founder verifies local archive and manifest SHA-256 hashes, then signs `CHECKSUMS.txt` and `ARCHIVE_CHECKSUMS.txt` locally with the offline Minisign key (`minisign -Sm ... -t "Linenbook v<VERSION> ..."`).
3. **Create a Draft GitHub Release:** Create the GitHub Release with `draft: true` (assets remain mutable only while in draft state).
4. **Attach All Assets & Detached Signatures:** Upload all archives, `CHECKSUMS.txt`, `ARCHIVE_CHECKSUMS.txt`, `CHECKSUMS.txt.minisig`, `ARCHIVE_CHECKSUMS.txt.minisig`, `release-manifest.json`, `RELEASE_NOTES.md`, `LICENSE`, and `THIRD_PARTY_NOTICES.md` to the draft release.
5. **Verify Draft Completeness:** Independently verify every draft asset digest and detached `.minisig` signature before publishing.
6. **Publish Release (`draft: false`):** Publishing permanently locks the Git tag and all attached assets and triggers GitHub's automatic Sigstore release attestation.

---

## 5. Signing-Key Custody, Backup, Rotation & Compromise Response

### Custody & Backup Policy
- **Exclusive founder custody:** The Minisign secret key (`minisign.key`) is generated and stored solely on founder-controlled hardware protected by a strong, unique passphrase (never stored in Git, CI secrets, cloud build logs, backups of the repository, or shared with automated agents).
- **Offline encrypted backup:** Maintain at least two physically separate encrypted offline backups of the passphrase-protected secret key (e.g., encrypted hardware media / offline vault), stored separately from the passphrase recovery record.
- **Public key transparency:** The public key (`RW...`) is published identically across `docs/LINENBOOK_SIGNING_KEY.pub`, `docs/RELEASE_SECURITY.md`, and `https://linenbook.app/docs`.

### Planned Key Rotation
1. Generate a new Ed25519 keypair offline under exclusive founder custody (`minisign -G -E`).
2. Publish a dated rotation notice signed by **both** the outgoing key and the incoming key, listing the new key ID and effective date.
3. Update `docs/LINENBOOK_SIGNING_KEY.pub`, `docs/RELEASE_SECURITY.md`, and `https://linenbook.app/docs`, archiving the previous public key with its valid date window so historical releases remain verifiable.

### Suspected Key Compromise Response
If the private signing key or its passphrase is ever suspected of unauthorized exposure:
1. **Immediate revocation notice:** Publish a prominent revocation advisory in `SECURITY.md`, `docs/RELEASE_SECURITY.md`, and `https://linenbook.app/docs` naming the compromised key ID and timestamp after which signatures from that key must not be trusted.
2. **Audit published releases:** Independently compare every published GitHub Release asset and manifest against offline founder-archived SHA-256 records and GitHub immutable release attestations.
3. **Issue replacement key:** Generate a fresh offline keypair (`minisign -G -E`), publish the new public key across all official channels, and re-sign verified manifests with the new key (keeping the historical SHA-256 digests unchanged).
4. **Notify affected users:** Document the incident, scope, and verification steps transparently in GitHub Security Advisories and release notes.
