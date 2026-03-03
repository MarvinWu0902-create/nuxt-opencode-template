# API 設計：[資源名稱]

> 建立日期：[YYYY-MM-DD]
> 最後更新：[YYYY-MM-DD]
> 版本：v1.0

---

## 路徑別名規範

| 使用情境 | Import 方式 | 範例 |
|----------|------------|------|
| Server 端引入型別 | `~~` 別名（專案根目錄） | `import { ... } from '~~/types/[name]'` |
| Server 端引入 Prisma Client | 相對路徑 | `import { PrismaClient } from '../../generated/prisma/client'` |
| App 端引入型別 | `~~` 別名（專案根目錄） | `import { ... } from '~~/types/[name]'` |
| App 端引入元件 | `#components` 或自動引入 | Nuxt 3 自動引入，無需手動 import |

> **注意**：Server 端（`server/` 目錄）可以使用 `~~/` 匯入型別（`~~` = 專案根目錄），但**不能**使用 `~/`（`~` = `app/`，server 不在 app 下）。Prisma Client 因為是從 `generated/` 目錄匯入，建議使用相對路徑。

---

## 認證與授權模式

### 認證機制

根據專案需求選擇適合的認證模式：

| 模式 | 適用情境 | 實作方式 |
|------|---------|---------|
| 無認證 | 公開 API、原型開發 | 不需額外處理 |
| Session-based | 傳統網頁應用、SSR 為主 | `nuxt-auth-utils` + `useUserSession()` |
| JWT | SPA、行動端 API | `jsonwebtoken` + custom middleware |
| API Key | 第三方整合、服務間通訊 | Header `X-API-Key` 驗證 |

### 授權中介層範本

```typescript
// server/middleware/auth.ts
export default defineEventHandler(async (event) => {
  // 跳過不需認證的路徑
  const publicPaths = ['/api/health', '/api/auth/login']
  if (publicPaths.some(path => event.path?.startsWith(path))) {
    return
  }

  // 驗證 session / token
  const session = await getUserSession(event)
  if (!session?.user) {
    throw createError({ statusCode: 401, statusMessage: '未登入，請先進行身分驗證' })
  }

  // 將使用者資訊附加到 event context
  event.context.user = session.user
})
```

### 資源級授權範本

```typescript
// server/utils/authorize.ts
export function authorizeOwner(event: H3Event, resourceOwnerId: string) {
  const user = event.context.user
  if (!user) {
    throw createError({ statusCode: 401, statusMessage: '未登入' })
  }
  if (user.id !== resourceOwnerId && user.role !== 'admin') {
    throw createError({ statusCode: 403, statusMessage: '無權存取此資源' })
  }
}
```

#### Cookie 安全設定範例

```typescript
// server/utils/session.ts
import { H3Event } from 'h3'

export function setSessionCookie(event: H3Event, sessionId: string) {
  setCookie(event, 'session', sessionId, {
    httpOnly: true,     // 防止 JavaScript 存取（防 XSS 竊取）
    secure: true,       // 僅透過 HTTPS 傳輸
    sameSite: 'lax',    // 防 CSRF（允許同站導航）
    maxAge: 60 * 60 * 24 * 7, // 7 天過期
    path: '/',
  })
}
```

> **警告**：生產環境必須設定 `secure: true`。開發環境（HTTP）可暫時設為 `false`。

---

## 端點定義

| 方法 | 路徑 | 描述 | 認證 | Request Body | 成功回應 | 錯誤碼 |
|------|------|------|------|-------------|---------|--------|
| GET | `/api/[resource]` | 取得列表（支援分頁與篩選） | [依需求] | — | `{ data: T[], meta: PageMeta }` (200) | 401, 500 |
| GET | `/api/[resource]/:id` | 取得單筆詳情 | [依需求] | — | `T` (200) | 401, 404, 500 |
| POST | `/api/[resource]` | 建立新資源 | [依需求] | `CreateInput` | `T` (201) | 400, 401, 409, 500 |
| PATCH | `/api/[resource]/:id` | 部分更新資源 | [依需求] | `UpdateInput` | `T` (200) | 400, 401, 403, 404, 500 |
| DELETE | `/api/[resource]/:id` | 刪除資源 | [依需求] | — | `T` (200)（回傳被刪除的物件） | 401, 403, 404, 500 |

