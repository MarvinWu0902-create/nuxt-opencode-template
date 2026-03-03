---
name: workflow-playbook
description: Nuxt 3 全端開發自動化流程引擎。當使用者要求開發功能或建立專案時觸發此流程，按 8 個階段依序推進開發。適用於：開發新功能、建立新專案、重構現有功能。
---

# Nuxt 3 全端開發流程引擎

## 流程總覽

```
Phase 1 → Phase 2 → Phase 3 → Phase 4 ──→ Phase 6 → Phase 7 → Phase 8
需求分析   架構設計   環境掃描   後端開發      測試     程式碼審查  完成交付
                     與驗證
                                Phase 5 ──┘
                                前端開發
```

> Phase 4（後端）和 Phase 5（前端）可並行執行，以節省開發時間。
> 並行執行時，兩者共用相同的型別定義檔，但**不得同時修改同一檔案**。

---

## Document-First 狀態管理

每次開發流程**必須**在 `docs/context/` 目錄維護以下狀態檔案，作為跨 Agent 的資訊傳遞介面。

### 狀態檔案一覽

| 檔案 | 維護者 | 用途 | 更新頻率 |
|------|--------|------|----------|
| `docs/context/progress.md` | orchestrator | 目前 Phase、每個 Phase 狀態、阻礙事項 | 每次 Phase 轉換時 |
| `docs/context/decisions.md` | architect | 技術決策紀錄（選擇、理由、替代方案） | 做出決策時即時更新 |
| `docs/context/completed-files.md` | 各 dev agent | 已完成的檔案清單及狀態 | 每完成一個檔案即更新 |
| `docs/context/issues.md` | tester（reviewer 的問題由 orchestrator 代為記錄） | 問題紀錄、嚴重等級、修正狀態 | 發現問題時即時更新 |
| `docs/context/locks.md` | orchestrator | 檔案鎖定狀態，防止並行 Agent 同時修改同一檔案 | Phase 4/5 並行時即時更新 |
| `docs/context/automated-checks.md` | orchestrator | Phase 6→7 轉換時 | orchestrator 預執行的 4 項 Bash 檢查結果，供 reviewer 讀取 |

### 狀態檔案格式規範

#### `progress.md` 格式

```markdown
# 開發進度

## 當前階段：Phase 4 — 後端開發

| Phase | 狀態 | 完成時間 | 備註 |
|-------|------|---------|------|
| 1. 需求分析 | DONE | YYYY-MM-DD | 產出 feature-spec.md |
| 2. 架構設計 | DONE | YYYY-MM-DD | 產出 architecture.md, types/ |
| 3. 環境掃描與驗證 | DONE | YYYY-MM-DD | 技術棧已偵測、AGENTS.md 已同步、npm run dev OK |
| 4. 後端開發 | IN PROGRESS | — | API 3/5 完成 |
| 5. 前端開發 | PENDING | — | — |
| 6. 測試 | PENDING | — | — |
| 7. 審查 | PENDING | — | — |
| 8. 交付 | PENDING | — | — |

## 阻礙事項
（無）
```

#### `decisions.md` 格式

```markdown
# 技術決策紀錄

## DEC-001: [決策標題]
- **日期**：YYYY-MM-DD
- **狀態**：已決定 / 討論中
- **背景**：[為什麼需要這個決策]
- **選擇**：[最終選擇]
- **替代方案**：[考慮過的其他方案]
- **理由**：[選擇的原因]
- **影響範圍**：[受影響的檔案或模組]
```

#### `completed-files.md` 格式

```markdown
# 已完成檔案清單

## 後端 (Phase 4)
| 檔案路徑 | 狀態 | 負責 Agent | 完成時間 |
|----------|------|-----------|----------|
| `server/api/todos/index.get.ts` | ✅ 完成 | backend-dev | YYYY-MM-DD |
| `server/api/todos/index.post.ts` | ✅ 完成 | backend-dev | YYYY-MM-DD |

## 前端 (Phase 5)
| 檔案路徑 | 狀態 | 負責 Agent | 完成時間 |
|----------|------|-----------|----------|
| `pages/todos/index.vue` | 🔄 進行中 | frontend-dev | - |
```

#### `issues.md` 格式

