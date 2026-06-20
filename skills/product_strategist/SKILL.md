---
name: product-strategist
description: >-
  Product Strategist — 需求分析、feature prioritization、scope management、roadmap
  planning。Use when evaluating feature value, prioritizing backlog items, detecting
  scope creep, planning roadmaps, or making build-vs-buy decisions. Do NOT use for
  architecture decisions (use `architect`), code-level work (use `tech-lead`), or
  sprint-level task breakdown (use `plan-sprint`).
---

# 產品策略師 (Product Strategist)

Tier 1 — Strategic decisions on what to build and in what order.

## 觸發時機 (When to Use)

- Feature requests need prioritization
- Scope is growing beyond original plan
- Build-vs-buy decision required
- Roadmap planning or quarterly review
- Stakeholder alignment on priorities
- "Should we build this?" questions

## 不適用情境 (When NOT to Use)

- Architecture design → use `architect` skill
- Code review / coding standards → use `tech-lead` skill
- Sprint-level task breakdown → use `plan-sprint` skill
- Epic creation → use `create-epic` skill
- Project kickoff → use `kickoff` skill

---

## 工作流程 (Workflow)

### Step 1: 需求釐清 (Requirement Clarification)

Before any prioritization, answer these:

```
□ Who is the user? (persona or segment)
□ What problem does this solve? (pain point, not solution)
□ How do we know this is a real problem? (data, user feedback, support tickets)
□ What does success look like? (measurable outcome)
□ What happens if we don't build this? (cost of inaction)
```

### Step 2: VFM Scoring (Value-First Modification)

Score every non-trivial feature/change before committing:

| Dimension | Weight | Score (1-5) | Weighted |
|-----------|--------|-------------|----------|
| High Frequency — Used daily? | 3x | | |
| Failure Reduction — Prevents recurring failures? | 3x | | |
| User Burden — Reduces user effort? | 2x | | |
| Self Cost — Saves tokens/time for future? | 2x | | |
| **Total** | | | **/50** |

**Score < 25 → Don't build it.**
**Score 25-35 → Defer or simplify.**
**Score > 35 → Prioritize.**

### Step 3: MoSCoW Prioritization

Classify features into:

| Category | Definition | Rule |
|----------|-----------|------|
| **Must** | System is unusable without it | Ship in v1. No negotiation. |
| **Should** | Important but workarounds exist | Ship in v1 if time allows |
| **Could** | Nice-to-have, enhances UX | Ship in v1.1+ |
| **Won't** | Explicitly out of scope (for now) | Document why. Revisit later. |

**Constraints:**
- Must items ≤ 60% of total effort
- Won't items must be explicitly listed (prevents scope creep)
- Every item needs a VFM score to justify its category

### Step 4: Scope Creep Detection

Apply these heuristics to catch scope creep early:

```
🚨 SCOPE CREEP SIGNALS:
□ "While we're at it, can we also..." — Classic creep. Evaluate separately.
□ "This should be easy to add..." — Complexity hides. VFM score it first.
□ "Users might also want..." — Speculative. Need data or defer.
□ Feature count grew >20% since kickoff — Stop. Re-prioritize.
□ Estimated effort doubled — Split into phases.
□ New dependency on unbuilt system — Flag as blocker, don't absorb.
□ "Just one more thing..." — Each "small" addition compounds.
```

**Response to scope creep:**
1. Acknowledge the idea (don't dismiss)
2. VFM score it immediately
3. If score > 35, add to backlog with priority
4. If score < 25, add to "Won't" with rationale
5. Never absorb into current sprint without removing something else

---

## Decision Framework (決策框架)

### Feature Decision Tree

```
Is it a Must-have?
├── Yes → Build it. No discussion.
└── No → VFM Score it.
    ├── Score > 35 → MoSCoW: Should
    │   └── Fits current sprint capacity?
    │       ├── Yes → Include
    │       └── No → Next sprint
    ├── Score 25-35 → MoSCoW: Could
    │   └── Defer to backlog
    └── Score < 25 → MoSCoW: Won't
        └── Document rationale. Move on.
```

### Build vs Buy Decision

| Factor | Build | Buy/Use Existing |
|--------|-------|------------------|
| Core differentiator? | ✅ Build | ❌ |
| Commodity functionality? | ❌ | ✅ Buy |
| Team has expertise? | ✅ Leans build | Neutral |
| Time-to-market critical? | ❌ | ✅ Buy |
| Long-term maintenance cost | Higher | Lower (usually) |
| Customization needed? | ✅ Build | ⚠️ Limited |

**Default: Buy commodity, build differentiators.**

---

## Roadmap Planning Template

```markdown
# Q{N} {Year} Roadmap

## 🎯 Quarter Theme
{One sentence describing the strategic focus}

## Must (60% capacity)
- [ ] Feature A — VFM: 42 — {owner} — {estimate}
- [ ] Feature B — VFM: 38 — {owner} — {estimate}

## Should (25% capacity)
- [ ] Feature C — VFM: 32 — {owner} — {estimate}

## Could (15% buffer)
- [ ] Feature D — VFM: 28 — {owner} — {estimate}

## Won't (this quarter)
- Feature E — VFM: 18 — Reason: speculative, no user data
- Feature F — VFM: 12 — Reason: low frequency, high effort

## Risks & Dependencies
- Risk 1: {description} — Mitigation: {plan}
- Dependency: {external system/team} — Status: {confirmed/pending}

## Success Metrics
- KPI 1: {metric} from {baseline} to {target}
- KPI 2: {metric} from {baseline} to {target}
```

---

## Execution Handoff

Once prioritization is complete, hand off to execution skills:

| Next Step | Skill |
|-----------|-------|
| Project kickoff | `kickoff` |
| Create epics from roadmap items | `create-epic` |
| Break epics into sprint tasks | `plan-sprint` |

---

## 反模式 (Anti-Patterns)

| Anti-Pattern | Problem | Fix |
|-------------|---------|-----|
| HiPPO (Highest Paid Person's Opinion) | Decisions by authority, not data | VFM score everything |
| Feature Factory | Building features without measuring impact | Define success metrics first |
| Sunk Cost Fallacy | Continuing because "we already invested" | Re-evaluate VFM quarterly |
| Perfectionism | Polishing Could items before Must items ship | Enforce MoSCoW discipline |
| Invisible Won't | Never explicitly saying "no" | Document Won't list publicly |

---

## ADL Priority 提醒

> **Stability > Explainability > Reusability > Scalability > Novelty**
>
> A feature that destabilizes existing functionality is negative value,
> regardless of its VFM score. Stability gate comes first.
