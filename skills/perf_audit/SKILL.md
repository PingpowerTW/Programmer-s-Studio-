---
name: perf-audit
description: >-
  效能分析 — 對系統進行結構化效能審查，涵蓋 bundle size、query optimization、memory leaks、
  rendering performance。產出量化瓶頸報告含 Lighthouse scores、Core Web Vitals、SQL EXPLAIN 分析、
  N+1 detection、React Profiler / Vue devtools 結果。適用於效能退化調查、上線前效能驗證、
  定期效能健檢。不適用於純架構決策（用 `architect`）、程式碼風格問題（用 `code-review`）、
  或安全性問題（用 `security-audit`）。
---

# 效能分析 (Performance Audit)

## When to Use
- 頁面載入速度退化或使用者回報卡頓
- 上線前效能驗證 (pre-release gate)
- API response time 超過 SLA
- 記憶體使用量持續成長 (memory leak 疑慮)
- Bundle size 顯著增長
- 定期效能健檢 (quarterly)

## When NOT to Use
- 需求尚不明確，還在 discovery 階段
- 純 UI/UX 問題（用 `code-review` 或 UX audit）
- 安全性漏洞（用 `security-audit`）
- 架構層級重構（用 `architect` + `arch-review`）

---

## 工作流程

### Step 1: 識別效能類別

確認問題屬於哪個 category：

| Category | 常見症狀 | 主要工具 |
|----------|---------|---------|
| Frontend Rendering | FPS 下降、Layout Shift、長 paint time | Lighthouse, React Profiler, Vue devtools |
| Backend Query | API latency 高、DB slow query | SQL EXPLAIN, query logging, APM |
| Network | TTFB 高、payload 過大、waterfall 瓶頸 | Chrome DevTools Network, WebPageTest |
| Memory | 持續增長的 heap、detached DOM nodes | Chrome Memory tab, heapdump |
| Bundle Size | 首次載入過慢、chunk 過大 | webpack-bundle-analyzer, source-map-explorer |

### Step 2: 建立 Baseline Metrics

**Frontend (Core Web Vitals):**
```bash
# Lighthouse CLI
npx lighthouse https://example.com --output=json --output-path=./baseline.json

# Or via Chrome DevTools > Lighthouse tab
```

Target thresholds:
- **LCP** (Largest Contentful Paint): < 2.5s
- **INP** (Interaction to Next Paint): < 200ms
- **CLS** (Cumulative Layout Shift): < 0.1
- **FCP** (First Contentful Paint): < 1.8s
- **TTFB** (Time to First Byte): < 800ms

**Backend:**
```sql
-- PostgreSQL: enable slow query log
SET log_min_duration_statement = 200; -- log queries > 200ms

-- MySQL: slow query log
SET GLOBAL slow_query_log = 'ON';
SET GLOBAL long_query_time = 0.2;
```

**Bundle size baseline:**
```bash
# Next.js
npx next build && npx @next/bundle-analyzer
# Vite
npx vite-bundle-visualizer
```

### Step 3: Profile & 識別瓶頸

**N+1 Query Detection:**
```python
# Django: use django-debug-toolbar or django-silk
# Check: if a page makes N+1 queries for N related objects
# Fix: use select_related() / prefetch_related()
```

```javascript
// Prisma: use findMany with include instead of loops
// ❌ Bad
for (const user of users) {
  const posts = await prisma.post.findMany({ where: { authorId: user.id } });
}
// ✅ Good
const usersWithPosts = await prisma.user.findMany({ include: { posts: true } });
```

**React Profiler:**
```jsx
import { Profiler } from 'react';

function onRender(id, phase, actualDuration) {
  if (actualDuration > 16) { // > 1 frame at 60fps
    console.warn(`Slow render: ${id} took ${actualDuration}ms`);
  }
}

<Profiler id="MyComponent" onRender={onRender}>
  <MyComponent />
</Profiler>
```

**Memory leak detection:**
```javascript
// Chrome DevTools > Memory > Heap snapshot
// Take snapshot → perform action → take snapshot → compare
// Look for: detached DOM trees, growing arrays, event listener count
```

### Step 4: 分類 Findings

| Severity | Threshold | Action |
|----------|-----------|--------|
| 🔴 Critical | > 500ms latency / LCP > 4s / memory leak confirmed | Fix immediately |
| 🟡 Medium | > 200ms latency / LCP > 2.5s / bundle > 500KB | Fix this sprint |
| 🟢 Low | > 100ms latency / LCP > 1.8s / minor optimization | Add to backlog |

### Step 5: 建議優化方案

每個 finding 必須包含：
1. **問題描述** — 量化的效能數據
2. **Root cause** — 為什麼慢
3. **建議方案** — 具體的修改方式
4. **預期改善** — 預估改善幅度 (e.g., "LCP from 4.2s → ~2.1s")
5. **風險** — 改動的副作用

### Step 6: 建立 Benchmark Tests

```javascript
// Vitest benchmark example
import { bench, describe } from 'vitest';

describe('API Response Time', () => {
  bench('GET /api/users', async () => {
    await fetch('/api/users');
  }, { time: 5000, iterations: 100 });
});
```

```python
# pytest-benchmark example
def test_query_performance(benchmark):
    result = benchmark(lambda: db.query(User).filter_by(active=True).all())
    assert len(result) > 0
```

---

## 產出格式

```markdown
# Performance Audit Report — {Project} ({Date})

## Summary
| Metric | Baseline | Current | Target | Status |
|--------|----------|---------|--------|--------|

## Findings
### 🔴 Critical
### 🟡 Medium
### 🟢 Low

## Recommendations (prioritized)
## Benchmark Test Plan
```

---

## 相關 Skills
- `code-review` — 程式碼品質問題
- `architect` — 架構層效能改善
- `test-plan` — 效能測試計畫整合
