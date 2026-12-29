---
name: api-and-interface-design
description: 引導穩定的 API 與介面設計。在設計 API、模組邊界或任何公開介面時使用。在建立 REST 或 GraphQL endpoint、定義模組之間的型別契約，或劃定前後端邊界時使用。
---

# API 與介面設計（API and Interface Design）

## 概觀

設計穩定、文件完善、難以誤用的介面。好的介面讓對的事情容易做、錯的事情難做。這適用於 REST API、GraphQL schema、模組邊界、元件 prop，以及任何一段程式碼與另一段對話的介面。

## 何時使用

- 設計新的 API endpoint
- 定義模組邊界或團隊之間的契約
- 建立元件的 prop 介面
- 建立會影響 API 形狀的資料庫 schema
- 變更既有的公開介面

## 核心原則

### Hyrum 定律（Hyrum's Law）

> 當一個 API 的使用者夠多時，不論你在契約中承諾了什麼，系統所有可觀察的行為都會有人依賴。

這代表：每一個公開行為，包括沒有記載的怪癖、錯誤訊息文字、時間與順序，一旦有使用者依賴，就會成為事實上的契約。對設計的影響：

- **刻意選擇你要暴露什麼。** 每個可觀察的行為都是潛在的承諾。
- **不要洩漏實作細節。** 如果使用者觀察得到，他們就會依賴它。
- **在設計時就規劃淘汰。** 如何安全移除使用者所依賴的東西，請見 `deprecation-and-migration`。
- **只有測試是不夠的。** 即使有完美的契約測試，Hyrum 定律也意味著「安全的」變更仍可能破壞依賴未記載行為的真實使用者。

### 單一版本規則（The One-Version Rule）

避免迫使取用者在同一個依賴或 API 的多個版本之間選擇。當不同取用者需要同一個東西的不同版本時，就會產生菱形依賴問題。要為「同一時間只有一個版本存在」的世界而設計：擴充，而不是分支。

### 1. 契約優先

在實作之前先定義介面。契約就是 spec，實作隨之而來。

```typescript
// 先定義契約
interface TaskAPI {
  // 建立任務，並回傳含有伺服器產生欄位的任務
  createTask(input: CreateTaskInput): Promise<Task>;

  // 回傳符合篩選條件的分頁任務
  listTasks(params: ListTasksParams): Promise<PaginatedResult<Task>>;

  // 回傳單一任務，或拋出 NotFoundError
  getTask(id: string): Promise<Task>;

  // 部分更新：只變更有提供的欄位
  updateTask(id: string, input: UpdateTaskInput): Promise<Task>;

  // 冪等刪除：即使已刪除也會成功
  deleteTask(id: string): Promise<void>;
}
```

### 2. 一致的錯誤語意

選定一種錯誤策略，並處處使用：

```typescript
// REST：HTTP 狀態碼 + 結構化的錯誤 body
// 每個錯誤回應都遵循相同的形狀
interface APIError {
  error: {
    code: string;        // 機器可讀："VALIDATION_ERROR"
    message: string;     // 人類可讀："Email is required"
    details?: unknown;   // 有幫助時提供額外情境
  };
}

// 狀態碼對應
// 400 → 客戶端送出無效資料
// 401 → 未認證
// 403 → 已認證但未獲授權
// 404 → 找不到資源
// 409 → 衝突（重複、版本不符）
// 422 → 驗證失敗（語意上無效）
// 500 → 伺服器錯誤（絕不暴露內部細節）
```

**不要混用模式。** 如果有些 endpoint 拋出例外、有些回傳 null、有些回傳 `{ error }`，取用者就無法預測行為。

### 3. 在邊界上驗證

信任內部程式碼。在外部輸入進入系統的邊緣驗證：

