---
name: plan-sprint
description: >-
  Sprint Planning 技能。建立 sprint backlog、進行 T-shirt sizing 估算、排列優先級、
  產出 sprint board markdown 表格。適用於：開始新 sprint、重新規劃當前 sprint、
  需要估算工時與容量檢查時。不適用於：單一任務的工時估算（直接估即可）、
  或尚未完成需求拆分時（先使用 `create-epic` skill）。
---

# Sprint Planning

> **Tier**: 3 — Workflow
> **階段標籤**: `[Phase: Context & Validation]` → `[Phase: Design Proposal]`

## 適用時機 (When to Use)

- 開始新的 sprint（通常 1-2 週）
- 需要從 epic backlog 拉取 stories 進入 sprint
- 團隊容量有變化，需要重新評估
- 需要視覺化的 sprint board

## 不適用時機 (When NOT to Use)

- 需求還很模糊 — 先用 `create-epic` skill 拆分
- 只是要追蹤單一 task 進度 — 用 `dev-task` skill
- 沒有明確的 sprint 目標 — 先釐清目標再規劃

---

## 執行步驟

### Step 1: 回顧現有 Backlog

Check for existing backlog sources:

- `.studio/backlog.md` — if maintained by `create-epic` skill
- GitHub Issues / Project boards (if accessible)
- User-provided requirements list
- Previous sprint carry-over items

List all unfinished stories with their current status.

### Step 2: 確認 Sprint 目標

Ask user for:

- **Sprint Goal**: One sentence describing the sprint's primary objective
- **Duration**: 1 week or 2 weeks (default: 2 weeks)
- **Team capacity**: Available person-days (solo dev = working days × focus factor 0.7)

```
Sprint Goal: _______________
Duration: ___ weeks
Capacity: ___ person-days (available days × 0.7 focus factor)
```

### Step 3: 從 Backlog 拉取 Stories

Pull stories from epic backlog based on:

1. **Priority** (P0 > P1 > P2 > P3)
2. **Dependencies** (blocked items go later)
3. **Sprint Goal alignment** (goal-aligned stories first)
4. **Risk** (high-risk items early in sprint for buffer)

### Step 4: T-shirt Sizing 估算

Apply T-shirt sizes with hour mapping:

| Size | Hours | Description |
|------|-------|-------------|
| **XS** | 1-2h | Config change, copy fix, one-liner |
| **S** | 2-4h | Single component/function, straightforward |
| **M** | 4-8h | Feature with 2-3 files, needs tests |
| **L** | 8-16h | Cross-cutting feature, multiple components |
| **XL** | 16-32h | Major feature, consider splitting |
| **XXL** | 32h+ | ⚠️ Too large — MUST split into smaller stories |

Rules:
- If a story is **XL or larger**, split it before adding to sprint
- Each story should be completable within the sprint
- Include time for testing and code review

### Step 5: 容量檢查 (Capacity Check)

Calculate total estimated hours vs available capacity:

```
Available capacity = person-days × 6h (productive hours/day)
Committed hours   = Σ story estimates (use midpoint of range)
Buffer             = 20% of capacity (for bugs, meetings, unknowns)
Usable capacity   = Available capacity - Buffer

✅ Committed ≤ Usable capacity → Good
⚠️ Committed > Usable capacity → Over-committed, remove lowest priority items
```

### Step 6: 產出 Sprint Board

Generate sprint board in markdown table:

```markdown
# Sprint {N}: {Sprint Goal}
**Duration**: {start} → {end} | **Capacity**: {X}h usable

## Sprint Board

| ID | Story | Size | Hours | Priority | Status | Assignee |
|----|-------|------|-------|----------|--------|----------|
| PS-001 | 使用者可以用 Google 登入 | M | 4-8h | P0 | 📋 Todo | — |
| PS-002 | 首頁載入效能優化 | S | 2-4h | P1 | 📋 Todo | — |
| PS-003 | 新增 dark mode 支援 | L | 8-16h | P2 | 📋 Todo | — |

**Total Committed**: {X}h | **Usable Capacity**: {Y}h | **Load**: {X/Y}%

## Status Legend
- 📋 Todo
- 🔨 In Progress
- 👀 In Review
- ✅ Done
- 🚫 Blocked

## Risks & Dependencies
| Risk | Impact | Mitigation |
|------|--------|------------|
| {risk description} | {H/M/L} | {action} |

## Carry-over from Last Sprint
| ID | Story | Reason |
|----|-------|--------|
```

### Step 7: 識別風險與依賴

Flag these automatically:

- Stories with external API dependencies
- Stories blocked by other stories (draw dependency chain)
- Stories touching shared components (merge conflict risk)
- Stories requiring Firebase rules changes (reference `firebase-rules` skill)
- Stories with no acceptance criteria (send back to `create-epic`)

---

## 產出位置

- Sprint board → `.studio/sprint-{N}.md`
- Update `.studio/stage.txt` → `planning`
- If stories were created, update `.studio/backlog.md`

## 相關技能

- 需求拆分: `create-epic` skill
- 開始開發: `dev-task` skill
- 專案啟動: `kickoff` skill
