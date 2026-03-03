<!-- version: 1 | updated-by: orchestrator | phase: 0 | timestamp: YYYY-MM-DDTHH:MM:SSZ -->

# 檔案鎖定狀態

> 此檔案由 orchestrator 維護，用於 Phase 4/5 並行開發時防止衝突。

---

## 當前鎖定

| 檔案/目錄 | 鎖定者 | 鎖定原因 | 開始時間 | 解除條件 |
|-----------|--------|---------|---------|---------|
| `types/` | architect | Phase 2 凍結 | — | Phase 8 完成 |

---

## 鎖定規則

1. **types/** — 由 architect 在 Phase 2 完成後凍結，任何 agent 發現需要修改時必須：
   - 立即停止當前工作
   - 在 `issues.md` 記錄需要的變更
   - 通知 orchestrator 暫停並行
   - orchestrator 決定是否回滾到 checkpoint/phase-2

2. **server/** — Phase 4 期間由 backend-dev 鎖定
3. **app/** — Phase 5 期間由 frontend-dev 鎖定
4. **prisma/** — Phase 4 期間由 backend-dev 鎖定

---

## 衝突紀錄

（無）
