---
name: observability-and-instrumentation
description: 為程式碼加上觀測，讓正式環境的行為可見且可診斷。在加入日誌、指標、追蹤或告警時使用。在出貨任何於正式環境執行的功能，並需要它能運作的證據時使用。當有人回報正式環境的問題，但你無法從現有資料判斷發生了什麼時使用。
---

# 可觀測性與觀測埋設（Observability and Instrumentation）

## 概觀

無法觀測的程式碼，就是無法維運的程式碼。可觀測性是利用程式碼發出的遙測，從外部回答「系統正在做什麼、為什麼？」的能力。觀測埋設不是上線後的附加物，它和測試一樣，要隨功能一起撰寫。如果功能出貨時沒有遙測，第一個使用者回報的 bug 就會變成考古，而不是一次查詢。

## 何時使用

- 建立任何會在正式環境執行的功能
- 新增服務、endpoint、背景工作或外部整合
- 某次正式環境事故花了太久才診斷出來（「我們看不出發生了什麼」）
- 設定或審查告警規則
- 審查加入 I/O、重試、佇列或跨服務呼叫的 PR

**不適用於：**
- 診斷正在發生的失敗：使用 `debugging-and-error-recovery` skill（可觀測性是讓那個 skill 下次更快的東西）
- 剖析並最佳化已量測到的緩慢：使用 `performance-optimization` skill
- 上線日的監控檢查清單與 rollback 觸發條件：見 `shipping-and-launch` skill；這個 skill 涵蓋提供資料給它們的觀測埋設

## 流程

### 1. 埋設之前先定義「正常運作」

沒有問題的遙測就是雜訊。加入任何觀測之前，先寫下值班工程師會對這個功能提出的 2–4 個問題：

```
功能：結帳付款重試
值班人員會問的問題：
1. 首次嘗試就成功的付款占多少比例？重試後才成功的呢？
2. 付款永久失敗時，原因是什麼？（供應商錯誤？逾時？驗證？）
3. 付款供應商比平常慢嗎？
→ 以下每個訊號都必須有助於回答其中一個問題。
```

如果你說不出這些問題，就還沒準備好埋設：你會記錄一切，卻什麼也學不到。

### 2. 為每個問題選擇正確的訊號

| 訊號 | 回答什麼 | 成本特性 | 範例 |
|---|---|---|---|
| **結構化日誌** | 「這個特定案例發生了什麼？」 | 每個事件計費；隨流量增長 | 帶有供應商錯誤碼的 `payment_failed` |
| **指標** | 「整體來說多頻繁／多快？」 | 每個序列固定；查詢便宜 | 供應商呼叫的 p99 延遲 |
| **追蹤** | 「時間花在跨服務的哪裡？」 | 每個請求計費；通常會抽樣 | 一次緩慢的結帳，依每次跳轉拆解 |

經驗法則：指標告訴你**有**東西出錯，追蹤告訴你**在哪裡**，日誌告訴你**為什麼**。

### 3. 結構化日誌

記錄事件，不是散文。每一行日誌都是一個 JSON 物件，帶有穩定的事件名稱與機器可讀的欄位：

```typescript
// 不好：字串內插，無法查詢、不一致
logger.info(`Payment ${id} failed for user ${userId} after ${n} retries`);

// 好：穩定的事件名稱 + 結構化欄位
logger.warn({
  event: 'payment_failed',
  paymentId: id,
  provider: 'stripe',
  errorCode: err.code,
  attempt: n,
}, 'payment failed');
```

**日誌等級，要一致地使用：**

| 等級 | 意義 | 值班人員的行動 |
|---|---|---|
| `error` | 不變條件被破壞；可能需要有人行動 | 調查 |
| `warn` | 降級但已處理（重試成功、使用了 fallback） | 留意趨勢 |
| `info` | 重要的業務事件（下單、工作完成） | 無 |
| `debug` | 診斷細節 | 正式環境預設關閉 |

**關聯 ID 是必要的。** 在系統邊界產生（或接受）請求 ID，並附加到每一行日誌、每個 span 與每個對外呼叫。沒有它，你就無法從交錯的日誌中重建單一請求：

```typescript
// Express：每個請求一個子 logger，ID 往下游傳遞
app.use((req, res, next) => {
  req.id = req.headers['x-request-id'] ?? crypto.randomUUID();
  req.log = logger.child({ requestId: req.id });
  res.setHeader('x-request-id', req.id);
  next();
});
```

**當多個入口寫入同一份日誌時，要標明入口。** 關聯 ID 識別的是一次執行；它沒有說明是哪條程式碼路徑啟動的。同一個工作不論由排程器、重播 endpoint 還是手動 CLI 執行觸發，都會在同一個接收端產生無法區分的日誌行，要歸屬某一行就只能靠排除法：交叉比對排程器的歷史、行程表、部署日誌，而這種論證只有在那些外部紀錄剛好還存在時才成立。在執行開始之處，緊鄰關聯 ID 標記入口，並以相同方式傳遞兩者：

