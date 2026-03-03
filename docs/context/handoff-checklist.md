<!-- version: 1 | updated-by: orchestrator | phase: 1 | timestamp: 2026-03-01T00:00:00Z -->

# Phase 間交接清單

> 每個 Phase 開始前，orchestrator 必須確認上一個 Phase 的產出完整。
> 此文件為 Phase 交接的 SSoT（Single Source of Truth）。

---

## Phase 1 → Phase 2 交接

**Phase 1 產出確認**：
- [ ] `docs/design/feature-spec.md` 存在
- [ ] 至少包含 1 個使用者故事
- [ ] 功能範圍（包含/不包含）已明確定義
- [ ] 驗收標準可對應到測試案例

**交接給**：architect agent

---

## Phase 2 → Phase 3 交接

**Phase 2 產出確認**：
- [ ] `docs/design/architecture.md` 存在且完整
- [ ] `types/` 目錄已有型別定義檔（至少 1 個 .ts 檔案）
- [ ] `prisma/schema.prisma` 已定義資料模型
- [ ] `AGENTS.md` 已同步更新（技術棧、路徑別名、API 格式）
- [ ] API 設計表格包含所有端點（Method、Path、Request、Response）

**交接給**：orchestrator（自行執行 Phase 3）

---

## Phase 3 → Phase 4 交接

**Phase 3 產出確認**：
- [ ] `npm run dev` 可正常啟動（10 秒內無 ERROR）
- [ ] `npx nuxi typecheck` 回報 0 errors
- [ ] `AGENTS.md` 技術棧版本與 `package.json` 一致
- [ ] Prisma Client 已產生（`generated/prisma/` 目錄存在）
- [ ] `docs/context/progress.md` 已更新為 Phase 4

**交接給**：backend-dev agent

**特別注意**：
- backend-dev 開始前必須**重新讀取** `AGENTS.md`（Phase 3 可能有更新）

---

## Phase 4 → Phase 5 交接

**Phase 4 產出確認**：
- [ ] 所有 `server/api/` 端點已實作
- [ ] 所有端點可通過 `curl` 測試並回傳預期結果
- [ ] `npx nuxi typecheck` 回報 0 errors
- [ ] `docs/context/completed-files.md` 已更新（後端區塊）
- [ ] Prisma seed 已執行（如有種子資料）

**API 端點交接清單**：
| 端點 | 狀態 | curl 測試結果 |
|------|------|--------------|
| GET /api/[resource] | ✅ 完成 | HTTP 200 |
| POST /api/[resource] | ✅ 完成 | HTTP 201 |
| ... | ... | ... |

**交接給**：frontend-dev agent

---

## Phase 5 → Phase 6 交接

**Phase 5 產出確認**：
- [ ] 所有頁面（`app/pages/`）已實作
- [ ] 所有元件（`app/components/`）已實作
- [ ] 所有 Composables（`app/composables/`）已實作
- [ ] `npx nuxi typecheck` 回報 0 errors
- [ ] 頁面可正常渲染（`curl http://localhost:3000/[page]` 回傳 HTML）
- [ ] `docs/context/completed-files.md` 已更新（前端區塊）

**交接給**：tester agent

---

## Phase 6 → Phase 7 交接

**Phase 6 產出確認**：
- [ ] `npx vitest run` 全部測試通過
- [ ] 覆蓋率達到門檻：
  - [ ] Lines >= 80%
  - [ ] Branches >= 70%
  - [ ] Functions >= 80%
  - [ ] Statements >= 80%
- [ ] 每個 API endpoint >= 3 個測試
- [ ] 每個 composable mutation >= 2 個測試
- [ ] 無 `.skip` 或 `.todo` 測試
- [ ] `docs/context/automated-checks.md` 已由 orchestrator 填寫

**交接給**：reviewer agent

**特別注意**：
- orchestrator 必須先執行 4 項 Bash 自動化檢查並記錄於 `automated-checks.md`
- reviewer 開始前必須讀取 `automated-checks.md`

---

## Phase 7 → Phase 8 交接

**Phase 7 產出確認**：
- [ ] 審查報告結論為 **PASS**
- [ ] P0 問題數量：0
- [ ] P1 問題數量：<= 3（或全部已修正）
- [ ] 所有安全性檢查通過
- [ ] `docs/context/issues.md` 已更新

**交接給**：orchestrator（自行執行 Phase 8）

---

## 交接失敗處理

當交接清單有任何項目未完成時：

1. **不得進入下一個 Phase**
2. 記錄缺失項目於 `docs/context/issues.md`
3. 回到上一個 Phase 補完
4. 重新執行交接檢查

```
交接檢查失敗
    ↓
哪些項目未完成？
    ↓
記錄於 issues.md
    ↓
回到 Phase N-1 補完
    ↓
重新執行 Phase N-1 → N 交接檢查
```
