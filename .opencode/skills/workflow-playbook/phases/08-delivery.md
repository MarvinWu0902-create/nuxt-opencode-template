# Phase 8：完成交付

## 執行者
orchestrator

## 輸入
- Phase 7 審查報告（必須為 PASS）
- Phase 6 測試結果報告
- 所有 phase 的產出檔案清單

---

## 前置條件

> **Phase 7 審查報告必須為 PASS 才能進入本階段。若仍有未修正的 P0/P1 問題，必須先回到 Phase 7 完成修正。**

---

## 最終驗證步驟

### 步驟 1：TypeScript 型別檢查
```bash
npx nuxi typecheck
```
- **通過條件**：0 errors
- **失敗處理**：記錄錯誤訊息，指派對應 dev agent 修正，修正後重新檢查

### 步驟 2：測試全部通過
```bash
npx vitest run --reporter=verbose
```
- **通過條件**：所有測試 PASS，0 failures
- **失敗處理**：記錄失敗測試，指派 tester agent 修正，修正後重新執行

### 步驟 3：建置驗證
```bash
# 執行生產建置，確保無編譯錯誤
npx nuxi build
```
- **通過條件**：建置成功，無 error 輸出
- **失敗處理**：記錄建置錯誤，根據錯誤類型指派對應 agent 修正

### 步驟 4：開發伺服器啟動驗證
```bash
# 啟動開發伺服器
npm run dev &
DEV_PID=$!

# 等待伺服器啟動（最多 30 秒）
sleep 10

# 驗證首頁可訪問
curl -s -o /dev/null -w "%{http_code}" http://localhost:3000
# 預期：200

# 驗證 API 可回應（依實際 API 路徑調整）
curl -s -o /dev/null -w "%{http_code}" http://localhost:3000/api/health
# 預期：200

# 關閉開發伺服器
kill $DEV_PID 2>/dev/null
```
- **通過條件**：首頁回傳 200，API 回傳 200
- **失敗處理**：記錄錯誤，指派對應 agent 修正

### 步驟 5：Lint 檢查（如有設定）
```bash
# 執行 ESLint 檢查（若專案有設定）
npx eslint app/ server/ types/ --ext .ts,.vue 2>/dev/null || echo "ESLint 未設定，跳過"
```
- **通過條件**：0 errors（warnings 可接受）
- **失敗處理**：記錄 lint 錯誤，指派對應 agent 修正

### 驗證結果記錄
```
最終驗證結果：
  1. TypeScript 檢查：[PASS/FAIL] — errors: N
  2. 測試執行：[PASS/FAIL] — passed: N, failed: N, total: N
  3. 生產建置：[PASS/FAIL] — [成功/錯誤訊息]
  4. 開發伺服器：[PASS/FAIL] — 首頁: [200/ERR], API: [200/ERR]
  5. Lint 檢查：[PASS/FAIL/SKIP] — errors: N, warnings: N
```

> **五項驗證中，步驟 1~4 全部 PASS 才能繼續交付。步驟 5（Lint）為建議項。任一必要項 FAIL 則停止交付，修正後重新驗證。**

---

## CI/CD Pipeline 配置（GitHub Actions）

專案必須在交付前設定 CI/CD pipeline，確保每次變更都經過自動化品質關卡。

### PR 觸發 Workflow（品質關卡）

每次 Pull Request 建立或更新時自動執行 typecheck、lint、單元測試及覆蓋率門檻檢查。

**`.github/workflows/pr-check.yml`**
```yaml
name: PR Quality Gate

on:
  pull_request:
    branches: [main]

concurrency:
  group: pr-${{ github.event.pull_request.number }}
  cancel-in-progress: true

jobs:
  quality-gate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: 'npm'

      - name: Install dependencies
        run: npm ci

      - name: Generate Prisma Client
        run: npx prisma generate

      - name: Nuxt prepare
        run: npx nuxt prepare

      - name: TypeScript type check
        run: npx nuxi typecheck

      - name: Lint check
        run: npx eslint app/ server/ types/ --ext .ts,.vue

      - name: Unit tests with coverage gate
        run: npx vitest run --coverage
        # coverage thresholds 定義在 vitest.config.ts 中
        # 低於門檻會自動使此步驟失敗
```

