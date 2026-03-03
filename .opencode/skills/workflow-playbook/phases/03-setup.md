# Phase 3：專案環境掃描與驗證

## 執行者
orchestrator（直接執行 Bash 指令）

## 輸入
- `docs/design/architecture.md`（Phase 2 的產出）
- `AGENTS.md`（專案規範）
- 使用者提供的現有專案環境（已包含 `package.json`、`nuxt.config.ts` 等基礎設定）

## 目標
掃描使用者提供的現有 Nuxt 3 專案環境，偵測技術棧版本，同步更新 `AGENTS.md`，驗證環境可正常運行，並補齊缺失的配置。專案必須通過 `npm run dev` 與 `nuxi typecheck` 才能進入下一階段。

---

## 核心原則

> **本階段不建立專案，而是掃描並驗證使用者提供的現有專案環境。**
> 使用者會手動建立專案或複製現成的專案模板來開始開發，Phase 3 的職責是理解現有環境、同步技術棧資訊、驗證環境可用性、並補齊缺失配置。

---

## 環境前置檢查

在開始掃描之前，必須先確認開發環境：

### 3.0.1 Node.js 版本檢查

```bash
node --version
```

- **最低要求**：Node.js **20.19.0**
- 建議版本：Node.js 22.x LTS
- 若版本過舊，需先升級 Node.js

> **重要**：Nuxt 3.17+ 及其相依套件（如 `chokidar@5`、`readdirp@5`）要求 Node.js >= 20.19.0。
> 使用舊版 Node.js 會導致 `npm install` 失敗或執行時錯誤。

### 3.0.2 npm 版本檢查

```bash
npm --version
```

- **最低要求**：npm **10.0.0**
- 建議版本：npm 10.8+ 或以上

### 3.0.3 Windows 特殊注意事項

在 Windows 環境開發時，需注意以下問題：

| 問題 | 說明 | 解決方式 |
|------|------|----------|
| 路徑長度限制 | Windows 預設最大路徑長度為 260 字元，`node_modules` 巢狀結構可能超出 | 啟用長路徑支援：`git config --system core.longpaths true`，或在群組原則中啟用 Win32 長路徑 |
| 換行符號（CRLF vs LF） | Windows 使用 `\r\n`，Linux/Mac 使用 `\n`，可能導致 Git 差異或 ESLint 問題 | 設定 `git config core.autocrlf input`，並在 `.gitattributes` 中指定 `* text=auto eol=lf` |
| PowerShell 執行原則 | PowerShell 可能會阻擋 npm scripts 的執行 | 使用 Git Bash 或 WSL 作為預設終端機 |
| 檔案監控效能 | Windows 的檔案系統監控（fs.watch）效能較差，HMR 可能較慢 | 在 `nuxt.config.ts` 的 `vite` 區段設定 `server.watch.usePolling: true`（僅在 HMR 不靈敏時啟用） |

---

## 步驟

### 3.1 掃描現有專案環境

讀取專案中的關鍵設定檔，全面了解現有專案的技術棧和配置狀態。

#### 3.1.1 掃描 `package.json`

```bash
cat package.json
```

需要提取的資訊：
- 專案名稱（`name`）
- 模組類型（`type`，是否為 `"module"`）
- 所有 `dependencies` 和 `devDependencies` 的套件名稱與版本號
- `scripts` 區段定義的指令
- 是否已設定 `lint-staged` 區塊

#### 3.1.2 掃描 `nuxt.config.ts`

```bash
cat nuxt.config.ts
```

需要確認的項目：
- `compatibilityVersion`（是否啟用 Nuxt 4 相容模式）
- `compatibilityDate` 設定
- `modules` 陣列（已載入的 Nuxt 模組）
- `vite.plugins`（是否使用 `@tailwindcss/vite`）
- `css` 陣列（全域 CSS 進入點）
- `nitro.esbuild.options.target`（是否為 `'esnext'`，Prisma 6 所需）
- `devtools` 設定

#### 3.1.3 掃描 `tsconfig.json`

```bash
cat tsconfig.json
```

