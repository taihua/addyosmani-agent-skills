# 最佳化模式（Optimization Patterns）

`performance-optimization` skill 步驟 3 所列反模式的實作修正。skill 說明規則與要尋找的特徵；這個檔案展示其中一種具體實作。在步驟 2 找出瓶頸之後，再打開你需要的章節；它不是設計來從頭讀到尾的。

檢查清單、量測指令、TTFB 診斷與快取讀寫策略，位於 `../references/shared/performance-checklist.md`。

<a id="n1-queries-backend"></a>

## N+1 查詢（後端）

```typescript
// 不好：N+1，每個任務都查詢一次擁有者
const tasks = await db.tasks.findMany();
for (const task of tasks) {
  task.owner = await db.users.findUnique({ where: { id: task.ownerId } });
}

// 好：使用 join/include 的單一查詢
const tasks = await db.tasks.findMany({
  include: { owner: true },
});
```

<a id="unbounded-data-fetching"></a>

## 無上限的資料擷取

```typescript
// 不好：擷取所有紀錄
const allTasks = await db.tasks.findMany();

// 好：帶有限制的分頁。唯一的 `id` 用來打破平手，所以 createdAt 相同的列
// 不會在一頁重複出現，又在下一頁遺漏。
const tasks = await db.tasks.findMany({
  take: 20,
  skip: (page - 1) * 20,
  orderBy: [{ createdAt: 'desc' }, { id: 'desc' }],
});
```

<a id="queries-that-ignore-their-index"></a>

## 忽略索引的查詢

「加個索引」是猜測。查詢計畫才是量測：

```sql
EXPLAIN ANALYZE
SELECT id, title FROM tasks
WHERE owner_id = 42 ORDER BY created_at DESC LIMIT 20;
```

輸出中的三件事決定修正方式：

| 你看到什麼 | 代表什麼 |
|---|---|
| 在預期使用索引的大型資料表上出現 `Seq Scan` | 沒有可用於這個條件的索引 |
| 估計的 `rows=` 與實際相差一個數量級 | 統計資料過時；規劃器依據錯誤的資訊做選擇 |
| 掃描上方有 `Sort` 節點 | 索引涵蓋了篩選，但沒有涵蓋 `ORDER BY` |

依**查詢的形狀**建立索引，而不是孤立地看欄位。在複合索引中，等值欄位在前，接著是範圍或排序欄位：

```sql
CREATE INDEX idx_tasks_owner_created ON tasks (owner_id, created_at DESC);
```

**索引何時幫不上忙：**

| 情況 | 為什麼 |
|---|---|
| 低選擇性，且查詢的是主流值（95% 為 `active` 的 `status` 欄位，並以 `active` 篩選） | 循序掃描真的更便宜；規劃器會忽略索引。篩選稀少的值則正好相反，部分索引很適合它 |
| 前置萬用字元（`LIKE '%term'`） | B-tree 沒有前綴就無法定位；需要 trigram 或全文檢索 |
| 對欄位套用函式（`WHERE lower(email) = ?`） | 一般的欄位索引無法使用；改為對運算式建立索引 |
| 寫入密集的資料表 | 每個索引都對每次 `INSERT`/`UPDATE` 課稅；要量測寫入成本，而不只是讀取收益 |

之後重新執行 `EXPLAIN ANALYZE`。沒有改變計畫的索引就要還原（步驟 4），而且它不是免費的：每次寫入仍要付出成本。

<a id="connection-pool-exhaustion"></a>

## 連線池耗盡

特徵很獨特：**每個** endpoint 同時變慢，慢的時間花在等待連線而不是執行，而且資料庫回報大多是閒置的 session。

```typescript
// 不好：每個請求或每個模組一個連線池；在 serverless 下會乘上
// 實例數量，耗盡資料庫的連線限制
// 好：每個行程一個連線池，依資料庫的上限決定大小
const pool = new Pool({
  max: 10,                        // instances × max 必須低於 max_connections
  idleTimeoutMillis: 30_000,
  connectionTimeoutMillis: 5_000, // 快速失敗，而不是永遠排隊
});
```

