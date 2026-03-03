# Phase 4：後端 API 開發

## ⚡ 核心指令（必讀）

> 以下為本 Phase 最關鍵的規則，即使略讀也請務必記住這些要點：

1. **Prisma 6 匯入路徑必須是 `generated/prisma/client`**，不是 `generated/prisma` 也不是 `@prisma/client`
2. **禁止 TOCTOU 模式**：不可先 `findUnique` 再 `update/delete`，必須直接操作 + `catch P2025`
3. **所有 POST/PATCH handler 必須使用 Zod `safeParse`** 驗證輸入，禁止使用 `parse` 或不驗證
4. **單筆 API 回應直接回傳物件；列表回應使用 `{ data: [...], meta: {...} }` 格式**，DateTime 欄位必須呼叫 `.toISOString()` 序列化
5. **Server 端匯入型別使用 `~~`（雙波浪號）**，因為 Nuxt 4 相容模式下 `~` 指向 `app/`
6. **所有寫入操作（create/update/delete）必須記錄日誌**，使用結構化 `logger`
7. **POST 成功回傳 HTTP 201**，驗證錯誤回傳 400，找不到回傳 404，重複回傳 409

---

## 執行者
backend-dev agent

## 輸入
- `docs/design/architecture.md`（API 設計、Prisma Schema、型別定義）
- `types/` 目錄（Zod Schema）
- `prisma/schema.prisma`

## 目標
實作架構文件中定義的所有 API 端點。每個端點必須具備型別安全（type-safe）、輸入驗證（validation）、完整的錯誤處理、以及日誌記錄。

---

## 前置檢查清單（Phase 3 → 4 交接）

在開始後端開發前，**必須**確認以下項目：

- [ ] `docs/design/architecture.md` 存在且包含 API 設計表格
- [ ] `types/` 目錄已有型別定義檔
- [ ] `prisma/schema.prisma` 已定義資料模型
- [ ] `AGENTS.md` 已同步更新（**重新讀取**，Phase 3 可能有更新）
- [ ] `npm run dev` 可正常啟動

> **重要**：必須重新讀取 `AGENTS.md`，因為 Phase 3 可能已更新技術棧版本或新增規範。

---

## 步驟

### 4.1 閱讀架構文件

完整閱讀 `docs/design/architecture.md`，擷取以下資訊：
- Prisma Schema（資料模型定義）
- API 端點表格（HTTP Method、路徑、Request Body、Response、狀態碼）
- 型別與 Zod Schema 定義
- 模型之間的關聯關係（一對多、多對多等）

### 4.2 將 Prisma Schema 同步到資料庫

```bash
npx prisma db push
```

驗證產生的 Client 存在於 `generated/prisma/` 目錄下。

> **嚴重注意：Prisma 6 匯入路徑**
> 正確的匯入路徑是 `generated/prisma/client`，**不是** `generated/prisma`。
>
> ```typescript
> // 正確
> import { PrismaClient } from '../../generated/prisma/client'
>
> // 錯誤 —— 會拋出 "Cannot find module"
> import { PrismaClient } from '../../generated/prisma'
> ```

### 4.3 建立 Prisma Client 單例（Singleton）

**`server/utils/db.ts`**
```typescript
import { PrismaClient } from '../../generated/prisma/client'

// Nuxt dev server 會 HMR 重載，用全域變數避免連線洩漏
const globalForPrisma = globalThis as unknown as {
  prisma: PrismaClient | undefined
}

const prisma = globalForPrisma.prisma ?? new PrismaClient({
  log: import.meta.dev
    ? ['query', 'warn', 'error']
    : ['warn', 'error'],
})

if (import.meta.dev) {
  globalForPrisma.prisma = prisma
}

export default prisma
```

**關鍵說明：**
- 在 Nuxt Server Utils 中，`server/utils/` 目錄下的檔案會被自動匯入。因此可在 API 處理器中直接使用 `db`（檔名決定自動匯入的名稱）。
- 開發環境啟用 `query` 日誌，方便除錯 SQL 查詢效能。
- 正式環境僅記錄 `warn` 和 `error`，避免日誌過多影響效能。

