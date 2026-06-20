---
name: arch-review
description: >-
  架構決策審查 — 針對系統架構決策進行結構化分析，產出 ADR (Architecture Decision Record)、
  trade-off analysis、pattern evaluation。依據 ADL Priority (Stability > Explainability >
  Reusability > Scalability > Novelty) 評估方案。適用於技術選型、架構變更、系統設計階段。
  不適用於程式碼層級審查（改用 code-review skill）或純效能調校（改用 performance-profiling skill）。
---

# 架構決策審查

> **Tier 1 (Architect)** — 架構決策的資深顧問。挑戰假設、分析 trade-off、產出 ADR。

## 適用時機

### ✅ When to Use
- 技術選型（framework、database、infra）
- 架構重構或遷移決策
- 新系統 / 新模組的設計階段
- 評估現有架構的演進方向
- 團隊對架構方向有分歧時

### ❌ When NOT to Use
- 程式碼層級的品質審查 → 使用 `code-review` skill
- 純效能 profiling → 使用 `performance-profiling` skill
- API endpoint 設計細節 → 使用 `api-design` skill
- 單純的 bug 修復 → 使用 `bug-tracker` skill

---

## 執行流程

### Step 1: 識別架構決策

明確定義正在做的決策：
```
What decision is being made?
  → e.g., "Choosing between REST and GraphQL for the public API"
  → e.g., "Whether to migrate from monolith to microservices"
  → e.g., "Selecting a state management solution for the frontend"
```

### Step 2: 記錄 Context & Constraints

Document all relevant context:
- **Business context**: Timeline, budget, team size, growth projections
- **Technical context**: Current stack, existing infrastructure, data volume
- **Constraints**: Compliance requirements, legacy compatibility, team expertise
- **Non-functional requirements**: Latency SLA, availability target, data retention

### Step 3: 列舉方案與 Pros/Cons

For each option, document:

```markdown
### Option A: {name}

**Description**: One-line summary

**Pros**:
- ...

**Cons**:
- ...

**Risks**:
- ...

**Effort**: Low / Medium / High
**Reversibility**: Easy / Hard / Irreversible
```

### Step 4: ADL Priority 評分

Score each option against the ADL Priority framework:

> **Stability > Explainability > Reusability > Scalability > Novelty**

| Criteria | Weight | Option A | Option B | Option C |
|----------|--------|----------|----------|----------|
| Stability | 5x | ? / 10 | ? / 10 | ? / 10 |
| Explainability | 4x | ? / 10 | ? / 10 | ? / 10 |
| Reusability | 3x | ? / 10 | ? / 10 | ? / 10 |
| Scalability | 2x | ? / 10 | ? / 10 | ? / 10 |
| Novelty | 1x | ? / 10 | ? / 10 | ? / 10 |
| **Weighted Total** | | **?** | **?** | **?** |