**更大不等於更快。** 比資料庫能並行執行的更大的連線池，只是把佇列從你的 app 移到資料庫，更難看見。當實例數量沒有上限時（serverless、自動擴展），解法是能多工連線的代理（pgbouncer、RDS Proxy），而不是更高的 `max`。

<a id="missing-image-optimization-frontend"></a>

## 缺少圖片最佳化（前端）

```html
<!-- 不好：沒有尺寸，沒有格式最佳化 -->
<img src="/hero.jpg" />

<!-- 好：Hero／LCP 圖片，藝術指導 + 解析度切換，高優先順序 -->
<!--
  結合兩種技巧：
  - 藝術指導（media）：每個斷點使用不同的裁切／構圖
  - 解析度切換（srcset + sizes）：為每種螢幕密度提供合適的檔案大小
-->
<picture>
  <!-- 行動裝置：直向裁切（8:10） -->
  <source
    media="(max-width: 767px)"
    srcset="/hero-mobile-400.avif 400w, /hero-mobile-800.avif 800w"
    sizes="100vw"
    width="800"
    height="1000"
    type="image/avif"
  />
  <source
    media="(max-width: 767px)"
    srcset="/hero-mobile-400.webp 400w, /hero-mobile-800.webp 800w"
    sizes="100vw"
    width="800"
    height="1000"
    type="image/webp"
  />
  <!-- 桌面：橫向裁切（2:1） -->
  <source
    srcset="/hero-800.avif 800w, /hero-1200.avif 1200w, /hero-1600.avif 1600w"
    sizes="(max-width: 1200px) 100vw, 1200px"
    width="1200"
    height="600"
    type="image/avif"
  />
  <source
    srcset="/hero-800.webp 800w, /hero-1200.webp 1200w, /hero-1600.webp 1600w"
    sizes="(max-width: 1200px) 100vw, 1200px"
    width="1200"
    height="600"
    type="image/webp"
  />
  <img
    src="/hero-desktop.jpg"
    width="1200"
    height="600"
    fetchpriority="high"
    alt="Hero image description"
  />
</picture>

<!-- 好：首屏以下的圖片，延遲載入 + 非同步解碼 -->
<img
  src="/content.webp"
  width="800"
  height="400"
  loading="lazy"
  decoding="async"
  alt="Content image description"
/>
```

<a id="unnecessary-re-renders-react"></a>

## 不必要的重新渲染（React）

```tsx
// 不好：每次渲染都建立新物件，導致子元件重新渲染
function TaskList() {
  return <TaskFilters options={{ sortBy: 'date', order: 'desc' }} />;
}

// 好：穩定的參照
const DEFAULT_OPTIONS = { sortBy: 'date', order: 'desc' } as const;
function TaskList() {
  return <TaskFilters options={DEFAULT_OPTIONS} />;
}

// 對昂貴的元件使用 React.memo
const TaskItem = React.memo(function TaskItem({ task }: Props) {
  return <div>{/* 昂貴的渲染 */}</div>;
});

// 對昂貴的計算使用 useMemo
function TaskStats({ tasks }: Props) {
  const stats = useMemo(() => calculateStats(tasks), [tasks]);
  return <div>{stats.completed} / {stats.total}</div>;
}
```

<a id="large-bundle-size"></a>

## Bundle 過大

```typescript
// 現代打包工具（Vite、webpack 5+）會自動以 tree-shaking 處理具名 import，
// 前提是依賴提供 ESM，並在 package.json 中標示 `sideEffects: false`。
// 改變 import 風格之前先剖析：真正的收益來自拆分與延遲載入。

// 好：對繁重且少用的功能使用動態 import
const ChartLibrary = lazy(() => import('./ChartLibrary'));

// 好：以 Suspense 包住的路由層級 code splitting
const SettingsPage = lazy(() => import('./pages/Settings'));

function App() {
  return (
    <Suspense fallback={<Spinner />}>
      <SettingsPage />
    </Suspense>
  );
}
```

