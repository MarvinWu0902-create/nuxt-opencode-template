# Phase 5：前端開發

## ⚡ 核心指令（必讀）

> 以下為本 Phase 最關鍵的規則，即使略讀也請務必記住這些要點：

1. **SSR 安全**：禁止在 `setup` 頂層存取 `window`/`document`/`localStorage`，必須包在 `onMounted` 或 `import.meta.client` 中
2. **資料抓取用 `useFetch`，寫入操作用 `$fetch` + try-catch**（詳見下方「useFetch vs $fetch 決策樹」），每個 composable mutation 必須有 `error` ref 和 `re-throw`
3. **前後端共用同一份 Zod schema 做驗證**，欄位失焦（blur）時即時驗證，不等到送出
4. **所有非同步操作必須有三態 UI**：載入中（spinner）、錯誤（重試按鈕）、空狀態（引導提示）
5. **路徑別名**：`~/` 指向 `app/`，`~~/` 指向專案根目錄（Nuxt 4 相容模式）
6. **無障礙（a11y）必備**：圖示按鈕有 `aria-label`、表單有 `<label>`、錯誤有 `role="alert"`、載入有 `role="status"`
7. **禁止模組級 `ref` 做跨請求狀態**，必須使用 `useState`（SSR 安全），Cookie 用 `useCookie`

---

## useFetch vs $fetch 決策樹

> **核心原則**：`useFetch` 用於頁面初始載入（SSR 友好），`$fetch` 用於使用者互動後的操作。

| 場景 | 使用 | 原因 | 範例 |
|------|------|------|------|
| 頁面初始載入資料 | `useFetch` | 支援 SSR、自動快取、自動 pending 狀態 | `useFetch('/api/products')` |
| Composable 初始化資料 | `useFetch` | 保持響應式，SSR 時預先載入 | composable 內的 `useFetch` |
| 按鈕點擊後呼叫 API | `$fetch` | 事件驅動、明確的執行時機 | `onClick: () => $fetch(...)` |
| 表單送出 | `$fetch` | 明確的 mutation 操作 | `onSubmit: () => $fetch(..., { method: 'POST' })` |
| 需要手動控制呼叫時機 | `$fetch` | `useFetch` 會立即執行 | 條件式載入 |

### 禁止的用法

```typescript
// ❌ 禁止：在事件處理函式中使用 useFetch
async function handleClick() {
  const { data } = await useFetch('/api/action')  // 錯誤！useFetch 設計給 setup 使用
}

// ✅ 正確：在事件處理函式中使用 $fetch
async function handleClick() {
  const result = await $fetch('/api/action')  // 正確
}
```

### Composable 中的混用模式

```typescript
export function useProducts() {
  // ✅ 初始資料用 useFetch（SSR 友好）
  const { data: products, refresh } = useFetch<Product[]>('/api/products')

  // ✅ Mutation 用 $fetch + try-catch
  async function createProduct(input: CreateProductInput) {
    try {
      await $fetch('/api/products', { method: 'POST', body: input })
      await refresh()  // 重新載入列表
    } catch (err) {
      // 處理錯誤
    }
  }

  return { products, createProduct }
}
```

---

## 執行者
frontend-dev agent

## 輸入
- `docs/design/architecture.md`（頁面和元件設計）
- `types/` 目錄下的型別定義
- 已完成的 API endpoints（`server/api/`）
- `AGENTS.md` 開發規範

---

## 前置作業環境檢查清單

在撰寫任何前端程式碼之前，**必須**逐項確認：

### 1. Tailwind CSS 已安裝
```bash
# 確認 package.json 包含 tailwindcss 和 @tailwindcss/vite
grep -q '"tailwindcss"' package.json && echo "PASS: tailwindcss installed" || echo "FAIL: tailwindcss missing"
grep -q '"@tailwindcss/vite"' package.json && echo "PASS: @tailwindcss/vite installed" || echo "FAIL: @tailwindcss/vite missing"
```

### 2. nuxt.config.ts 已設定 Vite Tailwind 插件
```bash
# 確認 nuxt.config.ts 中有 tailwindcss vite plugin
grep -q "tailwindcss()" nuxt.config.ts && echo "PASS: vite plugin configured" || echo "FAIL: vite plugin missing"
```

### 3. CSS 入口檔案存在
```bash
# 確認 app/assets/css/main.css 存在且包含 @import "tailwindcss"
cat app/assets/css/main.css | grep -q "tailwindcss" && echo "PASS" || echo "FAIL: missing tailwindcss import"
```

### 4. 型別定義已就緒
```bash
ls types/*.ts && echo "PASS: types exist" || echo "FAIL: no type files found"
```

