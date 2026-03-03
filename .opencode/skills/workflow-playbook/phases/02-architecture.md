# Phase 2：架構設計

## 執行者
architect agent（架構代理）

## 輸入
- `docs/design/feature-spec.md`（Phase 1 產出）
- `AGENTS.md`（專案約定與技術棧配置）

## 目標
產出完整的架構藍圖，使後端與前端代理能**不帶設計歧義地**直接進入實作階段。

---

## 前置準備

在開始設計前，確認以下項目：
- [ ] 已完整閱讀 `docs/design/feature-spec.md`
- [ ] 已讀取最新版 `AGENTS.md`
- [ ] 已確認當前專案目錄結構
- [ ] 已確認所有依賴套件的版本號

---

## 步驟

### 2.1 讀取輸入資料
- 完整讀取 `docs/design/feature-spec.md`。
- 讀取 `AGENTS.md` 以確認技術棧版本與約束條件。
- **交叉比對**：確保功能規格書中的每個使用者故事都能在架構中找到對應的實作路徑。

### 2.2 驗證版本相容性

**版本相容性矩陣（設計前必須檢查）：**

| 函式庫 | 版本 | 關鍵破壞性變更 | 備註 |
|--------|------|----------------|------|
| Nuxt | 3.14+（相容 v4 模式） | 路徑別名：`~` = `app/`，`~~` = 專案根目錄 | 不是 `src/` |
| Tailwind CSS | 4.x | 使用 `@tailwindcss/vite` 插件，**不是** `@nuxtjs/tailwindcss` | CSS-First 配置方式 |
| Prisma | 6.x | Generator = `prisma-client`，output = `generated/prisma` | **不是** `prisma-client-js` |
| Zod | 3.x | API 穩定 | 使用 `safeParse` 而非 `parse` |
| TypeScript | 5.x | 強制嚴格模式 | 不允許使用 `any` |

> **重要：Nuxt 4 相容模式路徑別名**
> - `~` 解析為 `app/`（components、pages、composables、assets）
> - `~~` 解析為專案根目錄（prisma/、server/、docs/）
> - 這與 Nuxt 3 預設行為**不同**，Nuxt 3 的 `~` = 專案根目錄。
> - **實際遇過的 Bug：** 匯入 `~/server/utils/db` 會失敗，因為 `~` 指向 `app/` 而非根目錄。伺服器端匯入請使用 `~~` 或相對路徑。

**版本確認指令：**
```bash
# 在設計前執行以下指令確認實際安裝版本
cat package.json | grep -E "nuxt|tailwind|prisma|zod|typescript"
npx nuxt --version
npx prisma --version
```

### 2.3 設計資料模型（Prisma Schema）

**模式：Prisma 6 schema 定義**
```prisma
generator client {
  provider = "prisma-client"
  output   = "../generated/prisma"
}

datasource db {
  provider = "sqlite"
  url      = "file:./dev.db"
}

// 範例模型 —— 請根據實際功能需求調整
model Resource {
  id        Int      @id @default(autoincrement())
  name      String
  status    String   @default("pending")
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
}
```

**資料模型設計規則：**
- 每個模型**必須**包含 `createdAt` 和 `updatedAt` 欄位。
- 使用 `@default(now())` 設定 createdAt，`@updatedAt` 設定 updatedAt。
- SQLite **不支援** enum 型別。使用 `String` 搭配 Zod 驗證來替代。
- Prisma 6 的 generator 名稱是 `prisma-client`（**不是** `prisma-client-js`）。
- 字串欄位建議加上長度限制的 Zod 驗證（即使 SQLite 本身不強制長度限制）。

