# Programmer's Studio

**Programmer's Studio** 是一個為 Gemini/Antigravity 打造的全功能軟體產品開發工作室插件。它將軟體開發團隊的角色（架構師、領域負責人、工程師、QA、DevOps、產品經理）抽象為一組結構化的 Skills 工作流，引導 AI 協同開發者從零到一完成產品的設計、開發、審查與發布。

本插件的靈感來源於 [Claude-Code-Game-Studios](https://github.com/Donchitos/Claude-Code-Game-Studios)，並針對全端產品開發與 Antigravity 的插件機制進行了全面優化。

---

## 🏗️ 核心架構與角色分工 (Skill Tiers)

本系統共包含 28 個 functional skills，劃分為三個決策層級：

### Tier 1 — Architect Skills (策略決策層)
高層架構與方向決策。
- **[architect](skills/architect/SKILL.md)**：系統架構決策、技術選型、架構決策記錄 (ADR) 審查。
- **[product-strategist](skills/product_strategist/SKILL.md)**：需求分析、功能優先級排列與 Scope 管理，內含價值評估矩陣 (VFM)。
- **[tech-lead](skills/tech_lead/SKILL.md)**：代碼審查標準制定、技術債管理與 Coding Standards 實施。

### Tier 2 — Lead Skills (領域負責人層)
各專業技術領域的規範與守門人。
- **[frontend-lead](skills/frontend_lead/SKILL.md)**：前端架構（React/Next.js/Vue/Nuxt）、組件設計模式與效能預算。
- **[backend-lead](skills/backend_lead/SKILL.md)**：API 設計模式、服務層分層設計與異步任務佇列規範。
- **[data-lead](skills/data_lead/SKILL.md)**：資料庫選型、Schema 設計、索引策略與 Firestore collection 設計。
- **[devops-lead](skills/devops_lead/SKILL.md)**：CI/CD 流程、Docker 最佳實踐、環境管理與部署策略。
- **[qa-lead](skills/qa_lead/SKILL.md)**：自動化測試策略、Bug 嚴重度分級與 Quality Gates 定義。
- **[security-lead](skills/security_lead/SKILL.md)**：安全審計（OWASP Top 10）、威脅建模（STRIDE）與驗證授權設計。

### Tier 3 — Workflow Skills (執行層)
具體可執行的工作流程，分為五大類別：

| 類別 | Skills | 說明 |
| :--- | :--- | :--- |
| **專案管理 (PM)** | `kickoff`, `plan-sprint`, `create-epic`, `dev-task` | 專案初始化、需求拆分與開發任務執行 |
| **審查與分析 (Review)** | `code-review`, `arch-review`, `perf-audit`, `security-audit`, `tech-debt`, `scope-check` | 代碼審查、效能與安全審計、技術債與 Scope Creep 監控 |
| **品質與測試 (QA)** | `test-plan`, `test-gen`, `smoke-check` | 測試計畫制定、測試代碼生成與快速冒煙測試 |
| **發布與部署 (Release)** | `release-check`, `changelog`, `hotfix` | 發布前檢查清單、自動 Changelog 生成與緊急修復 |
| **設計與文件 (Design)** | `api-design`, `db-design`, `reverse-doc`, `retro` | API 與 DB Schema 設計、逆向文件生成與 Sprint 回顧 |
| **Firebase 特定** | `firebase-rules-review` | Firebase 安全規則（Security Rules）審查 |

---

## 🚀 核心開發工作流 (Standard Workflow)

建議在日常開發中遵循以下五個階段的工作流：

### 階段一：啟動與盤點 (Discovery)
1. 進入專案目錄，執行 `kickoff` 來偵測技術棧並建立專案上下文。
2. 使用 `reverse-doc` 掃描既有代碼以自動生成系統架構圖與 API 文件。

### 階段二：需求拆分與規劃 (Design)
1. 收到新功能需求時，呼叫 `create-epic` 將需求拆分為 Epics → User Stories → Tasks。
2. 呼叫 `plan-sprint` 將 Tasks 估算工時（T-Shirt sizing）並排入當前 Sprint。
3. 若涉及架構或 DB 變更，呼叫 `api-design`、`db-design` 或 `arch-review` 產出設計規格書。

### 階段三：實作與開發 (Build)
1. 使用 `dev-task` 開始執行特定的 task。該工作流會引導你建立 `feature/` 分支、實作代碼、編寫測試並進行提交（提交訊息需符合 Conventional Commits 規範）。
2. 在實作新功能的同時，遵守**童子軍法則 (Boy Scout Rule)**，順手清理程式碼中的小技術債。

### 階段四：代碼審查與品質守門 (Test)
1. 發起 PR 前，執行 `smoke-check` 進行本地類型檢查、Lint 與冒煙測試。
2. 呼叫 `code-review` 對變更檔案進行 8 大維度的結構化審查，並分類為 🔴 Critical、🟡 Medium、🟢 Low。
3. 若有必要，可分別呼叫 `perf-audit` 檢查 N+1 查詢與記憶體洩漏，或呼叫 `security-audit` 進行依賴漏洞掃描。

### 階段五：發布與回顧 (Release & Retro)
1. 發布前，執行 `release-check` 逐一驗證測試覆蓋率、遷移腳本與回滾計畫。
2. 執行 `changelog` 自動從 Conventional Commits 解析並產出發布日誌。
3. Sprint 結束後，執行 `retro` 蒐集團隊 Feedback，追蹤上次 Action Items，並更新 Velocity 趨勢指標。

---

## ⚙️ 專案級配置 (GEMINI.md & .studio/)

為了使插件正常運作，應在專案根目錄下配置以下內容：

### 1. GEMINI.md
專案級別的開發規則文件。你可以直接從此插件的 [GEMINI-template.md](docs/templates/GEMINI-template.md) 複製範本至專案根目錄並命名為 `GEMINI.md`。它定義了該專案的技術棧、程式碼規範、Git 分支命名慣例，以及團隊的決策框架：
- **ADL 優先順序**：`Stability > Explainability > Reusability > Scalability > Novelty`。
- **VFM 價值評分表**：評估新增功能或改動是否具備足夠價值（Score >= 50 始可執行）。

### 2. .studio/ 狀態資料夾
用於持久化儲存當前專案的開發狀態，結構如下：
```
.studio/
├── stage.txt           # 當前開發階段 (discovery | design | build | test | release)
├── review-mode.txt     # 審查模式 (full | lean | solo)
├── backlog/            # 需求池 (Epics & Stories markdown)
├── sprints/            # Sprint 規劃與 retro 文件
├── adrs/               # 系統架構決策記錄 (ADR)
└── reviews/            # Code review 報告
```

你可以透過修改 `.studio/stage.txt` 或 `.studio/review-mode.txt` 來動態調整 AI 的審查行為與開發階段。

---

## 📥 安裝與載入

本插件為全域級別插件，請將所有檔案放置於以下路徑：
```
~/.gemini/config/plugins/programmers-studio/
├── plugin.json
└── skills/
    ├── architect/
    ├── product_strategist/
    ...
```
放置完成後，重新啟動 Antigravity 工作階段，系統將會自動載入並啟用這 28 個 skills。