### 5. API endpoints 已就緒
```bash
ls server/api/**/*.ts && echo "PASS: API endpoints exist" || echo "FAIL: no API endpoints found"
```

> **任一項 FAIL 則停止前端開發，回報 orchestrator 要求先完成前置 Phase。**

---

## 步驟

1. 讀取架構設計文件（`docs/design/architecture.md`）
2. 讀取所有 `types/` 中的型別定義
3. 建立 composables（資料抓取和業務邏輯）
4. 建立可復用元件（`app/components/`）
5. 建立頁面（`app/pages/`）
6. 連接 API（使用 `useFetch` / `useAsyncData`）
7. 實作表單驗證（前端 + Zod schema 對齊）
8. 實作載入狀態與錯誤狀態 UI
9. 實作無障礙設計（a11y）
10. 執行 `npx nuxi typecheck` 確認無型別錯誤

---

## Composable 錯誤處理模板

### 禁止：裸 $fetch 無錯誤處理
```typescript
// BAD — 沒有 try-catch，沒有 error ref，呼叫端無法得知錯誤
export function useTodos() {
  const todos = ref<Todo[]>([])

  async function fetchTodos() {
    todos.value = await $fetch('/api/todos')  // 錯誤會直接 throw 到呼叫端
  }

  async function createTodo(data: CreateTodoInput) {
    await $fetch('/api/todos', { method: 'POST', body: data })  // 沒有錯誤處理
  }

  return { todos, fetchTodos, createTodo }
}
```

### 正確：每個 mutation 都有 try-catch + error ref + re-throw
```typescript
export function useTodos() {
  const error = ref<string | null>(null)
  const isLoading = ref(false)

  /** 讀取資料 — useFetch 必須在 setup 頂層呼叫 */
  const { data: todos, error: fetchError, refresh } = useFetch<Todo[]>('/api/todos')

  /** 監聽 fetch 錯誤 */
  watch(fetchError, (err) => {
    if (err) {
      error.value = err.message
    }
  })

  /** 重新抓取資料 — 呼叫 refresh() 而非再次使用 useFetch */
  async function refreshTodos() {
    error.value = null
    isLoading.value = true
    try {
      await refresh()
      if (fetchError.value) {
        throw new Error(fetchError.value.message)
      }
    } catch (e: unknown) {
      error.value = e instanceof Error ? e.message : '載入待辦事項失敗'
      throw e  // re-throw 讓呼叫端可以選擇性處理
    } finally {
      isLoading.value = false
    }
  }

  /** 寫入資料 — 使用 $fetch + 完整錯誤處理 */
  async function createTodo(input: CreateTodoInput) {
    error.value = null
    try {
      const created = await $fetch('/api/todos', {
        method: 'POST',
        body: input,
      })
      await refresh()  // 重新抓取列表以保持同步
      return created
    } catch (e: unknown) {
      error.value = e instanceof Error ? e.message : '建立待辦事項失敗'
      throw e  // re-throw
    }
  }

  return { todos, error, isLoading, refreshTodos, createTodo }
}
```

### 規則總結
| 要素 | 必要性 | 說明 |
|------|--------|------|
| `error` ref | 必要 | 每個 composable 都要暴露 error 狀態 |
| `try-catch` | 必要 | 每個 mutation（create/update/delete）都要包覆 |
| `re-throw` | 必要 | catch 後重新拋出，讓呼叫端可處理 |
| `isLoading` ref | 建議 | 用於 UI loading 狀態 |
| `finally` | 建議 | 重設 loading 狀態 |

---

## 表單驗證模式

### 原則
- 前端驗證用於即時回饋 UX；後端驗證用於資料安全
- 前後端共用同一份 Zod schema，確保驗證規則一致
- 驗證失敗時必須顯示明確的欄位錯誤訊息