需要確認：
- 是否繼承自 `.nuxt/tsconfig.json`（`"extends": "./.nuxt/tsconfig.json"`）
- 是否有額外的 `compilerOptions` 設定

#### 3.1.4 掃描 Prisma 設定（如存在）

```bash
# 檢查 Prisma schema 是否存在
if [ -f prisma/schema.prisma ]; then
  cat prisma/schema.prisma
else
  echo "Prisma schema 不存在"
fi
```

需要確認：
- `generator client` 的 `provider`（是 `prisma-client` 還是舊版的 `prisma-client-js`）
- `output` 路徑設定
- `datasource` 的 `provider`（SQLite / PostgreSQL / MySQL）
- 已定義的 Model

#### 3.1.5 掃描 Prisma 配置檔（如存在）

```bash
if [ -f prisma.config.ts ]; then
  cat prisma.config.ts
else
  echo "prisma.config.ts 不存在"
fi
```

#### 3.1.6 掃描目錄結構

```bash
# 列出專案頂層目錄結構
ls -la

# 列出 app/ 目錄結構（如存在）
if [ -d app ]; then
  find app -type f -name "*.vue" -o -name "*.ts" -o -name "*.css" | head -50
else
  echo "app/ 目錄不存在"
fi

# 列出 server/ 目錄結構（如存在）
if [ -d server ]; then
  find server -type f -name "*.ts" | head -50
else
  echo "server/ 目錄不存在"
fi

# 列出 types/ 目錄結構（如存在）
if [ -d types ]; then
  ls types/
else
  echo "types/ 目錄不存在"
fi
```

#### 3.1.7 掃描測試設定（如存在）

```bash
if [ -f vitest.config.ts ]; then
  cat vitest.config.ts
else
  echo "vitest.config.ts 不存在"
fi
```

#### 3.1.8 掃描 Lint 設定

```bash
# 偵測 ESLint 設定檔
for f in eslint.config.js eslint.config.mjs eslint.config.cjs eslint.config.ts .eslintrc .eslintrc.js .eslintrc.json .eslintrc.yml; do
  if [ -f "$f" ]; then
    echo "偵測到 ESLint 設定檔：$f"
    cat "$f"
  fi
done

# 偵測 Prettier 設定檔
for f in .prettierrc .prettierrc.js .prettierrc.json .prettierrc.yml .prettierrc.yaml .prettierrc.toml prettier.config.js prettier.config.mjs prettier.config.cjs; do
  if [ -f "$f" ]; then
    echo "偵測到 Prettier 設定檔：$f"
    cat "$f"
  fi
done

# 偵測 .prettierignore
if [ -f .prettierignore ]; then
  echo "偵測到 .prettierignore"
fi

# 從 package.json 檢查相關套件
node -e "const p=require('./package.json'); console.log('eslint:', p.devDependencies?.eslint || '未安裝')"
node -e "const p=require('./package.json'); console.log('prettier:', p.devDependencies?.prettier || '未安裝')"
node -e "const p=require('./package.json'); console.log('@nuxt/eslint:', p.devDependencies?.['@nuxt/eslint'] || '未安裝')"
```

需要確認的項目：
- ESLint 設定檔是否存在及格式（flat config vs legacy）
- Prettier 設定檔是否存在
- ESLint 和 Prettier 是否已安裝為 devDependencies
- 是否使用 `@nuxt/eslint` 模組（Nuxt 官方推薦）

---

### 3.2 偵測技術棧版本

根據掃描結果，解析各核心套件的確切版本號。

