---
description: 以平行展開到專家 persona 的方式執行上線前檢查清單，再綜合出 go/no-go 決策
disable-model-invocation: true
---

呼叫 agent-skills:shipping-and-launch skill。

`/ship` 是**展開式協調者**。它對目前的變更平行執行三個專家 persona，再把它們的報告合併成單一的 go/no-go 決策，並附上 rollback 計畫。這些 persona 獨立運作，沒有共用狀態、沒有順序，這正是平行執行在這裡安全又有用的原因。

## 階段 A：平行展開

使用 Agent 工具同時產生三個 subagent。**在單一 assistant 回合中發出全部三個 Agent 工具呼叫，讓它們平行執行**；依序呼叫會違背這個指令的目的。

在 Claude Code 中，每個呼叫傳入與 persona `name` 欄位相符的 `subagent_type`：

1. **`code-reviewer`**：對已暫存的變更或最近的 commit 執行五面向審查（正確性、可讀性、架構、安全、效能）。輸出標準的審查範本。
2. **`security-auditor`**：執行漏洞與威脅模型審查。檢查 OWASP Top 10、機密處理、認證／授權、依賴 CVE。輸出標準的稽核報告。
3. **`test-engineer`**：分析變更的測試覆蓋。找出順利路徑、邊界情況、錯誤路徑與並行情境中的缺口。輸出標準的覆蓋率分析。

在沒有 Agent 工具的其他 harness 中，依序呼叫每個 persona 的系統提示，並把它們的輸出當成平行回傳的結果；合併階段仍可運作。

限制（來自 Claude Code 的 subagent 模型）：
- Subagent 不能產生其他 subagent，不要讓一個 persona 委派給另一個。
- 每個 subagent 有自己的情境視窗，只把報告回傳給這個主 session。
- 如果你需要能彼此交談、而不只是回報的隊友，使用 Claude Code Agent Teams，並把這些 persona 當成隊友類型引用（見 `references/orchestration-patterns.md`）。

**Persona 解析。** 如果你在 `.claude/agents/` 或 `~/.claude/agents/` 中定義了自己的 `code-reviewer`、`security-auditor` 或 `test-engineer`，它們的優先順序高於這個 plugin 的版本，`/ship` 會自動採用你的自訂內容。這是刻意的：plugin subagent 位於 Claude Code 範圍優先順序表的最底層，所以使用者層級的定義依設計會勝出。

## 階段 B：在主情境中合併

三份報告都回來之後，由主 agent（不是子 persona）綜合它們：

1. **程式碼品質**：彙整 `code-reviewer` 的 Critical/Required 發現，以及任何失敗的測試、lint 或建置輸出。解決審查者之間的重複。
2. **安全**：把 `security-auditor` 的任何 Critical/High 發現提升為上線阻擋項目。與 `code-reviewer` 的安全面向交叉比對。
3. **效能**：取自 `code-reviewer` 的效能面向；適用時交叉檢查 Core Web Vitals。
4. **無障礙**：驗證鍵盤導覽、螢幕閱讀器支援、對比（三個 persona 都沒有涵蓋；直接在這裡處理，或使用無障礙檢查清單）。
5. **基礎設施**：環境變數、遷移、監控、feature flag。直接驗證。
6. **文件**：README、ADR、changelog。直接驗證。

## 階段 C：決策與 rollback

產生單一輸出：

```markdown
## 出貨決策：GO | NO-GO

### 阻擋項目（出貨前必須修正）
- [來源 persona：Critical 發現 + 檔案:行號]

### 建議修正（出貨前應該修正）
- [來源 persona：重要發現 + 檔案:行號]

### 已知悉的風險（仍然出貨）
- [風險 + 緩解措施]

### Rollback 計畫
- 觸發條件：[哪些訊號會促使 rollback]
- Rollback 程序：[確切步驟]
- 復原時間目標：[目標]

### 專家報告（完整）
- [code-reviewer 報告]
- [security-auditor 報告]
- [test-engineer 報告]
```

## 規則

1. 階段 A 的三個 persona 平行執行，絕不依序。
2. Persona 不互相呼叫。主 agent 在階段 B 合併。
3. 任何 GO 決策之前，rollback 計畫是必要的。
4. 如果任何 persona 回傳 Critical 發現，除非使用者明確接受風險，否則預設裁決是 NO-GO。
5. **只有在以下全部成立時才跳過展開：** 變更觸及 2 個檔案以下（含）、diff 少於 50 行，而且沒有觸及認證、付款、資料存取或設定／環境。否則預設展開。`/ship` 是為邁向正式環境的變更設計的；當影響範圍不可忽視時，即使 diff 看起來很小，也要執行平行審查。
