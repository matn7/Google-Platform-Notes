# Google Cloud Professional Cloud Developer — Revision Cheat Sheet

> Active-recall guide for an experienced Java / Spring Boot developer. Focus: choosing the right GCP service, explaining the mechanism, and recognizing exam traps.

This guide consolidates the eight-week practice series (Q1–200). Weeks 2–8 retain the original question numbers; Week 1 is a thematic review because not all its original question wording is available in this conversation. The separate general-GCP 200-question notes are used for supplementary concepts at the end. This is a revision aid, not an official exam question bank or a full documentation audit.

## How to replay the material

1. Cover the right column; answer the keyword out loud in 20–40 seconds.
2. Compare with the memory phrase. Name the **GCP service + concrete setting + trade-off**.
3. Mark each item: 🟢 recall without help; 🟡 incomplete; 🔴 cannot explain.
4. Revisit yellow/red items after 1, 3 and 7 days. Finish with the scenarios in Week 8.

**Answer template:** Requirement → service/pattern → concrete configuration → failure handling → validation.

## 30-second service selection

| Exam keyword                                  | Think of                                       |
|-----------------------------------------------|------------------------------------------------|
| Stateless HTTP API; bursty traffic            | Cloud Run; concurrency, min/max instances      |
| Custom Kubernetes networking/operators        | GKE; consider Autopilot vs Standard            |
| Legacy OS-dependent workload                  | Compute Engine                                 |
| Finite parallel batch execution               | Cloud Run jobs                                 |
| Event-triggered function                      | Cloud Run functions                            |
| Relational OLTP                               | Cloud SQL                                      |
| Globally distributed strongly consistent OLTP | Spanner                                        |
| Flexible document model / real-time listeners | Firestore                                      |
| Massive key-based/ time-series access         | Bigtable                                       |
| OLAP / SQL analytics                          | BigQuery                                       |
| Object/file upload                            | Cloud Storage; signed URL                      |
| One event, many independent consumers         | Pub/Sub                                        |
| One scheduled/rate-limited HTTP task          | Cloud Tasks                                    |
| Route cloud events to a destination           | Eventarc                                       |
| Coordinate API calls and explicit steps       | Workflows                                      |
| Transform streaming/batch data                | Dataflow                                       |
| Runtime Google API identity                   | Service account + ADC                          |
| External workload without key                 | Workload Identity Federation                   |
| Third-party API key                           | Secret Manager                                 |
| Build / image storage / promotion             | Cloud Build / Artifact Registry / Cloud Deploy |
| Block untrusted deployments                   | Binary Authorization                           |
| Logs / numeric signals / request path         | Logging / Monitoring / Trace                   |
| Managed foundation model                      | Gemini on Vertex AI                            |
| Answers based on changing internal documents  | RAG                                            |

---

## Week 1 — Compute Services & Architecture

### Compute and scaling (thematic review)

| Exam keyword                                                   | Think of                                                                                                             |
|----------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------|
| Cloud Run vs GKE vs functions vs App Engine (Q1)               | Cloud Run: managed containers; GKE: Kubernetes control; functions: event handlers; App Engine: managed app platform. |
| Migrate 15 stateless GKE services to Cloud Run (Q21 follow-up) | Good fit if no Kubernetes-only needs; validate networking, execution limits, background work, scaling and cost.      |
| Compute Engine                                                 | VM-level control; higher maintenance, patching and operating effort.                                                 |
| Cloud Run service vs job vs worker pool                        | Service handles requests; job runs to completion; worker pool handles persistent non-HTTP workers.                   |
| Cloud Run container contract                                   | Listen on provided PORT, stateless instances, graceful shutdown, ephemeral writable filesystem.                      |
| Cold start                                                     | JVM startup, image size, init work, min instances; warm capacity reduces but does not eliminate cold starts.         |
| Request concurrency                                            | Requests per instance; tune with CPU, memory, threads, DB pool and latency measurements.                             |
| Max instances                                                  | Bound scaling pressure on dependencies; queue or reject excess load gracefully.                                      |
| Health checks                                                  | Startup checks initialization; liveness detects unhealthy process; Kubernetes readiness controls serving.            |
| GKE Standard vs Autopilot                                      | Standard: more node control; Autopilot: more managed infrastructure.                                                 |
| HPA vs cluster autoscaling                                     | HPA changes pod count; cluster autoscaler changes node capacity.                                                     |
| Resource requests vs limits                                    | Requests inform scheduling and HPA utilization; limits restrict resources (CPU throttling/OOM risk).                 |
| Stateless horizontal scaling                                   | Externalize sessions/state; use shared storage/cache; no dependency on instance locality.                            |
| Regional vs multi-region                                       | Regional handles zonal failures depending on service configuration; multi-region design addresses regional failures. |
| Synchronous vs asynchronous                                    | Immediate response vs decoupled buffering and eventual consistency.                                                  |
| Resilient service                                              | Timeouts, bounded retries, jitter, circuit breaker, bulkhead, idempotency.                                           |
| Architecture decision                                          | Start from requirements, then pick the least operationally complex service that meets them.                          |

---

## Week 2 — Security, IAM & Application Authentication (Q26–50)

### 2.1 IAM & service accounts

| Q  | Exam keyword                      | Think of                                                                                                                                 |
|----|-----------------------------------|------------------------------------------------------------------------------------------------------------------------------------------|
| 26 | Authentication vs authorization   | Who are you? vs what may you do? HTTP usually 401 vs 403.                                                                                |
| 27 | Least privilege on Cloud Run      | Dedicated runtime service account; narrowly scoped IAM roles on required resources. Spring Security handles app-level access separately. |
| 28 | Service account vs user account   | Workload identity, not a permission or a machine; IAM roles grant it access.                                                             |
| 29 | Basic / predefined / custom roles | Owner/Editor/Viewer are broad; predefined service roles first; custom only for unmet permission needs.                                   |
| 30 | ADC                               | Credential discovery: environment → local ADC file → attached workload identity; no JSON key in production.                              |

