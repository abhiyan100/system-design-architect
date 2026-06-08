# SYSTEMDESIGN.md template

Copy this structure into the project root as `SYSTEMDESIGN.md`. Fill every section. Every non-obvious decision carries rationale + sources inline. Delete sections that genuinely don't apply (and say why in "Out of scope").

```markdown
# System Design — <Project Name>

> Status: Draft · Last researched: <YYYY-MM-DD> · Author: <name>
> Archetype(s): <e.g. real-time collaboration + CRUD SaaS>

## 1. Overview
One paragraph: what this system does and for whom.

## 2. Project profile
- **Archetype(s):** ...
- **Scale (order-of-magnitude):** users / QPS / data volume / growth.
- **Latency & availability targets:** e.g. p95 < 200ms, 99.9%.
- **Consistency needs:** strong / eventual / mixed (where).
- **Constraints:** team size, budget, deadline, compliance (PCI/HIPAA/GDPR).
- **Hard requirements (day one):** ...
- **Explicitly out of scope (for now):** ...

## 3. Critical aspects (ranked)
Why these and not others. One line each: *aspect → why critical here*.
1. ...
2. ...

## 4. Architecture overview
High-level diagram (ASCII or mermaid) + 2–3 sentence narrative of request/data flow.

```mermaid
flowchart LR
  Client --> API --> DB
```

## 5. Decisions
One subsection per critical aspect. Repeat the block:

### 5.x <Aspect>
- **Decision:** <the chosen approach>
- **Why (for this project):** fits <scale/constraint> because ...
- **Tradeoff accepted:** ...
- **Alternatives rejected:** <A> (because ...), <B> (because ...)
- **Reversibility:** cheap to change ⇄ one-way door.
- **Revisit when:** <threshold/trigger, e.g. "QPS > 5k" or "second tenant onboards">.
- **Sources:** [name](url), [repo](url)

## 6. Data model
Core entities + relationships. Key indexes. Partition/shard keys if any. Migration strategy.

## 7. API surface
Style (REST/GraphQL/gRPC), key endpoints/operations, auth, versioning, pagination, error contract.

## 8. Non-functional plan
Brief notes on: reliability (retries/timeouts/idempotency), observability (logs/metrics/traces/SLOs), security (authz, secrets, validation, audit), deployment & CI/CD.

## 9. Risks & open questions
- Unknowns to resolve before/early in build.
- Riskiest assumptions and how to de-risk (spike/prototype/load test).

## 10. References
All sources, grouped by aspect. Engineering blogs, repos, docs, specs.

## 11. Reuse notes
What in this doc is project-agnostic and reusable for the same archetype (so it can seed the next project / the archetype cache).
```

## Authoring notes
- **Decisive, not survey-style.** Section 5 recommends; it doesn't list options without choosing.
- **Scale-matched.** No hyperscale patterns on an MVP. Use "Revisit when" to defer.
- **Cited.** No uncited "best practice".
- **Diagrams help.** Even a rough ASCII box diagram beats prose-only.