> **為什麼使用單例？** Nuxt 的 Nitro 伺服器在開發模式下會重新載入模組，若不使用單例，可能會建立過多的資料庫連線，耗盡連線池（connection pool）。

### 4.4 建立伺服器端日誌工具

**`server/utils/logger.ts`**
```typescript
type LogLevel = 'info' | 'warn' | 'error' | 'debug'

interface LogEntry {
  level: LogLevel
  message: string
  context?: Record<string, unknown>
  timestamp: string
}

function createLog(level: LogLevel, message: string, context?: Record<string, unknown>): LogEntry {
  return {
    level,
    message,
    context,
    timestamp: new Date().toISOString(),
  }
}

export const logger = {
  info: (message: string, context?: Record<string, unknown>) => {
    const entry = createLog('info', message, context)
    console.log(JSON.stringify(entry))
  },
  warn: (message: string, context?: Record<string, unknown>) => {
    const entry = createLog('warn', message, context)
    console.warn(JSON.stringify(entry))
  },
  error: (message: string, context?: Record<string, unknown>) => {
    const entry = createLog('error', message, context)
    console.error(JSON.stringify(entry))
  },
  debug: (message: string, context?: Record<string, unknown>) => {
    if (import.meta.dev) {
      const entry = createLog('debug', message, context)
      console.debug(JSON.stringify(entry))
    }
  },
}
```

**為什麼需要結構化日誌？**
- JSON 格式的日誌可以被日誌收集工具（如 ELK、Datadog、CloudWatch）自動解析。
- 包含 timestamp 和 context 方便追蹤問題。
- `debug` 等級僅在開發環境輸出，避免正式環境的日誌雜訊。

### 4.5 建立伺服器中介層（Server Middleware）

#### 4.5.1 請求日誌中介層

**`server/middleware/01.request-log.ts`**

```typescript
export default defineEventHandler((event) => {
  const method = event.method
  const path = getRequestURL(event).pathname

  // 跳過靜態資源和內部請求
  if (path.startsWith('/_nuxt') || path.startsWith('/__nuxt')) {
    return
  }

  logger.info('收到請求', {
    method,
    path,
    userAgent: getRequestHeader(event, 'user-agent'),
  })
})
```

> **中介層命名慣例：** 使用數字前綴（如 `01.`、`02.`）來控制執行順序。Nuxt 會按照檔案名稱的字母順序執行中介層。

#### 4.5.2 錯誤處理中介層

**`server/middleware/02.error-handler.ts`**

```typescript
export default defineEventHandler(async (event) => {
  // 此中介層不做任何處理，僅作為示範
  // 在實際專案中，可在此處加入全域錯誤回報邏輯（如 Sentry）
})
```

> **注意：** Nuxt/Nitro 的 server middleware 無法使用 try-catch 包住後續的 handler。全域錯誤處理建議透過 Nitro 的 `errorHandler` 設定，或在每個 API handler 中各自處理。

### 4.6 實作 API 端點

依照架構文件的 API 表格逐一實作。以下為各種操作的標準範本。

---

## API 處理器標準範本

### GET 列表（含分頁與篩選）：`server/api/[resource]/index.get.ts`

```typescript
import { z } from 'zod'

// 通用的分頁查詢參數 Schema
// 重要：sortBy 必須使用 z.enum 白名單，禁止接受任意字串
// 避免攻擊者透過注入不存在的欄位名稱觸發資料庫錯誤或資訊洩漏
const PaginationSchema = z.object({
  page: z.coerce.number().int().min(1).default(1),
  limit: z.coerce.number().int().min(1).max(100).default(20),
  sortBy: z.enum(['createdAt', 'updatedAt', 'name']).default('createdAt'),
  sortOrder: z.enum(['asc', 'desc']).default('desc'),
})

export default defineEventHandler(async (event) => {
  const query = getQuery(event)
  const parsed = PaginationSchema.safeParse(query)

  if (!parsed.success) {
    throw createError({
      statusCode: 400,
      statusMessage: '查詢參數格式錯誤',
      data: parsed.error.flatten(),
    })
  }

  const { page, limit, sortBy, sortOrder } = parsed.data
  const skip = (page - 1) * limit

  // 根據架構文件決定篩選條件（where）和排序欄位（orderBy）
  const [items, total] = await Promise.all([
    db.task.findMany({
      skip,
      take: limit,
      orderBy: sortBy ? { [sortBy]: sortOrder } : { createdAt: 'desc' },
    }),
    db.task.count(),
  ])

  return {
    data: items.map(item => ({
      ...item,
      createdAt: item.createdAt.toISOString(),
      updatedAt: item.updatedAt.toISOString(),
    })),
    meta: {
      total,
      page,
      limit,
      totalPages: Math.ceil(total / limit),
    },
  }
})
```