```markdown
# 問題追蹤

## 未解決
### ISSUE-001: [問題標題]
- **嚴重等級**：🔴 Critical / 🟡 Major / 🟢 Minor
- **發現者**：[agent 名稱]
- **發現 Phase**：Phase 6
- **影響檔案**：[檔案路徑]
- **問題描述**：[具體描述]
- **建議修正**：[修正方向]

## 已解決
### ISSUE-000: [問題標題]
- **修正者**：[agent 名稱]
- **修正方式**：[具體描述]
- **驗證結果**：✅ 通過
```

#### `locks.md` 格式

```markdown
# 檔案鎖定狀態

## 目前鎖定
| 檔案/目錄 | 鎖定者 | 鎖定原因 | 開始時間 | 解除條件 |
|----------|--------|---------|---------|---------|
| `types/` | architect | Phase 2 完成後凍結 | YYYY-MM-DDTHH:MM:SSZ | 專案交付或需重新設計 |
| `server/api/products/` | backend-dev | 開發中 | YYYY-MM-DDTHH:MM:SSZ | 開發完成 |

## 鎖定歷史
| 檔案/目錄 | 鎖定者 | 期間 | 解除原因 |
|----------|--------|------|---------|
| — | — | — | — |
```

**鎖定規則**：
- Phase 4/5 並行時，`types/` 必須標記為 LOCKED
- 任何 Agent 發現需要修改已鎖定的檔案時，必須：
  1. 立即停止當前工作
  2. 在 `issues.md` 記錄需要的變更
  3. 通知 orchestrator 決定是否解鎖或回滾

#### `automated-checks.md` 格式

```markdown
# Phase 6→7 自動化檢查結果

> 由 orchestrator 於 Phase 7 開始前執行，供 reviewer agent 參考

## 1. TypeScript 型別檢查

```bash
npx nuxi typecheck
```

**結果**: ✅ 通過 / ❌ 失敗
**錯誤數量**: 0
**詳細輸出**:（如有錯誤則列出）

---

## 2. 測試與覆蓋率

```bash
npx vitest run --coverage
```

**結果**: ✅ 通過 / ❌ 失敗

| 指標 | 實際值 | 門檻 | 狀態 |
|------|--------|------|------|
| Statements | XX% | 80% | ✅/❌ |
| Branches | XX% | 70% | ✅/❌ |
| Functions | XX% | 80% | ✅/❌ |
| Lines | XX% | 80% | ✅/❌ |

---

## 3. npm audit 安全性檢查

```bash
npm audit
```

**結果**: ✅ 無漏洞 / ⚠️ 有漏洞

| 嚴重程度 | 數量 | 阻擋交付 |
|---------|------|---------|
| critical | 0 | 是 |
| high | 0 | 是 |
| moderate | 0 | 否 |
| low | 0 | 否 |

---

## 4. Zod 輸入驗證

**檢查方式**: 確認所有 POST/PATCH API 都使用 safeParse

| API 端點 | 使用 Zod | 驗證方式 |
|---------|---------|---------|
| POST /api/[resource] | ✅ | safeParse |

---

## 總結

| 檢查項目 | 狀態 |
|---------|------|
| TypeScript 型別檢查 | ✅/❌ |
| 測試覆蓋率 | ✅/❌ |
| npm audit | ✅/⚠️ |
| Zod 輸入驗證 | ✅/❌ |

**建議**: [如有需要修正的項目，列出建議]
```

### 狀態傳遞規則

1. 每個 Agent **開始前**：讀取 `docs/context/` 下所有檔案，全面了解當前狀態
2. 每個 Agent **完成後**：立即更新對應的狀態檔案，列出所有產出物
3. Orchestrator 委派時：在 prompt 中明確指出「先讀取 `docs/context/` 了解進度」
4. **衝突防範**：當 Phase 4 與 Phase 5 並行時，各 Agent 只更新自己負責的區塊，不得覆蓋其他 Agent 的內容

### 狀態檔案版本控制

每個 `docs/context/` 檔案的第一行必須是版本標頭：

```markdown
<!-- version: 3 | updated-by: orchestrator | phase: 4 | timestamp: 2025-01-15T14:30:00Z -->
```

