---
name: release-check
description: >-
  發布前完整檢查清單 — 對即將發布的版本執行結構化驗證，涵蓋測試、code review、changelog、
  breaking changes、migration guide、rollback plan、monitoring、feature flags、
  效能回歸、安全掃描等面向。產出 ✅/❌ 狀態表格與阻擋項目清單。
  適用於：版本發布前最終確認、release candidate 驗收、hotfix 發布前快速檢查。
  不適用於：日常開發中的 code review（用 code-review skill）、
  架構層級審查（用 arch-review skill）、或測試計畫制定（用 test-plan skill）。
---

# 發布檢查清單 (Release Checklist)

## 適用時機

- 版本即將發布到 production
- Release candidate 需要 sign-off
- Hotfix 發布前的快速驗證（可用 `--fast` 模式跳過非必要項）

## 不適用時機

- 日常 code review → 用 `code-review` skill
- 測試策略規劃 → 用 `test-plan` skill
- 架構變更審查 → 用 `arch-review` skill

---

## 執行流程

### Step 1: 確認發布範圍

```bash
# Identify commits since last release
git log $(git describe --tags --abbrev=0)..HEAD --oneline
```

- 確認所有 planned features 都已 merge
- 確認沒有 WIP commits 或 partial features

### Step 2: 逐項檢查

對以下每個項目標記 ✅ (pass) / ❌ (fail) / ⚠️ (warning) / ⏭️ (skipped)：

#### 2a. 測試驗證

| # | 檢查項目 | 狀態 | 備註 |
|---|---------|------|------|
| 1 | All unit tests pass | | |
| 2 | All integration tests pass | | |
| 3 | All E2E tests pass | | |
| 4 | Test coverage meets threshold (≥80%) | | |
| 5 | No flaky tests in recent runs | | |

#### 2b. Code Review

| # | 檢查項目 | 狀態 | 備註 |
|---|---------|------|------|
| 6 | No 🔴 critical findings open | | |
| 7 | All PRs approved and merged | | |
| 8 | No `TODO(release)` or `FIXME(release)` in code | | |
| 9 | No `console.log` / `print()` debugging left | | |

#### 2c. 文件與 Changelog

| # | 檢查項目 | 狀態 | 備註 |
|---|---------|------|------|
| 10 | CHANGELOG.md updated (use `changelog` skill) | | |
| 11 | Breaking changes documented | | |
| 12 | Migration guide written (if breaking changes exist) | | |
| 13 | API docs updated (OpenAPI / GraphQL schema) | | |
| 14 | README updated if needed | | |

#### 2d. 部署與維運

| # | 檢查項目 | 狀態 | 備註 |
|---|---------|------|------|
| 15 | Rollback plan documented | | |
| 16 | Rollback tested on staging | | |
| 17 | Monitoring & alerting configured | | |
| 18 | Health check endpoints verified | | |
| 19 | Feature flags configured for gradual rollout | | |
| 20 | Environment variables / secrets updated | | |

#### 2e. 效能與安全

| # | 檢查項目 | 狀態 | 備註 |
|---|---------|------|------|
| 21 | No performance regression (benchmark comparison) | | |
| 22 | Bundle size within threshold (frontend) | | |
| 23 | Security scan passed (dependencies) | | |
| 24 | No known CVEs in dependencies | | |
| 25 | OWASP top 10 checked (if applicable) | | |

### Step 3: 判定結果

```
Release Decision:
- ❌ any item = BLOCKED (must fix before release)
- ⚠️ only warnings = CONDITIONAL (document risk, PM sign-off needed)
- ✅ all items = GO (proceed with release)
```

### Step 4: 產出報告

產出檔案存放於 `.studio/reviews/release-check-v{version}-{date}.md`，包含：

1. **Summary**: GO / CONDITIONAL / BLOCKED
2. **Checklist table**: 完整狀態表
3. **Blockers**: 列出所有 ❌ 項目及修復方案
4. **Risks**: 列出所有 ⚠️ 項目及風險評估
5. **Sign-off**: 需要簽核的角色清單

---

## Rollback Plan 範本

```markdown
## Rollback Plan — v{version}

### Trigger Conditions
- Error rate > 5% for 10 minutes
- P0 bug reported by 3+ users
- Core functionality broken

### Steps
1. Revert deployment to previous version tag
2. Verify rollback with health check endpoints
3. Notify stakeholders via {channel}
4. Create incident ticket

### Database Rollback (if applicable)
- Run migration down: `{migration_down_command}`
- Verify data integrity: {verification_query}
```

---

## Fast Mode (Hotfix)

Hotfix 發布時使用精簡清單，只檢查項目：1, 2, 6, 10, 15, 17, 23。

---

## 相關 Skills

- `changelog` — 生成 changelog
- `hotfix` — hotfix 流程
- `test-plan` — 測試策略制定
- `security-audit` — 深度安全檢查