### 表單 Composable 模板
```typescript
import type { ZodSchema } from 'zod'

/**
 * 通用表單驗證 composable
 * @param schema - Zod 驗證 schema
 * @param initialValues - 初始表單值
 */
export function useFormValidation<T extends Record<string, unknown>>(
  schema: ZodSchema<T>,
  initialValues: T,
) {
  const formData = reactive({ ...initialValues }) as T
  const fieldErrors = ref<Record<string, string>>({})
  const isSubmitting = ref(false)

  /** 清除所有錯誤 */
  function clearErrors() {
    fieldErrors.value = {}
  }

  /** 驗證單一欄位（用於即時驗證） */
  function validateField(fieldName: keyof T) {
    const result = schema.safeParse(formData)
    if (!result.success) {
      const fieldIssue = result.error.issues.find(
        issue => issue.path[0] === fieldName,
      )
      if (fieldIssue) {
        fieldErrors.value[fieldName as string] = fieldIssue.message
      } else {
        delete fieldErrors.value[fieldName as string]
      }
    } else {
      delete fieldErrors.value[fieldName as string]
    }
  }

  /** 驗證整份表單 */
  function validate(): T | null {
    clearErrors()
    const result = schema.safeParse(formData)
    if (!result.success) {
      for (const issue of result.error.issues) {
        const field = issue.path[0] as string
        if (!fieldErrors.value[field]) {
          fieldErrors.value[field] = issue.message
        }
      }
      return null
    }
    return result.data
  }

  /** 提交表單（帶防重複提交） */
  async function handleSubmit(onSubmit: (data: T) => Promise<void>) {
    if (isSubmitting.value) return
    const validData = validate()
    if (!validData) return

    isSubmitting.value = true
    try {
      await onSubmit(validData)
    } finally {
      isSubmitting.value = false
    }
  }

  /** 重設表單到初始值 */
  function resetForm() {
    Object.assign(formData, initialValues)
    clearErrors()
  }

  return {
    formData,
    fieldErrors,
    isSubmitting,
    validateField,
    validate,
    handleSubmit,
    resetForm,
    clearErrors,
  }
}
```

### 表單元件使用範例
```vue
<script setup lang="ts">
import { createTodoSchema, type CreateTodoInput } from '~~/types/todo'

const { formData, fieldErrors, isSubmitting, validateField, handleSubmit, resetForm }
  = useFormValidation(createTodoSchema, { title: '' } as CreateTodoInput)

const { createTodo, error: apiError } = useTodos()

async function onSubmit(data: CreateTodoInput) {
  await createTodo(data)
  resetForm()
}
</script>

<template>
  <form @submit.prevent="handleSubmit(onSubmit)" novalidate>
    <div class="flex flex-col gap-1">
      <label for="title" class="text-sm font-medium">
        標題 <span class="text-red-500" aria-hidden="true">*</span>
      </label>
      <input
        id="title"
        v-model="formData.title"
        type="text"
        required
        :aria-invalid="!!fieldErrors.title"
        :aria-describedby="fieldErrors.title ? 'title-error' : undefined"
        class="rounded border px-3 py-2 focus:ring-2 focus:ring-blue-500 focus:outline-none"
        :class="{ 'border-red-500': fieldErrors.title }"
        @blur="validateField('title')"
      />
      <p
        v-if="fieldErrors.title"
        id="title-error"
        role="alert"
        class="text-sm text-red-500"
      >
        {{ fieldErrors.title }}
      </p>
    </div>

    <!-- API 層級錯誤 -->
    <p v-if="apiError" role="alert" class="mt-2 text-sm text-red-500">
      {{ apiError }}
    </p>

    <button
      type="submit"
      :disabled="isSubmitting"
      class="mt-4 rounded bg-blue-600 px-4 py-2 text-white hover:bg-blue-700
             disabled:cursor-not-allowed disabled:opacity-50"
    >
      <span v-if="isSubmitting" class="flex items-center gap-2">
        <svg class="size-4 animate-spin" viewBox="0 0 24 24" aria-hidden="true">
          <circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4" fill="none" />
          <path class="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8v4a4 4 0 00-4 4H4z" />
        </svg>
        提交中...
      </span>
      <span v-else>建立</span>
    </button>
  </form>
</template>
```

### 表單驗證規則速查表
| 情境 | 作法 | 理由 |
|------|------|------|
| 即時欄位驗證 | `@blur="validateField('fieldName')"` | 使用者離開欄位時立即給回饋 |
| 表單提交驗證 | `handleSubmit()` 內呼叫 `validate()` | 提交前做最後整體檢查 |
| 防止重複提交 | `isSubmitting` ref + button `:disabled` | 避免使用者連續點擊造成重複請求 |
| 後端錯誤顯示 | composable 的 `error` ref | API 回傳的錯誤訊息要顯示在表單上 |
| 表單重設 | `resetForm()` | 成功提交後清空表單回初始狀態 |

---

## 載入狀態與錯誤狀態 UI 模式

### 原則
- 每個非同步操作都必須有對應的載入狀態 UI
- 錯誤訊息必須對使用者有意義（不可直接顯示技術錯誤）
- 空狀態（無資料）必須有專屬提示畫面