### main 合併 Workflow（建置與 E2E 驗證）

當 PR 合併進 `main` 分支後自動執行生產建置和 E2E 測試。

**`.github/workflows/main-deploy.yml`**
```yaml
name: Build & E2E

on:
  push:
    branches: [main]

jobs:
  build-and-e2e:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: 'npm'

      - name: Install dependencies
        run: npm ci

      - name: Generate Prisma Client
        run: npx prisma generate

      - name: Production build
        run: npx nuxi build

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      - name: Run E2E tests
        run: npx playwright test
        env:
          DATABASE_URL: "file:./test.db"

      - name: Upload E2E report
        if: failure()
        uses: actions/upload-artifact@v4
        with:
          name: playwright-report
          path: playwright-report/
          retention-days: 7
```

### CI/CD 配置檢查清單

- [ ] `.github/workflows/pr-check.yml` 已建立（PR 觸發：typecheck + lint + unit test + coverage gate）
- [ ] `.github/workflows/main-deploy.yml` 已建立（main 合併：build + E2E test）
- [ ] `vitest.config.ts` 中的 `coverage.thresholds` 已設定（CI 覆蓋率門檻）
- [ ] `playwright.config.ts` 已設定（E2E 測試配置）
- [ ] GitHub repository 的 Secrets 已設定必要的環境變數

---

## 部署指引

### Nuxt 部署模式選擇

根據專案需求選擇適當的部署模式，並在交付報告中明確記載。

#### SSR（伺服器端渲染）— 預設模式
```typescript
// nuxt.config.ts — SSR 模式（預設）
export default defineNuxtConfig({
  ssr: true,
  // 無需額外設定，Nuxt 預設即為 SSR
})
```
- **適用場景**：需要 SEO、動態內容、使用者個人化頁面
- **部署目標**：Node.js 伺服器、Vercel、Netlify、AWS Lambda
- **注意事項**：需要 Node.js 運行環境；留意 SSR 安全性（不在 setup 頂層存取 window/document）

#### SSG（靜態網站生成）
```typescript
// nuxt.config.ts — SSG 模式
export default defineNuxtConfig({
  ssr: true,
  nitro: {
    prerender: {
      routes: ['/'],       // 指定預渲染路由
      crawlLinks: true,    // 自動爬取連結
    }
  }
})
```
```bash
# 生成靜態檔案
npx nuxi generate
# 產出目錄：.output/public/
```
- **適用場景**：部落格、文件網站、行銷頁面等內容變動不頻繁的網站
- **部署目標**：任何靜態檔案託管（GitHub Pages、Cloudflare Pages、S3 + CloudFront）
- **注意事項**：內容更新需重新建置；動態路由需在 `prerender.routes` 中明確列出

#### ISR（增量靜態再生）
```typescript
// nuxt.config.ts — ISR 模式
export default defineNuxtConfig({
  routeRules: {
    '/': { isr: true },                    // 首頁：ISR，預設快取時間
    '/blog/**': { isr: 3600 },             // 部落格：每小時再生
    '/api/**': { cache: { maxAge: 60 } },  // API：快取 60 秒
    '/admin/**': { ssr: false },           // 管理後台：純 CSR
    '/static/**': { prerender: true },     // 靜態頁面：建置時預渲染
  }
})
```
- **適用場景**：大型網站，部分頁面需要靜態快取、部分需要動態渲染
- **部署目標**：Vercel、Netlify、Cloudflare（支援 ISR 的平台）
- **注意事項**：不同路由可設定不同策略；`isr: true` 表示第一次請求後快取，後續背景再生

#### CSR（客戶端渲染）
```typescript
// nuxt.config.ts — CSR 模式
export default defineNuxtConfig({
  ssr: false,
})
```
- **適用場景**：後台管理介面、不需要 SEO 的內部工具
- **部署目標**：任何靜態檔案託管
- **注意事項**：無 SEO 支援；首次載入較慢；可自由使用瀏覽器 API

