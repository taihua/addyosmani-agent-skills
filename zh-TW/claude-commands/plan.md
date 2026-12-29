---
description: 把工作拆成小而可驗證的任務，附上驗收條件與依賴順序
disable-model-invocation: true
---

呼叫 agent-skills:planning-and-task-breakdown skill。

閱讀既有的 spec（SPEC.md 或同等文件）與程式碼庫的相關部分。然後：

1. 進入計畫模式：唯讀，不變更程式碼
2. 找出元件之間的依賴圖
3. 垂直切分工作（每個任務是一條完整路徑，而不是水平分層）
4. 撰寫帶有驗收條件與驗證步驟的任務
5. 在階段之間加入檢查點
6. 把計畫呈現給人類審查

把計畫存到 tasks/plan.md，任務清單存到 tasks/todo.md。如果專案的 agent 規則或使用者指定了 issue tracker，就為每個任務建立一個 tracker 項目，並讓計畫的「任務清單」一節維持為 tracker 項目 ID 或連結的有序索引。

如果 tasks/plan.md 或 tasks/todo.md 已存在，且含有其他工作的未勾選任務，就在寫入之前停下來詢問，絕不默默覆寫未完成的計畫。
