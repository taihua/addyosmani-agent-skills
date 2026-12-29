---
description: 執行 TDD 工作流程：撰寫失敗的測試、實作、驗證。對 bug 使用 Prove-It 模式。
disable-model-invocation: true
---

呼叫 agent-skills:test-driven-development skill。

針對新功能：
1. 撰寫描述預期行為的測試（它們應該**失敗**）
2. 實作程式碼讓測試通過
3. 在保持測試綠燈的情況下重構

針對 bug 修復（Prove-It 模式）：
1. 寫一個重現 bug 的測試（必須**失敗**）
2. 確認測試失敗
3. 實作修復
4. 確認測試通過
5. 執行完整測試套件檢查回歸

針對與瀏覽器相關的問題，也呼叫 agent-skills:browser-testing-with-devtools，以 Chrome DevTools MCP 驗證。
