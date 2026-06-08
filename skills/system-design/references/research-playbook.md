# Research Playbook

How to actually find proven approaches for each critical aspect. Used in Phase 2, typically inside a **system-design-researcher** subagent.

## The three channels (use all three per aspect)

### 1. WebSearch — industry approaches
Search the *right* terms (per-aspect templates below), then read primary sources. Quality order:
1. **First-party engineering blogs** of companies that solved it at scale: Stripe, Uber, Airbnb, Discord, Figma, Netflix, Shopify, Cloudflare, Dropbox.
2. **Specs/RFCs/standards** (OAuth2, HTTP, CRDT papers, Raft/Paxos).
3. **Canonical references:** martinfowler.com, ByteByteGo, AWS/GCP Architecture Center & Well-Architected, microservices.io, highscalability.com.
4. **Recent, specific** Stack Overflow / well-regarded deep-dives.
Avoid: undated listicles, SEO content farms, anything that just restates marketing.

### 2. GitHub mining — real implementations
What people *did*, not what a blog says they *should*. How:
- Search `awesome-<archetype>` and `<archetype> reference implementation` / `<archetype> example`.
- Find mature OSS projects in the space; read their `docs/`, `ARCHITECTURE.md`, `ADR/`/`decisions/`, and schema/migration files.
- Sort by stars + recent activity. A well-starred, actively-maintained repo is a strong signal.
- Note concrete choices: which DB, how they shard, their queue, their auth, their migration approach.
- Use `gh` CLI if available (`gh search repos`, `gh api`), else WebSearch `site:github.com`.

### 3. context7 — current official docs
For any concrete framework/library/service named in the design (Next.js, Prisma, Postgres, Kafka, Redis, Stripe, etc.), pull docs via context7 — your training data may be stale on APIs, limits, and defaults.
- `resolve-library-id` → `query-docs` with the specific question (e.g. "Prisma multi-tenant row-level security", "Kafka exactly-once semantics config").
- For Claude/Anthropic-based AI features, also consult the `claude-api` skill.

## Per-aspect search templates

Replace `<X>` with project specifics (domain, stack, scale).

| Aspect | Search queries |
|---|---|
| Data model | `<domain> database schema design`, `postgres vs <db> for <use case>`, `<archetype> data model example github` |
| Consistency | `idempotency key design`, `saga pattern <domain>`, `transactional outbox`, `double-entry ledger design` |
| Scaling | `<db> sharding strategy`, `read replica lag`, `CQRS when to use`, `partition key design <db>` |
| Caching | `cache invalidation strategy`, `cache-aside vs write-through`, `CDN caching <content>` |
| Async/queues | `kafka vs rabbitmq vs sqs <use case>`, `exactly-once vs at-least-once`, `dead letter queue design` |
| Real-time | `websocket scaling fan-out`, `presence system design`, `chat message ordering guarantees` |
| API | `REST vs graphql vs grpc <use case>`, `cursor pagination`, `api versioning strategy`, `rate limiting algorithm` |
| Auth | `multi-tenant isolation strategy`, `RBAC vs ABAC`, `google zanzibar`, `oauth2 <client type>` |
| Reliability | `retry exponential backoff jitter`, `circuit breaker`, `graceful degradation`, `timeout budget` |
| Observability | `RED method`, `opentelemetry <stack> setup`, `SLO SLI error budget` |
| Security | `owasp top 10 <stack>`, `secrets management`, `<compliance> architecture requirements` |
| Deployment | `serverless vs containers <workload>`, `blue green vs canary`, `multi-region architecture` |
| Migrations | `zero downtime migration`, `expand contract pattern`, `RPO RTO backup` |
| Search | `full text <db> vs elasticsearch`, `hybrid search vector keyword`, `search ranking relevance` |
| Media | `presigned url upload`, `resumable upload design`, `video transcoding pipeline` |
| Cost | `<service> pricing at scale`, `cost per request modeling`, `egress optimization` |
| AI: RAG | `rag chunking strategy`, `hybrid retrieval reranking`, `rag evaluation` |
| AI: agents | `llm agent architecture`, `tool calling reliability`, `agent memory design` |
| AI: serving | `llm inference serving`, `prompt caching`, `model routing cost` |

## Output contract (what each researcher returns)

Per aspect:
- **Approaches (2–4):** name + one-line description each.
- **Tradeoffs:** what each optimizes / sacrifices; the scale band it fits.
- **What real systems do:** 1–2 concrete examples from GitHub/eng blogs.
- **Recommendation hint:** which approach the evidence favors for *this* project's scale.
- **Sources:** URLs + repo links. No uncited claims.

## Trust but verify
Before relying on a finding: Is the source dated and current? Does it actually support the claim, or just mention the topic? Is it scale-appropriate (don't import FAANG patterns into an MVP)? If a claim is load-bearing and thinly sourced, search again to confirm or down-rank it.