> 使用 PATCH（非 PUT），因為 PATCH 支援部分更新，不需要傳送完整物件。

---

## 分頁、篩選與排序標準

### 分頁參數

| 參數 | 類型 | 預設值 | 說明 | 範例 |
|------|------|--------|------|------|
| `page` | number | 1 | 頁碼（從 1 開始） | `?page=2` |
| `limit` | number | 20 | 每頁筆數（最大 100） | `?limit=50` |
| `sort` | string | `createdAt` | 排序欄位 | `?sort=title` |
| `order` | string | `desc` | 排序方向（`asc` / `desc`） | `?order=asc` |

### 篩選參數

| 參數 | 類型 | 說明 | 範例 |
|------|------|------|------|
| `search` | string | 全文搜尋（模糊比對） | `?search=關鍵字` |
| `status` | string | 狀態篩選 | `?status=active` |
| `[field]` | string | 精確比對欄位值 | `?completed=true` |
| `from` | string | 日期範圍起始（ISO 8601） | `?from=2024-01-01` |
| `to` | string | 日期範圍結束（ISO 8601） | `?to=2024-12-31` |

### 分頁回應格式

```typescript
// 分頁 metadata 型別定義
export interface PageMeta {
  page: number       // 目前頁碼
  limit: number      // 每頁筆數
  total: number      // 總筆數
  totalPages: number  // 總頁數
}

// 列表回應格式
export interface PaginatedResponse<T> {
  data: T[]
  meta: PageMeta
}
```

### 分頁查詢參數驗證

```typescript
// types/pagination.ts
import { z } from 'zod'

export const paginationSchema = z.object({
  page: z.coerce.number().int().min(1).default(1),
  limit: z.coerce.number().int().min(1).max(100).default(20),
  sort: z.enum(['createdAt', 'updatedAt', '[排序欄位]']).default('createdAt'),
  order: z.enum(['asc', 'desc']).default('desc'),
  search: z.string().optional(),
})

export type PaginationInput = z.infer<typeof paginationSchema>
```

### 分頁 API Handler 範本

```typescript
// server/api/[resource]/index.get.ts
import { paginationSchema } from '~~/types/pagination'

export default defineEventHandler(async (event) => {
  const query = getQuery(event)
  const parsed = paginationSchema.safeParse(query)

  if (!parsed.success) {
    throw createError({
      statusCode: 400,
      statusMessage: '分頁參數格式錯誤',
      data: parsed.error.flatten(),
    })
  }

  const { page, limit, sort, order, search } = parsed.data

  const where = search
    ? { title: { contains: search } }
    : {}

  const [data, total] = await Promise.all([
    prisma.[resource].findMany({
      where,
      orderBy: { [sort]: order },
      skip: (page - 1) * limit,
      take: limit,
    }),
    prisma.[resource].count({ where }),
  ])

  return {
    data: data.map(item => ({
      id: item.id,
      title: item.title,
      completed: item.completed,
      createdAt: item.createdAt.toISOString(),
      updatedAt: item.updatedAt.toISOString(),
    })),
    meta: {
      page,
      limit,
      total,
      totalPages: Math.ceil(total / limit),
    },
  }
})
```

---

## 型別定義（`types/[resource].ts`）

```typescript
import { z } from 'zod'

// =============================================================
// Zod Schemas（Single Source of Truth — 所有驗證邏輯的唯一來源）
// =============================================================

export const create[Resource]Schema = z.object({
  // 必填欄位
  title: z.string().trim().min(1, '標題不可為空').max(200, '標題不可超過 200 字元'),
})

export const update[Resource]Schema = z.object({
  // 所有欄位可選，但至少需提供一個
  title: z.string().trim().min(1).max(200).optional(),
  completed: z.boolean().optional(),
}).refine(
  (data) => Object.values(data).some((v) => v !== undefined),
  { message: '至少需提供一個欄位進行更新' }
)

// =============================================================
// TypeScript 型別（從 Zod schema 自動推導，確保型別與驗證一致）
// =============================================================

export type Create[Resource]Input = z.infer<typeof create[Resource]Schema>
export type Update[Resource]Input = z.infer<typeof update[Resource]Schema>

// =============================================================
// 資料模型（API 回傳格式 — 從 Prisma 模型推導）
// =============================================================

// 注意：此型別描述 API 回傳的序列化格式（DateTime 已轉為 ISO 字串）。
// 若專案有對應的 Prisma model，建議使用 Prisma 產生的型別搭配 Omit/Pick 組合，
// 或定義一個 Zod schema 並使用 z.infer 推導，保持 Single Source of Truth。
export interface [Resource] {
  id: number          // 若使用 autoincrement()；如使用 cuid()/uuid() 則為 string
  title: string
  completed: boolean
  createdAt: string  // ISO 8601 格式，例如：2024-01-15T08:30:00.000Z
  updatedAt: string  // ISO 8601 格式
}

// =============================================================
// 回應型別
// =============================================================

// DELETE 回應直接回傳被刪除的物件（與 Phase 04 一致）
// 不再使用 { deleted: true } 格式
```

