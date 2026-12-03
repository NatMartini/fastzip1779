# AI Interaction Record (`ai-session.md`)

This document presents three representative AI interactions that supported FastZip's architecture development, implementation, and cloud deployment, following the ECE1779 course project guidelines.

Our team established the project requirements, architectural decisions, technology stack, service boundaries, and deployment strategy in the project proposal. AI tools were subsequently used to explore technical alternatives, assist with implementation, identify potential defects, and support engineering verification.

AI-generated suggestions and code were treated as development inputs rather than final solutions. Our team remained responsible for evaluating technical decisions, integrating components, resolving implementation issues, and validating the resulting system.

The AI responses below are summarized to focus on their technically relevant content.

---

## Session 1: Designing Crash-Safe Worker Coordination and Admin Access Control

### Prompt

> We are designing FastZip, an asynchronous image and video compression web app on two DigitalOcean Droplets using FastAPI, PostgreSQL, and Docker Swarm. To avoid operating Redis or RabbitMQ, we want workers to claim jobs from PostgreSQL using `FOR UPDATE SKIP LOCKED`. What failure modes should we handle if a worker crashes mid-encode? Also, we plan to support an admin dashboard by checking an admin email allowlist—are there security risks with that approach?

### AI Response (Summary)

- PostgreSQL's `FOR UPDATE SKIP LOCKED` prevents concurrent workers from claiming the same queued job, but does not independently recover jobs abandoned by crashed workers or prevent outdated workers from publishing results after a retry.
- Recommended time-bounded leases, periodic heartbeat renewal, bounded retries, and unique attempt identifiers checked during result publication.
- Identified a privilege-escalation risk in granting administrator access through an email allowlist without email verification.
- Suggested provisioning administrators through a trusted server-side CLI and separating administrative privileges from access to private user media.

### What Our Team Did With It

- **Team-led architectural decision:** Our team selected PostgreSQL as both the persistent database and job coordination mechanism to avoid the additional operational complexity of Redis or RabbitMQ. AI was consulted to evaluate failure scenarios within this architecture.

- **Useful insights:** The response identified two important edge cases: abandoned processing jobs following worker failures, and administrator account impersonation through unverified email addresses.

- **Adapted and refined:** We distinguished *at-least-once* encoding from *exactly-once* execution and designed the system around a *single accepted publication*. The resulting implementation combines renewable leases, bounded retries, attempt-ID fencing, attempt-specific S3 output keys (`outputs/<job_id>/<attempt_id>/...`), and orphan cleanup.

- **Security decision:** We adopted CLI-only administrator provisioning while ensuring that administrator privileges do not grant access to another user's private media.

- **Engineering verification:** The resulting coordination and authorization mechanisms were verified through `claim()`, `heartbeat()`, `complete()`, and `fail()` in `backend/fastzip/worker.py`, administrator provisioning in `backend/fastzip/cli.py`, and PostgreSQL integration tests in `tests/test_queue.py` and `tests/test_api.py`. These tests cover concurrent job claiming, expired leases, stale-worker publication attempts, and administrator isolation from private downloads.

This interaction helped our team strengthen the reliability and security of an architecture we had already selected.

---

## Session 2: Containerized Stack Implementation, Real MinIO CI, and Recovery Verification (2026-11-14)

### Prompt

> Implement the FastZip application from our project proposal (`README.md` / `proposal/FastZip_Proposal.md`) on the `develop` branch: FastAPI API, PostgreSQL + Alembic schema, Pillow/FFmpeg worker, cleanup and hourly `age`-encrypted backup services, React frontend, Docker Compose for local development, two-Droplet Swarm stack, and GitHub Actions CI/CD.

### AI Response (Summary)

AI assisted with generating an initial implementation scaffold based on the architecture and requirements defined in our project proposal.

The scaffold covered the repository structure, FastAPI and SQLAlchemy components, PostgreSQL-backed authentication and job management, compression workers, React frontend, Docker Compose, Swarm configurations, encrypted backup services, and GitHub Actions workflows.

The initial implementation referenced the legacy Docker Hub `minio/minio` image and used Moto to simulate S3-compatible storage during automated tests.

### What Our Team Did With It

- **Team-led design:** Before requesting implementation assistance, our team had established the functional requirements, service architecture, technology choices, persistent storage strategy, cloud deployment topology, and advanced features in the project proposal. The AI-assisted scaffold followed these existing decisions rather than independently defining the project.

- **Implementation and integration:** The generated scaffold served as a starting point for development. Team members subsequently reviewed, modified, extended, integrated, and tested the relevant components. Individual responsibilities and contributions are documented in the README and repository development history.

- **Useful aspects:** The scaffold accelerated initial integration between multiple services and provided a common development baseline, including separate Docker build targets, database migrations, automated tests, and backup tooling.

- **Incorrect or incomplete aspects:** The initial implementation contained several issues that prevented it from being accepted as a finished system:

  1. The referenced MinIO Docker Hub image was no longer available, causing the Compose integration workflow to fail.
  2. A YAML configuration issue affected the backup container's writable `tmpfs` mount.
  3. Moto-based tests could not establish actual S3-compatible presigned URL expiration behavior.
  4. Mocked storage tests could not demonstrate successful encrypted PostgreSQL backup and recovery in a real container environment.

