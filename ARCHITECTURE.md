# OtterDrive Architecture

OtterDrive is a collaborative file storage and document editing platform (functionally equivalent to Google Drive + Google Docs). It is built as a polyglot microservices system to demonstrate a realistic enterprise technology stack with intentional variety across languages, frameworks, and infrastructure patterns. Next to the product services, the repo carries legacy "before-state" applications used by modernization demos (stored-procedure extraction, monolith decomposition, framework upgrades).

This repository (`COG-GTM/otterdrive`) is a fork of `COG-GTM/otterworks` (itself a fork of `Cognition-Partner-Workshops/otterworks`), renamed to OtterDrive. See `AGENTS.md` for what that means for deploys and tenants.

## System Overview

![OtterDrive system overview](docs/architecture/system-overview.png)

Diagram source: [`docs/architecture/system-overview.mmd`](docs/architecture/system-overview.mmd) (Mermaid; SVG beside it).

| Group | Components | Runs from |
|-------|-----------|-----------|
| Frontends | `web-app` (`frontend/client-app`), `admin-dashboard` | `docker-compose.yml`, Helm |
| Edge | `api-gateway` | `docker-compose.yml`, Helm |
| Core services | auth, file, document, collab, notification, search, analytics, admin, audit, report | `docker-compose.yml`, Helm |
| Other clients | Capacitor Android/iOS and Electron shells (in `frontend/client-app`), Windows desktop (`clients/windows-desktop`) | built locally |
| Modernization fixtures | `legacy-billing`, `billing-service`, `legacy-portal`, `industry-solutions/insurance` | `docker-compose.procs.yml`, `docker-compose.insurance.yml`, `services/legacy-portal/docker-compose.onprem.yml` |
| Backing stores | PostgreSQL, Redis, LocalStack (S3, DynamoDB, SQS/SNS), MeiliSearch | `docker-compose.infra.yml` |
| Demo control plane | ops dashboard, runner, reaper | `demo-platform/` (see its README) |

### API Gateway routes

`services/api-gateway/internal/config/config.go` maps path prefixes to backends:

| Prefix | Backend |
|--------|---------|
| `/api/v1/auth`, `/api/v1/settings` | auth-service |
| `/api/v1/files`, `/api/v1/folders` | file-service |
| `/api/v1/documents`, `/api/v1/templates` | document-service |
| `/api/v1/collab`, `/socket.io` | collab-service |
| `/api/v1/notifications`, `/api/v1/preferences` | notification-service |
| `/api/v1/search` | search-service |
| `/api/v1/analytics` | analytics-service |
| `/api/v1/admin` | admin-service |
| `/api/v1/audit` | audit-service |
| `/api/v1/reports` | report-service |

file-service's `/internal/storage-usage` is not routed by the gateway; only admin-service calls it inside the network.

## Services

### 1. API Gateway (`services/api-gateway/`)
- **Language**: Go 1.22
- **Framework**: Chi router
- **Purpose**: Central entry point for all client requests. Routes to backend services, handles rate limiting, request logging, CORS, and JWT validation.
- **Port**: 8080
- **Key Patterns**: Middleware chain, reverse proxy, circuit breaker (go-resilience), structured logging (zerolog)

### 2. Auth Service (`services/auth-service/`)
- **Language**: Java 17
- **Framework**: Spring Boot 3.2, Spring Security 6
- **Database**: PostgreSQL (users, roles, sessions)
- **Purpose**: User registration, login, JWT issuance/validation, OAuth2 integration, RBAC, MFA support. Integrates with AWS Cognito for identity federation.
- **Port**: 8081
- **Key Patterns**: Spring Security filter chain, BCrypt hashing, refresh token rotation, Flyway migrations, JPA/Hibernate, Micrometer metrics