### 載入狀態元件模板
```vue
<!-- app/components/AsyncState.vue -->
<script setup lang="ts">
interface Props {
  /** 是否載入中 */
  loading: boolean
  /** 錯誤訊息（null 表示無錯誤） */
  error: string | null
  /** 資料是否為空 */
  empty?: boolean
  /** 空狀態提示文字 */
  emptyText?: string
  /** 重試按鈕文字 */
  retryText?: string
}

const props = withDefaults(defineProps<Props>(), {
  empty: false,
  emptyText: '目前沒有資料',
  retryText: '重新載入',
})

const emit = defineEmits<{
  retry: []
}>()
</script>

<template>
  <!-- 載入中 -->
  <div v-if="loading" role="status" aria-live="polite" class="flex items-center justify-center py-12">
    <svg class="size-8 animate-spin text-blue-500" viewBox="0 0 24 24" aria-hidden="true">
      <circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4" fill="none" />
      <path class="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8v4a4 4 0 00-4 4H4z" />
    </svg>
    <span class="sr-only">載入中...</span>
  </div>

  <!-- 錯誤狀態 -->
  <div v-else-if="error" role="alert" class="rounded-lg border border-red-200 bg-red-50 p-6 text-center">
    <p class="text-red-600">{{ error }}</p>
    <button
      class="mt-3 rounded bg-red-600 px-4 py-2 text-white hover:bg-red-700"
      @click="emit('retry')"
    >
      {{ retryText }}
    </button>
  </div>

  <!-- 空狀態 -->
  <div v-else-if="empty" class="py-12 text-center text-gray-500">
    <p>{{ emptyText }}</p>
  </div>

  <!-- 正常內容 -->
  <slot v-else />
</template>
```

### 頁面中的使用方式
```vue
<script setup lang="ts">
const { todos, error, isLoading, fetchTodos } = useTodos()

onMounted(() => fetchTodos())
</script>

<template>
  <AsyncState
    :loading="isLoading"
    :error="error"
    :empty="todos.length === 0"
    empty-text="還沒有待辦事項，新增一個吧！"
    @retry="fetchTodos"
  >
    <ul class="space-y-2">
      <li v-for="todo in todos" :key="todo.id">
        <TodoItem :todo="todo" />
      </li>
    </ul>
  </AsyncState>
</template>
```

### 骨架屏（Skeleton）模式
```vue
<!-- app/components/SkeletonCard.vue -->
<template>
  <div class="animate-pulse rounded-lg border p-4" aria-hidden="true">
    <div class="mb-2 h-4 w-3/4 rounded bg-gray-200" />
    <div class="h-3 w-1/2 rounded bg-gray-200" />
  </div>
</template>
```
```vue
<!-- 在頁面中使用 -->
<template>
  <div v-if="isLoading" class="space-y-2">
    <SkeletonCard v-for="i in 5" :key="i" />
  </div>
  <div v-else>
    <!-- 真實內容 -->
  </div>
</template>
```

---

## 無障礙設計（a11y）規範

### 原則
- 所有功能必須可透過鍵盤操作
- 所有表單元素必須有對應 `<label>`
- 動態內容變更必須通知輔助技術（使用 `aria-live`）
- 顏色對比度必須符合 WCAG 2.1 AA 標準（至少 4.5:1）

### 必要的 ARIA 屬性速查表

| 情境 | 必須使用的屬性 | 範例 |
|------|---------------|------|
| 表單欄位錯誤 | `aria-invalid`, `aria-describedby` | `<input aria-invalid="true" aria-describedby="error-msg" />` |
| 載入中狀態 | `role="status"`, `aria-live="polite"` | `<div role="status" aria-live="polite">載入中...</div>` |
| 錯誤通知 | `role="alert"` | `<p role="alert">操作失敗</p>` |
| 裝飾性圖示 | `aria-hidden="true"` | `<svg aria-hidden="true">...</svg>` |
| 功能性圖示按鈕 | `aria-label` | `<button aria-label="刪除待辦事項"><TrashIcon /></button>` |
| 螢幕閱讀器專用文字 | `class="sr-only"` | `<span class="sr-only">載入中</span>` |
| 互動式元件展開/收合 | `aria-expanded` | `<button aria-expanded="false">選單</button>` |
| 對話框 | `role="dialog"`, `aria-modal`, `aria-labelledby` | 見下方 Modal 範例 |

### 可存取互動元件範例

#### 可存取的圖示按鈕
```vue
<!-- 正確：功能性圖示按鈕必須有 aria-label -->
<button
  aria-label="刪除待辦事項"
  class="rounded p-2 text-red-500 hover:bg-red-50"
  @click="handleDelete"
>
  <svg aria-hidden="true" class="size-5" viewBox="0 0 20 20" fill="currentColor">
    <!-- icon path -->
  </svg>
</button>

<!-- 錯誤：缺少 aria-label，螢幕閱讀器無法得知按鈕用途 -->
<button @click="handleDelete">
  <svg class="size-5"><!-- icon path --></svg>
</button>
```