> **設計原則**：Zod schema 是驗證邏輯的唯一來源（Single Source of Truth）。TypeScript 型別透過 `z.infer` 從 schema 自動推導，避免型別與驗證規則不同步的問題。

---

## API Handler 範本

### 建立資源（POST）

```typescript
// server/api/[resource]/index.post.ts
import { create[Resource]Schema } from '~~/types/[resource]'

export default defineEventHandler(async (event) => {
  const body = await readBody(event)
  const result = create[Resource]Schema.safeParse(body)

  if (!result.success) {
    throw createError({
      statusCode: 400,
      statusMessage: result.error.errors[0]?.message ?? '請求格式錯誤',
    })
  }

  const item = await prisma.[resource].create({
    data: result.data,
  })

  setResponseStatus(event, 201)
  return {
    id: item.id,
    title: item.title,
    completed: item.completed,
    createdAt: item.createdAt.toISOString(),
    updatedAt: item.updatedAt.toISOString(),
  }
})
```

### 更新資源（PATCH）

```typescript
// server/api/[resource]/[id].patch.ts
import { update[Resource]Schema } from '~~/types/[resource]'
import { Prisma } from '../../generated/prisma/client'

export default defineEventHandler(async (event) => {
  const id = Number(getRouterParam(event, 'id'))
  if (Number.isNaN(id)) {
    throw createError({ statusCode: 400, statusMessage: '無效的 ID 格式' })
  }

  const body = await readBody(event)
  const result = update[Resource]Schema.safeParse(body)
  if (!result.success) {
    throw createError({
      statusCode: 400,
      statusMessage: result.error.errors[0]?.message ?? '請求格式錯誤',
    })
  }

  // 直接 update + catch P2025，避免 TOCTOU（Time of Check to Time of Use）競爭條件
  let item
  try {
    item = await prisma.[resource].update({
      where: { id },
      data: result.data,
    })
  } catch (error: unknown) {
    if (error instanceof Prisma.PrismaClientKnownRequestError && error.code === 'P2025') {
      throw createError({ statusCode: 404, statusMessage: `找不到 ID 為 ${id} 的資源` })
    }
    throw error
  }

  return {
    id: item.id,
    title: item.title,
    completed: item.completed,
    createdAt: item.createdAt.toISOString(),
    updatedAt: item.updatedAt.toISOString(),
  }
})
```

### 刪除資源（DELETE）

```typescript
// server/api/[resource]/[id].delete.ts
import { Prisma } from '../../generated/prisma/client'

export default defineEventHandler(async (event) => {
  const id = Number(getRouterParam(event, 'id'))
  if (Number.isNaN(id)) {
    throw createError({ statusCode: 400, statusMessage: '無效的 ID 格式' })
  }

  let item
  try {
    item = await prisma.[resource].delete({ where: { id } })
  } catch (error: unknown) {
    if (error instanceof Prisma.PrismaClientKnownRequestError && error.code === 'P2025') {
      throw createError({ statusCode: 404, statusMessage: `找不到 ID 為 ${id} 的資源` })
    }
    throw error
  }

  // 回傳被刪除的物件（與 Phase 04 一致），DateTime 欄位須序列化
  return {
    id: item.id,
    title: item.title,
    completed: item.completed,
    createdAt: item.createdAt.toISOString(),
    updatedAt: item.updatedAt.toISOString(),
  }
})
```

---

## 非 CRUD API 模式

> 以下模式為 CRUD 以外的常見需求。根據功能需求選用，非必要不實作。

### 模式一：檔案上傳