```typescript
// 所有入口共用一個輔助函式：該次執行自己的 logger 帶有兩個欄位。
// 用 `entryPoint`，不用 `source`：ECS 把 `source.*` 保留給網路欄位。
export const runLog = (entryPoint: 'scheduler' | 'replay_endpoint' | 'cli', runId: string) =>
  logger.child({ entryPoint, requestId: runId });

// 排程器觸發            -> runLog('scheduler', crypto.randomUUID())
// POST /jobs/:id/replay -> runLog('replay_endpoint', req.id)
// CLI 呼叫              -> runLog('cli', process.env.RUN_ID ?? crypto.randomUUID())
```

兩個欄位都必須和關聯 ID 跨越相同的邊界（佇列 metadata、HTTP 標頭），否則 worker 會重新推導入口而用猜的。只是與入口相關的欄位是線索，不是歸屬：任何能呼叫該工作的東西都能重現它。

**絕不記錄機密、token、密碼或完整的 PII。** 這是來自 `security-and-hardening` skill 的硬性規則：遙測 pipeline 是典型的資料外洩路徑。以 allowlist 限定欄位；不要記錄整個請求 body。

### 4. 指標

對以請求驅動的服務，在每個 endpoint 與每個外部依賴上埋設 **RED**：**R**ate（速率，每秒請求數）、**E**rrors（錯誤，失敗率）、**D**uration（持續時間，延遲直方圖，不是平均值）。對資源（佇列、連線池、主機），使用 **USE**：**U**tilization（使用率）、**S**aturation（飽和度）、**E**rrors（錯誤）。

和追蹤一樣，不綁定供應商的做法是 OpenTelemetry 指標 API（與步驟 5 使用相同的 SDK 與 context）。以下範例使用 Prometheus 的 `prom-client`，這是常見的後端選擇之一，而不是唯一的；不論用哪一種，RED/USE 與基數規則都相同。

```typescript
import { Histogram } from 'prom-client';

const httpDuration = new Histogram({
  name: 'http_request_duration_seconds',
  help: 'HTTP request duration',
  labelNames: ['method', 'route', 'status_class'],  // 用 '2xx'，不用 '200'
  buckets: [0.05, 0.1, 0.25, 0.5, 1, 2.5, 5],
});
```

**基數（cardinality）是失敗模式。** 每個獨特的標籤組合都是一個獨立的時間序列。標籤必須來自小而固定的集合（路由樣板、狀態類別、供應商名稱）。絕不使用使用者 ID、原始 URL、錯誤訊息或其他無上限的值作為標籤，那些屬於日誌與追蹤。

```
可以作為標籤：  route="/api/tasks/:id"   status_class="5xx"   provider="stripe"
絕不作為標籤：  user_id、email、request_id、完整 URL、錯誤訊息文字
```

絕不追蹤平均值，一律追蹤百分位數：平均值會掩蓋體驗極差的那 1% 使用者。使用直方圖，並讀取 p50/p95/p99。

### 5. 分散式追蹤

使用 OpenTelemetry：它是不綁定供應商的標準，而且自動埋設以近乎零程式碼涵蓋 HTTP、gRPC 與常見的 DB 客戶端：

```typescript
// tracing.ts — 必須在其他任何東西之前 import
import { NodeSDK } from '@opentelemetry/sdk-node';
import { getNodeAutoInstrumentations } from '@opentelemetry/auto-instrumentations-node';

const sdk = new NodeSDK({
  serviceName: 'checkout-service',
  instrumentations: [getNodeAutoInstrumentations()],
});
sdk.start();
```

只在有意義的內部工作單位（例如 `applyDiscounts`、`chargeProvider`）周圍加上手動 span，並附加值班人員會用來篩選的屬性。跨越每個非同步邊界傳遞 context（HTTP 標頭、佇列訊息 metadata），否則追蹤會在缺口處中斷。預設以低比率進行 head-based 抽樣；如果你的後端支援 tail sampling，就保留 100% 的錯誤。

### 6. 告警

針對**使用者感受到的症狀**告警，而不是原因：

```
症狀（值得呼叫值班）：           原因（放 dashboard，不要呼叫）：
錯誤率 > 1% 持續 5 分鐘          CPU 達 85%
p99 延遲 > 2s                    一個 pod 重新啟動
佇列等待時間 > 10 分鐘           磁碟達 70%
```

以原因為基礎的告警會在沒出事時觸發，也會錯過你沒預料到的失敗。以症狀為基礎的告警，不論原因為何，都恰好在使用者受影響時觸發。

你建立的每個告警都要遵循以下規則：

1. **它必須可以採取行動。** 如果應對方式是「忽略它，會自己恢復」，就刪除這個告警。
2. **它連結到 runbook**，即使只有三行：它代表什麼、第一個要執行的查詢、升級路徑。
3. **它有門檻與持續時間**，並由 SLO 或歷史資料證明合理，而不是用猜的。
4. 只使用兩種嚴重程度：**page**（面向使用者，立即行動）與 **ticket**（降級，本週內行動）。第三層會變成雜訊，訓練大家忽略一切。

#### 撰寫 Runbook

