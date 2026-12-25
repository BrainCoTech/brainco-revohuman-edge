# RevoHuman Edge Data Collection · Receiving Service Reference & Deployment Guide (v1.0.5)

The RevoHuman receiving service (`revohuman-ingest`) is a lightweight HTTPS server deployed on your site's local network (for example, a Linux server or Synology NAS). It securely ingests recorded episodes from multiple RevoHuman collection boards, verifies per-file SHA-256 checksums, applies clock-corrected dataset dating, lands episodes atomically as read-only datasets, and optionally hosts **LAN System OTA updates** and a **downstream collection-order relay**.

This guide is written for site IT and operations administrators. It covers both the **server-side architecture, security model, disk layout, and HTTPS Interface v1 specification**, and **step-by-step deployment, operations, backup/recovery, upgrade, and troubleshooting tutorials** for Linux and Synology DSM 7.2.

> **Document Scope & Package Delivery**
> - **Server-side reference & deployment (this guide)**: covers deploying `revohuman-ingest` on a LAN server or NAS, issuing certificates and per-board tokens, enabling optional extensions, and ongoing maintenance.
> - **Board-side setup**: once the server is running, follow [Receiving Service Setup](receiving-service_en.md) to enter the server URL, device token, and `ca.pem` on each collection board.
> - **Obtaining the offline deployment bundle**: container images and offline bundles (`images-<ver>.tar`, `project-<ver>.tar`, `SHA256SUMS-<ver>`) are not hosted in this public repository. **Contact after-sales support** to obtain the offline deployment bundle, and always verify SHA-256 checksums before installation.
> - **Sanitized examples**: all IP addresses (`192.0.2.10`), subnets (`192.0.2.0/24`), Device IDs (`RevoHuman-DEMO0001`), glove serials (`BCRH1PL000000001`), and site names (`Site-NAS-Ingest`) shown below are documentation placeholders. Substitute your site's real values during deployment.

**Contents**