### 部署平台設定範例

#### Vercel
```bash
# 安裝 Vercel CLI
npm i -g vercel

# 部署（自動偵測 Nuxt）
vercel --prod
```

#### Docker
```dockerfile
# Dockerfile
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npx nuxi build

FROM node:20-alpine AS runner
WORKDIR /app
COPY --from=builder /app/.output .output
EXPOSE 3000
CMD ["node", ".output/server/index.mjs"]
```
```bash
# 建置並啟動
docker build -t my-nuxt-app .
docker run -p 3000:3000 --env-file .env.production my-nuxt-app
```

#### PM2（傳統伺服器部署）
```javascript
// ecosystem.config.cjs
module.exports = {
  apps: [{
    name: 'nuxt-app',
    script: '.output/server/index.mjs',
    instances: 'max',        // 使用所有 CPU 核心
    exec_mode: 'cluster',    // 叢集模式
    env_production: {
      NODE_ENV: 'production',
      PORT: 3000,
    }
  }]
}
```
```bash
npx nuxi build
pm2 start ecosystem.config.cjs --env production
```

---

## 資料庫遷移策略

### Prisma 遷移流程

#### 開發環境
```bash
# 建立新的遷移（根據 schema 變更）
npx prisma migrate dev --name descriptive_migration_name
```

> 若開發環境使用 SQLite，建議改用 `prisma db push`（參見 Phase 03）。

```bash
# 重設資料庫（僅開發環境！）
npx prisma migrate reset

# 產生 Prisma Client
npx prisma generate
```

#### 正式環境
```bash
# 部署遷移（僅執行未套用的遷移，不會重設資料）
npx prisma migrate deploy

# 驗證遷移狀態
npx prisma migrate status
```

### 遷移安全規則

| 操作 | 風險等級 | 處理方式 |
|------|---------|---------|
| 新增資料表 | 低風險 | 直接遷移 |
| 新增欄位（可 NULL 或有預設值） | 低風險 | 直接遷移 |
| 新增欄位（NOT NULL 且無預設值） | 高風險 | 先加為可 NULL → 填入資料 → 改為 NOT NULL |
| 刪除欄位 | 高風險 | 先確認無程式碼引用 → 備份資料 → 執行遷移 |
| 重新命名欄位 | 高風險 | 新增欄位 → 遷移資料 → 更新程式碼 → 刪除舊欄位 |
| 變更欄位型別 | 高風險 | 新增欄位 → 轉換資料 → 更新程式碼 → 刪除舊欄位 |
| 刪除資料表 | 極高風險 | 備份資料 → 確認無外鍵引用 → 更新程式碼 → 執行遷移 |

### 遷移前檢查清單
- [ ] `prisma/migrations/` 目錄中的遷移檔案已加入版本控制
- [ ] 正式環境資料庫已備份
- [ ] 高風險操作已規劃分步遷移方案
- [ ] 遷移腳本已在測試環境驗證通過
- [ ] 確認遷移的向後相容性（舊版程式碼能否正常運作）

---

## 環境配置管理

### 環境變數管理

#### 檔案結構
```
.env                  # 本地開發環境（git ignored）
.env.example          # 環境變數範本（git tracked，不含實際值）
.env.production       # 正式環境配置（git ignored，由部署系統管理）
.env.staging          # 測試環境配置（git ignored）
.env.test             # 測試執行環境（git ignored）
```

#### .env.example 範本（必須維護）
```bash
# === 應用程式設定 ===
NODE_ENV=development
NUXT_PUBLIC_APP_NAME=MyApp
NUXT_PUBLIC_APP_URL=http://localhost:3000

# === 資料庫 ===
DATABASE_URL=postgresql://user:password@localhost:5432/dbname

# === 認證 ===
JWT_SECRET=your-secret-key-here
JWT_EXPIRES_IN=7d

# === 第三方服務 ===
# SMTP_HOST=
# SMTP_PORT=
# SMTP_USER=
# SMTP_PASS=

# === 儲存 ===
# S3_BUCKET=
# S3_REGION=
# S3_ACCESS_KEY=
# S3_SECRET_KEY=
```