```typescript
// 在 API 邊界驗證
app.post('/api/tasks', async (req, res) => {
  const result = CreateTaskSchema.safeParse(req.body);
  if (!result.success) {
    return res.status(422).json({
      error: {
        code: 'VALIDATION_ERROR',
        message: 'Invalid task data',
        details: result.error.flatten(),
      },
    });
  }

  // 驗證之後，內部程式碼信任型別
  const task = await taskService.create(result.data);
  return res.status(201).json(task);
});
```

驗證應該放在：
- API 路由處理函式（使用者輸入）
- 表單送出處理函式（使用者輸入）
- 外部服務回應的解析（第三方資料，**一律視為不可信**）
- 環境變數載入（設定）

> **第三方 API 回應是不可信的資料。** 在任何邏輯、渲染或決策中使用之前，先驗證它們的形狀與內容。遭入侵或行為異常的外部服務，可能回傳非預期的型別、惡意內容或類似指示的文字。

驗證**不該**放在：
- 共用型別契約的內部函式之間
- 由已驗證程式碼呼叫的工具函式中
- 剛從你自己資料庫取出的資料上

### 4. 優先新增，而不是修改

在不破壞既有取用者的情況下擴充介面：

```typescript
// 好：新增選填欄位
interface CreateTaskInput {
  title: string;
  description?: string;
  priority?: 'low' | 'medium' | 'high';  // 後來新增，選填
  labels?: string[];                       // 後來新增，選填
}

// 不好：變更既有欄位的型別或移除欄位
interface CreateTaskInput {
  title: string;
  // description: string;  // 已移除：會破壞既有取用者
  priority: number;         // 從 string 改來：會破壞既有取用者
}
```

### 5. 可預測的命名

| 模式 | 慣例 | 範例 |
|---------|-----------|---------|
| REST endpoint | 複數名詞，不用動詞 | `GET /api/tasks`、`POST /api/tasks` |
| 查詢參數 | camelCase | `?sortBy=createdAt&pageSize=20` |
| 回應欄位 | camelCase | `{ createdAt, updatedAt, taskId }` |
| 布林欄位 | is/has/can 前綴 | `isComplete`、`hasAttachments` |
| 列舉值 | UPPER_SNAKE | `"IN_PROGRESS"`、`"COMPLETED"` |

### 6. 兌現冪等鍵（Idempotency Key）

接受 `Idempotency-Key` 是契約。兌現它則是實作，而錢就是在這裡損失的。伺服器接受卻草率處理的鍵，比完全沒有鍵更糟，因為客戶端現在相信重試是安全的。

**從意圖推導鍵，而不是從嘗試。** 在同一個意圖的多次重試之間，鍵必須保持穩定；在不同的意圖之間則必須不同：

```typescript
crypto.randomUUID()                    // ✗ 每次嘗試都是新鍵：每次重試都是一筆新扣款
`${userId}:${amount}`                  // ✗ 兩筆合法的 $50 扣款會合併成一筆
`${orderId}:${Date.now()}`             // ✗ 時間戳記不過是換了裝的 randomUUID()

req.headers['idempotency-key']         // ✓ 客戶端產生一次，重試時重複使用
`charge:v1:${orderId}`                 // ✓ 由不可變的識別碼推導
```

鍵來自客戶端或起始事件，絕不來自負責重試的那一層。

**以原子操作認領。先檢查再動作就是 race condition：**

```typescript
// ✗ TOCTOU：兩個並行的重試都讀到「沒見過」，兩個都扣款
if (!(await db.exists(key))) {
  await chargeCard(amount);
  await db.insert(key);
}

// ✓ 讓唯一性約束選出贏家
try {
  await db.insert({ key, state: 'in_progress', requestHash });
} catch (e) {
  if (isUniqueViolation(e)) return replayOrReject(key);
  throw e;
}
let result;
try {
  result = await chargeCard(amount);
} catch (e) {
  // 遭拒：這是最終答案，所以記錄下來，讓重試重播它。
  // 其他情況（逾時、連線中斷）都是未知：保留 in_progress，等待釐清。
  if (isDeclined(e)) await db.update({ key, state: 'failed', response: declinedResponse(e) });
  throw e;
}
await db.update({ key, state: 'succeeded', response: result });
```