#### 可存取的 Modal 對話框
```vue
<script setup lang="ts">
interface Props {
  open: boolean
  title: string
}

defineProps<Props>()
const emit = defineEmits<{ close: [] }>()

const titleId = useId()

/** 按 Escape 關閉 */
function handleKeydown(event: KeyboardEvent) {
  if (event.key === 'Escape') {
    emit('close')
  }
}
</script>

<template>
  <Teleport to="body">
    <div
      v-if="open"
      class="fixed inset-0 z-50 flex items-center justify-center bg-black/50"
      @keydown="handleKeydown"
    >
      <div
        role="dialog"
        aria-modal="true"
        :aria-labelledby="titleId"
        class="w-full max-w-md rounded-lg bg-white p-6 shadow-xl"
      >
        <h2 :id="titleId" class="text-lg font-bold">{{ title }}</h2>
        <slot />
        <button
          class="mt-4 rounded bg-gray-200 px-4 py-2 hover:bg-gray-300"
          @click="emit('close')"
        >
          關閉
        </button>
      </div>
    </div>
  </Teleport>
</template>
```

#### 可存取的 Toast 通知
```vue
<!-- 使用 aria-live 讓螢幕閱讀器即時播報 -->
<div aria-live="assertive" class="fixed right-4 top-4 z-50">
  <div
    v-for="toast in toasts"
    :key="toast.id"
    role="alert"
    class="mb-2 rounded-lg p-4 shadow-lg"
    :class="{
      'bg-green-100 text-green-800': toast.type === 'success',
      'bg-red-100 text-red-800': toast.type === 'error',
    }"
  >
    {{ toast.message }}
  </div>
</div>
```

### 鍵盤導覽檢查清單
- [ ] 所有可互動元素（按鈕、連結、輸入框）可透過 Tab 鍵到達
- [ ] 焦點順序與視覺排列一致
- [ ] 焦點樣式清晰可見（不可使用 `outline: none` 且無替代方案）
- [ ] Modal 開啟時焦點陷阱（focus trap）正確運作
- [ ] Escape 可關閉 Modal、下拉選單等浮動元素

---

## 效能最佳化

### 延遲載入（Lazy Loading）

#### 元件延遲載入
```vue
<script setup lang="ts">
// Nuxt 自動支援 — 在 components 目錄名稱加上 Lazy 前綴即可
// 例如：<LazyHeavyChart /> 會自動延遲載入 components/HeavyChart.vue
</script>

<template>
  <!-- 延遲載入：元件只在需要時載入 -->
  <LazyHeavyChart v-if="showChart" :data="chartData" />

  <!-- 搭配 ClientOnly：僅客戶端 + 延遲載入 -->
  <ClientOnly>
    <LazyRichTextEditor v-model="content" />
    <template #fallback>
      <SkeletonCard />
    </template>
  </ClientOnly>
</template>
```

#### 路由級程式碼分割
Nuxt 預設對 `pages/` 目錄自動做路由級程式碼分割，無需額外設定。確認以下事項：
- 每個頁面元件只 import 該頁面實際需要的相依套件
- 大型第三方套件（圖表、編輯器等）使用 `defineAsyncComponent` 或 Nuxt 的 `Lazy` 前綴

#### 圖片最佳化
```vue
<!-- 使用 NuxtImg（需安裝 @nuxt/image） -->
<NuxtImg
  src="/images/hero.jpg"
  alt="首頁主視覺"
  width="800"
  height="400"
  loading="lazy"
  format="webp"
  quality="80"
  sizes="sm:100vw md:80vw lg:800px"
/>

<!-- 若未安裝 @nuxt/image，至少使用原生 lazy loading -->
<img
  src="/images/hero.jpg"
  alt="首頁主視覺"
  width="800"
  height="400"
  loading="lazy"
  decoding="async"
/>
```

### 資料抓取效能

#### 避免瀑布式請求
```typescript
// 禁止 — 瀑布式請求（sequential）：第二個要等第一個完成
const { data: user } = await useFetch('/api/user')
const { data: posts } = await useFetch('/api/posts')

// 正確 — 平行請求（parallel）
const [userData, postsData] = await Promise.all([
  useFetch('/api/user'),
  useFetch('/api/posts'),
])
```

#### 使用 `key` 防止重複請求
```typescript
// useFetch 在 Nuxt 3.14+ 自動推斷 key，通常不需手動指定
// 但在動態路由中，確保 key 包含路由參數
const route = useRoute()
const { data } = await useFetch(`/api/todos/${route.params.id}`, {
  key: `todo-${route.params.id}`,
})
```

