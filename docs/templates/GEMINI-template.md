# Programmer's Studio — 專案規則範本

> 本文件定義 Programmer's Studio 的專案級規則與工作流程。
> 請將此文件複製到你的專案根目錄，並命名為 `GEMINI.md`。

---

## 🏗️ Production Pipeline

專案開發遵循 5 個階段，狀態追蹤在 `.studio/stage.txt`：

| Stage | 說明 | Gate |
|-------|------|------|
| `discovery` | 需求收集、市場研究、可行性分析 | → Product Strategist 審查 |
| `design` | 架構設計、API 設計、DB schema、UI/UX wireframe | → Architect 審查 |
| `build` | 開發實作、sprint execution | → Tech Lead code review |
| `test` | QA 驗證、效能測試、安全性測試 | → QA Lead sign-off |
| `release` | 部署、changelog、monitoring | → Release checklist 完成 |

切換 stage：
```bash
echo "build" > .studio/stage.txt
```

---

## 📋 Review Intensity Modes

控制審查嚴格度，設定在 `.studio/review-mode.txt`：

| Mode | 行為 | 適用情境 |
|------|------|---------|
| `full` | 每個 checkpoint 都執行完整審查 | 正式開發、多人協作 |
| `lean` | 跳過 per-task review，只在 milestone 審查 | 快速迭代、原型期 |
| `solo` | 最低限度審查，只驗證 artifacts 存在 | 個人 side project、hackathon |

---

## 🔧 Coding Standards

### 通用規則
- **No magic numbers** — 所有常數必須有命名
- **Comments explain WHY, not WHAT** — 程式碼本身應自解釋
- **Boy Scout Rule** — 離開時比來時更乾淨
- **Single Responsibility** — 一個函數做一件事
- **Error handling is not optional** — 每個可能失敗的操作都要處理

### TypeScript / JavaScript
- Strict mode enabled (`strict: true` in tsconfig)
- No `any` — use `unknown` + type guards
- Prefer `const` over `let`, never `var`
- Use named exports over default exports
- Async/await over raw promises

### Python
- Type hints on all public functions
- Use `pathlib` over `os.path`
- Prefer `dataclass` or `pydantic` over raw dicts
- Use `logging` module, not `print()`
- Handle exceptions with specific types, never bare `except:`

### Go
- Always wrap errors with `fmt.Errorf("context: %w", err)`
- Use `context.Context` as first parameter
- Check goroutine leaks — use `errgroup` or `sync.WaitGroup`
- Prefer interfaces for dependencies (dependency injection)

### Rust
- Minimize `unsafe` blocks — document WHY when needed
- Use `thiserror` for library errors, `anyhow` for applications
- Prefer `&str` over `String` in function parameters
- Use `clippy` lints as CI gate

### React / Vue
- Components < 200 lines — split if larger
- No business logic in components — extract to hooks/composables
- Proper key props on lists (no index-as-key unless static)
- Use React.memo / computed wisely — profile before optimizing

### Firebase
- Security rules MUST be tested before deploy
- Never trust client-side data — validate in rules AND functions
- Use batched writes for multi-document operations
- Index composite queries

---

## 📝 Git Conventions

### Branch Naming
```
feature/PS-{id}-{short-description}
bugfix/PS-{id}-{short-description}
hotfix/PS-{id}-{short-description}
chore/{description}
```

### Commit Messages (Conventional Commits)
```
<type>(<scope>): <description>

[optional body]

[optional footer(s)]
```

