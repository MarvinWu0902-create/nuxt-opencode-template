# Phase 7：程式碼審查

## ⚡ 核心指令（必讀）

> 以下為本 Phase 最關鍵的規則，即使略讀也請務必記住這些要點：

1. **16 項自動化檢查必須全部執行並記錄結果**，不得跳過任何一項
2. **有任何 P0 問題一律 FAIL**，P1 累計超過 3 個也 FAIL
3. **每個問題必須附上 `[檔案路徑:行號]`** 和具體的建議修正方式，禁止捏造不存在的問題
4. **安全性檢查（XSS、SQL Injection、CSRF、敏感資訊洩漏）與功能檢查同等重要**，安全問題至少 P1，嚴重者 P0
5. **審查順序：P0 優先 → P1 → P2**，禁止只挑 P2 小問題而忽略致命問題
6. **必須確認 Phase 6 測試全部通過後才開始審查**，不得在有失敗測試時放行
7. **FAIL 時必須指定每個問題的修正指派對象**（backend-dev / frontend-dev / orchestrator）

---

## 執行者
reviewer agent

## 輸入
- 所有 `server/`、`app/`、`types/`、`tests/` 下的程式碼
- `AGENTS.md` 開發規範
- `docs/design/feature-spec.md` 驗收標準
- Phase 6 測試結果報告

---

## 嚴重等級定義

| 等級 | 代號 | 說明 | 處置 |
|------|------|------|------|
| 致命 (Fatal) | P0 | 安全漏洞、SSR 崩潰、資料損毀風險、注入攻擊 | **必須修正**，否則審查不通過 |
| 重大 (Major) | P1 | 違反 AGENTS.md 規範、缺少錯誤處理、型別不安全、效能瓶頸 | **強烈建議修正**，累計 >3 個則不通過 |
| 建議 (Minor) | P2 | 命名不一致、可讀性改善、效能小優化、程式碼風格 | 建議修正，不影響通過 |

---

## 自動化檢查（Reviewer 必須執行）

以下每項檢查，reviewer **必須**實際執行命令並記錄結果。不得跳過任何一項。

### 自動化檢查職責分工

> **重要架構決策**：16 項檢查分為兩個階段執行，解決 reviewer 無 Bash 權限的問題。

#### 階段一：Orchestrator 預執行（Phase 6→7 轉換時）

Orchestrator 在委派 reviewer 之前，先執行需要 Bash 的 4 項檢查，結果寫入 `docs/context/automated-checks.md`：

| # | 檢查 | 指令 | PASS 條件 |
|---|------|------|----------|
| 4 | Zod 驗證完整性 | 比對 `readBody` 和 `safeParse` 數量 | safeParse >= readBody |
| 5 | 依賴解析 | `npx nuxi typecheck 2>&1 \| grep "Cannot find module"` | 0 matches |
| 15 | 依賴漏洞 | `npm audit --production 2>&1 \| grep -E "critical\|high"` | 0 critical/high |
| 16 | 覆蓋率門檻 | `npx vitest run 2>&1 \| tail -20` | 所有 thresholds PASS |

Orchestrator 將結果寫入：
```markdown
# Automated Checks — Orchestrator 預執行結果
<!-- version: 1 | updated-by: orchestrator | timestamp: ... -->

## Check 4: Zod 驗證完整性
- readBody 數量：5
- safeParse 數量：5
- **結果：PASS**

## Check 5: 依賴解析
- `npx nuxi typecheck` 輸出：0 errors
- **結果：PASS**

## Check 15: 依賴漏洞
- `npm audit` 輸出：0 critical, 0 high, 2 moderate
- **結果：PASS**（moderate 不阻擋）

## Check 16: 覆蓋率門檻
- Lines: 85% (>= 80%) ✓
- Branches: 75% (>= 70%) ✓
- Functions: 88% (>= 80%) ✓
- Statements: 84% (>= 80%) ✓
- **結果：PASS**
```

#### Orchestrator 預審結果的處理規則

| Orchestrator 檢查結果 | Reviewer 行動 |
|----------------------|--------------|
| 4 項全部 PASS | 正常開始 12 項 Grep 檢查 |
| Check 5（typecheck）FAIL | **直接判定 FAIL** — 型別錯誤是 P0，不需要繼續審查 |
| Check 16（覆蓋率）FAIL | **直接判定 FAIL** — 覆蓋率不達標是 P1，需先修正 |
| Check 15（漏洞）FAIL（critical/high） | 記為 P0 問題，繼續完成其他檢查後判定 FAIL |
| Check 4（Zod）FAIL | 記為 P0 問題，繼續完成其他檢查後判定 FAIL |
| Check 15（漏洞）FAIL（moderate 以下） | 記為 P2，不影響 PASS/FAIL 判定 |

#### 階段二：Reviewer 執行（12 項 Grep/Read 檢查）

Reviewer 讀取 `docs/context/automated-checks.md` 獲取階段一結果，然後執行自己的 12 項檢查（均使用 Grep/Read/Glob，不需要 Bash）。

檢查 1-3, 6-14 的內容維持不變（見下方各檢查詳細說明）。

---

#### Grep 檢查的誤判處理

Grep 為啟發式檢查，可能產生誤判（false positive）。處理原則：