### 2.2 Workload identity & service authentication

| Q  | Exam keyword                     | Think of                                                                                                                   |
|----|----------------------------------|----------------------------------------------------------------------------------------------------------------------------|
| 31 | Cloud Run → Pub/Sub              | Attach runtime service account; grant Publisher on topic; Java client uses ADC.                                            |
| 32 | Workload Identity Federation     | Exchange trusted external identity for short-lived Google credentials; avoid long-lived keys.                              |
| 33 | Private Cloud Run → Cloud Run    | Caller SA + target `roles/run.invoker` + ID token whose audience is target service URL (or configured audience).           |
| 34 | IAM vs application authorization | IAM controls cloud resource/invocation access; business code controls user/tenant/resource permissions.                    |
| 35 | GKE → BigQuery                   | Workload Identity Federation for GKE; Kubernetes SA mapped or granted access; narrowly scoped dataset and job permissions. |

### 2.3 Secrets & sensitive configuration

| Q  | Exam keyword                | Think of                                                                                                                                 |
|----|-----------------------------|------------------------------------------------------------------------------------------------------------------------------------------|
| 36 | Secret Manager              | Central secrets, versions, IAM, auditing; avoid source code and plaintext deployment configuration.                                      |
| 37 | Spring Boot integration     | Fetch via Secret Manager client/ADC, Spring integration, or Cloud Run secret injection; grant accessor per secret.                       |
| 38 | Env vars vs mounted secrets | Env var resolved at instance startup; mounted secret files can expose new versions on read if tracking latest. App must reload safely.   |
| 39 | Secret rotation             | Create new version, overlap credentials, validate, switch/reload or deploy revision, retire old credential.                              |
| 40 | Token logged accidentally   | Revoke/rotate first; restrict exposure, investigate audit evidence, remediate logging/redaction; handle retention under incident policy. |

### 2.4 Networking & API security

| Q  | Exam keyword                 | Think of                                                                                                                    |
|----|------------------------------|-----------------------------------------------------------------------------------------------------------------------------|
| 41 | Public vs private Cloud Run  | Network reachability (ingress) and authentication (IAM) are separate; an internet-reachable endpoint can still require IAM. |
| 42 | Authorized internal invokers | Restrict ingress as required; remove public invocation; grant target Invoker to caller SA; send ID token.                   |
| 43 | Ingress vs egress vs IAM     | Where traffic comes from / where it goes / which identity can act.                                                          |
| 44 | Private database             | Direct VPC egress or Serverless VPC Access + private IP route; Cloud SQL connector for secure DB connectivity.              |
| 45 | HTTPS / OAuth / OIDC / JWT   | TLS encrypts; OAuth delegates access; OIDC authenticates; JWT is a token format.                                            |

### 2.5 Follow-up challenges

| Q  | Exam keyword                     | Think of                                                                                                                |
|----|----------------------------------|-------------------------------------------------------------------------------------------------------------------------|
| 46 | Editor → Pub/Sub least privilege | Remove broad Editor; grant `roles/pubsub.publisher` on required topic to runtime SA.                                    |
| 47 | Local downloaded SA key          | Leaked private key = impersonation risk; use local ADC or SA impersonation, federation for external workloads.          |
| 48 | Service-to-service HTTP          | Google-signed ID token + target Invoker + authenticated HTTPS; mTLS not the default Cloud Run IAM mechanism.            |
| 49 | Third-party rotating API key     | Separate secrets per environment; restrict access; version, rotate, reload, audit; never log key.                       |
| 50 | GKE Storage 403                  | Identify effective principal, check federation/KSA, bucket permissions and policy, audit logs; fix minimum permissions. |

**Memory traps:** ADC finds credentials; IAM grants permissions; Secret Manager stores secrets. These solve different problems. A Cloud SQL connector does not create a VPC route. ID token for Cloud Run invocation; access token for Google API calls.

---

## Week 3 — Databases, Storage & Data Consistency (Q51–75)

### 3.1 Database selection

| Q  | Exam keyword                                    | Think of                                                                                            |
|----|-------------------------------------------------|-----------------------------------------------------------------------------------------------------|
| 51 | SQL / Firestore / Spanner / Bigtable / BigQuery | Relational OLTP / document / distributed relational / wide-column key access / analytics.           |
| 52 | Order management                                | Cloud SQL + relational constraints + ACID; Spanner if scale/global consistency requires it.         |
| 53 | Firestore over SQL                              | Flexible documents, realtime, serverless scaling; Firestore does support ACID transactions.         |
| 54 | Spanner over SQL                                | Horizontal scale, strongly consistent distributed transactions, regional resilience as configured.  |
| 55 | BigQuery ≠ OLTP                                 | Columnar analytical scans; not the usual choice for interactive row-level transactional processing. |

### 3.2 Cloud SQL & connection management

| Q  | Exam keyword                | Think of                                                                                                              |
|----|-----------------------------|-----------------------------------------------------------------------------------------------------------------------|
| 56 | Cloud Run → Cloud SQL       | Java connector or supported integration, runtime SA Cloud SQL Client, DB authentication, private routing if needed.   |
| 57 | HikariCP                    | Reusable bounded pool per instance; multiply pool size by instance count; configure timeouts.                         |
| 58 | Connection exhaustion       | Cap maximum instances/pool size, tune concurrency, shorten transactions, consider compatible pooling and DB capacity. |
| 59 | HA / replicas / backups     | HA: failover; read replica: async read offload; backup/PITR: recover previous state.                                  |
| 60 | Zero-downtime schema change | Expand → deploy compatible code → backfill → switch → contract. Use Flyway/Liquibase to execute migrations.           |

### 3.3 Firestore, Spanner & modeling