#### Nuxt 環境變數存取方式
```typescript
// nuxt.config.ts — 使用 runtimeConfig
export default defineNuxtConfig({
  runtimeConfig: {
    // 僅伺服器端可存取（機密資訊）
    jwtSecret: process.env.JWT_SECRET,
    databaseUrl: process.env.DATABASE_URL,
    // 客戶端和伺服器端皆可存取（公開資訊）
    public: {
      appName: process.env.NUXT_PUBLIC_APP_NAME,
      appUrl: process.env.NUXT_PUBLIC_APP_URL,
    }
  }
})

// 在 server/ 中存取
const config = useRuntimeConfig()
console.log(config.public.apiBase) // ⚠️ 絕對不要記錄敏感配置（如 jwtSecret）

// 在 app/ 中存取
const config = useRuntimeConfig()
console.log(config.public.appName) // 客戶端和伺服器端皆可
```

### 環境配置檢查清單
- [ ] `.env` 和 `.env.production` 已加入 `.gitignore`
- [ ] `.env.example` 已更新，包含所有必要的環境變數（不含實際值）
- [ ] 所有機密資訊（密鑰、密碼、Token）僅存在 `runtimeConfig` 非 public 區段
- [ ] 正式環境的環境變數已在部署平台設定（Vercel / Docker / PM2）
- [ ] 無硬編碼的環境相關設定（如 API URL、端口號等）

---

## 監控與日誌設定

### 結構化日誌記錄

#### Server 端日誌工具設定
```typescript
// server/utils/logger.ts — 建議的日誌工具
import { consola } from 'consola'

export const logger = consola.create({
  // 正式環境使用 JSON 格式，便於日誌系統解析
  fancy: import.meta.dev,
})

// 使用範例
logger.info('伺服器啟動', { port: 3000 })
logger.warn('快取未命中', { key: 'user:123' })
logger.error('資料庫連線失敗', { error: err.message })
```

#### API 請求日誌中介層
```typescript
// server/middleware/request-logger.ts
export default defineEventHandler((event) => {
  const start = Date.now()
  const { method } = event
  const url = getRequestURL(event).pathname

  // 回應完成後記錄
  event.node.res.on('finish', () => {
    const duration = Date.now() - start
    const status = event.node.res.statusCode

    logger.info('API 請求', {
      method,
      url,
      status,
      duration: `${duration}ms`,
    })
  })
})
```

### 健康檢查端點
```typescript
// server/api/health.get.ts — 健康檢查 API
export default defineEventHandler(async () => {
  const checks = {
    status: 'ok' as 'ok' | 'degraded' | 'down',
    timestamp: new Date().toISOString(),
    uptime: process.uptime(),
    checks: {} as Record<string, { status: string; message?: string }>,
  }

  // 資料庫連線檢查
  try {
    await db.$queryRaw`SELECT 1`
    checks.checks.database = { status: 'ok' }
  } catch (error: unknown) {
    checks.checks.database = { status: 'down', message: '資料庫連線失敗' }
    checks.status = 'degraded'
  }

  return checks
})
```

### 錯誤追蹤（Error Tracking）

#### 全域錯誤處理 Plugin
```typescript
// app/plugins/error-handler.ts — 前端全域錯誤捕獲
export default defineNuxtPlugin((nuxtApp) => {
  nuxtApp.vueApp.config.errorHandler = (error, instance, info) => {
    if (import.meta.client) {
      if (import.meta.dev) {
        console.error('[全域錯誤]', { error, info })
      }
      // 生產環境：發送至錯誤追蹤服務（如 Sentry）
      // if (import.meta.prod) { captureException(error) }
    }
  }
})
```

#### Server 端全域錯誤處理
```typescript
// server/plugins/error-handler.ts — 伺服器端全域錯誤捕獲
export default defineNitroPlugin((nitroApp) => {
  nitroApp.hooks.hook('error', (error) => {
    // 記錄至日誌系統
    logger.error('未捕獲的伺服器錯誤', {
      message: error.message,
      stack: import.meta.dev ? error.stack : undefined,
    })
  })
})
```