```bash
# 從 package.json 提取核心套件版本
echo "=== 核心框架 ==="
node -e "const p=require('./package.json'); console.log('nuxt:', p.dependencies?.nuxt || p.devDependencies?.nuxt || '未安裝')"
node -e "const p=require('./package.json'); console.log('vue:', p.dependencies?.vue || p.devDependencies?.vue || '未安裝')"

echo "=== TypeScript ==="
node -e "const p=require('./package.json'); console.log('typescript:', p.devDependencies?.typescript || p.dependencies?.typescript || '未安裝')"

echo "=== CSS 框架 ==="
node -e "const p=require('./package.json'); console.log('tailwindcss:', p.devDependencies?.tailwindcss || p.dependencies?.tailwindcss || '未安裝')"
node -e "const p=require('./package.json'); console.log('@tailwindcss/vite:', p.devDependencies?.['@tailwindcss/vite'] || '未安裝')"
node -e "const p=require('./package.json'); console.log('@nuxtjs/tailwindcss:', p.devDependencies?.['@nuxtjs/tailwindcss'] || p.dependencies?.['@nuxtjs/tailwindcss'] || '未安裝')"

echo "=== ORM ==="
node -e "const p=require('./package.json'); console.log('prisma:', p.devDependencies?.prisma || p.dependencies?.prisma || '未安裝')"
node -e "const p=require('./package.json'); console.log('@prisma/client:', p.devDependencies?.['@prisma/client'] || p.dependencies?.['@prisma/client'] || '未安裝')"

echo "=== 狀態管理 ==="
node -e "const p=require('./package.json'); console.log('pinia:', p.dependencies?.pinia || '未安裝')"
node -e "const p=require('./package.json'); console.log('@pinia/nuxt:', p.dependencies?.['@pinia/nuxt'] || p.devDependencies?.['@pinia/nuxt'] || '未安裝')"

echo "=== 測試 ==="
node -e "const p=require('./package.json'); console.log('vitest:', p.devDependencies?.vitest || '未安裝')"
node -e "const p=require('./package.json'); console.log('@nuxt/test-utils:', p.devDependencies?.['@nuxt/test-utils'] || '未安裝')"
node -e "const p=require('./package.json'); console.log('@vue/test-utils:', p.devDependencies?.['@vue/test-utils'] || '未安裝')"

echo "=== 驗證 ==="
node -e "const p=require('./package.json'); console.log('zod:', p.dependencies?.zod || p.devDependencies?.zod || '未安裝')"

echo "=== Git Hooks ==="
node -e "const p=require('./package.json'); console.log('husky:', p.devDependencies?.husky || '未安裝')"
node -e "const p=require('./package.json'); console.log('lint-staged:', p.devDependencies?.['lint-staged'] || '未安裝')"
```

如果已安裝 `node_modules`，也可以檢查實際安裝的版本：

```bash
# 檢查實際安裝版本（僅在 node_modules 存在時有效）
if [ -d node_modules ]; then
  npx nuxt --version 2>/dev/null || echo "nuxt CLI 不可用"
  npx tsc --version 2>/dev/null || echo "tsc 不可用"
  npx prisma --version 2>/dev/null || echo "prisma 不可用"
fi
```

---

### 3.2.1 版本相容性檢查

根據步驟 3.2 偵測到的版本資訊，與 `AGENTS.md` 中定義的技術棧進行比對。若發現版本不符，依以下流程處理：

#### 判定規則

| 不符類型 | 說明 | 處理方式 |
|----------|------|----------|
| 主版本不符（如 AGENTS.md 寫 Nuxt 3.x 但實際為 2.x） | 重大不相容，可能導致整個 playbook 不適用 | **中止流程**，回報使用者，建議升級專案或調整 AGENTS.md 規範 |
| 次版本落後（如 AGENTS.md 寫 3.14+ 但實際為 3.12） | 可能缺少部分功能但大致相容 | **警告並記錄**，在 `docs/context/decisions.md` 記錄版本差異及可能影響，繼續流程 |
| 套件缺失（如 AGENTS.md 提及 Prisma 但專案未安裝） | 需要安裝 | **自動安裝**缺失的核心套件（如 `npm install prisma`），記錄於 progress.md |
| 額外套件（如專案有 AGENTS.md 未提及的套件） | 不影響流程 | **記錄**於 AGENTS.md 的技術棧區段（步驟 3.3） |

#### 執行方式

```bash
# 比對 AGENTS.md 技術棧與實際版本
echo "=== 版本相容性檢查 ==="

# 1. 檢查 Nuxt 主版本
NUXT_VER=$(node -e "const p=require('./package.json'); const v=p.dependencies?.nuxt||p.devDependencies?.nuxt||''; console.log(v.replace(/[\^~]/,''))")
echo "Nuxt 版本：$NUXT_VER"

# 2. 檢查必要套件是否安裝
for pkg in nuxt vue typescript tailwindcss prisma vitest zod; do
  INSTALLED=$(node -e "const p=require('./package.json'); console.log((p.dependencies?.['$pkg']||p.devDependencies?.['$pkg'])?'已安裝':'未安裝')")
  echo "$pkg: $INSTALLED"
done
```

