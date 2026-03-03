# Phase 6：測試

## ⚡ 核心指令（必讀）

> 以下為本 Phase 最關鍵的規則，即使略讀也請務必記住這些要點：

1. **最低測試數量不可協商**：每個 API endpoint >= 3 個測試、每個 composable mutation >= 2 個、每個 Zod schema >= 3 個
2. **必須包含 error path 測試**，禁止只測 happy path（驗證失敗 400、找不到 404、邊界值皆須覆蓋）
3. **單元測試必須 Mock Prisma client**（`vi.mock`），禁止在單元測試中連接真實資料庫。整合測試使用獨立的 `test.db`，E2E 測試使用 `e2e-test.db`（詳見「測試隔離策略」區段）。每個 `describe` 必須有 `beforeEach(() => vi.clearAllMocks())`
4. **禁止 `.skip` 或 `.todo`**，跳過的測試等於沒有測試
5. **使用 `tests/fixtures/` 集中管理測試資料**，禁止在測試中硬編碼重複假資料
6. **覆蓋率門檻**：lines >= 80%、branches >= 70%、functions >= 80%、statements >= 80%，**未達標視為 FAIL，不得進入 Phase 7**（詳見下方「覆蓋率失敗處理」）
7. **元件測試須在檔案頂部加 `// @vitest-environment happy-dom`**，否則會出現 `document is not defined`

---

## 測試隔離策略（必讀）

### 三層隔離模型

| 測試類型 | 資料庫策略 | 隔離方式 | 清理時機 |
|---------|-----------|---------|---------|
| **單元測試** | Mock Prisma（`vi.mock`） | 完全隔離，無真實 DB | `beforeEach: vi.clearAllMocks()` |
| **整合測試** | 使用 `test.db`（獨立檔案） | 每個 describe 清空資料 | `beforeEach: DELETE FROM 所有表` |
| **E2E 測試** | 使用 `e2e-test.db`（另一個獨立檔案） | globalSetup 初始化 + seed | `globalTeardown` 刪除測試 DB |

### 單元測試隔離（必要模式）

```typescript
// 每個測試檔案的標準開頭
import { describe, it, expect, vi, beforeEach } from 'vitest'

// Mock 必須在 import 被測試模組之前
vi.mock('~~/server/utils/db', () => ({
  default: {
    todo: {
      findMany: vi.fn(),
      create: vi.fn(),
      update: vi.fn(),
      delete: vi.fn(),
    },
    $transaction: vi.fn(),
  },
}))

beforeEach(() => {
  vi.clearAllMocks()  // 每個測試前清除所有 mock 狀態
})
```

### 整合測試隔離

```typescript
import { beforeEach, afterAll } from 'vitest'
import db from '~~/server/utils/db'

beforeEach(async () => {
  // 清空所有測試資料（按依賴順序）
  await db.$executeRaw`DELETE FROM Comment`
  await db.$executeRaw`DELETE FROM Todo`
  // SQLite 重設自增 ID
  await db.$executeRaw`DELETE FROM sqlite_sequence`
})

afterAll(async () => {
  await db.$disconnect()
})
```

### 環境變數隔離

測試環境使用 `.env.test`：
```env
DATABASE_URL="file:./test.db"
NODE_ENV="test"
```

**禁止事項**：
- 禁止測試之間共享資料（每個 test 必須能獨立執行）
- 禁止依賴測試執行順序（`--shuffle` 必須能通過）
- 禁止在測試中修改全域狀態（`globalThis`, `process.env`）

---

## 目錄