### 監控檢查清單
- [ ] 健康檢查端點 `/api/health` 已建立
- [ ] Server 端使用結構化日誌（consola 或同等工具），非 console.log
- [ ] API 請求日誌中介層已設定（記錄 method、path、status、duration）
- [ ] 前端全域錯誤處理已設定
- [ ] 正式環境的錯誤回應不包含堆疊追蹤
- [ ] 日誌等級可透過環境變數控制

---

## 回滾程序

### Checkpoint-Based 回滾（首選）

利用 Phase 間的 checkpoint tag 進行精確回滾：

```bash
# 查看所有 checkpoint
git tag -l "checkpoint/*"

# 回滾到指定 Phase 完成時的狀態
git reset --hard checkpoint/phase-N

# 回滾後重新執行後續 Phase
# 例如：回滾到 Phase 3 → 重新執行 Phase 4-8
```

**回滾決策表**：

| 問題類型 | 回滾到 | 原因 |
|---------|--------|------|
| API 設計根本性錯誤 | `checkpoint/phase-2` | 需要重新設計架構 |
| 後端實作邏輯錯誤 | `checkpoint/phase-3` | 保留環境設定，重做後端 |
| 前端實作問題（後端正確） | `checkpoint/phase-4` | 保留後端，重做前端 |
| 測試發現的小 bug | 不回滾 | 直接在當前狀態修正 |
| 審查 FAIL（可修正） | 不回滾 | 修正後重新審查 |
| 審查 FAIL（需重大重構） | `checkpoint/phase-N`（依問題根源） | 回到問題發生前 |

### 部署回滾策略

#### 情境 1：程式碼回滾
```bash
# 查看最近部署的 commit
git log --oneline -10

# 回滾到上一個穩定版本
git revert HEAD --no-edit

# 或回滾多個 commit（建立新的 revert commit）
git revert HEAD~3..HEAD --no-edit

# 推送回滾 commit 觸發重新部署
git push origin main
```
- **何時使用**：部署後發現功能錯誤、效能問題、非資料庫相關問題
- **注意事項**：使用 `git revert` 而非 `git reset`，保留完整歷史記錄

#### 情境 2：資料庫回滾
```bash
# 查看目前遷移狀態
npx prisma migrate status

# 若遷移有問題，手動撰寫反向遷移 SQL
# 注意：Prisma 不支援自動 rollback migration
# 必須手動建立反向遷移

# 步驟 1：建立新遷移來撤銷變更
npx prisma migrate dev --name rollback_previous_migration --create-only

# 步驟 2：在產生的遷移檔中寫入反向 SQL
# 步驟 3：執行遷移
npx prisma migrate dev
```
- **何時使用**：資料庫 schema 變更導致問題
- **注意事項**：務必在執行前備份資料庫；永遠使用正向遷移（建立新遷移檔）而非刪除遷移

#### 情境 3：平台回滾

**Vercel**
```bash
# 列出最近的部署
vercel ls

# 回滾到指定部署
vercel rollback [deployment-url]
```

**Docker**
```bash
# 列出可用的映像版本
docker images my-nuxt-app

# 停止目前容器並啟動舊版本
docker stop nuxt-app-current
docker run -d --name nuxt-app -p 3000:3000 --env-file .env.production my-nuxt-app:previous-tag
```

**PM2**
```bash
# 回滾到上一個版本（需搭配 git 版本管理）
git checkout v1.2.0
npm ci
npx nuxi build
pm2 restart nuxt-app
```

### 回滾決策流程
```
部署後發現問題
    │
    ├── 影響範圍？
    │   ├── 全站無法存取 → 立即回滾（情境 1 或 3）
    │   ├── 部分功能異常 → 評估影響後決定
    │   └── 僅影響新功能 → 可暫時停用功能（Feature Flag）
    │
    ├── 涉及資料庫？
    │   ├── 是 → 情境 2 + 情境 1（先停應用，回滾 DB，再回滾程式碼）
    │   └── 否 → 情境 1 或情境 3
    │
    └── 回滾後驗證
        ├── 健康檢查通過（/api/health）
        ├── 核心功能正常
        └── 監控指標恢復正常
```

