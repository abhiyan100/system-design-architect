# Critical Aspects Taxonomy

The full menu of system-design dimensions. In Phase 1 you pick the **5–9 that actually drive this project** — not all of them. Each entry: what it is · when it's critical · standard approaches · search terms.

> Rule of thumb: an aspect is "critical" if getting it wrong forces a rewrite, not a patch.

---

## 1. Data model & storage
**What:** how data is shaped and where it lives.
**Critical when:** almost always — it's the hardest thing to change later.
**Standard approaches:** relational (Postgres/MySQL) · document (MongoDB/DynamoDB) · key-value (Redis) · wide-column (Cassandra/Scylla) · graph (Neo4j) · time-series (Timescale/InfluxDB) · search (Elastic/OpenSearch) · vector (pgvector/Pinecone/Qdrant). Often polyglot.
**Search terms:** `<domain> database schema design`, `<archetype> data model`, `postgres vs dynamodb <use case>`, `normalization vs denormalization <access pattern>`.

## 2. Consistency & transactions
**What:** what guarantees hold across reads/writes.
**Critical when:** money, inventory, bookings, anything where double-spend or lost-update is unacceptable.
**Standard approaches:** ACID transactions · eventual consistency · saga pattern (orchestration vs choreography) · outbox pattern · idempotency keys · optimistic vs pessimistic locking · CRDTs for collab.
**Search terms:** `idempotency key design`, `saga pattern microservices`, `transactional outbox`, `eventual consistency tradeoffs`, `optimistic locking <db>`.

## 3. Scaling & partitioning
**What:** how the system grows past one box.
**Critical when:** stated QPS/data volume exceeds a single node, or growth is expected.
**Standard approaches:** vertical first · read replicas · sharding (by tenant/hash/range) · CQRS · stateless app tier + horizontal scale · connection pooling.
**Search terms:** `database sharding strategy <db>`, `read replica lag handling`, `CQRS when to use`, `horizontal scaling <stack>`, `partition key design`.

## 4. Caching
**What:** avoiding recomputation/refetch.
**Critical when:** read-heavy, expensive queries, or strict latency targets.
**Standard approaches:** client/CDN · app-level (Redis/Memcached) · cache-aside vs read-through vs write-through · TTL + invalidation (tag-based, event-driven) · materialized views.
**Search terms:** `cache invalidation strategy`, `cache-aside vs write-through`, `CDN caching <content type>`, `redis caching patterns`.

## 5. Concurrency, queues & async work
**What:** doing work off the request path / decoupling producers from consumers.
**Critical when:** long-running tasks, spiky load, fan-out, decoupling services.
**Standard approaches:** task queues (Celery/Sidekiq/BullMQ) · message brokers (Kafka/RabbitMQ/SQS/NATS) · event-driven architecture · worker pools · backpressure · dead-letter queues · exactly-once vs at-least-once.
**Search terms:** `kafka vs rabbitmq vs sqs`, `at-least-once vs exactly-once delivery`, `dead letter queue design`, `backpressure handling`, `event-driven architecture <domain>`.

## 6. Real-time / push
**What:** server→client live updates.
**Critical when:** chat, collab editing, live dashboards, presence, notifications.
**Standard approaches:** WebSocket · SSE · long-poll · pub/sub fan-out (Redis pub/sub, Centrifugo, Pusher/Ably) · presence systems · message ordering & delivery guarantees.
**Search terms:** `websocket scaling fan-out`, `presence system design`, `message ordering guarantees chat`, `SSE vs websocket`, `pub sub at scale`.

## 7. API design & contracts
**What:** how clients talk to the system.
**Critical when:** any external/multi-client surface; hard to change once public.
**Standard approaches:** REST · GraphQL · gRPC · versioning strategy · pagination (cursor vs offset) · rate limiting · error contract · OpenAPI/proto schemas.
**Search terms:** `REST vs graphql vs grpc <use case>`, `api versioning strategy`, `cursor pagination design`, `api error response standard`, `rate limiting algorithm token bucket`.

## 8. AuthN / AuthZ & multi-tenancy
**What:** who you are, what you can do, tenant isolation.
**Critical when:** any user accounts; B2B/multi-tenant especially.
**Standard approaches:** sessions vs JWT · OAuth2/OIDC · RBAC vs ABAC vs ReBAC (Zanzibar-style) · tenant isolation (row-level vs schema vs DB-per-tenant) · API keys · SSO/SAML.
**Search terms:** `multi-tenant data isolation strategy`, `RBAC vs ABAC`, `google zanzibar authorization`, `jwt vs session tradeoffs`, `oauth2 flow <client type>`.