#### 不符時的記錄格式

在 `docs/context/decisions.md` 中記錄：

```markdown
## 版本相容性決策

| 項目 | AGENTS.md 要求 | 實際版本 | 決策 | 影響 |
|------|---------------|---------|------|------|
| Nuxt | 3.14+ | 3.12.0 | 繼續（次版本差異） | 部分 Nuxt 4 相容功能可能不可用 |
| Prisma | 必要 | 未安裝 | 自動安裝 | 需執行 npm install prisma |
```

---

### 3.3 更新 AGENTS.md 技術棧區段

根據步驟 3.2 偵測到的版本資訊，同步更新 `AGENTS.md` 中的技術棧定義。

#### 更新規則

1. **讀取現有 `AGENTS.md`**：先讀取完整檔案內容
2. **定位技術棧區段**：找到 `## 技術棧` 區段
3. **依據偵測結果更新版本號**：將每個套件的版本號更新為實際偵測到的值
4. **新增偵測到但未列出的技術**：如果專案使用了 `AGENTS.md` 中未提及的重要技術，新增之
5. **標記未安裝的技術**：如果 `AGENTS.md` 列出的技術在專案中未安裝，加上註解或移除

#### 更新範例

假設偵測到以下版本：
- Nuxt: ^3.16.0
- Vue: ^3.5.0
- TypeScript: ^5.8.0
- Tailwind CSS: ^4.0.0（使用 `@tailwindcss/vite`）
- Prisma: ^6.6.0（使用 SQLite 開發環境）
- Vitest: ^3.1.0
- Pinia: ^3.0.0

則 `AGENTS.md` 的技術棧區段應更新為：

```markdown
## 技術棧
- Nuxt 3.16+ / Vue 3.5+ / TypeScript 5.8+
- Tailwind CSS 4.x（@tailwindcss/vite）
- Prisma ORM 6.x（SQLite 開發環境）
- Pinia 3.x 狀態管理（@pinia/nuxt）
- Vitest 單元測試 + Playwright E2E 測試
- Zod 輸入驗證
```

#### 注意事項

- 版本號使用**主版本+次版本**格式（如 `3.16+`），不寫完整的 semver 範圍
- 括號中標註關鍵的配置方式（如 `@tailwindcss/vite` 而非 `@nuxtjs/tailwindcss`）
- 如果專案有其他未在預設模板中列出的重要技術（如 `@nuxt/image`、`@vueuse/nuxt`），也應加入
- **禁止**更新 `AGENTS.md` 中技術棧以外的區段（如開發規範、SSR 安全規則等），除非偵測結果明確顯示需要

---

### 3.4 驗證環境可運行

確保現有專案環境可以正常運行。

#### 3.4.1 安裝依賴（如尚未安裝）

```bash
# 檢查 node_modules 是否存在
if [ ! -d node_modules ]; then
  echo "node_modules 不存在，執行 npm install..."
  npm install
fi
```

若遇到依賴衝突，使用：
```bash
npm install --legacy-peer-deps
```

#### 3.4.2 產生必要的型別定義

```bash
# 產生 Nuxt 型別定義（自動匯入和路徑解析所需）
npx nuxt prepare
```

#### 3.4.3 產生 Prisma Client（如有 Prisma）

```bash
if [ -f prisma/schema.prisma ]; then
  npx prisma generate
  echo "Prisma Client 已產生"
else
  echo "無 Prisma schema，跳過"
fi
```

#### 3.4.4 TypeScript 型別檢查

```bash
npx nuxi typecheck
```

- **通過條件**：0 errors
- **失敗處理**：記錄錯誤訊息，分析原因，嘗試修正設定問題（非業務邏輯問題）

#### 3.4.5 開發伺服器啟動驗證