| 情境 | 處理方式 |
|------|---------|
| Grep 在**註解**中找到匹配 | 忽略（不計為問題） |
| Grep 在**測試檔案**中找到匹配 | 視情況忽略（測試中的 mock 不算生產程式碼問題） |
| Grep 在**型別定義**中找到匹配（如 `any`） | 需要驗證：讀取上下文確認是否為合理使用 |
| Grep 結果為 0 但**可能有遺漏** | 在報告中標註「啟發式檢查，0 matches（可能有 false negative）」 |

**原則**：每個 grep 結果都必須**讀取上下文**確認是否為真正問題，不得僅靠 grep 數量判定 PASS/FAIL。

### 檢查 1：TOCTOU 競態條件
```bash
# 搜尋 findUnique 後跟著 update/delete 的模式（可能有競態條件）
grep -rn "findUnique\|findFirst" server/ --include="*.ts" -l
# 然後對每個檔案確認是否先 find 再 update/delete（而非使用 transaction）
```
- **PASS 條件**：所有 find → update/delete 使用 `prisma.$transaction` 包裹，或使用 `update({ where })` 直接操作
- **FAIL 條件**：存在裸 findUnique → 後續用結果做 update/delete（TOCTOU 漏洞）
- **嚴重等級**：P0
- **原因**：高併發下可能導致資料不一致或操作錯誤，屬於資料完整性風險

### 檢查 2：SSR 安全
```bash
# 搜尋未保護的 window/document 存取
grep -rn "window\|document\." app/ --include="*.vue" --include="*.ts" | grep -v "onMounted\|import\.meta\.client\|\.d\.ts\|//"
```
> ⚠️ 此 grep 為啟發式檢查，結果仍需人工確認 window/document 存取確實位於 onMounted / import.meta.client 保護區塊內。

- **PASS 條件**：無輸出，或所有 match 都在 `onMounted` / `import.meta.client` 保護區塊中
- **FAIL 條件**：存在非保護的 window/document 存取
- **嚴重等級**：P0
- **原因**：在伺服器端渲染時存取瀏覽器 API 會導致 `ReferenceError`，造成 SSR 崩潰

### 檢查 3：any 型別
```bash
# 搜尋 any 型別使用
grep -rn ": any\|as any\|<any>" app/ server/ types/ --include="*.ts" --include="*.vue" | grep -v "node_modules\|\.d\.ts\|// eslint-disable"
```
- **PASS 條件**：無輸出
- **FAIL 條件**：存在 any 型別（除非有明確註解說明原因）
- **嚴重等級**：P1
- **原因**：`any` 會繞過 TypeScript 型別系統，失去編譯期型別安全保障

### 檢查 4：Zod 驗證完整性
```bash
# 列出所有 POST/PATCH/PUT handler
grep -rn "defineEventHandler" server/api/ --include="*.post.ts" --include="*.patch.ts" --include="*.put.ts" -l

# 對每個檔案檢查是否有 safeParse 或 parse
for f in $(grep -rl "defineEventHandler" server/api/ --include="*.post.ts" --include="*.patch.ts" --include="*.put.ts"); do
  echo "=== $f ==="
  grep -c "safeParse\|\.parse(" "$f"
done
```
- **PASS 條件**：每個寫入型 handler 都有 Zod safeParse/parse 呼叫
- **FAIL 條件**：存在沒有輸入驗證的寫入型 handler
- **嚴重等級**：P0
- **原因**：未經驗證的使用者輸入是注入攻擊和資料污染的首要入口

### 檢查 5：相依性解析
```bash
# 確認所有 import 的套件都已安裝
npx nuxi typecheck 2>&1 | grep "Cannot find module"
```
- **PASS 條件**：無 "Cannot find module" 錯誤
- **FAIL 條件**：有未安裝的相依套件
- **嚴重等級**：P0
- **原因**：缺少相依套件會導致建置失敗，無法部署

### 檢查 6：AGENTS.md 一致性
```bash
# 比對 AGENTS.md 中的技術棧 vs package.json 中的實際套件
# Reviewer 需手動確認以下項目一致：
# 1. AGENTS.md 提到的框架版本 vs package.json
# 2. AGENTS.md 提到的測試工具 vs package.json devDependencies
# 3. AGENTS.md 提到的 CSS 框架 vs package.json
cat AGENTS.md | grep -A 10 "技術棧"
cat package.json | grep -E "nuxt|vue|tailwind|vitest|prisma"
```
- **PASS 條件**：AGENTS.md 描述與 package.json 一致
- **FAIL 條件**：有不一致（例如 AGENTS.md 寫 Playwright 但未安裝）
- **嚴重等級**：P1
- **原因**：文件與實際程式碼不一致會誤導後續開發者，增加維護成本

### 檢查 7：XSS（跨站腳本攻擊）防護
```bash
# 搜尋使用 v-html 的地方（可能導致 XSS）
grep -rn "v-html" app/ --include="*.vue"

# 搜尋直接插入未經轉義的使用者輸入
grep -rn "innerHTML\|outerHTML\|document\.write" app/ --include="*.vue" --include="*.ts"

# 搜尋 server 端未經消毒的 HTML 輸出
grep -rn "setResponseHeader.*text/html" server/ --include="*.ts"
```
- **PASS 條件**：無 `v-html` 使用，或所有 `v-html` 的內容皆經過 DOMPurify 或同等消毒處理；無直接操作 innerHTML
- **FAIL 條件**：存在未消毒的 `v-html` 或直接 innerHTML 操作接受使用者輸入
- **嚴重等級**：P0
- **原因**：XSS 允許攻擊者在使用者瀏覽器中執行惡意腳本，竊取 Cookie、Session 或敏感資料