**規則**：
- 每次寫入時 version +1
- `updated-by` 標註更新者（orchestrator / backend-dev / tester 等）
- orchestrator 是 `progress.md` 和 `locks.md` 的**唯一寫入者**
- 其他 agent 只能寫入自己負責的檔案（backend-dev → completed-files.md, tester → issues.md）
- 發現 version 衝突時，以較高 version 為準，回報 orchestrator 處理

---

## 全域技術標準（Global Technical Standards）

> 以下標準適用於 **所有 Phase 和所有 Agent**，為跨檔案的權威定義。
> 當 Agent 定義檔或 Phase 文件與本區段衝突時，**以本區段為準**。

### 1. API 回應格式標準

| 情境 | 格式 | 範例 |
|------|------|------|
| 單筆資源 | 直接回傳物件（不包裝 `{ data: ... }`） | `{ id: 1, title: "...", createdAt: "...", updatedAt: "..." }` |
| 列表資源 | `{ data: [...], meta: { total, page, limit, totalPages } }` | `{ data: [...], meta: { total: 50, page: 1, limit: 20, totalPages: 3 } }` |
| 錯誤回應 | `createError({ statusCode, statusMessage })` | `createError({ statusCode: 404, statusMessage: 'Todo not found' })` |

- 單筆資源直接回傳物件，因為 Nuxt 的 `useFetch` 預設會把整個回應當 data 使用，額外包裝 `{ data: ... }` 反而增加前端取值的複雜度
- DateTime 欄位**必須**呼叫 `.toISOString()` 序列化，避免 SSR Hydration Mismatch
- POST 成功回傳 **201**，DELETE 回傳 **200/204**，驗證失敗回傳 **400**，找不到回傳 **404**，重複回傳 **409**

### 2. Prisma 匯入路徑標準

```typescript
// 正確 — Prisma 6 的 import path（相對路徑，從 server/utils/ 出發）
import { PrismaClient } from '../../generated/prisma/client'

// 錯誤 — Prisma 5 舊路徑
import { PrismaClient } from '@prisma/client'

// 錯誤 — 路徑不完整
import { PrismaClient } from 'generated/prisma'
```

```prisma
// prisma/schema.prisma — generator 設定
generator client {
  provider = "prisma-client"          // Prisma 6：不是 "prisma-client-js"
  output   = "../generated/prisma"    // 輸出到專案根目錄的 generated/prisma/
}
```

### 3. Tailwind CSS 設定標準

- 使用 **`@tailwindcss/vite`** 插件（不是 `@nuxtjs/tailwindcss`）
- 主要 CSS 檔案使用 `@import "tailwindcss"` 語法（Tailwind CSS v4）
- 元件樣式使用 Tailwind utility classes，避免大量 `<style scoped>`

### 4. Path Alias 標準

| Alias | 指向 | 適用範圍 | 範例 |
|-------|------|---------|------|
| `~/` | `app/` 目錄 | `app/` 內的元件、composables、pages | `import { useTodos } from '~/composables/useTodos'` |
| `~~/` | 專案根目錄 | 引入 `types/`、`server/` 共用型別 | `import type { Todo } from '~~/types/todo'` |

- **`app/` 內部**：使用 `~/` 引入同層資源，使用 `~~/` 引入根目錄型別
- **`server/` 內部**：使用 `~~/` 引入 `types/` 共用型別（因為 `~/` 指向 `app/`）
- **禁止** 超過 3 層的相對路徑（`../../../`）

### 文件衝突解決優先順序

當不同文件出現互相矛盾的定義時，依以下優先順序為準：

1. **SKILL.md 全域技術標準** — 最高優先
2. **Phase 文件**（`phases/*.md`）— 該階段的權威定義
3. **Agent 定義檔**（`.opencode/agents/*.md`，位於專案根目錄）— 應引用 Phase 文件而非重複定義
4. **Template 文件**（`templates/*.md`）— 可填空的參考範本

---

## 各階段定義

### Phase 1：需求分析
- **負責者**：orchestrator（自行完成，不委派）
- **輸入**：使用者需求描述
- **產出**：`docs/design/feature-spec.md`
- **驗證關卡**：功能規格書包含至少 1 個使用者故事、功能範圍明確區分「包含/不包含」
- **詳細流程**：[phases/01-requirement.md](phases/01-requirement.md)