#### `useFetch` vs `$fetch` 使用時機
| 情境 | 使用 | 理由 |
|------|------|------|
| 頁面 / 元件初始資料載入 | `useFetch` / `useAsyncData` | SSR 支援、自動去重、hydration |
| 使用者觸發的操作（submit、delete） | `$fetch` | 不需要 SSR，也不需要快取 |
| Server-side 內部呼叫 | `$fetch` | Server route 內部不需 SSR 包裝 |

---

## 複雜狀態管理

### 何時使用各種狀態方案

| 情境 | 推薦方案 | 理由 |
|------|---------|------|
| 元件內部狀態 | `ref` / `reactive` | 最簡單，不需跨元件 |
| 父子元件共享 | Props + Emits | 單向資料流，易追蹤 |
| 跨元件共享（SSR 安全） | `useState` | Nuxt 內建，SSR 安全，自動 hydration |
| 全域複雜狀態 | `useState` + composable 封裝 | 保持邏輯集中，易測試 |
| 持久化狀態（如主題、語言） | `useCookie` | SSR 安全 + 持久化 |

### useState 封裝模式
```typescript
// app/composables/useAuthState.ts
export function useAuthState() {
  const user = useState<User | null>('auth-user', () => null)
  const isAuthenticated = computed(() => user.value !== null)

  async function login(credentials: LoginInput) {
    const result = await $fetch('/api/auth/login', {
      method: 'POST',
      body: credentials,
    })
    user.value = result.user
  }

  async function logout() {
    await $fetch('/api/auth/logout', { method: 'POST' })
    user.value = null
    await navigateTo('/login')
  }

  return { user, isAuthenticated, login, logout }
}
```

### Provide / Inject 模式（深層元件樹）
```typescript
// 父元件
import type { InjectionKey } from 'vue'

export interface ThemeContext {
  theme: Ref<'light' | 'dark'>
  toggle: () => void
}

export const ThemeKey: InjectionKey<ThemeContext> = Symbol('theme')

// 在父元件 setup 中
const theme = ref<'light' | 'dark'>('light')
function toggle() {
  theme.value = theme.value === 'light' ? 'dark' : 'light'
}
provide(ThemeKey, { theme, toggle })

// 子元件
const themeContext = inject(ThemeKey)
if (!themeContext) {
  throw new Error('ThemeKey 未在父元件中 provide')
}
```

> **注意**：Provide / Inject 適合深層元件樹的場景（如主題、語系）。一般資料共享仍優先使用 `useState` + composable。

---

## SSR 安全規則

### 規則 1：禁止在 setup 頂層存取瀏覽器 API
```typescript
// 禁止 — 會在 SSR 階段崩潰
const width = window.innerWidth
const token = localStorage.getItem('token')
document.title = 'My Page'

// 正確 — 使用 onMounted 或 import.meta.client 保護
onMounted(() => {
  const width = window.innerWidth
  const token = localStorage.getItem('token')
  document.title = 'My Page'
})

// 也可以使用 import.meta.client
if (import.meta.client) {
  // 僅客戶端執行的程式碼
}
```

### 規則 2：使用 useFetch / useAsyncData 做資料抓取
```typescript
// 禁止 — 在 setup 中用 $fetch 直接呼叫（無 SSR 快取，重複請求）
const data = ref(null)
data.value = await $fetch('/api/todos')

// 正確 — useFetch 自動處理 SSR hydration
const { data, status, error } = await useFetch('/api/todos')
```

### 規則 3：禁止模組級 ref 做跨請求狀態
```typescript
// 禁止 — 模組級 ref 在 SSR 中會被所有請求共享（狀態汙染）
const globalUser = ref<User | null>(null)
export function useAuth() {
  return { user: globalUser }
}

// 正確 — 使用 useState（Nuxt SSR-safe 的全域狀態）
export function useAuth() {
  const user = useState<User | null>('auth-user', () => null)
  return { user }
}
```

### 規則 4：Cookie 處理
```typescript
// 禁止
const token = document.cookie

// 正確
const token = useCookie('auth-token')
```

---

## 元件模式

### defineProps + TypeScript interface
```vue
<script setup lang="ts">
interface Props {
  /** 待辦事項資料 */
  todo: Todo
  /** 是否顯示編輯按鈕 */
  editable?: boolean
}

const props = withDefaults(defineProps<Props>(), {
  editable: false,
})
</script>
```

### defineEmits + typed tuples
```vue
<script setup lang="ts">
const emit = defineEmits<{
  /** 當使用者點擊完成按鈕 */
  toggle: [id: number]
  /** 當使用者點擊刪除按鈕 */
  delete: [id: number]
  /** 當使用者更新內容 */
  update: [id: number, data: UpdateTodoInput]
}>()

// 使用
function handleToggle(id: number) {
  emit('toggle', id)
}
</script>
```