### 檢查 8：SQL Injection / NoSQL Injection 防護
```bash
# 搜尋原生 SQL 查詢（可能有注入風險）
grep -rn "\$queryRaw\|\$executeRaw\|\.query(" server/ --include="*.ts"

# 搜尋字串拼接組成的查詢條件
grep -rn "where.*\`\$\{" server/ --include="*.ts"
grep -rn "where.*\+\s*req\|where.*\+\s*body\|where.*\+\s*query" server/ --include="*.ts"

# 確認所有 Prisma 查詢使用參數化查詢
grep -rn "\$queryRawUnsafe\|\$executeRawUnsafe" server/ --include="*.ts"
```
- **PASS 條件**：無原生 SQL 查詢，或所有原生查詢使用 `$queryRaw` 搭配模板字面值（Prisma 自動參數化）；無 `$queryRawUnsafe` / `$executeRawUnsafe`
- **FAIL 條件**：存在字串拼接的 SQL 查詢或使用 `Unsafe` 系列方法接受使用者輸入
- **嚴重等級**：P0
- **原因**：SQL Injection 可讓攻擊者任意讀取、修改、刪除資料庫內容

### 檢查 9：CSRF（跨站請求偽造）防護
```bash
# 檢查是否有設定 CSRF 防護中介層
grep -rn "csrf\|CSRF\|xsrf\|XSRF" server/ nuxt.config.ts --include="*.ts" -l

# 檢查 Cookie 設定是否使用 SameSite 屬性
grep -rn "sameSite\|SameSite\|samesite" server/ --include="*.ts"

# 檢查表單是否使用 CSRF Token
grep -rn "csrf" app/ --include="*.vue" --include="*.ts"
```
- **PASS 條件**：有 CSRF 防護機制（SameSite Cookie / CSRF Token / 驗證 Origin Header）；若為純 API 專案且使用 Bearer Token 認證，可豁免
- **FAIL 條件**：使用 Cookie 認證但無 CSRF 防護機制
- **嚴重等級**：P0（使用 Cookie 認證時）/ 不適用（使用 Bearer Token 時）
- **原因**：CSRF 允許攻擊者偽造已認證使用者的請求，執行未授權操作

### 檢查 10：console.log 清理
```bash
# 搜尋所有 console.log / console.warn / console.error / console.debug / console.info
grep -rn "console\.\(log\|warn\|error\|debug\|info\|trace\|dir\)" app/ server/ --include="*.ts" --include="*.vue" | grep -v "node_modules\|\.test\.\|\.spec\.\|tests/\|logger\.ts"
```
- **PASS 條件**：生產程式碼中無 `console.log`、`console.debug`、`console.dir`；允許有限的 `console.warn` / `console.error`（需有明確的錯誤處理用途並附上註解）
- **FAIL 條件**：存在除錯用的 `console.log` 或無意義的 console 輸出
- **嚴重等級**：P1
- **原因**：殘留的 console.log 會洩漏實作細節，影響效能，並在瀏覽器主控台產生雜訊

### 檢查 11：效能瓶頸偵測
```bash
# 搜尋 N+1 查詢模式（迴圈內執行資料庫查詢）
grep -rn "for\s*(\|forEach\|\.map(" server/ --include="*.ts" -l
# 對上述檔案進一步檢查迴圈內是否有 prisma 呼叫
for f in $(grep -rl "for\s*(\|forEach\|\.map(" server/ --include="*.ts"); do
  echo "=== $f ==="
  grep -n "prisma\.\|findMany\|findUnique\|findFirst\|create\|update\|delete" "$f"
done

# 搜尋缺少 select/include 的查詢（可能抓取過多欄位）
grep -rn "prisma\.\w\+\.findMany()" server/ --include="*.ts"

# 搜尋前端未使用 computed 或缺少 key 的 v-for
grep -rn "v-for" app/ --include="*.vue" | grep -v ":key"

# 搜尋未使用 lazy loading 的大型元件匯入
grep -rn "import.*from.*components" app/pages/ --include="*.vue" | grep -v "lazy\|defineAsyncComponent"

# 檢查是否有未設定快取的重複 API 呼叫
grep -rn "useFetch\|useAsyncData\|\$fetch" app/ --include="*.vue" --include="*.ts" | grep -v "key:\|getCachedData"
```
- **PASS 條件**：無 N+1 查詢；Prisma 查詢有適當的 `select` / `include`；`v-for` 都有 `:key`；大型元件使用 lazy loading
- **FAIL 條件（P1）**：存在 N+1 查詢、`v-for` 缺少 `:key`
- **FAIL 條件（P2）**：Prisma 查詢未使用 `select` 限制欄位、未使用 lazy loading
- **嚴重等級**：P1（N+1 查詢、缺少 key）/ P2（select 優化、lazy loading）
- **原因**：N+1 查詢在資料量增長時會導致回應時間指數級惡化；缺少 key 會導致 Vue 虛擬 DOM diff 效率低下

