# 可觀測性檢查清單（Observability Checklist）

為正式環境程式碼埋設觀測的快速參考。請搭配 `observability-and-instrumentation` skill 使用。

## 目錄

- [值班問題（從這裡開始）](#on-call-questions-start-here)
- [結構化日誌](#structured-logging)
- [指標](#metrics)
- [分散式追蹤](#distributed-tracing)
- [告警](#alerting)
- [Dashboard](#dashboards)
- [驗證遙測](#verify-the-telemetry)
- [上線前關卡](#pre-launch-gate)

<a id="on-call-questions-start-here"></a>

## 值班問題（從這裡開始）

沒有問題的遙測就是雜訊。埋設任何觀測之前：

- [ ] 已寫下值班工程師會對這個功能提出的 2–4 個問題
- [ ] 以下每個訊號都對應到其中一個問題
- [ ] 每個問題都配對到正確的訊號類型：指標說明**有**東西出錯，追蹤說明**在哪裡**，日誌說明**為什麼**

<a id="structured-logging"></a>

## 結構化日誌

- [ ] 日誌是結構化的（JSON），帶有穩定的事件名稱，而不是自由格式的字串
- [ ] 每一行日誌都帶有關聯／請求 ID，在系統邊界產生或接受
- [ ] 關聯 ID 會傳遞到每個對外呼叫與非同步邊界（HTTP 標頭、佇列 metadata）
- [ ] 任何由超過一個入口（排程器、重播 endpoint、手動執行）寫入的日誌流都帶有入口欄位，在執行開始處設定，並與關聯 ID 一起傳遞
- [ ] 日誌等級一致：`error` = 不變條件被破壞，可能需要有人行動；`warn` = 降級但已處理；`info` = 重要的業務事件；`debug` = 正式環境關閉
- [ ] 任何日誌行中都沒有機密、token、密碼或未遮蔽的 PII（來自 `security-and-hardening` 的硬性規則）
- [ ] 欄位以 allowlist 限定：沒有完整的請求／回應 body，也沒有認證標頭
- [ ] 外部服務呼叫只記錄 metadata：endpoint、狀態、延遲、嘗試次數、經過淨化的識別碼
- [ ] 已抽查實際日誌輸出：是結構化欄位，而不是 `[object Object]`

<a id="metrics"></a>

## 指標

- [ ] 每個 endpoint 與每個外部依賴都埋設 **RED**：速率、錯誤、持續時間
- [ ] 每個資源（佇列、連線池、主機）都埋設 **USE**：使用率、飽和度、錯誤
- [ ] 延遲是直方圖；p50/p95/p99 可查詢，絕不使用平均值
- [ ] 所有標籤都來自小而固定的集合（路由樣板、狀態類別、供應商名稱）
- [ ] 沒有無上限的標籤值：沒有使用者 ID、租戶 ID、email、原始 URL、請求 ID 或錯誤訊息文字
- [ ] 狀態碼依類別分組（`5xx`，而不是 `503`）
- [ ] 每個 worker／佇列都追蹤佇列深度與處理時間

<a id="distributed-tracing"></a>

## 分散式追蹤

- [ ] 在服務啟動時、其他 import 之前初始化 OpenTelemetry（或同等工具）
- [ ] 已為 HTTP、gRPC 與 DB 客戶端啟用自動埋設
- [ ] 每個對外呼叫都傳遞追蹤 context（W3C `traceparent`/`tracestate`），並從每個傳入請求擷取
- [ ] Context 能跨越非同步邊界：佇列訊息帶有追蹤 metadata
- [ ] 只在有意義的內部工作單位周圍使用手動 span，並帶有值班人員會用來篩選的屬性
- [ ] span 屬性中沒有機密或 PII
- [ ] 預設以低比率進行 head-based 抽樣；如果可用 tail sampling，就保留 100% 的錯誤

<a id="alerting"></a>

## 告警

- [ ] 每個告警都以症狀為基礎（錯誤率、p99 延遲、佇列等待時間）；原因（CPU、磁碟、重新啟動）放在 dashboard，不呼叫值班
- [ ] 每個告警都可以採取行動；已刪除「忽略它，會自己恢復」的告警
- [ ] 每個告警都連結到 runbook，最少三行：它代表什麼、第一個要執行的查詢、升級路徑
- [ ] 門檻與持續時間由 SLO 或歷史資料證明合理，而不是用猜的
- [ ] 只有兩種嚴重程度：**page**（面向使用者，立即行動）與 **ticket**（降級，本週內行動）
- [ ] 每個新告警都測試觸發過一次：送達正確的頻道，且 runbook 連結有效
- [ ] 沒有每天觸發、確認後卻沒有任何行動的告警

<a id="dashboards"></a>

## Dashboard

- [ ] 有服務健康 dashboard：錯誤率、p99 延遲、流量、飽和度
- [ ] 依賴健康面板顯示各服務的錯誤率與延遲
- [ ] Dashboard 能回答這份檢查清單頂端的值班問題，而不是「展示一切，唯獨沒有答案」
- [ ] 預設時間範圍合理（1 小時–6 小時，而不是 30 天）

<a id="verify-the-telemetry"></a>

## 驗證遙測

觀測埋設也是程式碼，也可能出錯：

- [ ] 在 staging 強制產生錯誤 → 以關聯 ID 在日誌中找到它
- [ ] 送出測試流量 → 指標序列出現，標籤符合預期且數值合理
- [ ] 在追蹤 UI 中端到端跟隨一個請求 → 沒有中斷的 span
- [ ] 僅靠遙測、不讀原始碼就診斷出一個刻意引發的失敗

<a id="pre-launch-gate"></a>

## 上線前關卡

功能出貨到正式環境之前，以下全部成立：

- [ ] 結構化日誌正流入日誌彙整系統
- [ ] 每個新 endpoint 與依賴的 RED 指標都能在 dashboard 中看到
- [ ] 至少設定一個以症狀為基礎的告警，附有 runbook，並測試觸發過
- [ ] 可以追蹤一個請求經過的每個服務
- [ ] 值班人員知道 runbook 在哪裡

上線日的監控順序與 rollback 觸發條件，請見 `shipping-and-launch` skill。
