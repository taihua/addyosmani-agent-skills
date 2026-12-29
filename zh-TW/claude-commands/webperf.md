---
description: 透過 web-performance-auditor persona 執行 web 效能稽核
disable-model-invocation: true
---

`/webperf` 專門針對 web 應用程式。不要用於工具函式庫、CLI，或沒有面向瀏覽器輸出的純伺服器程式碼。

## 決定模式

**深度模式**：以下任一項可用時啟用：
- Lighthouse JSON 報告檔（例如 `npx lighthouse <url> --output json --output-path ./report.json`）
- PageSpeed Insights JSON 回應（包含 Lighthouse + CrUX）
- CrUX API 回應（需要 `CRUX_API_KEY` 或 `GOOGLE_API_KEY`）
- DevTools 效能追蹤
- 線上 URL，加上 harness 中已設定的 `chrome-devtools` MCP 伺服器（agent 可以透過 `performance_start_trace` 與其他 `performance_*` 工具直接擷取 Core Web Vitals；`lighthouse_audit` 不包含效能，只為無障礙、SEO 與最佳實務評分）
- 在本機呼叫的 Chrome DevTools MCP CLI（透過 `npx -p chrome-devtools-mcp chrome-devtools <tool>`，或在 `npm i -g chrome-devtools-mcp` 之後）：使用者執行像 `chrome-devtools navigate_page 1 --url <url> && chrome-devtools performance_start_trace 1 --output-format=json` 這樣的指令，並把 JSON 輸出傳給 agent

**快速模式**：以上皆不可用時的預設。agent 掃描原始碼中的結構性反模式，並把每個發現標示為 `potential impact`。

## 執行稽核

產生 `web-performance-auditor` subagent。明確傳遞：

- 受審查的檔案、元件或 diff
- 任何產物路徑（Lighthouse JSON、PSI JSON、CrUX 回應、追蹤）或貼上的 JSON 內容
- 已知時，目標 URL 或頁面名稱
- 說明你預期的模式（快速或深度），讓 agent 在預期為深度時指出缺少的輸入

subagent 會回傳計分卡（只填入有來源的值）、排序過的發現清單、正面觀察與主動建議。

## 輸出

把完整的稽核報告回傳給使用者。不需要綜合或合併步驟，這是單一 persona 指令。
