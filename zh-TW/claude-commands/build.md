---
description: 漸進地實作任務：建立、測試、驗證、提交。加上 "auto" 可在一次核准後執行整個計畫。
disable-model-invocation: true
---

同時呼叫 agent-skills:incremental-implementation skill 與 agent-skills:test-driven-development。

## 模式

- **`/build`**：實作*下一個*待辦任務，然後停止（謹慎，一次一個切片）。
- **`/build auto`**：需要時產生計畫、取得一次核准，然後實作*每一個*任務，中間不停頓。

`$ARGUMENTS` 選擇模式。把 `auto`（正式名稱）或 `all` 視為自主模式；其他任何內容（或空白）都是預設的單一任務模式。注意：自主模式*對每個任務*來說並沒有更快，它執行相同的測試驅動迴圈，只是移除任務*之間*的人類介入。

## 預設：一個任務

從計畫中挑選下一個待辦任務。然後：

1. 閱讀任務的驗收條件
2. 載入相關情境（既有程式碼、模式、型別）
3. 為預期行為撰寫失敗的測試（紅燈）
4. 實作讓測試通過的最少程式碼（綠燈）
5. 執行完整測試套件檢查回歸
6. 執行建置以驗證編譯
7. 以具描述性的訊息提交
8. 把任務標示為完成並停止

## 自主：整個計畫（`/build auto`）

一旦有了 spec，而你想把規劃 + 建立合併成一次執行，就使用它。它移除任務之間的手動推進，**不是**移除驗證。每個任務仍需要通過的測試與自己的 commit。

1. **要求 spec。** 只在已知路徑尋找 spec：repo 根目錄的 `SPEC.md`、根目錄層級的 `SPEC-<change>.md` delta spec（依 spec-driven-development skill 的「Spec 的演進」一節；如果存在，且這次執行正在建造該後續變更，它的優先順序高於 `SPEC.md`；如果有好幾個，使用 `Status:` 行不是 `implemented` 的那個；如果仍剩下超過一個，就詢問要建造哪個變更）、`docs/SPEC.md`，或 `spec/` 底下的檔案。README 或任意文件**不**算。如果都不存在，就停止並告訴使用者先執行 `/spec`，不要捏造需求。
2. **建立乾淨的基準。** 執行 `git status --porcelain`。如果在預期的規劃產物（`SPEC.md`、根目錄層級的 `SPEC-*.md`、`docs/SPEC.md`、`spec/*`、`tasks/plan.md`、`tasks/todo.md`）之外有未提交的變更，就停下來請使用者提交、stash，或確認如何處理。自主的逐任務 commit 不得吸收不相關的本機工作，否則就會破壞乾淨 rollback 的保證。
3. **需要時規劃。** 如果沒有 `tasks/plan.md`，就呼叫 agent-skills:planning-and-task-breakdown 產生一份，並在計畫頂端以 `Source spec: <path>` 一行記錄它是從哪個 spec 產生的（例如 `Source spec: SPEC-ocr.md`）。如果 `tasks/plan.md` 已存在，只有當它的 `Source spec:` 行與步驟 1 選定的 spec 相符時才重複使用。不相符時（包括沒有 `Source spec:` 行的舊計畫），停下來詢問使用者要封存還是取代它；絕不默默執行從不同 spec 產生的計畫。
4. **單一檢查點。** 呈現完整計畫，並等待明確的肯定（例如「approve」、「go」、「yes」）。把含糊的回應（「看起來合理」、「大概吧」）視為**未**核准。這是唯一的人類關卡，核准之後就自主執行。如果是你產生了 `tasks/plan.md`，現在就把它作為單一的準備 commit 提交，以免混入第一個任務的 commit。
5. **依依賴順序執行每個任務。** 使用每個任務宣告的依賴；如果沒有明確宣告，就依計畫列出的順序執行。對每個任務，執行上方完整的預設迴圈（紅燈 → 綠燈 → 回歸 → 建置 → 提交 → 標示完成）。只暫存該任務觸及的檔案加上其任務狀態更新，絕不盲目 `git add -A`；每個任務一個 commit，讓任何時點都能乾淨 rollback。
6. 在以下情況**停下來詢問使用者**（不要硬闖）：
   - 無法讓測試通過，或建置壞掉而沒有明顯的修正 → 遵循 agent-skills:debugging-and-error-recovery
   - spec 模稜兩可，或任務需要 spec 沒有涵蓋的決定
   - 任務具高風險或不可逆：認證／權限變更、破壞性資料遷移、付款、刪除、部署、任何觸及機密的東西，**或任何無法用 `git revert` 復原的東西** → 遵循 agent-skills:doubt-driven-development，並在繼續之前取得明確的簽核

   使用者解決阻礙之後，重新呼叫 `/build auto`，它會從下一個待辦任務繼續。
7. **最後做摘要：** 已完成的任務、新增的測試、建立的 commit，以及任何跳過、標示或留給使用者的項目。

如果任何步驟失敗，遵循 agent-skills:debugging-and-error-recovery skill。
