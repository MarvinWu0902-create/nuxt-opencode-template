<!-- version: 1 | updated-by: orchestrator | phase: 0 | timestamp: YYYY-MM-DDTHH:MM:SSZ -->

# 自動化檢查結果

> 此檔案由 orchestrator 在 Phase 6→7 轉換時填寫，供 reviewer 讀取。

---

## 檢查時間

- **執行時間**：YYYY-MM-DD HH:MM:SS
- **執行者**：orchestrator

---

## 1. TypeScript 型別檢查

```bash
npx nuxi typecheck
```

**結果**：⏳ 待執行

**輸出**：
```
（待填寫）
```

---

## 2. 測試與覆蓋率

```bash
npx vitest run --coverage
```

**結果**：⏳ 待執行

**覆蓋率**：
| 指標 | 門檻 | 實際 | 狀態 |
|------|------|------|------|
| Lines | >= 80% | —% | — |
| Branches | >= 70% | —% | — |
| Functions | >= 80% | —% | — |
| Statements | >= 80% | —% | — |

---

## 3. npm audit 安全性檢查

```bash
npm audit --production
```

**結果**：⏳ 待執行

**漏洞統計**：
| 等級 | 數量 |
|------|------|
| Critical | — |
| High | — |
| Moderate | — |
| Low | — |

---

## 4. Zod 輸入驗證

```bash
# readBody 呼叫次數
grep -rn "readBody" server/api/ --include="*.ts" | wc -l

# safeParse 呼叫次數
grep -rn "safeParse" server/api/ --include="*.ts" | wc -l
```

**結果**：⏳ 待執行

| 指標 | 數量 |
|------|------|
| readBody 呼叫 | — |
| safeParse 呼叫 | — |

**判定**：safeParse >= readBody = ✅ PASS / ❌ FAIL