**關聯設計指引：**
```prisma
// 一對多關聯範例
model Category {
  id        Int        @id @default(autoincrement())
  name      String
  resources Resource[]
  createdAt DateTime   @default(now())
  updatedAt DateTime   @updatedAt
}

model Resource {
  id         Int      @id @default(autoincrement())
  name       String
  status     String   @default("pending")
  category   Category @relation(fields: [categoryId], references: [id])
  categoryId Int
  createdAt  DateTime @default(now())
  updatedAt  DateTime @updatedAt
}
```

**索引設計考量：**
- 經常作為查詢條件的欄位應加上 `@index`（如 `status`、`categoryId`）
- 需要唯一性的欄位使用 `@unique`
- 複合唯一約束使用 `@@unique([field1, field2])`

### 2.4 定義 TypeScript 型別與 Zod Schema

**模式：共享型別 + Zod Schema**
```typescript
// types/[entity].ts
import { z } from 'zod'

// 狀態枚舉 —— 使用 Zod 定義（因 SQLite 不支援 DB 層 enum）
export const ResourceStatus = z.enum(['pending', 'in-progress', 'done'])
export type ResourceStatus = z.infer<typeof ResourceStatus>

// 建立資源的 Schema
export const CreateResourceSchema = z.object({
  name: z.string()
    .min(1, '名稱為必填')
    .max(200, '名稱不可超過 200 字元')
    .trim(),  // 自動去除前後空白
  status: ResourceStatus.optional().default('pending'),
})
export type CreateResourceInput = z.infer<typeof CreateResourceSchema>

// 更新資源的 Schema（所有欄位均為可選）
export const UpdateResourceSchema = z.object({
  name: z.string().min(1).max(200).trim().optional(),
  status: ResourceStatus.optional(),
})
export type UpdateResourceInput = z.infer<typeof UpdateResourceSchema>

// 查詢參數的 Schema（用於列表篩選與分頁）
export const QueryResourceSchema = z.object({
  status: ResourceStatus.optional(),
  page: z.coerce.number().int().positive().optional().default(1),
  limit: z.coerce.number().int().min(1).max(100).optional().default(20),
  sort: z.enum(['createdAt', 'updatedAt', 'name']).optional().default('createdAt'),
  order: z.enum(['asc', 'desc']).optional().default('desc'),
})
export type QueryResourceInput = z.infer<typeof QueryResourceSchema>
```

**型別定義規則：**
- 每個實體一個檔案，放在 `types/` 目錄下。
- **同時匯出** Zod schema 和推斷出的 TypeScript 型別。
- 使用 `z.infer<typeof Schema>` 從 schema 推導型別（單一事實來源）。
- **絕不**在 Zod schema 外另行定義 `type` 或 `interface`。
- 字串欄位加上 `.trim()` 自動清理輸入。
- 數值查詢參數使用 `z.coerce.number()` 處理 URL query string 的字串轉數值。

**XSS 防護策略：**

> **重要：** 不要使用自行撰寫的 regex（如檢查 `<script`）來防禦 XSS。
> 攻擊向量遠不止 `<script>` 標籤，regex 黑名單方式極易被繞過（如 `<img onerror=...>`、`<svg onload=...>`、編碼混淆等）。

**正確的 XSS 防護分層策略：**

