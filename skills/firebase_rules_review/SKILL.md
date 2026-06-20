---
name: firebase-rules-review
description: >-
  Firebase Security Rules 審查 — 讀取 firestore.rules / storage.rules，檢查常見 anti-patterns
  （open rules、missing auth checks），驗證 collection-level access control、write validation、
  missing rules，搭配 emulator 測試 rules coverage。適用於 deploy 前安全檢查、新增 collection 後
  rules 更新、auth 流程變更後驗證、定期安全審計。不適用於一般程式碼審查（用 `code-review`）、
  非 Firebase 專案、或 Firebase Functions 邏輯審查（用 `security-audit`）。
---

# Firebase Security Rules 審查

## When to Use
- Deploy 前 rules 安全檢查
- 新增 collection / document 結構後
- 修改認證/授權邏輯後
- 定期安全審計
- 遷移 rules 結構

## When NOT to Use
- 一般程式碼審查（用 `code-review`）
- 非 Firebase 專案
- Firebase Functions 內部邏輯（用 `security-audit`）
- 純效能問題（用 `perf-audit`）

---

## 工作流程

### Step 1: 讀取 Rules 檔案

```
檔案位置：
- firestore.rules (Firestore)
- storage.rules (Cloud Storage)
- database.rules.json (Realtime Database)
- firebase.json (rules 路徑設定)
```

確認 rules 版本：
```
// Firestore rules should use version 2
rules_version = '2';
```

### Step 2: 檢查常見 Anti-patterns

#### 🔴 Critical — 立即修復

```javascript
// ❌ CRITICAL: Open read/write (任何人都能讀寫)
match /{document=**} {
  allow read, write: if true;
}

// ❌ CRITICAL: No auth check on write
match /users/{userId} {
  allow write: if true;
}

// ❌ CRITICAL: Wildcard match at root level
match /{path=**} {
  allow read: if request.auth != null;
  allow write: if request.auth != null;
  // Any authenticated user can write to ANY path
}
```

#### 🟡 Medium — 本 Sprint 修復

```javascript
// ⚠️ Missing data validation on write
match /posts/{postId} {
  allow write: if request.auth != null;
  // No validation on request.resource.data
}

// ⚠️ No rate limiting or size constraints
match /messages/{messageId} {
  allow create: if request.auth != null;
  // No request.resource.size check
}

// ⚠️ Over-permissive read (authenticated = can read everything)
match /admin/{doc} {
  allow read: if request.auth != null;
  // Should check custom claims: request.auth.token.admin == true
}
```

#### 🟢 Low — Backlog

```javascript
// ℹ️ Missing get() validation for cross-collection references
// ℹ️ No custom function extraction for repeated logic
// ℹ️ Missing timestamp validation (server timestamp enforcement)
```

### Step 3: 驗證 Collection-level Access Control

**建立 Access Control Matrix：**

```markdown
| Collection | Create | Read | Update | Delete | Auth Required | Owner Only |
|-----------|--------|------|--------|--------|---------------|------------|
| users | ✅ | Own only | Own only | ❌ | ✅ | ✅ |
| posts | ✅ | Public | Author | Author | Create: ✅ | Update/Delete: ✅ |
| admin | ❌ | Admin | Admin | Admin | ✅ | Admin claim |
| messages | ✅ | Participants | ❌ | ❌ | ✅ | Participant check |
```

**正確的 rules 結構範例：**
```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {

    // Helper functions
    function isAuthenticated() {
      return request.auth != null;
    }

    function isOwner(userId) {
      return isAuthenticated() && request.auth.uid == userId;
    }

    function isAdmin() {
      return isAuthenticated() && request.auth.token.admin == true;
    }

    // Users collection
    match /users/{userId} {
      allow read: if isOwner(userId) || isAdmin();
      allow create: if isOwner(userId)
        && request.resource.data.keys().hasAll(['email', 'name', 'createdAt'])
        && request.resource.data.email is string
        && request.resource.data.createdAt == request.time;
      allow update: if isOwner(userId)
        && !request.resource.data.diff(resource.data).affectedKeys()
            .hasAny(['role', 'createdAt']);
      allow delete: if isAdmin();
    }

    // Posts collection
    match /posts/{postId} {
      allow read: if true; // public
      allow create: if isAuthenticated()
        && request.resource.data.authorId == request.auth.uid
        && request.resource.data.title is string
        && request.resource.data.title.size() > 0
        && request.resource.data.title.size() <= 200;
      allow update: if isAuthenticated()
        && resource.data.authorId == request.auth.uid;
      allow delete: if isAuthenticated()
        && resource.data.authorId == request.auth.uid;
    }
  }
}
```