- [Part 1: Architecture, Security, Disk Layout & HTTPS Interface v1](#part-1-architecture-security-disk-layout--https-interface-v1)
  - [1.1 System Role, Runtime & Security Architecture](#11-system-role-runtime--security-architecture)
  - [1.2 Resumable Upload & Atomic Dataset Landing Lifecycle](#12-resumable-upload--atomic-dataset-landing-lifecycle)
  - [1.3 Dataset Disk Layout & Core File Schemas](#13-dataset-disk-layout--core-file-schemas)
  - [1.4 HTTPS Interface v1 Specification](#14-https-interface-v1-specification)
- [Part 2: Step-by-Step Deployment & Onboarding Tutorial](#part-2-step-by-step-deployment--onboarding-tutorial)
  - [2.1 System Prerequisites & Offline Bundle Verification](#21-system-prerequisites--offline-bundle-verification)
  - [2.2 Option A: Standard Linux (Ubuntu / Debian) with Docker Compose](#22-option-a-standard-linux-ubuntu--debian-with-docker-compose)
  - [2.3 Option B: Synology NAS (DSM 7.2 Container Manager)](#23-option-b-synology-nas-dsm-72-container-manager)
  - [2.4 Complete `compose.yaml` Reference & Environment Variables](#24-complete-composeyaml-reference--environment-variables)
  - [2.5 Export Root CA, Issue Tokens, Smoke-Test & Hand Off to Boards](#25-export-root-ca-issue-tokens-smoke-test--hand-off-to-boards)
- [Part 3: Optional Extensions, Daily Operations, Backup, Upgrades & Troubleshooting](#part-3-optional-extensions-daily-operations-backup-upgrades--troubleshooting)
  - [3.1 Enabling LAN System OTA Hosting (Optional)](#31-enabling-lan-system-ota-hosting-optional)
  - [3.2 Enabling Downstream Collection-Order Relay (Optional)](#32-enabling-downstream-collection-order-relay-optional)
  - [3.3 CLI Operations Reference](#33-cli-operations-reference)
  - [3.4 Automatic Backups & Disaster Recovery](#34-automatic-backups--disaster-recovery)
  - [3.5 Smooth Upgrades, Certificate Rotation & Rollback](#35-smooth-upgrades-certificate-rotation--rollback)
  - [3.6 Troubleshooting Reference](#36-troubleshooting-reference)

---

## Part 1: Architecture, Security, Disk Layout & HTTPS Interface v1

### 1.1 System Role, Runtime & Security Architecture

The receiving service ships as a single offline `x86_64` Docker image (`ubuntu:24.04` + Python 3.10+ standard library + system `openssl`, with zero third-party Python runtime dependencies). The container runs as unprivileged `UID/GID 1000:1000`, listens on `TCP 8444` over TLS 1.2+, and includes a built-in container `HEALTHCHECK`.

![RevoHuman Receiving Service System & Security Architecture](images/en/ingest_01_architecture.png)

Key security and isolation properties:

1. **Private Root CA + Server Leaf Certificate (HTTPS / TLS 1.2+)**
   - On first start, the container entrypoint runs `ingest init` automatically, generating a **20-year private Root CA** (`state/pki/ca.pem` + `ca.key`) and a **5-year server leaf certificate** bound to the IPs/hostnames listed in `INGEST_SAN`.
   - The leaf certificate's `notBefore` timestamp is backdated by **7 days** to tolerate minor board clock skew in air-gapped environments.
   - If the server's IP or hostname changes later, update `INGEST_SAN`, run `renew-leaf`, and restart the container. Because the leaf certificate is signed by the same Root CA, **existing boards do not need to re-import `ca.pem`**.
2. **Per-Board Bearer Tokens & Ownership Isolation**
   - Every collection board has a hardware-bound **Device ID** derived from the last 8 hex digits of its wired Ethernet MAC (`RevoHuman-[0-9A-F]{8}`).
   - Administrators issue a dedicated Bearer token (`rvh_` + 32-byte URL-safe secret) per board. The SQLite database (`ingest.db`) **stores only the SHA-256 digest** of each token; the plaintext is displayed once at issuance.
   - Each board has at most **one active token** at a time. Re-issuing immediately revokes the previous token (`401 token_revoked`).
   - An `episode_id` binds permanently to the first board that registers it. Any other board referencing the same `episode_id` receives `403 device_mismatch`.
3. **Strict Directory Isolation & Zero-Delete Design**
   - `INGEST_STATE`, `INGEST_BACKUP_DIR`, and `INGEST_OPS_TOKEN_FILE` **must never reside inside `INGEST_DATASETS`**. The server enforces this invariant at startup and refuses to boot if misconfigured, ensuring private keys and databases can never be scanned by downstream dataset sync tools.
   - There is **no HTTP delete endpoint**. Even the administrator CLI command `discard` only moves directories into `<datasets>/.discarded/<UTC>_<episode_id>[_final]/`; physical deletion is always an explicit host-level action.

---

### 1.2 Resumable Upload & Atomic Dataset Landing Lifecycle

All uploads follow a four-stage pipeline — **hidden dot-prefixed staging → full SHA-256 verification → atomic rename → read-only lock** — so downstream consumers never observe partially written episodes:

![Resumable Upload & Atomic Dataset Landing Lifecycle](images/en/ingest_02_upload_lifecycle.png)

1. **Stage 1: Register Manifest (`POST /episodes`)**
   - On v1.0.5, the board converts each episode to export format before upload, generating `episode.json` and the manifest checksum `sums_sha256`.
   - The server verifies available free space (`free - declared_bytes >= INGEST_MIN_FREE_BYTES`, returning `507` if insufficient), then resolves state:
     - New episode: creates `<datasets>/.partial_<episode_id>/` and returns `state: "new"` with zeroed offsets;
     - Interrupted upload (matching manifest): returns `state: "resume"` with exact on-disk byte offsets;
     - Re-converted manifest for an unfinished episode from the same board: moves the old `.partial_` folder to `.discarded/` and restarts cleanly (`supersede`);
     - Already landed with matching manifest: returns `state: "done"` with the existing receipt (fully idempotent);
     - Already landed with a conflicting manifest: marks `conflict` and never overwrites existing data.
2. **Stage 2: Resumable Chunk Uploads (`PUT /episodes/{id}/files/{path}`)**
   - The board streams chunks with `Upload-Offset` and `Content-Length` (at most `64 MiB` per request; `Transfer-Encoding: chunked` is rejected).
   - Disk size is authoritative: an offset mismatch returns `409 offset_mismatch` with the real on-disk `offset` so the board aligns and resumes seamlessly. Bytes written before a dropped connection are preserved.
   - Built-in concurrency limits (default `2` concurrent PUTs per board, `8` globally) prevent storage saturation (`503 overloaded` + `Retry-After`).
3. **Stage 3: Full SHA-256 Verification & Receipt (`POST /episodes/{id}/commit`)**
   - Checks that every file's size matches the manifest (`409 size_mismatch` otherwise), then hashes all files in a background verification pool (`INGEST_VERIFY_JOBS=2`).
   - Any corrupted file is truncated to 0 bytes, the episode returns to `receiving`, and the server responds `422 sha256_mismatch` with `bad_files` so only corrupted files are re-uploaded.
   - Once verified, the server renames the top-level `.mcap` to match the slot number, updates `metadata.yaml`, writes the final `SHA256SUMS` and `receipt.json`, and `fsync`s every file and directory.
   - Completes synchronously (`200 done`) if finished within `INGEST_COMMIT_WAIT_S` (30 s); otherwise returns `202 verifying` for the board to poll via `GET /episodes/{id}`.
4. **Stage 4: Atomic Rename & Read-Only Lock**
   - Determines the target dataset directory from collection profile, device name, task name, optional collection order code, and clock-corrected recording date, allocates the next monotonic integer slot (`0`, `1`, `2`, …) under lock, atomically renames `.partial_<id>/` to `<dataset>/<slot>/`, and `fsync`s both sides.
   - Locks all landed files to `0444` and directories to `0555`, then rewrites `duration.json` and `.sources.json`.

---

### 1.3 Dataset Disk Layout & Core File Schemas

#### Dataset Directory Naming Convention

Completed episodes live under `<INGEST_DATASETS>/<dataset_name>/<slot>/`, where `<dataset_name>` consists of 4 segments (plus an optional disambiguation suffix):

```text
<prefix>_<profile>_<device_name>_<task_name>_<MMDD>[_NN]/
```

| Segment | Format / Values | Source & Rules |
|---|---|---|
| `<prefix>` | Default `revohuman` | Environment variable `INGEST_DEVICE_TYPE_PREFIX` |
| `<profile>` | `hands` (hands only) / `hands_ego` (hands + EGO headset) / `hands_head` (hands + EGO + head tracker) | Read from `episode.json` (`collection_mode`) or `episode.manifest.json`; falls back to presence of `ego_e6/` only for legacy pre-profile records |
| `<device_name>` | `Revohuman_<N>` (positive integer without leading zeros, e.g. `Revohuman_1`) | Auto-incremented on `issue` or explicitly assigned via `--name`; **permanently bound to the board's Device ID** — cannot be renamed once data is ingested and never reused |
| `<task_name>` | Unicode/CJK preserved; whitespace, control chars, and `/ \ : * ? " < > \|` collapsed to `_`; standalone 8-digit `20YYMMDD` rewritten to `YYYY-MM-DD` so downstream date parsers never misread it; truncated cleanly at ≤ 120 UTF-8 bytes | Read from `episode.json` (`task_name`), falling back to `task_id` |
| `<MMDD>` | Clock-corrected recording start month & day in `INGEST_UTC_OFFSET` (default `+08:00`) | Computed from `start_time_ms` + same-boot true clock offset (see Clock Correction below) |
| `[_NN]` | Omitted normally; `_02`, `_03`, … on collision | Appended when a different `task_id` or different `order_code` (or ordered vs. unordered recording) collides with an existing dataset name, keeping **one dataset = one task & one collection order** |

#### Clock Correction, Layout Locking & MCAP Renaming

- **Clock Correction**: RevoHuman boards have no battery-backed RTC, but within a single boot the system clock never jumps after boot-time sync. The server reads the **same-boot (`same_boot: true`)** `true_offset` measured in `episode.manifest.json` to compute `<MMDD>` and logs full details in `receipt.json` under `clock`. Raw timestamps inside `episode.json` and `.mcap` are never altered. Episodes recorded without any clock measurement during that boot are marked `clock.status = "uncorrected"` (inspect anytime with `ingest clock-report`).
- **Layout Locking (`INGEST_LAYOUT_LOCKED=1`, default)**: When downstream platforms sync landed datasets incrementally (append-only by path, size, and mtime), renaming already-landed datasets, slots, or files would leave duplicate or orphan objects downstream. With layout locking enabled, landed names and slot numbers are immutable; only metadata file contents (`duration.json`, `.sources.json`, `.devices.json`, `receipt.json`) may be updated.
- **Top-Level MCAP Renaming**: Top-level `.mcap` files are renamed to `<slot>_ego_rgb_0.mcap` (with EGO) or `<slot>_0.mcap` (hands only), and `metadata.yaml` (`relative_file_paths` and `files[].path`) is updated in sync. The landed `SHA256SUMS` reflects the final filenames and passes `sha256sum -c SHA256SUMS` directly on the host.
- **Downstream Scanner Convention**: All dot-prefixed entries (`.partial_*`, `.discarded`, `.sources.json`, `.devices.json`) are internal management files and must be skipped by downstream dataset scanners. A slot is complete if and only if `receipt.json` is present.

#### Core JSON File Examples

1. **`episode.json`** (written by the board on finalization; from v1.0.5 includes `glove_serials` plus optional `order_code` and `content`):

```json
{
  "schema": "revohuman.episode/1",
  "episode_id": "6f1c9a2e-4b3d-4c8a-9e12-000000000001",
  "device_id": "RevoHuman-DEMO0001",
  "project_id": "local",
  "task_id": "t_42",
  "task_name": "Cup_Pick",
  "order_code": "Revohuman_1_T068_1224",
  "glove_serials": {
    "left": "BCRH1PL000000001",
    "right": "BCRH1PR000000002"
  },
  "collection_mode": "hands_head",
  "operator_id": "E0123",
  "episode_index": 0,
  "episode_dir": "20261224_101500_123__ep000000__6f1c9a2e",
  "start_time_ms": 1798078500123,
  "complete_time_ms": 1798078542456,
  "clock_synced": null,
  "system_version": "1.0.5",
  "finalized_at": "2026-12-24T02:16:00.000Z",
  "files": 46,
  "bytes": 188999544,
  "content": { "format": "export" }
}
```

2. **`receipt.json`** (written last by the receiving service before atomic rename):

```json
{
  "episode_id": "6f1c9a2e-4b3d-4c8a-9e12-000000000001",
  "device_id": "RevoHuman-DEMO0001",
  "project_id": "local",
  "task_id": "t_42",
  "order_code": "Revohuman_1_T068_1224",
  "files": 47,
  "bytes": 189000120,
  "sums_sha256": "<board manifest SHA256SUMS digest>",
  "stored_sums_sha256": "<landed SHA256SUMS digest after rename>",
  "received_at": "2026-12-24T02:16:12.345Z",
  "verify_seconds": 2.4,
  "server_version": "1.0.14",
  "path": "revohuman_hands_head_Revohuman_1_Cup_Pick_1224/0",
  "dataset": "revohuman_hands_head_Revohuman_1_Cup_Pick_1224",
  "index": 0,
  "device_name": "Revohuman_1",
  "device_type": "revohuman_hands_head",
  "collection_mode": "hands_head",
  "task_name": "Cup_Pick",
  "renamed": { "ep000000_6f1c9a2e.mcap": "0_ego_rgb_0.mcap" },
  "checks": {},
  "clock": {
    "status": "corrected",
    "source": "ntp",
    "measured_at": "start",
    "same_boot": true,
    "true_minus_board_ms": 12.4,
    "uncertainty_ms": 5.2,
    "board_start_ms": 1798078500123,
    "board_start": "2026-12-24T02:15:00.123Z",
    "corrected_start_ms": 1798078500135,
    "corrected_start": "2026-12-24T02:15:00.135Z"
  }
}
```

3. **`duration.json`** (dataset-level summary updated on every commit or discard; includes `order_code` when recorded under a collection order):

```json
{
  "project_id": "local",
  "task_id": "t_42",
  "task_model_id": "Revohuman_1_Cup_Pick_1224",
  "device_type": "revohuman_hands_head",
  "order_code": "Revohuman_1_T068_1224",
  "unit": "hours",
  "valid_episode_count": 2,
  "skipped_episode_count": 0,
  "total_hours": 0.0235,
  "episodes": [
    { "episode": "0", "hours": 0.0118 },
    { "episode": "1", "hours": 0.0117 }
  ],
  "skipped": []
}
```

4. **`.sources.json` & `.devices.json`** (dot-prefixed internal ledgers):
   - `<dataset>/.sources.json`: maps `device_name → episode_id → slot` so re-uploads preserve original slots and discarded slot indices are never recycled.
   - `<datasets>/.devices.json`: maps every `device_name ↔ device_id` across the site, allowing downstream platforms to read device assignments directly and protecting numbering continuity if the database is rebuilt.

---

### 1.4 HTTPS Interface v1 Specification

All endpoints share the prefix `/api/ingest/v1`, use HTTPS over persistent HTTP/1.1 connections, require `Authorization: Bearer <rvh_token>`, and return UTF-8 JSON (except OTA binary downloads). Errors follow `{"error": "<code>", "message": "<description>", ...extra}`.

#### Field Validation Rules

| Field | Validation Rule |
|---|---|
| `device_id` | `^RevoHuman-[0-9A-F]{8}$`; must match the token's bound board |
| `episode_id` | `^[A-Za-z0-9_-]{1,64}$` |
| `project_id`, `task_id` | `^[A-Za-z0-9_-]{1,64}$` (`local` when not tied to a project) |
| `episode_dir` | `^[A-Za-z0-9_-][A-Za-z0-9._-]{0,127}$` |
| `files[].path` | Relative `/`-separated path, up to 16 segments; each segment matches `^[A-Za-z0-9_-][A-Za-z0-9._-]{0,127}$` (no empty segments, `.`, `..`, dot-prefixed segments, or duplicates); top-level `SHA256SUMS` and `receipt.json` are reserved |
| `files[].size` / `sha256` | Non-negative integer / 64-char lowercase hex |
| Episode limits | `1–5000` files (`INGEST_MAX_FILES`); total size ≤ `64 GiB` (`INGEST_MAX_EPISODE_BYTES`) |

#### Endpoint Reference

| Group | Method & Path (prefix `/api/ingest/v1`) | Purpose & Key Response Fields |
|---|---|---|
| **Connectivity & Clock** | `GET /whoami` | Called by board *Test*; returns `device_id`, `server_time`, `server_time_ms`, `space_ok`, `server_version`, `name` (`INGEST_NAME`) |
| **Core Ingest** | `POST /episodes` | Registers manifest + `sums_sha256`; returns `state` (`new` / `resume` / `verifying` / `done` / `conflict`) with `files` offsets or `receipt` |
| **Core Ingest** | `PUT /episodes/{id}/files/{path}` | Uploads a chunk with `Upload-Offset` and `Content-Length` (≤ `64 MiB`, no chunked); returns `{"offset": n+m}` |
| **Core Ingest** | `GET /episodes/{id}` | Returns current state, per-file disk offsets, `receipt`, or `bad_files` for this board (used for recovery & commit polling) |
| **Core Ingest** | `POST /episodes/{id}/commit` | Runs SHA-256 verification, renaming, and atomic landing; returns `200 done` within 30 s or `202 verifying` |
| **LAN OTA** (Optional) | `GET /ota/latest?current=<ver>` | Enabled when `INGEST_OTA_DIR` is set; returns `available` and latest package metadata (`version`, `sha256`, `size`, `release_notes`) |
| **LAN OTA** (Optional) | `GET / HEAD /ota/packages/{sha256}` | Streams `.hdxota` bytes with `X-Package-Sha256` header; supports `Range: bytes=N-` / `bytes=N-M` (`206 Partial Content`) |
| **Order Relay** (Optional) | `GET /tasks` | Enabled when `INGEST_OPS_URL` is set; fetches this board's orders (including `received` count), falling back to local cache with `stale: true` if upstream is unreachable |
| **Order Relay** (Optional) | `POST /tasks/{code}/target` | Relays a collection target-count update (with optimistic lock `ver` and optional `operator` ID); any non-`200` leaves target unchanged |

#### HTTP Status & Error Codes

| HTTP | `error` | When It Occurs | Board / Admin Action |
|---|---|---|---|
| `400` | `bad_manifest` / `bad_path` / `bad_range` / `bad_request` | Invalid manifest checksum, illegal path, missing `Upload-Offset`, or chunked body | Board marks failed and displays reason |
| `401` | `token_invalid` / `token_revoked` | Missing, wrong, or revoked token | Admin reissues token; update on the board via *Edit* |
| `403` | `device_mismatch` | `device_id` does not match token, or episode belongs to another board | Verify tokens were not swapped between boards |
| `404` | `not_found` | Unknown route/episode, or optional OTA / Order Relay feature disabled | Verify feature config or re-run `POST /episodes` |
| `409` | `offset_mismatch` / `size_mismatch` / `busy` / `bad_state` | Offset drift, incomplete file sizes, or concurrent write to same file | Board resumes from returned on-disk `offset` |
| `409` | `no_device_name` | Board calling `/tasks` has no `Revohuman_N` name registered yet | Admin assigns a name via `ingest name` or `issue` |
| `413` | `too_large` | Chunk > `64 MiB`, episode > max size, or > `5000` files | Review configured limits or oversized episode |
| `422` | `sha256_mismatch` | Hash mismatch detected during commit | Server truncates corrupted files to 0; board re-uploads only `bad_files` |
| `502` | `ops_auth` / `ops_config` / `ops_error` | Downstream token invalid, missing CA/token, or downstream rejected request | Inspect with `ingest tasks <device>` and verify upstream registration |
| `503` | `overloaded` / `busy` / `ops_unavailable` | Upload/OTA concurrency cap reached, or upstream unreachable with no cache | Board backs off per `Retry-After` and retries |
| `507` | `insufficient_storage` | Free disk space below `INGEST_MIN_FREE_BYTES` | Free/expand storage or lower `INGEST_MIN_FREE_BYTES` and restart |

---

## Part 2: Step-by-Step Deployment & Onboarding Tutorial

Deploying the receiving service from an offline bundle to a verified board connection takes six straightforward steps and requires no internet access on the server:

![End-to-End Deployment & Onboarding Workflow (6 Steps)](images/en/ingest_03_deploy_workflow.png)

### 2.1 System Prerequisites & Offline Bundle Verification

#### Host & Network Requirements

| Requirement | Recommendation |
|---|---|
| **Architecture & OS** | `x86_64` (amd64); any modern Linux (Ubuntu 22.04/24.04, Debian 12, etc. with Docker Engine + Docker Compose v2) or **Synology NAS (DSM 7.2+ with Container Manager)** |
| **CPU & RAM** | Minimum 2 vCPU / 2 GiB RAM; 4 vCPU / 4 GiB+ recommended for concurrent uploads with `INGEST_VERIFY_JOBS=2` |
| **Storage** | High-capacity volume or RAID array. **Available free space must exceed `INGEST_MIN_FREE_BYTES`** (default `2TiB`; lower this, e.g. to `200GiB`, on smaller servers or test hosts, otherwise uploads immediately fail with `507`) |
| **Network & Port** | Assign a **static LAN IP** (or stable internal hostname) reachable from the boards' wired Ethernet or USB Wi-Fi subnet, with **TCP `8444`** allowed |

#### Offline Bundle Contents & Checksum Verification

Request the three offline bundle files for your target release from after-sales support:

| File | Contents |
|---|---|
| `images-<ver>.tar` | Offline Docker image archive (`revohuman-ingest:<ver>`, `x86_64`) |
| `project-<ver>.tar` | Project skeleton containing `compose.yaml` and an empty `state/` directory owned by `1000:1000` |
| `SHA256SUMS-<ver>` | SHA-256 checksum manifest for both tarballs |

Copy all three files to the server (e.g. `/opt/bundles/` on Linux or `/volume1/docker/_bundles/` on Synology) and verify integrity first:

```bash
cd /opt/bundles    # Synology example: cd /volume1/docker/_bundles
sha256sum -c SHA256SUMS-<ver>
```

Proceed only after both lines report **`OK`**. Choose **Option A (Standard Linux)** or **Option B (Synology DSM 7.2)** below.

---

### 2.2 Option A: Standard Linux (Ubuntu / Debian) with Docker Compose

Run the following commands as `root` (`sudo -i`). The example uses `/srv/revohuman` for data/backup/OTA storage and `/opt/revohuman-ingest` for the Compose project (adjust paths as needed to match your mount points):

#### Step 1: Create Persistent Directories with `1000:1000` Ownership

```bash
mkdir -p /srv/revohuman/datasets \
         /srv/revohuman/backup \
         /srv/revohuman/ota \
         /opt/revohuman-ingest

chown 1000:1000 /srv/revohuman/datasets /srv/revohuman/backup
chmod 0755 /srv/revohuman/datasets /srv/revohuman/ota
chmod 0700 /srv/revohuman/backup
```

> **Security rule**: `state/` and `backup/` hold the Root CA private key (`ca.key`) and token hashes. **Never place them inside `datasets/`**, and never bind-mount an entire parent share into the container.

#### Step 2: Load the Offline Image and Extract the Project

```bash
docker load -i /opt/bundles/images-<ver>.tar

# Extract as root with --numeric-owner so state/ retains uid/gid 1000
tar -xp --numeric-owner -f /opt/bundles/project-<ver>.tar -C /opt/revohuman-ingest
chown 1000:1000 /opt/revohuman-ingest/state
chmod 0750 /opt/revohuman-ingest/state
```

#### Step 3: Edit `compose.yaml`

Open `/opt/revohuman-ingest/compose.yaml` (see Section 2.4 for the complete template and all environment variables) and update four key settings:

1. **Host-side `volumes`**: point to `/srv/revohuman/datasets:/data/datasets`, `./state:/data/state`, `/srv/revohuman/backup:/data/backup` (and optionally `/srv/revohuman/ota:/data/ota:ro`).
2. **`INGEST_SAN`**: set to the static IP or hostname that boards will use to reach this server (comma-separated if multiple, e.g. `"192.0.2.10,ingest.local"`).
3. **`INGEST_NAME`**: set a recognizable site name (e.g. `"Site-NAS-Ingest"`) displayed on boards during *Test*.
4. **`INGEST_MIN_FREE_BYTES`**: set below your volume's current free capacity (keep `"2TiB"` on large NAS arrays, or lower to e.g. `"200GiB"` on smaller Linux servers).

#### Step 4: Start the Container and Verify Auto-Initialization

```bash
cd /opt/revohuman-ingest
docker compose up -d
docker logs -f revohuman-ingest
```

On first start, the entrypoint runs `python3 -m ingest init` automatically (creating the 20-year Root CA, 5-year leaf certificate, and `ingest.db`; subsequent restarts leave existing files untouched) and starts the HTTPS server. Verify that the logs print the listening address `https://0.0.0.0:8444`, the Root CA SHA-256 fingerprint, and the initial state backup path, then confirm `docker ps` reports `Up ... (healthy)`.

#### Step 5: Open Firewall Port (`TCP 8444`)

Allow `8444/TCP` strictly from your collection-board LAN subnet (example with `ufw`):

```bash
ufw allow from 192.0.2.0/24 to any port 8444 proto tcp
ufw status
```

Continue to [Section 2.5](#25-export-root-ca-issue-tokens-smoke-test--hand-off-to-boards) to export `ca.pem`, issue tokens, and smoke-test the deployment.

---

### 2.3 Option B: Synology NAS (DSM 7.2 Container Manager)

> **Running `root` commands on Synology DSM**
> - **Option 1 (recommended)**: SSH into the NAS as an administrator and run `sudo -i`.
> - **Option 2 (when SSH is disabled)**: open **Control Panel → Task Scheduler → Create → Triggered Task → User-defined script**, select user **`root`**, paste the script (redirecting output to a log file in a shared folder), run it once manually, then delete the task. **Never put `%` characters inside a DSM Task Scheduler script** — DSM's save API rejects them with HTTP 502.

#### Step 1: Create Dataset & Backup Folders and Strip Inherited ACLs (Critical!)

Synology shared folders inherit Windows/SMB ACLs by default. **If you skip `synoacltool -del`, container `UID 1000` typically cannot write to the directory and post-commit `0444/0555` read-only locks fail.** Run this only on the dedicated subfolders below (leave parent shared folders untouched):

```bash
# 1. Dataset landing subfolder (must not start with @, ., or #)
mkdir -p /volume1/dataset/revohuman
synoacltool -del /volume1/dataset/revohuman
chown 1000:1000 /volume1/dataset/revohuman
chmod 0755 /volume1/dataset/revohuman

# 2. Automatic state backup folder (kept outside datasets/)
mkdir -p /volume1/revohuman/ingest-backup
synoacltool -del /volume1/revohuman/ingest-backup
chown 1000:1000 /volume1/revohuman/ingest-backup
chmod 0700 /volume1/revohuman/ingest-backup
```

> If you plan to enable LAN OTA hosting (Section 3.1), also create `/volume1/revohuman/ota` and grant `Everyone` **Read** permission (applied to subfolders and files) in DSM File Station so `uid 1000` can read `.hdxota` packages copied over SMB.

#### Step 2: Load the Image and Extract the Project

```bash
docker load -i /volume1/docker/_bundles/images-<ver>.tar

mkdir -p /volume1/docker/revohuman-ingest
# Must run as root with --numeric-owner so state/ stays owned by 1000:1000
tar -xp --numeric-owner -f /volume1/docker/_bundles/project-<ver>.tar -C /volume1/docker/revohuman-ingest

# Strip inherited ACLs from the docker share so regular SMB users cannot read state/pki/ca.key
synoacltool -del /volume1/docker/revohuman-ingest/state
chown 1000:1000 /volume1/docker/revohuman-ingest/state
chmod 0750 /volume1/docker/revohuman-ingest/state
```

> **Private-key visibility note**: With inherited ACLs stripped and POSIX modes `0750`/`0700`/`0600` owned by `uid 1000`, regular NAS accounts cannot list or read `state/` or `ingest-backup/` over SMB. Only full NAS administrators (for example SMB `admin users` groups with root-equivalent access) can read them — restrict membership in those groups accordingly.

#### Step 3: Edit `compose.yaml`

Edit `/volume1/docker/revohuman-ingest/compose.yaml` (full reference in Section 2.4) and verify:

- **`INGEST_SAN`**: set to the NAS static LAN IP used by collection boards (e.g. `"192.0.2.10"`; comma-separated if multiple IPs/hostnames).
- **`INGEST_NAME`**: set your site display name (e.g. `"Site-NAS-Ingest"`).
- **`INGEST_MIN_FREE_BYTES`**: confirm this value is smaller than your volume's current free space (default `"2TiB"`).
- If you are not enabling LAN OTA yet, comment out `/data/ota:ro` and `INGEST_OTA_DIR`.

#### Step 4: Start the Project in Container Manager

- **DSM Web UI**: open **Container Manager → Project → Create**, select path `/volume1/docker/revohuman-ingest`, choose **Use existing docker-compose.yml**, and start the project;
- **Or via CLI**:

```bash
cd /volume1/docker/revohuman-ingest && docker compose up -d
docker logs revohuman-ingest
```

Confirm the log shows listening on `https://0.0.0.0:8444`, the Root CA SHA-256 fingerprint, and the initial backup under `/data/backup/ingest-…`.

#### Step 5: Allow `TCP 8444` in DSM Firewall

Open **Control Panel → Security → Firewall → Edit Rules → Create**:

- **Ports**: Custom → Protocol `TCP` → Port `8444`;
- **Source IP**: Specific IP → your board LAN subnet (e.g. `192.0.2.0 / 255.255.255.0`);
- **Action**: Allow.
- Drag this rule **above any Deny-All rule** and save.

---

### 2.4 Complete `compose.yaml` Reference & Environment Variables

#### Annotated `compose.yaml` Template (Linux & Synology Compatible)

```yaml
services:
  revohuman-ingest:
    image: revohuman-ingest:1.0.14          # Match the version loaded via docker load
    container_name: revohuman-ingest
    user: "1000:1000"
    ports:
      - "8444:8444"
    volumes:
      # Example Linux paths; on Synology replace with /volume1/dataset/revohuman, etc.
      - /srv/revohuman/datasets:/data/datasets
      - ./state:/data/state
      - /srv/revohuman/backup:/data/backup
      # Optional: uncomment to host LAN system OTA packages (read-only mount)
      # - /srv/revohuman/ota:/data/ota:ro
    environment:
      # --- Storage & Layout ---
      INGEST_DATASETS: /data/datasets
      INGEST_STATE: /data/state
      INGEST_LAYOUT_LOCKED: "1"             # Keep landed dataset/slot/file names immutable
      INGEST_BACKUP_DIR: /data/backup
      INGEST_BACKUP_KEEP: "14"              # Automatic daily state snapshots (keep 14)
      # --- Network, TLS & Identity ---
      INGEST_PORT: "8444"
      INGEST_SAN: "192.0.2.10"              # Required: server IP(s)/hostname(s), comma-separated
      INGEST_NAME: "Site-NAS-Ingest"        # Shown on boards during Test Connection
      INGEST_DEVICE_TYPE_PREFIX: "revohuman"
      INGEST_UTC_OFFSET: "+08:00"           # Timezone used to compute <MMDD> in dataset names
      # --- Quotas & Concurrency ---
      INGEST_MAX_EPISODE_BYTES: "64GiB"
      INGEST_MIN_FREE_BYTES: "2TiB"         # Returns 507 when free disk drops below this floor
      INGEST_MAX_PUT_BYTES: "64MiB"
      INGEST_MAX_FILES: "5000"
      INGEST_PER_DEVICE: "2"
      INGEST_GLOBAL: "8"
      INGEST_COMMIT_WAIT_S: "30"
      # --- Optional Extension 1: LAN OTA Hosting (pair with /data/ota:ro mount above) ---
      # INGEST_OTA_DIR: /data/ota
      # INGEST_OTA_DOWNLOADS: "3"
      # INGEST_OTA_SETTLE_S: "60"
      # --- Optional Extension 2: Downstream Order Relay (place creds in state/ first; see 3.2) ---
      # INGEST_OPS_URL: "https://192.0.2.10:8443"
      # INGEST_OPS_TOKEN_FILE: /data/state/ops_edge.token
      # INGEST_OPS_CA: /data/state/ops_ca.crt
      # INGEST_OPS_TIMEOUT_S: "5"
    restart: unless-stopped
```

#### Environment Variable Reference

> Byte-size variables accept plain integer bytes or `KiB` / `MiB` / `GiB` / `TiB` suffixes.

| Variable | Default | Description & Notes |
|---|---|---|
| `INGEST_DATASETS` | `/data/datasets` | Container path for landed read-only datasets (`uid 1000` RW) |
| `INGEST_STATE` | `/data/state` | Container path for `ingest.db` and `pki/`; **must never be inside `INGEST_DATASETS`** |
| `INGEST_LAYOUT_LOCKED` | `1` | `1` prevents renaming/moving landed datasets and files; set `0` only for isolated staging roots |
| `INGEST_BACKUP_DIR` | *(empty / off)* | Container path for automatic state backups; **must never be inside `INGEST_DATASETS`** |
| `INGEST_BACKUP_KEEP` | `14` | Number of rolling state backups retained (one taken on startup + periodic) |
| `INGEST_BACKUP_EVERY_S` | `86400` | Automatic backup interval in seconds (default 24 hours) |
| `INGEST_BIND` | `0.0.0.0` | Bind address inside container |
| `INGEST_PORT` | `8444` | HTTPS port inside container |
| `INGEST_SAN` | *(required)* | Leaf certificate Subject Alternative Names (IP/hostname, comma-separated); run `renew-leaf` + restart after changes |
| `INGEST_NAME` | `RevoHuman 接收服务` | Server display name returned by `GET /whoami` |
| `INGEST_DEVICE_TYPE_PREFIX` | `revohuman` | Leading prefix in dataset directory names (`<prefix>_<profile>_…`) |
| `INGEST_UTC_OFFSET` | `+08:00` | Timezone offset (`±HH:MM`) used for `<MMDD>` directory dating |
| `INGEST_MAX_EPISODE_BYTES` | `64GiB` | Maximum declared total bytes per episode |
| `INGEST_MIN_FREE_BYTES` | `2TiB` | Minimum free space floor; below this returns `507 insufficient_storage` |
| `INGEST_MAX_PUT_BYTES` | `64MiB` | Maximum single `PUT` chunk size |
| `INGEST_MAX_FILES` | `5000` | Maximum number of files per episode manifest |
| `INGEST_PER_DEVICE` | `2` | Maximum concurrent `PUT` requests per board |
| `INGEST_GLOBAL` | `8` | Maximum concurrent `PUT` requests server-wide |
| `INGEST_COMMIT_WAIT_S` | `30` | Seconds `POST /commit` waits synchronously before returning `202 verifying` |
| `INGEST_IO_TIMEOUT_S` | `120` | Per-connection socket I/O timeout in seconds |
| `INGEST_VERIFY_JOBS` | `2` | Background worker threads for SHA-256 verification |
| `INGEST_MAX_CONNECTIONS` | `64` | Maximum concurrent TCP/TLS connections |
| `INGEST_LOG_LEVEL` | `INFO` | Log verbosity (`DEBUG` / `INFO` / `WARNING` / `ERROR`) |
| `INGEST_OTA_DIR` | *(empty / off)* | Read-only directory containing `.hdxota` packages for LAN OTA |
| `INGEST_OTA_DOWNLOADS` | `3` | Maximum simultaneous OTA package downloads |
| `INGEST_OTA_SETTLE_S` | `60` | Minimum mtime age (seconds) before a newly copied `.hdxota` is served |
| `INGEST_OPS_URL` | *(empty / off)* | Downstream collection-order platform base URL (`https://` only) |
| `INGEST_OPS_TOKEN_FILE` | `<INGEST_STATE>/ops_edge.token` | Downstream API token file (`0600`, `1000:1000`); **must never be inside `INGEST_DATASETS`** |
| `INGEST_OPS_CA` | `<INGEST_STATE>/ops_ca.crt` | Downstream platform Root CA certificate (`0644`) |
| `INGEST_OPS_TIMEOUT_S` | `5` | Downstream API request timeout in seconds |

---

### 2.5 Export Root CA, Issue Tokens, Smoke-Test & Hand Off to Boards

#### 1. Export `ca.pem` and Record the SHA-256 Fingerprint

```bash
docker exec revohuman-ingest python3 -m ingest ca > ./ca.pem
```

This writes the public Root CA to `./ca.pem` and prints its **SHA-256 fingerprint** to stderr. Share both `ca.pem` and the fingerprint with site staff so they can verify the certificate after importing it on each board.

#### 2. Issue a Dedicated Token for Each Board

Collect each board's **Device ID** (e.g. `RevoHuman-DEMO0001`) from *More Settings → Data upload → Receiving service* (see [Receiving Service Setup](receiving-service_en.md) Section 2.1), then run:

```bash
# Auto-assign the next unused workstation name (Revohuman_1, Revohuman_2, ...)
docker exec revohuman-ingest python3 -m ingest issue RevoHuman-DEMO0001

# Or assign an explicit workstation name on first registration
docker exec revohuman-ingest python3 -m ingest issue RevoHuman-DEMO0001 --name Revohuman_1

# View all registered boards (--json exports the clean device_name <-> device_id map)
docker exec revohuman-ingest python3 -m ingest list
docker exec revohuman-ingest python3 -m ingest list --json
```

> **Token handling**: The plaintext `rvh_…` token is printed **only once**. Deliver it to the corresponding board operator over a private channel and never post it in public chats or docs. If lost or leaked, simply run `issue <DeviceID>` again to issue a replacement and immediately revoke the old token.

#### 3. Smoke-Test with `curl` (No Dummy Recording Needed)

From any workstation on the LAN, run:

```bash
curl --cacert ./ca.pem \
     -H "Authorization: Bearer rvh_replace_with_issued_token" \
     https://192.0.2.10:8444/api/ingest/v1/whoami
```

An `HTTP 200` JSON response with `"space_ok": true` confirms **network reachability, firewall rules, TLS certificate trust, token authentication, and disk space**:

```json
{
  "device_id": "RevoHuman-DEMO0001",
  "server_time": "2026-12-24T02:30:00.123Z",
  "server_time_ms": 1798079400123,
  "space_ok": true,
  "server_version": "1.0.14",
  "name": "Site-NAS-Ingest"
}
```

#### 4. Handoff Package & Board-Side Confirmation

Provide the following three items to the site administrator, who completes configuration on each board using [Receiving Service Setup](receiving-service_en.md):

| Handoff Item | Example Value | Confidentiality |
|---|---|---|
| **Service URL** | `https://192.0.2.10:8444` (must match `INGEST_SAN` exactly) | Internal |
| **Root CA & Fingerprint** | `ca.pem` file + SHA-256 fingerprint from `ingest ca` | Internal (public cert only) |
| **Per-Board Token** | `RevoHuman-DEMO0001 → rvh_…` (strictly matched to Device ID) | **Private — never share across boards** |

Once saved and verified on the board, the **Receiving service** card under **More Settings → Data upload** displays a blue **Connected** badge along with the site name, CA SHA-256 fingerprint, and board clock skew:

![Receiving service card on the board after successful connection](images/en/20_ingest_card.png)

> **Do not record dummy data to test uploads**: once `curl /whoami` and the board's *Test* pass, end-to-end ingestion is verified. Anything uploaded enters production datasets immediately.

---

## Part 3: Optional Extensions, Daily Operations, Backup, Upgrades & Troubleshooting

### 3.1 Enabling LAN System OTA Hosting (Optional)

In air-gapped sites — or whenever you want centralized control over board software versions — enable the built-in LAN OTA shelf so boards download signed system updates (`.hdxota`) directly from the receiving service.

1. **Mount the read-only OTA folder and set env vars**:
   - Uncomment `/srv/revohuman/ota:/data/ota:ro` (or `/volume1/revohuman/ota:/data/ota:ro` on Synology), `INGEST_OTA_DIR: /data/ota`, and `INGEST_OTA_DOWNLOADS: "3"` in `compose.yaml`, then run `docker compose up -d`.
   - **Synology permission note**: Ensure `Everyone` has **Read** permission (applied to subfolders and files) on `ota/` so `uid 1000` can read `.hdxota` packages copied in via SMB.
2. **Publishing & retracting**:
   - **Publish**: copy the after-sales system package (`humandex-<ver>.hdxota`, keeping its original filename) into the host `ota/` folder. After the **60-second settle window** (`INGEST_OTA_SETTLE_S`, preventing partially copied files from being served), it becomes visible to all connected boards.
   - **Retract**: delete the `.hdxota` file from `ota/`.
   - **Signature trust**: each board verifies the package's cryptographic signature using its factory public key. The server only reads `manifest.json` (`backend` system line), serves the highest version, and never pushes a downgrade to newer boards.
3. **Inspect visible packages**:

```bash
docker exec revohuman-ingest python3 -m ingest ota
```

Boards check automatically once per hour, or immediately via **Device Diagnostics → Software & peripheral updates → System Upgrade → Check for updates**.

---

### 3.2 Enabling Downstream Collection-Order Relay (Optional)

When integrating with a downstream data platform that implements the RevoHuman collection-order API, the receiving service acts as a trusted proxy for `GET /tasks` and `POST /tasks/{code}/target` — **boards talk exclusively to the receiving service and never need direct access to the downstream platform**.

1. **Install upstream credentials into `state/`** (copy locally as `root`; never transfer the token over SMB and **never copy the upstream CA's private key**):

```bash
S=/opt/revohuman-ingest/state   # Synology example: /volume1/docker/revohuman-ingest/state
install -o 1000 -g 1000 -m 0600 /path/to/data-platform/ops_edge.token "$S/ops_edge.token"
install -o 1000 -g 1000 -m 0644 /path/to/data-platform/ops_ca.crt     "$S/ops_ca.crt"
ls -l "$S/ops_edge.token" "$S/ops_ca.crt"
```

   - If the downstream platform rotates `ops_edge.token`, simply replace the file — **no container restart is needed** (the token file is read on each call).
2. **Align workstation names**: ensure every `Revohuman_N` listed by `ingest list --json` is registered under the exact same name in your downstream platform's device table.
3. **Set `INGEST_OPS_URL` and restart**:
   - Uncomment `INGEST_OPS_URL: "https://<upstream-host>:<port>"` (`https://` only) in `compose.yaml` and run `docker compose up -d`.
   - **Same-host firewall note**: if the downstream platform runs on the same host/NAS, allow the Docker bridge subnet (e.g. `172.16.0.0/12`) to reach the downstream HTTPS port in the host firewall, otherwise requests time out.
4. **Verify via CLI**:

```bash
docker exec revohuman-ingest python3 -m ingest tasks Revohuman_1
docker exec revohuman-ingest python3 -m ingest tasks Revohuman_1 --json
```

   - Live responses are tagged as real-time and cached per board under `state/orders/<DeviceID>.json`. If the downstream platform becomes temporarily unreachable, `GET /tasks` serves the last cached orders with `stale: true` so collection continues uninterrupted; target-count edits (`POST /tasks/{code}/target`) always require a live upstream response.

---

### 3.3 CLI Operations Reference

All administrative commands run inside the container with the prefix:

```bash
docker exec revohuman-ingest python3 -m ingest <subcommand>
```

| Category | Subcommand | Purpose |
|---|---|---|
| **Devices & PKI** | `ca [--out file]` | Export Root CA (`ca.pem`) and print its SHA-256 fingerprint |
| **Devices & PKI** | `issue <DeviceID> [--name Revohuman_N] [-q]` | Issue a token (revoking any previous token; auto-assigns `Revohuman_N` for new boards; `-q` prints token only) |
| **Devices & PKI** | `name <DeviceID> <Revohuman_N>` | Register a device name without issuing a token (immutable once data is ingested; never reused) |
| **Devices & PKI** | `revoke <DeviceID>` | Immediately revoke the board's active token (`401` on next request) |
| **Devices & PKI** | `list [--json]` | List boards, workstation names, token prefix hints, last-seen time & IP (`--json` outputs clean name map) |
| **Devices & PKI** | `renew-leaf` | Re-sign the 5-year leaf cert under the existing Root CA (after editing `INGEST_SAN`, then restart; no board re-import) |
| **Inspection** | `datasets` | Summarize all datasets, allocated slot counts, and completed episode counts |
| **Inspection** | `episodes [--state <state>] [--device <ID>]` | Filter episodes by state (`conflict`, `receiving`, `done`, etc.) or device |
| **Inspection** | `events [--episode <id>] [--device <ID>]` | Inspect audit log of creations, resumes, commits, conflicts, rejections, OTA downloads, and order calls |
| **Inspection** | `clock-report [--all]` | List completed episodes whose dataset date was `uncorrected` (use `--all` to show every episode) |
| **Data Maintenance** | `discard <episode_id> [--final]` | Move a partial/conflicting folder into `.discarded/`; add `--final` to also move a landed slot (slot index not recycled) |
| **Data Maintenance** | `refresh-stats [--dataset <name>]` | Recompute `duration.json` and `.sources.json` (automatically kept up to date during normal ingest) |
| **Data Maintenance** | `archive-root <label>` | Archive current root records before migrating to a fresh datasets root (new root starts at slot 0) |
| **Data Maintenance** | `adopt <episode_id>` | Re-ingest an archived slot moved to `<new-root>/.adopt_<id>/` atomically under current naming rules |
| **Data Maintenance** | `relabel [--dry-run]` | Backfill receipt `clock` info / evaluate current naming rules (under layout lock, moves are reported only) |
| **Data Maintenance** | `relayout [--dry-run]` | Migrate legacy layouts or rename legacy `.mcap` files (under layout lock, only `--dry-run` is permitted) |
| **Backup & Add-ons** | `backup` | Trigger an immediate online state snapshot into `INGEST_BACKUP_DIR` |
| **Backup & Add-ons** | `ota` | Inspect visible LAN OTA packages (latest first) and reasons for any ignored files |
| **Backup & Add-ons** | `tasks <DeviceID or Name> [--json]` | Inspect the live (or cached fallback) order payload returned by `GET /tasks` for a specific board |

---

### 3.4 Automatic Backups & Disaster Recovery

#### Built-In Automated Snapshots

When `INGEST_BACKUP_DIR` is configured, the server creates **one snapshot on startup and one every 24 hours**, retaining the latest `14` snapshots (`INGEST_BACKUP_KEEP`). Each folder `<backup_dir>/ingest-<UTC>/` (`0700` dir, `0600` files, owned by `1000:1000`) captures:

- `ingest.db`: consistent online SQLite snapshot (devices, token hashes, episodes, audit events);
- `pki/`: Root CA keypair (`ca.pem`, `ca.key`) and server leaf certificate;
- `devices.json`: full `device_name ↔ device_id` registry.

> **Protect `pki/ca.key` above all**: losing both `state/pki/ca.key` and all backups forces generating a brand-new Root CA, which requires **re-importing `ca.pem` on every board in the field**.
> **Off-volume backup**: snapshots stored on the same disk/volume protect against accidental deletion, DB corruption, or bad upgrades, but not total volume loss. Periodically replicate `backup/` to a separate host/device (e.g. Synology **Hyper Backup** or encrypted `rsync`) with equally strict permissions.

#### Restoring State from Backup

```bash
# 1. Stop the container
cd /opt/revohuman-ingest && docker compose stop

# 2. Restore ingest.db and pki/ from the desired snapshot
BACKUP=/srv/revohuman/backup/ingest-20261224T020000Z
cp -a "$BACKUP/ingest.db" ./state/ingest.db
rm -rf ./state/pki && cp -a "$BACKUP/pki" ./state/pki

# 3. Enforce ownership and strict permissions
chown -R 1000:1000 ./state
chmod 0750 ./state
chmod 0600 ./state/ingest.db ./state/pki/ca.key

# 4. Restart and check logs
docker compose up -d
docker logs revohuman-ingest
```

---

### 3.5 Smooth Upgrades, Certificate Rotation & Rollback

#### Routine Upgrades (Zero Board-Side Changes)

`state/` (certificates, tokens, database) and `datasets/` remain untouched across upgrades — **boards require no reconfiguration**:

```bash
# 1. Verify and load the new offline image
sha256sum -c SHA256SUMS-<new-ver>
docker load -i images-<new-ver>.tar

# 2. Extract the new compose.yaml to a temp folder and compare
mkdir -p /tmp/ingest-new
tar -xp --numeric-owner -f project-<new-ver>.tar -C /tmp/ingest-new compose.yaml
diff -u /opt/revohuman-ingest/compose.yaml /tmp/ingest-new/compose.yaml
```

Merge any new options (or update the `image:` tag) into your existing `compose.yaml` while preserving site settings, then recreate the container:

```bash
cd /opt/revohuman-ingest
docker compose up -d
docker logs revohuman-ingest
```

(On Synology Container Manager: edit `compose.yaml`, then click **Project → Stop → Build / Start**.)

#### Changing the Server IP or Hostname (`INGEST_SAN`)

1. Update `INGEST_SAN` in `compose.yaml` (e.g. `"192.0.2.10,192.0.2.20"`) and run `docker compose up -d`;
2. Re-sign the leaf certificate under the existing Root CA and restart:

```bash
docker exec revohuman-ingest python3 -m ingest renew-leaf
docker restart revohuman-ingest
```

3. Update only the **Address** field on each board via **Receiving service → Edit** — **no `ca.pem` re-import is needed**.

#### Emergency Rollback

Keep the previous Docker image loaded on the host for a grace period rather than immediately running `docker rmi`. To roll back, point `image:` back to the previous tag and run `docker compose up -d`. Run `ingest backup` before major upgrades so you always have a clean pre-upgrade state snapshot.

---

### 3.6 Troubleshooting Reference

| Symptom / Error | Likely Cause | Resolution |
|---|---|---|
| Container fails to start or crash-loops | `INGEST_SAN` missing; `state/`, `datasets/`, or `backup/` not owned by `1000:1000`; Synology ACL not stripped; or `state/`/`backup/` placed inside `datasets/` | Inspect `docker logs revohuman-ingest`; verify directory isolation, `chown 1000:1000`, and `synoacltool -del` (Sections 2.2 / 2.3) |
| Board reports *Can't reach / Timed out* | Firewall blocking `TCP 8444`; board only using its own hotspot; or VLAN/subnet routing issue | Test first from a LAN PC using `curl --cacert ca.pem .../whoami`, then check board Ethernet / USB Wi-Fi per [Receiving Service Setup](receiving-service_en.md) |
| Board reports *Server certificate not issued by this CA* | Wrong `ca.pem` imported, or board URL uses an IP/host absent from `INGEST_SAN` | Compare fingerprints via `ingest ca`; if IP/host changed, update `INGEST_SAN`, run `renew-leaf`, and restart |
| Board reports *Certificate not yet valid or expired* | Board clock lags server time by more than 7 days (beyond backdated leaf margin) | Connect the board to a network with NTP access and perform **Restart the whole device** once |
| Board receives `401 token_invalid` / `token_revoked` | Typo in token, or token was reissued/revoked on the server | Run `ingest list` to check the token prefix; reissue if needed and update on the board via *Edit* |
| Upload fails with `507 insufficient_storage` | Free disk space fell below `INGEST_MIN_FREE_BYTES` (default `2TiB`) | Free/expand storage, or lower `INGEST_MIN_FREE_BYTES` in `compose.yaml` and recreate the container |
| Episode stuck in `conflict` | Existing landed slot or record conflicts with the newly submitted manifest | Run `ingest episodes --state conflict` to inspect `reason`; once verified, run `ingest discard <id>` (add `--final` if needed) so the board can re-upload |
| Dataset folder shows `RevoHuman-XXXXXXXX` instead of `Revohuman_N` | Workstation name was not assigned before ingestion | Run `ingest name <DeviceID> Revohuman_N`; subsequent datasets will use the proper name |
| Board hardware / motherboard replaced | Device ID is derived from Ethernet MAC, so replacement hardware counts as a new device | Issue a new token via `ingest issue <NewDeviceID>` and share updated `ingest list --json` with downstream operators |
| Cannot rename already-landed dataset / slot / file | Default **layout lock (`INGEST_LAYOUT_LOCKED=1`)** protects downstream incremental sync | Expected protection; to replace a bad landed episode, move it aside with `ingest discard <id> --final` and notify downstream operators if already synced |
| Dataset `<MMDD>` does not match recording date | Board had no clock sync during that boot (offline and web UI never opened) | Inspect `clock` inside `receipt.json` and audit via `ingest clock-report`; ensure boards boot online to sync time |
| LAN OTA package copied in but board sees no update | Within the 60-second settle window; container lacks read permission on `ota/`; or wrong filename/product line | Wait 60 s and run `ingest ota` to see recognized packages and skip reasons; verify read permissions on Synology `ota/` |
| Board fails to pull orders or shows *Cached* | Invalid/missing `ops_edge.token` or `ops_ca.crt` (`502 ops_auth`/`ops_config`); board missing from downstream device table (`502 ops_error`); or host firewall blocking Docker bridge (`stale` / timeout) | Run `ingest tasks <DeviceName>` to diagnose live status and check `ingest events --device <DeviceID>` |
