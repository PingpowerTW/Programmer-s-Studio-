---
name: scope-check
description: >-
  Scope Creep 偵測 — 比對目前任務與原始 sprint/epic 範圍，識別未規劃的新增功能，
  使用 VFM scoring 評估每項新增的價值，建議 keep / defer / cut，計算對時程的影響。
  適用於 sprint 進行中發現範圍膨脹、feature 討論偏離主題、PR 包含超出 ticket 範圍的改動、
  stakeholder 臨時加需求。不適用於正式需求變更流程（用 `create-epic` 重新拆分）、
  架構層決策（用 `architect`）、或 sprint 尚未開始（用 `plan-sprint`）。
---

# Scope Creep 偵測 (Scope Check)

## When to Use
- Sprint 進行中，發現實際工作超出計畫
- PR review 發現改動範圍超出 ticket
- Stakeholder 提出「順便做一下 X」
- Feature 討論偏離原始需求
- 預估完成時間不斷推遲
- Dev 回報「做到一半發現需要額外做 Y」

## When NOT to Use
- Sprint 尚未開始（用 `plan-sprint`）
- 正式的需求變更（用 `create-epic` 重新拆分）
- 架構決策引發的範圍變更（用 `architect`）
- Bug fix 導致的額外工作（這是合理範圍）

---

## 工作流程

### Step 1: 比對 Original Scope

**取得 baseline：**
```
Sources:
1. Sprint plan (.studio/sprints/sprint-{N}.md)
2. Epic/Story definition (.studio/backlog/stories/)
3. Original ticket description
4. Acceptance criteria
```

**建立 scope baseline 清單：**
```markdown
## Original Scope — Sprint {N} / Epic {name}
- [ ] Task 1: description (S)
- [ ] Task 2: description (M)
- [ ] Task 3: description (L)
Total estimated: X story points / Y days
```

### Step 2: 識別新增項目

逐一列出不在原始計畫中的項目：

```markdown
## Scope Additions Detected

| # | Added Item | Source | Requestor | Related to Original? |
|---|-----------|--------|-----------|---------------------|
| 1 | Add export CSV feature | Stakeholder meeting 6/15 | PM | Loosely related |
| 2 | Refactor auth middleware | Dev discovery | Developer | Prerequisite |
| 3 | Add dark mode toggle | Design review | Designer | Unrelated |
| 4 | Fix N+1 query in user list | Code review finding | Tech Lead | Bug/Debt |
```

**分類新增來源：**
- **Prerequisite** — 原始需求漏估的必要前置工作 → 通常 keep
- **Enhancement** — 「既然都做了不如順便」 → 高風險 scope creep
- **Stakeholder Request** — 後來追加的需求 → 需要走變更流程
- **Tech Debt Discovery** — 開發中發現的技術債 → 評估是否 block
- **Bug** — 開發中發現的 bug → 合理範圍，不算 scope creep

### Step 3: VFM Scoring

對每個 Enhancement 和 Stakeholder Request 評分：

| Dimension | Weight | Score (0-10) |
|-----------|--------|--------------|
| High Frequency | 3x | 每天都會用到？ |
| Failure Reduction | 3x | 防止重複性故障？ |
| User Burden | 2x | 減少使用者負擔？ |
| Self Cost | 2x | 節省未來 tokens/time？ |

**Total = Σ(Score × Weight), max = 100**

### Step 4: 建議 Keep / Defer / Cut

| VFM Score | Recommendation | 條件 |
|-----------|----------------|------|
| ≥ 70 | ✅ **Keep** | 高價值，且不影響原始 deadline |
| 50-69 | ⏸️ **Defer** | 有價值但不急，排入下個 sprint |
| < 50 | ✂️ **Cut** | 價值不足，從 scope 移除 |

**額外判斷條件：**
- 即使 VFM ≥ 70，如果會讓 sprint 超量 > 20%，仍建議 defer
- Prerequisite 類型不需 VFM scoring，直接 keep 並更新估時
- Bug 修復不需 VFM scoring，直接 keep

### Step 5: 計算時程影響

```markdown
## Timeline Impact Analysis

Original sprint capacity: 40 story points (2 devs × 2 weeks)
Original committed: 35 story points
Buffer: 5 points (12.5%)

### If Keep All Additions:
Added items: +18 points
New total: 53 points → ⚠️ Over capacity by 33%
Estimated delay: 3-4 days

### Recommended Scenario (after keep/defer/cut):
Keep: +5 points (prerequisite + high VFM)
New total: 40 points → ✅ Within capacity
Deferred: 8 points → next sprint
Cut: 5 points → removed
```

---

## 產出格式

```markdown
# Scope Check Report — {Sprint/Epic} ({Date})

## Scope Status: ⚠️ CREEP DETECTED / ✅ ON TRACK

## Original vs Current
| Metric | Original | Current | Delta |
|--------|----------|---------|-------|
| Tasks | X | Y | +N |
| Story Points | X | Y | +N |
| Deadline | Date | Date | +N days |

## Additions Analysis
| # | Item | Source | VFM | Effort | Recommendation |
|---|------|--------|-----|--------|---------------|

## Recommendations
### ✅ Keep (N items, +X points)
### ⏸️ Defer to Sprint N+1 (N items, +X points)
### ✂️ Cut (N items, +X points)

## Timeline Impact
## Action Items
```

File location: `.studio/reviews/scope-check-{date}.md`

---

## 相關 Skills
- `plan-sprint` — 重新規劃受影響的 sprint
- `create-epic` — 正式的需求變更拆分
- `product-strategist` — 評估 feature 優先級
- `tech-debt` — 開發中發現的技術債處理
