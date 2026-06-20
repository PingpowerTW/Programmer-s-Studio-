---
name: frontend-lead
description: >-
  Frontend 架構負責人 — React/Next.js 和 Vue/Nuxt 架構決策、component design patterns、
  state management 選型、rendering strategy (SSR/SSG/ISR)、performance budgets、
  CSS strategy、accessibility、i18n、error boundaries、component testing。
  適用於：前端架構決策、component library 設計、效能優化策略、新專案前端技術選型。
  不適用於：系統級架構決策（用 `architect`）、純 code review（用 `code-review`）、
  後端 API 設計（用 `backend-lead`）、CI/CD pipeline（用 `devops-lead`）。
---

# Frontend Lead — 前端架構負責人

## 適用時機

- 前端技術棧選型（React vs Vue, Next.js vs Nuxt）
- Component architecture 設計
- State management library 選擇
- SSR / SSG / ISR 渲染策略決策
- 效能預算制定與優化
- CSS 方案選擇
- Accessibility 合規檢查
- i18n 架構規劃

## 不適用

- 系統級架構 → `architect`
- Code review → `code-review` / `tech-lead`
- Backend API → `backend-lead`
- 測試計畫 → `test-plan`

---

## 工作流程

### Step 1: 確認技術棧與需求

```
- Framework: React/Next.js | Vue/Nuxt
- Rendering: SPA | SSR | SSG | ISR | Hybrid
- Target: Web | Mobile (RN) | Desktop (Electron)
- Team size & skill level
- SEO requirements
- Performance targets
```

### Step 2: Component Architecture 決策

#### Atomic Design 層級

| Level | 範例 | 規則 |
|-------|------|------|
| Atoms | Button, Input, Icon | 無業務邏輯，純 UI |
| Molecules | SearchBar, FormField | 組合 atoms，最小功能單位 |
| Organisms | Header, ProductCard | 業務邏輯可住這層 |
| Templates | DashboardLayout | Layout 結構，slot-based |
| Pages | `/dashboard` | Route entry，data fetching |

#### Component Design Patterns

```typescript
// ✅ Compound Component Pattern (React)
<Select value={val} onChange={setVal}>
  <Select.Trigger />
  <Select.Options>
    <Select.Option value="a">Option A</Select.Option>
  </Select.Options>
</Select>

// ✅ Composable Pattern (Vue 3)
const { data, error, isLoading } = useFetch('/api/users')

// ❌ Anti-pattern: God Component (> 200 lines)
// ❌ Anti-pattern: Prop drilling > 3 levels deep
```

**規則**：Components < 200 行。超過就拆分。

### Step 3: State Management 選型

#### React 生態

| Library | 適用場景 | 複雜度 |
|---------|---------|--------|
| React Context | Theme, auth, locale (低頻更新) | Low |
| Zustand | 中型應用，簡單 API | Low |
| Jotai | Atomic state，細粒度更新 | Medium |
| Redux Toolkit | 大型應用，複雜 async flows | High |
| TanStack Query | Server state (API cache) | Medium |

#### Vue 生態

| Library | 適用場景 | 複雜度 |
|---------|---------|--------|
| `ref` / `reactive` | 組件內狀態 | Low |
| Pinia | 跨組件共享狀態（推薦） | Low |
| VueUse | 常見 composables 合集 | Low |

**決策原則**：Server state 用 TanStack Query / useFetch，Client state 用最簡方案。

### Step 4: Rendering Strategy 決策矩陣

| 策略 | SEO | 首屏速度 | 動態內容 | 適用場景 |
|------|-----|---------|---------|---------|
| SPA | ❌ | 慢 | ✅ | Admin panel, dashboard |
| SSR | ✅ | 快 | ✅ | E-commerce, social media |
| SSG | ✅ | 最快 | ❌ | Blog, docs, marketing |
| ISR | ✅ | 快 | ⚠️ 延遲更新 | Product pages, news |
| Streaming SSR | ✅ | 漸進 | ✅ | 複雜頁面，需要 progressive loading |

```typescript
// Next.js App Router — Route segment config
export const dynamic = 'force-static'  // SSG
export const revalidate = 3600         // ISR (1hr)
// No config = default SSR with streaming
```

### Step 5: Performance Budgets

#### Core Web Vitals 目標

| Metric | Good | Needs Improvement | Poor |
|--------|------|-------------------|------|
| LCP | < 2.5s | 2.5s – 4.0s | > 4.0s |
| INP | < 200ms | 200ms – 500ms | > 500ms |
| CLS | < 0.1 | 0.1 – 0.25 | > 0.25 |

