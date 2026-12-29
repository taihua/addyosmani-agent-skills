# 強化模式（Hardening Patterns）

`security-and-hardening` skill 的程式碼模式與決策輔助。skill 說明每條規則；這個檔案展示其中一種具體實作。寫到那段程式碼時，再打開你需要的章節；它不是設計來從頭讀到尾的。

共用的檢查清單（威脅建模、commit 前檢查、安全標頭、CORS、套件管理器對照表、安裝腳本關卡，以及 OWASP 快速參考表）位於 `../references/shared/security-checklist.md`。

## OWASP Top 10 防範模式

這些是防範模式，不是排名。2025 年的排序請見 `../references/shared/security-checklist.md#owasp-top-10-quick-reference` 的快速參考表。

<a id="injection"></a>

### 注入（Injection）

```typescript
// 不好：透過字串串接造成 SQL injection
const query = `SELECT * FROM users WHERE id = '${userId}'`;

// 好：參數化查詢
const user = await db.query('SELECT * FROM users WHERE id = $1', [userId]);

// 好：使用參數化輸入的 ORM
const user = await prisma.user.findUnique({ where: { id: userId } });
```

<a id="broken-authentication"></a>

### 認證失效（Broken Authentication）

```typescript
// 密碼雜湊
import { hash, compare } from 'bcrypt';

const SALT_ROUNDS = 12;
const hashedPassword = await hash(plaintext, SALT_ROUNDS);
const isValid = await compare(plaintext, hashedPassword);

// Session 管理
const SESSION_SECRET = process.env.SESSION_SECRET;  // 來自環境，而不是程式碼
if (!SESSION_SECRET) throw new Error('SESSION_SECRET not configured');
app.use(session({
  secret: SESSION_SECRET,
  resave: false,
  saveUninitialized: false,
  cookie: {
    httpOnly: true,     // 無法透過 JavaScript 存取
    secure: true,       // 僅限 HTTPS
    sameSite: 'lax',    // CSRF 防護
    maxAge: 24 * 60 * 60 * 1000,  // 24 小時
  },
}));
```

<a id="cross-site-scripting-xss"></a>

### 跨網站腳本攻擊（XSS）

```typescript
// 不好：把使用者輸入當成 HTML 渲染
element.innerHTML = userInput;

// 好：使用框架的自動跳脫（React 預設如此）
return <div>{userInput}</div>;

// 如果一定要渲染 HTML，先淨化
import DOMPurify from 'dompurify';
const clean = DOMPurify.sanitize(userInput);
```

<a id="broken-access-control"></a>

### 存取控制失效（Broken Access Control）

```typescript
import { z } from 'zod';

// 擁有者可以變更的欄位。z.object 會丟棄其他所有鍵（ownerId、id……）。
const UpdateTaskSchema = z.object({
  title: z.string().max(200).trim().min(1),
  description: z.string().max(2000),
  priority: z.enum(['low', 'medium', 'high']),
}).partial();

// 一律檢查授權，而不只是認證
app.patch('/api/tasks/:id', authenticate, async (req, res) => {
  const task = await taskService.findById(req.params.id);
  if (!task) {
    return res.status(404).json({
      error: { code: 'NOT_FOUND', message: 'Task not found' }
    });
  }

  // 檢查已認證的使用者是否擁有這項資源
  if (task.ownerId !== req.user.id) {
    return res.status(403).json({
      error: { code: 'FORBIDDEN', message: 'Not authorized to modify this task' }
    });
  }

  // 只更新允許的欄位。直接傳入 req.body 會讓
  // 呼叫端設定 ownerId，把任務移到另一個使用者的帳號。
  const result = UpdateTaskSchema.safeParse(req.body);
  if (!result.success) {
    return res.status(422).json({
      error: { code: 'VALIDATION_ERROR', message: 'Invalid input' }
    });
  }
  const updated = await taskService.update(req.params.id, result.data);
  return res.json(updated);
});
```

<a id="security-misconfiguration"></a>

### 安全設定錯誤（Security Misconfiguration）