## 9. Reliability & fault tolerance
**What:** behaving well when things fail.
**Critical when:** uptime matters; external dependencies; distributed.
**Standard approaches:** retries with jitter/backoff · circuit breakers · timeouts everywhere · bulkheads · graceful degradation · idempotency · health checks · failover/replication.
**Search terms:** `retry with exponential backoff jitter`, `circuit breaker pattern`, `graceful degradation strategy`, `timeout budget distributed`, `failover design`.

## 10. Observability
**What:** knowing what the system is doing.
**Critical when:** anything beyond a toy; required before scaling.
**Standard approaches:** structured logs · metrics (RED/USE) · distributed tracing (OpenTelemetry) · SLO/SLI/error budgets · alerting · dashboards.
**Search terms:** `RED method metrics`, `opentelemetry tracing setup`, `SLO SLI error budget`, `structured logging best practices`.

## 11. Security
**What:** protecting data and the system.
**Critical when:** always; intensifies with PII/payments/health data.
**Standard approaches:** input validation · secrets management (Vault/KMS) · encryption at rest/in transit · rate limiting & WAF · least privilege · OWASP Top 10 · audit logging.
**Search terms:** `owasp top 10 <stack>`, `secrets management best practices`, `encryption at rest design`, `audit log design`, `<compliance> requirements architecture`.

## 12. Deployment, infra & runtime
**What:** where and how it runs.
**Critical when:** always, but depth scales with team/scale.
**Standard approaches:** serverless vs containers vs VMs · Kubernetes · PaaS (Vercel/Fly/Render) · CI/CD · blue-green/canary · IaC (Terraform/Pulumi) · multi-region.
**Search terms:** `serverless vs containers <workload>`, `blue green vs canary deploy`, `multi-region architecture`, `<paas> vs <paas> for <stack>`.

## 13. Data lifecycle & migrations
**What:** schema evolution, backups, retention, compliance deletion.
**Critical when:** long-lived data; regulated data.
**Standard approaches:** versioned migrations · zero-downtime schema changes (expand/contract) · backup/restore + RPO/RTO · retention policies · GDPR/CCPA deletion · soft deletes.
**Search terms:** `zero downtime database migration`, `expand contract migration pattern`, `RPO RTO backup strategy`, `gdpr data deletion architecture`.

## 14. Search & discovery
**What:** finding things.
**Critical when:** catalogs, content, large datasets, semantic retrieval.
**Standard approaches:** full-text (Elastic/OpenSearch/Postgres FTS/Meilisearch) · faceted search · vector/semantic search · hybrid search · ranking.
**Search terms:** `full text search <db> vs elasticsearch`, `hybrid search vector keyword`, `faceted search design`, `search ranking relevance`.

## 15. File / media handling
**What:** uploads, large blobs, streaming media.
**Critical when:** user uploads, images/video, documents.
**Standard approaches:** object storage (S3/R2/GCS) · presigned URLs · CDN delivery · image/video processing pipelines · chunked/resumable uploads · transcoding.
**Search terms:** `presigned url upload pattern`, `image processing pipeline architecture`, `resumable upload design`, `video transcoding pipeline`.

## 16. Cost & efficiency
**What:** unit economics of the architecture.
**Critical when:** tight budget, high volume, or VC-style scrutiny.
**Standard approaches:** cost-per-request modeling · egress awareness · storage tiering · autoscaling · spot/reserved capacity · choosing managed vs self-hosted.
**Search terms:** `cloud cost per request modeling`, `<service> pricing at scale`, `egress cost optimization`, `managed vs self hosted cost`.

---

### AI / ML-specific aspects (add when the project involves LLMs/ML)
- **Model serving & inference:** batching, GPU autoscaling, cold starts. Terms: `llm inference serving`, `gpu autoscaling inference`.
- **RAG / retrieval:** chunking, embeddings, vector store, reranking, eval. Terms: `rag chunking strategy`, `hybrid retrieval reranking`, `rag evaluation`.
- **Agents & orchestration:** tool calling, memory, multi-step, guardrails. Terms: `llm agent architecture`, `agent memory design`, `tool calling reliability`.
- **Prompt / context management:** caching, token budget, context windows. Terms: `prompt caching`, `context window management`.
- **Eval & safety:** offline/online eval, guardrails, PII redaction. Terms: `llm eval pipeline`, `llm guardrails`, `prompt injection defense`.
- **Cost/latency:** model routing, fallback, streaming. Terms: `llm cost optimization routing`, `model fallback strategy`.
