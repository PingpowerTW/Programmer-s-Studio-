---
name: retro
description: >-
  Sprint Retrospective — Sprint 回顧，產出結構化回顧文件，涵蓋 what went well、what didn't、
  improvements、SMART action items、metrics trend。自動對照上次 retro action items 追蹤進度。
  適用於 sprint 結束後的回顧會議、團隊改善循環。不適用於 sprint planning（用 plan-sprint）、
  單純 bug 追蹤（用 bug-tracker）、或技術債盤點（用 tech-debt skill）。
---

# Sprint Retrospective 回顧技能

## 適用時機

### When to Use
- Sprint 結束後進行回顧
- 團隊需要結構化的改善循環
- 追蹤上次 retro action items 的完成狀況
- 需要量化 sprint metrics 趨勢

### When NOT to Use
- Sprint planning → 用 `plan-sprint` skill
- 需求拆分 → 用 `create-epic` skill
- 技術債盤點 → 用 `tech-debt` skill
- Sprint 還在進行中（先完成再回顧）

---

## 工作流程

### Step 1: 蒐集 Sprint 基本資料

向使用者確認以下資訊：

1. **Sprint 編號與日期範圍**（e.g., Sprint 12, 2026-06-02 → 2026-06-13）
2. **Sprint Goal** — 這個 sprint 的核心目標是什麼？
3. **Planned vs Completed** — 計畫了幾個 stories / points？完成了多少？
4. **上次 velocity** — 前一個 sprint 的 velocity（用於趨勢比較）

### Step 2: 檢查上次 Retro Action Items

```
Look for: .studio/sprints/retro-{N-1}.md
```

- 讀取上次 retro 的 Action Items 表格
- 逐項確認完成狀態：✅ Done / 🔄 In Progress / ❌ Not Started
- 未完成的 items 自動帶入本次 retro 討論

### Step 3: 引導式 Feedback 蒐集

用具體問題引導使用者回顧，不要問空泛的「有什麼想法」：

**🟢 What Went Well:**
- 這個 sprint 最順利的是哪個 feature/task？為什麼順利？
- 有沒有新導入的做法 / 工具效果不錯？
- 團隊協作上有什麼正面的改變？

**🔴 What Didn't Go Well:**
- 哪個 task 花的時間遠超預期？root cause 是什麼？
- 有沒有 blocker 導致進度停滯？等待時間多長？
- 估算準確度如何？哪些 story 嚴重低估？

**🟡 What to Improve:**
- 針對上面的問題，有什麼具體可改善的做法？
- 有沒有重複出現的問題模式需要系統性解決？
- 工具 / 流程上有什麼可以調整的？

### Step 4: 制定 Action Items

Action items 必須符合 **SMART** 原則：

| 要素 | 說明 | 範例 |
|------|------|------|
| **S**pecific | 明確描述要做什麼 | "建立 API error handling middleware" |
| **M**easurable | 可衡量完成與否 | "覆蓋所有 /api/* routes" |
| **A**chievable | 一個 sprint 內可完成 | 不要定太大的改善目標 |
| **R**elevant | 與 retro 發現直接相關 | 針對具體問題的解法 |
| **T**ime-bound | 有明確期限 | "下個 sprint 第一週完成" |

**限制：最多 5 個 action items。** 過度承諾 = 沒有承諾。

### Step 5: 產出 Retro 文件

輸出格式：

```markdown
# Sprint {N} Retrospective — {Date}

## 📌 Sprint 摘要
- **Goal**: {sprint goal}
- **Duration**: {start} → {end}
- **Planned**: {X} stories ({Y} points)
- **Completed**: {A} stories ({B} points)
- **Velocity**: {B} points (前次: {C} points)
- **Completion Rate**: {B/Y * 100}%

## 🔙 上次 Action Items 追蹤
| # | Action | Status | 備註 |
|---|--------|--------|------|
| 1 | {from last retro} | ✅/🔄/❌ | ... |

## 🟢 What Went Well
1. **{title}** — {description}
2. ...

## 🔴 What Didn't Go Well
1. **{title}** — {description}. Root cause: {why}
2. ...

## 🟡 What to Improve
1. **{title}** — {concrete suggestion}
2. ...

## 📋 Action Items
| # | Action | Owner | Deadline | Status |
|---|--------|-------|----------|--------|
| 1 | ... | ... | ... | ⬜ |

## 📊 Metrics
| Metric | This Sprint | Last Sprint | Trend |
|--------|------------|------------|-------|
| Velocity (points) | {B} | {C} | ↑/↓/→ |
| Completion Rate | {%} | {%} | ↑/↓/→ |
| Bug Count | ... | ... | ↑/↓/→ |
| Test Coverage | ...% | ...% | ↑/↓/→ |
| Tech Debt Items | ... | ... | ↑/↓/→ |
```

### Step 6: 儲存檔案

```
Save to: .studio/sprints/retro-{sprint-number}.md
```

---

## 注意事項

- **不要跳過 Step 2**（上次 action items 追蹤）— 這是持續改善的核心
- **Root cause 很重要** — 🔴 區塊每一項都要有 root cause 分析
- **Action items 要有 owner** — 沒有 owner 的 action item 不會被執行
- **Metrics 用數據說話** — 盡量從 git log、CI、test reports 提取真實數據
- **Trend 箭頭判斷**：improvement ↑、regression ↓、stable →
- 如果是第一次 retro（無上次資料），跳過 Step 2 和趨勢比較，標記為 "Baseline"
- 相關 skills：`plan-sprint`（下個 sprint 規劃）、`create-epic`（需求拆分）