### Phase 2：架構設計
- **負責者**：architect agent
- **輸入**：功能規格書
- **產出**：型別定義、API 設計、目錄結構、DB schema、版本相容決策
- **驗證關卡**：`AGENTS.md` 已同步更新、型別定義可通過 `tsc`
- **詳細流程**：[phases/02-architecture.md](phases/02-architecture.md)

### Phase 3：環境掃描與驗證
- **負責者**：orchestrator（直接執行 Bash）
- **輸入**：架構設計文件 + 使用者提供的現有專案環境
- **產出**：已驗證可運行的專案環境 + 同步更新的 `AGENTS.md` 技術棧
- **驗證關卡**：`npm run dev` 啟動無 ERROR、`npx nuxi typecheck` 回報 0 errors、`AGENTS.md` 技術棧已同步
- **詳細流程**：[phases/03-setup.md](phases/03-setup.md)

### Phase 4：後端開發
- **負責者**：backend-dev agent
- **輸入**：架構設計 + 型別定義 + 已建置環境
- **產出**：API routes、DB schema、server utils
- **驗證關卡**：`npx nuxi typecheck` 通過、所有 API endpoint 可正常回應
- **詳細流程**：[phases/04-backend.md](phases/04-backend.md)

### Phase 5：前端開發
- **負責者**：frontend-dev agent
- **輸入**：架構設計 + 型別定義 + 已完成的 API（或 mock API）
- **產出**：Pages、Components、Composables
- **驗證關卡**：`npx nuxi typecheck` 通過、頁面可正常渲染
- **詳細流程**：[phases/05-frontend.md](phases/05-frontend.md)

### Phase 6：測試
- **負責者**：tester agent
- **輸入**：前後端程式碼 + 功能規格書（驗收標準）
- **產出**：測試檔案 + 測試報告
- **最低要求**：每個 API endpoint 至少 3 個測試、每個 composable 至少 2 個測試
- **詳細流程**：[phases/06-testing.md](phases/06-testing.md)

### Phase 7：程式碼審查
- **負責者**：reviewer agent
- **輸入**：所有原始碼
- **產出**：審查報告（PASS / FAIL + 分級問題清單）
- **失敗處理**：回到 Phase 4/5 修正，再重新執行 Phase 6-7（最多重試 2 次）
- **詳細流程**：[phases/07-review.md](phases/07-review.md)

### Phase 8：完成交付
- **負責者**：orchestrator
- **輸入**：審查通過的程式碼
- **產出**：最終狀態報告 + `npm run dev` 驗證通過
- **詳細流程**：[phases/08-delivery.md](phases/08-delivery.md)

---

### Checkpoint Commit 機制

每個 Phase 通過驗證關卡後，orchestrator **必須**建立 checkpoint：

```bash
# Phase N 驗證通過後執行
git add -A
git commit -m "checkpoint: phase-N complete"
git tag -d checkpoint/phase-N 2>/dev/null || true
git tag checkpoint/phase-N
```

#### Checkpoint 的用途

| 情境 | 回滾指令 | 說明 |
|------|---------|------|
| Phase 5 發現 Phase 4 的 API 設計有缺陷 | `git reset --hard checkpoint/phase-3` | 回到環境驗證完成的狀態，重做 Phase 4 |
| Phase 6 測試發現架構問題 | `git reset --hard checkpoint/phase-2` | 回到架構設計完成的狀態 |
| Phase 7 審查 FAIL 但問題可修 | 不回滾，直接在當前狀態修正 | 修正後重新提交 |
| Phase 7 審查 FAIL 且需重大重構 | `git reset --hard checkpoint/phase-N`（依問題根源） | 回到問題發生前的 checkpoint |

#### 回滾後的 Tag 清理

回滾後，舊的 checkpoint tag 仍存在。重新執行 Phase 時，`git tag -d` 會自動刪除舊 tag 再建立新的。如需手動清理：

```bash
# 刪除特定 phase 之後的所有 checkpoint tag
for i in $(seq $((N+1)) 8); do git tag -d checkpoint/phase-$i 2>/dev/null; done
```

#### Checkpoint 紀錄

每次建立 checkpoint 後，更新 `docs/context/progress.md`：