```typescript
// server/api/upload.post.ts
import { readMultipartFormData } from 'h3'
import { z } from 'zod'

const UploadSchema = z.object({
  filename: z.string().min(1),
  type: z.enum(['image/jpeg', 'image/png', 'image/webp', 'application/pdf']),
  size: z.number().max(10 * 1024 * 1024), // 10MB 上限
})

export default defineEventHandler(async (event) => {
  const files = await readMultipartFormData(event)
  if (!files || files.length === 0) {
    throw createError({ statusCode: 400, statusMessage: '未上傳檔案' })
  }

  const file = files[0]
  const validation = UploadSchema.safeParse({
    filename: file.filename,
    type: file.type,
    size: file.data.length,
  })

  if (!validation.success) {
    throw createError({ statusCode: 400, statusMessage: validation.error.issues[0].message })
  }

  // 儲存至 storage（根據部署環境選擇 local / S3 / R2）
  const storage = useStorage('uploads')
  const key = `${Date.now()}-${file.filename}`
  await storage.setItemRaw(key, file.data)

  setResponseStatus(event, 201)
  return { key, filename: file.filename, size: file.data.length }
})
```

### 模式二：非同步任務（Long-Running Job）

```typescript
// server/api/jobs/index.post.ts — 提交任務
export default defineEventHandler(async (event) => {
  const body = await readValidatedBody(event, JobCreateSchema.safeParse)
  if (!body.success) {
    throw createError({ statusCode: 400, statusMessage: body.error.issues[0].message })
  }

  const job = await db.job.create({
    data: { type: body.data.type, status: 'PENDING', payload: body.data.payload },
  })

  // 觸發背景處理（根據部署環境選擇：Nitro task / 外部 queue / cron）
  // 不要在 handler 中直接執行耗時操作
  setResponseStatus(event, 202) // 202 Accepted（非 201）
  return { jobId: job.id, status: 'PENDING', checkUrl: `/api/jobs/${job.id}` }
})

// server/api/jobs/[id].get.ts — 查詢任務狀態
export default defineEventHandler(async (event) => {
  const id = Number(getRouterParam(event, 'id'))
  if (Number.isNaN(id)) {
    throw createError({ statusCode: 400, statusMessage: 'Invalid job ID' })
  }

  const job = await db.job.findUnique({ where: { id } })
  if (!job) {
    throw createError({ statusCode: 404, statusMessage: 'Job not found' })
  }

  return {
    id: job.id,
    status: job.status, // PENDING | PROCESSING | COMPLETED | FAILED
    result: job.status === 'COMPLETED' ? job.result : undefined,
    error: job.status === 'FAILED' ? job.error : undefined,
    createdAt: job.createdAt.toISOString(),
    completedAt: job.completedAt?.toISOString(),
  }
})
```

### 模式三：Server-Sent Events（即時推送）

```typescript
// server/api/events.get.ts — SSE 端點
export default defineEventHandler(async (event) => {
  setResponseHeader(event, 'content-type', 'text/event-stream')
  setResponseHeader(event, 'cache-control', 'no-cache')
  setResponseHeader(event, 'connection', 'keep-alive')

  const writer = event.node.res

  // 發送初始連線確認
  writer.write(`data: ${JSON.stringify({ type: 'connected' })}\n\n`)

  // 定期發送心跳（防止連線超時）
  const heartbeat = setInterval(() => {
    writer.write(`: heartbeat\n\n`)
  }, 30000)

  // 監聽事件（根據需求替換為實際的事件源）
  const cleanup = onSomeEvent((data) => {
    writer.write(`data: ${JSON.stringify(data)}\n\n`)
  })

  // 連線關閉時清理
  event.node.req.on('close', () => {
    clearInterval(heartbeat)
    cleanup()
  })
})
```

**前端接收 SSE**：
```typescript
// app/composables/useSSE.ts
export function useSSE(url: string) {
  const events = ref<unknown[]>([])
  const connected = ref(false)
  let eventSource: EventSource | null = null

  const connect = () => {
    if (!import.meta.client) return // SSR 安全

    eventSource = new EventSource(url)
    eventSource.onopen = () => { connected.value = true }
    eventSource.onmessage = (e) => { events.value.push(JSON.parse(e.data)) }
    eventSource.onerror = () => { connected.value = false }
  }

  const disconnect = () => {
    eventSource?.close()
    connected.value = false
  }

  onMounted(connect)
  onUnmounted(disconnect)

  return { events: readonly(events), connected: readonly(connected) }
}
```