| Q  | Exam keyword                   | Think of                                                                                                              |
|----|--------------------------------|-----------------------------------------------------------------------------------------------------------------------|
| 61 | Document vs relational         | Documents and denormalization vs tables, joins, schema and constraints; Bigtable is wide-column, not document.        |
| 62 | Firestore transaction vs batch | Transaction reads + writes with conflict retries; batch atomically writes without read-dependent logic.               |
| 63 | Millions of Firestore users    | Query-driven documents/subcollections; dispersed IDs, targeted indexes, avoid giant/hot shared documents.             |
| 64 | Spanner consistency            | Strong consistency, ACID distributed transactions, externally consistent serializable transactions.                   |
| 65 | Hotspots                       | Skewed keys/indexes and concentrated writes; distribute keys, shard counters, inspect Key Visualizer where supported. |

### 3.4 Cloud Storage & BigQuery

| Q  | Exam keyword       | Think of                                                                                                                                      |
|----|--------------------|-----------------------------------------------------------------------------------------------------------------------------------------------|
| 66 | Storage classes    | Standard frequent; Nearline occasional; Coldline rare; Archive long-term. Consider retrieval fees/minimum duration.                           |
| 67 | Signed URLs        | Time-limited bearer URL for a specific object/method; private bucket stays private.                                                           |
| 68 | Direct upload      | Authenticate/authorize caller; generate short-lived signed PUT or resumable upload session; enforce constraints and validate uploaded object. |
| 69 | Events → BigQuery  | Pub/Sub → BigQuery subscription for direct ingestion, or Dataflow for transforms/windowing.                                                   |
| 70 | Streaming vs batch | Low latency continuous ingestion vs periodic bulk loads; choose based on freshness, throughput and cost.                                      |

### 3.5 Follow-up challenges

| Q  | Exam keyword                  | Think of                                                                                                               |
|----|-------------------------------|------------------------------------------------------------------------------------------------------------------------|
| 71 | DB commit + Pub/Sub failure   | Transactional outbox: business row and event in one DB transaction; relay retries publication; dedupe downstream.      |
| 72 | Firestore query latency/cost  | Inspect query execution/indexes, reads, broad scans, offsets and hotspots; use pagination and query-driven model.      |
| 73 | Globally consistent OLTP      | Spanner; compare latency, region configuration, relational needs and cost against Cloud SQL alternatives.              |
| 74 | Large Cloud Storage object    | Stream or use ranged reads; bounded buffers, co-locate compute/storage; signed URL for direct transfer if appropriate. |
| 75 | Cloud SQL + analytical events | Keep business transaction path short; outbox → Pub/Sub → BigQuery/Dataflow asynchronously.                             |

**Memory trap:** Outbox solves missing publication; inbox/idempotency solves duplicate processing. A read replica is not a backup or automatic HA standby.

---

## Week 4 — Event-Driven Systems & Distributed Processing (Q76–100)

### 4.1 Pub/Sub fundamentals

| Q  | Exam keyword          | Think of                                                                                                            |
|----|-----------------------|---------------------------------------------------------------------------------------------------------------------|
| 76 | Topic vs subscription | Publish to topic; independent subscriptions each receive events; consumers on same subscription share work.         |
| 77 | Push vs pull          | Pub/Sub invokes HTTPS endpoint vs subscriber pulls with flow control; publisher does not push directly to consumer. |
| 78 | Delivery guarantee    | Default at-least-once, unordered; design idempotent consumer; optional exactly-once pull delivery.                  |
| 79 | Ack deadline          | Subscriber must ack/extend before deadline; expiration can trigger redelivery; not producer timeout.                |
| 80 | Retention             | Message retention controls replay/backlog lifetime; subscription expiry controls inactive subscription lifetime.    |

### 4.2 Reliability & failure handling

| Q  | Exam keyword                      | Think of                                                                                                                    |
|----|-----------------------------------|-----------------------------------------------------------------------------------------------------------------------------|
| 81 | Retry with backoff                | Subscription retry policy and/or bounded application retries; exponential backoff + jitter; avoid multiplying retry layers. |
| 82 | Dead-letter topic                 | Forward repeatedly failing events after configured attempts (best effort); monitor and safely replay after fix.             |
| 83 | Spring Boot idempotency           | Event ID + unique processed_events constraint; dedupe and business write in same SQL transaction; ack after commit.         |
| 84 | Crash after processing before ack | Pub/Sub may redeliver; detect committed event ID; skip side effect, ack safely.                                             |
| 85 | Poison messages                   | Validate schema; distinguish transient/permanent failures; DLQ + alert + remediation.                                       |

### 4.3 Ordering, throughput & scaling

| Q  | Exam keyword                        | Think of                                                                                                                                |
|----|-------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------|
| 86 | Ordering                            | Enable message ordering; same ordering key and publishing region; per-key ordering, not global/Kafka offsets.                           |
| 87 | Consumer scaling                    | Parallel consumers on subscription, batching, flow control, scale on backlog/age and throughput; no Kafka partition-count rule.         |
| 88 | Backpressure                        | Bound in-flight messages/bytes and executor; backlog absorbs load; protect dependencies with rate limits/bulkheads.                     |
| 89 | Backlog & latency metrics           | Oldest unacked message age, undelivered/unacked count, ack latency, handler duration and DLQ volume.                                    |
| 90 | Exactly-once delivery vs processing | Pull feature with regional scope protects acknowledged delivery; publisher duplicates and external side effects still need idempotency. |

### 4.4 Cloud Tasks, Eventarc & Workflows