### 檢查 12：程式碼重複偵測
```bash
# 搜尋 server/ 下高度相似的錯誤處理模式
grep -rn "createError" server/ --include="*.ts" | awk -F: '{print $1}' | sort | uniq -c | sort -rn

# 搜尋重複的 Prisma 查詢模式（可能需要抽取為共用函式）
grep -rn "prisma\.\w\+\.\(findMany\|findUnique\|create\|update\|delete\)" server/ --include="*.ts" | awk -F: '{print $3}' | sort | uniq -c | sort -rn | head -10

# 搜尋 app/ 下重複的元件邏輯
grep -rn "const.*=.*ref(\|const.*=.*computed(" app/ --include="*.vue" | awk -F: '{print $3}' | sort | uniq -c | sort -rn | head -10

# 搜尋重複的 API 路徑定義
grep -rn "useFetch\|\\$fetch" app/ --include="*.vue" --include="*.ts" | grep -o "'/api/[^']*'" | sort | uniq -c | sort -rn
```
- **PASS 條件**：無明顯的大段重複程式碼（3 行以上完全相同的邏輯）；API 路徑字串有集中管理或使用常數
- **FAIL 條件（P1）**：超過 3 處完全相同的業務邏輯程式碼未抽取為共用函式
- **FAIL 條件（P2）**：API 路徑字串散落各處、小段重複模式可優化
- **嚴重等級**：P1（大段重複）/ P2（小段重複、路徑管理）
- **原因**：程式碼重複增加維護成本，修改一處容易遺漏其他處，導致行為不一致

### 檢查 13：API 向後相容性驗證
```bash
# 列出所有 API endpoint 的路徑和方法
find server/api/ -name "*.ts" | sort

# 對比 docs/design/feature-spec.md 或 docs/design/architecture.md 中定義的 API 清單
cat docs/design/feature-spec.md 2>/dev/null | grep -A 5 "API\|endpoint\|路由"
cat docs/design/architecture.md 2>/dev/null | grep -A 5 "API\|endpoint\|路由"

# 檢查回應格式是否一致（統一使用包裝或統一不使用）
grep -rn "return\s\+" server/api/ --include="*.ts" | head -20

# 檢查是否有破壞性變更的跡象（欄位名稱變更、刪除欄位）
# 比較 types/ 中的 response type 與實際 API 回傳
grep -rn "export.*interface\|export.*type" types/ --include="*.ts"
```
- **PASS 條件**：API 路徑和方法與設計文件一致；回應格式在所有 endpoint 間保持一致；型別定義與實際回傳值吻合
- **FAIL 條件（P1）**：API 路徑或方法與設計文件不一致；回應格式不統一
- **FAIL 條件（P0）**：刪除或修改了既有 API 的欄位（破壞向後相容性）
- **嚴重等級**：P0（破壞性變更）/ P1（不一致）
- **原因**：API 向後相容性破壞會導致前端或第三方呼叫者立即出錯，是線上事故的常見成因

### 檢查 14：敏感資訊洩漏
```bash
# 搜尋硬編碼的密鑰、密碼、Token
grep -rn "password\s*=\s*['\"].*['\"]\|secret\s*=\s*['\"].*['\"]\|api_key\s*=\s*['\"].*['\"]\|token\s*=\s*['\"].*['\"]" server/ app/ --include="*.ts" --include="*.vue" | grep -v "\.test\.\|\.spec\.\|tests/\|\.env\|process\.env\|useRuntimeConfig"

# 搜尋 .env 檔案是否被 git 追蹤
git ls-files | grep "\.env"

# 搜尋錯誤回應中是否暴露內部實作細節
grep -rn "stack\|stackTrace\|e\.message\|err\.message" server/ --include="*.ts" | grep -v "\.test\.\|\.spec\."
```
- **PASS 條件**：無硬編碼的密鑰；`.env` 檔案未被 git 追蹤；錯誤回應不暴露堆疊追蹤
- **FAIL 條件**：存在硬編碼密鑰、`.env` 被追蹤、錯誤回應包含完整堆疊資訊
- **嚴重等級**：P0
- **原因**：密鑰洩漏可被直接利用；堆疊追蹤暴露內部架構，便於攻擊者找到更多漏洞

### 檢查 15：依賴漏洞掃描
```bash
# 掃描 production 依賴的已知安全漏洞
npm audit --production

# 若需要更詳細的 JSON 報告
npm audit --production --json
```
- **PASS 條件**：`npm audit --production` 回報 0 個 high 或 critical 等級的漏洞
- **FAIL 條件（P0）**：存在 critical 等級的已知漏洞
- **FAIL 條件（P1）**：存在 high 等級的已知漏洞
- **嚴重等級**：P0（critical 漏洞）/ P1（high 漏洞）
- **原因**：使用含有已知安全漏洞的第三方套件，等同於將已知的攻擊向量暴露在生產環境中。攻擊者可利用公開的 CVE 資訊直接發動攻擊

> **修正方式：**
> - 執行 `npm audit fix` 嘗試自動修復
> - 若自動修復失敗，檢查是否有可替代的套件，或手動升級至已修補的版本
> - 若漏洞無法立即修復（如等待上游修補），需在審查報告中記錄風險評估與暫時的緩解措施

