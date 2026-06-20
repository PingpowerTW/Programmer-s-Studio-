---
name: kickoff
description: >-
  專案啟動技能。掃描 codebase、偵測技術棧、辨識現有架構模式、建立專案上下文。
  適用於：新加入專案、首次對話、需要重新理解專案狀態時。
  不適用於：已有完整 .studio/ context 且專案無重大變更時，避免重複執行浪費 token。
---

# 專案啟動 (Kickoff)

> **Tier**: 3 — Workflow
> **階段標籤**: `[Phase: Context & Validation]`

## 適用時機 (When to Use)

- 首次接觸一個專案
- 對話交接後需要重建上下文
- 專案結構發生重大變更（新增 monorepo package、換框架等）
- `.studio/` 目錄不存在或內容過時

## 不適用時機 (When NOT to Use)

- `.studio/` 已存在且 `stage.txt` 內容正確 — 直接讀取即可
- 單純修 bug 或小改動，不需要全面掃描
- 已在同一對話中執行過 kickoff

---

## 執行步驟

### Step 1: 掃描目錄結構

Scan the project root for structure and frameworks:

```
# Key directories to check
src/ | app/ | pages/ | components/ | lib/ | server/ | api/
cmd/ | pkg/ | internal/          # Go
crates/ | src/                   # Rust
functions/ | firestore.rules     # Firebase
```

Identify monorepo vs single-package structure. Check for `turbo.json`, `nx.json`, `lerna.json`, `pnpm-workspace.yaml`.

### Step 2: 讀取依賴宣告

Read dependency manifests in priority order:

| File | Stack |
|------|-------|
| `package.json` | Node.js / React / Vue / Next / Nuxt |
| `requirements.txt` / `pyproject.toml` / `Pipfile` | Python / FastAPI / Django |
| `go.mod` | Go |
| `Cargo.toml` | Rust |
| `pubspec.yaml` | Flutter / Dart |
| `firebase.json` | Firebase project config |

Extract: framework versions, key dependencies, dev tooling (linter, formatter, bundler).

### Step 3: 辨識既有模式

Detect these patterns from code and config:

- **State Management**: Redux / Zustand / Pinia / Vuex / Context API
- **Routing**: Next.js App Router / Pages Router / Vue Router / React Router
- **Testing**: Jest / Vitest / Pytest / Go testing / Cypress / Playwright
- **Styling**: Tailwind / CSS Modules / Styled Components / SCSS
- **API Layer**: REST / GraphQL / tRPC / gRPC
- **ORM / DB**: Prisma / Drizzle / TypeORM / SQLAlchemy / Firestore

### Step 4: 偵測 CI/CD 設定

Check for:

```
.github/workflows/*.yml       # GitHub Actions
.gitlab-ci.yml                 # GitLab CI
Jenkinsfile                    # Jenkins
cloudbuild.yaml                # Google Cloud Build
firebase.json + .firebaserc    # Firebase Deploy
vercel.json / netlify.toml     # Edge deploy
Dockerfile / docker-compose.*  # Container
```

### Step 5: 產出專案上下文摘要

Generate a structured summary:

```markdown
## Project Context

- **Name**: {project-name}
- **Type**: {monorepo | single-package | serverless}
- **Stack**: {e.g., Next.js 14 + Tailwind + Prisma + PostgreSQL}
- **Testing**: {e.g., Vitest + Playwright}
- **CI/CD**: {e.g., GitHub Actions → Vercel}
- **Key Patterns**: {e.g., App Router, Server Components, Zustand}
- **Firebase**: {yes/no — if yes, list services: Firestore, Functions, Hosting}

### Detected Structure
{directory tree, depth 2}

### Dependencies (Top 10)
{ranked by importance, not alphabetical}
```

### Step 6: 初始化 `.studio/` 目錄

Create `.studio/` at project root with initial files:

```
.studio/
├── stage.txt          # Current phase: discovery | planning | implementation | review | release
├── review-mode.txt    # Review depth: full | quick | none
└── context.md         # Generated project context from Step 5
```

- Set `stage.txt` → `discovery`
- Set `review-mode.txt` → `full`
- Write `context.md` with the summary from Step 5
- Add `.studio/` to `.gitignore` if not already present

### Step 7: 建議下一步

Based on detected state, suggest next actions:

| 偵測狀態 | 建議 |
|----------|------|
| No tests found | 使用 `test-gen` skill 建立測試基礎設施 |
| No CI/CD | 建議設定基本 CI pipeline |
| Tech debt signals | 使用 debt audit (Phase 2) 掃描 |
| Has open issues / TODOs | 使用 `create-epic` skill 整理需求 |
| Ready to plan | 使用 `plan-sprint` skill 開始 sprint planning |

---

## 注意事項

- 大型 monorepo 只掃描相關 package，避免 token 爆量
- Firebase 專案特別注意 `firestore.rules` 和 `functions/` 目錄
- 如果 `.studio/context.md` 已存在，先比對再決定是否更新
- 產出結果寫入 artifact，方便後續對話參照