### 回滾檢查清單
- [ ] 回滾操作已記錄（時間、原因、操作者、影響範圍）
- [ ] 回滾後健康檢查通過
- [ ] 回滾後核心 API 回應正常
- [ ] 回滾後資料庫完整性已確認
- [ ] 根本原因已記錄於 `docs/context/decisions.md`

---

## 版本管理策略

### 語意化版本（Semantic Versioning）

```
MAJOR.MINOR.PATCH
  │     │     │
  │     │     └── 修正錯誤（向後相容）
  │     └──────── 新增功能（向後相容）
  └────────────── 破壞性變更（不向後相容）
```

#### 版本號更新時機

| 變更類型 | 版本號變更 | 範例 |
|----------|-----------|------|
| 修正 Bug | PATCH +1 | 1.2.3 → 1.2.4 |
| 新增功能（不破壞既有 API） | MINOR +1 | 1.2.4 → 1.3.0 |
| 破壞性變更（API 簽名變更、資料庫 schema 不相容） | MAJOR +1 | 1.3.0 → 2.0.0 |
| 尚未正式發布（開發階段） | 0.x.x | 0.1.0 → 0.2.0 |

### Git 分支與標籤管理

#### 版本標籤
```bash
# 建立版本標籤
git tag -a v1.0.0 -m "v1.0.0: 初始發布 — 完整 CRUD 功能"

# 推送標籤
git push origin v1.0.0

# 列出所有標籤
git tag -l "v*"
```

#### 建議的分支策略（依專案規模選擇）

**小型專案（1-3 人）**
```
main ← 直接開發，使用 tag 標記版本
```

**中型專案（3-10 人）**
```
main ← 穩定版本
  └── feature/xxx ← 功能分支（完成後合併回 main）
```

**大型專案（10+ 人）**
```
main ← 正式發布
  ├── develop ← 整合分支
  │   └── feature/xxx ← 功能分支
  └── hotfix/xxx ← 緊急修正
```

### CHANGELOG 維護

交付時更新 `CHANGELOG.md`（如果專案有此檔案）：

```markdown
# Changelog

## [1.1.0] - YYYY-MM-DD

### 新增
- 待辦事項 CRUD 功能
- 待辦事項搜尋與篩選

### 修正
- 修正 SSR hydration 警告

### 變更
- 更新 Prisma 至 v5.x

### 移除
- 無
```

### 版本管理檢查清單
- [ ] `package.json` 中的 `version` 欄位已更新
- [ ] Git tag 已建立並推送
- [ ] CHANGELOG.md 已更新（如有維護此檔案）
- [ ] 破壞性變更已在 CHANGELOG 中明確標示

---

## 交付報告模板

```markdown
# 開發完成報告

## 功能摘要
- 功能名稱：[功能名稱]
- 版本號：[vX.Y.Z]
- 完成日期：[YYYY-MM-DD]
- 開發 Agent Team：orchestrator + architect + backend-dev + frontend-dev + tester + reviewer
- 總開發 Phases：8

## 檔案清單

### 新增的檔案
| 檔案路徑 | 說明 |
|----------|------|
| `server/api/todos/index.get.ts` | 取得所有待辦事項 |
| `server/api/todos/index.post.ts` | 建立待辦事項 |
| `server/api/todos/[id].get.ts` | 取得單一待辦事項 |
| `server/api/todos/[id].patch.ts` | 更新待辦事項 |
| `server/api/todos/[id].delete.ts` | 刪除待辦事項 |
| `app/composables/useTodos.ts` | 待辦事項 composable |
| `app/components/TodoItem.vue` | 待辦事項卡片元件 |
| `app/components/TodoForm.vue` | 待辦事項表單元件 |
| `app/pages/index.vue` | 首頁 |
| `types/todo.ts` | 型別定義和 Zod schema |
| `prisma/schema.prisma` | 資料庫 schema |
| `tests/unit/api/todos.test.ts` | API 測試 |
| `tests/unit/composables/useTodos.test.ts` | Composable 測試 |
| `tests/unit/components/TodoItem.test.ts` | 元件測試 |
| `tests/unit/schemas/todo.test.ts` | Schema 測試 |
| `tests/fixtures/todo.ts` | 測試 fixture |

### 修改的檔案
| 檔案路徑 | 修改內容 |
|----------|---------|
| `nuxt.config.ts` | [如有修改則說明] |
| `package.json` | [如有新增相依套件則說明] |

## 測試結果
```
測試執行：npx vitest run
- 總測試數：N
- 通過：N
- 失敗：0
- 跳過：0