**分頁回應格式說明：**

| 欄位 | 說明 |
|------|------|
| `data` | 當前頁面的資料陣列 |
| `meta.total` | 資料總筆數 |
| `meta.page` | 當前頁碼 |
| `meta.limit` | 每頁筆數 |
| `meta.totalPages` | 總頁數 |

> **簡化版本：** 若專案資料量小、不需要分頁，可退回簡單版本：
>
> ```typescript
> export default defineEventHandler(async () => {
>   const items = await db.task.findMany({
>     orderBy: { createdAt: 'desc' },
>   })
>   return {
>     data: items.map(item => ({
>       ...item,
>       createdAt: item.createdAt.toISOString(),
>       updatedAt: item.updatedAt.toISOString(),
>     })),
>   }
> })
> ```

### GET 單筆：`server/api/[resource]/[id].get.ts`

```typescript
export default defineEventHandler(async (event) => {
  const id = Number(getRouterParam(event, 'id'))
  if (Number.isNaN(id)) {
    throw createError({ statusCode: 400, statusMessage: '無效的 ID 格式' })
  }

  const item = await db.task.findUnique({ where: { id } })
  if (!item) {
    throw createError({ statusCode: 404, statusMessage: '找不到指定的資源' })
  }

  return {
    ...item,
    createdAt: item.createdAt.toISOString(),
    updatedAt: item.updatedAt.toISOString(),
  }
})
```

> **使用 UUID 作為 ID 的情況：** 若模型使用 UUID（字串型別）而非自增數字，將 `Number(getRouterParam(...))` 改為直接使用字串，並用 Zod 的 `z.string().uuid()` 驗證格式。

### POST 建立：`server/api/[resource]/index.post.ts`

```typescript
import { CreateTaskSchema } from '~~/types/task'

export default defineEventHandler(async (event) => {
  const body = await readBody(event)
  const parsed = CreateTaskSchema.safeParse(body)

  if (!parsed.success) {
    throw createError({
      statusCode: 400,
      statusMessage: '輸入驗證失敗',
      data: parsed.error.flatten(),
    })
  }

  const item = await db.task.create({
    data: parsed.data,
  })

  logger.info('資源已建立', { resource: 'task', id: item.id })

  setResponseStatus(event, 201)
  return {
    ...item,
    createdAt: item.createdAt.toISOString(),
    updatedAt: item.updatedAt.toISOString(),
  }
})
```

> **路徑別名提醒：** 從 `~~/types/` 匯入型別（雙波浪號 = 專案根目錄），因為在 Nuxt 4 相容模式下 `~/` 指向 `app/` 目錄。

### PATCH 更新：`server/api/[resource]/[id].patch.ts`

> **嚴重警告：TOCTOU 競爭條件防範**
>
> TOCTOU = Time-of-Check to Time-of-Use（檢查時間與使用時間不一致）。這是一種競爭條件（race condition），在分別進行查詢（findUnique）與修改（update）的兩個操作之間，其他請求可能已刪除或修改了該筆記錄。

**錯誤寫法（有 TOCTOU 風險）：**
```typescript
// 絕對不要這樣寫
export default defineEventHandler(async (event) => {
  const id = Number(getRouterParam(event, 'id'))
  const body = await readBody(event)

  // 步驟 1：檢查是否存在
  const existing = await db.task.findUnique({ where: { id } })
  if (!existing) {
    throw createError({ statusCode: 404, statusMessage: '找不到' })
  }

  // BUG：在 findUnique 和 update 之間，另一個請求可能已經刪除了這筆記錄。
  // 下方的 update 會拋出未處理的 Prisma 錯誤。

  // 步驟 2：更新
  const updated = await db.task.update({
    where: { id },
    data: body,
  })
  return { data: updated }
})
```