Types: `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `chore`, `ci`, `build`

### PR Checklist
- [ ] Tests added/updated
- [ ] No console.log / print() left
- [ ] Error handling in place
- [ ] Types are correct (no `any`)
- [ ] Breaking changes documented
- [ ] Self-reviewed diff

---

## 📊 Decision Framework (ADL Priority)

做技術決策時，優先順序：

> **Stability > Explainability > Reusability > Scalability > Novelty**

- ❌ 不要為了「看起來聰明」增加複雜度
- ❌ 不要做無法驗證的改動
- ❌ 不要犧牲穩定性追求新潮

### VFM Scoring (Value-First Modification)

非 trivial 改動前，評分：

| 維度 | 權重 | 問題 |
|------|------|------|
| High Frequency | 3x | 每天都會用到？ |
| Failure Reduction | 3x | 防止重複性故障？ |
| User Burden | 2x | 減少使用者負擔？ |
| Self Cost | 2x | 節省未來的 tokens/time？ |

**Score < 50 → 不要做。**

---

## 🗂️ File-backed State & Memory

```
.studio/
├── stage.txt           # Current pipeline stage (discovery|design|build|test|release)
├── review-mode.txt     # Review intensity (full/lean/solo)
├── memory/             # Teamwork execution memory
│   ├── BRIEFING.md     # Project requirements & AC (created by Sentinel)
│   ├── prompt_draft.md # Phase 1 requirements draft
│   ├── plan.md         # Milestones & Tasks status tracking (created by Orchestrator)
│   └── progress.log    # MessageBus time-series event log
├── backlog/            # Epic and story markdown files
│   ├── epics/
│   └── stories/
├── sprints/            # Sprint plan and retro documents
├── adrs/               # Architecture Decision Records (ADR)
└── reviews/            # Code review, audit, and quality reports
```

---

## 🔗 Available Skills (Programmer's Studio)

### Tier 1 — 架構層
| Skill | 用途 |
|-------|------|
| `architect` | 系統架構決策、技術選型 |
| `product-strategist` | 需求分析、feature prioritization |
| `tech-lead` | Code review 標準、coding standards |

### Tier 2 — 領域負責人
| Skill | 用途 |
|-------|------|
| `frontend-lead` | Frontend 架構、component patterns |
| `backend-lead` | API/DB/service architecture |
| `devops-lead` | CI/CD、infrastructure |
| `qa-lead` | Testing strategy、quality gates |
| `data-lead` | Database design、data modeling |
| `security-lead` | Security audit、threat modeling |

### Tier 3 — 工作流程
| Category | Skills |
|----------|--------|
| PM | `kickoff`, `plan-sprint`, `create-epic`, `dev-task` |
| Review | `code-review`, `arch-review`, `perf-audit`, `security-audit`, `tech-debt`, `scope-check` |
| QA | `test-plan`, `test-gen`, `smoke-check` |
| Release | `release-check`, `changelog`, `hotfix` |
| Design | `api-design`, `db-design`, `reverse-doc`, `retro` |
| Firebase | `firebase-rules-review` |
| Teamwork | `teamwork-preview`, `teamwork-launch` |

---

## 👥 Available Subagents (自主子代理人)

當執行 `/teamwork-launch` 或複雜任務時，系統會自動在背景啟動或調度以下代理人角色：

| Agent 名稱 | 角色職責 | 主要工具 / 運作 |
|------------|----------|-----------------|
| `sentinel` | 專案指揮官 (Command) | 釐清需求，產出 `.studio/memory/BRIEFING.md` 專案任務書 |
| `orchestrator` | 協調大腦 (Orchestration) | 拆解任務為 `plan.md`，平行調度子 Lead，監控狀態與重試 |
| `auditor` | 獨立驗收稽核 (Audit) | 核對 `BRIEFING.md` 驗收標準，執行測試門禁，發出 PASS/REJECT |

---

## 🛡️ 自動化驗收門禁 (Hooks)

本專案在 `hooks/` 目錄下實作了自動化門禁驗證。當執行特定操作時會觸發這些腳本：

1. **機密靜態掃描器 (`validate-secrets.js`)**：在寫入代碼或推送前掃描 API Key 與明文密碼，避免安全洩漏。
2. **資料庫遷移校驗 (`validate-db-migrations.js`)**：驗證 SQL Migration 檔案名稱格式，禁止 `DROP DATABASE/TABLE` 等破壞性 DDL。
3. **API 契約校驗 (`validate-api-schema.js`)**：檢查 API YAML Spec 結構與 TypeScript 型別介面的語法及括號完整性。