上述規則 2 要求每個告警都連結到 runbook。Runbook 的工作是在不需要讀者思考的情況下回答三個問題：正在發生什麼、先檢查什麼，以及如果沒解決要找誰。存放在 `docs/runbooks/`，並以告警命名。

**最小可用的 runbook（三行）：**

```markdown
# Runbook：/api/tasks 錯誤率過高
**代表：** 資料庫連線池可能耗盡，或部署出了問題。
**先檢查：** `SELECT count(*) FROM pg_stat_activity WHERE backend_type = 'client backend';`
  如果 count > 連線池上限，見步驟 2。（換成適用於你的資料庫的等效查詢。）
**升級給：** #db-oncall 或工程值班輪值。
```

**何時擴充到三行以上：** 只有當第一項檢查本身不足以決定時才加入步驟。涵蓋三個最常見原因的五步驟 runbook，勝過涵蓋每個邊界情況、卻只會被草草略讀的二十步驟文件。

**保持 runbook 是最新的。** 每次結束用到某個 runbook 的事故時，都要把更新它當成結案的一部分；過時的 runbook 會建立虛假的信心。如果某個步驟錯誤或缺少，就在把事故標記為已解決之前修正。

### 7. 驗證遙測本身

觀測埋設也是程式碼，也可能出錯。宣告工作完成之前，觸發那些路徑並查看實際輸出：

- 在 staging 強制產生錯誤 → 用 `requestId` 在日誌中找到它，確認欄位是結構化的（不是 `[object Object]`）
- 送出測試流量 → 確認指標序列出現，標籤符合預期且數值合理
- 在追蹤 UI 中跨服務跟隨一個請求 → 沒有中斷的 span
- 讓每個新告警觸發一次（暫時調低門檻） → 確認它送達正確的頻道，且 runbook 連結有效

## 常見的自我合理化

| 自我合理化 | 現實 |
|---|---|
| 「等它能動了我再加日誌」 | 「之後」會變成「第一次事故之後」，那是發現自己什麼都看不到的最昂貴時刻。邊建造邊埋設。 |
| 「日誌越多 = 可觀測性越高」 | 非結構化的雜訊會讓事故處理更慢，而不是更快。三個可查詢的事件，勝過三百行散文。 |
| 「目前用 console.log 就好」 | 非結構化輸出無法篩選、關聯或告警。結構化 logger 只需一次多花五分鐘。 |
| 「東西壞掉時我們看 dashboard 就好」 | 沒有先定義問題就建立的 dashboard，會展示一切，唯獨沒有答案。從值班問題開始。 |
| 「所有重要的東西都告警，之後再調整」 | 嘈雜的呼叫會訓練大家忽略它。調整永遠不會發生；錯過真正的呼叫則會。 |
| 「把使用者 ID 當成指標標籤，除錯更容易」 | 它也會讓你的指標後端垮掉。高基數的查找屬於日誌與追蹤。 |
| 「我們只有兩個服務，追蹤太誇張了」 | 兩個服務就已經有日誌無法回答的跨服務延遲問題。自動埋設讓成本微不足道。 |

## 警訊

- 功能 PR 有重試、佇列或外部呼叫，卻沒有任何新的遙測
- 以字串內插而不是結構化欄位組出日誌行
- 沒有關聯／請求 ID，每一行日誌都是孤兒
- 同一個日誌流由排程器、webhook 與手動執行寫入，卻沒有欄位標明是哪一個產生該行
- 指標以使用者 ID、原始 URL 或錯誤訊息文字為標籤（基數炸彈）
- 以平均值追蹤延遲，沒有百分位數
- 每天觸發、確認後卻沒有任何行動的告警
- 針對原因（CPU、記憶體）的告警在呼叫人類，而使用者可見的錯誤率卻沒有監控
- 日誌中出現機密、token 或完整的請求 body
- 正式環境功能健康的唯一證據是「在我的機器上可以動」

## 驗證

為功能埋設觀測之後，確認：

- [ ] 已寫下這個功能的值班問題，而且每個訊號都對應到其中一個
- [ ] 所有日誌輸出都是結構化的（JSON），每一行都有穩定的事件名稱與關聯 ID
- [ ] 每個由超過一個入口寫入的日誌接收端都帶有入口欄位，在執行開始處設定，並與關聯 ID 一起傳遞，而不是在下游推斷
- [ ] 任何日誌行中都沒有機密、token 或未遮蔽的 PII（抽查實際輸出）
- [ ] 每個新 endpoint 與每個外部依賴都有 RED 指標，且標籤集合有上限
- [ ] 延遲使用直方圖；p95/p99 可查詢
- [ ] 可以在追蹤 UI 中端到端跟隨單一請求，沒有中斷的 span
- [ ] 每個新告警都以症狀為基礎、有 runbook 連結，並測試觸發過一次
- [ ] 已在 staging 中僅靠遙測、不讀原始碼就定位出一個刻意引發的失敗

這份清單的速覽版本，包含上線前的觀測關卡，請見 `references/shared/observability-checklist.md`。