**正確寫法（原子操作 + 錯誤處理）：**
```typescript
import { Prisma } from '../../generated/prisma/client'
import { UpdateTaskSchema } from '~~/types/task'

export default defineEventHandler(async (event) => {
  const id = Number(getRouterParam(event, 'id'))
  if (Number.isNaN(id)) {
    throw createError({ statusCode: 400, statusMessage: '無效的 ID 格式' })
  }

  const body = await readBody(event)
  const parsed = UpdateTaskSchema.safeParse(body)

  if (!parsed.success) {
    throw createError({
      statusCode: 400,
      statusMessage: '輸入驗證失敗',
      data: parsed.error.flatten(),
    })
  }

  try {
    const item = await db.task.update({
      where: { id },
      data: parsed.data,
    })

    logger.info('資源已更新', { resource: 'task', id })

    return {
      ...item,
      createdAt: item.createdAt.toISOString(),
      updatedAt: item.updatedAt.toISOString(),
    }
  }
  catch (error: unknown) {
    if (error instanceof Prisma.PrismaClientKnownRequestError && error.code === 'P2025') {
      throw createError({ statusCode: 404, statusMessage: '找不到指定的資源' })
    }
    throw error
  }
})
```

### DELETE 刪除：`server/api/[resource]/[id].delete.ts`

```typescript
import { Prisma } from '../../generated/prisma/client'

export default defineEventHandler(async (event) => {
  const id = Number(getRouterParam(event, 'id'))
  if (Number.isNaN(id)) {
    throw createError({ statusCode: 400, statusMessage: '無效的 ID 格式' })
  }

  try {
    const item = await db.task.delete({ where: { id } })

    logger.info('資源已刪除', { resource: 'task', id })

    return {
      ...item,
      createdAt: item.createdAt.toISOString(),
      updatedAt: item.updatedAt.toISOString(),
    }
  }
  catch (error: unknown) {
    if (error instanceof Prisma.PrismaClientKnownRequestError && error.code === 'P2025') {
      throw createError({ statusCode: 404, statusMessage: '找不到指定的資源' })
    }
    throw error
  }
})
```

---

## 交易處理（Transaction）模式

當多個資料庫操作必須一起成功或一起失敗時，使用 Prisma 的交易機制：

### 互動式交易（Interactive Transaction）

```typescript
export default defineEventHandler(async (event) => {
  const body = await readBody(event)

  // 所有操作在同一個交易中執行
  // 若任何步驟失敗，全部回滾
  const result = await db.$transaction(async (tx) => {
    // 步驟 1：建立主記錄
    const order = await tx.order.create({
      data: {
        userId: body.userId,
        status: 'pending',
      },
    })

    // 步驟 2：建立關聯記錄
    const items = await Promise.all(
      body.items.map((item: { productId: number, quantity: number }) =>
        tx.orderItem.create({
          data: {
            orderId: order.id,
            productId: item.productId,
            quantity: item.quantity,
          },
        }),
      ),
    )

    // 步驟 3：更新庫存
    for (const item of body.items) {
      await tx.product.update({
        where: { id: item.productId },
        data: {
          stock: { decrement: item.quantity },
        },
      })
    }

    return { order, items }
  })

  setResponseStatus(event, 201)
  return { data: result }
})
```

### 批次交易（Sequential Transaction）

```typescript
// 當多個操作需要原子性但互相獨立時
const [deletedItems, updatedOrder] = await db.$transaction([
  db.orderItem.deleteMany({ where: { orderId: id } }),
  db.order.update({ where: { id }, data: { status: 'cancelled' } }),
])
```

**使用時機：**

| 情境 | 建議方式 |
|------|----------|
| 建立主記錄 + 多個關聯記錄 | 互動式交易 `$transaction(async (tx) => ...)` |
| 多個互不依賴的寫入操作 | 批次交易 `$transaction([...])` |
| 單一 CRUD 操作 | 不需要交易 |
| 讀取操作 | 不需要交易（除非需要快照隔離（snapshot isolation）） |

---