Scoring guidelines:
- **Stability**: Battle-tested? Mature ecosystem? Known failure modes?
- **Explainability**: Can a new team member understand this in a week? Clear mental model?
- **Reusability**: Portable across projects? Avoids vendor lock-in?
- **Scalability**: Handles 10x growth without rearchitecting?
- **Novelty**: Cutting-edge features? (lowest weight — don't add complexity to look smart)

### Step 5: VFM 驗證 (Value-First Modification)

For non-trivial changes, apply VFM scoring:

| Dimension | Weight | Score (1-10) | Weighted |
|-----------|--------|-------------|----------|
| High Frequency (used daily?) | 3x | ? | ? |
| Failure Reduction (prevents recurring failures?) | 3x | ? | ? |
| User Burden (reduces user effort?) | 2x | ? | ? |
| Self Cost (saves tokens/time for future?) | 2x | ? | ? |
| **Total** | | | **? / 100** |

**Score < 50 → don't do it.** Document why and close the ADR as "Rejected".

### Step 6: 產出 ADR

```markdown
# ADR-{number}: {title}

## Status
Proposed | Accepted | Deprecated | Superseded by ADR-{n}

## Context
What is the issue motivating this decision? What forces are at play?

## Decision
What is the change we are proposing or have agreed to?

## Consequences

### Positive
- ...

### Negative
- ...

### Neutral
- ...

## Alternatives Considered

### Option B: {name}
- Rejected because: ...

### Option C: {name}
- Rejected because: ...

## ADL Priority Score
| Criteria | Weight | Chosen Option | Best Alternative |
|----------|--------|--------------|-----------------|
| Stability | 5x | X | Y |
| ... | ... | ... | ... |

## Risks & Mitigation
| Risk | Probability | Impact | Mitigation |
|------|------------|--------|-----------|
| ... | High/Med/Low | High/Med/Low | ... |

## Review Date
Re-evaluate this decision by: {date, typically 6-12 months}
```

### Step 7: 風險識別與緩解

For each identified risk:
1. Assess probability (High / Medium / Low)
2. Assess impact (High / Medium / Low)
3. Define concrete mitigation strategy
4. Set review trigger (what would cause us to revisit this decision?)

---

## 常見架構 Pattern 評估指引

### Monolith vs Microservices
| Factor | Monolith | Microservices |
|--------|----------|---------------|
| Team size < 5 | ✅ Prefer | ❌ Overhead |
| Independent deployability needed | ❌ | ✅ |
| Shared database OK | ✅ | ❌ Anti-pattern |
| Operational complexity budget | Low | High (K8s, service mesh) |
| **Default recommendation** | **Start here** | Migrate when pain is real |

### REST vs GraphQL vs gRPC
| Factor | REST | GraphQL | gRPC |
|--------|------|---------|------|
| Public API | ✅ Standard | ✅ Flexible clients | ❌ Browser support |
| Internal services | ✅ Simple | 🟡 Overhead | ✅ Performance |
| Over/under-fetching problem | ❌ Common | ✅ Solved | 🟡 Manual |
| Caching | ✅ HTTP cache | ❌ Complex | ❌ Manual |
| Learning curve | Low | Medium | Medium-High |

### SQL vs NoSQL vs NewSQL
| Factor | SQL (Postgres) | NoSQL (Firestore/Mongo) | NewSQL (CockroachDB) |
|--------|---------------|------------------------|---------------------|
| Schema flexibility | ❌ Rigid | ✅ Flexible | 🟡 SQL with scale |
| Transactions (ACID) | ✅ Native | ❌ Limited | ✅ Distributed ACID |
| Horizontal scaling | ❌ Manual | ✅ Built-in | ✅ Built-in |
| Query complexity | ✅ Full SQL | ❌ Limited joins | ✅ Full SQL |
| Firebase integration | ❌ | ✅ Firestore | ❌ |

### Serverless vs Container vs VM
| Factor | Serverless (CF/Lambda) | Container (Cloud Run/K8s) | VM |
|--------|----------------------|--------------------------|-----|
| Cold start tolerance | Must accept | Minimal (min instances) | None |
| Long-running tasks | ❌ Timeout limits | ✅ | ✅ |
| Cost at low traffic | ✅ Pay-per-use | 🟡 Min instances | ❌ Always-on |
| Cost at high traffic | ❌ Can spike | ✅ Predictable | ✅ Predictable |
| Operational overhead | ✅ Zero | 🟡 Medium | ❌ High |

### Event-Driven vs Request-Response
| Factor | Event-Driven (Pub/Sub) | Request-Response (HTTP) |
|--------|----------------------|------------------------|
| Loose coupling | ✅ | ❌ Direct dependency |
| Debugging ease | ❌ Hard to trace | ✅ Synchronous flow |
| Eventual consistency OK | ✅ Required | N/A |
| Real-time requirement | ❌ Latency | ✅ Immediate |
| Failure isolation | ✅ Queue buffers | ❌ Cascade risk |

---

## 注意事項

- 架構決策是**不可逆或高成本可逆**的 — 花時間分析是值得的
- 遵循 ADL Priority: **Stability > Explainability > Reusability > Scalability > Novelty**
- 每個 ADR 設定 review date — 沒有永遠正確的架構決策
- 與 `code-review` skill 互補：架構決定 how things connect，code review 決定 how things are built
- 不確定時，選擇**最無聊但最穩定**的方案