### Step 4: 檢查 Write Validation Rules

每個 write rule 應驗證：

```
□ Required fields exist (keys().hasAll([...]))
□ Field types are correct (is string, is number, is list)
□ String length limits (field.size() <= N)
□ Number ranges (field >= 0 && field <= 100)
□ Timestamp is server-generated (== request.time)
□ User ID matches auth (authorId == request.auth.uid)
□ Immutable fields cannot be changed (diff().affectedKeys())
□ No extra fields allowed (keys().hasOnly([...]))
```

### Step 5: 識別 Missing Rules

**Cross-reference with app code：**
```bash
# Find all Firestore collection references in codebase
grep -rn "collection\|doc\|setDoc\|addDoc\|updateDoc\|deleteDoc" \
  --include="*.ts" --include="*.js" --include="*.tsx" --include="*.jsx" src/

# Extract collection names
grep -oP "collection\(.*?,\s*['\"](\w+)['\"]" src/ -rn | sort -u
```

Compare found collections against rules file. Any collection used in code but missing from rules is a 🔴 finding.

### Step 6: Emulator 測試

```bash
# Install Firebase emulator
firebase init emulators

# Run emulator
firebase emulators:start --only firestore
```

**Rules unit testing with @firebase/rules-unit-testing:**
```typescript
import {
  initializeTestEnvironment,
  assertSucceeds,
  assertFails,
  RulesTestEnvironment,
} from '@firebase/rules-unit-testing';
import { readFileSync } from 'fs';

let testEnv: RulesTestEnvironment;

beforeAll(async () => {
  testEnv = await initializeTestEnvironment({
    projectId: 'test-project',
    firestore: {
      rules: readFileSync('firestore.rules', 'utf8'),
    },
  });
});

afterAll(() => testEnv.cleanup());

afterEach(() => testEnv.clearFirestore());

describe('users collection', () => {
  it('should allow user to read own document', async () => {
    const alice = testEnv.authenticatedContext('alice');
    const doc = alice.firestore().doc('users/alice');
    await assertSucceeds(doc.get());
  });

  it('should deny reading other user documents', async () => {
    const alice = testEnv.authenticatedContext('alice');
    const doc = alice.firestore().doc('users/bob');
    await assertFails(doc.get());
  });

  it('should deny unauthenticated write', async () => {
    const unauth = testEnv.unauthenticatedContext();
    const doc = unauth.firestore().doc('users/anyone');
    await assertFails(doc.set({ name: 'Hacker' }));
  });

  it('should enforce required fields on create', async () => {
    const alice = testEnv.authenticatedContext('alice');
    const doc = alice.firestore().doc('users/alice');
    // Missing required 'email' field
    await assertFails(doc.set({ name: 'Alice' }));
  });
});
```

### Step 7: 產出 Coverage Report

---

## 產出格式

```markdown
# Firebase Rules Review — {Project} ({Date})

## Summary
| Metric | Value |
|--------|-------|
| Rules version | 2 |
| Collections covered | X / Y |
| Anti-patterns found | 🔴 N, 🟡 N, 🟢 N |
| Test coverage | X% (N tests) |

## Access Control Matrix
| Collection | C | R | U | D | Auth | Validation |
|-----------|---|---|---|---|------|------------|

## Findings
### 🔴 Critical
### 🟡 Medium
### 🟢 Low

## Missing Rules
| Collection | Used in Code | Has Rules | Gap |
|-----------|-------------|-----------|-----|

## Test Results
| Test | Status | Description |
|------|--------|-------------|

## Recommendations
```

File location: `.studio/reviews/firebase-rules-{date}.md`

---

## 相關 Skills
- `security-audit` — 更廣泛的安全審查
- `code-review` — 搭配 Firestore 使用邏輯的程式碼審查
- `test-gen` — 生成 rules unit tests