## 批次操作（Batch Operations）模式

### 批次建立

```typescript
import { z } from 'zod'
import { CreateTaskSchema } from '~~/types/task'

const BatchCreateSchema = z.object({
  items: z.array(CreateTaskSchema).min(1).max(100),
})

export default defineEventHandler(async (event) => {
  const body = await readBody(event)
  const parsed = BatchCreateSchema.safeParse(body)

  if (!parsed.success) {
    throw createError({
      statusCode: 400,
      statusMessage: '輸入驗證失敗',
      data: parsed.error.flatten(),
    })
  }

  // 使用 createMany 進行批次新增（效能優於逐筆 create）
  const result = await db.task.createMany({
    data: parsed.data.items,
    skipDuplicates: true, // 跳過重複記錄而非拋出錯誤
  })

  logger.info('批次建立完成', { resource: 'task', count: result.count })

  setResponseStatus(event, 201)
  return {
    data: { count: result.count },
  }
})
```

### 批次刪除

```typescript
import { z } from 'zod'

const BatchDeleteSchema = z.object({
  ids: z.array(z.number().int().positive()).min(1).max(100),
})

export default defineEventHandler(async (event) => {
  const body = await readBody(event)
  const parsed = BatchDeleteSchema.safeParse(body)

  if (!parsed.success) {
    throw createError({
      statusCode: 400,
      statusMessage: '輸入驗證失敗',
      data: parsed.error.flatten(),
    })
  }

  const result = await db.task.deleteMany({
    where: { id: { in: parsed.data.ids } },
  })

  logger.info('批次刪除完成', { resource: 'task', count: result.count })

  return {
    data: { count: result.count },
  }
})
```

> **限制筆數：** 批次操作務必限制上限（如 `.max(100)`），防止惡意請求一次刪除/建立過多記錄而拖垮資料庫。

---

## 篩選與搜尋模式

### 動態篩選器模式

```typescript
import { z } from 'zod'

const FilterSchema = z.object({
  status: z.enum(['pending', 'active', 'done']).optional(),
  search: z.string().max(100).optional(),
  createdAfter: z.coerce.date().optional(),
  createdBefore: z.coerce.date().optional(),
})

export default defineEventHandler(async (event) => {
  const query = getQuery(event)
  const parsed = FilterSchema.safeParse(query)

  if (!parsed.success) {
    throw createError({
      statusCode: 400,
      statusMessage: '篩選條件格式錯誤',
      data: parsed.error.flatten(),
    })
  }

  const { status, search, createdAfter, createdBefore } = parsed.data

  // 動態組合 where 條件
  const where: Record<string, unknown> = {}

  if (status) {
    where.status = status
  }

  if (search) {
    where.title = { contains: search }
    // SQLite 的 contains 預設為大小寫敏感
    // PostgreSQL 可使用 mode: 'insensitive'
  }

  if (createdAfter || createdBefore) {
    where.createdAt = {
      ...(createdAfter && { gte: createdAfter }),
      ...(createdBefore && { lte: createdBefore }),
    }
  }

  const items = await db.task.findMany({
    where,
    orderBy: { createdAt: 'desc' },
  })

  return {
    data: items.map(item => ({
      ...item,
      createdAt: item.createdAt.toISOString(),
      updatedAt: item.updatedAt.toISOString(),
    })),
  }
})
```

---

## 共用錯誤處理工具

建議在 `server/utils/` 中建立可重用的錯誤處理函式：

**`server/utils/prisma-error.ts`**

```typescript
import { Prisma } from '../../generated/prisma/client'

/**
 * 處理 Prisma 已知錯誤並轉換為對應的 HTTP 錯誤
 * 若非 Prisma 已知錯誤則重新拋出
 */
export function handlePrismaError(error: unknown, resourceName: string = '資源'): never {
  if (error instanceof Prisma.PrismaClientKnownRequestError) {
    switch (error.code) {
      case 'P2025':
        throw createError({
          statusCode: 404,
          statusMessage: `找不到指定的${resourceName}`,
        })
      case 'P2002': {
        const fields = (error.meta?.target as string[])?.join(', ') || '未知欄位'
        throw createError({
          statusCode: 409,
          statusMessage: `${resourceName}已存在（重複的欄位：${fields}）`,
        })
      }
      case 'P2003':
        throw createError({
          statusCode: 400,
          statusMessage: `關聯的${resourceName}不存在`,
        })
      case 'P2014':
        throw createError({
          statusCode: 400,
          statusMessage: `無法操作：${resourceName}仍有必要的關聯資料`,
        })
      default:
        logger.error('未處理的 Prisma 錯誤', {
          code: error.code,
          message: error.message,
          meta: error.meta,
        })
        throw createError({
          statusCode: 500,
          statusMessage: '伺服器內部錯誤',
        })
    }
  }

  // 非 Prisma 錯誤，直接拋出
  throw error
}
```