### 檢查 16：覆蓋率門檻驗證
```bash
# 前置驗證：確認 vitest.config.ts 已設定覆蓋率門檻
grep -q "thresholds" vitest.config.ts || echo "⚠️ vitest.config.ts 未設定覆蓋率門檻"

# 執行測試並驗證覆蓋率門檻
npx vitest run

# 覆蓋率門檻定義於 vitest.config.ts 的 thresholds 設定
# 若覆蓋率未達標，上述指令會以非零退出碼結束
```
- **PASS 條件**：`npx vitest run` 成功完成，所有覆蓋率指標（lines、branches、functions、statements）均達到 `vitest.config.ts` 中定義的門檻
- **FAIL 條件**：任何覆蓋率指標低於門檻設定（預設：lines >= 80%, branches >= 70%, functions >= 80%, statements >= 80%）
- **嚴重等級**：P1
- **原因**：覆蓋率不足代表有相當比例的程式碼未經測試驗證，可能隱藏未被發現的 bug 或回歸問題

> **修正方式：**
> - 檢查覆蓋率報告（`./coverage/index.html`）找出未覆蓋的程式碼區段
> - 優先補齊關鍵業務邏輯和錯誤處理路徑的測試
> - 若特定檔案確實無法測試（如純設定檔），可在 `vitest.config.ts` 的 `coverage.exclude` 中排除

---

## 手動審查清單

### HTTP 狀態碼正確性
- [ ] GET 成功 → 200
- [ ] POST 建立成功 → 201
- [ ] PUT/PATCH 更新成功 → 200
- [ ] DELETE 刪除成功 → 200（或 204）
- [ ] 驗證失敗 → 400
- [ ] 未授權 → 401
- [ ] 禁止存取 → 403
- [ ] 資源不存在 → 404
- [ ] 伺服器錯誤 → 500

### Composable 錯誤處理
- [ ] 每個 mutation（create/update/delete）有 try-catch
- [ ] 每個 composable 暴露 `error` ref
- [ ] catch 中設定 error ref 值
- [ ] catch 中 re-throw 錯誤
- [ ] 非同步操作有 loading 狀態管理（`isLoading` ref）
- [ ] `finally` 區塊中重設 loading 狀態

### 元件型別安全
- [ ] 所有 `defineProps` 使用 TypeScript interface
- [ ] 所有 `defineEmits` 使用 typed tuple
- [ ] 無 `any` props
- [ ] Props down, emits up 模式正確
- [ ] Slot 型別正確定義（如有使用）

### 測試覆蓋
- [ ] 每個 API endpoint >= 3 個測試
- [ ] 每個 composable mutation >= 2 個測試
- [ ] 測試包含 error path，不只有 happy path
- [ ] 無 `.skip` 或 `.todo` 測試
- [ ] 邊界值測試（空字串、null、undefined、超長字串、負數等）

### 安全性審查
- [ ] 所有使用者輸入皆經過 Zod 驗證
- [ ] 無 `v-html` 使用，或已消毒
- [ ] 認證和授權邏輯正確（受保護的路由 / API）
- [ ] CORS 設定適當（非全開放 `*`）
- [ ] Rate limiting 考量（如適用）
- [ ] 檔案上傳（如有）限制大小和類型

### 效能審查
- [ ] 資料庫查詢使用適當的索引（檢查 `prisma/schema.prisma` 的 `@@index`）
- [ ] 列表查詢有分頁機制（`skip` / `take`）
- [ ] 圖片和靜態資源有適當的快取策略
- [ ] 無不必要的 `await`（可平行的查詢使用 `Promise.all`）
- [ ] `useFetch` / `useAsyncData` 有適當的 `key` 和快取設定

### 程式碼品質
- [ ] 函式長度合理（單一函式不超過 50 行）
- [ ] 嵌套層級合理（不超過 3 層）
- [ ] 變數和函式命名語義清晰
- [ ] 複雜邏輯有適當註解
- [ ] 無 dead code（未使用的 import、變數、函式）

---

## 審查報告模板