### 完整元件模板
```vue
<script setup lang="ts">
// 1. 型別 imports
import type { Todo, UpdateTodoInput } from '~~/types/todo'

// 2. Props 定義
interface Props {
  todo: Todo
  editable?: boolean
}
const props = withDefaults(defineProps<Props>(), {
  editable: false,
})

// 3. Emits 定義
const emit = defineEmits<{
  toggle: [id: number]
  delete: [id: number]
}>()

// 4. Composables
const { updateTodo, error } = useTodos()

// 5. 本地狀態
const isEditing = ref(false)

// 6. 方法
async function handleToggle() {
  emit('toggle', props.todo.id)
}
</script>

<template>
  <div class="flex items-center gap-3 rounded-lg border p-4">
    <input
      :id="`todo-${todo.id}`"
      type="checkbox"
      :checked="todo.completed"
      :aria-label="`標記「${todo.title}」為${todo.completed ? '未完成' : '已完成'}`"
      class="size-5"
      @change="handleToggle"
    />
    <label :for="`todo-${todo.id}`" class="sr-only">
      {{ todo.title }}
    </label>
    <span :class="{ 'line-through text-gray-400': todo.completed }">
      {{ todo.title }}
    </span>
    <button
      v-if="editable"
      :aria-label="`刪除「${todo.title}」`"
      class="ml-auto text-red-500 hover:text-red-700"
      @click="emit('delete', todo.id)"
    >
      刪除
    </button>
  </div>
</template>
```

### 核心原則：Props down, Emits up
```
Parent (Page)
  |
  +-- props (資料往下傳)
  |
  Child (Component)
  |
  +-- emits (事件往上傳)
```

- 父元件透過 props 傳遞資料給子元件
- 子元件透過 emits 通知父元件發生的事件
- **禁止**子元件直接修改 props
- **禁止**子元件直接呼叫父元件的方法

---

## 路徑別名規則（Nuxt 4 相容模式）

本專案啟用了 `future.compatibilityVersion: 4`，路徑別名規則如下：

| 別名 | 指向 | 用途 | 範例 |
|------|------|------|------|
| `~` | `app/` | 引用前端程式碼 | `import { useTodos } from '~/composables/useTodos'` |
| `~~` | 專案根目錄 | 引用根目錄檔案 | `import config from '~~/nuxt.config'` |
| `#imports` | 自動匯入 | Nuxt 自動匯入的 API | `import { ref, useFetch } from '#imports'` |

> **注意**：Nuxt 4 相容模式下 `app/` 是預設原始碼目錄，所有前端程式碼（pages, components, composables, assets）都在 `app/` 下。

---

## 自我檢查（開發完成後執行）

### 1. SSR 安全檢查
```bash
# 搜尋非保護的 window/document 存取
grep -rn "window\|document\." app/ --include="*.vue" --include="*.ts" | grep -v "onMounted\|import\.meta\.client\|\.d\.ts"
# 預期結果：空（無輸出），否則需要修正
```

### 2. Import 路徑解析檢查
```bash
# 確認所有 import 路徑可解析
npx nuxi typecheck 2>&1 | grep "Cannot find module"
# 預期結果：空（無輸出）
```

### 3. 型別檢查
```bash
npx nuxi typecheck
# 預期結果：0 errors
```

### 4. 錯誤處理檢查
```bash
# 搜尋裸 $fetch（沒有在 try-catch 中）
grep -rn '\$fetch' app/composables/ --include="*.ts" | grep -v "useFetch\|try\|catch"
# 預期結果：空或只有 useFetch 形式
```

### 5. any 型別檢查
```bash
grep -rn ": any\|as any" app/ --include="*.vue" --include="*.ts"
# 預期結果：空
```

### 6. 無障礙檢查
```bash
# 檢查圖示按鈕是否有 aria-label
grep -rn '<button' app/ --include="*.vue" | grep -v "aria-label\|>.*[^\s<].*<"
# 檢查表單 input 是否有 label 或 aria-label
grep -rn '<input' app/ --include="*.vue" | grep -v "aria-label\|id="
# 檢查 img 是否有 alt
grep -rn '<img' app/ --include="*.vue" | grep -v 'alt='
# 預期結果：空或僅有合理的例外
```

### 7. 效能檢查
```bash
# 檢查是否有未延遲載入的大型元件
grep -rn 'import.*from.*components' app/pages/ --include="*.vue"
# 提示：大型元件（圖表、編輯器、地圖）應使用 <Lazy...> 前綴
```