```bash
# 啟動開發伺服器並短暫驗證
npx nuxt dev &
DEV_PID=$!
sleep 10

# 檢查伺服器是否正常運行
curl -s -o /dev/null -w "%{http_code}" http://localhost:3000 || echo "無法連線"

# 關閉開發伺服器
kill $DEV_PID 2>/dev/null || true
```

- **通過條件**：開發伺服器啟動後 10 秒內無 ERROR 輸出
- **失敗處理**：記錄錯誤訊息，檢查依賴安裝和設定檔

#### 3.4.6 資料庫相容性檢查

確認開發環境（SQLite）與生產環境的差異：

```bash
# 1. 檢查 architecture.md 中指定的目標資料庫
grep -i "database\|postgresql\|mysql\|sqlite" docs/design/architecture.md

# 2. 如果目標生產環境是 PostgreSQL/MySQL，記錄差異
```

##### SQLite vs PostgreSQL/MySQL 差異對照

| 功能 | SQLite | PostgreSQL/MySQL | 影響 |
|------|--------|------------------|------|
| ENUM 類型 | 不支援（用 String + Zod 驗證） | 原生支援 | Schema 設計需考慮 |
| CASCADE DELETE | 需手動啟用 `PRAGMA foreign_keys = ON` | 預設支援 | 測試時可能遺漏 |
| 並行寫入 | 單一寫入鎖 | 支援 MVCC | 壓力測試結果不同 |
| 日期函數 | 有限 | 豐富 | 避免使用 DB 層日期函數 |
| JSON 欄位 | 有限支援 | 原生支援 | 避免用 `Json` 類型 |
| 全文搜尋 | FTS5（需額外設定） | 原生 `tsvector` | 搜尋功能需另行處理 |

**處理方式**：
1. 在 `docs/context/decisions.md` 記錄目標生產資料庫
2. Prisma schema 只使用兩者共通的功能
3. 如需 DB 特定功能，在 architecture.md 標註相容性風險

---

### 3.5 補齊缺失配置

檢查專案是否缺少必要的配置檔案，若缺失則補齊。

#### 3.5.1 `.gitattributes` 補齊

```bash
if [ ! -f .gitattributes ]; then
  echo "建立 .gitattributes..."
  cat > .gitattributes << 'EOF'
* text=auto eol=lf
*.{png,jpg,jpeg,gif,webp,ico,svg} binary
*.{woff,woff2,ttf,eot} binary
EOF
  echo ".gitattributes 已建立"
else
  echo ".gitattributes 已存在，跳過"
fi
```

#### 3.5.2 `.gitignore` 補齊

```bash
if [ ! -f .gitignore ]; then
  echo "建立 .gitignore..."
  cat > .gitignore << 'EOF'
# 依賴
node_modules/

# Nuxt 產出
.nuxt/
.output/
dist/

# Prisma 產出
generated/

# 環境變數
.env
.env.*
!.env.example

# 資料庫（開發用 SQLite）
prisma/*.db
prisma/*.db-journal

# 系統檔案
.DS_Store
Thumbs.db

# IDE
.vscode/
.idea/

# 日誌
*.log
EOF
  echo ".gitignore 已建立"
else
  echo ".gitignore 已存在，檢查是否包含必要項目..."
  # 檢查關鍵排除項目
  for item in "node_modules" ".nuxt" ".output" "generated" ".env"; do
    if ! grep -q "$item" .gitignore; then
      echo "警告：.gitignore 缺少 $item，建議新增"
    fi
  done
fi
```

#### 3.5.3 `.env.example` 補齊

```bash
if [ ! -f .env.example ]; then
  echo "建立 .env.example..."
  cat > .env.example << 'EOF'
# 資料庫連線（開發環境使用 SQLite）
DATABASE_URL="file:./dev.db"

# 應用程式設定
NUXT_PUBLIC_APP_NAME="My App"

# 以下為正式環境設定（開發時無需填寫）
# NUXT_SESSION_SECRET="your-secret-here"
# NUXT_PUBLIC_API_BASE="https://api.example.com"
EOF
  echo ".env.example 已建立"
else
  echo ".env.example 已存在，跳過"
fi
```

#### 3.5.3.1 測試環境配置

建立 `.env.test`（測試專用環境變數）：