```markdown
# 程式碼審查報告

## 審查結果：[PASS / FAIL]
## 審查日期：YYYY-MM-DD

---

## 自動化檢查結果

| # | 檢查項目 | 結果 | 說明 |
|---|---------|------|------|
| 1 | TOCTOU 競態條件 | PASS/FAIL | [具體說明] |
| 2 | SSR 安全 | PASS/FAIL | [具體說明] |
| 3 | any 型別 | PASS/FAIL | [具體說明] |
| 4 | Zod 驗證完整性 | PASS/FAIL | [具體說明] |
| 5 | 相依性解析 | PASS/FAIL | [具體說明] |
| 6 | AGENTS.md 一致性 | PASS/FAIL | [具體說明] |
| 7 | XSS 防護 | PASS/FAIL | [具體說明] |
| 8 | SQL Injection 防護 | PASS/FAIL | [具體說明] |
| 9 | CSRF 防護 | PASS/FAIL/N/A | [具體說明] |
| 10 | console.log 清理 | PASS/FAIL | [具體說明] |
| 11 | 效能瓶頸偵測 | PASS/FAIL | [具體說明] |
| 12 | 程式碼重複偵測 | PASS/FAIL | [具體說明] |
| 13 | API 向後相容性 | PASS/FAIL | [具體說明] |
| 14 | 敏感資訊洩漏 | PASS/FAIL | [具體說明] |
| 15 | 依賴漏洞掃描 | PASS/FAIL | [具體說明] |
| 16 | 覆蓋率門檻驗證 | PASS/FAIL | [具體說明] |

---

## 問題清單

### P0 致命問題（N 個）
1. [檔案路徑:行號] 問題描述 → 建議修正方式

### P1 重大問題（N 個）
1. [檔案路徑:行號] 問題描述 → 建議修正方式

### P2 建議改善（N 個）
1. [檔案路徑:行號] 問題描述 → 建議修正方式

---

## 安全性摘要

| 攻擊向量 | 防護狀態 | 說明 |
|----------|---------|------|
| XSS | [已防護/未防護/不適用] | [具體說明] |
| SQL Injection | [已防護/未防護/不適用] | [具體說明] |
| CSRF | [已防護/未防護/不適用] | [具體說明] |
| 敏感資訊洩漏 | [已防護/未防護/不適用] | [具體說明] |
| TOCTOU | [已防護/未防護/不適用] | [具體說明] |

## 效能摘要

| 檢查項目 | 狀態 | 說明 |
|----------|------|------|
| N+1 查詢 | [無問題/有問題] | [具體說明] |
| 缺少分頁 | [無問題/有問題] | [具體說明] |
| 前端效能 | [無問題/有問題] | [具體說明] |
| 快取策略 | [已設定/未設定/不適用] | [具體說明] |

---

## 總結
- P0 致命問題：N 個
- P1 重大問題：N 個
- P2 建議改善：N 個
- 審查結論：[PASS — 可進入 Phase 8 / FAIL — 需要修正後重新審查]
```

---

## 範例報告：PASS

```markdown
# 程式碼審查報告

## 審查結果：PASS
## 審查日期：2025-03-15

---

## 自動化檢查結果

| # | 檢查項目 | 結果 | 說明 |
|---|---------|------|------|
| 1 | TOCTOU 競態條件 | PASS | server/api/todos/[id].patch.ts 使用 prisma.update({ where }) 直接操作 |
| 2 | SSR 安全 | PASS | 無未保護的 window/document 存取 |
| 3 | any 型別 | PASS | 無 any 型別使用 |
| 4 | Zod 驗證完整性 | PASS | 3 個寫入型 handler 皆有 safeParse |
| 5 | 相依性解析 | PASS | npx nuxi typecheck 無 module 錯誤 |
| 6 | AGENTS.md 一致性 | PASS | 技術棧描述與 package.json 一致 |
| 7 | XSS 防護 | PASS | 無 v-html 使用，所有輸出皆透過 Vue 模板自動轉義 |
| 8 | SQL Injection 防護 | PASS | 所有查詢使用 Prisma ORM 參數化查詢，無原生 SQL |
| 9 | CSRF 防護 | N/A | 本專案使用純 API Token 認證，無 Cookie Session |
| 10 | console.log 清理 | PASS | 生產程式碼中無 console.log，僅 server 有 1 處 console.error 用於關鍵錯誤紀錄 |
| 11 | 效能瓶頸偵測 | PASS | 無 N+1 查詢，所有 v-for 皆有 :key |
| 12 | 程式碼重複偵測 | PASS | 錯誤處理已抽取為 utils/apiError.ts 共用 |
| 13 | API 向後相容性 | PASS | API 路徑和回應格式與設計文件一致 |
| 14 | 敏感資訊洩漏 | PASS | 無硬編碼密鑰，.env 在 .gitignore 中 |
| 15 | 依賴漏洞掃描 | PASS | npm audit --production 回報 0 個 high/critical 漏洞 |
| 16 | 覆蓋率門檻驗證 | PASS | lines 85%, branches 75%, functions 82% — 全部達標 |

---

## 問題清單

### P0 致命問題（0 個）
無

### P1 重大問題（0 個）
無

### P2 建議改善（2 個）
1. [app/composables/useTodos.ts:15] `isLoading` ref 可以加入 `finally` 區塊確保重設 → 在 finally 中加入 `isLoading.value = false`
2. [app/components/TodoList.vue:8] 可以加入 `<Suspense>` fallback 改善載入體驗 → 加入 loading skeleton

---

## 安全性摘要

| 攻擊向量 | 防護狀態 | 說明 |
|----------|---------|------|
| XSS | 已防護 | Vue 模板自動轉義，無 v-html |
| SQL Injection | 已防護 | 全部使用 Prisma ORM |
| CSRF | 不適用 | 使用 API Token 認證 |
| 敏感資訊洩漏 | 已防護 | 環境變數管理，無硬編碼 |
| TOCTOU | 已防護 | 使用 update({ where }) 原子操作 |

## 效能摘要

| 檢查項目 | 狀態 | 說明 |
|----------|------|------|
| N+1 查詢 | 無問題 | 資料關聯使用 include 一次載入 |
| 缺少分頁 | 無問題 | findMany 使用 skip/take 分頁 |
| 前端效能 | 無問題 | v-for 皆有 key，無不必要的重渲染 |
| 快取策略 | 已設定 | useFetch 搭配 key 和 getCachedData |

---

## 總結
- P0 致命問題：0 個
- P1 重大問題：0 個
- P2 建議改善：2 個
- 審查結論：PASS — 可進入 Phase 8
```

