---
name: create-epic
description: >-
  需求拆分技能。將功能需求拆解為 Epics → User Stories → Acceptance Criteria → Tasks
  的層級結構。適用於：收到新功能需求、規劃 roadmap、準備 sprint planning 前的需求整理。
  不適用於：已經有明確 task list 只需執行時（用 `dev-task`）、或需求仍在發散討論階段
  （先釐清範圍再拆分）。
---

# Epic / Story 拆分

> **Tier**: 3 — Workflow
> **階段標籤**: `[Phase: Context & Validation]` → `[Phase: Design Proposal]`

## 適用時機 (When to Use)

- 收到新的功能需求或 feature request
- 大型需求需要拆解為可執行的小單位
- 準備 sprint planning，需要估算粒度的 stories
- 需要明確的 acceptance criteria 來驗收

## 不適用時機 (When NOT to Use)

- 需求仍在發散階段（先收斂再拆）
- 純 bug fix — 直接用 `dev-task` skill
- 已有完整 task breakdown — 直接進入 `plan-sprint`

---

## 執行步驟

### Step 1: 收集需求描述

From user input, extract:

- **Feature name**: 簡短的功能名稱
- **Problem statement**: 要解決什麼問題？
- **Target users**: 誰會使用？
- **Scope boundaries**: 什麼在範圍內？什麼不在？
- **Constraints**: 技術限制、時間限制、相依性

If information is insufficient, ask clarifying questions before proceeding.

### Step 2: 拆解為 Epics

Break the feature into high-level capabilities (epics):

```markdown
## Epic: {EPIC-ID} {Epic Title}

**Goal**: {One sentence describing the epic's value}
**Scope**: {What's included and excluded}
**Dependencies**: {Other epics or external systems}
```

Guidelines:
- Each epic should be deliverable in 1-3 sprints
- Epic 數量通常 2-5 個，超過代表 feature 太大
- Epic 之間應盡量低耦合

### Step 3: 每個 Epic → User Stories

Write stories in standard format:

```markdown
### Story: {STORY-ID} {Story Title}

**As a** {role},
**I want** {goal/desire},
**So that** {benefit/value}.

**Size**: {XS/S/M/L/XL}
**Priority**: {P0/P1/P2/P3}
**Epic**: {EPIC-ID}
```

Story 品質檢查 (INVEST criteria):
- **I**ndependent — 可獨立開發和部署
- **N**egotiable — 細節可協商
- **V**aluable — 對使用者有價值
- **E**stimable — 可估算工時
- **S**mall — 一個 sprint 內可完成
- **T**estable — 有明確的驗收條件

### Step 4: 每個 Story → Acceptance Criteria

Write in Given/When/Then (Gherkin) format:

```gherkin
Given {precondition / initial context}
When {action / trigger}
Then {expected outcome}
```

Rules:
- 每個 story 至少 2 個 acceptance criteria
- 包含 happy path 和至少一個 edge case
- 涵蓋 error handling scenarios
- 如涉及 UI，描述可見的狀態變化

### Step 5: 每個 Story → Technical Tasks

Break stories into implementation tasks:

```markdown
#### Tasks for {STORY-ID}

- [ ] **{TASK-ID}** {Task description} ({XS/S/M} — {1-8}h)
      Tech notes: {implementation approach, files to modify}
- [ ] **{TASK-ID}** Write unit tests for {component} (S — 2-4h)
- [ ] **{TASK-ID}** Update API documentation (XS — 1h)
```

Task 粒度原則:
- 每個 task 應在 **半天內** 可完成（1-4h ideal）
- 測試是獨立 task，不要藏在實作裡
- 文件更新是獨立 task

### Step 6: 產出結構化文件

Write complete output to `.studio/backlog.md`:

---

## 範例產出

```markdown
# Feature: 使用者認證系統

## Epic: AUTH-E1 社群登入
**Goal**: 讓使用者可以用社群帳號快速登入
**Scope**: Google, GitHub OAuth; 不含 email/password
**Dependencies**: Firebase Authentication

### Story: AUTH-S1 Google OAuth 登入
**As a** 新使用者,
**I want** 用 Google 帳號一鍵登入,
**So that** 不需要記住另一組帳號密碼。

**Size**: M | **Priority**: P0 | **Epic**: AUTH-E1

**Acceptance Criteria**:

```gherkin
Given I am on the login page
When I click "Sign in with Google"
Then I am redirected to Google OAuth consent screen
And after approval, I am logged in and redirected to dashboard

Given I deny Google OAuth consent
When I am redirected back
Then I see an error message "登入已取消"
And I remain on the login page

Given I am already logged in
When I visit the login page
Then I am redirected to dashboard automatically
```

**Tasks**:
- [ ] **AUTH-T1** Set up Firebase Auth with Google provider (S — 2h)
- [ ] **AUTH-T2** Build login page UI with Google button (S — 3h)
- [ ] **AUTH-T3** Implement OAuth callback handler (M — 4h)
- [ ] **AUTH-T4** Add auth state persistence and redirect logic (S — 2h)
- [ ] **AUTH-T5** Write integration tests for login flow (M — 4h)
- [ ] **AUTH-T6** Update Firestore security rules for auth (S — 2h)

---

### Story: AUTH-S2 GitHub OAuth 登入
...
```

---

## ID 命名規則

| Level | Format | Example |
|-------|--------|---------|
| Epic | `{PREFIX}-E{N}` | `AUTH-E1` |
| Story | `{PREFIX}-S{N}` | `AUTH-S1` |
| Task | `{PREFIX}-T{N}` | `AUTH-T1` |

`{PREFIX}` = feature 的 2-4 字母縮寫（如 AUTH, DASH, PERF）。

## 產出位置

- Backlog → `.studio/backlog.md`
- 如有多個 feature，每個 feature 一個檔案: `.studio/backlog-{prefix}.md`
- Update `.studio/stage.txt` → `planning`

## 相關技能

- Sprint 規劃: `plan-sprint` skill
- 開始開發: `dev-task` skill
- 專案啟動: `kickoff` skill
