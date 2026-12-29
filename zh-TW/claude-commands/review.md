---
description: 進行五面向程式碼審查：正確性、可讀性、架構、安全、效能
disable-model-invocation: true
---

呼叫 agent-skills:code-review-and-quality skill。

從全部五個面向審查目前的變更（已暫存或最近的 commit）：

1. **正確性**：符合 spec 嗎？處理了邊界情況嗎？測試足夠嗎？
2. **可讀性**：名稱清楚嗎？邏輯直觀嗎？組織良好嗎？
3. **架構**：遵循既有模式嗎？邊界乾淨嗎？抽象層級正確嗎？
4. **安全**：驗證輸入了嗎？機密安全嗎？檢查認證了嗎？（使用 security-and-hardening skill）
5. **效能**：沒有 N+1 查詢嗎？沒有無上限的操作嗎？（使用 performance-optimization skill）

把發現分類為 Critical、Required、Optional 或 Nit。
輸出結構化的審查，附上具體的 檔案:行號 參考與修正建議。