- **Engineering refinements:** We replaced the unavailable MinIO image with a pinned upstream source build (`deploy/minio.Dockerfile`), corrected the Compose `tmpfs` configuration (`0636d94`), and expanded the CI workflow to include real container-based integration checks.

- **Independent verification:** We used actual PostgreSQL and MinIO environments to verify:

  - End-to-end upload, compression, and download through `scripts/smoke.py`.
  - Provider-side presigned URL expiration through `scripts/check_link_expiry.py`.
  - Encrypted database backup and restoration into a fresh database through `scripts/recovery_smoke.py`.
  - Backend tests, Ruff checks, frontend compilation, and container integration.

  At this development stage, all 20 PostgreSQL 17 tests and container CI checks passed in GitHub Actions run [`43671446276`](https://github.com/NatMartini/fastzip1779/actions/runs/43671446276).

This interaction demonstrated that AI-assisted implementation can accelerate development, but generated code and configuration still require substantial integration, compatibility testing, and engineering validation before production use.

---

## Session 3: Production Swarm Rollout, DigitalOcean Alert Audit, and CI Gate Verification (2026-11-20 – 2026-11-21)

### Prompt

> Merge the `kevin` and `main` branches (preserving `kevin`'s work on any conflicts) and audit the codebase, CI workflows, and documentation against the ECE1779 course project requirements so the repository is ready for cloud release and grading.

### AI Response (Summary)

AI reviewed the existing implementation, Swarm deployment fixes in PR #2 (`27fcfaf`), GitHub Actions results, and ECE1779 project requirements.

The review identified several issues requiring further investigation:

- A Ruff formatting failure in `scripts/wait_stack.py`.
- Insufficient writable temporary storage for processing large video files in Swarm workers.
- An incorrect DigitalOcean CPU alert metric identifier.
- Backup heartbeat interruptions during `pg_dump` and potential scheduling drift.
- Potential exposure of presigned URLs through HTTP error tracebacks in smoke-test logs.
- Missing or incomplete final-report sections required by the course guidelines.

### What Our Team Did With It

- **Development context:** By this stage, FastZip already had an integrated application, deployment infrastructure, and CI/CD workflows. AI was used as an additional code-review and release-audit tool rather than to define a new implementation.

- **Critical evaluation:** We treated the identified issues as review findings that required confirmation against source code, CI logs, runtime behavior, and official documentation.

- **Technical refinements:** The review supported several targeted improvements:

  - Correcting formatting failures before branch integration.
  - Increasing writable `/tmp` capacity to support the application's media-processing limits.
  - Correcting the DigitalOcean CPU monitoring policy identifier.
  - Improving backup heartbeat behavior and scheduling reliability.
  - Redacting sensitive presigned URLs from smoke-test error output.
  - Aligning the final documentation with the course requirements.

- **Independent verification:** We confirmed the DigitalOcean CPU alert policy type (`v1/insights/droplet/cpu`) against official API documentation and validated the integrated implementation using:

  - `ruff check`
  - `ruff format --check`
  - PostgreSQL 17 automated tests
  - Frontend formatting and production builds
  - `docker compose config`
  - `docker stack config`
  - GitHub Actions Checks and Release workflows

- **Cloud validation:** We verified the deployed application's readiness endpoint at `https://fastzip1779.site/api/health/ready`, which returned `{"status":"ready"}` during the review period.

- **Evidence integrity:** We distinguished completed experiments from pending production checks. Unexecuted benchmark results, unverified alert delivery, and incomplete demo recordings were not presented as completed work. The limitations and verification status were retained in `docs/validation.md`.

The interaction supported our release review by identifying operational edge cases and documentation gaps. The acceptance of changes depended on engineering evidence rather than AI recommendations alone.

---

## Overall Reflection on AI Assistance

Throughout FastZip's development, AI served three main purposes:

1. **Technical exploration:** Evaluating architectural alternatives, concurrency risks, security boundaries, and failure scenarios.
2. **Implementation assistance:** Accelerating initial scaffolding and supporting targeted code and configuration changes.
3. **Engineering review:** Identifying defects, reviewing deployment configurations, and supporting verification procedures.

The interactions also demonstrated important limitations of AI-generated engineering output. Suggested implementations could reference unavailable dependencies, overlook runtime differences between Docker Compose and Swarm, use incorrect cloud-provider API identifiers, or rely on tests that did not reproduce real infrastructure behavior.

Our team addressed these limitations through implementation refinement, source-code review, automated regression testing, real container environments, cloud deployment, horizontal scaling experiments, and recovery drills.

The final implementation and its validation evidence are documented in `README.md`, the repository source code, GitHub Actions records, and the supporting documents under `docs/`.

AI assistance accelerated development, but the project's correctness, architectural decisions, operational reliability, and final acceptance remained the responsibility of our team.