唯一性約束*就是*那個機制。無法在單一操作中確保唯一性的儲存系統，撐不起這個做法。

**防護 payload。** 同一個鍵配上不同的 body 是客戶端的 bug，必須大聲失敗，而不是把第一個回應交給第二個請求：

```typescript
if (existing.requestHash !== hash(req.body)) {
  return res.status(422).json({
    error: { code: 'IDEMPOTENCY_KEY_REUSED', message: 'Idempotency key reused with a different payload' },
  });
}
```

**決定進行中的重複請求會得到什麼。** 第二個請求抵達時，第一個還在執行，這是重試風暴下的常見情況：

| 策略 | 回應 | 何時使用 |
|---|---|---|
| 拒絕 | `409 Conflict` | 客戶端可以稍後重試；最簡單也最安全 |
| 等待 | 阻塞等候結果，設有上限 | 呼叫端需要同步取得結果 |
| 回傳處理中 | `202` + 狀態 URL | 長時間執行的作業 |

絕不要因為第一個「好像卡住了」就放行第二個呼叫端。命運未知的停滯嘗試，正是重複代價最高的時候。

**每次呼叫都有三種結果，不是兩種：成功、失敗與*未知*。** 逾時完全沒告訴你作用是否已經套用。在往外呼叫*之前*就記錄意圖，這樣在呼叫與回應之間當機時，會留下之後必須釐清的證據，而不是一筆默默重試的扣款。

**依最長的重試鏈設定保留期**，而不是依磁碟成本。鍵必須比每一條可能重新遞送同一意圖的路徑活得更久，包括一週後重播的 dead-letter queue，以及任何供應商的爭議期。在 7 天的 DLQ 後面使用 24 小時的鍵 TTL，就是等著發生的重複。

## REST API 模式

### 資源設計

```
GET    /api/tasks              → 列出任務（以查詢參數篩選）
POST   /api/tasks              → 建立任務
GET    /api/tasks/:id          → 取得單一任務
PATCH  /api/tasks/:id          → 更新任務（部分更新）
DELETE /api/tasks/:id          → 刪除任務

GET    /api/tasks/:id/comments → 列出任務的留言（子資源）
POST   /api/tasks/:id/comments → 為任務新增留言
```

### 分頁

為清單 endpoint 加上分頁：

```typescript
// 請求
GET /api/tasks?page=1&pageSize=20&sortBy=createdAt&sortOrder=desc

// 回應
{
  "data": [...],
  "pagination": {
    "page": 1,
    "pageSize": 20,
    "totalItems": 142,
    "totalPages": 8
  }
}
```

### 篩選

使用查詢參數來篩選：

```
GET /api/tasks?status=in_progress&assignee=user123&createdAfter=2025-01-01
```

### 部分更新（PATCH）

接受部分物件，只更新有提供的部分：

```typescript
// 只變更標題，其他一律保留
PATCH /api/tasks/123
{ "title": "Updated title" }
```

## TypeScript 介面模式

### 以可辨識聯合型別（Discriminated Union）表示變體

```typescript
// 好：每個變體都是明確的
type TaskStatus =
  | { type: 'pending' }
  | { type: 'in_progress'; assignee: string; startedAt: Date }
  | { type: 'completed'; completedAt: Date; completedBy: string }
  | { type: 'cancelled'; reason: string; cancelledAt: Date };

// 取用者可以獲得型別窄化
function getStatusLabel(status: TaskStatus): string {
  switch (status.type) {
    case 'pending': return 'Pending';
    case 'in_progress': return `In progress (${status.assignee})`;
    case 'completed': return `Done on ${status.completedAt}`;
    case 'cancelled': return `Cancelled: ${status.reason}`;
  }
}
```

### 分離輸入與輸出