| Q  | Exam keyword                  | Think of                                                                                                |
|----|-------------------------------|---------------------------------------------------------------------------------------------------------|
| 91 | Cloud Tasks vs Pub/Sub        | Explicit HTTP job, scheduled time, dispatch rate/retry control vs event fan-out and decoupling.         |
| 92 | Eventarc                      | Route CloudEvents from supported sources to supported destinations; filter by event attributes.         |
| 93 | Workflows                     | Managed orchestration of API steps, conditions, parallel branches, retries and compensation; not CI/CD. |
| 94 | Delayed task                  | Set task schedule time; configure queue rate/retry policies; authenticate HTTP target with OIDC.        |
| 95 | Orchestration vs choreography | Central coordinator controls steps vs services react to events; trade-off visibility vs coupling.       |

### 4.5 Follow-up challenges

| Q   | Exam keyword                   | Think of                                                                                                           |
|-----|--------------------------------|--------------------------------------------------------------------------------------------------------------------|
| 96  | Duplicate payment              | Durable business payment ID + DB uniqueness + payment provider idempotency key + reconciliation.                   |
| 97  | Out-of-order balances          | Ordering key per account; sequence/version checks; atomic update or commutative ledger; handle gaps.               |
| 98  | Backlog after outage           | Restore DB; bounded draining, flow control, gradually scale, monitor age/retention and errors; avoid overload.     |
| 99  | Payment / inventory / shipment | Saga for business consistency; Workflows for orchestration or events for choreography; outbox for reliable events. |
| 100 | Slow Pub/Sub push handler      | Short bounded work; adjust both delivery/request limits if appropriate; durably hand off long jobs before ack.     |

**Memory trap:** Pub/Sub is not Kafka. Ordering keys are not partitions; do not model consumer scaling around partition count. A successful ack does not make an external payment exactly once.

---

## Week 5 — CI/CD, Containers & Deployment Strategies (Q101–125)

### 5.1 Containerization & Java runtime

| Q   | Exam keyword             | Think of                                                                                                        |
|-----|--------------------------|-----------------------------------------------------------------------------------------------------------------|
| 101 | Spring Boot on Cloud Run | Stateless, PORT, small trusted image, non-root, fast startup, graceful shutdown, external config.               |
| 102 | Multi-stage Docker build | Build JAR with full JDK/Maven in builder; copy only runtime artifact into final image.                          |
| 103 | Size/startup/security    | Slim runtime, layered JAR, dependency pruning, measure startup, non-root, scan and patch base image.            |
| 104 | Dockerfile vs Buildpacks | Manual image control vs automated opinionated source-to-container build; both need security checks.             |
| 105 | JVM memory and GC        | Container-aware heap cap (-Xmx or MaxRAMPercentage); reserve native/non-heap headroom; load test GC and memory. |

### 5.2 Cloud Build & Artifact Registry

| Q   | Exam keyword                       | Think of                                                                                                    |
|-----|------------------------------------|-------------------------------------------------------------------------------------------------------------|
| 106 | Cloud Build                        | Managed execution of build steps/triggers: compile, test, scan, build/push and optionally deploy.           |
| 107 | Spring pipeline                    | Commit → tests → build image → scan → Artifact Registry → stage → verify → promote same digest.             |
| 108 | Artifact Registry                  | Private repository, scoped reader/writer IAM, immutable digest, cleanup policy and vulnerability scanning.  |
| 109 | Caching                            | Cache Maven/Gradle dependencies and Docker layers explicitly; parallelize independent work.                 |
| 110 | Block vulnerable/unapproved images | Scan using Artifact Analysis, enforce attestation/policy with Binary Authorization; protect deployment IAM. |

### 5.3 Deployment strategies

| Q   | Exam keyword                  | Think of                                                                                                         |
|-----|-------------------------------|------------------------------------------------------------------------------------------------------------------|
| 111 | Rolling / blue-green / canary | Replace gradually / switch between versions / small traffic sample then expand.                                  |
| 112 | Cloud Run splitting           | Percentages target immutable revisions, not individual instances; redirect traffic to rollback.                  |
| 113 | Canary API                    | Deploy revision with no traffic, smoke test, send small percentage, compare p95/errors/SLO, promote or rollback. |
| 114 | Code vs schema rollback       | Code traffic rollback is fast; data changes may be irreversible; ensure backward-compatible migrations.          |
| 115 | Breaking change protection    | Expand-contract DB/API; contract tests, no-traffic validation, progressive delivery, rollback.                   |

### 5.4 Testing & environments

| Q   | Exam keyword          | Think of                                                                                                                 |
|-----|-----------------------|--------------------------------------------------------------------------------------------------------------------------|
| 116 | CI/CD tests           | Unit, integration, contract, acceptance, smoke; static analysis, dependency/image scans; performance at suitable gate.   |
| 117 | GCP integration tests | Testcontainers for DB; supported emulators for Pub/Sub/Storage where appropriate; verify real IAM/networking in staging. |
| 118 | Environment config    | Spring profiles/external config; separate projects/identities/secrets; same artifact promoted across environments.       |
| 119 | Terraform             | Declarative/version-controlled infra; plan review, apply, protected remote state and environment isolation.              |
| 120 | Production approvals  | Cloud Deploy approval gates (or equivalent), dedicated deployer SA, restricted prod IAM and audit trail.                 |

### 5.5 Follow-up challenges

| Q   | Exam keyword              | Think of                                                                                                                |
|-----|---------------------------|-------------------------------------------------------------------------------------------------------------------------|
| 121 | Slow 25-minute build      | Inspect step timings; cache dependencies/layers, parallelize, right-size workers; keep required gates.                  |
| 122 | New revision 20% HTTP 500 | Compare errors by revision; halt rollout, route traffic to known-good revision, inspect traces/logs, fix and test.      |
| 123 | Incompatible schema       | Expand-contract, backward-compatible code, staged backfill; migration tools alone do not ensure zero downtime.          |
| 124 | Critical deployed CVE     | Find affected image digest/deployments, assess exposure, patch/rebuild/scan/attest and roll out; enforce future policy. |
| 125 | 30 microservices          | Reusable pipeline templates; independent triggers, same artifact promotion, shared security/testing standards.          |