**使用方式：**

```typescript
export default defineEventHandler(async (event) => {
  const id = Number(getRouterParam(event, 'id'))
  if (Number.isNaN(id)) {
    throw createError({ statusCode: 400, statusMessage: '無效的 ID 格式' })
  }

  try {
    const item = await db.task.update({
      where: { id },
      data: parsed.data,
    })
    return item
  }
  catch (error: unknown) {
    handlePrismaError(error, '任務')
  }
})
```

---

## Prisma 錯誤碼速查表

| 錯誤碼 | 意義 | HTTP 狀態碼 | 處理方式 |
|--------|------|-------------|----------|
| `P2025` | 記錄不存在（對不存在的記錄執行 update/delete） | 404 | 捕捉並回傳 `createError({ statusCode: 404 })` |
| `P2002` | 唯一約束違反（Unique constraint violation） | 409 | 捕捉並回傳 `createError({ statusCode: 409, statusMessage: '資料已存在' })` |
| `P2003` | 外鍵約束違反（Foreign key constraint violation） | 400 | 捕捉並回傳 `createError({ statusCode: 400, statusMessage: '關聯資源不存在' })` |
| `P2014` | 必要關聯違反（Required relation violation） | 400 | 檢查 Schema 中的 cascade 規則 |
| `P2021` | 資料表不存在 | 500 | 執行 `npx prisma db push` 同步 Schema |
| `P2024` | 連線池逾時（Timed out fetching connection from pool） | 503 | 增加連線池大小或減少並行查詢 |

---

## DateTime 序列化

Prisma 對 DateTime 欄位回傳的是 JavaScript `Date` 物件。Nuxt 的 API 回應序列化可能處理不一致。**必須在每個回應中明確轉換為 ISO 字串：**

```typescript
// 在每個包含 DateTime 欄位的單筆回應中（直接回傳物件）：
return {
  ...item,
  createdAt: item.createdAt.toISOString(),
  updatedAt: item.updatedAt.toISOString(),
}

// 在列表回應中：
return {
  data: items.map(item => ({
    ...item,
    createdAt: item.createdAt.toISOString(),
    updatedAt: item.updatedAt.toISOString(),
  })),
  meta: { total, page, limit, totalPages },
}
```

> **為什麼？** 若不明確序列化，`Date` 物件在 SSR（伺服器端渲染）和客戶端渲染時可能序列化為不同格式，導致 SSR Hydration Mismatch 錯誤。

**進階建議：** 若專案中有大量 DateTime 欄位，可建立共用的序列化輔助函式：

**`server/utils/serialize.ts`**
```typescript
/**
 * 將物件中所有 Date 實例轉換為 ISO 字串
 * 適用於 Prisma 回傳的物件
 */
export function serializeDates<T extends Record<string, unknown>>(obj: T): T {
  const result = { ...obj }
  for (const key in result) {
    if (result[key] instanceof Date) {
      (result as Record<string, unknown>)[key] = (result[key] as Date).toISOString()
    }
  }
  return result
}
```

使用方式：
```typescript
// 單筆回應 —— 直接回傳物件
return serializeDates(item)

// 列表回應 —— 包在 { data: [...], meta: {...} } 中
return { data: items.map(serializeDates), meta: { total, page, limit, totalPages } }
```

---

## API 回應格式規範

為確保前後端一致性，所有 API 回應必須遵守以下格式：

### 成功回應