---

## 範例報告：FAIL

```markdown
# 程式碼審查報告

## 審查結果：FAIL
## 審查日期：2025-03-15

---

## 自動化檢查結果

| # | 檢查項目 | 結果 | 說明 |
|---|---------|------|------|
| 1 | TOCTOU 競態條件 | FAIL | server/api/todos/[id].delete.ts:12 先 findUnique 再 delete，未使用 transaction |
| 2 | SSR 安全 | FAIL | app/composables/useAuth.ts:5 在 setup 頂層存取 localStorage |
| 3 | any 型別 | FAIL | server/api/todos/index.post.ts:8 使用 `as any` 繞過型別檢查 |
| 4 | Zod 驗證完整性 | FAIL | server/api/todos/index.post.ts 沒有 Zod 驗證 |
| 5 | 相依性解析 | PASS | 無 module 錯誤 |
| 6 | AGENTS.md 一致性 | FAIL | AGENTS.md 提到 Playwright 但 package.json 未安裝 |
| 7 | XSS 防護 | FAIL | app/components/CommentBox.vue:23 使用 v-html 顯示使用者留言，未消毒 |
| 8 | SQL Injection 防護 | PASS | 全部使用 Prisma ORM 參數化查詢 |
| 9 | CSRF 防護 | FAIL | 使用 Cookie Session 但未設定 SameSite 屬性 |
| 10 | console.log 清理 | FAIL | 發現 7 處 console.log 在 server/ 和 app/ 中 |
| 11 | 效能瓶頸偵測 | FAIL | server/api/todos/index.get.ts:15 迴圈內執行 N+1 查詢 |
| 12 | 程式碼重複偵測 | FAIL | 3 處 API handler 有完全相同的錯誤處理邏輯（各 8 行） |
| 13 | API 向後相容性 | PASS | API 與設計文件一致 |
| 14 | 敏感資訊洩漏 | FAIL | server/api/auth/login.post.ts:30 錯誤回應包含完整堆疊追蹤 |
| 15 | 依賴漏洞掃描 | PASS | npm audit --production 回報 0 個 high/critical 漏洞 |
| 16 | 覆蓋率門檻驗證 | FAIL | lines 65% (< 80%), branches 55% (< 70%) — 未達標 |

---

## 問題清單

### P0 致命問題（5 個）
1. [server/api/todos/[id].delete.ts:12] TOCTOU 競態條件：先 findUnique 再 delete，在高併發下可能刪除已不存在的記錄 → 使用 `prisma.todo.delete({ where: { id } })` 直接刪除，在 catch 中處理 NotFound
2. [app/composables/useAuth.ts:5] SSR 崩潰：`const token = localStorage.getItem('token')` 在 SSR 階段執行會拋出 `ReferenceError` → 移至 `onMounted` 或使用 `useCookie`
3. [server/api/todos/index.post.ts] 缺少 Zod 驗證：POST handler 直接使用 `readBody` 的結果，未經驗證 → 加入 `createTodoSchema.safeParse(body)` 並處理驗證錯誤
4. [app/components/CommentBox.vue:23] XSS 漏洞：使用 v-html 直接渲染使用者輸入的留言內容 → 移除 v-html 改用 `{{ }}` 文字插值，或引入 DOMPurify 消毒
5. [server/api/auth/login.post.ts:30] 敏感資訊洩漏：`createError({ message: error.message, stack: error.stack })` 將完整堆疊暴露給前端 → 回傳通用錯誤訊息，內部堆疊僅寫入 server log

### P1 重大問題（5 個）
1. [server/api/todos/index.post.ts:8] 使用 `as any` 繞過型別檢查 → 使用正確的 Zod infer 型別
2. [AGENTS.md] 提到 Playwright E2E 測試但未安裝 → 更新 AGENTS.md 或安裝 Playwright
3. [server/ 多處] 發現 7 處 console.log 除錯輸出 → 移除所有 console.log，改用結構化日誌記錄
4. [server/api/todos/index.get.ts:15] N+1 查詢：迴圈內對每個 todo 查詢 user 資訊 → 使用 `include: { user: true }` 一次載入
5. [server/api/ 多處] 3 個 handler 有完全相同的 8 行錯誤處理 → 抽取為 `server/utils/handleApiError.ts` 共用函式

### P2 建議改善（2 個）
1. [app/pages/index.vue:20] 可以抽取表單邏輯到 composable 提升可復用性
2. [server/middleware/] Cookie Session 建議加入 SameSite=Lax 屬性強化 CSRF 防護

---

## 安全性摘要

| 攻擊向量 | 防護狀態 | 說明 |
|----------|---------|------|
| XSS | 未防護 | CommentBox.vue 使用未消毒的 v-html |
| SQL Injection | 已防護 | 全部使用 Prisma ORM |
| CSRF | 未防護 | Cookie Session 未設定 SameSite |
| 敏感資訊洩漏 | 未防護 | 錯誤回應包含堆疊追蹤 |
| TOCTOU | 未防護 | delete handler 存在競態條件 |

## 效能摘要

| 檢查項目 | 狀態 | 說明 |
|----------|------|------|
| N+1 查詢 | 有問題 | todos/index.get.ts 迴圈內查詢 user |
| 缺少分頁 | 無問題 | findMany 有 skip/take |
| 前端效能 | 無問題 | v-for 皆有 key |
| 快取策略 | 未設定 | useFetch 未設定 key |

---

## 總結
- P0 致命問題：5 個
- P1 重大問題：5 個
- P2 建議改善：2 個
- 審查結論：FAIL — 5 個 P0 問題和 5 個 P1 問題必須修正後重新審查

## 修正指派
- P0 #1 (TOCTOU) → 指派 backend-dev agent 修正
- P0 #2 (SSR) → 指派 frontend-dev agent 修正
- P0 #3 (Zod) → 指派 backend-dev agent 修正
- P0 #4 (XSS) → 指派 frontend-dev agent 修正
- P0 #5 (敏感資訊洩漏) → 指派 backend-dev agent 修正
- P1 #1 (any) → 指派 backend-dev agent 修正
- P1 #2 (AGENTS.md) → 指派 orchestrator 修正
- P1 #3 (console.log) → 指派 backend-dev + frontend-dev agent 修正
- P1 #4 (N+1 查詢) → 指派 backend-dev agent 修正
- P1 #5 (程式碼重複) → 指派 backend-dev agent 修正
```

