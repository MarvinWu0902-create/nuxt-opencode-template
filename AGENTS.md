# 專案總綱

> 此檔案為 OpenCode 的專案指引（相當於 Claude Code 的 CLAUDE.md）。
> 所有 Agent 在開始工作前必須讀取此檔案。

## 環境需求

- **Node.js >= 20.19.0**（必要）
- npm >= 10.0.0

## 技術棧

- Nuxt 3.17+ / Vue 3.5+ / TypeScript 5.x
- Tailwind CSS 4.x（@tailwindcss/vite）
- Prisma 6.x ORM（SQLite 開發環境）
- Zod 3.x（Schema 驗證與型別推導）
- Vitest 單元測試（@nuxt/test-utils）

## 開發規範

- 語言：TypeScript strict mode，禁止使用 `any`
- 元件：使用 `<script setup lang="ts">` + Composition API
- 命名：檔案 kebab-case，元件 PascalCase，composables 以 `use` 開頭
- 樣式：Tailwind CSS utility-first，禁止 `<style scoped>` 除非必要
- API：RESTful，使用 H3 `defineEventHandler`，Zod 驗證輸入
- 測試：每個功能必須包含單元測試，覆蓋率目標 80%

## Path Alias 對照（Nuxt 4 相容模式）

| Alias | 指向 | 使用場景 |
|-------|------|---------|
| `~/` | `app/` | 前端 import（元件、composables、assets） |
| `~~/` | 專案根目錄 | import 共用型別、prisma 等根目錄檔案 |
| `#imports` | Nuxt auto-imports | 明確 import Nuxt composables |

> **重要**：server/ 目錄下使用相對路徑或 `~~/` import 共用型別，不可使用 `~/`。

## Prisma 配置

```prisma
generator client {
  provider = "prisma-client"  // Prisma 6 使用此名稱
  output   = "../generated/prisma"
}
```

- Import path: `../../generated/prisma/client`
- SQLite 不支援 enum，使用 String + Zod enum 驗證

## API 回應格式

- **單筆回應**：直接回傳物件（不包裝 `{ data: ... }`）
- **列表回應**：`{ data: [...], meta: { total, page, limit, totalPages } }`
- **錯誤回應**：`{ statusCode, statusMessage, data?: { errors: [...] } }`
- POST 成功回傳 `201`，驗證失敗 `400`，資源不存在 `404`

## 型別定義規範

- 所有型別必須從 Zod schema 推導（`z.infer<typeof Schema>`）
- 禁止在 Zod schema 外另行定義 interface
- 型別檔案放在 `types/` 目錄
- 每個實體一個檔案（如 product.ts、order.ts）

## SSR 安全規則

- 禁止在非 `onMounted` / `import.meta.client` 保護下存取 `window`、`document`、`localStorage`
- 使用 `useState` 而非模組級 `ref` 做跨請求狀態
- 使用 `useCookie` 而非直接操作 `document.cookie`

## Git 規範

- Commit message：`type: description`（feat/fix/refactor/test/docs/chore）
- 每次 commit 前確保 `npx nuxi typecheck` 和 `npx vitest run` 通過

---

## Agent Team 協作規範

### Agent 調用語法（OpenCode）

OpenCode 使用 `@agent-name` 語法調用 subagent：

```
# 調用 architect agent
@architect 為 [功能名稱] 設計系統架構

# 調用 backend-dev agent
@backend-dev 實作 [功能名稱] 的後端 API

# 調用 frontend-dev agent
@frontend-dev 實作 [功能名稱] 的前端頁面

# 調用 tester agent
@tester 為 [功能名稱] 撰寫測試

# 調用 reviewer agent
@reviewer 審查 [功能名稱] 的所有程式碼
```

### 協作原則

- 所有 agent 產出必須遵守本文件的開發規範
- architect agent 的設計決策優先於其他 agent
- 程式碼修改前必須先讀取現有檔案，禁止盲目覆寫
- 每個 phase 完成後向 orchestrator 回報狀態和產出清單
- 詳細架構設計參見 `docs/design/architecture.md`

### 狀態檔案

所有 agent 必須維護 `docs/context/` 下的狀態檔案：

| 檔案 | 維護者 | 用途 |
|------|--------|------|
| `progress.md` | orchestrator | 目前 Phase、狀態、阻礙事項 |
| `decisions.md` | architect | 技術決策紀錄 |
| `completed-files.md` | dev agents | 已完成的檔案清單 |
| `issues.md` | tester/reviewer | 問題紀錄與修正狀態 |
| `locks.md` | orchestrator | 檔案鎖定狀態（並行時） |
| `automated-checks.md` | orchestrator | 自動化檢查結果 |

---

## 專案資料模型

> 以下為範例，請依實際需求替換

### 範例實體

```
# 依據功能規格書定義的實體
# 例如：User, Product, Order, etc.
```

---

## 版本記錄

| 版本 | 日期 | 更新內容 |
|------|------|---------|
| 1.0 | YYYY-MM-DD | 初始版本 |