```typescript
// 安全標頭（Express 使用 helmet）
import helmet from 'helmet';
app.use(helmet());

// 內容安全政策（CSP）
app.use(helmet.contentSecurityPolicy({
  directives: {
    defaultSrc: ["'self'"],
    scriptSrc: ["'self'"],
    styleSrc: ["'self'", "'unsafe-inline'"],  // 可以的話就收緊
    imgSrc: ["'self'", 'data:', 'https:'],
    connectSrc: ["'self'"],
  },
}));

// CORS：限制為已知來源
app.use(cors({
  origin: process.env.ALLOWED_ORIGINS?.split(',') || 'http://localhost:3000',
  credentials: true,
}));
```

<a id="sensitive-data-exposure"></a>

### 敏感資料外洩（Sensitive Data Exposure）

```typescript
// 絕不在 API 回應中回傳敏感欄位
function sanitizeUser(user: UserRecord): PublicUser {
  const { passwordHash, resetToken, ...publicFields } = user;
  return publicFields;
}

// 機密使用環境變數
const API_KEY = process.env.STRIPE_API_KEY;
if (!API_KEY) throw new Error('STRIPE_API_KEY not configured');
```

<a id="server-side-request-forgery-ssrf"></a>

### 伺服器端請求偽造（SSRF）

只要伺服器會擷取受使用者影響的 URL（webhook、「從 URL 匯入」、圖片代理、連結預覽），攻擊者就能把它對準內部服務（雲端 metadata、`localhost`、私有 IP）。

**不完整的範例：只有 URL 預先驗證。** 以下檢查會在驗證時拒絕不允許的 URL 與位址，但沒有把後續的連線綁定到那些位址。不要把它當成完整的 SSRF 防禦複製使用。

```typescript
// 不好：使用者給什麼就擷取什麼
await fetch(req.body.webhookUrl);

// 部分防護：以 allowlist 限制 scheme + host，在連線前拒絕私有／保留 IP
import { lookup } from 'node:dns/promises';
import ipaddr from 'ipaddr.js';

const ALLOWED_HOSTS = new Set(['hooks.example.com']);

async function prevalidateUrl(raw: string): Promise<URL> {
  const url = new URL(raw);
  if (url.protocol !== 'https:') throw new Error('https only');
  if (!ALLOWED_HOSTS.has(url.hostname)) throw new Error('host not allowed');
  // 解析「所有」紀錄；只要有一個私有／保留位址就不通過檢查。
  const addrs = await lookup(url.hostname, { all: true });
  if (addrs.some((a) => ipaddr.parse(a.address).range() !== 'unicast')) {
    throw new Error('private/reserved IP');
  }
  return url;
}

// 不完整：fetch 會再次解析 DNS；檢查過的位址並沒有被固定。
await fetch(await prevalidateUrl(req.body.webhookUrl), { redirect: 'error' });
```

`range() !== 'unicast'` 檢查涵蓋 IPv4 與 IPv6 的 loopback、link-local `169.254.169.254`（雲端 metadata，頭號 SSRF 目標）、私有與 unique-local 範圍。