---

## Reviewer 的反模式（禁止事項）

| 反模式 | 為什麼危險 | 正確做法 |
|--------|-----------|---------|
| 憑空捏造不存在的問題 | 浪費修正時間，降低信任度 | 每個問題必須附上具體檔案路徑和行號 |
| 忽視致命問題放行 | 上線後出事故 | P0 問題一律不通過 |
| 不執行自動化檢查 | 遺漏機械性問題 | 16 項自動化檢查必須全部執行並記錄 |
| 只挑 P2 小問題 | 給人「有審查」的錯覺但沒抓到重點 | 從 P0 開始審，P0 → P1 → P2 |
| 報告不附修正建議 | 開發者不知道怎麼改 | 每個問題必須有具體的建議修正方式 |
| 審查通過但有未跑的測試 | 程式碼品質無法保證 | 確認 Phase 6 測試全部通過再審查 |
| 只關注功能忽略安全 | 安全漏洞上線後代價極高 | 安全性檢查（7-9、14-15）與功能檢查同等重要 |
| 忽略效能問題 | 開發環境正常但上線後承受不住流量 | N+1 查詢等效能問題必須在審查階段發現 |
| 不檢查 console.log | 洩漏除錯資訊到生產環境 | 生產程式碼禁止殘留除錯用 console 輸出 |

---

## 失敗處理流程

1. 審查 FAIL → 回傳問題清單給 orchestrator
2. Orchestrator 按問題分類指派給對應的 dev agent
3. Dev agent 修正後回報
4. Reviewer 重新審查（詳見下方「重新審查範圍」）
5. **最多重試 2 次**，第 3 次仍 FAIL 則 escalate 給使用者

### 重新審查範圍（Phase 7 FAIL 後）

> **核心原則**：修正後的重新審查**不是**完整重審，而是針對性檢查。

#### 必須執行的項目

| 項目 | 範圍 | 原因 |
|------|------|------|
| **修正的檔案** | 僅限 P0/P1 問題涉及的檔案 | 確認問題已正確修正 |
| **4 項 Bash 自動化檢查** | 全部重跑 | typecheck/coverage/audit/zod 可能受修正影響 |
| **安全性相關檢查 (7-9, 14)** | 如果原問題含安全性 | 安全性問題不可遺漏 |

#### 可跳過的項目

| 項目 | 條件 | 原因 |
|------|------|------|
| **未修改的檔案** | 首次審查已 PASS | 避免重複工作 |
| **P2 建議事項** | 非強制修正 | P2 不影響 PASS/FAIL |
| **效能檢查 (11)** | 除非原問題含效能 | 修正 P0/P1 通常不影響效能 |

#### 重新審查報告格式

```markdown
# 重新審查報告（第 N 次）

## 審查結果：PASS / FAIL
## 審查日期：YYYY-MM-DD

---

## 修正驗證

| 原問題 ID | 原問題描述 | 修正狀態 | 驗證結果 |
|-----------|-----------|---------|---------|
| P0 #1 | TOCTOU 競態條件 | 已修正 | ✅ 驗證通過 |
| P0 #2 | SSR 崩潰 | 已修正 | ✅ 驗證通過 |

## 自動化檢查（重跑）

| # | 檢查項目 | 結果 |
|---|---------|------|
| 4 | Zod 驗證完整性 | PASS |
| 5 | 依賴解析 | PASS |
| 15 | 依賴漏洞 | PASS |
| 16 | 覆蓋率門檻 | PASS |

## 結論

- 所有 P0/P1 問題已修正：是/否
- 審查結論：PASS / FAIL
```

---

## 輸出格式規範

- 審查報告必須使用上述 Markdown 模板
- 所有問題必須附上 `[檔案路徑:行號]` 定位資訊
- 自動化檢查結果必須列出實際執行的命令和輸出
- 安全性摘要和效能摘要必須填寫完整
- 最終結論必須是明確的 `PASS` 或 `FAIL`，不得含糊
- FAIL 時必須指定每個問題的修正指派對象
- 每個問題的修正建議必須是具體可操作的（包含程式碼片段或明確步驟）