測試分佈：
  - API handler 測試：N 個
  - Composable 測試：N 個
  - 元件測試：N 個
  - Schema 測試：N 個
```

## 審查結果
```
審查結論：PASS
- P0 致命問題：0
- P1 重大問題：0
- P2 建議改善：N（已記錄，可後續處理）
```

## 最終驗證
```
1. TypeScript 檢查：PASS（0 errors）
2. 測試執行：PASS（N/N passed）
3. 生產建置：PASS（建置成功）
4. 開發伺服器：PASS（首頁 200, API 200）
5. Lint 檢查：PASS/SKIP
```

## 部署資訊
```
部署模式：[SSR / SSG / ISR / CSR]
部署平台：[Vercel / Docker / PM2 / 其他]
部署指令：[具體的部署命令]
```

## 資料庫遷移
```
遷移狀態：[已套用 / 無遷移 / 待套用]
遷移檔案：[prisma/migrations/YYYYMMDD_name/]
注意事項：[高風險遷移的說明]
```

## 環境變數
```
需要設定的環境變數（詳見 .env.example）：
- DATABASE_URL：資料庫連線字串
- JWT_SECRET：JWT 簽名密鑰
- [其他必要的環境變數]
```

## 已知限制
- [列出任何已知的限制或未實作的邊緣案例]
- [列出 P2 建議改善項目作為後續優化方向]
- [列出效能、安全等方面的後續改進建議]

## 啟動方式
```bash
# 1. 安裝相依套件
npm install

# 2. 設定環境變數
cp .env.example .env
# 編輯 .env 填入實際值

# 3. 初始化資料庫（如有 Prisma）
npx prisma generate
npx prisma db push    # 開發環境
# npx prisma migrate deploy  # 正式環境

# 4. 啟動開發伺服器
npm run dev

# 5. 開啟瀏覽器
# http://localhost:3000

# 6. 生產建置與啟動
npx nuxi build
node .output/server/index.mjs
```

## API 文件摘要
| Method | Path | 說明 |
|--------|------|------|
| GET | `/api/todos` | 取得所有待辦事項 |
| POST | `/api/todos` | 建立待辦事項 |
| GET | `/api/todos/:id` | 取得單一待辦事項 |
| PATCH | `/api/todos/:id` | 更新待辦事項 |
| DELETE | `/api/todos/:id` | 刪除待辦事項 |
| GET | `/api/health` | 健康檢查 |
```

---

## docs/context/ 最終更新

交付前必須更新 `docs/context/` 中的開發紀錄。

### 更新 `docs/context/progress.md`
```markdown
# 開發進度

## [功能名稱] — 已完成
- 版本號：vX.Y.Z
- 完成日期：YYYY-MM-DD
- Phase 1 需求分析：完成
- Phase 2 技術設計：完成
- Phase 3 環境掃描與驗證：完成
- Phase 4 後端開發：完成
- Phase 5 前端開發：完成
- Phase 6 測試：完成（N 個測試全部通過）
- Phase 7 審查：通過（16 項自動化檢查全部 PASS）
- Phase 8 交付：完成
```

### 更新 `docs/context/decisions.md`（如有重要技術決策）
```markdown
## 決策記錄
- [日期] 選擇 X 而非 Y，原因：...
- [日期] 使用 Z 模式處理 W，原因：...
- [日期] 部署模式選擇 SSR/SSG/ISR，原因：...
- [日期] 資料庫遷移策略：分步遷移，原因：...
```

---