**Memory trap:** Artifact Registry stores; Artifact Analysis scans; Binary Authorization enforces trust; Cloud Deploy manages release promotion.

---

## Week 6 — Observability, Performance & Reliability (Q126–150)

### 6.1 Logging & monitoring

| Q   | Exam keyword            | Think of                                                                                                      |
|-----|-------------------------|---------------------------------------------------------------------------------------------------------------|
| 126 | Logs / metrics / traces | Discrete events / time series / end-to-end span relationships.                                                |
| 127 | Structured JSON         | SLF4J + JSON-capable backend/encoder; stdout/stderr; fields severity, message, trace, request ID; no secrets. |
| 128 | Correlation             | Propagate same trace context across services; include trace ID in structured logs.                            |
| 129 | Log-based metrics       | Extract counts/distributions from matching logs, e.g. HTTP errors; avoid high-cardinality labels.             |
| 130 | Health dashboard        | Golden signals (latency, traffic, errors, saturation); JVM/GC/thread/DB pool and dependency metrics.          |

### 6.2 Distributed tracing & OpenTelemetry

| Q   | Exam keyword              | Think of                                                                                                       |
|-----|---------------------------|----------------------------------------------------------------------------------------------------------------|
| 131 | Distributed trace         | One trace across operations; spans describe individual operations and their timing/relationships.              |
| 132 | Spring + OpenTelemetry    | OTel Java agent or Micrometer Tracing/OTel bridge, exporter or collector, consistent resource attributes.      |
| 133 | Trace ID vs span ID       | Same trace ID for related work; unique span ID per operation, not per microservice; W3C traceparent.           |
| 134 | Cloud Run → Pub/Sub → GKE | Propagate context in message attributes; instrument publish/consume; connect spans/links; view in Cloud Trace. |
| 135 | High end-to-end latency   | Use traces and metrics to isolate network, queue time, cold start, pool waits, DB/external API latency.        |

### 6.3 SLI, SLO & reliability

| Q   | Exam keyword                            | Think of                                                                                                    |
|-----|-----------------------------------------|-------------------------------------------------------------------------------------------------------------|
| 136 | SLI / SLO / SLA                         | Measured indicator / target over window / contractual commitment and consequences.                          |
| 137 | API SLO                                 | Good requests / eligible requests; latency threshold and availability target; specify measurement window.   |
| 138 | Error budget                            | 1 − SLO; consume with bad events; pause risky changes if budget exhausted, prioritize reliability.          |
| 139 | Alert fatigue                           | Alert on user impact/SLO burn, sustained meaningful symptoms; dedupe, route to owners, actionable runbooks. |
| 140 | Availability / reliability / resilience | Accessible / works correctly over time / withstands and recovers from failures.                             |

### 6.4 Performance & cost

| Q   | Exam keyword          | Think of                                                                                                                                    |
|-----|-----------------------|---------------------------------------------------------------------------------------------------------------------------------------------|
| 141 | Java high CPU         | Cloud Monitoring + CPU profiling/JFR + thread dump; inspect GC, hot methods, concurrency; jmap is heap-focused.                             |
| 142 | Memory leak / GC      | Compare heap after GC, GC logs, native memory; heap dump on OOM where feasible, MAT dominators/retained paths; JFR for runtime evidence.    |
| 143 | Cloud Run tuning      | Concurrency affects per-instance work; CPU affects capacity; min warms; max protects dependencies; cost depends on billing and utilization. |
| 144 | Pub/Sub cost          | Batch publish/ack where supported, efficient workers, sensible retention, same-region processing, flow control.                             |
| 145 | Cloud Run vs GKE cost | Compare idle/bursty vs sustained utilization, billing mode, cluster operations and requirements; neither always cheaper.                    |

### 6.5 Follow-up challenges

| Q   | Exam keyword                  | Think of                                                                                                                   |
|-----|-------------------------------|----------------------------------------------------------------------------------------------------------------------------|
| 146 | Latency spike under traffic   | Trace slow paths; check concurrency, scaling/cold starts, CPU/memory, DB pool limits, downstream saturation.               |
| 147 | Normal CPU, user timeout      | Inspect tail latency, blocked threads, connection pools, queues, network, downstream timeouts and retry storms.            |
| 148 | Duplicate event observability | Log event ID, delivery attempt if available, processing duration, ack result, consumer/trace and dedupe outcome.           |
| 149 | Heap growth after release     | Compare revisions and post-GC growth; rollback if impact; inspect dumps/JFR, identify retention and verify fix under load. |
| 150 | Error budget nearly spent     | Freeze nonessential risky releases; prioritize remediation, capacity, runbooks and reliability verification.               |

**Memory trap:** CPU/memory normal does not imply healthy. Start with user-facing signals; inspect saturation and traces before increasing infrastructure.

---

## Week 7 — Generative AI, Developer Productivity & Advanced Architecture (Q151–175)

### 7.1 Gemini & Vertex AI

| Q    | Exam keyword                       | Think of                                                                                                                                      |
|------|------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------|
| 151  | Vertex AI                          | Managed AI platform; Spring Boot calls Gemini through Google Gen AI SDK or REST using Vertex AI and ADC.                                      |
| 151A | Support assistant                  | No GPU/model provisioning or training needed for managed Gemini; attach runtime SA with Vertex AI permissions.                                |
| 152  | Managed Gemini vs custom model     | Managed foundation model minimizes operations; custom training/deployment for specialized control/requirements.                               |
| 152A | 50k changing documents             | RAG updates knowledge by refreshing retrieval index, not daily retraining/fine-tuning.                                                        |
| 153  | Secure Gemini invocation           | Cloud Run runtime SA, ADC, narrowly scoped permissions (e.g. Vertex AI User where appropriate), no permanent key.                             |
| 153A | Gemini local works, production 403 | Local ADC user ≠ deployed runtime SA; inspect identity, target project/location, role/policy and enabled API.                                 |
| 154  | Model selection                    | Quality, latency, throughput, input/context/output needs, privacy/location and cost per successful task.                                      |
| 154A | 80% simple / 5% complex            | Model routing: cheaper fast model for simple tasks, higher-capability model for hard cases; evaluate quality and cost on representative data. |
| 155  | Config, quota and cost             | Externalize model/temperature/token limits; bounded rate/concurrency, retry transient errors, monitor latency/tokens/429/cost.                |