```env
DATABASE_URL="file:./test.db"
NODE_ENV="test"
```

在 `vitest.config.ts` 中載入：
```typescript
export default defineConfig({
  test: {
    env: {
      DATABASE_URL: 'file:./test.db',
    },
  },
})
```

將 `.env.test` 加入 `.gitignore`。

#### 3.5.4 目錄結構補齊

根據 Phase 2 架構設計文件中定義的目錄結構，檢查並補齊缺失的目錄。

```bash
# 檢查並建立必要目錄（僅建立不存在的）
for dir in "app/pages" "app/components" "app/composables" "app/layouts" "app/assets/css" \
           "server/api" "server/utils" "server/middleware" \
           "types" "docs/design" "docs/context" \
           "tests/unit" "tests/e2e"; do
  if [ ! -d "$dir" ]; then
    mkdir -p "$dir"
    echo "已建立目錄：$dir"
  fi
done
```

#### 3.5.5 CSS 進入點補齊（Tailwind CSS）

```bash
# 檢查 Tailwind CSS 進入點是否存在
if [ -f app/assets/css/main.css ]; then
  echo "CSS 進入點已存在"
  cat app/assets/css/main.css
else
  # 檢查 nuxt.config.ts 中的 css 設定，確認預期的 CSS 路徑
  echo "CSS 進入點不存在，可能需要建立"
  echo "請確認 nuxt.config.ts 中的 css 設定指向正確的檔案路徑"
fi
```

---

### 3.6 設定 Git Hooks（husky + lint-staged）

若專案尚未設定 husky + lint-staged，則設定之。

#### 3.6.1 檢查是否已設定

```bash
# 檢查 husky 是否已安裝和初始化
HUSKY_INSTALLED=$(node -e "const p=require('./package.json'); console.log(p.devDependencies?.husky ? 'yes' : 'no')")
HUSKY_DIR_EXISTS=$([ -d .husky ] && echo "yes" || echo "no")
LINT_STAGED_INSTALLED=$(node -e "const p=require('./package.json'); console.log(p.devDependencies?.['lint-staged'] ? 'yes' : 'no')")

echo "husky 已安裝: $HUSKY_INSTALLED"
echo ".husky 目錄存在: $HUSKY_DIR_EXISTS"
echo "lint-staged 已安裝: $LINT_STAGED_INSTALLED"
```

#### 3.6.2 安裝並初始化（如尚未設定）

```bash
# 安裝依賴（如果尚未安裝）
if [ "$HUSKY_INSTALLED" = "no" ] || [ "$LINT_STAGED_INSTALLED" = "no" ]; then
  npm install -D husky lint-staged
fi

# 初始化 husky（如果 .husky 目錄不存在）
if [ ! -d .husky ]; then
  npx husky init
fi
```

#### 3.6.3 設定 pre-commit hook

```bash
# 建立或更新 .husky/pre-commit
cat > .husky/pre-commit << 'EOF'
npx lint-staged
EOF
```

#### 3.6.4 設定 lint-staged（如 `package.json` 中尚無設定）

檢查 `package.json` 中是否已有 `lint-staged` 設定區塊。若無，新增以下設定：

```json
{
  "lint-staged": {
    "*.{ts,vue}": [
      "eslint --fix",
      "prettier --write"
    ],
    "*.{json,md,css}": [
      "prettier --write"
    ]
  }
}
```

#### 3.6.5 驗證 hook 是否生效

```bash
# 檢查 .husky/pre-commit 是否存在且內容正確
if [ -f .husky/pre-commit ]; then
  cat .husky/pre-commit
  echo "pre-commit hook 已設定"
else
  echo "警告：pre-commit hook 不存在"
fi
```

> **注意事項：**
> - husky v9+ 使用新的設定方式，`.husky/pre-commit` 直接是 shell script，不再使用 `husky add`。
> - 如果 CI 環境中不需要 git hooks，可設定 `HUSKY=0` 環境變數來停用。
> - Windows 環境下 Git Bash 通常能正常執行 husky hooks；若使用 PowerShell 可能需要額外配置。

---

## 掃描結果紀錄模板

