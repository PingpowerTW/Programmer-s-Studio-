---
name: teamwork-launch
description: >-
  Teamwork Framework Phase 2 — 啟動全自動開發團隊。讀取 prompt_draft.md 或 BRIEFING.md，
  啟動 Sentinel → Orchestrator 調度流程，讓 Agent 團隊全自動拆解任務、開發實作、
  並由 Auditor 獨立驗收。適用於：需求已經過 teamwork-preview 確認、準備進入全自動開發時。
  不適用於：需求尚未釐清（先用 teamwork-preview）、單一小任務（用 dev-task）。
---

# Teamwork Launch — Phase 2 全自動開發

## 適用時機

### When to Use
- Phase 1 (`teamwork-preview`) 已完成，`prompt_draft.md` 或 `BRIEFING.md` 已確認
- 準備啟動多角色 Agent 團隊進行全自動開發

### When NOT to Use
- 需求尚未釐清 → 先執行 `teamwork-preview`
- 單一小功能或 bug 修復 → 直接使用 `dev-task`
- 只需要架構討論 → 使用 `architect` skill

---

## 工作流程

### Step 1: 確認前置作業

1. 檢查 `.studio/memory/prompt_draft.md` 或 `.studio/memory/BRIEFING.md` 是否存在
2. 如果兩者都不存在，引導使用者先執行 `teamwork-preview`
3. 如果只有 `prompt_draft.md` 但沒有 `BRIEFING.md`，將 draft 轉換為 BRIEFING 格式

### Step 2: 啟動 Sentinel

呼叫 `sentinel` agent 進行專案初始化：
1. Sentinel 讀取或建立 `.studio/memory/BRIEFING.md`
2. Sentinel 確認驗收標準完整性
3. Sentinel 更新 `.studio/stage.txt` 為 `design` 或 `build`
4. Sentinel 將控制權移交給 Orchestrator

### Step 3: Orchestrator 接管

Orchestrator 啟動主迴圈：

```
1. 讀取 BRIEFING.md
2. 拆解為 Milestones → Tasks，寫入 plan.md
3. LOOP:
   a. 取出下一個 PENDING task（依照依賴順序）
   b. 標記為 RUNNING
   c. 呼叫對應的 Lead agent 或 subagent 執行
   d. 接收執行報告
   e. 成功 → 標記 COMPLETED
   f. 失敗 → 重試（最多 2 輪）或 ESCALATE 給使用者
   g. 更新 plan.md
4. 所有 tasks 完成 → 觸發 Auditor
```

### Step 4: Auditor 獨立驗收

1. Auditor 讀取 BRIEFING.md 的驗收標準
2. 逐項核對實作成果
3. 執行測試腳本（如有）
4. 判定結果：
   - **PASS** → 宣告開發完成 (Victory) 🏆，更新 `stage.txt` 為 `release`
   - **REJECT** → 附上具體退件原因，Orchestrator 建立修復任務，重新進入迴圈

### Step 5: 進入監控模式

告知使用者團隊已啟動，可透過以下方式監控進度：
- 讀取 `.studio/memory/plan.md` 查看任務狀態
- 讀取 `.studio/memory/progress.log` 查看事件日誌
- 讀取 `.studio/reviews/audit-*.md` 查看驗收報告

---

## Agent 調度對照表

| 任務類型 | 調度目標 | 對應 Skill |
|:--------|:---------|:----------|
| 需求分析與 PRD | product-strategist | `create-epic` |
| 架構決策與 ADR | architect | `arch-review` |
| 資料庫 Schema | data-lead | `db-design` |
| API 設計 | backend-lead | `api-design` |
| 前端實作 | frontend-lead | `dev-task` |
| 後端實作 | backend-lead | `dev-task` |
| 基礎設施 | devops-lead | — |
| 測試撰寫 | qa-lead | `test-gen` |
| 安全審查 | security-lead | `security-audit` |
| 最終驗收 | auditor | — |

---

## 記憶與狀態檔案

```
.studio/memory/
├── BRIEFING.md       # Sentinel 產出的專案任務書
├── prompt_draft.md   # Phase 1 產出的需求草案
├── plan.md           # Orchestrator 的執行計畫與進度
└── progress.log      # 事件時間序列日誌
```

---

## 注意事項

- Orchestrator 的重試上限為 2 輪，超過後會 ESCALATE 給使用者決定
- Auditor 絕對不會修改程式碼，只做驗證
- 所有 Agent 互動都會記錄在 `progress.log` 中
- 如果使用者想中途介入，可以直接修改 `plan.md` 的任務狀態或新增任務
