---
name: tech-debt
description: >-
  技術債盤點 — 掃描 codebase 識別 code smells，依嚴重度分級（🔴 Critical / 🟡 Medium / 🟢 Low），
  估算重構工時（T-shirt sizing），計算技術債比率，使用 VFM scoring 排列優先級，產出 tech debt
  registry markdown。適用於 sprint planning 前的技術債盤點、季度技術健檢、重構決策評估、
  新成員 onboarding 時了解現狀。不適用於單一 bug 修復（直接修）、架構重新設計（用 `architect`）、
  或已有明確修復計畫只需執行時（用 `dev-task`）。
---

# 技術債盤點 (Tech Debt Registry)

## When to Use
- Sprint planning 前盤點技術債
- 季度技術健檢
- 討論「要不要重構」的決策
- 新成員 onboarding 需要了解 codebase 狀態
- Tech debt ratio 超過閾值告警

## When NOT to Use
- 明確的 bug（直接修，不算技術債）
- 架構層級重設計（用 `architect`）
- 已決定重構，只需要執行（用 `dev-task`）
- 需求仍在討論（先用 `product-strategist`）

---

## 工作流程

### Step 1: 掃描 Code Smells

**自動化掃描：**
```bash
# TypeScript/JavaScript
npx eslint . --format json > eslint-report.json
npx tsc --noEmit 2>&1 | tee type-errors.log

# Python
ruff check . --output-format json > ruff-report.json
mypy . --json-report mypy-report

# Go
golangci-lint run --out-format json > golangci-report.json

# Rust
cargo clippy --message-format json > clippy-report.json
```

**手動 smell 清單：**

| Smell | 偵測方式 | 影響 |
|-------|---------|------|
| God Object / File | 單檔 > 500 lines | Maintainability |
| Duplicated Code | 相同邏輯出現 3+ 處 | Change amplification |
| Dead Code | Unused exports/functions | Cognitive load |
| Missing Types | `any` / untyped params | Correctness risk |
| No Error Handling | bare try/catch, swallowed errors | Silent failures |
| Hardcoded Values | magic numbers, inline URLs | Configuration risk |
| Tight Coupling | circular imports, god components | Testability |
| Missing Tests | public APIs without test coverage | Regression risk |
| Outdated Dependencies | major versions behind | Security + compat |
| Inconsistent Patterns | mixed async styles, multiple state solutions | Cognitive load |

### Step 2: 嚴重度分類

| Level | 標準 | 範例 | Action |
|-------|------|------|--------|
| 🔴 Critical | 造成 production incidents 或安全風險 | SQL injection, no auth check, memory leak | Fix now |
| 🟡 Medium | 影響開發速度或可靠性 | Missing error handling, duplicated logic, no tests on critical path | Fix this sprint |
| 🟢 Low | 影響可讀性或未來擴展 | Magic numbers, inconsistent naming, minor duplication | Backlog |

### Step 3: 估算重構工時 (T-shirt Sizing)

| Size | 工時 | 範例 |
|------|------|------|
| **XS** | < 1h | Rename variable, add type annotation |
| **S** | 1-4h | Extract function, add error handling |
| **M** | 4h-2d | Refactor module, add test coverage |
| **L** | 2-5d | Replace library, redesign component |
| **XL** | 1-2w | Architecture migration, DB schema change |

### Step 4: 計算 Debt Ratio

```
Debt Ratio = Total Debt Items / Total Feature Count

Thresholds:
  < 0.2  →  ✅ Healthy
  0.2-0.5 → ⚠️ Attention needed (allocate 20% sprint capacity)
  > 0.5  →  🚨 Critical (dedicate a tech debt sprint)
```

Alternative metric — **Debt Time Ratio**:
```
Debt Time = Sum of estimated refactoring hours
Feature Time = Sum of recent feature development hours

Debt Time Ratio = Debt Time / Feature Time
  < 0.1  →  ✅ Healthy
  0.1-0.3 → ⚠️ Growing
  > 0.3  →  🚨 Unsustainable
```

### Step 5: VFM Scoring 排序

對每個 🔴 和 🟡 項目評分：

| Dimension | Weight | Question |
|-----------|--------|----------|
| High Frequency | 3x | 每天都碰到？ |
| Failure Reduction | 3x | 修掉能防止反覆故障？ |
| User Burden | 2x | 修掉能減少使用者負擔？ |
| Self Cost | 2x | 修掉能節省未來開發時間？ |

Each dimension: 0-10 score, multiply by weight, sum total.
**Score < 50 → defer to backlog.**
**Score ≥ 50 → include in sprint.**

Example:
```
Item: "API error handling returns 500 for all errors"
  High Frequency: 8 × 3 = 24  (every API call)
  Failure Reduction: 9 × 3 = 27  (hard to debug without proper errors)
  User Burden: 7 × 2 = 14  (users see generic error)
  Self Cost: 6 × 2 = 12  (debugging takes longer)
  Total: 77 → ✅ Include in sprint
```

### Step 6: 產出 Tech Debt Registry

---

## 產出格式

```markdown
# Tech Debt Registry — {Project}
> Last updated: {Date}
> Debt Ratio: {X.XX} ({status emoji})

## Summary
| Severity | Count | Est. Total Effort |
|----------|-------|-------------------|
| 🔴 Critical | N | Xd |
| 🟡 Medium | N | Xd |
| 🟢 Low | N | Xd |

## Registry

### 🔴 Critical — Fix Now
| ID | Description | Location | Size | VFM | Owner |
|----|-------------|----------|------|-----|-------|
| TD-001 | ... | `src/api/auth.ts` | M | 77 | — |

### 🟡 Medium — Fix This Sprint
| ID | Description | Location | Size | VFM | Owner |
|----|-------------|----------|------|-----|-------|

### 🟢 Low — Backlog
| ID | Description | Location | Size | VFM | Owner |
|----|-------------|----------|------|-----|-------|

## Refactoring Plan
| Sprint | Items | Capacity Allocation |
|--------|-------|---------------------|

## Trend
| Quarter | Debt Ratio | Items Added | Items Resolved |
|---------|------------|-------------|----------------|
```

File location: `.studio/reviews/tech-debt-{date}.md`

---

## 相關 Skills
- `code-review` — 在 PR review 中順手修小債
- `plan-sprint` — 將技術債項目排入 sprint
- `architect` — 架構層級的技術債需要 ADR
- `scope-check` — 避免新技術債累積