- [執行者 / 輸入](#執行者)
- [最低測試覆蓋要求](#最低測試覆蓋要求不可協商)
- [測試結構](#測試結構)
- [Vitest 設定模板](#vitest-設定模板)
- [測試資料工廠模式](#測試資料工廠模式test-data-factory)
- [測試 Fixture 模式（靜態資料）](#測試-fixture-模式靜態資料)
- [API Handler 測試模板](#api-handler-測試模板)
- [Zod Schema 測試模板](#zod-schema-測試模板)
- [Composable 測試模板](#composable-測試模板)
- [元件測試模板](#元件測試模板)
- [整合測試模板](#整合測試模板)
- [非同步測試邊界情況指引](#非同步測試邊界情況指引)
- [快照測試指引](#快照測試指引)
- [E2E 端對端測試策略](#e2e-端對端測試策略)
- [自我檢查](#自我檢查測試完成後執行)
- [反模式（禁止事項）](#反模式禁止事項)
- [疑難排解常見問題](#疑難排解常見問題)
- [完成條件](#完成條件)

---

## 執行者
tester agent

## 輸入
- 已完成的前後端程式碼
- `docs/design/feature-spec.md`（驗收標準）
- `types/` 目錄下的 Zod schema 和型別定義
- `AGENTS.md` 測試規範

---

## 最低測試覆蓋要求（不可協商）

| 目標 | 最低測試數量 | 說明 |
|------|-------------|------|
| 每個 API endpoint | >= 3 個 | happy path + 驗證錯誤 + 找不到資源 |
| 每個 composable mutation | >= 2 個 | 成功 + 失敗 |
| 每個複雜元件 | >= 1 個 | 渲染測試（含 props/emits 驗證） |
| 每個 Zod schema | >= 3 個 | 有效輸入 + 無效輸入 + 邊界值 |

> **未達到最低測試數量 = Phase 不通過，不得進入 Phase 7。**

### 計算範例
假設功能有 3 個 API endpoints、2 個 composable mutations、1 個複雜元件、2 個 Zod schemas：
- API 測試：3 x 3 = 9
- Composable 測試：2 x 2 = 4
- 元件測試：1 x 1 = 1
- Schema 測試：2 x 3 = 6
- **最低測試總數：20**

---

## 覆蓋率失敗處理（統一規則）

> **此規則適用於 Phase 6、Phase 7、Phase 8，確保一致性。**

### 覆蓋率門檻（不可協商）

| 指標 | 門檻 | 未達標後果 |
|------|------|-----------|
| Lines | >= 80% | Phase 6 FAIL，禁止進入 Phase 7 |
| Branches | >= 70% | Phase 6 FAIL，禁止進入 Phase 7 |
| Functions | >= 80% | Phase 6 FAIL，禁止進入 Phase 7 |
| Statements | >= 80% | Phase 6 FAIL，禁止進入 Phase 7 |

### 失敗處理流程

```
覆蓋率未達標
    ↓
tester 分析未覆蓋的程式碼
    ↓
是可測試的程式碼？
    ├── 是 → 補充測試，重新執行 vitest
    │        → 達標後繼續 Phase 6 完成流程
    └── 否 → 記錄於 issues.md（說明原因）
             → 調整門檻（需 orchestrator 核准）
             → 重新執行驗證
```

### 門檻調整規則

**僅在以下情況可調整門檻**（需記錄於 `docs/context/decisions.md`）：
1. 自動產生的程式碼（如 Prisma Client）無法測試
2. 第三方套件的 wrapper 函式無需測試
3. 錯誤處理的 catch 區塊難以觸發

**調整範圍**：
- 單一指標最多降低 5%（例如 functions 80% → 75%）
- 必須在 `vitest.config.ts` 中加上註解說明原因

```typescript
// vitest.config.ts
thresholds: {
  functions: 75, // 調整為 75%：Prisma 自動產生的函式無法覆蓋
}
```

---

## 測試結構

```
tests/
├── fixtures/              <-- 共用測試資料
│   ├── todo.ts            <-- Todo 相關 fixtures
│   ├── user.ts            <-- User 相關 fixtures
│   └── factories/         <-- 測試資料工廠
│       ├── index.ts       <-- 工廠匯出
│       └── todo.factory.ts
├── unit/
│   ├── api/               <-- API handler 測試
│   │   └── todos.test.ts
│   ├── composables/       <-- Composable 測試
│   │   └── useTodos.test.ts
│   ├── components/        <-- 元件測試
│   │   └── TodoItem.test.ts
│   └── schemas/           <-- Zod schema 測試
│       └── todo.test.ts
├── integration/           <-- 整合測試
│   └── api-flow.test.ts
├── e2e/                   <-- E2E 端對端測試
│   ├── todo-crud.spec.ts
│   └── auth-flow.spec.ts
└── __snapshots__/         <-- 快照測試自動產生目錄
```

---

## Vitest 設定模板

確認專案已有 `vitest.config.ts`，如不存在則建立：

```typescript
import { defineConfig } from 'vitest/config'
import { resolve } from 'path'

export default defineConfig({
  test: {
    environment: 'node',         // API/composable 測試使用 node
    include: ['tests/**/*.test.ts'],
    globals: true,               // 允許 describe/it/expect 不用 import
    testTimeout: 10000,          // 單一測試超時 10 秒
    hookTimeout: 10000,          // setup/teardown 超時 10 秒
    coverage: {
      provider: 'v8',
      enabled: true,             // 預設開啟，每次執行測試皆產生覆蓋率報告
      include: [
        'server/**/*.ts',
        'app/composables/**/*.ts',
        'app/components/**/*.vue',
      ],
      exclude: [
        'node_modules',
        '.nuxt',
        'tests',
        '**/*.d.ts',
        '**/types/**',
      ],
      thresholds: {
        // 最低覆蓋率門檻 — 低於此值 CI 會失敗
        branches: 70,
        functions: 80,
        lines: 80,
        statements: 80,
      },
      reporter: ['text', 'text-summary', 'html'],
      reportsDirectory: './coverage',
    },
  },
  resolve: {
    alias: {
      '~': resolve(__dirname, 'app'),
      '~~': resolve(__dirname, '.'),
      // 注意：指向 .mjs 而非 .d.ts，確保執行時能正確解析自動匯入
      // 建議使用 @nuxt/test-utils 的 setup 來正確解析自動匯入，而非手動設定 alias
      '#imports': resolve(__dirname, '.nuxt/imports.mjs'),
    },
  },
})
```

> **注意**：元件測試需要額外設定 `environment: 'happy-dom'`，可在測試檔案頂部加 `// @vitest-environment happy-dom`。

### 覆蓋率設定說明

| 設定項 | 值 | 說明 |
|--------|-----|------|
| `provider` | `'v8'` | 使用 V8 內建覆蓋率引擎，速度快 |
| `thresholds.lines` | `80` | 程式碼行覆蓋率最低 80% |
| `thresholds.branches` | `70` | 分支覆蓋率最低 70%（允許部分 edge case 暫緩） |
| `thresholds.functions` | `80` | 函式覆蓋率最低 80% |
| `thresholds.statements` | `80` | 語句覆蓋率最低 80% |
| `reporter` | `['text', 'html']` | 終端輸出 + HTML 報告（方便 CI 與本地檢視） |

### 執行覆蓋率報告
```bash
# 執行測試時會自動產生覆蓋率報告（coverage.enabled 已預設為 true）
npx vitest run

# 如果需要單獨產生覆蓋率報告，也可明確指定：
npx vitest run --coverage

# 檢視 HTML 報告（在瀏覽器開啟）
# 報告路徑：./coverage/index.html
```

---

## 測試資料工廠模式（Test Data Factory）

### 為什麼需要工廠模式
- **減少重複**：避免每個測試檔案都硬編碼相同的測試資料
- **增加彈性**：只覆寫需要變動的欄位，其餘用預設值
- **確保一致**：所有測試共用同一套資料產生邏輯
- **易於維護**：Schema 變更時只需修改一處

### `tests/fixtures/factories/todo.factory.ts`
```typescript
import type { Todo, CreateTodoInput, UpdateTodoInput } from '~~/types/todo'

let autoIncrementId = 1

/**
 * 建立 Todo 測試資料
 * @param overrides - 覆寫預設值的欄位
 */
export function createTodoFixture(overrides: Partial<Todo> = {}): Todo {
  const id = overrides.id ?? autoIncrementId++
  return {
    id,
    title: `測試待辦事項 ${id}`,
    completed: false,
    createdAt: new Date('2025-01-01T00:00:00Z'),
    updatedAt: new Date('2025-01-01T00:00:00Z'),
    ...overrides,
  }
}

/**
 * 建立多筆 Todo 測試資料
 * @param count - 筆數
 * @param overrides - 每筆共用的覆寫欄位
 */
export function createTodoListFixture(
  count: number,
  overrides: Partial<Todo> = {},
): Todo[] {
  return Array.from({ length: count }, (_, i) =>
    createTodoFixture({ ...overrides, id: i + 1 }),
  )
}

/** 建立有效的 CreateTodoInput */
export function createValidInput(overrides: Partial<CreateTodoInput> = {}): CreateTodoInput {
  return {
    title: '買牛奶',
    ...overrides,
  }
}

/** 建立無效的 CreateTodoInput（用於驗證測試） */
export function createInvalidInput() {
  return {
    title: '',  // 空標題應該被 Zod schema 拒絕
  }
}

/** 重設自增 ID（在 beforeEach 中使用） */
export function resetAutoIncrementId() {
  autoIncrementId = 1
}
```

### `tests/fixtures/factories/index.ts`
```typescript
export * from './todo.factory'
// 未來新增的 factory 在此匯出
// export * from './user.factory'
// export * from './post.factory'
```

### 在測試中使用工廠
```typescript
import { createTodoFixture, createTodoListFixture, resetAutoIncrementId } from '../../fixtures/factories'

describe('GET /api/todos', () => {
  beforeEach(() => {
    vi.clearAllMocks()
    resetAutoIncrementId()
  })

  it('應回傳所有 todos', async () => {
    const todos = createTodoListFixture(3)
    vi.mocked(db.todo.findMany).mockResolvedValue(todos)
    // ...
  })

  it('應回傳已完成的 todos', async () => {
    const completedTodos = createTodoListFixture(2, { completed: true })
    vi.mocked(db.todo.findMany).mockResolvedValue(completedTodos)
    // ...
  })
})
```

---

## 測試 Fixture 模式（靜態資料）

### `tests/fixtures/todo.ts`
```typescript
import type { Todo, CreateTodoInput } from '~~/types/todo'

/** 完整的 Todo 物件（模擬資料庫回傳） */
export const mockTodo: Todo = {
  id: 1,
  title: '買牛奶',
  completed: false,
  createdAt: '2025-01-01T00:00:00.000Z',
  updatedAt: '2025-01-01T00:00:00.000Z',
}

/** 有效的建立輸入 */
export const validCreateInput: CreateTodoInput = {
  title: '買牛奶',
}

/** 無效的建立輸入（空標題） */
export const invalidCreateInput = {
  title: '',
}

/** 多筆 Todo 列表 */
export const mockTodoList: Todo[] = [
  mockTodo,
  { ...mockTodo, id: 2, title: '寫測試', completed: true },
  { ...mockTodo, id: 3, title: '部署應用' },
]

/** 不存在的 ID */
export const nonExistentId = 99999
```

### 靜態 Fixture vs 工廠模式比較

| 面向 | 靜態 Fixture | 工廠模式 |
|------|-------------|---------|
| 適用場景 | 少量固定的測試資料 | 需要大量或動態的測試資料 |
| 維護成本 | 低（資料少時） | 低（資料多時） |
| 彈性 | 低（要新增就要新寫常數） | 高（用 overrides 動態產生） |
| 建議 | 小型專案或簡單測試 | 中大型專案或複雜測試場景 |

> **建議**：兩者並用。簡單的固定資料用靜態 Fixture，需要動態產生的用工廠模式。

---

## API Handler 測試模板

### `tests/unit/api/todos.test.ts`
```typescript
import { describe, it, expect, vi, beforeEach } from 'vitest'

// Mock Prisma client
vi.mock('~~/server/utils/db', () => ({
  default: {
    todo: {
      findMany: vi.fn(),
      findUnique: vi.fn(),
      create: vi.fn(),
      update: vi.fn(),
      delete: vi.fn(),
    },
  },
}))

import db from '~~/server/utils/db'
import { mockTodo, mockTodoList, validCreateInput, nonExistentId } from '../../fixtures/todo'

// 引入 handler（根據實際路徑調整）
import indexHandler from '~~/server/api/todos/index.get'
import createHandler from '~~/server/api/todos/index.post'
import getByIdHandler from '~~/server/api/todos/[id].get'

// 建立型別安全的 mock H3 event
import { createEvent } from 'h3'
import type { H3Event } from 'h3'
import { IncomingMessage, ServerResponse } from 'http'
import { Socket } from 'net'

function createMockEvent(overrides: { context?: Record<string, unknown> } = {}): H3Event {
  const req = new IncomingMessage(new Socket())
  const res = new ServerResponse(req)
  const event = createEvent(req, res)
  if (overrides.context) {
    Object.assign(event.context, overrides.context)
  }
  return event
}

describe('GET /api/todos', () => {
  beforeEach(() => {
    vi.clearAllMocks()
  })

  it('應回傳所有 todos', async () => {
    vi.mocked(db.todo.findMany).mockResolvedValue(mockTodoList)
    const event = createMockEvent()
    const result = await indexHandler(event)
    expect(result).toHaveLength(3)
    expect(db.todo.findMany).toHaveBeenCalledOnce()
  })

  it('應回傳空陣列當無資料', async () => {
    vi.mocked(db.todo.findMany).mockResolvedValue([])
    const event = createMockEvent()
    const result = await indexHandler(event)
    expect(result).toEqual([])
  })

  it('應在資料庫錯誤時拋出例外', async () => {
    vi.mocked(db.todo.findMany).mockRejectedValue(new Error('DB connection failed'))
    const event = createMockEvent()
    await expect(indexHandler(event)).rejects.toThrow('DB connection failed')
  })
})

describe('POST /api/todos', () => {
  beforeEach(() => {
    vi.clearAllMocks()
  })

  it('應成功建立 todo（happy path）', async () => {
    vi.mocked(db.todo.create).mockResolvedValue(mockTodo)
    const event = createMockEvent()
    // Mock readBody
    vi.spyOn(await import('h3'), 'readBody').mockResolvedValue(validCreateInput)
    const result = await createHandler(event)
    expect(result).toEqual(mockTodo)
  })

  it('應在驗證失敗時回傳 400（validation error）', async () => {
    const event = createMockEvent()
    vi.spyOn(await import('h3'), 'readBody').mockResolvedValue({ title: '' })
    await expect(createHandler(event)).rejects.toMatchObject({
      statusCode: 400,
    })
  })

  it('應在缺少必要欄位時回傳 400', async () => {
    const event = createMockEvent()
    vi.spyOn(await import('h3'), 'readBody').mockResolvedValue({})
    await expect(createHandler(event)).rejects.toMatchObject({
      statusCode: 400,
    })
  })
})

describe('GET /api/todos/:id', () => {
  beforeEach(() => {
    vi.clearAllMocks()
  })

  it('應回傳指定 todo（happy path）', async () => {
    vi.mocked(db.todo.findUnique).mockResolvedValue(mockTodo)
    const event = createMockEvent({ context: { params: { id: '1' } } })
    const result = await getByIdHandler(event)
    expect(result).toEqual(mockTodo)
  })

  it('應在 todo 不存在時回傳 404（not found）', async () => {
    vi.mocked(db.todo.findUnique).mockResolvedValue(null)
    const event = createMockEvent({ context: { params: { id: String(nonExistentId) } } })
    await expect(getByIdHandler(event)).rejects.toMatchObject({
      statusCode: 404,
    })
  })

  it('應在無效 ID 格式時回傳 400', async () => {
    const event = createMockEvent({ context: { params: { id: 'abc' } } })
    await expect(getByIdHandler(event)).rejects.toMatchObject({
      statusCode: 400,
    })
  })

  it('應將 DateTime 欄位序列化為 ISO 字串', async () => {
    vi.mocked(db.todo.findUnique).mockResolvedValue(mockTodo)
    const event = createMockEvent({ context: { params: { id: '1' } } })
    const result = await getByIdHandler(event)
    // 驗證 DateTime 欄位已序列化為 ISO 字串
    expect(result.createdAt).toMatch(/^\d{4}-\d{2}-\d{2}T\d{2}:\d{2}:\d{2}/)
  })
})
```

---

## Zod Schema 測試模板

### `tests/unit/schemas/todo.test.ts`
```typescript
import { describe, it, expect } from 'vitest'
import { createTodoSchema, updateTodoSchema } from '~~/types/todo'

describe('createTodoSchema', () => {
  it('應接受有效輸入', () => {
    const result = createTodoSchema.safeParse({ title: '買牛奶' })
    expect(result.success).toBe(true)
  })

  it('應拒絕空標題', () => {
    const result = createTodoSchema.safeParse({ title: '' })
    expect(result.success).toBe(false)
    if (!result.success) {
      expect(result.error.issues[0].path).toContain('title')
    }
  })

  it('應拒絕缺少 title 欄位', () => {
    const result = createTodoSchema.safeParse({})
    expect(result.success).toBe(false)
  })

  it('應拒絕過長的標題（邊界值測試）', () => {
    const result = createTodoSchema.safeParse({ title: 'a'.repeat(256) })
    // 根據 schema 定義，可能 pass 或 fail
    // 如果 schema 有 .max(255)，這應該 fail
    expect(result.success).toBe(false)
  })

  it('應 trim 標題前後空白', () => {
    const result = createTodoSchema.safeParse({ title: '  買牛奶  ' })
    if (result.success) {
      expect(result.data.title).toBe('買牛奶')
    }
  })

  it('應忽略額外欄位', () => {
    const result = createTodoSchema.safeParse({
      title: '買牛奶',
      extraField: 'should be ignored',
    })
    expect(result.success).toBe(true)
    if (result.success) {
      expect(result.data).not.toHaveProperty('extraField')
    }
  })
})

describe('updateTodoSchema', () => {
  it('應接受部分更新（只有 title）', () => {
    const result = updateTodoSchema.safeParse({ title: '新標題' })
    expect(result.success).toBe(true)
  })

  it('應接受部分更新（只有 completed）', () => {
    const result = updateTodoSchema.safeParse({ completed: true })
    expect(result.success).toBe(true)
  })

  it('應拒絕無效的 completed 型別', () => {
    const result = updateTodoSchema.safeParse({ completed: 'yes' })
    expect(result.success).toBe(false)
  })
})
```

---

## Composable 測試模板

### `tests/unit/composables/useTodos.test.ts`
```typescript
import { describe, it, expect, vi, beforeEach } from 'vitest'
import { ref } from 'vue'

// Mock $fetch
const mockFetch = vi.fn()
vi.stubGlobal('$fetch', mockFetch)

// Mock useFetch
vi.mock('#imports', () => ({
  ref,
  useFetch: vi.fn(),
  useState: (key: string, init: () => unknown) => ref(init()),
}))

import { useTodos } from '~/composables/useTodos'
import { mockTodo, mockTodoList, validCreateInput } from '../../fixtures/todo'

describe('useTodos', () => {
  beforeEach(() => {
    vi.clearAllMocks()
  })

  describe('createTodo', () => {
    it('應成功建立 todo 並加入列表', async () => {
      mockFetch.mockResolvedValue(mockTodo)
      const { createTodo, todos, error } = useTodos()

      await createTodo(validCreateInput)

      expect(mockFetch).toHaveBeenCalledWith('/api/todos', {
        method: 'POST',
        body: validCreateInput,
      })
      expect(todos.value).toContainEqual(mockTodo)
      expect(error.value).toBeNull()
    })

    it('應在失敗時設定 error ref 並 re-throw', async () => {
      mockFetch.mockRejectedValue(new Error('Network error'))
      const { createTodo, error } = useTodos()

      await expect(createTodo(validCreateInput)).rejects.toThrow('Network error')
      expect(error.value).toBe('Network error')
    })
  })

  describe('deleteTodo', () => {
    it('應成功刪除 todo 並從列表移除', async () => {
      mockFetch.mockResolvedValue(undefined)
      const { deleteTodo, todos } = useTodos()
      todos.value = [...mockTodoList]

      await deleteTodo(1)

      expect(mockFetch).toHaveBeenCalledWith('/api/todos/1', { method: 'DELETE' })
      expect(todos.value.find(t => t.id === 1)).toBeUndefined()
    })

    it('應在刪除失敗時設定 error 並 re-throw', async () => {
      mockFetch.mockRejectedValue(new Error('Not found'))
      const { deleteTodo, error } = useTodos()

      await expect(deleteTodo(99999)).rejects.toThrow('Not found')
      expect(error.value).toBe('Not found')
    })
  })

  describe('updateTodo', () => {
    it('應成功更新 todo', async () => {
      const updated = { ...mockTodo, title: '新標題' }
      mockFetch.mockResolvedValue(updated)
      const { updateTodo, todos } = useTodos()
      todos.value = [mockTodo]

      await updateTodo(1, { title: '新標題' })

      expect(mockFetch).toHaveBeenCalledWith('/api/todos/1', {
        method: 'PATCH',
        body: { title: '新標題' },
      })
    })

    it('應在更新失敗時設定 error', async () => {
      mockFetch.mockRejectedValue(new Error('Validation failed'))
      const { updateTodo, error } = useTodos()

      await expect(updateTodo(1, { title: '' })).rejects.toThrow('Validation failed')
      expect(error.value).toBe('Validation failed')
    })
  })
})
```

---

## 元件測試模板

### `tests/unit/components/TodoItem.test.ts`
```typescript
// @vitest-environment happy-dom
import { describe, it, expect } from 'vitest'
import { mount } from '@vue/test-utils'
import TodoItem from '~/components/TodoItem.vue'
import { mockTodo } from '../../fixtures/todo'

describe('TodoItem', () => {
  it('應正確渲染 todo 標題', () => {
    const wrapper = mount(TodoItem, {
      props: {
        todo: mockTodo,
      },
    })
    expect(wrapper.text()).toContain(mockTodo.title)
  })

  it('應在已完成時顯示刪除線樣式', () => {
    const completedTodo = { ...mockTodo, completed: true }
    const wrapper = mount(TodoItem, {
      props: {
        todo: completedTodo,
      },
    })
    expect(wrapper.find('span').classes()).toContain('line-through')
  })

  it('應在點擊 checkbox 時 emit toggle 事件', async () => {
    const wrapper = mount(TodoItem, {
      props: {
        todo: mockTodo,
      },
    })
    await wrapper.find('input[type="checkbox"]').trigger('change')
    expect(wrapper.emitted('toggle')).toBeTruthy()
    expect(wrapper.emitted('toggle')![0]).toEqual([mockTodo.id])
  })

  it('應在 editable=true 時顯示刪除按鈕', () => {
    const wrapper = mount(TodoItem, {
      props: {
        todo: mockTodo,
        editable: true,
      },
    })
    expect(wrapper.find('button').exists()).toBe(true)
  })

  it('應在 editable=false 時隱藏刪除按鈕', () => {
    const wrapper = mount(TodoItem, {
      props: {
        todo: mockTodo,
        editable: false,
      },
    })
    expect(wrapper.find('button').exists()).toBe(false)
  })
})
```

---

## 整合測試模板

### 整合測試的定義與範疇

整合測試（Integration Test）驗證**多個模組協作**的行為是否正確，與單元測試的差異如下：

| 面向 | 單元測試 | 整合測試 |
|------|---------|---------|
| 範圍 | 單一函式/模組，外部依賴全部 mock | 多個模組協作，僅 mock 外部服務（如 DB） |
| 目標 | 驗證單一邏輯正確性 | 驗證模組間的資料流與互動是否正確 |
| 速度 | 極快（< 50ms） | 較慢（可能需真實 HTTP 請求或 DB 操作） |
| 範例 | 測試一個 API handler 的輸入驗證 | 測試「建立 Todo → 查詢 Todo → 更新 Todo」完整流程 |

### 最低數量要求

> **每個核心業務流程至少 1 個整合測試。**
>
> 例如：若專案有「Todo CRUD」和「使用者認證」兩個核心流程，則至少需要 2 個整合測試。

### 使用 Nuxt Test Utils 的整合測試範例

```typescript
// tests/integration/api-flow.test.ts
import { describe, it, expect, beforeAll, afterAll } from 'vitest'
import { setup, $fetch, type TestContext } from '@nuxt/test-utils'

describe('Todo API 整合測試', async () => {
  // 啟動完整的 Nuxt 測試伺服器
  await setup({
    server: true,
    build: false,         // 開發模式，不需 build
    setupTimeout: 60000,  // 伺服器啟動超時
  })

  let createdTodoId: number

  it('POST /api/todos — 應成功建立 todo 並回傳完整物件', async () => {
    const response = await $fetch('/api/todos', {
      method: 'POST',
      body: { title: '整合測試待辦事項' },
    })

    expect(response).toMatchObject({
      id: expect.any(Number),
      title: '整合測試待辦事項',
      completed: false,
    })
    createdTodoId = response.id
  })

  it('GET /api/todos/:id — 應回傳剛建立的 todo', async () => {
    const response = await $fetch(`/api/todos/${createdTodoId}`)

    expect(response).toMatchObject({
      id: createdTodoId,
      title: '整合測試待辦事項',
      completed: false,
    })
  })

  it('PATCH /api/todos/:id — 應成功更新 todo', async () => {
    const response = await $fetch(`/api/todos/${createdTodoId}`, {
      method: 'PATCH',
      body: { completed: true },
    })

    expect(response).toMatchObject({
      id: createdTodoId,
      completed: true,
    })
  })

  it('GET /api/todos — 更新後的列表應包含已完成的 todo', async () => {
    const response = await $fetch('/api/todos')

    // 注意：測試檔案開頭需加入 import type { Todo } from '~~/types/todo'
    const updatedTodo = response.find((t: Todo) => t.id === createdTodoId)
    expect(updatedTodo).toBeDefined()
    expect(updatedTodo.completed).toBe(true)
  })

  it('DELETE /api/todos/:id — 應成功刪除 todo', async () => {
    await $fetch(`/api/todos/${createdTodoId}`, {
      method: 'DELETE',
    })

    // 確認刪除後查詢回傳 404
    await expect(
      $fetch(`/api/todos/${createdTodoId}`)
    ).rejects.toMatchObject({
      statusCode: 404,
    })
  })
})
```

### 使用 supertest 的整合測試範例（替代方案）

若不使用 Nuxt Test Utils，可改用 supertest 直接對執行中的伺服器發送請求：

```typescript
// tests/integration/api-flow-supertest.test.ts
import { describe, it, expect, beforeAll, afterAll } from 'vitest'
import supertest from 'supertest'

const API_BASE = 'http://localhost:3000'

describe('Todo API 整合測試（supertest）', () => {
  let createdTodoId: number
  const request = supertest(API_BASE)

  it('完整 CRUD 流程', async () => {
    // Create
    const createRes = await request
      .post('/api/todos')
      .send({ title: 'supertest 整合測試' })
      .expect(201)

    createdTodoId = createRes.body.id
    expect(createRes.body.title).toBe('supertest 整合測試')

    // Read
    const getRes = await request
      .get(`/api/todos/${createdTodoId}`)
      .expect(200)

    expect(getRes.body.id).toBe(createdTodoId)

    // Update
    const updateRes = await request
      .patch(`/api/todos/${createdTodoId}`)
      .send({ completed: true })
      .expect(200)

    expect(updateRes.body.completed).toBe(true)

    // Delete
    await request
      .delete(`/api/todos/${createdTodoId}`)
      .expect(200)

    // Verify deleted
    await request
      .get(`/api/todos/${createdTodoId}`)
      .expect(404)
  })
})
```

### 測試資料庫 Setup/Teardown 策略

整合測試會操作真實（或測試用）資料庫，因此需要明確的資料管理策略：

#### 策略 1：獨立測試資料庫（推薦）

```typescript
// tests/integration/setup.ts
import { execSync } from 'child_process'
import { PrismaClient } from '../../generated/prisma/client'

const TEST_DATABASE_URL = 'file:./test.db'

export async function setupTestDatabase() {
  // 設定測試環境的 DATABASE_URL
  process.env.DATABASE_URL = TEST_DATABASE_URL

  // 同步 schema 到測試資料庫
  execSync('npx prisma db push --skip-generate', {
    env: { ...process.env, DATABASE_URL: TEST_DATABASE_URL },
  })

  return new PrismaClient({
    datasourceUrl: TEST_DATABASE_URL,
  })
}

export async function teardownTestDatabase(prisma: PrismaClient) {
  // 方法 A：逐表清空（保留 schema）
  const tableNames = await prisma.$queryRaw<
    { name: string }[]
  >`SELECT name FROM sqlite_master WHERE type='table' AND name NOT LIKE '_prisma_%' AND name != 'sqlite_sequence'`

  for (const { name } of tableNames) {
    await prisma.$executeRawUnsafe(`DELETE FROM "${name}"`)
  }

  await prisma.$disconnect()
}
```

#### 策略 2：每個測試前重設（簡單但較慢）

```typescript
// 在 beforeEach 中重設
import { PrismaClient } from '../../generated/prisma/client'

const prisma = new PrismaClient()

beforeEach(async () => {
  // 按照外鍵依賴順序刪除
  await prisma.todo.deleteMany()
  // 若有其他表，依序刪除...
})

afterAll(async () => {
  await prisma.$disconnect()
})
```

#### 策略 3：事務回滾（最快，推薦用於大量測試）

```typescript
// 利用 Prisma 的 $transaction 包裹每個測試
import { PrismaClient } from '../../generated/prisma/client'

const prisma = new PrismaClient()

// 注意：此方法需要資料庫支援 SAVEPOINT（SQLite 支援）
beforeEach(async () => {
  await prisma.$executeRaw`SAVEPOINT test_savepoint`
})

afterEach(async () => {
  await prisma.$executeRaw`ROLLBACK TO test_savepoint`
})

afterAll(async () => {
  await prisma.$disconnect()
})
```

#### 策略比較

| 策略 | 速度 | 隔離性 | 適用場景 |
|------|------|--------|---------|
| 獨立測試資料庫 | 中等 | 高（與開發 DB 完全隔離） | CI/CD 環境 |
| 每測試前 deleteMany | 慢 | 中（測試間共用 DB） | 小型專案、少量整合測試 |
| 事務回滾 | 快 | 高（每個測試獨立事務） | 大量整合測試、本地開發 |

### 整合測試檢查清單

- [ ] 每個核心業務流程至少 1 個整合測試
- [ ] 測試資料庫的 setup/teardown 策略已確定並實作
- [ ] 整合測試不依賴特定的測試執行順序（除同一 describe 內的順序流程）
- [ ] 整合測試在 CI 環境中可重複執行
- [ ] 測試資料庫路徑（如 `test.db`）已加入 `.gitignore`

---

## 非同步測試邊界情況指引

### 原則
- 非同步操作是最容易產生 bug 的地方：逾時、競態條件、取消請求
- 必須測試各種非同步失敗場景，而不只是 happy path

### 逾時處理測試
```typescript
describe('非同步逾時處理', () => {
  it('應在請求逾時時正確處理', async () => {
    // 模擬永遠不解決的 Promise（逾時場景）
    mockFetch.mockImplementation(
      () => new Promise((resolve) => {
        setTimeout(resolve, 60000)  // 模擬超長請求
      }),
    )

    const { fetchTodos, error, isLoading } = useTodos()

    // 使用 vi.useFakeTimers 加速測試
    vi.useFakeTimers()
    const fetchPromise = fetchTodos()
    expect(isLoading.value).toBe(true)

    // 快轉時間
    vi.advanceTimersByTime(30000)
    vi.useRealTimers()

    // 根據實作，可能是 AbortError 或自訂超時錯誤
  })
})
```

### 競態條件測試（Race Condition）
```typescript
describe('競態條件處理', () => {
  it('應在快速切換時只保留最新結果', async () => {
    let resolveFirst: (value: unknown) => void
    let resolveSecond: (value: unknown) => void

    // 第一次請求（慢）
    mockFetch.mockImplementationOnce(
      () => new Promise((resolve) => { resolveFirst = resolve }),
    )
    // 第二次請求（快）
    mockFetch.mockImplementationOnce(
      () => new Promise((resolve) => { resolveSecond = resolve }),
    )

    const { fetchTodos, todos } = useTodos()

    // 發送第一個請求
    const first = fetchTodos()
    // 立即發送第二個請求（模擬使用者快速操作）
    const second = fetchTodos()

    // 第二個先完成
    resolveSecond!([{ id: 2, title: '新資料' }])
    await second

    // 第一個後完成（過時的資料）
    resolveFirst!([{ id: 1, title: '舊資料' }])
    await first.catch(() => {}) // 可能被取消

    // 結果應該是最新的資料，而非舊的
    // 具體斷言取決於 composable 的實作方式
  })
})
```

### 網路錯誤分類測試
```typescript
describe('網路錯誤分類', () => {
  it('應正確處理網路斷線', async () => {
    mockFetch.mockRejectedValue(new TypeError('Failed to fetch'))
    const { createTodo, error } = useTodos()

    await expect(createTodo(validCreateInput)).rejects.toThrow()
    expect(error.value).toBeTruthy()
  })

  it('應正確處理 HTTP 500 伺服器錯誤', async () => {
    const serverError = Object.assign(new Error('Internal Server Error'), {
      statusCode: 500,
      data: { message: 'Database unavailable' },
    })
    mockFetch.mockRejectedValue(serverError)
    const { createTodo, error } = useTodos()

    await expect(createTodo(validCreateInput)).rejects.toThrow()
    expect(error.value).toBeTruthy()
  })

  it('應正確處理 HTTP 422 驗證錯誤', async () => {
    const validationError = Object.assign(new Error('Unprocessable Entity'), {
      statusCode: 422,
      data: { errors: { title: ['不可為空'] } },
    })
    mockFetch.mockRejectedValue(validationError)
    const { createTodo, error } = useTodos()

    await expect(createTodo(validCreateInput)).rejects.toThrow()
    expect(error.value).toBeTruthy()
  })
})
```

### 重試機制測試
```typescript
describe('重試機制', () => {
  it('應在第一次失敗後成功重試', async () => {
    mockFetch
      .mockRejectedValueOnce(new Error('Temporary failure'))
      .mockResolvedValueOnce(mockTodoList)

    const { fetchTodos, todos, error } = useTodos()

    // 第一次失敗
    await expect(fetchTodos()).rejects.toThrow('Temporary failure')
    expect(error.value).toBeTruthy()

    // 重試成功
    await fetchTodos()
    expect(todos.value).toHaveLength(mockTodoList.length)
    expect(error.value).toBeNull()
  })
})
```

---

## 快照測試指引

### 何時使用快照測試
- **適合**：靜態 UI 元件（排版、樣式結構不常變動）
- **不適合**：含動態資料或頻繁變動的元件（會導致快照頻繁更新，失去保護意義）

### 快照測試範例
```typescript
// @vitest-environment happy-dom
import { describe, it, expect } from 'vitest'
import { mount } from '@vue/test-utils'
import TodoItem from '~/components/TodoItem.vue'
import { mockTodo } from '../../fixtures/todo'

describe('TodoItem 快照測試', () => {
  it('應符合未完成狀態的快照', () => {
    const wrapper = mount(TodoItem, {
      props: { todo: mockTodo },
    })
    expect(wrapper.html()).toMatchSnapshot()
  })

  it('應符合已完成狀態的快照', () => {
    const wrapper = mount(TodoItem, {
      props: { todo: { ...mockTodo, completed: true } },
    })
    expect(wrapper.html()).toMatchSnapshot()
  })

  it('應符合可編輯模式的快照', () => {
    const wrapper = mount(TodoItem, {
      props: { todo: mockTodo, editable: true },
    })
    expect(wrapper.html()).toMatchSnapshot()
  })
})
```

### 快照測試規則

| 規則 | 說明 |
|------|------|
| 不要快照含時間戳的內容 | 每次執行結果不同，會導致快照永遠失敗 |
| 不要快照整個頁面 | 太大、太脆弱，任何小改動都會失敗 |
| 審查每次快照更新 | `npx vitest -u` 更新前必須確認差異合理 |
| 快照檔案要進版控 | `__snapshots__/` 目錄必須加入 git |
| 限制每個元件 3-5 個快照 | 快照太多會降低可維護性 |

### 更新快照
```bash
# 更新所有過時的快照
npx vitest run -u

# 互動模式下按 u 更新
npx vitest --watch
```

---

## E2E 端對端測試策略

### 工具選擇
推薦使用 Playwright（Nuxt 官方推薦）或 Cypress。

### Playwright 設定（如選用）
```bash
# 安裝
npm install -D @playwright/test
npx playwright install
```

```typescript
// playwright.config.ts
import { defineConfig } from '@playwright/test'

export default defineConfig({
  testDir: './tests/e2e',
  testMatch: '**/*.spec.ts',
  timeout: 30000,
  use: {
    baseURL: 'http://localhost:3000',
    trace: 'on-first-retry',
    screenshot: 'only-on-failure',
  },
  webServer: {
    command: 'npm run dev',
    port: 3000,
    reuseExistingServer: true,
    timeout: 60000,
  },
  projects: [
    { name: 'chromium', use: { browserName: 'chromium' } },
    // 可選：多瀏覽器
    // { name: 'firefox', use: { browserName: 'firefox' } },
    // { name: 'webkit', use: { browserName: 'webkit' } },
  ],
})
```

### E2E 測試範例

#### `tests/e2e/todo-crud.spec.ts`
```typescript
import { test, expect } from '@playwright/test'

test.describe('待辦事項 CRUD 流程', () => {
  test.beforeEach(async ({ page }) => {
    // 導覽到待辦事項頁面
    await page.goto('/todos')
    // 等待頁面載入完成
    await page.waitForLoadState('networkidle')
  })

  test('應能建立新的待辦事項', async ({ page }) => {
    // 填入標題
    await page.getByLabel('標題').fill('新的待辦事項')
    // 點擊建立按鈕
    await page.getByRole('button', { name: '建立' }).click()
    // 確認新事項出現在列表中
    await expect(page.getByText('新的待辦事項')).toBeVisible()
  })

  test('應在標題為空時顯示驗證錯誤', async ({ page }) => {
    // 不填標題直接送出
    await page.getByRole('button', { name: '建立' }).click()
    // 確認錯誤訊息顯示
    await expect(page.getByRole('alert')).toBeVisible()
  })

  test('應能切換待辦事項完成狀態', async ({ page }) => {
    // 找到第一個 checkbox 並點擊
    const firstCheckbox = page.getByRole('checkbox').first()
    await firstCheckbox.click()
    // 確認狀態已更新（例如刪除線出現）
    await expect(page.locator('.line-through').first()).toBeVisible()
  })

  test('應能刪除待辦事項', async ({ page }) => {
    // 取得目前事項數量
    const initialCount = await page.getByRole('checkbox').count()
    // 點擊第一個刪除按鈕
    await page.getByRole('button', { name: /刪除/ }).first().click()
    // 確認數量減少
    await expect(page.getByRole('checkbox')).toHaveCount(initialCount - 1)
  })
})
```

#### `tests/e2e/accessibility.spec.ts`（無障礙 E2E 測試）
```typescript
import { test, expect } from '@playwright/test'
import AxeBuilder from '@axe-core/playwright'

test.describe('無障礙（a11y）檢查', () => {
  test('待辦事項頁面應通過 axe 無障礙掃描', async ({ page }) => {
    await page.goto('/todos')
    await page.waitForLoadState('networkidle')

    const accessibilityScanResults = await new AxeBuilder({ page })
      .withTags(['wcag2a', 'wcag2aa'])  // WCAG 2.1 Level AA
      .analyze()

    expect(accessibilityScanResults.violations).toEqual([])
  })

  test('所有互動元素應可透過鍵盤操作', async ({ page }) => {
    await page.goto('/todos')

    // 使用 Tab 鍵導覽
    await page.keyboard.press('Tab')
    // 確認焦點在可互動元素上
    const focusedElement = page.locator(':focus')
    await expect(focusedElement).toBeVisible()

    // 確認可以用 Enter 啟動按鈕
    await page.getByLabel('標題').focus()
    await page.getByLabel('標題').fill('鍵盤測試')
    await page.keyboard.press('Tab')
    await page.keyboard.press('Enter')
  })
})
```

### E2E 測試策略原則

| 原則 | 說明 |
|------|------|
| 測試使用者流程，不測內部實作 | 從使用者角度驗證功能，不依賴 CSS class 或 data 屬性 |
| 使用語意選擇器 | 優先 `getByRole`、`getByLabel`、`getByText` |
| 避免硬等待 | 使用 `waitForLoadState` 或 `expect().toBeVisible()` 取代 `page.waitForTimeout` |
| 每個測試獨立 | 不依賴其他測試的執行順序或結果 |
| E2E 測試不要太多 | 只覆蓋核心使用者流程（5-15 個），細節交給單元測試 |

---

## 自我檢查（測試完成後執行）

### 1. 執行全部測試
```bash
npx vitest run --reporter=verbose
```

### 2. 確認測試數量達到最低要求
```bash
# 計算 API 測試數量
grep -c "it(" tests/unit/api/**/*.test.ts 2>/dev/null | awk -F: '{sum+=$2} END {print "API tests:", sum}'

# 計算 Composable 測試數量
grep -c "it(" tests/unit/composables/**/*.test.ts 2>/dev/null | awk -F: '{sum+=$2} END {print "Composable tests:", sum}'

# 計算元件測試數量
grep -c "it(" tests/unit/components/**/*.test.ts 2>/dev/null | awk -F: '{sum+=$2} END {print "Component tests:", sum}'

# 計算 Schema 測試數量
grep -c "it(" tests/unit/schemas/**/*.test.ts 2>/dev/null | awk -F: '{sum+=$2} END {print "Schema tests:", sum}'
```

### 3. 驗證測試數量 vs 最低要求
```
計算公式：
  API endpoints 數量 x 3 = 最低 API 測試數
  Composable mutations 數量 x 2 = 最低 Composable 測試數
  複雜元件數量 x 1 = 最低元件測試數
  Zod schemas 數量 x 3 = 最低 Schema 測試數
```

### 4. 確認沒有 skip 的測試
```bash
grep -rn "\.skip\|xit\|xdescribe\|it\.todo" tests/
# 預期結果：空（無 skip 的測試）
```

### 5. 確認覆蓋率檢查通過（必須執行）
```bash
# coverage.enabled 已預設為 true，執行測試時會自動檢查覆蓋率門檻
npx vitest run
# 若覆蓋率低於 vitest.config.ts 中的 thresholds 設定，測試指令會失敗
# 門檻：lines >= 80%, branches >= 70%, functions >= 80%, statements >= 80%
# 覆蓋率檢查為 Phase 6 的必要通過條件，不可跳過
```

### 6. 確認快照是最新的
```bash
npx vitest run --reporter=verbose 2>&1 | grep -i "snapshot"
# 預期結果：無 obsolete snapshots
# 若有過時快照，執行 npx vitest run -u 更新
```

---

## 反模式（禁止事項）

| 反模式 | 為什麼危險 | 正確做法 |
|--------|-----------|---------|
| 只測試 Zod schema | 覆蓋不到 handler 邏輯和錯誤處理 | 每個 endpoint 至少 3 個測試 |
| 使用 `.skip` 跳過測試 | 跳過的測試 = 沒有測試 | 修正或移除無法通過的測試 |
| 只測試 happy path | 無法發現錯誤處理的 bug | 每組測試必須包含 error path |
| 測試中使用真實資料庫 | 測試慢、不穩定、互相干擾 | Mock prisma client |
| 沒有 beforeEach 清理 mock | Mock 狀態汙染導致測試不穩定 | 每個 describe 加 `beforeEach(() => vi.clearAllMocks())` |
| 在測試中硬編碼重複資料 | 維護困難，資料不一致 | 使用 `tests/fixtures/` 共用 fixture 或工廠模式 |
| Assert 只檢查 truthy | 不夠精確，可能漏掉 bug | 使用 `toEqual`、`toMatchObject` 精確比對 |
| 快照測試太多或太大 | 任何改動都導致大量快照失敗 | 只對穩定的靜態元件做快照，每元件限 3-5 個 |
| E2E 測試依賴測試順序 | 一個失敗導致全部失敗 | 每個 E2E 測試獨立，有自己的前置條件 |
| 忽略非同步邊界情況 | 生產環境遇到逾時/競態就崩潰 | 測試逾時、網路錯誤、競態條件 |
| 不設覆蓋率門檻 | 覆蓋率逐漸降低無人察覺 | 在 vitest.config.ts 設定 thresholds |
| 測試中直接 `await sleep()` | 測試慢且不穩定 | 使用 `vi.useFakeTimers()` 或等待特定條件 |

---

## 疑難排解常見問題

### `Cannot find module '~/...'`
- **原因**：`vitest.config.ts` 缺少 alias 設定
- **修正**：確認 `resolve.alias` 包含 `'~'` 指向正確路徑

### `ReferenceError: defineEventHandler is not defined`
- **原因**：H3 auto-import 在測試中不可用
- **修正**：在測試檔案或 handler 中明確 import：`import { defineEventHandler } from 'h3'`

### `TypeError: Cannot read properties of undefined (reading 'mock')`
- **原因**：`vi.mocked()` 的目標不是 mock 函數
- **修正**：確認 `vi.mock()` 在 import 之前宣告

### 元件測試出現 `document is not defined`
- **原因**：缺少 happy-dom 環境
- **修正**：在測試檔案頂部加 `// @vitest-environment happy-dom`

### Mock 的值在不同測試間殘留
- **原因**：缺少 `vi.clearAllMocks()`
- **修正**：在 `beforeEach` 中加入清理

### 快照測試每次執行都失敗
- **原因**：元件渲染包含動態值（時間戳、隨機 ID 等）
- **修正**：Mock 動態值或使用 `toMatchInlineSnapshot` 搭配自訂 serializer

### 非同步測試偶發性失敗（Flaky Test）
- **原因**：依賴真實計時器或外部狀態
- **修正**：使用 `vi.useFakeTimers()`，確保每個測試有獨立狀態

### E2E 測試在 CI 中失敗但本地通過
- **原因**：CI 環境啟動較慢，頁面載入時間不同
- **修正**：增加 `timeout`，使用 `waitForLoadState('networkidle')` 而非固定等待

### 覆蓋率報告顯示 0%
- **原因**：`coverage.include` 路徑不匹配實際檔案路徑
- **修正**：確認 `include` 的 glob 模式能匹配到目標檔案（注意 Nuxt 4 相容模式下的 `app/` 路徑）

---

## 完成條件

- [ ] `vitest.config.ts` 已正確設定（含覆蓋率門檻）
- [ ] 測試 fixture 已建立於 `tests/fixtures/`（含工廠模式或靜態資料）
- [ ] 每個 API endpoint >= 3 個測試（happy path + 驗證錯誤 + 找不到資源）
- [ ] 每個 composable mutation >= 2 個測試（成功 + 失敗）
- [ ] 每個複雜元件 >= 1 個渲染測試
- [ ] 每個 Zod schema >= 3 個測試（有效 + 無效 + 邊界值）
- [ ] 非同步邊界情況已測試（網路錯誤、逾時、重試）
- [ ] 穩定的靜態元件已加入快照測試
- [ ] 每個核心業務流程至少 1 個整合測試
- [ ] `npx vitest run` 全部通過（含覆蓋率檢查，coverage.enabled 已為 true）
- [ ] 無 `.skip` 或 `.todo` 的測試
- [ ] 覆蓋率門檻必須通過（lines >= 80%, branches >= 70%, functions >= 80%, statements >= 80%）— 此為必須執行項，不可跳過
- [ ] E2E 核心流程已覆蓋（若專案規模需要）
- [ ] 回報測試結果給 orchestrator：
  ```
  測試結果：
  - 總測試數：N
  - 通過：N / N
  - API 測試：N 個
  - Composable 測試：N 個
  - 元件測試：N 個
  - Schema 測試：N 個
  - 快照測試：N 個
  - E2E 測試：N 個
  - 最低要求：N → 實際：N → [PASS/FAIL]
  - 覆蓋率：lines N% / branches N% / functions N% → [PASS/FAIL]
  ```