### 7.2 AI application architecture

| Q   | Exam keyword            | Think of                                                                                                                                          |
|-----|-------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------|
| 156 | RAG                     | Retrieve relevant authorized documents at inference time; ground prompt; cite evidence; no weight update required.                                |
| 157 | Java RAG REST API       | Ingest/chunk/embed/index docs; authenticate caller, retrieve ACL-filtered chunks, invoke Gemini, validate response and return citations.          |
| 158 | AI transient failures   | Timeout, bounded exponential backoff+jitter for retryable failures, circuit breaker, bulkhead/rate limiting, fallback.                            |
| 159 | Prompt injection        | Untrusted input/documents attempt to override instructions; isolate data, constrain tools, enforce authorization outside model, validate outputs. |
| 160 | Sensitive customer info | Minimize/redact/tokenize sensitive fields; least privilege, approved region/data controls, avoid logging prompts.                                 |

### 7.3 AI-assisted development & testing

| Q   | Exam keyword             | Think of                                                                                                 |
|-----|--------------------------|----------------------------------------------------------------------------------------------------------|
| 161 | Gemini Code Assist       | Generate/explain code and tests, propose refactors/debugging; review and verify suggestions.             |
| 162 | AI-generated code risks  | Incorrect logic, insecurity, hallucinated APIs/dependencies, licensing/privacy and maintainability.      |
| 163 | Validate generated tests | Independent expectations, boundary/negative cases, mutation/coverage review, real integration tests.     |
| 164 | AI performance advice    | Supply sanitized metrics/traces/profile; form hypothesis; reproduce, benchmark and compare before/after. |
| 165 | Engineering controls     | Human review, quality/security gates, tests, trusted dependencies, no sensitive prompts, ownership.      |

### 7.4 Advanced cloud architecture

| Q   | Exam keyword                  | Think of                                                                                                                        |
|-----|-------------------------------|---------------------------------------------------------------------------------------------------------------------------------|
| 166 | REST vs Pub/Sub vs Workflows  | Immediate response vs asynchronous fan-out vs explicit multi-step coordination.                                                 |
| 167 | Multi-tenant application      | Verified tenant identity, per-tenant authorization/data filtering, quotas; stronger isolation via separate resources if needed. |
| 168 | One vs multiple regions       | Cost/simplicity vs regional failover, routing, cross-region data replication and consistency complexity.                        |
| 169 | SQL + events + analytics + AI | Keep OLTP short; outbox → Pub/Sub → consumers/BigQuery; isolate AI latency/failures with async flow and circuit breakers.       |
| 170 | GKE vs Cloud Run vs hybrid    | Kubernetes-specific needs or persistent workers vs managed stateless services; compare SLOs/networking/cost before migration.   |

### 7.5 Follow-up challenges

| Q   | Exam keyword                  | Think of                                                                                                                            |
|-----|-------------------------------|-------------------------------------------------------------------------------------------------------------------------------------|
| 171 | AI overload / cost            | Route/cache safe equivalent requests, batch async where useful, cap tokens and concurrency, monitor quality/quotas.                 |
| 172 | AI document search            | Separate ingest/index and query paths; embeddings + vector search + ACL-filtered RAG service on Cloud Run.                          |
| 173 | AI code security flaw         | Human security review, SAST/SCA, secret/image scans, negative tests, deployment policy.                                             |
| 174 | Invalid generated JSON        | Request structured output/response schema where supported; parse and validate at runtime; bounded retry/fallback.                   |
| 175 | Sensitive financial documents | Approved privacy/location/retention, redaction, IAM, encryption, audit controls, output verification and human review where needed. |

**Memory trap:** RAG gives context, fine-tuning changes model behavior, training builds a model. RAG is not an authorization boundary and AI output is never automatically trustworthy.

---

## Week 8 — Mock Examination & Architecture Review (Q176–200)

### 8.1 Compute & scaling scenarios

| Q   | Exam keyword                           | Think of                                                                                                                       |
|-----|----------------------------------------|--------------------------------------------------------------------------------------------------------------------------------|
| 176 | Bursty API + predictable latency       | Cloud Run with min instances, tuned concurrency and max instances; benchmark cost/latency.                                     |
| 177 | Persistent workers + custom networking | GKE for Kubernetes-specific control; worker pools for compatible non-HTTP workers, jobs for finite tasks.                      |
| 178 | Frequent cold starts                   | Check min instances, bursts, revision rollouts, CPU/concurrency and startup duration; min capacity does not cover every spike. |
| 179 | Uneven GKE CPU                         | HPA metrics/targets, CPU requests, limits/throttling, autoscaling events and workload imbalance; load test changes.            |
| 180 | Thousands of requests + DB             | Set connection budget first; bound per-instance pool and max replicas; tune concurrency, monitor pool waits/load.              |

### 8.2 Security & data scenarios

| Q   | Exam keyword                    | Think of                                                                                                                         |
|-----|---------------------------------|----------------------------------------------------------------------------------------------------------------------------------|
| 181 | Cloud Run → SQL/Pub/Sub/Storage | Dedicated runtime SA; scoped Cloud SQL Client + DB permissions, Publisher on topic, required bucket object role; ADC.            |
| 182 | GKE → third-party API           | Federation + ADC to Secret Manager; secret versions, scoped accessor IAM, rotation, audit logs; external API uses actual secret. |
| 183 | Strong global transactions      | Spanner, with appropriate multi-region configuration; strong consistency, HA and horizontal scaling.                             |
| 184 | Large direct upload             | Backend authorizes object path; signed PUT or resumable upload session, short validity, private bucket, verify object.           |
| 185 | Event never published           | Transactional outbox + reliable relay; duplicates handled by downstream idempotency.                                             |

