# 效能檢查清單（Performance Checklist）

Web 應用程式效能的快速參考檢查清單。請搭配 `performance-optimization` skill 使用。

## 目錄

- [Core Web Vitals 目標](#core-web-vitals-targets)
- [TTFB 診斷](#ttfb-diagnosis)
- [前端檢查清單](#frontend-checklist)
- [後端檢查清單](#backend-checklist)
- [快取策略](#caching-strategies)
- [量測指令](#measurement-commands)
- [常見反模式](#common-anti-patterns)

<a id="core-web-vitals-targets"></a>

## Core Web Vitals 目標

| 指標 | 良好 | 需要改善 | 不佳 |
|--------|------|------------|------|
| LCP（Largest Contentful Paint） | ≤ 2.5s | ≤ 4.0s | > 4.0s |
| INP（Interaction to Next Paint） | ≤ 200ms | ≤ 500ms | > 500ms |
| CLS（Cumulative Layout Shift） | ≤ 0.1 | ≤ 0.25 | > 0.25 |

<a id="ttfb-diagnosis"></a>

## TTFB 診斷

當 TTFB 緩慢（> 800ms）時，在 DevTools Network 瀑布圖中檢查每個組成部分：

- [ ] **DNS 解析**慢 → 為已知來源加上 `<link rel="dns-prefetch">` 或 `<link rel="preconnect">`
- [ ] **TCP/TLS 交握**慢 → 啟用 HTTP/2、考慮邊緣部署、確認 keep-alive
- [ ] **伺服器處理**慢 → 剖析後端、檢查緩慢的查詢、加上快取

<a id="frontend-checklist"></a>

## 前端檢查清單

### 圖片
- [ ] 圖片使用現代格式（WebP、AVIF）
- [ ] 圖片有響應式尺寸（`srcset` 與 `sizes`）
- [ ] 圖片與 `<source>` 元素有明確的 `width` 與 `height`（避免藝術指導造成 CLS）
- [ ] 首屏以下的圖片使用 `loading="lazy"` 與 `decoding="async"`
- [ ] Hero／LCP 圖片使用 `fetchpriority="high"`，且不延遲載入

### JavaScript
- [ ] Bundle 大小在 gzip 後低於 200KB（初始載入）
- [ ] 對路由與繁重功能以動態 `import()` 做 code splitting
- [ ] 已啟用 tree shaking（確認依賴提供 ESM 並標示 `sideEffects: false`）
- [ ] `<head>` 中沒有阻擋的 JavaScript（使用 `defer` 或 `async`）
- [ ] 繁重的計算移到 Web Worker（如適用）
- [ ] 對以相同 prop 重新渲染的昂貴元件使用 `React.memo()`
- [ ] 只在剖析顯示有效益之處使用 `useMemo()` / `useCallback()`
- [ ] 拆開長任務（> 50ms）以保持主執行緒可用：這是 INP 的主要槓桿
- [ ] 在長時間執行的迴圈中使用 `yieldToMain` 模式，讓輸入事件可以在區塊之間執行
- [ ] 在可用之處使用現代排程 API：`scheduler.yield()`（優先）、帶優先順序的 `scheduler.postTask()`、只在需要時讓出的 `isInputPending()`
- [ ] 可延後且不緊急的工作使用 `requestIdleCallback`（送出分析、預先擷取、暖機）
- [ ] 把非關鍵工作移出事件處理函式（例如分析、日誌），讓互動的回應不會延遲
- [ ] 第三方腳本以 `async` / `defer` 載入、稽核大小，繁重時以 facade 擋在前面（聊天 widget、嵌入內容）

### CSS
- [ ] 關鍵 CSS 已內嵌或預先載入
- [ ] 非關鍵樣式沒有阻擋渲染的 CSS
- [ ] 正式環境沒有 CSS-in-JS 的執行期成本（使用抽取）

### 字型
- [ ] 限制為 2–3 個字型家族、每個 2–3 種字重（每多一種字重就多一次請求）
- [ ] 只使用 WOFF2 格式（最小、普遍支援；略過 WOFF/TTF/EOT）
- [ ] 可以的話就自行代管（第三方字型 CDN 會增加 DNS + TCP + TLS 往返）
- [ ] 預先載入對 LCP 關鍵的字型：`<link rel="preload" as="font" type="font/woff2" crossorigin>`
- [ ] 使用 `font-display: swap`（非關鍵則用 `optional`），避免 FOIT 阻擋渲染
- [ ] 以 `unicode-range` 做子集，只送出每個頁面需要的字形
- [ ] 需要多種字重／樣式時考慮可變字型（一個檔案取代多個）
- [ ] 以 `size-adjust`、`ascent-override`、`descent-override` 調整備用字型的度量，減少字型替換時的 CLS
- [ ] 在任何自訂字型之前先考慮系統字型堆疊

### 網路
- [ ] 靜態資源以很長的 `max-age` + 內容雜湊快取
- [ ] 適當時快取 API 回應（`Cache-Control`）
- [ ] 已啟用 HTTP/2 或 HTTP/3
- [ ] 為已知來源預先連線資源（`<link rel="preconnect">`）
- [ ] 在關鍵的非圖片資源上使用 `fetchpriority`（例如關鍵的 `<link rel="preload">`、首屏的 `<script>`），而不只是 `<img>`
- [ ] 沒有不必要的重新導向

### 渲染
- [ ] 沒有 layout thrashing（強制同步版面計算）
- [ ] 動畫使用 `transform` 與 `opacity`（GPU 加速）
- [ ] 長清單使用虛擬化（例如 `react-window`）
- [ ] 沒有不必要的整頁重新渲染
- [ ] 螢幕外的區段使用 `content-visibility: auto` 搭配 `contain-intrinsic-size`，略過不可見區域的版面計算與繪製
- [ ] 沒有 `unload` 事件處理函式，HTML 回應也沒有 `Cache-Control: no-store`，以保留 back/forward cache（bfcache）的資格

<a id="backend-checklist"></a>

## 後端檢查清單

### 資料庫
- [ ] 沒有 N+1 查詢模式（使用預先載入／join）
- [ ] 查詢有適當的索引
- [ ] 清單 endpoint 有分頁（絕不 `SELECT * FROM table`）
- [ ] 已設定連線池
- [ ] 已啟用慢查詢日誌

#### 查詢計畫
- [ ] 在修正**之前**就擷取 `EXPLAIN ANALYZE`，而不只是之後：它就是基準
- [ ] 了解大型資料表上 `Seq Scan` 的原因：缺少索引、索引無法使用，或真的不值得建立
- [ ] 估計與實際的 `rows=` 在一個數量級以內（如果不是，先更新統計資料再動索引）
- [ ] 沒有複合索引可以吸收的 `Sort` 節點
- [ ] 變更後重新檢查計畫：沒有改變計畫的索引就還原

#### 索引策略
- [ ] 複合索引的欄位順序是等值在前，接著是範圍／排序
- [ ] 索引涵蓋查詢的形狀（篩選 + 排序），而不只是孤立的單一欄位
- [ ] 熱門讀取路徑考慮覆蓋索引（僅索引掃描可避免讀取 heap）
- [ ] 沒有*為主流值*在低選擇性欄位上建立索引；部分索引仍適合稀少值的查詢（`WHERE status = 'failed'`）
- [ ] 查詢套用函式之處使用運算式索引（`lower(email)`）
- [ ] 前置萬用字元搜尋使用全文或 trigram 索引，而不是 B-tree
- [ ] 在寫入密集的資料表上量測寫入成本（每個索引都對每次 `INSERT`/`UPDATE` 課稅）
- [ ] 已移除未使用與重複的索引（它們耗費寫入卻毫無收穫）

#### 連線池
- [ ] 每個行程一個連線池，而不是每個請求或每個模組一個
- [ ] `instances × pool max` 低於資料庫的 `max_connections`
- [ ] 已設定 `connectionTimeoutMillis`，讓耗盡時快速失敗，而不是永遠排隊
- [ ] 調整大小前先診斷耗盡的原因：找出是什麼占住連線（長交易、缺少 `await`、洩漏的客戶端）
- [ ] Serverless／自動擴展前方使用多工代理（pgbouncer、RDS Proxy），而不是更大的連線池

### API
- [ ] 回應時間 < 200ms（p95）
- [ ] 請求處理函式中沒有同步的繁重計算
- [ ] 使用批次操作，而不是以迴圈逐一呼叫
- [ ] 回應壓縮（gzip/brotli）
- [ ] 適當的快取（記憶體內、Redis、CDN）

### 基礎設施
- [ ] 靜態資源使用 CDN
- [ ] 伺服器位置接近使用者（或使用邊緣部署）
- [ ] 已設定水平擴展（如有需要）
- [ ] 供負載平衡器使用的健康檢查 endpoint

<a id="caching-strategies"></a>

## 快取策略

決策材料（哪一層、哪種失效策略、什麼絕不快取）位於 `performance-optimization` skill。這一節涵蓋讀寫模式與檢查清單。

### 讀寫模式

| 模式 | 如何運作 | 何時使用 | 留意什麼 |
|---|---|---|---|
| **Cache-aside**（延遲） | App 檢查快取，未命中時讀取來源並填入 | 預設選擇；讀取密集、可容忍第一次冷命中 | 每次未命中都會打到來源，所以需要蜂擁防護 |
| **Read-through** | 快取層在未命中時自行載入 | 你想把載入路徑集中在一處，而不是散在每個呼叫處 | 會隱藏來源延遲；緩慢的來源看起來像緩慢的快取 |
| **Write-through** | 同步地一起寫入快取與來源 | 寫入之後的讀取絕不能看到過時的值 | 每次寫入都增加快取延遲 |
| **Write-behind**（write-back） | 寫入先進快取，再非同步更新來源 | 寫入密集，而且來源是瓶頸 | 如果快取在寫回之前故障，會有資料遺失的時間窗。需要你能站得住腳的持久性 |

### 負快取

也要快取*沒有*結果這件事。每次查找都未命中的鍵（在迴圈中探查不存在的使用者 ID、404 資源）會把每個請求都送到來源，這樣的快取只保護了順利路徑。

- 存放明確的「找不到」標記，TTL 要比正向項目**更短**
- 讓負快取的 TTL 夠短，使新建立的紀錄能及時出現
- 絕不讓來源*錯誤*變成負快取項目，否則一分鐘的失敗會變成許多分鐘

### 請求合併（蜂擁防護）

一次重新計算，N 個等待者。防止熱門鍵到期時把全部並行負載送到來源：

```typescript
const inFlight = new Map<string, Promise<unknown>>();

function loadOnce<T>(key: string, fetcher: () => Promise<T>): Promise<T> {
  const existing = inFlight.get(key) as Promise<T> | undefined;
  if (existing) return existing;
  const p = fetcher().finally(() => inFlight.delete(key));
  inFlight.set(key, p);
  return p;
}
```

對共用快取，同樣的概念需要分散式鎖，或使用 `stale-while-revalidate`，讓等待者取得過時的值而不是阻塞。

### 快取檢查清單
- [ ] 先量測過被快取的呼叫確實昂貴（快取快速的呼叫會多一次跳轉，卻毫無收穫）
- [ ] 讀寫比例足以證明快取合理（重複讀取遠多於寫入）
- [ ] 快取鍵包含回應所依賴的每個輸入：租戶、檢視者、語系、權限、feature flag
- [ ] 沒有用無法辨識使用者的鍵快取個別使用者資料
- [ ] 選定一種失效策略（TTL、事件／標籤或帶版本的鍵），而不是意外混用
- [ ] 寫下可接受的過時時間範圍，而不是由隨手輸入的 TTL 暗示
- [ ] 熱門鍵有蜂擁防護（合併、鎖或 `stale-while-revalidate`）
- [ ] 負結果以較短的 TTL 快取；絕不快取來源錯誤
- [ ] 已設定淘汰政策與記憶體上限（無上限的快取就是記憶體洩漏）
- [ ] 已監控命中率：沒人量測的快取只是假設，低命中率則是純粹的額外負擔
- [ ] 沒有快取任何一旦過時就是正確性 bug 的東西（餘額、權限、結帳時的庫存）

<a id="measurement-commands"></a>

## 量測指令

### INP 實地資料與 DevTools 工作流程

1. **先看實地資料**：最佳化之前，先查看 [CrUX Vis](https://developer.chrome.com/docs/crux/vis) 或你的 RUM 工具中真實使用者的 INP
2. **找出緩慢的互動**：開啟 DevTools → Performance 面板 → 在互動時錄製；尋找由點擊／按鍵觸發的長任務
3. **在中階 Android 上測試**：INP 問題往往只在較慢的硬體上浮現；使用實體裝置或 DevTools CPU 節流（4×–6× 減速）

```bash
# Lighthouse CLI
npx lighthouse http://localhost:3000 --output json --output-path ./report.json

# Bundle 分析
npx webpack-bundle-analyzer stats.json
# 或針對 Vite：
npx vite-bundle-visualizer

# 檢查 bundle 大小
npx bundlesize
```

```javascript
// 程式碼中的 Web Vitals
import { onLCP, onINP, onCLS } from 'web-vitals';
onLCP(console.log);
onINP(console.log);
onCLS(console.log);

// 帶有互動層級細節的 INP（attribution build）。attribution build
// 匯出相同的名稱，所以兩種 build 在同一個模組中使用時要取別名。
import { onINP as onINPWithAttribution } from 'web-vitals/attribution';
onINPWithAttribution(({ value, attribution }) => {
  const { interactionTarget, inputDelay, processingDuration, presentationDelay } = attribution;
  console.log({ value, interactionTarget, inputDelay, processingDuration, presentationDelay });
});
```

<a id="common-anti-patterns"></a>

## 常見反模式

| 反模式 | 影響 | 修正 |
|---|---|---|
| N+1 查詢 | 資料庫負載線性增長 | 使用 join、include 或批次載入 |
| 無上限的查詢 | 記憶體耗盡、逾時 | 一律分頁，加上 LIMIT |
| 缺少索引 | 資料增長時讀取變慢 | 為篩選／排序的欄位加上索引 |
| 沒讀查詢計畫就建立索引 | 付出寫入成本，讀取收益未經證實 | 前後都執行 `EXPLAIN ANALYZE`；計畫不變就還原 |
| 多餘／未使用的索引 | 每次寫入都為它們付出代價 | 稽核使用統計，移除沒人讀取的索引 |
| 每個請求一個連線池 | 在負載下耗盡 `max_connections` | 每個行程一個連線池；serverless 使用代理 |
| 快取鍵缺少檢視者 | 把一個使用者的資料送給另一個 | 以租戶、檢視者、語系、權限為鍵 |
| 無上限的快取 | 披著最佳化外衣的記憶體洩漏 | 設定淘汰政策與記憶體上限 |
| 熱門鍵的快取蜂擁 | 到期時來源承受全部並行負載 | 合併未命中，或使用 `stale-while-revalidate` |
| Layout thrashing | 卡頓、掉幀 | 先批次讀取 DOM，再批次寫入 |
| 未最佳化的圖片 | LCP 慢、浪費頻寬 | 使用 WebP、響應式尺寸、延遲載入 |
| 大型 bundle | Time to Interactive 慢 | Code split、tree shake、稽核依賴 |
| 阻擋主執行緒 | INP 不佳、UI 沒有回應 | 以 `scheduler.yield()` / `yieldToMain` 把長任務分塊，移到 Web Worker |
| 記憶體洩漏 | 記憶體不斷增長，最終當掉 | 清理 listener、interval、ref |