## Phase 總覽表

| Phase | 名稱 | 執行者 | 主要產出 | 通過條件 |
|-------|------|--------|---------|---------|
| 1 | 需求分析 | orchestrator | `docs/design/feature-spec.md` | 需求明確、驗收標準已定義 |
| 2 | 技術設計 | architect | `docs/design/architecture.md` | 架構設計完成、技術選型確定 |
| 3 | 環境掃描與驗證 | orchestrator | 已驗證的專案環境 + 同步的 `AGENTS.md` | 技術棧已偵測、AGENTS.md 已同步、npm run dev OK |
| 4 | 後端開發 | backend-dev | `server/api/**/*.ts` | API 可回應、Zod 驗證、正確狀態碼 |
| 5 | 前端開發 | frontend-dev | `app/**/*.vue`, `app/composables/**/*.ts` | SSR 安全、型別通過、錯誤處理完整 |
| 6 | 測試 | tester | `tests/**/*.test.ts` | 測試數量達標、全部通過 |
| 7 | 審查 | reviewer | 審查報告 | PASS（0 P0, <=3 P1, 16 項自動化檢查通過） |
| 8 | 交付 | orchestrator | 交付報告 | typecheck + test + build + dev server 全部通過 |

---

## Post-delivery 檢查清單

交付報告產出後，orchestrator 必須確認以下事項：

### 驗證與報告
- [ ] 最終驗證五項已執行（typecheck, test, build, dev server, lint）
- [ ] 步驟 1~4 全部 PASS
- [ ] 交付報告已產出且包含所有必要章節
- [ ] 檔案清單完整（對照各 phase 的產出）

### 部署準備
- [ ] 部署模式已確定並記載（SSR / SSG / ISR / CSR）
- [ ] 環境變數清單已更新至 `.env.example`
- [ ] 資料庫遷移策略已確認（如適用）
- [ ] 健康檢查端點已建立（如適用）
- [ ] 回滾程序已規劃

### 文件更新
- [ ] `docs/context/progress.md` 已更新
- [ ] `docs/context/decisions.md` 已更新（如有重要決策）
- [ ] API 文件摘要已列出所有 endpoints
- [ ] 啟動方式已驗證（使用者可依指示啟動）

### 品質確認
- [ ] 所有新增/修改檔案已確認可正常運作
- [ ] 已知限制已記錄
- [ ] P2 改善建議已記錄於「已知限制」作為後續參考
- [ ] 版本號已更新（package.json + git tag）

### 交付
- [ ] 向使用者回報開發完成，附上交付報告

---

## 交付失敗處理

如果最終驗證有任一項 FAIL：

1. **TypeScript FAIL**：
   - 記錄錯誤類型和數量
   - 指派 frontend-dev 或 backend-dev 修正（依錯誤位置）
   - 修正後重新執行 `npx nuxi typecheck`

2. **測試 FAIL**：
   - 記錄失敗的測試名稱和錯誤訊息
   - 指派 tester agent 修正
   - 修正後重新執行 `npx vitest run`

3. **建置 FAIL**：
   - 記錄建置錯誤訊息
   - 區分是型別錯誤、模組解析錯誤、還是設定錯誤
   - 指派對應 agent 修正
   - 修正後重新執行 `npx nuxi build`

4. **開發伺服器 FAIL**：
   - 記錄啟動錯誤或 HTTP 回應碼
   - 檢查 `nuxt.config.ts` 設定
   - 檢查 Prisma client 是否已 generate
   - 檢查環境變數是否正確設定
   - 指派對應 agent 修正

5. **Lint FAIL**：
   - 記錄 lint 錯誤數量和位置
   - 指派對應 agent 修正（多數 lint 錯誤可自動修正：`npx eslint --fix`）
   - 修正後重新執行 lint 檢查

6. **最多重試 2 次**，第 3 次仍 FAIL 則：
   - 產出「部分完成報告」，列出已完成和未完成的部分
   - Escalate 給使用者，說明失敗原因和建議的手動修正步驟
   - 記錄失敗原因至 `docs/context/decisions.md` 供後續參考