```markdown
### Checkpoint 紀錄
| Phase | Tag | 時間 | 狀態 |
|-------|-----|------|------|
| Phase 2 | checkpoint/phase-2 | 2025-01-15 14:30 | ✓ 有效 |
| Phase 3 | checkpoint/phase-3 | 2025-01-15 14:45 | ✓ 有效 |
| Phase 4 | checkpoint/phase-4 | 2025-01-15 15:30 | ✓ 有效 |
```

#### Checkpoint 與 Feature Branch 的關係

```
main ────────────────────────────────────────────────
         \
          feature/todo-crud ─── CP2 ─── CP3 ─── CP4 ─── CP5 ─── CP6 ─── CP7 ─── CP8
                                 │       │       │       │       │       │       │
                              Phase 2  Phase 3  Phase 4  Phase 5  Phase 6  Phase 7  Phase 8
```

- 所有 checkpoint tag 建立在 feature branch 上
- 回滾時在 feature branch 上操作，**不影響 main**
- Phase 8 完成後才 merge 回 main（`--no-ff`）
- 如需回滾：`git reset --hard checkpoint/phase-N`（在 feature branch 上）

---

### Git Feature Branch 策略

每個功能開發使用獨立分支，完成後合併回 main：

```bash
# Phase 1 開始時
git checkout -b feature/[feature-name]

# 每個 Phase 完成後 checkpoint commit（見上方）

# Phase 8 完成後
git checkout main
git merge feature/[feature-name] --no-ff
git push origin main
git branch -d feature/[feature-name]
```

**規則**：
- 所有 agent 工作在同一個 feature branch 上
- main 分支保持穩定，只有通過完整 Phase 1-8 的程式碼才能合併
- checkpoint tag 建立在 feature branch 上

---

### Context Window 預算管理

每個 agent 的 context window 有限（約 100K tokens）。必須策略性地管理讀取量。

#### 每個 Agent 的讀取優先順序

| Agent | 必讀（Phase 開始時） | 按需讀取 | 禁止讀取 |
|-------|---------------------|---------|---------|
| orchestrator | progress.md, 當前 Phase 文件 | issues.md, completed-files.md | 原始碼（server/, app/） |
| architect | feature-spec.md, AGENTS.md, package.json | 現有 types/ | 實作碼（server/api/） |
| backend-dev | architecture.md, types/, AGENTS.md | completed-files.md | 前端碼（app/） |
| frontend-dev | architecture.md, types/, AGENTS.md | completed-files.md | 後端碼（server/） |
| tester | 被測試的原始碼, types/ | feature-spec.md（驗收標準） | 其他 agent 的程式碼 |
| reviewer | automated-checks.md, 所有原始碼 | architecture.md | 不需要讀 Phase 01-06 文件（但**必須**讀 `07-review.md` 作為 16 項檢查定義的 SSoT） |

#### Context 溢出處理

當 agent 接近 context 上限時：
1. 停止讀取新檔案
2. 完成當前工作並提交
3. 在 completed-files.md 記錄已完成的部分
4. 回報 orchestrator：「已完成 N/M 個檔案，需要新的 session 繼續」
5. orchestrator 建立新 agent 繼續剩餘工作

#### 交接備忘錄格式

Agent 在 context 溢出時，必須在 `docs/context/completed-files.md` 中加入交接備忘：

```markdown
### 交接備忘（[agent-name], Phase N）
- **已完成**：server/api/todos/index.get.ts, index.post.ts
- **進行中**：server/api/todos/[id].patch.ts（已完成 Zod 驗證，尚未實作 TOCTOU 防範）
- **未開始**：server/api/todos/[id].delete.ts
- **注意事項**：Prisma DateTime 需要 .toISOString() 序列化
```

新 agent 啟動時，先讀取交接備忘再開始工作，避免重複已完成的部分。

---

## Phase 間驗證關卡

Orchestrator 在委派下一個 Phase 前，**必須**通過對應的驗證。未通過驗證**禁止**進入下一階段。