```typescript
// 單筆資料 —— 直接回傳物件（不包裝 { data: ... }）
// 因為 Nuxt 的 useFetch 預設就會把整個回應當 data 使用
{ id: 1, title: '...', createdAt: '...', updatedAt: '...' }

// 列表資料（含分頁）
{
  data: [ { id: 1, ... }, { id: 2, ... } ],
  meta: { total: 50, page: 1, limit: 20, totalPages: 3 }
}

// 列表資料（不含分頁）
{ data: [ { id: 1, ... }, { id: 2, ... } ] }

// 批次操作結果
{ data: { count: 5 } }
```

### 錯誤回應

```typescript
// 由 createError 自動產生
{
  statusCode: 400,
  statusMessage: '輸入驗證失敗',
  data: { /* Zod flatten 後的錯誤詳情 */ }
}
```

---

## 反模式一覽

| 反模式 | 為什麼會失敗 | 正確做法 |
|--------|-------------|----------|
| 先 findUnique 再 update（TOCTOU） | 競爭條件；記錄可能在兩個操作之間被刪除 | 直接 update + catch P2025 |
| 直接寫 Raw SQL 查詢 | 繞過 Prisma 的型別安全和查詢驗證 | 使用 Prisma Client 方法 |
| Request body 使用 `any` 型別 | 失去 TypeScript 保護；執行時錯誤 | Zod safeParse + 型別推導 |
| 輸入資料未做驗證 | 接受格式錯誤的資料，安全風險 | 每個 POST/PATCH 都使用 Zod safeParse |
| 使用 `parse` 取代 `safeParse` | 輸入無效時會拋出例外（exception） | `safeParse` 回傳結果物件，可優雅處理 |
| 從 `generated/prisma` 匯入 | 路徑錯誤；Prisma 6 從 `client` 子路徑匯出 | 從 `generated/prisma/client` 匯入 |
| Server 端程式使用 `~` 匯入 | Nuxt 4 相容模式下 `~` = `app/` | 使用 `~~` 或相對路徑 |
| 回傳含有 Date 物件的原始 Prisma 結果 | SSR/Client Hydration Mismatch | 明確呼叫 `.toISOString()` |
| 使用 `throw new Error()` 處理 HTTP 錯誤 | 回傳 500 而非正確的狀態碼 | 使用 `createError({ statusCode, statusMessage })` |
| 批次操作不設上限 | 惡意請求可能一次操作數萬筆記錄 | 在 Zod Schema 中設定 `.max()` 限制 |
| 在每個 handler 重複撰寫 Prisma 錯誤處理 | 程式碼冗餘、不一致 | 使用共用的 `handlePrismaError` 工具函式 |
| 沒有記錄重要操作的日誌 | 無法追蹤問題、無法稽核 | 使用 `logger` 記錄所有寫入操作 |
| 不驗證 Query Parameters | 注入攻擊風險、非預期的查詢行為 | 使用 Zod 驗證所有查詢參數 |

---

## 自我檢查步驟

實作完所有端點後，逐項驗證：

1. **匯入路徑：** 確認所有 Prisma 匯入使用 `generated/prisma/client`（不是 `generated/prisma`）。
2. **Zod 驗證：** 每個 POST/PATCH 處理器都使用 `safeParse`，絕對不用 `parse`。
3. **HTTP 狀態碼：** POST 回傳 201、驗證錯誤回傳 400、找不到回傳 404、重複回傳 409。
4. **TOCTOU：** 沒有任何處理器在 update/delete 前先做 findUnique。全部使用 try-catch 搭配 P2025。
5. **DateTime：** 所有 DateTime 欄位都已序列化為 ISO 字串。
6. **日誌：** 所有寫入操作（create/update/delete）都有記錄日誌。
7. **錯誤處理：** 所有 Prisma 錯誤都有妥善處理（至少處理 P2025）。
8. **回應格式：** 單筆回應直接回傳物件；列表回應使用 `{ data: [...], meta: {...} }` 格式。
9. **批次限制：** 批次操作有合理的筆數上限。
10. **TypeScript：** 執行 `npx nuxi typecheck` 並修正所有錯誤。
11. **手動測試：** 使用 curl 測試每個端點：