完成掃描後，將結果記錄於 `docs/context/progress.md` 中：

```markdown
## Phase 3 — 環境掃描與驗證

### 偵測到的技術棧
| 技術 | 版本 | 備註 |
|------|------|------|
| Nuxt | X.X.X | compatibilityVersion: 4 |
| Vue | X.X.X | — |
| TypeScript | X.X.X | strict mode |
| Tailwind CSS | X.X.X | @tailwindcss/vite |
| Prisma | X.X.X | SQLite 開發環境 |
| Pinia | X.X.X | @pinia/nuxt |
| Vitest | X.X.X | — |
| Zod | X.X.X | — |

### AGENTS.md 更新狀態
- [x] 技術棧區段已同步更新

### 補齊的配置
- [x/空] .gitattributes
- [x/空] .gitignore
- [x/空] .env.example
- [x/空] 目錄結構
- [x/空] husky + lint-staged

### 驗證結果
- [x/空] npm install 成功
- [x/空] npx nuxt prepare 成功
- [x/空] npx nuxi typecheck 通過
- [x/空] npm run dev 啟動正常
```

---

## CI/CD 環境建置考量

若專案需要在 CI/CD 管線中建置，需注意以下要點：

### 環境變數管理

```yaml
# GitHub Actions 範例片段
env:
  DATABASE_URL: "file:./dev.db"
  NODE_ENV: production
```

- **絕對不要**在版本控制中存放 `.env` 檔案。
- 使用 CI/CD 平台的 Secrets 功能管理敏感環境變數（如 API Key、資料庫密碼）。
- 在 CI 環境中，`DATABASE_URL` 應指向測試用資料庫，而非正式環境。

### CI 安裝優化

```bash
# CI 環境使用 npm ci 取代 npm install
# npm ci 會嚴格依照 package-lock.json 安裝，速度更快且結果可重現
npm ci
```

### 建置指令順序

```bash
# 1. 安裝依賴
npm ci

# 2. 產生 Prisma Client
npx prisma generate

# 3. 執行型別檢查
npx nuxi typecheck

# 4. 執行測試
npx vitest run

# 5. 建置正式版本
npm run build
```

---

## 疑難排解表