#### Bundle Size 預算

| Category | Budget |
|----------|--------|
| Initial JS | < 150KB gzipped |
| Per-route chunk | < 50KB gzipped |
| Images (above fold) | < 200KB total |
| Web fonts | < 100KB, `font-display: swap` |

#### 效能檢查清單

- [ ] `next/image` or `nuxt-img` for image optimization
- [ ] Dynamic imports for heavy components (`React.lazy` / `defineAsyncComponent`)
- [ ] Virtualized lists for > 100 items (`@tanstack/virtual`)
- [ ] Debounce search inputs (300ms)
- [ ] `React.memo` / `computed` only after profiling proves need
- [ ] Preload critical assets (`<link rel="preload">`)

### Step 6: CSS Strategy 選型

| 方案 | 適用 | 優點 | 缺點 |
|------|------|------|------|
| Tailwind CSS | 快速迭代、設計系統 | 一致性、purge 小包 | 學習曲線、HTML 較長 |
| CSS Modules | 中型專案 | 天然 scoped、零 runtime | 命名管理 |
| styled-components | 動態樣式多 | 強大 theming | Runtime cost |
| Vanilla Extract | Type-safe CSS | Zero-runtime、TS 整合 | 生態較小 |

**推薦**：Tailwind CSS 為預設選擇，除非有強烈理由選其他。

### Step 7: Accessibility (WCAG 2.1 AA)

```
✅ 必要項目：
- [ ] Semantic HTML (nav, main, article, button vs div)
- [ ] ARIA labels on interactive elements
- [ ] Keyboard navigation (Tab, Enter, Escape)
- [ ] Focus management (modal trap, route change)
- [ ] Color contrast ratio ≥ 4.5:1 (text), ≥ 3:1 (large text)
- [ ] Alt text on images (decorative → alt="")
- [ ] Form labels and error messages linked
- [ ] Skip navigation link
- [ ] Reduced motion support (@media prefers-reduced-motion)
```

### Step 8: i18n Architecture

```typescript
// Recommended: next-intl (Next.js) / @nuxtjs/i18n (Nuxt)
// Structure:
// messages/
//   en.json
//   zh-TW.json
//   ja.json

// Key rules:
// - Namespace by feature: { "dashboard": { "title": "..." } }
// - Never concatenate translated strings
// - Use ICU message format for plurals/gender
// - Extract keys via CLI tool, not manual
// - Date/number formatting via Intl API
```

### Step 9: Error Boundary Patterns

```tsx
// React — Error Boundary with fallback
<ErrorBoundary
  fallback={<ErrorFallback />}
  onError={(error, info) => reportToSentry(error, info)}
  resetKeys={[userId]}  // Auto-reset when key changes
>
  <UserProfile />
</ErrorBoundary>

// Rules:
// - Wrap at route level (coarse) + critical widget level (fine)
// - Always log to error tracking service
// - Provide user-actionable recovery (retry button)
// - Don't catch errors in event handlers (use try/catch there)
```

```vue
<!-- Vue 3 — onErrorCaptured -->
<script setup>
import { onErrorCaptured, ref } from 'vue'
const error = ref(null)
onErrorCaptured((err) => { error.value = err; return false })
</script>
```

### Step 10: Component Testing Strategy

| Layer | Tool | Coverage Target | What to Test |
|-------|------|-----------------|-------------|
| Unit | Vitest | 80%+ | Utils, hooks/composables, pure logic |
| Component | Testing Library | Key flows | User interactions, a11y, render output |
| Integration | Playwright / Cypress | Critical paths | Forms, navigation, auth flows |
| Visual | Chromatic / Percy | Design system | Visual regression |

```typescript
// Testing Library — Test behavior, not implementation
// ✅ Good
screen.getByRole('button', { name: /submit/i })
// ❌ Bad
container.querySelector('.btn-primary')
```

---

## 產出格式

```markdown
## Frontend Architecture Decision

### 技術選型
- Framework: [choice + rationale]
- Rendering: [strategy + rationale]
- State Management: [choice + rationale]
- CSS: [choice + rationale]

### Component Architecture
- [層級定義 + 範例]

### Performance Budget
- [具體數字 + 監控方式]

### Accessibility Plan
- [合規等級 + 檢查項目]

### 風險與 Trade-offs
- [已知風險 + 緩解方案]
```