<a id="missing-caching-backend"></a>

## 缺少快取（後端）

快取那些產生成本高，而且讀取次數遠多於變更次數的東西。快取本來就快的查詢，會增加一次網路跳轉、一個資料過時的 bug，以及一項要維護的淘汰政策，卻換不到任何東西。

**刻意選擇分層：**

| 分層 | 誰看得到 | 何時使用 | 成本 |
|---|---|---|---|
| 行程內（`Map`、LRU） | 單一實例 | 小而熱門，且可接受各實例的資料過時 | 每個實例各自飄移；失效只能到達其中一個 |
| 共用（Redis、Memcached） | 所有實例 | 實例之間必須一致，或該值重新計算很昂貴 | 一次網路跳轉，以及另一個要執行與監控的服務 |
| CDN／邊緣 | 所有人，依 URL | 回應是公開的，而且同一個鍵的回應相同 | 失效是困難的部分；要假設你無法快速收回錯誤的回應 |

```typescript
// 快取經常讀取、很少變更的資料
const CACHE_TTL = 5 * 60 * 1000; // 5 分鐘
let cachedConfig: AppConfig | null = null;
let cacheExpiry = 0;

async function getAppConfig(): Promise<AppConfig> {
  if (cachedConfig && Date.now() < cacheExpiry) {
    return cachedConfig;
  }
  cachedConfig = await db.config.findFirst();
  cacheExpiry = Date.now() + CACHE_TTL;
  return cachedConfig;
}

// 靜態資源的 HTTP 快取標頭
app.use('/static', express.static('public', {
  maxAge: '1y',           // 快取 1 年
  immutable: true,        // 絕不重新驗證（在檔名中使用內容雜湊）
}));

// 依檢視者而異的 API 回應：`private` 讓它不會進入 CDN 與代理
app.get('/api/me', authenticate, (req, res) => {
  res.set('Cache-Control', 'private, max-age=300'); // 在這個使用者的瀏覽器中保留 5 分鐘
  res.json(req.user);
});

// 對每個檢視者都相同的回應：`public` 讓 CDN 可以共用它，即使請求經過認證
app.get('/api/plans', async (req, res) => {
  res.set('Cache-Control', 'public, max-age=300'); // 5 分鐘
  res.json(await planService.list());
});
```

**鍵的設計決定正確性。** 每個會改變回應的輸入都屬於鍵的一部分：租戶、語系、權限、feature flag。遺漏檢視者的鍵，就是把一個使用者的資料送給另一個使用者的方式，而它還會被當成效能勝利出貨。

**選擇一種失效策略，而不是三種：**

| 策略 | 取捨 |
|---|---|
| TTL | 最簡單。你接受最長等於 TTL 的過時，所以要明確寫出可接受的時間範圍 |
| 以事件或標籤為基礎 | 寫入時就更新，但寫入者現在必須知道快取的拓撲 |
| 帶版本的鍵（`user:42:profile:v7`） | 永遠不需要失效，只是不再讀取舊鍵。在淘汰之前會占用記憶體 |

**防範蜂擁（stampede）。** 熱門鍵到期時，所有並行請求同時未命中，來源一次承受全部負載，快取就這樣從防止中斷變成造成中斷。由單一請求重新計算時先提供過時資料（`stale-while-revalidate`），或把並行的未命中合併到一個進行中的 promise 後面，讓 N 個等待者只造成一次重新計算。

**不要快取：** 任何一旦過時就是正確性 bug 的東西（餘額、權限、結帳時的庫存），或使用無法辨識使用者的鍵存放的個別使用者資料。請求合併、寫入策略、負快取與快取檢查清單，請見 `../references/shared/performance-checklist.md#caching-strategies`。
