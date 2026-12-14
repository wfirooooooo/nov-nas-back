# nov-nas-back

[![Latest Release](https://img.shields.io/github/v/release/wfirooooooo/nov-nas-back?color=2563eb)](https://github.com/wfirooooooo/nov-nas-back/releases/latest)
[![Platforms](https://img.shields.io/badge/platforms-Windows%20%7C%20macOS%20%7C%20Linux-0f766e)](https://github.com/wfirooooooo/nov-nas-back/releases/latest)
[![Encryption](https://img.shields.io/badge/encryption-X25519%20%2B%20XChaCha20--Poly1305-1e3a8a)](#asymmetric-public-key-encryption)
[![License: MIT](https://img.shields.io/github/license/wfirooooooo/nov-nas-back)](LICENSE)

**English** | [简体中文](README.zh-CN.md) | [Illustrated HTML Manual (EN)](docs/manual.en.html) | [图文手册 (中文)](docs/manual.html)

**nov-nas-back** is a fast, lightweight offline incremental backup tool for **Synology NAS** shared folders across **Windows, macOS, and Linux**. It combines **asymmetric public-key encryption** (the backup host can only encrypt and cannot decrypt historical backups), a **v3 content-addressed read-only object store** (true zero-duplicate storage even on exFAT, immune to accidental Excel edits), **cumulative deleted-file preservation**, and **four-layer ransomware defense** in a single standalone binary.

---

## Highlights

- **Asymmetric Public-Key Encryption (`NVENC2`)** — Hybrid **X25519 + XChaCha20-Poly1305 STREAM** authenticated encryption. The backup machine only holds the **public key (`nvpub1:...`)** for one-way encryption; the **private key (`nvsec1:...`)** stays completely offline until restore. Even if the backup machine is compromised, historical backups cannot be decrypted.
- **v3 Content-Addressed Object Store & Automatic GC** — All payloads are stored deduplicated, extensionless, and **read-only** in `dest/.objects/`, while each snapshot folder (`dest/.snapshots/<timestamp>/`) contains only a tiny read-only `manifest.json`. Works with true zero-duplicate storage on **every filesystem including exFAT/FAT32**, eliminates "duplicate folder size" confusion, and prevents double-clicking encrypted `.xlsx`/`.docx` files in Office. Pruning automatically triggers crash-safe mark-and-sweep GC.
- **Preserve Deleted Files by Default (`preserve_deleted = true`)** — Files deleted on the NAS are automatically carried over into new snapshots with zero extra disk space (overridable to `false` per job for strict mirror mode), and `restore` recovers normal writable files with original names and `mtime`.
- **Special Filenames & Skip-on-Error Resilience** — Lossless handling for spaces, Unicode/emoji, near-255-byte names, Windows long paths (`\\?\`), case-only collisions, and legacy non-UTF-8 bytes; unreadable/locked files are skipped and recorded in `manifest.json` (`skipped`) without halting the rest of the backup.
- **Four-Layer Ransomware Defense** — Versioned immutable snapshots, pre-copy change-rate gate, Keyed BLAKE3 content verification (catches forged timestamps), and per-snapshot integrity manifests with optional AEAD decryption auditing.
- **Multi-Folder & Cross-Platform Interoperable** — Back up any number of NAS folders with per-job encryption toggles/keypairs; backups created on Windows can be verified and restored on macOS or Linux (and vice versa), with full backward compatibility for existing v1/v2 snapshots.
- **Outlook Email Notifications (OAuth 2.0 + Microsoft Graph API)** — Optional HTML execution reports for `run` and `verify` via Microsoft Graph over HTTPS 443 using OAuth 2.0 tokens (`client_credentials` for enterprise Microsoft 365, or `delegated` Device Code + `0600` rolling refresh token)—no legacy SMTP passwords, and notification errors never fail a backup.

---

## Download & Verify

Download the prebuilt release archive for your platform from [**GitHub Releases**](https://github.com/wfirooooooo/nov-nas-back/releases/latest):

| Platform | Architecture | Release Asset |
| :--- | :--- | :--- |
| **Windows** | x86_64 | `nov-nas-back-windows-x86_64.zip` |
| **macOS** | Apple Silicon (arm64) | `nov-nas-back-macos-aarch64.tar.gz` |
| **Linux** | x86_64 | `nov-nas-back-linux-x86_64.tar.gz` |

Each archive includes the standalone binary, `config.example.toml`, `docs/manual.en.html`, `docs/manual.html`, and `LICENSE`. Verify checksums against `SHA256SUMS.txt` before running:

```bash
# macOS / Linux
sha256sum -c SHA256SUMS.txt

# Windows (PowerShell)
Get-FileHash .\nov-nas-back-windows-x86_64.zip -Algorithm SHA256
```

---

## Quick Start

### 1. Generate an Offline X25519 Keypair

Run `keygen` on a trusted machine or offline USB drive:

```bash
nov-nas-back keygen --private-output /offline-usb/backup.key
# Creates:
#   /offline-usb/backup.key      (nvsec1:... — PRIVATE KEY: keep offline!)
#   /offline-usb/backup.key.pub  (nvpub1:... — PUBLIC KEY: deploy to backup host)
```

> [!CAUTION]
> **Never leave the private key (`nvsec1:...`) on the backup machine or inside any backup destination directory.** Back up the private key offline (password manager / encrypted USB / paper backup). Losing the private key means encrypted backups can never be decrypted.

### 2. Create `config.toml`

Copy [`config.example.toml`](config.example.toml) to `config.toml` and configure your NAS folders and **public key** only:

```toml
[global]
concurrency = 4
rate_limit_mbps = 20          # Global bandwidth cap in MB/s; 0 = unlimited
log_dir = "logs"
keep_snapshots = 7            # Snapshots to retain; 0 = never prune (auto GC after prune)
preserve_deleted = true       # Retain NAS-deleted files in new snapshots (false = strict mirror)
change_rate_threshold = 0.3   # Abort if >30% of existing files changed
min_changed_files = 100
verify = "sample"             # size | sample | full

[global.encryption]
enabled = true
public_key_file = 'C:\ProgramData\nov-nas-back\backup.pub'
# Or use an environment variable (takes precedence over public_key_file):
# public_key_env = "NOV_NAS_BACK_PUBLIC_KEY"

[[jobs]]
name = "photo"
source = '\\192.168.1.10\photo'
dest   = 'D:\backup\photo'

[[jobs]]
name = "finance"
source = '\\192.168.1.10\finance'
dest   = 'D:\backup\finance'
# Optional: isolate sensitive folders with their own public key
# public_key_file = 'C:\ProgramData\nov-nas-back\finance.pub'

[[jobs]]
name = "movies"
source = '\\192.168.1.10\movies'
dest   = 'D:\backup\movies'
encrypt = false               # Disable encryption for specific folders
```

> On Windows, wrap paths in single quotes (`'...'`) in TOML to avoid backslash escaping.

### 3. Preflight Check & Run Backup

```bash
# Verify NAS reachability, destination writability, and public key validity
nov-nas-back check --config config.toml

# Run all configured backup jobs (or add --job photo for a single job)
nov-nas-back run --config config.toml
```

### 4. Inspect Snapshots, Verify & Restore

```bash
# List snapshots with file counts and encryption status (no key required)
nov-nas-back list --config config.toml

# Verify on-disk ciphertext hashes against manifests (no private key required)
nov-nas-back verify --config config.toml --all

# Deep AEAD authentication tag verification (requires offline private key)
nov-nas-back verify --config config.toml --all --decrypt \
  --private-key-file /offline-usb/backup.key

# Restore a snapshot to a target directory (automatically decrypts encrypted snapshots)
nov-nas-back restore --config config.toml \
  --job photo --snapshot 20261210-020000 --target D:\restore\photo \
  --private-key-file /offline-usb/backup.key
```

---

## Asymmetric Public-Key Encryption

```text
               nov-nas-back keygen (Offline)
              /                             \
   Public Key (nvpub1:...)         Private Key (nvsec1:...)
             |                                |
   [Backup Host (Unattended)]      [Offline Vault / USB]
   check / run / list / verify      restore / verify --decrypt
   (One-way encrypt ONLY)           (Decrypts NVENC2 streams)
```

- **Prefix Guard**: Configuring a private key (`nvsec1:`) in a public-key slot—or passing a public key (`nvpub1:`) to `restore`—is rejected immediately.
- **Per-File Ephemeral ECDH**: Every newly copied/changed file uses a fresh ephemeral X25519 keypair + 64 KiB XChaCha20-Poly1305 STREAM frames with header AAD and a `FINAL` frame flag preventing truncation or chunk reordering.
- **Key Fingerprint Lock**: Each snapshot records the public key fingerprint in `manifest.json`; accidentally rotating to a different keypair is caught before mixing ciphertexts.

---

## Ransomware Protection

1. **P0 · Atomic Versioned Snapshots** — Backups stage into `.in-progress-<timestamp>` and atomically commit on full success; failed runs never overwrite or prune previous snapshots.
2. **P1 · Change-Rate Gate** — Before copying begins, if the fraction of *existing* files modified exceeds `change_rate_threshold` (with at least `min_changed_files`), the run aborts with `RansomwareSuspected`.
3. **P2 · Content Verification** — `verify = "sample"` (head/tail 4 KiB Keyed BLAKE3) or `"full"` catches ransomware that modifies file contents while forging size and `mtime`—without decrypting local ciphertexts.
4. **P3 · Integrity Manifest & AEAD Audit** — Every snapshot writes an atomic `manifest.json`; `verify` checks hashes in parallel and `--decrypt` validates every chunk's AEAD tag in a single I/O pass.

---

## Platform Setup

| Platform | NAS Source Path | Recommended Dest FS (for Hard Links) | Automation |
| :--- | :--- | :--- | :--- |
| **Windows** | Native UNC (`'\\192.168.1.10\share'`) with Windows Credential Manager | **NTFS** | Windows Task Scheduler (`taskschd.msc`) |
| **macOS** | Mounted SMB path (`'/Volumes/share'`) via Finder `⌘+K` or `mount_smbfs` | **APFS** / HFS+ | `launchd` / `cron` |
| **Linux** | Mounted CIFS/NFS path (`'/mnt/nas/share'`) via `mount -t cifs` | **ext4** / XFS / Btrfs | `systemd` timer / `cron` |

> If the destination drive uses **exFAT/FAT32** (which does not support hard links), `nov-nas-back` automatically falls back to streaming copies without failing, though cross-snapshot deduplication will not apply.

---

## CLI Command Reference

| Command | Key Required | Description |
| :--- | :--- | :--- |
| `keygen` | None | Generate an X25519 keypair (`--private-output`, `--public-output`, `--force`, or stdout env format). |
| `check` | Public key (encrypted jobs) | Validate config, source reachability, destination writability, and public key / fingerprint. |
| `run` | Public key (encrypted jobs) | Execute incremental backup for all jobs or a single `--job <name>`. |
| `list` | None | List snapshots, file counts, and encryption status. |
| `verify` | None (`--decrypt` needs private key) | Parallel integrity check (`--all`, `--job`, `--decrypt`, `--private-key-file`, `--private-key-env`). |
| `restore` | Private key (encrypted snapshots) | Parallel restore with decryption, length verification, and `mtime` restoration. |
| `mail test` / `mail auth` | OAuth 2.0 Token | Send a Graph API test email (`mail test`) or run Device Code login (`mail auth` for `delegated` mode). |

Exit code is `0` on success and non-zero on failure. Set `RUST_LOG=debug` for detailed per-file logs and `RAYON_NUM_THREADS` to tune parallel scan/verify/restore concurrency.

---

## Configuration Reference

| Field | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `global.concurrency` | integer | `4` | Concurrent copy/encrypt workers (`>= 1`). |
| `global.rate_limit_mbps` | number | `0` | Global rate limit in MB/s (`0` = unlimited). |
| `global.log_dir` | string | `"logs"` | Daily rolling log output directory. |
| `global.keep_snapshots` | integer | `7` | Retained snapshots (`0` = keep all). |
| `global.change_rate_threshold` | number | `0.3` | Ransomware gate threshold (`[0.0, 1.0]`, `0` disables). |
| `global.min_changed_files` | integer | `100` | Absolute modified-file floor for the gate. |
| `global.verify` | string | `"sample"` | Content check level: `size`, `sample`, or `full`. |
| `global.encryption.enabled` | boolean | `false` | Global default encryption toggle. |
| `global.encryption.public_key_file` | string | *(none)* | Path to public key file (`nvpub1:...`). |
| `global.encryption.public_key_env` | string | *(none)* | Env var holding public key (overrides `public_key_file`). |
| `jobs[].name` | string | *(required)* | Unique job name. |
| `jobs[].source` | string | *(required)* | NAS shared folder path. |
| `jobs[].dest` | string | *(required)* | Local backup destination (must not overlap across jobs). |
| `jobs[].encrypt` | boolean | *(inherits)* | Per-job encryption toggle override. |
| `jobs[].public_key_file` / `public_key_env` | string | *(inherits)* | Per-job public key source override. |

---

## Documentation & Support

- **Full Illustrated User Manual**: Open [`docs/manual.en.html`](docs/manual.en.html) (English) or [`docs/manual.html`](docs/manual.html) (简体中文) locally in any browser — offline single-file HTML with architecture diagrams, platform tabs, and troubleshooting.
- **Issues & Feedback**: Please report bugs or feature requests via [GitHub Issues](https://github.com/wfirooooooo/nov-nas-back/issues).

## License

Documentation and distribution assets are provided under the [MIT License](LICENSE).
