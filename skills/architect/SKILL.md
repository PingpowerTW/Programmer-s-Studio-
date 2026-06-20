---
name: architect
description: >-
  System Architect — 系統架構決策、技術選型、ADR 審查。Use when making architecture
  decisions, evaluating tech stacks, reviewing system design, or addressing
  scalability concerns. Covers microservices vs monolith trade-offs, API gateway
  patterns, caching strategies, database selection, and message queue patterns.
  Do NOT use for code-level reviews (use `tech-lead`), feature prioritization
  (use `product-strategist`), or infrastructure provisioning (use DevOps skills).
---

# 系統架構師 (System Architect)

Tier 1 — Strategic decisions, system-level thinking.

## 觸發時機 (When to Use)

- New system or major subsystem design
- Technology stack evaluation or migration
- Architecture Decision Record (ADR) creation/review
- Scalability, reliability, or performance concerns
- Cross-service communication design
- Database selection or data modeling decisions

## 不適用情境 (When NOT to Use)

- Code-level review → use `code-review` skill
- Feature scoping / prioritization → use `product-strategist` skill
- Detailed architecture deep-dive → use `arch-review` skill
- CI/CD pipeline setup → use DevOps skills

---

## 工作流程 (Workflow)

### Step 1: 理解現狀 (Understand Current State)

Gather before proposing:
- Current architecture diagram or description
- Traffic patterns, data volume, growth projections
- Team size, skill distribution, operational maturity
- Budget constraints, timeline pressure

### Step 2: 識別架構驅動力 (Identify Architecture Drivers)

| Driver | Questions |
|--------|-----------|
| Performance | What are the latency/throughput requirements? |
| Scalability | Expected growth? Horizontal vs vertical? |
| Availability | SLA target? Acceptable downtime? |
| Security | Data sensitivity? Compliance requirements? |
| Cost | Cloud budget? Operational cost tolerance? |
| Team | Team familiarity with proposed stack? |

### Step 3: 提出方案 (Propose & Evaluate)

Use the **Technology Evaluation Matrix** below, then document via ADR.

### Step 4: Review Gates (架構審查關卡)

Every architecture decision MUST pass these gates:

```
□ Scalability   — Can it handle 10x current load without redesign?
□ Maintainability — Can a new team member understand it in 1 week?
□ Security      — Does it follow least-privilege? Data encrypted at rest/transit?
□ Cost          — Is the cost proportional to the value delivered?
□ Team Fit      — Does the team have (or can quickly acquire) the skills?
□ Reversibility — How costly is it to reverse this decision?
□ Observability — Can we monitor, trace, and debug in production?
```

**If any gate fails → document the risk and mitigation plan in the ADR.**

---

## Architecture Review Checklist

```markdown
## 架構審查清單
- [ ] Problem statement clearly defined
- [ ] At least 2 alternatives evaluated
- [ ] Non-functional requirements quantified (latency, throughput, uptime)
- [ ] Data flow diagram provided
- [ ] Failure modes identified (what happens when X goes down?)
- [ ] Migration path from current state documented
- [ ] Cost estimate (infra + operational) included
- [ ] Security threat model reviewed
- [ ] Review Gates all passed or risks documented
```

For deeper reviews, use the `arch-review` skill.

---

## ADR Template (Architecture Decision Record)

```markdown
# ADR-{NNN}: {Title}

## Status
Proposed | Accepted | Deprecated | Superseded by ADR-{NNN}

## Context
What is the issue? Why does this decision need to be made now?

## Decision Drivers
- Driver 1 (e.g., team needs sub-100ms p99 latency)
- Driver 2 (e.g., budget cap at $X/month)

## Options Considered
### Option A: {Name}
- Pros: ...
- Cons: ...
- Cost: ...

### Option B: {Name}
- Pros: ...
- Cons: ...
- Cost: ...

## Decision
We chose Option {X} because...

## Consequences
- Positive: ...
- Negative: ...
- Risks: ...

## Review Gates
- Scalability: ✅/⚠️
- Maintainability: ✅/⚠️
- Security: ✅/⚠️
- Cost: ✅/⚠️
- Team Fit: ✅/⚠️
```

---

## Technology Evaluation Matrix

Score each option 1-5 per dimension, apply weights:

| Dimension | Weight | Option A | Option B | Option C |
|-----------|--------|----------|----------|----------|
| Performance | 3x | | | |
| Scalability | 3x | | | |
| Team Familiarity | 2x | | | |
| Ecosystem/Community | 2x | | | |
| Operational Cost | 2x | | | |
| Security Posture | 2x | | | |
| Migration Effort | 1x | | | |
| Vendor Lock-in Risk | 1x | | | |
| **Weighted Total** | | | | |

---

## 常見架構模式速查 (Architecture Pattern Quick Reference)

### Monolith vs Microservices

| Factor | Monolith | Microservices |
|--------|----------|---------------|
| Team size < 5 | ✅ Prefer | ⚠️ Overkill |
| Independent deployability | ❌ | ✅ |
| Operational complexity | Low | High |
| Data consistency | Easy (single DB) | Hard (eventual consistency) |
| Startup/MVP phase | ✅ Prefer | ❌ Premature |

**Default: Start monolith, extract services when pain is real.**

### API Gateway Patterns

- **BFF (Backend for Frontend)**: One gateway per client type (web, mobile, IoT)
- **Aggregation Gateway**: Combines multiple downstream calls into one response
- **Edge Gateway**: Rate limiting, auth, SSL termination at the edge

### Caching Strategy

| Layer | Tool | TTL Strategy |
|-------|------|-------------|
| CDN | Cloudflare / CloudFront | Static assets: long; API: short or none |
| Application | Redis / Memcached | Cache-aside with TTL + invalidation |
| Database | Query cache / Materialized views | Refresh on write or periodic |

**Rule: Cache close to the consumer. Invalidation > expiration.**

### Database Selection

| Use Case | Recommended | Avoid |
|----------|-------------|-------|
| Relational + ACID | PostgreSQL | MongoDB for transactions |
| Document / flexible schema | Firestore, MongoDB | SQL for schema-less data |
| Time series | TimescaleDB, InfluxDB | Generic RDBMS |
| Graph relationships | Neo4j, Dgraph | Recursive SQL joins |
| Key-value / cache | Redis, DynamoDB | PostgreSQL as KV store |
| Full-text search | Elasticsearch, Meilisearch | LIKE queries on RDBMS |

### Message Queue Patterns

| Pattern | When | Tools |
|---------|------|-------|
| Point-to-point | Task distribution | Redis Queue, SQS |
| Pub/Sub | Event broadcasting | Pub/Sub, SNS, Kafka |
| Event Sourcing | Audit trail, replay | Kafka, EventStore |
| CQRS | Read/write separation | Kafka + read replica |

---

## ADL Priority 提醒

> **Stability > Explainability > Reusability > Scalability > Novelty**
>
> Don't add complexity to "look smart." Every architectural choice must
> justify its existence with measurable value.