### 3. File Service (`services/file-service/`)
- **Language**: Rust 1.77
- **Framework**: Actix-Web 4
- **Database**: DynamoDB (file metadata), S3 (file blobs)
- **Purpose**: File upload (multipart + resumable), download, delete, folder management, file versioning, presigned URL generation. Handles large files efficiently with streaming.
- **Port**: 8082
- **Key Patterns**: Async Rust with Tokio, multipart streaming, AWS SDK for Rust, serde serialization, tower middleware, tracing crate

### 4. Document Service (`services/document-service/`)
- **Language**: Python 3.12
- **Framework**: FastAPI 0.110
- **Database**: PostgreSQL (document metadata, content snapshots)
- **Purpose**: Document CRUD operations, version history, content snapshots, template management. Stores document operational transforms and provides REST API for document metadata.
- **Port**: 8083
- **Key Patterns**: Pydantic models, SQLAlchemy async, Alembic migrations, dependency injection, background tasks, structlog

### 5. Collaboration Service (`services/collab-service/`)
- **Language**: Node.js 20 (TypeScript)
- **Framework**: Express 4 + Socket.io 4
- **Database**: Redis (presence, cursors, operational transforms)
- **Purpose**: Real-time collaborative editing via WebSockets. Implements Conflict-free Replicated Data Types (CRDT) for concurrent edits, cursor presence, and typing indicators.
- **Port**: 8084 (HTTP and WebSocket; Socket.io is also reachable through the gateway at `/socket.io`)
- **Key Patterns**: CRDT (Yjs), WebSocket rooms, Redis pub/sub for multi-instance sync, Winston logging, event-driven architecture

### 6. Notification Service (`services/notification-service/`)
- **Language**: Kotlin 1.9
- **Framework**: Ktor 2.3
- **Database**: SQS (event queue), SNS (fan-out), DynamoDB (notification history)
- **Purpose**: Processes domain events (file shared, comment added, document edited) and delivers notifications via email (SES), in-app (WebSocket push), and webhook. Event-driven consumer pattern.
- **Port**: 8086
- **Key Patterns**: Kotlin coroutines, Ktor routing, SQS long polling, SNS topic subscriptions, Exposed ORM, kotlinx.serialization

### 7. Search Service (`services/search-service/`)
- **Language**: Python 3.12
- **Framework**: Flask 3.0
- **Database**: MeiliSearch (full-text index)
- **Purpose**: Full-text search across documents and file metadata. Indexes content from Document Service and File Service via event-driven ingestion. Supports faceted search, autocomplete, and relevance tuning.
- **Port**: 8087
- **Key Patterns**: MeiliSearch Python client, Flask-RESTful, SQS-based async indexing, marshmallow serialization, gunicorn

### 8. Analytics Service (`services/analytics-service/`)
- **Language**: Scala 3.4
- **Framework**: Akka HTTP
- **Database**: PostgreSQL (durable metrics store, Slick/Flyway) chosen at startup, with an in-memory store used instead if the database is unreachable when the service boots; an S3 data-lake bucket is configured. See `services/analytics-service/README.md`.
- **Purpose**: Usage analytics collection (clickstream, API usage), daily aggregate rollups and the dashboard data API. Consumes events from SQS when it is reachable.
- **Port**: 8088
- **Key Patterns**: Akka HTTP routes, repository abstraction (PostgreSQL or in-memory), non-fatal SQS consumer

