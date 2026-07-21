# Programmer's Studio (v2.0)

**Programmer's Studio** 是一個為 Gemini/Antigravity 打造的全功能、多角色自主軟體開發工作室插件。它將軟體開發團隊的關鍵角色（指揮官、協調大腦、架構師、領域負責人、工程師、QA、DevOps、產品經理）抽象為一組結構化的 **Skills (工作流)** 與 **Autonomous Subagents (自主代理人)**，實現了需求釐清、自動化任務分派、程式碼實作、多重品質門禁 (Hooks) 攔截與獨立 UAT 自動化驗收的開發閉環。

本插件的靈感來源於 [Claude-Code-Game-Studios](https://github.com/Donchitos/Claude-Code-Game-Studios)，並針對全端產品開發與 Antigravity 的多代理人協作機制進行了全面優化。

---

## 📥 安裝與啟用指南

本插件支援全域載入，請在目標主機上執行以下步驟進行安裝：

### 1. 複製專案
在終端機中複製儲存庫：
```bash
git clone https://github.com/PingpowerTW/Programmer-s-Studio-.git
```

### 2. 放置於全域插件目錄
將複製下來的資料夾更名為 `programmers-studio` 並移至 Antigravity 插件目錄下：
- **Windows 系統路徑**：
  `C:\Users\<您的使用者名稱>\.gemini\config\plugins\programmers-studio`
- **macOS / Linux 系統路徑**：
  `~/.gemini/config/plugins/programmers-studio`

> **重要目錄結構確認**：
> ```text
> programmers-studio/
> ├── plugin.json
> ├── README.md
> ├── agents/             # Sentinel, Orchestrator, Auditor 代理人設定
> ├── skills/             # 28 個 functional skills 描述
> ├── hooks/              # 自動化安全與合規校驗腳本 (.js)
> └── docs/templates/     # 專案規則、PRD、ADR 範本
> ```

### 3. 重啟會話
安裝完成後，重啟或開啟一個全新的 Antigravity 會話。系統啟動時會自動偵測 `plugin.json`，並成功載入所有 Skills 與 Subagents。

---

## 🏗️ 團隊架構與角色職責

### Tier 0 — Command & Orchestration (指揮與調度層)
- **[sentinel](agents/sentinel/agent.json) (專案指揮官)**：第一線需求接觸。負責釐清使用者模糊需求並產出任務書 `BRIEFING.md`。
- **[orchestrator](agents/orchestrator/agent.json) (協調大腦)**：將目標拆解為 Milestones 與 Tasks (`plan.md`)，循序調度 Lead 執行並追蹤狀態。
- **[auditor](agents/auditor/agent.json) (品質稽核員)**：獨立驗收門禁。**絕不撰寫代碼**，專職運行測試與對照 Acceptance Criteria 判定 `PASS` 或 `REJECT` 退件。

### Tier 1 — Directors (策略決策層)
- **[architect](skills/architect/SKILL.md)**：架構決策與選型，審查 ADR 決策書。
- **[product-strategist](skills/product_strategist/SKILL.md)**：商業邏輯與 VFM（價值評估）矩陣控管。
- **[tech-lead](skills/tech_lead/SKILL.md)**：制定 Code 規範與技術債評估。

### Tier 2 — Leads (領域負責人)
- **[frontend-lead](skills/frontend_lead/SKILL.md)**：前端 React/Next.js/Vue/Nuxt 狀態與效能把關。
- **[backend-lead](skills/backend_lead/SKILL.md)**：後端 API 設計、MVC 架構與緩存策略。
- **[data-lead](skills/data_lead/SKILL.md)**：資料庫選型、Schema 設計與 Migration 策略。
- **[devops-lead](skills/devops_lead/SKILL.md)**：CI/CD 流程、Docker 實踐與 Secrets 控管。
- **[qa-lead](skills/qa_lead/SKILL.md)**：測試覆蓋率（強制 80% 門檻）與 Bug 分級。
- **[security-lead](skills/security_lead/SKILL.md)**：OWASP Top 10 安全審計。

---

## 🚀 核心協作工作流 (Teamwork Workflow)

若要啟動全自動的多代理人開發流程，請在專案中執行以下兩階段工作流：

### 階段一：對話式需求釐清 (Phase 1)
在對話框中輸入：
> `/teamwork-preview`

1. AI 會扮演 `product-manager` 與 `sentinel` 向你提出 3-5 個關鍵問題（釐清技術棧、驗收條件與開發範疇）。
2. 對話完畢後，AI 會在 `.studio/memory/prompt_draft.md` 中產出需求草案。

### 階段二：全自動開發與驗收 (Phase 2)
當你確認草案內容無誤後，輸入：
> `/teamwork-launch`

1. **Sentinel** 啟動並產出 `.studio/memory/BRIEFING.md`（專案任務書）。
2. **Orchestrator** 拆解任務至 `.studio/memory/plan.md`，並開始調度背景 Subagents。
3. Subagents 各司其職完成程式碼後，**Auditor** 接手執行測試與 AC 核對：
   - 驗收通過：宣告 Victory 🏆 並更新專案狀態為 `release`。
   - 驗收失敗：給予 Reject 反饋並發派修復任務給 Orchestrator（最多 2 輪重試）。

---

## 🛡️ 自動化驗收門禁 (Hooks)

本插件於 `hooks/` 目錄下定義了三個生產級品質防禦門禁。系統在寫入檔案或推送前會自動呼叫：

1. **[validate-secrets.js](hooks/validate-secrets.js) (機密靜態掃描器)**：
   - 自動掃描程式碼內容，防止包含 OpenAI、Google API 金鑰、或明文 DB 密碼 URL 被提交至 GitHub。
2. **[validate-db-migrations.js](hooks/validate-db-migrations.js) (資料庫遷移校驗器)**：
   - 靜態解析 SQL DDL，禁止包含 `DROP TABLE`、`DROP DATABASE` 等破壞性動作，並驗證 Schema 名稱是否以 `YYYYMMDD` 格式日期開頭。
3. **[validate-api-schema.js](hooks/validate-api-schema.js) (API 契約校驗器)**：
   - 驗證 OpenAPI YAML 語法結構，以及 TypeScript 型別聲明的括號完整度，防止前後端型別不對稱。

---

## ⚙️ 新專案端配置說明 (GEMINI.md)

要在任何新專案中啟用此 Studio 插件：

1. 將此插件內的 [GEMINI-template.md](docs/templates/GEMINI-template.md) 複製到你的新專案根目錄，並命名為 `GEMINI.md`。
2. 開啟對話會話並輸入 `執行 kickoff`，系統會自動在專案目錄下建立 `.studio/` 目錄以追蹤專案狀態。
3. 使用 `/teamwork-preview` 開始你的第一個功能開發。
