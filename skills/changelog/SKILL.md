---
name: changelog
description: >-
  自動 Changelog 生成 — 從 conventional commits 解析並生成結構化 changelog，
  遵循 Keep a Changelog 格式。自動分組 Features、Bug Fixes、Performance、
  Breaking Changes 等類別，標注 scope 與 PR/issue 連結。
  適用於：版本發布前生成 changelog、sprint 結束產出變更摘要、release notes 撰寫。
  不適用於：非 conventional commits 格式的 repo（需先手動整理）、
  或需要產品導向的 release notes（需人工潤飾技術 changelog）。
---

# 自動 Changelog 生成

## 適用時機

- 版本發布前，需要生成 CHANGELOG.md
- Sprint 結束，產出變更摘要
- 配合 `release-check` skill 完成發布文件

## 不適用時機

- Repo 不使用 conventional commits → 需先手動分類
- 需要面向用戶的 release notes → changelog 產出後需人工潤飾
- 單一 commit 的 hotfix → 直接手寫即可

---

## 執行流程

### Step 1: 取得 Git Log

```bash
# Get last tag
LAST_TAG=$(git describe --tags --abbrev=0 2>/dev/null || echo "")

# Get commits since last tag (or all commits if no tag)
if [ -n "$LAST_TAG" ]; then
  git log ${LAST_TAG}..HEAD --pretty=format:"%H|%s|%an|%ai" --no-merges
else
  git log --pretty=format:"%H|%s|%an|%ai" --no-merges
fi
```

### Step 2: 解析 Conventional Commits

解析格式：`<type>(<scope>): <description>`

將 commits 分類到以下群組：

| Commit Type | Changelog Section | Emoji |
|-------------|-------------------|-------|
| `feat` | 🚀 Features | New functionality |
| `fix` | 🐛 Bug Fixes | Bug corrections |
| `perf` | ⚡ Performance | Performance improvements |
| `refactor` | ♻️ Refactoring | Code restructuring |
| `docs` | 📝 Documentation | Doc changes |
| `test` | ✅ Tests | Test additions/fixes |
| `chore` | 🔧 Chores | Maintenance tasks |
| `ci` | 👷 CI/CD | Pipeline changes |
| `build` | 📦 Build | Build system changes |
| `style` | 💄 Style | Formatting, no logic change |
| `BREAKING CHANGE` | 💥 Breaking Changes | Requires migration |

### Step 3: 識別 Breaking Changes

掃描以下兩種 pattern：

```
# Pattern 1: footer
feat(api): new auth flow

BREAKING CHANGE: removed legacy /auth endpoint

# Pattern 2: type with !
feat(api)!: new auth flow
```

### Step 4: 生成 Changelog

遵循 [Keep a Changelog](https://keepachangelog.com/) 格式：

```markdown
# Changelog

## [Unreleased]

## [1.2.0] - 2025-01-15

### 💥 Breaking Changes

- **api**: Removed legacy `/auth` endpoint; use `/v2/auth` instead ([#42](link))

### 🚀 Features

- **auth**: Add OAuth2 PKCE flow support ([#38](link))
- **dashboard**: Real-time notification panel ([#40](link))

### 🐛 Bug Fixes

- **cart**: Fix race condition on concurrent checkout ([#39](link))
- **i18n**: Correct Japanese locale date formatting ([#41](link))

### ⚡ Performance

- **query**: Optimize user search with composite index ([#37](link))

### ♻️ Refactoring

- **middleware**: Extract auth logic into reusable guard ([#36](link))
```

### Step 5: 輸出

1. **更新 CHANGELOG.md** — prepend 新版本 section 到現有檔案頂部
2. **Console summary** — 顯示統計：

```
Changelog for v1.2.0 (since v1.1.0):
  🚀 Features:         2
  🐛 Bug Fixes:        2
  ⚡ Performance:      1
  ♻️ Refactoring:      1
  💥 Breaking Changes: 1
  Total commits:       7
```

---

## 格式規範

每條 entry 格式：

```
- **{scope}**: {description} ([#{pr_number}](pr_link))
```

- 無 scope 時省略 bold 標記
- 有 issue/PR reference 時附加連結
- Breaking changes 額外加上遷移說明或指向 migration guide

---

## 版本號決定

根據 commits 建議 semver bump：

| 條件 | Bump |
|------|------|
| 有 `BREAKING CHANGE` | **Major** (x.0.0) |
| 有 `feat` | **Minor** (0.x.0) |
| 只有 `fix`, `perf`, `refactor` 等 | **Patch** (0.0.x) |

---

## 跨 Stack 注意事項

- **Monorepo**: 按 scope 分組，可選擇只產出特定 package 的 changelog
- **Firebase**: 標注 Firestore rules 或 Cloud Functions 的變更
- **Frontend**: 標注影響 bundle size 的變更

---

## 相關 Skills

- `release-check` — 發布前完整檢查
- `dev-task` — 開發流程含 conventional commits 規範
- `hotfix` — hotfix 的 changelog entry 通常是 `fix` 類型