| 轉換 | 驗證方式 | 通過條件 | 失敗時動作 |
|------|---------|---------|-----------|
| 1→2 | 確認功能規格書完整 | `docs/design/feature-spec.md` 存在且包含使用者故事 | 補充規格書 |
| 2→3 | 確認設計文件和型別定義存在 | `docs/design/architecture.md` + `types/` 目錄非空 | 回到 Phase 2 補充 |
| 3→4 | `npm run dev` 啟動測試 + `AGENTS.md` 技術棧已同步 | 啟動後 10 秒內無 ERROR 輸出 + 技術棧版本與實際一致 | 檢查依賴安裝和設定檔 |
| 4→5 | `npx nuxi typecheck` + `curl /api` | 0 errors + HTTP 200 | 回到 Phase 4 修正 |
| 5→6 | `npx nuxi typecheck` + 頁面載入 | 0 errors + HTTP 200 | 回到 Phase 5 修正 |
| 6→7 | `npx vitest run`（全部通過後）+ orchestrator 預執行 4 項 Bash 檢查（Zod 驗證 + typecheck + npm audit + 覆蓋率），結果寫入 `docs/context/automated-checks.md` | 全部測試通過 + 4 項檢查結果已記錄 | 回到 Phase 6 修正；預審失敗則修正後重新執行 |
| 7→8 | reviewer 報告 | 結論為 PASS | 依問題清單回到對應 Phase |

---

## 並行階段衝突處理（Phase 4 與 Phase 5）

當 Phase 4（後端）與 Phase 5（前端）並行執行時，需遵守以下規則以避免衝突：

### 共享資源分界

| 資源類型 | 後端 Agent 可修改 | 前端 Agent 可修改 | 共享（唯讀） |
|----------|------------------|------------------|-------------|
| `server/` 目錄 | ✅ | ❌ | - |
| `pages/`、`components/`、`composables/` | ❌ | ✅ | - |
| `types/` 目錄 | ❌ | ❌ | ✅（由 Phase 2 產出） |
| `prisma/` 目錄 | ✅ | ❌ | - |
| `docs/context/completed-files.md` | ✅（後端區塊） | ✅（前端區塊） | - |

### 並行執行策略（限制條件）

> **重要**：並行執行有嚴格的前置條件。不符合時必須按順序執行。

#### 可並行的唯一安全組合

```
Phase 4（後端 API 骨架完成後）
    ├── backend-dev: 繼續實作剩餘 endpoints
    └── frontend-dev: 開始純 UI 元件（不依賴 API 的部分）

前置條件（全部滿足才可並行）：
  ✓ types/ 目錄已凍結（architect 完成，不再修改）
  ✓ 至少 1 個 GET endpoint 已完成且可 curl 測試
  ✓ API response 格式已確認（單項 vs 列表）
  ✓ locks.md 已標註鎖定範圍
```

#### 禁止並行的情境

| 情境 | 原因 | 正確做法 |
|------|------|---------|
| types/ 仍在修改中 | frontend 基於錯誤的型別開發 | 等 architect 完成 types/ 凍結 |
| 沒有任何 API 完成 | frontend 無法驗證 API 整合 | 等至少 1 個 GET endpoint 完成 |
| 需要修改 Prisma schema | 影響 backend 和 types 同時變動 | 暫停所有開發，回到 Phase 2 |

#### 並行期間的規則
1. **types/ 強制唯讀** — Orchestrator 在 `locks.md` 中標註 `types/ = LOCKED by architect (Phase 2)`。任何 agent 發現需要改 type 時：(a) 立即停止當前工作，(b) 在 `issues.md` 記錄需要的變更，(c) 通知 orchestrator 暫停並行，(d) orchestrator 決定是否回滾到 checkpoint/phase-2 重新設計
2. **每 5 turns 同步一次** — orchestrator 檢查兩個 agent 的 completed-files.md
3. **API 契約不可變** — 後端不得改變已確認的 API response 格式

### 合併驗證

並行階段都完成後，Orchestrator 必須執行以下合併驗證：

```bash
# 1. 型別檢查（確認前後端型別一致）
npx nuxi typecheck

# 2. 啟動開發伺服器
npm run dev

# 3. 驗證 API 端點
curl -s http://localhost:3000/api/[resource] | head -c 200

# 4. 驗證頁面渲染
curl -s http://localhost:3000/[page] | grep -c '<div'
```

---

## 失敗處理流程

### 一般失敗處理

```
Phase N 失敗
    ↓
orchestrator 分析失敗原因
    ↓
是 Agent 能解決的問題？
    ├── 是 → 委派對應 Agent 修正（附上具體問題描述和建議解法）
    │        → 重新執行 Phase N（最多重試 2 次）
    └── 否 → 回報使用者，附上：
             - 失敗的 Phase 和具體錯誤訊息
             - 已嘗試的修正方式
             - 建議的人工介入方向
```