### 何時選用哪個模式

| 需求 | 推薦模式 | HTTP Status |
|------|---------|-------------|
| 即時新增/修改資料 | 標準 CRUD（POST/PATCH） | 201/200 |
| 上傳檔案（< 10MB） | 檔案上傳模式 | 201 |
| 耗時操作（報表生成、批次處理） | 非同步任務模式 | 202 Accepted |
| 即時通知（新訊息、狀態更新） | SSE 模式 | 200（streaming） |
| 雙向即時通訊（聊天室） | WebSocket（超出本模板範圍） | 101 Upgrade |

---

## 檔案上傳模式（如適用）

> 若此功能不涉及檔案上傳，可刪除此區塊。

### 上傳端點

| 方法 | 路徑 | 描述 | 限制 |
|------|------|------|------|
| POST | `/api/upload` | 上傳單一檔案 | 最大 10MB |
| POST | `/api/upload/batch` | 批次上傳（最多 5 個檔案） | 每個最大 10MB |

### 允許的檔案類型

```typescript
const ALLOWED_MIME_TYPES = [
  'image/jpeg',
  'image/png',
  'image/webp',
  'application/pdf',
] as const

const MAX_FILE_SIZE = 10 * 1024 * 1024 // 10MB
```

### 上傳 Handler 範本

```typescript
// server/api/upload.post.ts
export default defineEventHandler(async (event) => {
  const formData = await readMultipartFormData(event)
  if (!formData || formData.length === 0) {
    throw createError({ statusCode: 400, statusMessage: '未提供檔案' })
  }

  const file = formData[0]

  // 驗證檔案類型
  if (!ALLOWED_MIME_TYPES.includes(file.type as typeof ALLOWED_MIME_TYPES[number])) {
    throw createError({ statusCode: 400, statusMessage: `不支援的檔案類型：${file.type}` })
  }

  // 驗證檔案大小
  if (file.data.length > MAX_FILE_SIZE) {
    throw createError({ statusCode: 400, statusMessage: '檔案大小超過 10MB 限制' })
  }

  // 儲存檔案（依專案需求選擇本地或雲端）
  const fileName = `${Date.now()}-${file.filename}`
  // ... 儲存邏輯

  return { url: `/uploads/${fileName}`, size: file.data.length }
})
```

---

## 速率限制策略

### 速率限制規則

| 端點類別 | 限制 | 時間窗口 | 識別方式 |
|----------|------|---------|---------|
| 一般讀取（GET） | 120 次 | 每分鐘 | IP 位址 |
| 寫入操作（POST/PATCH/DELETE） | 30 次 | 每分鐘 | IP 位址 |
| 認證端點（login/register） | 5 次 | 每分鐘 | IP 位址 |
| 檔案上傳 | 10 次 | 每分鐘 | 使用者 ID |

### 速率限制回應

當請求超過限制時，回傳以下回應：

```typescript
// HTTP 429 Too Many Requests
{
  statusCode: 429,
  statusMessage: '請求次數過多，請稍後再試',
  headers: {
    'Retry-After': '60',              // 建議等待秒數
    'X-RateLimit-Limit': '120',       // 時間窗口內的最大請求數
    'X-RateLimit-Remaining': '0',     // 剩餘可用請求數
    'X-RateLimit-Reset': '1704067200' // 限制重置的 Unix 時間戳
  }
}
```

### 速率限制中介層範本

```typescript
// server/middleware/rate-limit.ts
const rateLimitStore = new Map<string, { count: number; resetAt: number }>()

export default defineEventHandler(async (event) => {
  // 僅對 API 路徑啟用
  if (!event.path?.startsWith('/api')) return

  const ip = getRequestIP(event, { xForwardedFor: true }) ?? 'unknown'
  const now = Date.now()
  const windowMs = 60 * 1000 // 1 分鐘
  const isWrite = ['POST', 'PATCH', 'PUT', 'DELETE'].includes(event.method)
  const limit = isWrite ? 30 : 120

  const key = `${ip}:${isWrite ? 'write' : 'read'}`
  const record = rateLimitStore.get(key)

  if (!record || now > record.resetAt) {
    rateLimitStore.set(key, { count: 1, resetAt: now + windowMs })
    return
  }

  record.count++
  if (record.count > limit) {
    setResponseHeaders(event, {
      'Retry-After': String(Math.ceil((record.resetAt - now) / 1000)),
      'X-RateLimit-Limit': String(limit),
      'X-RateLimit-Remaining': '0',
      'X-RateLimit-Reset': String(Math.floor(record.resetAt / 1000)),
    })
    throw createError({ statusCode: 429, statusMessage: '請求次數過多，請稍後再試' })
  }
})
```