**用於不可信的 URL 之前，先補上檢查與連線之間的落差。** 使用短 TTL 紀錄的攻擊者，可以在驗證與連線之間重新綁定到內部 IP。請使用只連線到已驗證位址的 HTTP transport，或在連線時強制執行目的地政策的過濾 transport。保留原始主機名稱供 HTTP `Host` 標頭、TLS SNI 與憑證驗證使用；維持停用重新導向，並對重試與備援連線強制執行相同政策。請見 [OWASP SSRF Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html#domain-name)。

## 輸入驗證模式

<a id="schema-validation-at-boundaries"></a>

### 在邊界進行 Schema 驗證

```typescript
import { z } from 'zod';

const CreateTaskSchema = z.object({
  title: z.string().max(200).trim().min(1),
  description: z.string().max(2000).optional(),
  priority: z.enum(['low', 'medium', 'high']).default('medium'),
  dueDate: z.string().datetime().optional(),
});

// 在路由處理函式中驗證
app.post('/api/tasks', async (req, res) => {
  const result = CreateTaskSchema.safeParse(req.body);
  if (!result.success) {
    return res.status(422).json({
      error: {
        code: 'VALIDATION_ERROR',
        message: 'Invalid input',
        details: result.error.flatten(),
      },
    });
  }
  // result.data 現在已具型別並通過驗證
  const task = await taskService.create(result.data);
  return res.status(201).json(task);
});
```

<a id="file-upload-safety"></a>

### 檔案上傳安全

```typescript
// 限制檔案類型與大小
const ALLOWED_TYPES = ['image/jpeg', 'image/png', 'image/webp'];
const MAX_SIZE = 5 * 1024 * 1024; // 5MB

function validateUpload(file: UploadedFile) {
  if (!ALLOWED_TYPES.includes(file.mimetype)) {
    throw new ValidationError('File type not allowed');
  }
  if (file.size > MAX_SIZE) {
    throw new ValidationError('File too large (max 5MB)');
  }
  // 不要信任副檔名：如果很關鍵，就檢查 magic bytes
}
```

<a id="destructive-operations-on-derived-paths"></a>

### 對推導出的路徑執行破壞性操作

刪除、搬移或覆寫的安全程度，取決於指定目標的那個值。從核心、job payload 或同層服務讀到這個值，只證明它*從哪裡抵達*，不證明*誰寫了它*；另一個行程的命令列，和表單欄位一樣可由攻擊者控制。形狀檢查（「絕對路徑，至少一層目錄深」）證明的是格式良好，卻會被誤認為授權；清理程序就是這樣刪掉根目錄而不是葉目錄的。

在破壞性呼叫之前，三項都必須成立：解析後的目標位於 **allowlist 中的根目錄**之下（解析符號連結後再比較，絕不用原始字串比較）；它至少在該根目錄**下一層**，所以根目錄本身永遠不會是目標；而且它帶有**屬於你的證據**，並且要在操作*之前*、也在任何會移除該證據的拆除動作之前讀取，否則「不存在」與「不是我的」就無法區分。拒絕時，記錄被拒的目標並停止：退回到更廣的預設路徑的清理，正是這項防護要避免的失敗。實作範例請見 `../references/shared/security-checklist.md#destructive-path-operations`。

有兩個限制，因為這項檢查讀起來比實際更強。目錄樹內的標記是自我證明：任何能寫入該處的東西也能寫入標記，所以預期的擁有者必須來自已認證的狀態，而且標記需要完整性保護（限制性的擁有權，或 MAC），才能算是授權。此外，只要不可信的行程能替換上層目錄，先解析路徑、再對*名稱*操作就是檢查與使用之間的 race：在共用 volume 上，要以描述元持有目標，並使用不跟隨連結、限定在根目錄之下的操作，或確保目錄階層在期間內不會改變。

<a id="dependency-audit-triage"></a>

## 依賴稽核分流

套件管理器的稽核回報的是已知公告；它們無法證明套件值得信任，也無法證明有漏洞的程式碼可以到達。使用這棵決策樹：

```
原生的套件管理器稽核回報漏洞
├── 嚴重程度：critical 或 high
│   ├── 有漏洞的程式碼在執行、建置、測試或部署路徑中可到達嗎？
│   │   ├── 是 --> 立即修正（更新、修補或替換依賴）
│   │   └── 否（已確認在那些路徑中都未使用） --> 盡快修正，但不阻擋
│   └── 有可用的修正嗎？
│       ├── 有 --> 更新到已修補的版本
│       └── 沒有 --> 尋找替代做法、考慮替換依賴，或加入 allowlist 並附上審查日期
├── 嚴重程度：moderate
│   ├── 在正式環境可到達？ --> 在下一個發布週期修正
│   └── 僅限開發？ --> 方便時修正，記錄在 backlog
└── 嚴重程度：low
    └── 記錄下來，在例行依賴更新時修正
```

**關鍵問題：**
- 你的程式碼路徑真的會呼叫有漏洞的函式嗎？
- 這個依賴是執行期依賴，還是僅限開發？
- 以你的部署情境來說，這個漏洞可被利用嗎（例如純客戶端 app 中的伺服器端漏洞）？

延後修正時，記錄原因並設定審查日期。

<a id="rate-limiting"></a>

## 速率限制

```typescript
import rateLimit from 'express-rate-limit';

// 一般 API 速率限制
app.use('/api/', rateLimit({
  windowMs: 15 * 60 * 1000, // 15 分鐘
  max: 100,                   // 每個時間窗 100 個請求
  standardHeaders: true,
  legacyHeaders: false,
}));

// 認證 endpoint 使用更嚴格的限制
app.use('/api/auth/', rateLimit({
  windowMs: 15 * 60 * 1000,
  max: 10,  // 每 15 分鐘 10 次嘗試
}));
```

**一旦有超過一個行程，就在共用儲存中計數。** `express-rate-limit` 預設把計數器放在行程記憶體中。在負載平衡器後面，每個實例各自計數，所以實際限制是 `max × instances`；在 serverless 或邊緣執行環境，每次新的呼叫都從零開始，上方的認證限制可能永遠不會觸發。請傳入共用的 `store`（透過 `rate-limit-redis` 使用 Redis），或在無法維持長時間 TCP 連線的地方使用以 HTTP 為基礎的限制器（例如 `@upstash/ratelimit`）：

```typescript
import { Ratelimit } from '@upstash/ratelimit';
import { Redis } from '@upstash/redis';

const authLimiter = new Ratelimit({
  redis: Redis.fromEnv(),                       // UPSTASH_REDIS_REST_URL + _TOKEN
  limiter: Ratelimit.slidingWindow(10, '15 m'), // 所有實例合計每 15 分鐘 10 次嘗試
});
const { success } = await authLimiter.limit(`login:${req.ip}`);
if (!success) return res.status(429).end();
```

**以客戶端為鍵，而不是代理。** 上方兩個限制器都以 `req.ip` 為鍵。在負載平衡器或反向代理後面，除非告訴 Express 有代理存在，否則它回報的是代理的位址，於是所有使用者共用一個計數器：任何人登入失敗十次，就會對所有人回傳 429。把 `trust proxy` 設為 app 前方的代理數量：

```typescript
app.set('trust proxy', 1); // 前方有一個負載平衡器；請配合你的跳轉數
```

不要設為 `true`：那會讀取 `X-Forwarded-For` 最左邊的項目，而那是客戶端寫的，所以每個請求都能宣稱自己是新的 IP 而跳過限制。客戶端直接連線時，就不要設定。session cookie 的 `secure: true` 也需要相同的設定，否則 Express 看到的是代理的純 HTTP 跳轉，永遠不會送出 cookie。

<a id="secrets-management"></a>

## 機密管理

```
.env 檔案：
  ├── .env.example  → 已提交（含占位值的範本）
  ├── .env          → 不提交（含真實機密）
  └── .env.local    → 不提交（本機覆寫）

.gitignore 必須包含：
  .env
  .env.local
  .env.*.local
  *.pem
  *.key
```

**提交之前一律檢查：**
```bash
# 檢查不小心暫存的機密：只印出暫存 diff 相符的檔案名稱，
# 所以原始值永遠不會出現在終端機輸出或 agent 的
# 工具日誌中。只要有輸出，就在提交前檢視那些檔案。
git diff --cached -i -G'password|secret|api_key|token' --name-only
```

**如果機密曾經被提交，就輪替它。** 刪除那一行或改寫歷史並不夠；要假設它一到達遠端就已經外洩。先撤銷並重新核發金鑰，再從歷史中清除。

<a id="data-classification"></a>

## 資料分類

新增欄位時就把個人資料分類，這樣之後的匯出與刪除請求才找得到它：

| 類別 | 範例 | 處理方式 |
|---|---|---|
| **非個人** | 彙總、匿名化的計數 | 一般處理 |
| **個人（PII）** | 姓名、email、IP、裝置／使用者 ID | 最小化、存取控制、納入匯出／刪除 |
| **敏感** | 健康、財務、位置、生物特徵、政府身分證件、任何與未成年人有關的資料 | 需要額外的蒐集依據、更嚴格的存取，通常需要加密 + 稽核日誌 |

<a id="llm-output-handling"></a>

## LLM 輸出處理

```typescript
// 不好：把模型輸出當成命令或標記信任
const sql = await llm.generate(`Write SQL for: ${userQuestion}`);
await db.query(sql);                                   // 任意查詢執行
container.innerHTML = await llm.reply(userMessage);   // 透過模型造成的 stored XSS

// 好：模型輸出是資料：先防禦性解析，再驗證，再編碼
let intent;
try {
  intent = CommandSchema.parse(JSON.parse(await llm.replyJson(userMessage)));
} catch {
  throw new ValidationError('unexpected model output'); // JSON.parse 或 schema 失敗
}
await runAllowlistedAction(intent.action, intent.params);
container.textContent = await llm.reply(userMessage);
```
