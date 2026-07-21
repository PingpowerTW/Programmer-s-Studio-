---
name: teamwork-preview
description: >-
  Teamwork Framework Phase 1 — 對話式需求釐清。透過結構化面試將模糊需求轉化為嚴謹的
  prompt_draft.md 與可測試的驗收標準 (Acceptance Criteria)，為 Phase 2 全自動開發做準備。
  適用於：啟動複雜新專案、需求不明確時、多角色協作前的前置作業。
  不適用於：需求已經明確且有完整 BRIEFING.md 時（直接用 teamwork-launch）、
  單一小修改（直接用 dev-task）。
---

# Teamwork Preview — Phase 1 需求釐清

## 適用時機

### When to Use
- 啟動一個全新的複雜開發專案
- 使用者的需求描述模糊、有多種可能的解讀方式
- 準備使用 Agent Team 進行全自動開發前的前置作業

### When NOT to Use
- 需求已明確且已有 `BRIEFING.md` → 直接執行 `teamwork-launch`
- 單一 bug 修復或小功能 → 直接使用 `dev-task`
- 純架構討論 → 使用 `architect` skill

---

## 工作流程

### Step 1: 進入面試模式 (Elicit Idea)

向使用者提出 3-5 個關鍵問題來消除模糊。問題必須具體且有選項引導：

**必問問題：**
1. **目標**：這個專案要解決什麼具體問題？預期的核心功能是什麼？
2. **技術棧**：前端用 React/Vue/純 HTML？後端用 Node/Python/Go？資料庫用什麼？
3. **範圍**：這是 MVP（最小可行產品）還是完整產品？有哪些功能是 P0 必做的？
4. **使用者**：目標使用者是誰？有沒有身分認證需求？
5. **限制**：有沒有效能要求、安全合規需求、或第三方 API 整合？

**追問原則：**
- 如果使用者說「做一個論壇」→ 追問：「需要使用者註冊嗎？有文章分類嗎？需要留言功能嗎？」
- 如果使用者說「做一個 Dashboard」→ 追問：「資料來源是什麼？需要即時更新嗎？有權限控制嗎？」

### Step 2: 定義完整性 (Determine Integrity)

確認關鍵的技術完整性問題：
- 是「用假資料 demo」還是「連接真實資料庫」？
- 是「純前端靜態頁」還是「前後端分離且有 API」？
- 測試要求：需要自動化測試嗎？覆蓋率目標是多少？

### Step 3: 產出 prompt_draft.md

收集完畢後，在 `.studio/memory/` 產出 `prompt_draft.md`，內容必須包含：

```markdown
# Prompt Draft — {專案名稱}

## 📌 Project Request
{清晰、無歧義的專案描述}

## ✅ Acceptance Criteria
至少 3 條可被程式或腳本測試的具體驗收標準：
1. Given {前提條件}, When {觸發行為}, Then {預期結果}
2. ...
3. ...

## 🔧 Technical Stack
- Frontend: {framework}
- Backend: {framework}
- Database: {type}
- Deployment: {target}

## 🚫 Out of Scope
- {明確排除的功能}

## 📋 Rules & Integrity
- {技術限制、coding standards}
- {是否需要真實資料 vs mock}
```

### Step 4: 引導至 Phase 2

1. 向使用者展示 `prompt_draft.md` 的完整內容
2. 詢問是否需要調整
3. 確認無誤後，提示使用者：

> 「需求已確認完畢。請輸入 `/teamwork-launch` 或呼叫 `teamwork-launch` 來啟動全自動開發團隊。」

---

## 注意事項

- 驗收標準必須是**可測試的**，不接受「使用者體驗良好」這類主觀描述
- 每個驗收標準應對應到至少一個可自動化的檢查點
- `prompt_draft.md` 存放路徑：`.studio/memory/prompt_draft.md`
- 如果使用者中途改變想法，更新 draft 而非建立新檔案