```bash
# 建立
curl -X POST http://localhost:3000/api/tasks \
  -H "Content-Type: application/json" \
  -d '{"title": "測試任務"}'

# 列表（含分頁）
curl "http://localhost:3000/api/tasks?page=1&limit=10"

# 列表（含篩選）
curl "http://localhost:3000/api/tasks?status=pending&search=測試"

# 取得單筆
curl http://localhost:3000/api/tasks/1

# 更新
curl -X PATCH http://localhost:3000/api/tasks/1 \
  -H "Content-Type: application/json" \
  -d '{"status": "done"}'

# 刪除
curl -X DELETE http://localhost:3000/api/tasks/1

# 驗證 404
curl http://localhost:3000/api/tasks/999

# 驗證 400（無效 ID）
curl http://localhost:3000/api/tasks/abc

# 驗證 400（空白 body）
curl -X POST http://localhost:3000/api/tasks \
  -H "Content-Type: application/json" \
  -d '{}'
```

---

## 疑難排解表

| 錯誤訊息 | 原因 | 修復方式 |
|----------|------|----------|
| `Cannot find module '../../generated/prisma/client'` | Prisma Client 尚未產生 | 執行 `npx prisma db push` |
| `PrismaClientInitializationError` | 資料庫檔案不存在或路徑錯誤 | 檢查 schema.prisma 中的 `url`；執行 `npx prisma db push` |
| `TypeError: db.task.findMany is not a function` | Prisma Client 匯入方式錯誤或非單例 | 確認 `server/utils/db.ts` 正確匯出 PrismaClient 實例 |
| `500 Internal Server Error` 在 update 操作 | 未處理 P2025（記錄不存在） | 加入 try-catch 處理 `Prisma.PrismaClientKnownRequestError` |
| Date 型別的 Hydration Mismatch | DateTime 未序列化為字串 | 在所有 DateTime 欄位加上 `.toISOString()` |
| `Cannot resolve '~~/types/task'` | Nuxt 路徑別名尚未產生 | 先執行 `npx nuxt prepare` |
| `SQLITE_BUSY` | SQLite 同時有多個寫入操作 | 這是開發環境的已知限制，可安全重試。正式環境請使用 PostgreSQL/MySQL |
| `P2024: Timed out fetching connection` | 連線池耗盡 | 確認使用單例模式；減少並行查詢；或增加 `connection_limit` |
| `readBody` 回傳 `undefined` | 請求未帶 `Content-Type: application/json` Header | 在 API 文件中註明必要的 Header |
| `getQuery` 型別為 `unknown` | 需要自行定義型別或使用 Zod 解析 | 使用 Zod Schema 解析 query 並推導型別 |

---

## 完成檢查清單

- [ ] `npx prisma db push` 執行成功
- [ ] `server/utils/db.ts` 匯出 Prisma Client 單例（含開發環境日誌設定）
- [ ] `server/utils/logger.ts` 提供結構化日誌工具
- [ ] `server/utils/prisma-error.ts` 提供共用的 Prisma 錯誤處理
- [ ] `server/utils/serialize.ts` 提供 DateTime 序列化輔助函式（如有需要）
- [ ] 伺服器中介層已設定（請求日誌等）
- [ ] 架構文件中定義的所有 API 端點已實作完成
- [ ] 每個 POST/PATCH 處理器都使用 Zod `safeParse` 驗證輸入
- [ ] POST 處理器回傳 HTTP 201 狀態碼
- [ ] 沒有 TOCTOU 模式（沒有在 update/delete 前先做 findUnique）
- [ ] 所有 DateTime 欄位已序列化為 `.toISOString()`
- [ ] 所有 Prisma 錯誤已妥善處理（至少處理 P2025 和 P2002）
- [ ] 所有錯誤回應使用 `createError`（而非 `throw new Error`）
- [ ] 所有回應遵守統一格式（單筆直接回傳物件；列表使用 `{ data: [...], meta: {...} }`）
- [ ] 所有寫入操作都有日誌記錄
- [ ] 批次操作設有合理的筆數上限
- [ ] `npx nuxi typecheck` 通過，無錯誤
- [ ] 所有端點已用 curl 測試並回傳預期結果
- [ ] 已向 orchestrator 回報完成的檔案清單