> **生產環境建議**：上述 in-memory 實作僅適用於單一實例。多實例部署時，請使用 Redis 等外部存儲作為速率限制的後端。

---

## 錯誤回應格式

所有 API 錯誤回應遵循統一格式，方便前端統一處理：

| 狀態碼 | 情境 | 回應格式 |
|--------|------|---------|
| 400 | Zod 驗證失敗 / 請求格式錯誤 | `{ statusCode: 400, statusMessage: '具體錯誤訊息' }` |
| 401 | 未認證（未登入或 token 過期） | `{ statusCode: 401, statusMessage: '未登入，請先進行身分驗證' }` |
| 403 | 未授權（權限不足） | `{ statusCode: 403, statusMessage: '無權執行此操作' }` |
| 404 | 資源不存在（Prisma P2025） | `{ statusCode: 404, statusMessage: '找不到指定資源' }` |
| 409 | 資源衝突（唯一值重複） | `{ statusCode: 409, statusMessage: '資源已存在' }` |
| 429 | 請求次數超過限制 | `{ statusCode: 429, statusMessage: '請求次數過多，請稍後再試' }` |
| 500 | 未預期的伺服器錯誤 | `{ statusCode: 500, statusMessage: 'Internal Server Error' }` |

### 全域錯誤處理範本

```typescript
// server/utils/error-handler.ts
import type { H3Error } from 'h3'
import { Prisma } from '../../generated/prisma/client'

/**
 * 將 Prisma 錯誤轉換為適當的 HTTP 錯誤
 * 在 API handler 的 catch 區塊中使用
 */
export function handlePrismaError(error: unknown): H3Error {
  if (error instanceof Prisma.PrismaClientKnownRequestError) {
    switch (error.code) {
      case 'P2025':
        return createError({ statusCode: 404, statusMessage: '找不到指定資源' })
      case 'P2002':
        return createError({ statusCode: 409, statusMessage: '資源已存在（唯一值衝突）' })
      case 'P2003':
        return createError({ statusCode: 400, statusMessage: '關聯資源不存在（外鍵約束失敗）' })
      case 'P2014':
        return createError({ statusCode: 400, statusMessage: '操作違反關聯約束' })
      default:
        return createError({ statusCode: 500, statusMessage: 'Internal Server Error' })
    }
  }

  return createError({ statusCode: 500, statusMessage: 'Internal Server Error' })
}
```

---

## Prisma 錯誤碼對照表

| Prisma 錯誤碼 | HTTP 狀態碼 | 說明 | 建議的使用者訊息 |
|--------------|-------------|------|----------------|
| P2000 | 400 | 值超出欄位長度限制 | 輸入內容超出長度限制 |
| P2002 | 409 | 唯一值約束衝突 | 此資源已存在 |
| P2003 | 400 | 外鍵約束失敗 | 關聯資源不存在 |
| P2014 | 400 | 關聯約束衝突 | 操作違反資料關聯規則 |
| P2025 | 404 | 找不到記錄 | 找不到指定資源 |

---

## API 版本管理（如適用）

> 若專案初期不需版本管理，可刪除此區塊。日後如需支援多版本 API，依以下策略實作。

### 版本策略

- **URL 路徑版本**：`/api/v1/[resource]`、`/api/v2/[resource]`
- **版本升級原則**：破壞性變更（Breaking Change）才升級主版本號
- **向下相容**：新增欄位不升版，移除或改名欄位需升版
- **棄用通知**：舊版 API 回應中加入 `Deprecation` header

### 目錄結構

```
server/
  api/
    v1/
      [resource]/
        index.get.ts
        index.post.ts
        [id].patch.ts
        [id].delete.ts
    v2/
      [resource]/
        index.get.ts    # 新版端點
```