### 8.3 Event-driven processing scenarios

| Q   | Exam keyword                                  | Think of                                                                                                                              |
|-----|-----------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------|
| 186 | Duplicates, failures, backlog                 | Monitor age/errors/ack, diagnose downstream, idempotency, bounded flow/backoff, DLQ and safe autoscaling.                             |
| 187 | Three services, no distributed DB transaction | Saga with compensating actions; orchestration or choreography; outbox/inbox support reliable messaging.                               |
| 188 | Pub/Sub → BigQuery at scale                   | Direct BigQuery subscription for compatible events or Dataflow for transforms; batch writes/Storage Write API, dedupe, monitor costs. |
| 189 | Push processing exceeds timeout               | Durably hand off work to task/job/queue then ack; split into smaller steps; check both deadlines before increasing timeout.           |
| 190 | Exactly-once business effect                  | Stable business ID, atomic dedupe+local change, provider idempotency for external side effects, ack after durable success.            |

### 8.4 Deployment & observability scenarios

| Q   | Exam keyword                      | Think of                                                                                                                    |
|-----|-----------------------------------|-----------------------------------------------------------------------------------------------------------------------------|
| 191 | Latency regression, normal errors | Compare per-revision p95/p99 and SLO, traces/profiles, rollback traffic if impact, verify recovery.                         |
| 192 | Failed revision health checks     | Deploy no traffic, probe/smoke test, only promote healthy revision; keep last stable traffic target.                        |
| 193 | JVM OOM under load                | Check container limit vs heap/native, GC, concurrency; capture evidence when possible, tune and load test.                  |
| 194 | Standardize 20 services           | Shared OTel instrumentation, structured logging, trace propagation, common labels, Monitoring dashboards and SLO alerts.    |
| 195 | 99.95% API availability           | Define SLI/window, redundant app and DB, safe canary, dependency resilience, SLO burn alerts, incident runbooks and drills. |

### 8.5 Final architecture challenges

| Q   | Exam keyword                | Think of                                                                                                                                |
|-----|-----------------------------|-----------------------------------------------------------------------------------------------------------------------------------------|
| 196 | Scalable e-commerce         | Cloud Run stateless API → Cloud SQL OLTP + outbox → Pub/Sub workers → BigQuery analytics; secure identities/autoscaling/idempotency.    |
| 197 | Legacy on-prem migration    | Assess dependencies/data/SLO; rehost VM on Compute Engine if appropriate, validate/cut over/rollback, later refactor via strangler fig. |
| 198 | Multi-region event platform | Regional workers, resilient routing, deliberate Pub/Sub location policy, durable dedupe/state, tested regional failover and replay.     |
| 199 | 30 mixed-platform services  | Shared CI/CD templates, Artifact Registry, Cloud Deploy, policy/IAM, OTel dashboards, rightsizing; no wholesale migration.              |
| 200 | New cloud-native system     | Functional + SLO/RTO/RPO + traffic/data profile; choose managed services, threat model, scalability, telemetry, cost model, validation. |

---

## High-yield patterns — replay before the exam

### 1. Identity and network access

| Situation                    | Decision                                                                                               |
|------------------------------|--------------------------------------------------------------------------------------------------------|
| Local Java development       | `gcloud auth application-default login` or SA impersonation, as permitted.                             |
| Google-hosted runtime        | Attached identity or GKE workload federation; SDK ADC.                                                 |
| External CI/provider         | Workload Identity Federation; short-lived tokens.                                                      |
| Cloud Run service invocation | ID token for correct audience + Invoker on receiver; suitable ingress path.                            |
| Google Cloud API             | Access token via ADC + resource-scoped IAM.                                                            |
| Third-party secret           | Secret Manager, versions, revoke/rotate and audit.                                                     |
| HTTP 403 after deployment    | Check actual runtime principal, resource/project, role, policy and audit evidence; don't grant Editor. |

### 2. Reliable event processing

```text
Local SQL transaction: update business row + insert outbox event
          ↓ commit
Outbox relay → Pub/Sub → consumer
          ↓
Consumer SQL transaction: unique event ID + business update
          ↓ commit
Acknowledge message
```

- **Outbox:** avoids a commit-to-publish gap.
- **Inbox/deduplication:** avoids repeated local business side effects.
- **Saga:** multiple local transactions with compensations.
- **External payment:** provider idempotency key and reconciliation; DB uniqueness alone is insufficient.
- **DLQ:** isolate persistent failures, inspect and replay; never assume retry alone fixes invalid input.

### 3. Cloud Run and database sizing

```text
Maximum instances × maximum pool size ≤ available DB connection budget
```

Example: DB allows 200 connections; reserve 40 for administration/other services. With pool size 8, max instances ≈ 20 for this service (assuming no other revisions share that allocation). Account for deployment overlaps, other consumers and operational headroom; instance limits are not an absolute connection guarantee.

- Min instances address warm capacity; max instances protect dependencies.
- Concurrency controls request multiplexing, not JVM thread safety.
- Tail latency and pool wait times guide tuning; more replicas can worsen DB saturation.

### 4. Safe delivery

```text
Build once → test → scan → immutable image digest → attest
→ stage → deploy revision with no traffic → smoke test
→ canary → compare SLOs → promote or rollback
```

For schema changes: **expand → compatible app → migrate/backfill → switch → contract**.

### 5. Reliability and observability

