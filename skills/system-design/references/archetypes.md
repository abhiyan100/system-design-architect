# Project Archetypes

Map the project to one (or a blend) of these. Each archetype lists: **the critical aspects that actually matter** (the rest of the taxonomy is secondary), **canonical reference systems** to study, and the **key tradeoff** that defines the design.

Aspect numbers reference `critical-aspects.md`.

> A project is often a blend — e.g. a "fintech marketplace with chat" = payments ledger + marketplace + real-time. Take the union of critical aspects, then trim.

---

## CRUD SaaS / dashboard / admin tool
**Critical aspects:** 1 data model · 7 API · 8 auth + multi-tenancy · 13 migrations · 10 observability.
**Reference systems:** typical Rails/Django/Next.js + Postgres apps; Basecamp, Linear (read their eng posts).
**Key tradeoff:** multi-tenant isolation model (row-level vs schema vs DB-per-tenant) — picked early, painful to change.

## Real-time collaboration (chat, docs, whiteboard)
**Critical aspects:** 6 real-time/fan-out · 2 consistency (CRDT/OT for docs; ordering for chat) · 3 scaling websockets · 1 storage · 9 reliability (delivery guarantees).
**Reference systems:** Discord (eng blog: Elixir + Cassandra/Scylla), Figma (multiplayer/CRDT posts), Slack, Notion, Automerge/Yjs (CRDT libs).
**Key tradeoff:** consistency model for concurrent edits (OT vs CRDT) and websocket fan-out at scale.

## Marketplace / two-sided platform
**Critical aspects:** 1 data model (listings/orders) · 2 consistency (orders/inventory) · 7 API · 8 auth (buyer/seller roles) · 14 search/discovery · 16 cost.
**Reference systems:** Airbnb, Uber, Etsy, DoorDash eng blogs.
**Key tradeoff:** balancing the two sides + matching/search; inventory consistency under concurrency.

## Payments / fintech ledger
**Critical aspects:** 2 consistency + idempotency · 13 audit/data lifecycle · 11 security/compliance (PCI) · 9 reliability · 1 ledger data model.
**Reference systems:** Stripe eng blog (idempotency, API design), Square, Modern Treasury / TigerBeetle (ledger design), double-entry accounting.
**Key tradeoff:** correctness over everything — idempotency, exactly-once effects, immutable audit trail, double-entry ledger.

## Social feed / timeline
**Critical aspects:** 3 scaling/partitioning · 5 async fan-out · 4 caching · 1 storage · 14 ranking.
**Reference systems:** Twitter (fan-out-on-write vs read), Instagram, Mastodon/ActivityPub.
**Key tradeoff:** fan-out-on-write vs fan-out-on-read (push vs pull timelines) — the classic feed decision.

## Data pipeline / ETL / analytics
**Critical aspects:** 5 queues/streaming · 2 consistency (exactly-once) · 1 storage (OLAP/warehouse) · 13 data lifecycle · 10 observability.
**Reference systems:** Airflow/Dagster/dbt, Kafka, Snowflake/BigQuery/ClickHouse, Lambda vs Kappa architecture.
**Key tradeoff:** batch vs streaming (Lambda vs Kappa); exactly-once processing.

## ML / AI serving (inference, RAG, agents)
**Critical aspects:** AI-specific (serving, RAG, agents, eval, cost/latency — see taxonomy AI section) · 4 caching · 5 async · 16 cost.
**Reference systems:** OpenAI/Anthropic cookbooks, LangChain/LlamaIndex architecture, vLLM, Ray Serve, RAG eval frameworks.
**Key tradeoff:** latency vs cost vs quality (model choice/routing); retrieval quality for RAG. Consult the `claude-api` skill for Claude-based builds.

## IoT / telemetry ingestion
**Critical aspects:** 5 high-volume ingestion · 1 time-series storage · 3 partitioning · 4 downsampling/caching · 9 reliability.
**Reference systems:** AWS IoT, Timescale/InfluxDB, Kafka ingestion patterns.
**Key tradeoff:** write throughput + retention/downsampling of high-cardinality time-series.

## E-commerce / storefront
**Critical aspects:** 2 inventory consistency · 1 catalog data model · 14 search · 4 caching · 8 auth · 15 media.
**Reference systems:** Shopify eng blog, Amazon, Medusa/Saleor (OSS).
**Key tradeoff:** inventory consistency under concurrent checkout + catalog read scaling.

## Content / media streaming
**Critical aspects:** 15 media handling/transcoding · 4 CDN caching · 3 scaling · 16 cost (egress) · 14 discovery.
**Reference systems:** Netflix eng blog, YouTube, Mux, Cloudflare Stream.
**Key tradeoff:** transcoding pipeline + CDN delivery cost/latency.

## Booking / reservation / inventory
**Critical aspects:** 2 consistency (no double-booking) · 5 async (holds/expiry) · 1 data model · 3 scaling.
**Reference systems:** OpenTable, ticketing systems, hotel/airline GDS patterns.
**Key tradeoff:** concurrency control to prevent double-booking (locking vs reservation holds with TTL).

## Notification system
**Critical aspects:** 5 queues/fan-out · 9 reliability (delivery, retries, dedup) · 6 real-time (in-app) · 16 cost.
**Reference systems:** Knock, Courier, Novu (OSS), Twilio patterns.
**Key tradeoff:** multi-channel delivery with dedup, rate limits, and at-least-once guarantees.

## Search system
**Critical aspects:** 14 search/ranking · 1 indexing storage · 3 scaling · 5 indexing pipeline · 4 caching.
**Reference systems:** Algolia, Elastic, Meilisearch, Typesense.
**Key tradeoff:** index freshness vs query latency; relevance/ranking quality.

## Developer tool / CLI / SDK / library
**Critical aspects:** 7 API/contract design · 13 versioning/compat · 11 security · 10 observability (for hosted parts).
**Reference systems:** popular OSS CLIs/SDKs; read their CONTRIBUTING/ADR docs.
**Key tradeoff:** API ergonomics + backward compatibility — public contracts are forever.

## Mobile / app backend (BaaS-style)
**Critical aspects:** 7 API (offline-friendly) · 6 real-time/sync · 8 auth · 15 media · 13 data sync/migrations.
**Reference systems:** Firebase, Supabase, PowerSync, offline-first sync engines (Replicache).
**Key tradeoff:** offline-first sync + conflict resolution.

---

## If it fits no archetype
Build the critical-aspect list from first principles using `critical-aspects.md`: walk all 16, keep those where a wrong choice forces a rewrite. Then research as normal. Afterward, consider adding the new archetype to the cache (`~/.claude/system-design/archetypes/`).