### 9. Admin Service (`services/admin-service/`)
- **Language**: Ruby 3.3
- **Framework**: Rails 7.1
- **Database**: PostgreSQL (shared with auth DB, read replicas)
- **Purpose**: Administrative dashboard backend. User management, content moderation, system health overview, feature flags, announcements, quotas, incidents, audit log viewer. Mirrors auth-service users and file-service storage usage into its own tables on read (see [Admin dashboard data sync](#admin-dashboard-data-sync)).
- **Port**: 8089
- **Key Patterns**: ActiveRecord, ActiveAdmin gem, Pundit authorization, Sidekiq background jobs, RSpec testing

### 10. Audit Service (`services/audit-service/`)
- **Language**: C# 12
- **Framework**: ASP.NET 8 Minimal API
- **Database**: DynamoDB (audit events), S3 (long-term archive)
- **Purpose**: Immutable audit trail for all user and system actions. Compliance reporting, data retention policies, GDPR data export/deletion tracking.
- **Port**: 8090
- **Key Patterns**: Minimal API, DynamoDB document model, S3 lifecycle policies, Serilog structured logging, MediatR CQRS, xUnit testing

### 11. Report Service (`services/report-service/`) — legacy
- **Language**: Java 8
- **Framework**: Spring Boot 2.5 (javax.\*, JUnit 4)
- **Database**: PostgreSQL
- **Purpose**: PDF/CSV/Excel report generation, routed by the gateway at `/api/v1/reports`. Kept on outdated dependencies on purpose as a framework-upgrade target; see `services/report-service/UPGRADE_GUIDE.md`.
- **Port**: 8091

## Frontend Applications

### 12. Web App (`frontend/client-app/`, compose/Helm name `web-app`)
- **Language**: TypeScript
- **Framework**: React 18 single-page app built with Vite, served by nginx in its container
- **Port**: 3000
- **Purpose**: Main user-facing app. File browser, document editor (TipTap with Yjs collaboration), sharing dialogs, search, notifications panel. The same bundle is wrapped as native Android/iOS apps with Capacitor (`mobile/`) and as an Electron desktop app (`desktop/`). In Vite dev it also serves the billing parity screens through a `/billing-api` proxy (see [Modernization fixtures](#modernization-fixtures)).
- **Key Patterns**: TanStack Query, Zustand state management, Tailwind CSS, Playwright E2E and Cucumber BDD tests

### 13. Admin Dashboard (`frontend/admin-dashboard/`)
- **Language**: TypeScript
- **Framework**: Angular 17
- **Port**: 4200
- **Purpose**: Admin-facing dashboard. Pages: dashboard, users and user detail, quotas, features, announcements, analytics, audit, health, incidents. Login is a local mock (any email and a non-empty password) that returns a fixed dev JWT bundled in the app; the gateway accepts it only when it runs with the local compose default `JWT_SECRET`, so against a deployment with its own secret the admin API calls return 401.
- **Key Patterns**: Standalone components, Angular Material, Chart.js (ng2-charts), RxJS, Karma/Jasmine tests

### 14. Windows Desktop Client (`clients/windows-desktop/`)
- **Language**: C# on .NET Framework 4.8, WPF + MVVM
- **Purpose**: Native Windows client for register, login, documents and files through the gateway. Kept on .NET Framework on purpose as a framework-upgrade target.

## Admin dashboard data sync

![Admin dashboard data sync](docs/architecture/admin-dashboard-sync.png)

Diagram source: [`docs/architecture/admin-dashboard-sync.mmd`](docs/architecture/admin-dashboard-sync.mmd).

The admin dashboard shows real users, documents and storage. admin-service copies users and storage usage owned by other services into its own tables when the dashboard reads them, and counts documents straight from document-service's table. There is no scheduler; the syncs run inside the request.

| Piece | Where | What it does |
|-------|-------|--------------|
| `UserDirectorySync` | `services/admin-service/app/services/user_directory_sync.rb` | Reads auth-service's `users` (and `user_roles`) in the shared PostgreSQL database. Refreshes display name, avatar and last login on matching `admin_users`, inserts users not yet mirrored (role mapped OWNER → super_admin, ADMIN → admin, EDITOR → editor, else viewer), and creates a free-tier `storage_quotas` row for any mirrored user without one. |
| `StorageUsageSync` | `services/admin-service/app/services/storage_usage_sync.rb` | Calls file-service `GET /internal/storage-usage` (`FILE_SERVICE_URL`, 3 s timeout) and writes each owner's bytes to `storage_quotas.used_bytes`; users file-service does not list drop to 0. If the call fails, existing values are kept: exceptions are logged as `storage_usage_sync_failed`, a non-2xx response is skipped without a log line. |
| `/internal/storage-usage` | `services/file-service/src/handlers.rs`, `metadata.rs` | Sums `size_bytes` per `owner_id` from the DynamoDB file metadata table and returns `{"users": [{owner_id, used_bytes}]}`. |
| `MetricsAggregator` | `services/admin-service/app/services/metrics_aggregator.rb` | Builds the summary: users, storage, documents (counts non-deleted rows in document-service's `documents` table, templates separately), features, announcements, audit. |

Both syncs run only for admin callers: `GET /api/v1/admin/users` rejects non-admins with 403 before syncing, and `GET /api/v1/admin/metrics/summary` returns the summary to them without syncing.

## Modernization fixtures

These are durable "before-state" (and one "after-state") applications for migration demos. They are not behind the API gateway, have no Helm charts, and run from their own compose files. `docker-compose.procs.yml` and `docker-compose.insurance.yml` bind to `127.0.0.1`; `services/legacy-portal/docker-compose.onprem.yml` publishes 8095 on all interfaces.

Ports below are the compose defaults. The Make targets offset them per namespace (`crc32(NS) % 1000`), so with `NS=dev` legacy-billing is on 8109, billing-service on 12109 and Oracle on 51534; billing-service starts at 12096 + offset under Make rather than 8097.

| Component | Stack | Port | Purpose |
|-----------|-------|------|---------|
| `services/legacy-billing/` | Python Flask + gunicorn, PostgreSQL 16 `billing` schema | 8096 | Database-centric billing app: plans, rating, invoicing and dunning logic lives in stored procedures; Flask only binds and renders. |
| `services/billing-service/` | Python FastAPI, separate PostgreSQL 16 `billing_svc` schema | 8097 | Extraction target for the plans module; parity is checked against recordings in `procs/`. |
| `procs/` | Python harness | — | Scenarios, immutable transcripts and the approved rules ledger for the stored-procedure extraction loop (`make procs-up`, `procs-record`, `procs-rules-gate`, `procs-parity`; workflow `procs-parity.yml`). |
| `services/legacy-portal/` | Java 11, Spring Boot 2.7, Maven; H2 or PostgreSQL | 8095 | Modular monolith with three bounded contexts (announcements, user preferences, feedback), each in its own schema; rehost and decomposition demos. Runs on a VM or via `docker-compose.onprem.yml`, not on EKS. |
| `services/industry-solutions/insurance/` | Oracle Database Free, PL/SQL | 51521 | Commission Pay: OLTP rules in `COMMISSION_PKG` plus an OLAP star schema fed by a PL/SQL ETL (`make insurance-up`, `insurance-test`). |

The targets that start, stop, record or replay a stack (`procs-up`, `procs-down`, `procs-record`, `procs-parity`, `insurance-*`) need `NS=<name>`; `procs-list` and `procs-rules-gate` do not.

## Data Infrastructure

### Databases
| Store | Technology | Purpose |
|-------|-----------|---------|
| Primary RDBMS | PostgreSQL 15 (RDS) | Users, documents, admin data |
| Cache/Sessions | Redis 7 (ElastiCache) | Sessions, CRDT state, presence, rate limiting |
| NoSQL | DynamoDB | File metadata, audit events, notification history |
| Search | MeiliSearch 1.6 | Full-text document search, autocomplete |
| Object Storage | S3 | File blobs, document attachments, analytics data lake |

### Event Bus
- **SQS**: Point-to-point message queues (file events, notification delivery)
- **SNS**: Fan-out topics (domain events published to multiple consumers)
- **Redis Pub/Sub**: Real-time presence and collaboration sync

## Infrastructure

### AWS Resources (App-Specific - in this repo)
Managed via Terraform in `infrastructure/terraform/`:
modules `storage` (S3), `database` (RDS PostgreSQL, DynamoDB), `cache` (ElastiCache Redis), `messaging` (SQS/SNS), `search` (MeiliSearch), `auth` (Cognito), `irsa` (IAM roles for service accounts) and `monitoring`.

The cluster-level pieces (VPC, EKS, ECR repositories) are in `platform/terraform/` (modules `vpc`, `eks`, `ecr`).

### Kubernetes (App-Specific - in this repo)
Each deployable unit has a Helm chart in `infrastructure/helm/<name>/` (the 11 core services plus `web-app` and `admin-dashboard`; the modernization fixtures have none). Base namespace objects (namespace, ResourceQuota, LimitRange) are in `infrastructure/k8s/`.
- Deployment, Service, Ingress, NetworkPolicy, ServiceMonitor
- Health probes at `/health`
- Resource limits within namespace quotas
- ConfigMaps and Secrets for service configuration

### Shared platform
- EKS cluster `otterdrive-dev`, VPC and ECR: `platform/terraform/`
- One ingress-nginx controller and NLB, cert-manager, external-dns and the demo control plane (ops dashboard, runner, reaper, DynamoDB control table): `demo-platform/`
- Per-tenant namespaces (`otterdrive-<id>`) with their own Redis, MeiliSearch and database on the shared RDS instance: `scripts/deploy-tenant.sh`, described in `docs/MULTI-TENANT-DEMO-PLAN.md` and `AGENTS.md`

## Observability

### Logging
- Each service uses its language-native structured logging library
- All logs output JSON to stdout (12-factor app pattern)
- Fluentd/Fluent Bit sidecar ships logs to CloudWatch Logs
- Log correlation via trace IDs (OpenTelemetry)

### Metrics
- Each service exposes `/metrics` endpoint (Prometheus format)
- ServiceMonitor CRDs for auto-discovery
- Custom Grafana dashboards in `observability/grafana/dashboards/`
- Key metrics: request rate, error rate, latency (RED), saturation

### Tracing
- OpenTelemetry SDK in each service
- Traces exported to Jaeger (deployed in cluster)
- Distributed trace propagation via W3C TraceContext headers
- Service dependency map generation

### Alerting
- PrometheusRule CRDs for alerting rules
- PagerDuty/Slack integration via Alertmanager
- Runbooks in `docs/runbooks/`

## ETL & Batch Jobs

### Legacy cron ETL (`etl/`)
Five Python scripts in `etl/scripts/` run from system cron (`etl/crontab`, via `etl/run.sh`) on a single host:

| Script | Schedule (UTC) | Job |
|--------|----------------|-----|
| `analytics_daily.py` | daily 02:00 | Aggregate SQS/DynamoDB events to S3 and PostgreSQL |
| `storage_cleanup_daily.py` | daily 02:30 | Quarantine S3 objects with no DynamoDB metadata |
| `audit_archive_weekly.py` | Sunday 03:00 | Archive audit events older than 90 days to S3 Glacier |
| `search_reindex_weekly.py` | Sunday 04:00 | Rebuild MeiliSearch indexes from document- and file-service |
| `user_activity_daily.py` | daily 05:00 | Per-user activity reports for admin-service |

There is no Airflow or Spark code in the repo yet; `etl/ETL_UPGRADE_GUIDE.md` describes the planned move to Airflow.

### Usage rollup batch
`make batch-usage-rollup` runs the nightly usage-rollup job locally; see `docs/BATCH-USAGE-ROLLUP.md`.

## Security

### Application Security
- OWASP Top 10 compliance per service
- Input validation and sanitization
- CORS configuration per-service
- Content Security Policy headers
- Rate limiting at API Gateway
- SQL injection prevention (parameterized queries)

### Infrastructure Security
- Pod security standards (restricted)
- Network policies (default deny)
- Secret management via Kubernetes Secrets + AWS Secrets Manager
- Container image scanning (ECR scan-on-push)
- IRSA (IAM Roles for Service Accounts) - no long-lived credentials in pods

### DevSecOps
- SAST scanning in CI (language-specific linters + Semgrep)
- Dependency auditing (Dependabot, cargo-audit, pip-audit, npm audit)
- Container scanning (Trivy)
- Network policies in `security/policies/` (default deny, DNS, namespace egress) and Trivy config in `security/scanning/`

### Security test harnesses (`security/`)
- `security/dast/`: DAST probe suite with a recorded baseline and route-coverage gate (`make dast-scan`, `make dast-coverage`, workflow `dast-scan.yml`).
- `security/equivalence/`: secure-refactor equivalence gate that records a before-state and proves a refactor keeps behavior while closing a finding (`make eq-gate`, workflow `equivalence-gate.yml`).
- `security/deps/`: JVM dependency CVE blast-radius inventory and gate (`make deps-inventory`, `make deps-gate`, workflow `deps-remediation.yml`).

## Cost Optimization
- Single RDS instance (database per tenant) instead of per-service database servers
- DynamoDB on-demand billing
- Spot node group; idle tenants scale to zero and expired tenants are reaped (`demo-platform/reaper/`)
- `scripts/teardown-cluster.sh` removes the cluster when not in use, draining load balancers first so none are left billing (see `AGENTS.md`)

## Monorepo Structure

```
otterdrive/
├── ARCHITECTURE.md                # This file
├── README.md                      # Project overview and quick start
├── AGENTS.md                      # Fork, tenant and deploy rules for agents
├── docker-compose.yml             # Core services and frontends
├── docker-compose.infra.yml       # Postgres, Redis, LocalStack, MeiliSearch, observability
├── docker-compose.procs.yml       # legacy-billing + billing-service parity stack
├── docker-compose.insurance.yml   # Oracle Commission Pay fixture
├── Makefile                       # Build, test, deploy and harness targets (make help)
├── .github/workflows/             # ci, docker-build, cd-tenant, mirror-demo, security-scan,
│                                  # dast-scan, equivalence-gate, deps-remediation,
│                                  # procs-parity, sast-auto-remediate
├── services/
│   ├── api-gateway/               # Go / Chi
│   ├── auth-service/              # Java 17 / Spring Boot 3.2
│   ├── file-service/              # Rust / Actix-Web 4
│   ├── document-service/          # Python / FastAPI
│   ├── collab-service/            # Node.js / Express + Socket.io + Yjs
│   ├── notification-service/      # Kotlin / Ktor
│   ├── search-service/            # Python / Flask
│   ├── analytics-service/         # Scala 3 / Akka HTTP
│   ├── admin-service/             # Ruby / Rails 7.1
│   ├── audit-service/             # C# / ASP.NET 8
│   ├── report-service/            # Java 8 / Spring Boot 2.5 (legacy)
│   ├── legacy-billing/            # Flask + PostgreSQL stored procedures (fixture)
│   ├── billing-service/           # FastAPI extraction target (fixture)
│   ├── legacy-portal/             # Java 11 / Spring Boot 2.7 monolith (fixture)
│   └── industry-solutions/
│       └── insurance/             # Oracle PL/SQL Commission Pay (fixture)
├── frontend/
│   ├── client-app/                # React + Vite web app, Capacitor mobile, Electron desktop
│   └── admin-dashboard/           # Angular 17
├── clients/
│   └── windows-desktop/           # .NET Framework 4.8 WPF client
├── infrastructure/
│   ├── terraform/                 # App AWS resources (storage, database, cache, messaging, ...)
│   ├── helm/                      # Charts for the 11 core services + web-app + admin-dashboard
│   └── k8s/                       # Namespace, ResourceQuota, LimitRange
├── platform/terraform/            # VPC, EKS, ECR
├── demo-platform/                 # Multi-tenant demo control plane (dashboard, runner, reaper)
├── shared/                        # proto, openapi, events (JSON Schema)
├── observability/                 # grafana, prometheus, jaeger, otel, logging
├── security/                      # dast, equivalence, deps harnesses; policies; scanning
├── procs/                         # Stored-procedure scenarios, transcripts, rules, harness
├── etl/                           # Legacy cron ETL scripts
├── scripts/                       # Deploy, tenant, bug-injection, seed and init scripts
├── testdata/                      # Generated and seed test data
├── tests/                         # Black-box API flow and contract tests
└── docs/                          # Architecture diagrams, runbooks, multi-tenant plan, labs, BDD
```