---

## 反模式（禁止事項）

| 反模式 | 為什麼危險 | 正確做法 |
|--------|-----------|---------|
| 裸 `$fetch` 無 try-catch | 錯誤無法被 UI 捕獲，UX 崩潰 | 每個 mutation 加 try-catch + error ref |
| 使用 `any` 型別 | 繞過 TypeScript 檢查，隱藏 bug | 使用具體型別或 `unknown` + 型別守衛 |
| `window`/`document` 在 setup 頂層 | SSR 階段崩潰 | 使用 `onMounted` 或 `import.meta.client` |
| 缺少 error ref | 使用者看不到錯誤訊息 | 每個 composable 暴露 `error` ref |
| 模組級 `ref` | SSR 跨請求狀態汙染 | 使用 `useState` |
| 子元件直接改 props | 違反單向資料流，debug 困難 | 使用 emits 通知父元件 |
| `<style scoped>` 大量使用 | 違反 Tailwind utility-first 原則 | 優先使用 Tailwind class |
| 缺少載入狀態 UI | 使用者看到空白頁面，以為壞掉 | 每個非同步操作搭配 loading 指示器 |
| 表單無前端驗證 | 使用者要等伺服器回應才知道錯誤 | 使用 Zod schema 做即時前端驗證 |
| 圖示按鈕缺少 aria-label | 螢幕閱讀器使用者無法操作 | 所有功能性圖示都加 aria-label |
| 瀑布式資料請求 | 頁面載入慢 | 使用 `Promise.all` 平行請求 |
| 忽略空狀態 UI | 使用者不知道是還在載入還是沒有資料 | 提供明確的空狀態提示畫面 |

---

## 疑難排解常見問題

### `window is not defined`
- **原因**：在 SSR 階段存取了瀏覽器 API
- **修正**：將存取放在 `onMounted` 中或 `import.meta.client` 保護下

### `Hydration mismatch`
- **原因**：SSR 和 CSR 渲染結果不一致
- **修正**：確認不在 setup 中使用隨機值或時間戳作為 key，使用 `<ClientOnly>` 包裹純客戶端元件

### `useFetch` 在 client navigation 不重新請求
- **原因**：`useFetch` 預設使用快取 key
- **修正**：加上 `watch` 選項或使用不同的 key

### Tailwind class 不生效
- **原因**：`main.css` 缺少 `@import "tailwindcss"` 或 vite plugin 未設定
- **修正**：確認前置作業檢查清單全部通過

### 表單驗證訊息不顯示
- **原因**：缺少 `aria-describedby` 與 error 元素的連結
- **修正**：確認 `aria-describedby` 的值對應到 error 提示元素的 `id`

### 焦點樣式不見了
- **原因**：使用了 `outline: none` 但沒有替代樣式
- **修正**：使用 Tailwind `focus:ring-2 focus:ring-blue-500 focus:outline-none` 組合

---

## Nuxt 3/4 版本特定注意事項

- `compatibilityVersion: 4` 模式下，`app/` 是原始碼根目錄，不是 Nuxt 3 預設的專案根
- `useFetch` 的 `key` 在 Nuxt 3.14+ 會自動推斷，無需手動指定
- `definePageMeta` 中的 `middleware` 支援陣列形式
- Tailwind CSS v4 使用 `@import "tailwindcss"` 而非 v3 的 `@tailwind base/components/utilities`
- `useId()` 可用於產生 SSR 安全的唯一 ID（用於 a11y 的 `id` / `aria-labelledby` 配對）

---

## 完成條件

- [ ] 前置作業環境檢查全部 PASS
- [ ] 所有頁面已實作（對照 `docs/design/architecture.md`）
- [ ] 所有元件使用 TypeScript props/emits 定義
- [ ] 每個 composable mutation 有 try-catch + error ref
- [ ] 頁面可正常渲染（SSR 安全）
- [ ] 表單有驗證（前端 Zod schema + 即時欄位驗證 + 防重複提交）
- [ ] 每個非同步操作有載入狀態 UI（spinner / skeleton）
- [ ] 每個非同步操作有錯誤狀態 UI（錯誤訊息 + 重試按鈕）
- [ ] 空狀態有專屬提示畫面
- [ ] 無障礙自我檢查通過（aria 屬性、鍵盤操作、顏色對比）
- [ ] 大型元件已延遲載入
- [ ] 平行資料請求已最佳化（無瀑布式請求）
- [ ] 無 `any` 型別
- [ ] 無未保護的 `window`/`document` 存取
- [ ] `npx nuxi typecheck` 通過（0 errors）
- [ ] 回報已完成的檔案清單給 orchestrator