### 失敗回溯決策樹

> 根據失敗的根本原因，決定應該回溯到哪個 Phase。

```
Phase N 失敗
    ↓
失敗原因分析
    │
    ├── 問題在「本 Phase」
    │       ↓
    │   直接在本 Phase 修正
    │       ↓
    │   重新執行 Phase N 驗證
    │
    ├── 問題在「上一個 Phase」（Phase N-1）
    │       ↓
    │   回到 Phase N-1 修正
    │       ↓
    │   重新執行 Phase N-1 → N
    │
    ├── 問題在「設計層面」（Phase 2）
    │       ↓
    │   回滾到 checkpoint/phase-2
    │       ↓
    │   重新設計 → 重新執行 Phase 3-N
    │
    └── 問題在「環境層面」（Phase 3）
            ↓
        回滾到 checkpoint/phase-2
            ↓
        重新執行 Phase 3 → N
```

### 常見失敗場景與對應策略

| 失敗場景 | 失敗 Phase | 根本原因 | 回溯目標 | 處理方式 |
|---------|-----------|---------|---------|---------|
| API 型別錯誤 | Phase 4 | 型別定義不完整 | Phase 2 | 補充 types/，重做 Phase 4 |
| 前端呼叫 API 失敗 | Phase 5 | API 路徑或回應格式不對 | Phase 4 | 修正 API，重做 Phase 5 |
| 測試覆蓋率不足 | Phase 6 | 缺少測試案例 | Phase 6 | 補充測試，重新驗證 |
| 審查發現安全漏洞 | Phase 7 | 實作有缺陷 | Phase 4/5 | 修正漏洞，重新審查 |
| npm run dev 失敗 | Phase 3 | 依賴衝突 | Phase 3 | 重新安裝依賴 |
| typecheck 失敗 | 任何 | import 路徑錯誤 | 當前 Phase | 修正 import |

### 錯誤恢復策略

根據不同錯誤類型，採用對應的恢復策略：

| 錯誤類型 | 常見原因 | 恢復策略 | 最大重試次數 |
|----------|---------|---------|-------------|
| 型別錯誤 | 型別定義不一致、import 路徑錯誤 | 回到產生錯誤的 Phase，修正後重新 typecheck | 2 |
| 依賴安裝失敗 | 版本衝突、網路問題 | 清除 `node_modules` 和 lock file，重新安裝 | 2 |
| 資料庫錯誤 | Schema 不同步、migration 失敗 | 重置資料庫 `npx prisma db push --force-reset`，重新 seed | 2 |
| 測試失敗 | 程式碼邏輯錯誤、測試環境問題 | 分析失敗測試，回到 Phase 4/5 修正對應程式碼 | 2 |
| 審查未通過 | 程式碼品質問題 | 依審查報告中的問題清單逐項修正 | 2 |
| 啟動失敗 | 設定檔錯誤、端口占用 | 檢查 `nuxt.config.ts`、確認端口可用 | 2 |

### 重試計數管理

```markdown
## 重試紀錄（記錄於 progress.md）

### Phase N 重試紀錄
- 第 1 次重試：[日期] - [失敗原因] - [修正方式] - [結果]
- 第 2 次重試：[日期] - [失敗原因] - [修正方式] - [結果]
- ❌ 已達重試上限，需人工介入
```

### 災難性失敗處理

當遇到以下情況時，**立即中止流程**並回報使用者：

1. **環境無法恢復**：`npm run dev` 在清除重裝後仍無法啟動
2. **型別系統崩潰**：修正一個型別錯誤產生更多型別錯誤（連鎖反應）
3. **重試次數耗盡**：同一 Phase 已重試 2 次仍失敗
4. **需求矛盾**：發現功能需求之間存在無法調和的衝突

中止時必須提供：
- 完整的錯誤日誌
- 已完成的工作清單（可保留的部分）
- 具體的人工介入建議

---

## 模板檔案

- [功能規格書模板](templates/feature-spec.md) — Phase 1 產出，定義功能需求與驗收標準
- [API 設計模板](templates/api-design.md) — Phase 2 產出，定義 API 端點與型別規範