| Keyword             | Memory phrase                                                    |
|---------------------|------------------------------------------------------------------|
| Golden signals      | Latency, traffic, errors, saturation.                            |
| RED                 | Rate, errors, duration (request-driven service).                 |
| USE                 | Utilization, saturation, errors (resource).                      |
| SLI / SLO / SLA     | Measurement / target / contract.                                 |
| 99.9% availability  | 0.1% bad-event budget; ~43.2 minutes over 30 days if time-based. |
| 99.95% availability | 0.05% budget; ~21.6 minutes over 30 days if time-based.          |
| RTO / RPO           | Time to recover / acceptable data loss interval.                 |
| JVM CPU / heap      | JFR & profiles / heap dump & MAT; inspect native memory too.     |
| Regional outage     | Multi-region compute + data + failover, not compute alone.       |

### 6. AI architecture

```text
Ingest docs → chunk → embed → vector index
User query → authenticate → retrieve authorized context
→ Gemini → validate → answer + evidence
```

- Model route by complexity, measure quality before switching.
- Token limits, quotas, timeouts, backpressure and budget monitoring.
- Restrict tools, authorize outside the model, treat input and output as untrusted.
- Runtime schema validation, not just CI/CD tests.

---

## Additional general GCP essentials

The separate general-GCP question bank covers networking, VM operations, resource governance and storage/security details that complement the developer series. Use this section when a question asks about the infrastructure surrounding the application.

| Exam keyword                                 | Think of                                                                                                       |
|----------------------------------------------|----------------------------------------------------------------------------------------------------------------|
| Organization → folders → projects            | Resource hierarchy; inherited IAM and organization policies.                                                   |
| Project vs billing account                   | Resource/API/IAM boundary vs payment; budgets alert, don't automatically stop spending.                        |
| VPC vs subnet                                | Global VPC network; regional subnet; plan non-overlapping CIDR.                                                |
| Shared VPC vs peering                        | Central host project networks for service projects vs connect independent networks; peering is non-transitive. |
| Cloud NAT vs Private Google Access           | Outbound internet for private workloads vs access to supported Google APIs without external IP.                |
| Cloud VPN vs Interconnect                    | Encrypted IPsec tunnels vs dedicated/partner connectivity; design redundant links.                             |
| Cloud Router                                 | Dynamic routing (BGP).                                                                                         |
| Cloud DNS                                    | Managed public/private DNS zones.                                                                              |
| Application vs Network Load Balancer         | Layer 7 HTTP(S) routing vs layer 4 transport traffic.                                                          |
| Cloud Armor vs IAP                           | Edge WAF/DDoS controls vs identity-based application access.                                                   |
| Cloud CDN                                    | Cache eligible content closer to clients.                                                                      |
| MIG                                          | Instance template + managed VM group; autoscaling, autohealing, rolling updates.                               |
| VM snapshot vs image                         | Disk backup vs reusable boot image.                                                                            |
| Spot VM                                      | Interruptible capacity for fault-tolerant work.                                                                |
| GKE deployment vs StatefulSet                | Replicated interchangeable pods vs stable identity/storage needs.                                              |
| PV/PVC                                       | Persistent volume vs workload's storage claim.                                                                 |
| Object vs block vs file storage              | Cloud Storage vs Persistent Disk vs Filestore.                                                                 |
| Storage versioning vs retention vs lifecycle | Keep generations / prevent premature deletion / automate transitions and deletion.                             |
| BigQuery partition vs cluster                | Filter partitions; cluster to reduce scanned blocks; select only needed columns.                               |
| Dataflow vs Dataproc                         | Managed Beam batch/stream pipelines vs managed Spark/Hadoop.                                                   |
| Memorystore                                  | Managed in-memory cache; don't treat cache as durable source of truth.                                         |
| Cloud KMS                                    | Managed cryptographic keys; CMEK offers customer-managed key controls.                                         |
| Cloud Audit Logs                             | Admin Activity, Data Access, System Event, Policy Denied; configure access/logging as required.                |
| Policy Troubleshooter                        | Explain effective IAM authorization; inspect denial and conditions.                                            |
| Security Command Center                      | Central security posture/findings.                                                                             |
| VPC Flow Logs                                | Sampled network flows; useful for connectivity diagnosis.                                                      |

---

## Priority replay checklist

These are recurring distinctions in your answers; prioritize them over familiar Java fundamentals.

- [ ] Explain ADC vs IAM vs Secret Manager and Cloud Run ID tokens without notes.
- [ ] Explain Pub/Sub ordering keys, acknowledgment, flow control, retries and exactly-once scope without using Kafka partition terminology.
- [ ] Distinguish outbox, inbox and saga, including the DB-to-event failure gap.
- [ ] Calculate a Cloud Run database connection budget and describe cold-start mitigation.
- [ ] Select Cloud Tasks vs Pub/Sub vs Eventarc vs Workflows from a scenario.
- [ ] Explain Firestore transactions, query/index costs and hotspot avoidance.
- [ ] Describe Artifact Analysis vs Binary Authorization vs Cloud Deploy.
- [ ] Define a user-facing SLI, SLO and error budget; diagnose p95 regression.
- [ ] Describe RAG, model routing, token/quota controls and prompt injection defense.
- [ ] Design multi-region recovery with RTO/RPO, data replication, deduplication and operational testing.

## Official documentation for verification

Selected references for the most error-prone details; product limits, model availability, pricing, and the exam guide can change.

- [Professional Cloud Developer certification](https://cloud.google.com/learn/certification/cloud-developer)
- [Google Cloud documentation](https://cloud.google.com/docs)
- [ADC credential discovery](https://docs.cloud.google.com/docs/authentication/application-default-credentials)
- [Pub/Sub subscription properties](https://docs.cloud.google.com/pubsub/docs/subscription-overview)
- [Pub/Sub exactly-once delivery](https://docs.cloud.google.com/pubsub/docs/exactly-once-delivery)
- [Cloud Run revisions and traffic](https://docs.cloud.google.com/run/docs/managing/revisions)