| 錯誤訊息 | 原因 | 修復方式 |
|----------|------|----------|
| `ERESOLVE unable to resolve dependency tree` | 相依套件版本衝突（Vue 生態系常見） | 執行 `npm install --legacy-peer-deps` |
| `Cannot find module '@tailwindcss/vite'` | 使用了 `@nuxtjs/tailwindcss`，或未安裝套件 | 在 devDependencies 中使用 `@tailwindcss/vite`，並在 nuxt.config.ts 中匯入 |
| `tailwind.config.js not found` | Tailwind 4 不再使用 JS 設定檔 | 刪除任何 `tailwind.config.*` 檔案。使用 CSS 的 `@theme` 指令 |
| `TypeError: URL constructor` in Nitro/Prisma | Nitro 的 esbuild target 不是 `esnext` | 在 nuxt.config.ts 中加入 `nitro.esbuild.options.target: 'esnext'` |
| `Cannot find module 'generated/prisma'` | 匯入路徑錯誤，或 Generator 尚未執行 | 先執行 `npx prisma db push`；匯入路徑應為 `generated/prisma/client` |
| `prisma-client-js` generator error | Prisma 6 已更名 Generator | 在 schema.prisma 中改為 `prisma-client` |
| `~` 匯入解析到錯誤路徑 | Nuxt 4 相容模式將 `~` 改為指向 `app/` | 使用 `~~` 指向專案根目錄，`~` 僅用於 `app/` 目錄下的內容 |
| `ENOENT app.vue` | Nuxt 4 相容模式預期 `app/app.vue` | 將 `app.vue` 移入 `app/` 目錄 |
| `.nuxt/tsconfig.json not found` | `nuxt prepare` 尚未執行 | 先執行 `npx nuxt prepare` 再進行 typecheck |
| `EPERM` 或 `EACCES`（Windows） | 檔案被其他程序鎖定，或權限不足 | 關閉佔用檔案的程序（如 IDE 的檔案監控），以系統管理員身分執行終端機 |
| `ENAMETOOLONG`（Windows） | `node_modules` 路徑超過 260 字元限制 | 啟用 Windows 長路徑支援，或將專案放在較短的路徑下（如 `C:\dev\`） |
| `npm run dev` 啟動後 HMR 無反應 | Windows 檔案監控機制問題 | 在 `nuxt.config.ts` 的 `vite.server.watch` 中設定 `usePolling: true` |
| `ENOSPC: no space left on device` (Linux/CI) | inotify watcher 數量超出系統限制 | 執行 `echo fs.inotify.max_user_watches=524288 \| sudo tee -a /etc/sysctl.conf && sudo sysctl -p` |
| `npm warn deprecated` 大量警告 | 依賴的子套件已過時 | 這通常是安全的警告，可忽略。若需清除，執行 `npm audit fix` |

---

## 反模式一覽

| 反模式 | 為什麼會失敗 | 正確做法 |
|--------|-------------|----------|
| 忽略現有專案配置，從零建立所有設定檔 | 覆蓋使用者已有的配置，造成功能丟失 | 先掃描現有配置，僅補齊缺失項目 |
| 未更新 AGENTS.md 就進入後續 Phase | Agent 依據錯誤的技術棧資訊開發，產出不一致 | 偵測版本後立即同步 AGENTS.md |
| 搭配 Tailwind 4 使用 `@nuxtjs/tailwindcss` | 該模組不支援 Tailwind 4 | 使用 `@tailwindcss/vite` 外掛 |
| 建立 `tailwind.config.ts` | Tailwind 4 使用 CSS 優先設定 | 在 CSS 中使用 `@import "tailwindcss"` + `@theme` |
| 使用 `prisma-client-js` generator | Prisma 6 的破壞性變更 | 改用 `prisma-client` |
| 略過 `nitro.esbuild.target` 設定 | Prisma 6 的 `import.meta.url` 會失敗 | 設為 `'esnext'` |
| 在 SQLite 開發環境使用 `prisma migrate dev` | 對開發環境而言過於複雜 | 使用 `prisma db push` |
| 在 CI 中使用 `npm install` 取代 `npm ci` | 結果不可重現，速度較慢 | CI 環境一律使用 `npm ci` |
| 在 `.env` 中存放敏感資訊並 commit | 安全性風險 | 使用 `.env.example` 提供範本，`.env` 加入 `.gitignore` |
| 專案放在很深的目錄路徑（Windows） | `node_modules` 路徑超長 | 將專案放在磁碟根目錄附近（如 `C:\dev\my-app`） |
| 未驗證環境就進入下一 Phase | 環境問題延後到 Phase 4-7 才爆發，修正成本高 | 完成所有驗證步驟後才進入 Phase 4 |

---

## 完成檢查清單

- [ ] Node.js 版本 >= 20.19.0 已確認
- [ ] 現有 `package.json` 已掃描，所有依賴版本已記錄
- [ ] 現有 `nuxt.config.ts` 已掃描，關鍵設定已確認
- [ ] 現有 `tsconfig.json` 已掃描，繼承關係已確認
- [ ] 現有 `prisma/schema.prisma` 已掃描（如有），generator 和 datasource 已確認
- [ ] 技術棧版本已完整偵測（Nuxt、Vue、TypeScript、Tailwind、Prisma、Vitest 等）
- [ ] `AGENTS.md` 技術棧區段已根據偵測結果同步更新
- [ ] `.gitattributes` 存在（已補齊或已確認）
- [ ] `.gitignore` 存在且包含必要排除項目（已補齊或已確認）
- [ ] `.env.example` 存在（已補齊或已確認）
- [ ] husky + lint-staged 已設定（pre-commit hook 可正常運作）
- [ ] 架構文件中定義的所有目錄已存在（已補齊或已確認）
- [ ] `npm install` 執行成功，無錯誤
- [ ] `npx nuxt prepare` 執行成功
- [ ] `npx nuxi typecheck` 通過，無錯誤
- [ ] `npm run dev` 可正常啟動（短暫驗證後停止）
- [ ] 掃描結果已記錄於 `docs/context/progress.md`