1. **Vue `{{ }}` 模板自動轉義（第一道防線）：** Vue 模板的雙大括號插值會自動對 HTML 實體進行轉義，這是最基本的防護。
2. **禁止 `v-html` 接受使用者輸入：** 嚴禁在 `v-html` 中直接使用任何來自使用者的資料。若確有需求（例如顯示富文本內容），必須先經過消毒處理。
3. **前端消毒 — DOMPurify：** 若必須渲染 HTML 內容，使用 [DOMPurify](https://github.com/cure53/DOMPurify) 進行消毒。
4. **後端消毒 — sanitize-html：** 若後端需要儲存或處理 HTML 內容，使用 [sanitize-html](https://github.com/apostrophecms/sanitize-html) 在儲存前清理。

```typescript
// 前端：使用 DOMPurify 消毒 HTML（僅在必須使用 v-html 時）
import DOMPurify from 'dompurify'

const sanitizedHtml = DOMPurify.sanitize(userInput)
// 只有消毒後的內容才能傳給 v-html
```

```typescript
// 後端：使用 sanitize-html 在儲存前清理
import sanitizeHtml from 'sanitize-html'

const cleanHtml = sanitizeHtml(userInput, {
  allowedTags: sanitizeHtml.defaults.allowedTags.concat(['img']),
  allowedAttributes: {
    ...sanitizeHtml.defaults.allowedAttributes,
    img: ['src', 'alt'],
  },
})
```

```typescript
// Zod 字串驗證：僅做長度與 trim 處理，不做 regex XSS 過濾
const safeString = (maxLength: number) =>
  z.string()
    .max(maxLength)
    .trim()
```

> **最佳實踐總結：**
> - 輸出層防禦優於輸入層過濾（Output Encoding > Input Filtering）
> - Vue `{{ }}` 是最可靠的防線，優先使用文字插值而非 `v-html`
> - 若需渲染 HTML，必須使用成熟的消毒函式庫（DOMPurify / sanitize-html），絕不自行撰寫 regex

> **安裝時機注意：** DOMPurify 和 sanitize-html 僅在需要處理富文字（HTML 內容）的功能中才需安裝。一般表單輸入透過 Vue 的 `{{ }}` 自動轉義即可，不需額外安裝。

### 2.5 設計 API 端點

**API 設計模板：**
| 方法 | 路徑 | 描述 | 請求主體 | 回應格式 | 狀態碼 |
|------|------|------|----------|----------|--------|
| GET | /api/[resources] | 列出所有資源（支援分頁與篩選） | - | `{ data: Resource[], meta: { total, page, limit, totalPages } }` | 200 |
| GET | /api/[resources]/:id | 取得單一資源 | - | `Resource` | 200, 404 |
| POST | /api/[resources] | 建立資源 | `CreateResourceInput` | `Resource` | 201, 400 |
| PATCH | /api/[resources]/:id | 部分更新資源 | `UpdateResourceInput` | `Resource` | 200, 400, 404 |
| DELETE | /api/[resources]/:id | 刪除資源 | - | `Resource` | 200, 404 |

**API 設計規則：**
- 單筆回應直接回傳物件（不包裝 `{ data: ... }`），因為 Nuxt 的 `useFetch` 預設就會把整個回應當 data 使用。
- 列表端點回傳分頁資訊 `{ data: [...], meta: { total, page, limit, totalPages } }`。
- POST 成功回傳 `201`，**不是** `200`。
- 驗證失敗回傳 `400`，並附帶錯誤細節。
- 資源不存在回傳 `404`，透過 `createError` 產生。
- 使用 Nuxt server route 的檔案命名慣例：`server/api/[resources]/index.get.ts`、`server/api/[resources]/[id].get.ts`。

**統一錯誤回應格式：**
```typescript
// 單筆成功回應 —— 直接回傳物件（不包裝 { data: ... }）
// 因為 Nuxt 的 useFetch 預設就會把整個回應當 data 使用
{ id: 1, title: '...', createdAt: '...', updatedAt: '...' }

// 列表成功回應（含分頁）
{ data: Resource[], meta: { total: number, page: number, limit: number, totalPages: number } }

// 錯誤回應（由 createError 自動產生）
{
  statusCode: 400 | 404 | 500,
  statusMessage: string,
  data?: { errors: Array<{ path: string, message: string }> }  // 驗證錯誤時的詳細資訊
}
```

**伺服器端工具函式模式：**
```typescript
// server/utils/db.ts — Prisma 客戶端單例
import { PrismaClient } from '../../generated/prisma/client'

const globalForPrisma = globalThis as unknown as { prisma: PrismaClient | undefined }

const prisma = globalForPrisma.prisma ?? new PrismaClient()

if (import.meta.dev) globalForPrisma.prisma = prisma

export default prisma
```

```typescript
// server/utils/validate.ts — 統一驗證輔助函式
import type { ZodSchema, ZodError } from 'zod'

export function validateBody<T>(schema: ZodSchema<T>, body: unknown): T {
  const result = schema.safeParse(body)
  if (!result.success) {
    throw createError({
      statusCode: 400,
      statusMessage: '驗證失敗',
      data: { errors: formatZodErrors(result.error) },
    })
  }
  return result.data
}

function formatZodErrors(error: ZodError) {
  return error.errors.map((e) => ({
    path: e.path.join('.'),
    message: e.message,
  }))
}
```

### 2.6 規劃元件階層

```
app/
  pages/
    [feature]/
      index.vue           -- 列表頁面（組合 List + Form 元件）
      [id].vue            -- 詳情/編輯頁面（若需要）
  components/
    [feature]/
      [Feature]List.vue   -- 渲染資源列表，包含 [Feature]Item
      [Feature]Item.vue   -- 單筆資源列，含操作按鈕
      [Feature]Form.vue   -- 建立/編輯表單
      [Feature]Filter.vue -- 篩選與排序控制項（若需要）
    ui/
      AppLoading.vue      -- 全域 Loading 指示器
      AppEmpty.vue        -- 空狀態提示元件
      AppError.vue        -- 錯誤狀態提示元件
      AppPagination.vue   -- 分頁元件（若需要）
  composables/
    use[Feature].ts       -- API 呼叫 + 響應式狀態管理
  layouts/
    default.vue           -- 預設佈局（若尚未建立）
```

**元件設計規則：**
- 元件按**功能**分類到子目錄中，不使用扁平結構。
- 每個功能對應**一個** composable 處理 API 互動。
- 頁面（Pages）只負責**組合**元件，不直接呼叫 API。
- 可重用的 UI 元件放在 `components/ui/` 目錄。
- 元件命名使用 PascalCase，檔案名與元件名一致。

**Composable 設計模式：**
```typescript
// composables/use[Feature].ts — 通用模式
export function useFeature() {
  const items = ref<Resource[]>([])
  const loading = ref(false)
  const error = ref<string | null>(null)

  async function fetchAll(query?: QueryResourceInput) {
    loading.value = true
    error.value = null
    try {
      const response = await $fetch('/api/resources', { query })
      items.value = response.data
    } catch (e: unknown) {
      const fetchError = e as { data?: { message?: string } }
      error.value = fetchError.data?.message || '載入失敗'
    } finally {
      loading.value = false
    }
  }

  async function create(input: CreateResourceInput) {
    // 實作建立邏輯
  }

  async function update(id: number, input: UpdateResourceInput) {
    // 實作更新邏輯
  }

  async function remove(id: number) {
    // 實作刪除邏輯
  }

  return {
    items: readonly(items),
    loading: readonly(loading),
    error: readonly(error),
    fetchAll,
    create,
    update,
    remove,
  }
}
```

**Composable 規則：**
- 使用 `readonly()` 包裝匯出的響應式狀態，防止外部直接修改。
- 每個非同步操作都要管理 `loading` 和 `error` 狀態。
- 使用 `$fetch` 而非 `useFetch`（在事件處理器中）；頁面初始載入才用 `useFetch` / `useAsyncData`。

### 2.7 安全性架構考量

在架構設計階段，必須確認以下安全措施的實作方式：

#### 輸入驗證層
```
使用者輸入 → [前端 Zod 驗證] → [HTTP 請求] → [後端 Zod 驗證] → [Prisma 參數化查詢] → 資料庫
```
- **雙重驗證**：前端驗證改善使用體驗，後端驗證確保安全性。永遠不要只靠前端驗證。
- **Prisma ORM**：自動使用參數化查詢，防止 SQL Injection。

#### 錯誤處理安全
- 開發環境：可回傳完整錯誤堆疊
- 生產環境：僅回傳通用錯誤訊息，不洩露內部細節
```typescript
// server/utils/error.ts — 安全的錯誤處理
export function safeError(error: unknown, fallbackMessage = '伺服器內部錯誤') {
  console.error(error) // 記錄完整錯誤到伺服器日誌
  const isDev = import.meta.dev
  throw createError({
    statusCode: 500,
    statusMessage: isDev ? String(error) : fallbackMessage,
  })
}
```

#### ID 參數驗證
```typescript
// 所有接受 ID 參數的端點都必須驗證
const id = Number(getRouterParam(event, 'id'))
if (!Number.isInteger(id) || id <= 0) {
  throw createError({ statusCode: 400, statusMessage: '無效的 ID 參數' })
}
```

#### HTTP Security Headers

所有生產環境部署必須設定以下 HTTP 安全標頭，以防禦常見的 Web 攻擊向量：

| Header | 值 | 用途 |
|--------|------|------|
| `Content-Security-Policy` | `default-src 'self'; script-src 'self' 'nonce-{random}'; style-src 'self' 'unsafe-inline'; img-src 'self' data:; font-src 'self';` | 防禦 XSS、資料注入攻擊，限制可載入的資源來源 |
| `Strict-Transport-Security` | `max-age=31536000; includeSubDomains` | 強制瀏覽器使用 HTTPS 連線（HSTS） |
| `X-Content-Type-Options` | `nosniff` | 防止瀏覽器 MIME 類型嗅探 |
| `X-Frame-Options` | `DENY` | 防止 Clickjacking（點擊劫持），禁止頁面被嵌入 iframe |
| `Referrer-Policy` | `strict-origin-when-cross-origin` | 控制 Referer Header 的資訊洩漏 |

**Nuxt Server Middleware 設定範例：**

```typescript
// server/middleware/00.security-headers.ts
export default defineEventHandler((event) => {
  const headers = event.node.res

  // Content-Security-Policy — 根據專案需求調整
  headers.setHeader(
    'Content-Security-Policy',
    "default-src 'self'; script-src 'self'; style-src 'self' 'unsafe-inline'; img-src 'self' data:; font-src 'self';"
  )

  // HSTS — 強制 HTTPS（部署至生產環境時啟用）
  if (!import.meta.dev) {
    headers.setHeader(
      'Strict-Transport-Security',
      'max-age=31536000; includeSubDomains'
    )
  }

  // 防止 MIME 類型嗅探
  headers.setHeader('X-Content-Type-Options', 'nosniff')

  // 防止 Clickjacking
  headers.setHeader('X-Frame-Options', 'DENY')

  // 控制 Referrer 資訊
  headers.setHeader('Referrer-Policy', 'strict-origin-when-cross-origin')
})
```

> **注意事項：**
> - CSP 的 `script-src` 若使用 Nuxt SSR 的 inline script，可能需要搭配 nonce 機制（`'nonce-{random}'`）或調整為 `'self' 'unsafe-inline'`，但 `'unsafe-inline'` 會降低 CSP 防護效果。
> - 未設定 `connect-src` 時，會繼承 `default-src 'self'`。若應用需呼叫外部 API（如 Sentry、Analytics），需額外加入 `connect-src 'self' https://sentry.io;`。
> - 中介層檔名使用 `00.` 前綴確保它在所有其他中介層之前執行。
> - 開發環境可考慮放寬 CSP 策略以避免干擾 HMR 和 DevTools。

> Cookie 安全設定範例請參考 `templates/api-design.md` 的「Cookie 安全設定」區段。

### 2.8 效能架構考量

#### SSR / CSR 決策矩陣
| 頁面類型 | 渲染策略 | 原因 |
|----------|----------|------|
| 首頁 / 行銷頁 | SSR | SEO 需求 |
| 資料列表頁 | SSR（首次）+ CSR（後續） | 首次載入快，後續操作流暢 |
| 表單 / 互動頁 | CSR | 重互動，不需 SEO |
| 管理後台 | CSR | 無 SEO 需求 |

#### 資料載入策略
```typescript
// 頁面初始載入 —— 使用 useAsyncData（支援 SSR）
const { data, status, error } = await useAsyncData(
  'resources',
  () => $fetch('/api/resources')
)

// 使用者互動觸發的操作 —— 使用 $fetch
async function handleCreate(input: CreateResourceInput) {
  await $fetch('/api/resources', { method: 'POST', body: input })
  await refreshNuxtData('resources') // 重新載入列表
}
```

#### 列表效能指引
- **50 筆以下**：一次載入全部，前端篩選排序
- **50-500 筆**：伺服器端分頁，每頁 20-50 筆
- **500 筆以上**：伺服器端分頁 + 搜尋 + 考慮虛擬滾動（Virtual Scroll）

### 2.9 更新 AGENTS.md

> **強制要求：** 所有架構設計決策定案後，架構代理**必須**更新 `AGENTS.md`，反映以下內容：
> - 使用的路徑別名約定
> - Prisma generator/output 配置
> - Tailwind 設定方式
> - 新增的實體及其關聯
> - 任何版本相關的特殊處理方式
> - API 回應格式約定
> - 元件命名與組織約定

這確保所有下游代理都擁有正確的上下文資訊。

---

## 輸出格式：`docs/design/architecture.md`

```markdown
# 架構設計：[功能名稱]

## 資料模型
（完整的 Prisma schema）

## 型別定義
（所有 Zod schema，含檔案路徑）

## API 設計
| 方法 | 路徑 | 描述 | 請求主體 | 回應格式 | 狀態碼 |
|------|------|------|----------|----------|--------|

## 統一回應格式
（成功與錯誤的回應結構定義）

## 目錄結構
（每個要建立的檔案，附一行責任描述）

## 元件階層
（樹狀圖，含元件名稱與職責）

## 狀態管理
（Composables 及其響應式狀態）

## 安全性措施
- 輸入驗證策略
- 錯誤處理策略
- 其他安全考量

## 效能策略
- SSR / CSR 決策
- 資料載入策略
- 分頁策略

## 關鍵設計決策
- 決策 1：[什麼] 因為 [為什麼]
- 決策 2：...
```

---

## 反模式一覽

| 反模式 | 失敗原因 | 正確做法 |
|--------|----------|----------|
| 假設 `@nuxtjs/tailwindcss` 可搭配 TW4 | 該模組與 Tailwind 4 不相容 | 使用 `@tailwindcss/vite` |
| 使用 `~` 匯入 server 程式碼 | 在相容 v4 模式下 `~` = `app/`，不是根目錄 | server 端匯入使用 `~~` |
| 使用 `prisma-client-js` generator | Prisma 6 已更名 | 使用 `prisma-client` |
| 不使用 Zod 直接定義型別 | 型別與驗證邏輯分離，日後容易不同步 | 永遠從 Zod schema 推導型別 |
| 設計 API 不標注狀態碼 | 前端只能用猜的處理錯誤 | 每個端點明確列出所有狀態碼 |
| 跳過更新 AGENTS.md | 下游代理使用過時資訊，導致實作錯誤 | 永遠同步更新 AGENTS.md |
| 只做前端驗證不做後端驗證 | 使用者可繞過前端直接送請求 | 前後端都必須使用 Zod 驗證 |
| 在伺服器端回傳完整錯誤堆疊 | 洩露內部實作細節，有安全風險 | 生產環境只回傳通用錯誤訊息 |
| 所有頁面都用 SSR | 不必要的伺服器負擔，互動頁面體驗差 | 依頁面特性選擇 SSR 或 CSR |
| 使用 `parse` 而非 `safeParse` | `parse` 會拋出例外，需額外 try-catch | 使用 `safeParse` 取得結構化錯誤結果 |

## 自我檢查問題
在標記此階段完成之前，回答以下問題：
1. 功能規格書中的每個使用者故事是否都對應到至少一個 API 端點？
2. Prisma schema 是否涵蓋了規格書中所有的資料實體？
3. 是否為每個請求主體都定義了 Zod schema？
4. 目錄結構是否完整（後續不需要「憑空發明」新檔案）？
5. 是否已驗證 Prisma 6、Tailwind 4、Nuxt 4 相容模式的版本相容性？
6. AGENTS.md 是否已更新所有設計決策？
7. 安全性措施是否已定義（輸入驗證、錯誤處理、ID 驗證）？
8. 效能策略是否已決定（SSR/CSR 決策、分頁策略）？
9. API 回應格式是否統一（成功和錯誤都有定義）？
10. 元件是否遵循單一職責原則（頁面只組合、元件只呈現、composable 只處理資料）？

---

## 完成檢查清單
- [ ] `docs/design/architecture.md` 已建立且遵循上述模板
- [ ] Prisma schema 使用 `prisma-client` generator 且 `output = "../generated/prisma"`
- [ ] 所有 Zod schema 已定義且附帶推斷的 TypeScript 型別
- [ ] API 表格包含方法、路徑、描述、請求主體、回應格式、狀態碼
- [ ] 統一的錯誤回應格式已定義
- [ ] 目錄結構列出每個要建立的檔案
- [ ] 元件階層已記錄
- [ ] 路徑別名約定正確（`~` = `app/`，`~~` = 根目錄）
- [ ] 安全性措施已定義（輸入驗證、錯誤處理、ID 驗證）
- [ ] 效能策略已決定（SSR/CSR、分頁、資料載入方式）
- [ ] **AGENTS.md 已更新**新的設計決策與約定
- [ ] 版本相容性矩陣已驗證

---

## 故障排除指引

### 常見問題與解決方案

| 問題 | 原因 | 解決方案 |
|------|------|----------|
| `~` 路徑匯入失敗 | Nuxt 4 相容模式下 `~` = `app/`，不是專案根目錄 | server 端程式碼使用 `~~` 或相對路徑 |
| Prisma Client 找不到 | generator 或 output 路徑配置錯誤 | 確認 generator = `prisma-client`，output = `../generated/prisma` |
| Tailwind 樣式不生效 | 使用了不相容的 `@nuxtjs/tailwindcss` 模組 | 改用 `@tailwindcss/vite` 插件 |
| Zod `parse` 拋出未捕捉的例外 | 使用了 `parse` 而非 `safeParse` | 改用 `safeParse` 並處理 `success: false` 的情況 |
| API 回應格式不一致 | 未定義統一回應結構 | 單筆直接回傳物件；列表使用 `{ data: [...], meta: {...} }` |
| 型別定義與驗證邏輯不同步 | 型別與 Zod schema 分開維護 | 永遠使用 `z.infer<typeof Schema>` 推導型別 |
| SQLite 不支援 enum | 直接在 Prisma 使用 enum 語法 | 改用 `String` 欄位 + Zod enum 驗證 |
| `useFetch` 在事件處理器中行為異常 | `useFetch` 是 composable，只應在 setup 中使用 | 事件處理器中改用 `$fetch` |

### 架構設計的團隊協作最佳實踐
- **架構決策記錄（ADR）**：重要的設計決策記錄在 `docs/design/architecture.md` 的「關鍵設計決策」區段，包含決策內容與原因
- **命名一致性**：所有檔案、函式、變數命名遵循 AGENTS.md 中定義的命名規範
- **漸進式設計**：先設計核心 API 和資料模型，UI 元件可在實作過程中微調
- **向下相容**：若修改已上線的 API，需考慮版本控制策略（如 `/api/v2/`）