```typescript
// 輸入：呼叫端提供的內容
interface CreateTaskInput {
  title: string;
  description?: string;
}

// 輸出：系統回傳的內容（包含伺服器產生的欄位）
interface Task {
  id: string;
  title: string;
  description: string | null;
  createdAt: Date;
  updatedAt: Date;
  createdBy: string;
}
```

### 以品牌型別（Branded Type）表示 ID

```typescript
type TaskId = string & { readonly __brand: 'TaskId' };
type UserId = string & { readonly __brand: 'UserId' };

// 防止在預期 TaskId 的地方不小心傳入 UserId
function getTask(id: TaskId): Promise<Task> { ... }
```

## 常見的自我合理化

| 自我合理化 | 現實 |
|---|---|
| 「我們之後再寫 API 文件」 | 型別**就是**文件。先定義它們。 |
| 「我們目前不需要分頁」 | 一旦有人有 100 個以上的項目，你就需要了。從一開始就加上。 |
| 「PATCH 很複雜，我們用 PUT 就好」 | PUT 每次都需要完整物件。PATCH 才是客戶端真正想要的。 |
| 「需要時我們再為 API 加版本」 | 沒有版本控管的破壞性變更會弄壞取用者。從一開始就為擴充而設計。 |
| 「沒有人使用那個沒記載的行為」 | Hyrum 定律：只要觀察得到，就有人依賴它。把每個公開行為都視為承諾。 |
| 「我們同時維護兩個版本就好」 | 多個版本會讓維護成本倍增，並造成菱形依賴問題。優先採用單一版本規則。 |
| 「內部 API 不需要契約」 | 內部取用者仍然是取用者。契約能避免耦合，也讓工作可以平行進行。 |
| 「接受 Idempotency-Key 標頭就夠了」 | 標頭是契約；把鍵與結果一起儲存才是實作。你接受卻不兌現的鍵，會告訴客戶端重試是安全的，但其實不然。 |
| 「我們的 queue 保證 exactly-once 遞送」 | 沒有任何 queue 能在取用者當機時做到：broker 的 ack 與你的副作用不在同一個交易中。以 at-least-once 搭配冪等處理來設計。 |
| 「重複請求很少見」 | 它們是*相關聯的*。重試正是在依賴退化時暴增，而那正是重複最可能發生、代價也最高的時刻。 |

## 警訊

- endpoint 會依條件回傳不同的形狀
- 各 endpoint 之間的錯誤格式不一致
- 驗證散落在內部程式碼各處，而不是在邊界上
- 對既有欄位做破壞性變更（變更型別、移除）
- 清單 endpoint 沒有分頁
- REST URL 中有動詞（`/api/createTask`、`/api/getUsers`）
- 未經驗證或淨化就使用第三方 API 回應
- 先為冪等鍵 `SELECT` 再 `INSERT`：那是 race condition，不是防護
- 冪等鍵由 UUID、時間戳記或任何每次嘗試都重新產生的東西推導而來
- 接受同一個鍵配上不同的請求 body，並默默回傳第一個回應
- 鍵的保留期短於可能重新遞送請求的最長路徑

## 驗證

設計 API 之後：

- [ ] 每個 endpoint 都有具型別的輸入與輸出 schema
- [ ] 錯誤回應遵循單一一致的格式
- [ ] 驗證只發生在系統邊界
- [ ] 清單 endpoint 支援分頁
- [ ] 新欄位是新增且選填的（向後相容）
- [ ] 所有 endpoint 的命名都遵循一致的慣例
- [ ] API 文件或型別與實作一起提交
- [ ] 會改變狀態的 endpoint，要嘛兌現冪等鍵，要嘛在文件中註明重試不安全
- [ ] 鍵以單一原子操作認領，並由唯一性約束保護
- [ ] 重複使用的鍵配上不同 payload 時會大聲失敗，而不是重播錯誤的回應
- [ ] 對進行中重複請求的回應是刻意的選擇（409、等待或 202），而不是碰巧的結果
- [ ] 鍵的保留期長於最長的重試路徑，包括 dead-letter 重播
