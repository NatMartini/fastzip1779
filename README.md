# FastZip

Private, asynchronous image and video compression built as a stateful cloud-native application with a React frontend, Caddy reverse proxy, FastAPI API, PostgreSQL-backed job queue, private S3-compatible object storage, and independently scalable compression workers.

**Course:** ECE1779 — Introduction to Cloud Computing (Fall 2026)  
**Live Deployment:** [https://fastzip1779.site](https://fastzip1779.site)  
**Repository:** [https://github.com/NatMartini/fastzip1779](https://github.com/NatMartini/fastzip1779)

[Demo video (MP4, 4 min 16 s)](docs/demo/Fastzip-demo-under-25MB.mp4) · [Chapters](#video-demo)

---

## Team Information

| Team Member | Student Number | Email |
| --- | --- | --- |
| Kevin Li | 1008809498 | dongye.li@mail.utoronto.ca |
| Xi Chen | 1012863634 | xialex.chen@mail.utoronto.ca |
| Yuxin Duan | 1008873131 | yuxin.duan@mail.utoronto.ca |
| Ouyi Yang | 1012421407 | ouyi.yang@mail.utoronto.ca |

---

## Motivation

Photos and short screen recordings used for coursework, demos, and sharing often exceed attachment limits (e.g., Gmail's 25 MB limit). Students on lightweight laptops or mobile devices face three drawbacks: desktop encoders require installation and local CPU resources; public online compressors may have opaque retention policies; and browser encoders are constrained by device performance.

**FastZip** offloads compression to replicated cloud workers. Uploads belong to authenticated accounts, downloads use short-lived private presigned links, and media expires after 24 hours while PostgreSQL retains job history.

---

## Objectives

Our primary objectives for FastZip are to design, deploy, and validate a stateful cloud-native system that satisfies all ECE1779 core requirements and three advanced features:

1. **Responsive asynchronous web application:** Provide a React/TypeScript frontend and Python FastAPI backend supporting user registration/login, upload validation, preset selection, job polling, private downloads, and an administrator operations portal.
2. **Durable state management:** Persist accounts, hashed sessions, jobs, rate limits, worker heartbeats, structured error events, and backup metadata in **PostgreSQL 17** backed by a **DigitalOcean Volume** so state survives container restarts and redeployments.
3. **Fault-tolerant distributed workers:** Process JPEG/PNG and MP4 jobs asynchronously using replicated containerized workers coordinated via PostgreSQL `FOR UPDATE SKIP LOCKED`, renewable leases, bounded retries, and attempt-ID fencing.
4. **Cloud orchestration and observability:** Deploy across two **DigitalOcean Droplets** using **Docker Swarm** with replication, VIP load balancing, health checks, rolling updates/rollbacks, DigitalOcean Monitoring metrics, and resource/Volume alerts.
5. **Three integrated advanced features:** Implement **Security Enhancements**, an end-to-end **CI/CD Pipeline**, and **Encrypted Off-Node Backup & Recovery**.

**Scope boundaries:** The MVP supports JPEG/static PNG images (≤ 20 MiB, ≤ 25 MP) and MP4 videos (≤ 100 MiB, ≤ 120 s, ≤ 1920×1080 or 1080×1920), one file per job, up to three concurrent active jobs per account, and three quality presets (`Smaller file`, `Balanced`, `Higher quality`). Animated PNG, batch uploads, editing, streaming, GPU encoding, email verification, and password reset are intentionally out of scope.

---

## Technical Stack

| Layer | Technology | Role and Design Rationale |
| --- | --- | --- |
| **Frontend** | React 19, TypeScript, Vite | Single-page upload workspace, job history, and admin dashboard served statically by Caddy. |
| **Ingress & TLS** | Caddy 2 | Terminates automatic Let's Encrypt HTTPS (`fastzip1779.site`), serves built assets, sets strict security headers, and reverse-proxies `/api/*` on one origin so session cookies remain first-party. |
| **Backend & Workers** | Python 3.12, FastAPI, SQLAlchemy 2, Alembic, Pillow, FFmpeg/FFprobe | Synchronous HTTP API (`uvicorn`), Pillow WebP encoding, and isolated shell-less FFmpeg H.264/AAC encoding. |
| **Database & Persistence** | PostgreSQL 17, DigitalOcean Block Storage Volume | Single-replica Swarm service pinned via node label (`fastzip.db=true`) to the manager Droplet with an attached DigitalOcean Volume mounted at `/mnt/fastzip_postgres` (`/mnt/fastzip_postgres/postgres`, ext4 `/dev/sda`). We intentionally avoid managed PostgreSQL so persistent storage is directly implemented and verified. |
| **Object Storage** | DigitalOcean Spaces (prod), MinIO built from pinned source (local) | Private S3-compatible buckets decouple media bytes from compute nodes; workers on any node read/write without a shared filesystem. |
| **Orchestration** | Docker, Docker Compose (local), Docker Swarm (cloud) | Two DigitalOcean Droplets (`fastzip-manager` and `fastzip-worker`) in one private VPC. Chosen over Kubernetes for lower operational overhead while delivering service replication, VIP load balancing, health checks, secrets, and rolling updates/rollbacks. |
| **Monitoring & Alerts** | DigitalOcean `do-agent` & Insights Alerts, Monitoring API, `configure_alerts.py`, `volume-watch.timer` | `do-agent` runs on both Droplets with Insights alert rules for CPU (≥80%), memory (≥85%), and root disk (≥80%) over 5-minute windows; `scripts/configure_alerts.py` provides an API-based alternative, and `deploy/volume-watch.timer` covers the attached Volume. Live metrics, worker heartbeats, and structured error events render in the Admin Portal. |
| **CI/CD** | GitHub Actions, GitHub Container Registry (GHCR) | Runs lint/format, PostgreSQL 17 tests, frontend build, full Compose/MinIO smoke + recovery drills, builds multi-platform (`amd64`/`arm64`) SHA-tagged images, and gates SSH Swarm deployment. |
| **Backup & Encryption** | `pg_dump`, `age`, private backup bucket | Hourly encrypted database snapshots using public-key-only `age` encryption; private decryption keys never touch production servers. |

### System Architecture

![FastZip System Architecture](proposal/architecture.png)

```text
Browser → Caddy (HTTPS + React) → FastAPI replicas (x2) → PostgreSQL 17 (DO Volume)
                                       ↓                        ↑
                                 private Spaces / MinIO ← Workers (replicated)
                                       ↑                        ↓
                                    Cleanup              leases / heartbeats

PostgreSQL → pg_dump → age public-key encryption → separate private backup bucket
```

**Key architectural tradeoffs:**

- **PostgreSQL queue vs. Redis/RabbitMQ:** Using PostgreSQL `FOR UPDATE SKIP LOCKED` with 60-second leases (renewed every 10 seconds), up to three total attempts per job, and attempt-specific output keys avoids operating an extra broker while guaranteeing **at-least-once** processing with a **single accepted publication** (stale workers cannot overwrite newer attempts).
- **Single-manager Swarm vs. two managers:** A two-manager Raft cluster cannot tolerate losing either manager anyway. Pinning PostgreSQL and the Swarm manager to Droplet A accepts manager-loss downtime and mitigates data loss via off-node encrypted backups and fresh-database restore.
- **VPC overlay networking:** Swarm overlay traffic uses an **unencrypted** overlay restricted to the private DigitalOcean VPC between the two nodes, after IPsec ESP overlay encryption (`encrypted: "true"`) caused cross-node connectivity issues under DigitalOcean Cloud Firewall rules (which only cover ICMP, TCP, and UDP). External client traffic remains protected by Caddy HTTPS, and Spaces/backup transfers use TLS plus `age` encryption.

---

## Features

### Core Cloud-Native Capabilities

- **Containerization & Local Compose (`compose.yaml`):** Separate Docker build targets for `api`, `worker`, `backup`, and `frontend`, plus PostgreSQL 17 and pinned-source MinIO (`deploy/minio.Dockerfile`), allowing full local execution without cloud credentials.
- **Stateful Persistence:** Accounts, sessions, jobs, rate limits, heartbeats, error logs, and backup runs live in PostgreSQL 17 on a named Docker volume locally and a mounted DigitalOcean Volume in production (`scripts/deploy.sh` verifies via `findmnt` that the path is not on `/`).
- **Docker Swarm Orchestration (`deploy/stack.yaml`):** Runs two `api` replicas spread across both Droplets (`max_replicas_per_node: 1`) behind Swarm VIP load balancing (database-backed sessions require no sticky sessions), replicated `worker` containers (`WORKER_REPLICAS`, scalable via `docker service scale fastzip_worker=N`), health checks, resource reservations/limits, and `failure_action: rollback`.
- **Monitoring & Observability:** The Admin Portal (`/api/admin/overview`, `/api/admin/metrics`, `/api/admin/errors`) displays queue depth, 24-hour throughput and failure rate, live worker heartbeats, latest backup status, Droplet CPU/memory/filesystem metrics from the DigitalOcean API, and filterable structured error events. `scripts/configure_alerts.py` configures DigitalOcean 5-minute alert policies, and `deploy/volume-watch.timer` alerts on the attached database Volume.

### Supported Media Workflow

After signing in, choose a file and a preset, then submit it for compression. The API returns `202 Accepted` and the client polls the job status (`QUEUED`, `PROCESSING`, `SUCCEEDED`, `FAILED`, `EXPIRED`). Completed jobs show the size savings and processing time. When compression saves no space, FastZip serves the original. Media expires 24 hours after upload. The `cleanup` service deletes expired objects every 30 seconds and sweeps orphaned objects after two hours while preserving job metadata.

File history and original downloads use the same filename. FastZip removes directory prefixes and control characters, keeps the first 160 characters, and uses `upload` if the resulting name is empty.

| Input | Limits (Binary MiB) | Output |
| --- | --- | --- |
| JPEG / static PNG | 20 MiB, 25 million pixels | WebP (alpha preserved, EXIF stripped) |
| MP4 | 100 MiB, 120 seconds, ≤ 1920×1080 or 1080×1920 | H.264 MP4 with AAC audio when the input has an audio track |

| Preset | WebP Quality | H.264 CRF |
| --- | ---: | ---: |
| Smaller file | 55 | 32 |
| Balanced | 75 | 26 |
| Higher quality | 88 | 21 |

Presets govern encoding quality rather than guaranteeing a target file size. Video encoding runs in an isolated subprocess with a single FFmpeg thread, a 300-second timeout, and container CPU/memory bounds.

### Advanced Feature 1: Security Enhancements

- **Transport & headers:** Automatic Caddy HTTPS with Let's Encrypt, HSTS, strict CSP, `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, and `Referrer-Policy: no-referrer`.
- **Authentication, sessions & CSRF:** Argon2id password hashing (12–128 characters); random session tokens stored as keyed HMAC-SHA256 hashes in PostgreSQL (7-day expiry, revoked on logout) in `HttpOnly`, `SameSite=Lax`, `Secure` (production) cookies; double-submit signed CSRF tokens plus `Origin` / `Sec-Fetch-Site` validation on all state-changing routes; distributed PostgreSQL rate limiting across API replicas.
- **Authorization & media privacy:** Every job endpoint enforces user ownership; downloads issue short-lived presigned S3 URLs (≤ 5 minutes, shortened near 24-hour expiry). Admin accounts can only be provisioned via the server-side CLI (`fastzip create-admin`), and admins can inspect job metadata and telemetry without ever accessing user media.
- **Hardened execution & secrets:** Uploads are validated by file signatures, Pillow decoding, and FFprobe metadata (never trusting extensions or MIME headers); FFmpeg runs without a shell and with a restricted protocol whitelist; application containers run as non-root UID `10001` with read-only root filesystems and bounded `/tmp` tmpfs mounts; production credentials are mounted exclusively via Docker Swarm secrets (`*_FILE`) with separate bucket-scoped Spaces keys.

### Advanced Feature 2: CI/CD Pipeline

- **Continuous Integration (`.github/workflows/ci.yml`):** Pull requests and `develop` pushes run Checks directly; `main` pushes and manual releases call Checks once. Checks cover Ruff, PostgreSQL 17 pytest, `requirements.lock` synchronization, frontend Prettier/TypeScript/Vite, real MinIO Compose smoke, signed-link expiry, encrypted backup/restore, and production stack validation.
- **Continuous Delivery & Rollback (`.github/workflows/release.yml`, `scripts/deploy.sh`):** After Checks passes, `publish.yml` pushes SHA-tagged `api`, `worker`, `backup`, and `frontend` images for `amd64`/`arm64` to GHCR. With `DEPLOY_ENABLED=true`, the serialized release workflow transfers deployment files over SSH with strict host-key verification, applies Alembic migrations, deploys Swarm, waits for convergence, and runs HTTPS smoke tests. Swarm rolls back unhealthy updates; a failed smoke test restores `/opt/fastzip/current-tag` with writable `/tmp` mounts and verifies upload, compression and download. The rejected release still reports failure. [Measured rollback results](#fault-recovery-in-an-isolated-swarm)

### Advanced Feature 3: Backup and Recovery

- **Encrypted automated backups (`backend/fastzip/backup.py`):** A single-replica backup service runs hourly using a PostgreSQL advisory lock, executes `pg_dump --format=custom`, encrypts the dump with an `age` public recipient key, deletes the temporary plaintext dump, uploads to a separate private Spaces bucket, and prunes to the latest 24 hourly and 7 daily snapshots. Each run records status, size, and duration in `backup_runs` (surfaced on the Admin Portal) and logs failures to `error_events`.
- **Fresh-database restore & media reconciliation (`fastzip restore`):** On a trusted recovery host holding the offline `age` private key, the CLI refuses non-empty target databases, decrypts and restores into a fresh PostgreSQL database (`--no-owner --no-acl --exit-on-error`), applies newer additive Alembic migrations, and reconciles restored job rows against live media objects—marking any job whose objects have expired or been deleted as `EXPIRED`.
- **Measured disaster recovery.** After powering off a local VM, the original HTTPS address accepted a new upload in **107.439 s** from a private MinIO backup and **40.929 s** from a downloaded copy on a second fresh VM. The first trial recovered four of seven jobs. The latest recovered job committed **33.606 s** before the fault. A signed download confirmed the new worker could finish a job in both trials. [Timings and media checks](docs/recovery.md#timed-recovery-on-fresh-vms)

---

## User Guide

1. **Create an account or sign in.** Open the live site or `http://localhost:8080` locally. To register, select **Create account**, enter an email address and a 12–128 character password, then select **Create your account**. Returning users can select **Sign in**. [Live site](https://fastzip1779.site)
2. **Upload and choose a preset.** Drop or browse for a JPEG or static PNG up to 20 MiB, or an MP4 up to 100 MiB. Select **Smaller file**, **Balanced**, or **Higher quality**, then click **Compress file**.
3. **Track the job and download.** Open **File history** to follow the job as the list refreshes. Completed jobs show file sizes, savings, and processing time. Choose **Download** for the compressed WebP or MP4, or **Original** for the uploaded file. If compression saves no space, the button reads **Download original**. Downloads are available for 24 hours after upload.
4. **Open the administrator dashboard (operators only).** Create an admin with `docker compose exec api fastzip create-admin admin@example.com` locally, or `docker exec -it <api-container> fastzip create-admin admin@example.com` on Swarm. Pressing Ctrl+C or ending input at either password prompt cancels creation. Sign in with the admin account and open **Administration**.

   Job overview and error logs refresh every 10 seconds; Droplet metrics every 60 seconds. Logs are filterable and paginated (50 events per page).

---

## Development Guide

### Repository Layout

- `backend/fastzip/` — FastAPI entry point (`api.py`), account, job and admin routers (`routes/`), worker (`worker.py`), media validation/encoding (`media.py`), security (`security.py`), storage (`storage.py`), cleanup/reconcile (`cleanup.py`), encrypted backup (`backup.py`), DO monitoring (`monitoring.py`), CLI (`cli.py`).
- `frontend/` — React/TypeScript Vite application and production Caddy image (`frontend/Dockerfile`).
- `migrations/` — Frozen Alembic database schema migrations (`alembic.ini`, `migrations/versions/0001_initial.py`).
- `deploy/` — Production Swarm configs (`bootstrap.yaml`, `stack.yaml`, `tmpfs.yaml`, `Caddyfile`, `production.env.example`, `cloud.psd1.example`), pinned-source `minio.Dockerfile`, and `volume-watch` systemd units.
- `scripts/` — Deployment (`deploy.sh`, `deploy-cloud.ps1`, `wait_stack.py`), smoke/expiry/recovery verification (`smoke.py`, `check_link_expiry.py`, `recovery_smoke.py`), alerting (`configure_alerts.py`, `volume_watch.py`), and load benchmark (`benchmark.py`).
- `tests/` — PostgreSQL-backed integration and unit tests (`test_api.py`, `test_queue.py`, `test_media.py`, `test_backup.py`).
- `docs/` — Runbooks and evidence ([deployment](docs/deployment.md), [recovery](docs/recovery.md), [experiments](docs/experiments.md), [validation](docs/validation.md)).

### Quick Local Run (Docker Compose)

Install Docker Engine / Docker Desktop with Docker Compose v2. **No cloud account or cloud credentials are required for local development** (all sample local credentials live in `.env.example`; production secrets are stored exclusively as Docker Swarm secrets on the cloud manager and are never committed to Git).

> **Note:** The first build compiles MinIO from a pinned official upstream source revision (`deploy/minio.Dockerfile`) because its legacy Docker Hub image is no longer published; allow several minutes on the first build.

- **Windows one-click start:** Double-click `start.bat` (or run `.\start.bat --no-browser`). It initializes `.env`, builds and starts the stack, waits for readiness, and opens the app.
- **Manual start (macOS / Linux / Windows):**

```sh
cp .env.example .env       # PowerShell: Copy-Item .env.example .env
docker compose up --build -d
```

Open **http://localhost:8080** (if port `8080` is busy, set `FASTZIP_PORT=8088` in `.env` and open `http://localhost:8088`). The local MinIO console runs on `http://localhost:9001` with the credentials in `.env`; PostgreSQL is intentionally not exposed to the host.

To enable hourly backups locally, set `BACKUP_AGE_RECIPIENT` in `.env` to your `age` public key, then start the optional backup service with `docker compose --profile backup up --build -d backup`. [Local backup setup](docs/recovery.md#enable-locally)

```sh
# Provision a local admin account
docker compose exec api fastzip create-admin admin@example.com
# Scale compression workers independently
docker compose up -d --scale worker=2
# Inspect containers and logs
docker compose ps
docker compose logs --tail=100 api worker cleanup
# Stop without deleting database or media volumes (avoid -v unless resetting)
docker compose down
```

### Non-Container Development & Automated Tests

Requires Python 3.12+, `uv`, Node 22, FFmpeg/FFprobe, and a **disposable PostgreSQL** database (the test suite intentionally refuses SQLite so PostgreSQL `FOR UPDATE SKIP LOCKED` row-locking races are genuinely tested; tables are truncated between tests).

```sh
uv sync --frozen --extra dev
export TEST_DATABASE_URL=postgresql+psycopg://USER:PASSWORD@localhost:5432/fastzip_test
uv run ruff check backend tests migrations scripts
uv run ruff format --check backend tests migrations scripts
uv run pytest -q
cd frontend && npm ci && npm run format:check && npm run build && cd ..
```

For focused session, CSRF, job ownership, and admin authorization checks, see the
[Security regression QA guide](docs/security-qa.md) for coverage, an isolated
PostgreSQL setup, run commands, and recorded results.

#### Boundary and Failure-Case Regression Tests

At commit `2a5e057`, **245 backend tests** passed on PostgreSQL 17 in Release #17, alongside frontend build, real MinIO smoke, signed-link expiry, and encrypted recovery checks. All four GHCR images were published; production deployment was skipped. [Test job](https://github.com/NatMartini/fastzip1779/actions/runs/45320716958/job/138198305101) · [Release #17](https://github.com/NatMartini/fastzip1779/actions/runs/45320716958)

Six boundary suites cover **113 cases** (including parameterized inputs):

| Suite | Cases | Coverage |
| --- | ---: | --- |
| [`test_media_boundaries.py`](tests/test_media_boundaries.py) | 47 | Image/video size, pixel, duration and resolution limits; malformed media, FFprobe errors, encoding timeout and retry |
| [`test_api_boundaries.py`](tests/test_api_boundaries.py) | 31 | Credential and password boundaries, duplicate emails, UUIDs, pagination, MIME forgery, download and missing-object handling |
| [`test_rate_limit_boundaries.py`](tests/test_rate_limit_boundaries.py) | 6 | Exact window boundaries, `Retry-After`, concurrent quota enforcement and email case |
| [`test_cli_admin_boundaries.py`](tests/test_cli_admin_boundaries.py) | 13 | Password limits, confirmation, email validation, duplicate accounts and cancelled prompts |
| [`test_password_boundaries.py`](tests/test_password_boundaries.py) | 6 | Invalid password lengths, damaged hashes and Argon2 hash upgrades |
| [`test_filename_handling.py`](tests/test_filename_handling.py) | 10 | Path and control-character removal, truncation, fallback, Unicode and signed download names |

Another ten tests cover [storage initialization](tests/test_storage_init.py), and twelve cover [interrupted media commits](docs/security-qa.md#interrupted-media-commits). Boundary tests use real image decoding, sparse files for size limits, and stubbed FFprobe metadata/failures; they do not measure maximum-size video encoding performance. Earlier local runs and test setup are recorded in [Security regression QA](docs/security-qa.md). The tests led to two fixes: malformed FFprobe fields now return HTTP 422, and damaged Argon2 hashes reject login with HTTP 401 rather than HTTP 503.

Run end-to-end smoke, link-expiry, and encrypted recovery drills against a running Compose stack:

```sh
uv run python scripts/smoke.py --base-url http://localhost:8080
docker compose exec -T api python scripts/check_link_expiry.py
docker compose --profile backup build backup
docker compose run --rm --no-deps backup python scripts/recovery_smoke.py
```

---

## Deployment Information

- **Live URL:** [https://fastzip1779.site](https://fastzip1779.site) (readiness endpoint: `https://fastzip1779.site/api/health/ready`)
- **Cloud Provider & Topology:** Two DigitalOcean Droplets (`fastzip-manager` and `fastzip-worker`) in a single private VPC running Docker Swarm:
  - **Manager Droplet (`fastzip.db=true`, `fastzip.app=true`):** Caddy (`frontend` 1/1), PostgreSQL 17 mounted to the DigitalOcean Block Storage Volume at `/mnt/fastzip_postgres/postgres` (ext4 `/dev/sda`), API replica 1 (`fastzip_api` 2/2 total), `cleanup` 1/1, `backup` 1/1, and `worker`.
  - **Worker Droplet (`fastzip.app=true`):** API replica 2 and `worker` (`fastzip_worker` 2/2 steady state).
  - **Storage & Monitoring:** Two private DigitalOcean Spaces buckets (media and encrypted backups), DigitalOcean `do-agent` confirmed active on both nodes, Insights alert rules configured for CPU (≥ 80%), memory (≥ 85%), and root disk (≥ 80%) over 5-minute windows, plus `deploy/volume-watch.timer` for the attached Volume.

### Observed Cloud Validation (November 20–21, 2026)

- **Production deployment & smoke test:** Deployed four-image GHCR release `4b2afbec2c878634cc8aa76774018a42828d2a34` via `scripts/deploy.sh`; all six Swarm services converged (`api` 2/2, `worker` 2/2, `postgres`/`frontend`/`cleanup`/`backup` 1/1) and live HTTPS upload → compress → signed-download smoke testing returned `SUCCEEDED`.
- **Horizontal worker scaling (`https://fastzip1779.site`):** Benchmarked 12 jobs per run using the same 17.01 MB MP4 file and `balanced` preset (single trial per worker count; includes sequential upload and polling):

| Workers | Jobs | Succeeded | Elapsed (s) | Throughput (jobs/min) | Speedup vs. 1 Worker | Retries |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | 12 | 12 | 797.271 | 0.903 | 1.00x | 0 |
| 2 | 12 | 12 | 390.545 | 1.844 | 2.04x | 0 |
| 4 | 12 | 12 | 209.112 | 3.443 | 3.81x | 0 |

- **Off-node encrypted backup & restore:** After updating `BACKUP_AGE_RECIPIENT` to the operator-held public key, a live encrypted backup (`hourly/2026-11-20T22-43-10.dump.age`) from the private Spaces backup bucket was decrypted offline (`age -d`, exit `0`) and restored via `pg_restore` (exit `0`) into a network-isolated local PostgreSQL 17 container, recovering **4 users, 2 jobs, and 8 tables** without modifying production.
- The two restored production jobs still need verification against the private Spaces media bucket. The recovery guide includes the command to audit original and output keys and byte counts on the operator's machine. Production outage and write timestamps are still needed for a historical RTO and RPO. [Operator procedure](docs/recovery.md#check-a-downloaded-archive-against-its-media-bucket)
- **Volume alert delivery.** In an isolated Ubuntu VM, the systemd timer sent an email after a separate ext4 disk stayed above 75% for five minutes. The test inbox received it in 306 seconds, with the same message ID as the timer's journal. Production acceptance still needs the DigitalOcean alert email, the manager's Volume timer evidence and its email in the configured team mailbox. [Measured results](docs/validation.md#volume-alert-delivery) · [Production verification](docs/deployment.md#verify-alert-delivery)
- **Production fault-injection scope.** Intentional PostgreSQL/worker container-kill drills and forced bad-image rollback drills remain pending in production. [Validation record](docs/validation.md)

- **Windows release command:** After infrastructure preparation and GHCR image publication, copy `deploy/cloud.psd1.example` to `deploy/.env.cloud.psd1`, configure SSH and the published commit SHA, and run:

```powershell
powershell -NoProfile -File .\scripts\deploy-cloud.ps1
```

Full step-by-step cloud setup, secrets management, rollback procedures, and benchmark details are documented in:

- [Two-Droplet Swarm deployment & CI/CD runbook](docs/deployment.md)
- [Encrypted backup & fresh-database recovery guide](docs/recovery.md)
- [Scaling, crash-recovery & rollback experiment procedures](docs/experiments.md)
- [Verification & validation evidence log](docs/validation.md)

### Fault recovery in an isolated Swarm

On November 22, 2026, we tested release `e9437ef` on two local Ubuntu 24.04.5 arm64 VMs with Docker Engine 29.1.3, PostgreSQL 17.12 on dedicated ext4 storage, private MinIO buckets, two API and two worker replicas, and HTTPS. The fourth fault was repeated on a fresh two-node Swarm after fixing the deployment script. Times are measured from the fault or deployment request.

| Fault injected | Result | Observations |
| --- | --- | --- |
| Worker `SIGKILL` during a 30-second 720p encode | **Pass** | Another worker reclaimed the job at 60.88 s; signed H.264 download succeeded at 66.40 s. MinIO held exactly one result, from attempt 2. |
| PostgreSQL container replacement on the same volume | **Pass** | Database system ID and counts (2 users, 2 sessions, 3 jobs) matched. Existing session, history and SHA-256-verified video download worked by 15.17 s; fresh login succeeded. |
| Frontend image with failing health check (`ec76339`) | **Pass** | Rollback began at 21.36 s and completed at 49.58 s. The verifier rejected the candidate; a fresh PNG upload and signed WebP download worked by 50.93 s. |
| Healthy workers that fail encoding (`1d7a9c7`) | **Pass on retest** | API readiness was HTTP 200, but the failed compression triggered automatic rollback to `e9437ef`; fresh upload, compression and download were verified by 174.10 s. |

**Initial failure and correction:** The first smoke-triggered rollback left restored API and backup containers without writable `/tmp` mounts, causing `EROFS` and HTTP 503. Manual redeployment restored service in 84.54 s. We fixed the deployment script to apply writable mounts during both rollout and rollback, including archived stacks predating the mount file. On retest, all six services converged, a smoke upload produced a 944-byte WebP in 2.279 s, and the rejected release exited 1 while `/opt/fastzip/current-tag` remained `e9437ef`. No manual deployment was needed. [Deployment script](scripts/deploy.sh) · [Swarm mount configuration](deploy/tmpfs.yaml)

An existing session then submitted two fresh jobs, both successful on their first attempt with HTTP 200 downloads:

| Upload | Output | Verification |
| --- | --- | --- |
| 2,790-byte PNG | 944-byte WebP | Pillow decoded 800 × 600; download finished at 176.91 s. |
| 747,646-byte MP4 | 234,843-byte MP4 | FFprobe confirmed H.264, 640 × 360, 4.00 s; FFmpeg decoded all 96 frames. |

All six restored application containers retained read-only root filesystems and writable `/tmp` (mode `1777`) for UID `10001`, with the expected capacity: 256 MiB per API/worker, 128 MiB backup, 64 MiB cleanup.

---

## Video Demo

The recording uses English on-screen captions. It starts on the public FastZip site and switches to an isolated two-node Swarm for the operator dashboard and infrastructure checks. [Download the MP4 (4 min 16 s, 24.15 MB)](docs/demo/Fastzip-demo-under-25MB.mp4?raw=true)

| Start | What to watch |
| --- | --- |
| 0:00 | Register and compress `Bunny-Trailer.mp4` with the **Balanced** preset. |
| 1:30 | Download the result from **File history**. The trailer shrinks from 10.5 MiB to 1.8 MiB (83.2% smaller). |
| 1:43 | Play the downloaded MP4 locally. |
| 1:54 | Inspect the queue, worker heartbeats, and latest backup in **Administration**. |
| 2:17 | Scale from two workers to four, then replace the PostgreSQL container. The saved job is still accessible and the downloaded file has the same SHA-256 checksum. |

---

## AI Assistance & Verification

AI tools (OpenAI Codex / LLM assistants) were used selectively to accelerate exploration, scaffolding, and code review while our team retained ownership of architectural decisions, integration, and verification:

- **Where AI meaningfully contributed:** Exploring failure modes in PostgreSQL-based worker queues, scaffolding the initial FastAPI/React/Docker/Swarm codebase and test suite, reviewing frontend state/error handling, and auditing deployment scripts against course requirements.
- **Representative mistakes & limitations caught in AI output:**
  1. Early AI-assisted design suggestions risked privilege escalation if admin status were keyed to an unverified email address, and initially focused on `SKIP LOCKED` without lease-expiry fencing—we switched to CLI-only admin creation and added renewable leases + attempt-ID output fencing.
  2. Initial container configurations referenced the discontinued Docker Hub MinIO image, assumed `docker stack deploy` honored Compose `tmpfs:` shorthand on read-only containers, enabled IPsec ESP overlay encryption incompatible with DigitalOcean Cloud Firewalls, and generated an invalid DigitalOcean CPU alert metric string (`cpu_utilization_percent` instead of `v1/insights/droplet/cpu`).
  3. An initial frontend upload handler awaited job-history refresh inside the upload try/catch block (surfacing refresh errors as upload failures) and calculated active quota from only the current paginated list.
- **How correctness was verified:** Verification combines Ruff lint/format checks, PostgreSQL-backed integration and regression tests (row-lock races, stale-worker fencing, CSRF/RBAC, boundary cases, real FFmpeg encoding), frontend Prettier/TypeScript/Vite builds, real MinIO Compose smoke + signed-link expiry + encrypted recovery drills in GitHub Actions CI, desktop/mobile browser testing, and live deployment verification on DigitalOcean Swarm (`https://fastzip1779.site`). [Test counts and CI results](#boundary-and-failure-case-regression-tests)

See [`ai-session.md`](ai-session.md) for four concrete, structured AI interactions documenting prompts, responses, critical evaluation, and verification.

---

## Individual Contributions

Team ownership was established in the [project proposal](proposal/FastZip_Proposal.md) and reflected in repository development and integration history:

| Member | Responsibilities & Verified Contributions |
| --- | --- |
| **Kevin Li** | Project proposal & architecture diagrams; compression worker workflow (Pillow/FFmpeg), leasing/retry/fencing logic, storage & cleanup modules, frontend UI polish & responsive layout, Windows local (`start.bat`) and cloud (`scripts/deploy-cloud.ps1`) release tooling, final branch integration, CI/alert/backup reliability fixes, and final report alignment. |
| **Ouyi Yang** | GitHub Actions CI (`ci.yml`) and multi-platform GHCR Release (`release.yml`) workflows; React frontend & end-to-end smoke validation; live two-Droplet DigitalOcean Swarm integration & debugging (PR #1, PR #2: Swarm convergence, writable tmpfs mounts, overlay networking fix). |
| **Xi Chen** | Docker Compose & two-Droplet Swarm stack design (`compose.yaml`, `deploy/stack.yaml`, `deploy/bootstrap.yaml`), DigitalOcean Volume persistence, Caddy HTTPS & Swarm secrets architecture, DigitalOcean monitoring/alerting (`configure_alerts.py`, `volume-watch`), and encrypted `age` backup & recovery design. |
| **Yuxin Duan** | FastAPI REST API design (`api.py`), email accounts & PostgreSQL session management, Argon2id/CSRF/rate-limiting security controls (`security.py`), role-based authorization & CLI-only admin provisioning, deep file signature/Pillow/FFprobe upload validation, and admin telemetry APIs. |

*(Note: Early implementation commits on `develop` were authored collaboratively using AI-assisted scaffolding and subsequently reviewed, modified, deployed, and merged via pull requests by team members.)*

---

## Lessons Learned and Concluding Remarks

Building and deploying FastZip surfaced several practical cloud-engineering lessons that cannot be observed in purely local development:

1. **Local Compose does not guarantee Swarm or cloud parity:** Moving from Docker Compose to two-Droplet Swarm revealed real infrastructure subtleties—Docker Hub removing official MinIO images (solved via a pinned source build), `docker stack deploy` ignoring Compose `tmpfs:` shorthand on read-only containers (fixed by declaring `type: tmpfs` volumes for both rollout and rollback), DigitalOcean Cloud Firewalls not supporting IPsec ESP rules for encrypted overlays, and DigitalOcean's built-in disk alert covering only the root disk rather than the attached Volume (requiring a dedicated host systemd timer).
2. **State coordination requires defensive concurrency design:** Relying solely on `FOR UPDATE SKIP LOCKED` is insufficient when workers crash mid-encode. Combining renewable leases, bounded retries, attempt-specific output keys, and atomic publication guards prevents stale workers from corrupting newer results without introducing an external message broker.
3. **Defense-in-depth and real recovery drills catch silent failures:** Hardening the application required validating media bytes rather than MIME headers, keeping `age` decryption keys completely offline, restricting admin accounts to server-side CLI creation, and redacting presigned URLs from CI logs. Equally important, actually performing an off-node restore drill caught an early `BACKUP_AGE_RECIPIENT` misconfiguration (pointing to an `age-keygen --help` example key) and a Windows PowerShell 5.1 binary-pipe quirk (`cmd.exe /c` required for streaming `age -d | pg_restore`)—proving that an untested backup is not a verified recovery plan.
4. **Automated end-to-end CI catches real integration regressions:** Running real PostgreSQL 17 tests, real MinIO link-expiry checks, encrypted backup/restore drills, and strict formatting gates in GitHub Actions prevented regressions from reaching production and gave the team confidence during iterative cloud releases.
