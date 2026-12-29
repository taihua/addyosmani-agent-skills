# 安全檢查清單（Security Checklist）

Web 應用程式安全的快速參考。請搭配 `security-and-hardening` skill 使用。

## 目錄

- [威脅建模（從這裡開始）](#threat-modeling-start-here)
- [Commit 前檢查](#pre-commit-checks)
- [認證](#authentication)
- [授權](#authorization)
- [輸入驗證](#input-validation)
- [安全標頭](#security-headers)
- [CORS 設定](#cors-configuration)
- [資料保護](#data-protection)
- [依賴安全](#dependency-security)
- [AI／LLM 安全](#ai--llm-security)
- [錯誤處理](#error-handling)
- [OWASP Top 10 快速參考](#owasp-top-10-quick-reference)
- [LLM 版 OWASP Top 10 快速參考](#owasp-top-10-for-llms-quick-reference)

<a id="threat-modeling-start-here"></a>

## 威脅建模（從這裡開始）

動用控制措施之前，花五分鐘像攻擊者一樣思考：

- [ ] 已描繪信任邊界（請求、上傳、webhook、第三方 API、LLM 輸出，以及由你無法控制的行程所寫的本機值）
- [ ] 已列出資產（憑證、PII、付款資料、管理操作、資金流動）
- [ ] 已對每個邊界執行 STRIDE（冒充、竄改、否認、資訊揭露、DoS、權限提升）
- [ ] 已在使用案例旁寫下濫用案例（「我會怎麼濫用它？」）

<a id="pre-commit-checks"></a>

## Commit 前檢查

- [ ] 程式碼中沒有機密（`git diff --cached -i -G'password|secret|api_key|token' --name-only`：只列出暫存 diff 相符的檔名，絕不列出值本身；只要有輸出，就在提交前檢視那些檔案）
- [ ] `.gitignore` 涵蓋：`.env`、`.env.local`、`*.pem`、`*.key`
- [ ] `.env.example` 使用占位值（不是真實機密）

<a id="authentication"></a>

## 認證

- [ ] 密碼以 bcrypt（≥12 輪）、scrypt 或 argon2 雜湊
- [ ] Session cookie：`httpOnly`、`secure`、`sameSite: 'lax'`
- [ ] 已設定 session 到期（合理的 max-age）
- [ ] 登入 endpoint 有速率限制（每 15 分鐘 ≤10 次嘗試）
- [ ] 重設密碼 token：有時效（≤1 小時）、只能使用一次
- [ ] 多次失敗後鎖定帳號（選用，並附通知）
- [ ] 敏感操作支援 MFA（選用但建議）

<a id="authorization"></a>

## 授權

- [ ] 每個受保護的 endpoint 都檢查認證
- [ ] 每次資源存取都檢查擁有權／角色（防止 IDOR）
- [ ] 管理 endpoint 需要驗證管理員角色
- [ ] API 金鑰限縮為最低必要權限
- [ ] 已驗證 JWT token（簽章、到期、簽發者）

<a id="input-validation"></a>

## 輸入驗證

- [ ] 所有使用者輸入都在系統邊界驗證（API 路由、表單處理函式）
- [ ] 驗證使用 allowlist（不是 denylist）
- [ ] 限制字串長度（最小／最大）
- [ ] 驗證數值範圍
- [ ] 以適當的函式庫驗證 email、URL 與日期格式
- [ ] 檔案上傳：限制類型、限制大小、驗證內容
- [ ] SQL 查詢已參數化（沒有字串串接）
- [ ] HTML 輸出已編碼（使用框架的自動跳脫）
- [ ] 重新導向之前驗證 URL（防止 open redirect）
- [ ] 伺服器端 URL 擷取使用 allowlist；阻擋私有／保留 IP（防止 SSRF）
- [ ] 破壞性路徑操作（刪除／搬移／覆寫）：已解析符號連結、使用 allowlist 根目錄、最小深度、呼叫之前讀取擁有權證據

### 破壞性路徑操作

對由資料指定的目標進行圍堵。先解析、再決定，並把結果當成候選，而不是授權：

```typescript
import { realpath, readFile } from 'node:fs/promises';
import { resolve, relative, isAbsolute, join, sep } from 'node:path';

const ALLOWED_ROOTS = ['/var/lib/myapp/sessions']; // 這是 allowlist，不是樣式
const MIN_DEPTH = 1;                               // 讓根目錄永遠不會是目標

async function resolveDeletable(candidate: string, expectedOwner: string) {
  const target = await realpath(resolve(candidate)); // 在檢查「之前」解析符號連結
  // 根目錄也要解析，否則透過符號連結到達的根目錄（macOS 的 /var
  // 與 /tmp 就是）永遠不會包含已解析的目標，每次呼叫都會被拒絕。
  const roots = await Promise.all(ALLOWED_ROOTS.map((root) => realpath(root)));
  const inRoot = roots.some((root) => {
    const rel = relative(root, target);
    // 只比對 `rel === '..'` / `'../'`：單純的 `startsWith('..')` 也會
    // 拒絕名為 `..cache` 的合法子項目。
    if (rel === '' || rel === '..' || rel.startsWith(`..${sep}`) || isAbsolute(rel)) return false;
    return rel.split(sep).length >= MIN_DEPTH;
  });
  if (!inRoot) throw new Error(`refusing: outside allowed roots (${target})`);

  const owner = await readFile(join(target, '.owner'), 'utf8').catch(() => null);
  if (owner?.trim() !== expectedOwner) throw new Error(`refusing: unproven owner (${target})`);
  return target;
}
```

這段程式碼沒有做到、而且必須在複製來源處說明的事：

- **標記是自我證明。** 任何能寫入根目錄內的東西都能寫入 `.owner`。`expectedOwner` 必須來自已認證的狀態，而且標記需要完整性保護（限制性的擁有權，或 MAC），才算是授權，而不只是針對推導錯誤之目標的一致性檢查。
- **回傳路徑會留下檢查與使用之間的 race。** 如果不可信的行程能在檢查與呼叫之間替換上層目錄，就要以不跟隨連結、限定在根目錄之下的語意對描述元操作，或保證目錄階層在期間內不可變。

<a id="security-headers"></a>

## 安全標頭

```
Content-Security-Policy: default-src 'self'; script-src 'self'
Strict-Transport-Security: max-age=31536000; includeSubDomains
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
X-XSS-Protection: 0  （停用，依靠 CSP）
Referrer-Policy: strict-origin-when-cross-origin
Permissions-Policy: camera=(), microphone=(), geolocation=()
```

<a id="cors-configuration"></a>

## CORS 設定

```typescript
// 限制性（建議）
cors({
  origin: ['https://yourdomain.com', 'https://app.yourdomain.com'],
  credentials: true,
  methods: ['GET', 'POST', 'PUT', 'PATCH', 'DELETE'],
  allowedHeaders: ['Content-Type', 'Authorization'],
})

// 絕不在正式環境使用：
cors({ origin: '*' })  // 允許任何來源
```

<a id="data-protection"></a>

## 資料保護

- [ ] API 回應排除敏感欄位（`passwordHash`、`resetToken` 等）
- [ ] 不記錄敏感資料（密碼、token、完整信用卡號）
- [ ] PII 在靜態時加密（如法規要求）
- [ ] 所有外部通訊使用 HTTPS
- [ ] 資料庫備份已加密
- [ ] 個人資料已分類、依寫明的目的蒐集並最小化
- [ ] 個人資料有保留上限與可運作的刪除路徑（包括備份、快取、索引）
- [ ] 在必要之處支援匯出／刪除（當事人）請求；第三方分享有同意與資料處理協議

<a id="dependency-security"></a>

## 依賴安全

先找出**安裝邊界**。如果套件符合上層的 `workspaces` 宣告，就使用該 workspace 根目錄；否則使用同時擁有 manifest 與依賴圖的最近專案根目錄。在該邊界上，交叉比對 `packageManager`（如果有）、lockfile 與 CI 指令。如果它們不一致，或該處存在互相競爭的管理器 lockfile，就停下來。巢狀專案只有位於上層 workspace 之外時才是獨立的；獨立的子專案可以合理地使用不同的管理器。

| 管理器／版本訊號 | Frozen/immutable CI 安裝 | 已知公告稽核 |
|---|---|---|
| npm（`package-lock.json` 或 `npm-shrinkwrap.json`） | `npm ci` | `npm audit` |
| pnpm | `pnpm install --frozen-lockfile` | `pnpm audit` |
| Yarn 2+ | `yarn install --immutable` | `yarn npm audit -A -R` |
| Yarn 1 | `yarn install --frozen-lockfile` | `yarn audit` |

對於未列出的管理器或版本，請查閱其官方文件；不要用另一個管理器的指令或較新的預設值代替。

### 安裝腳本關卡

絕不要在預設值尚未驗證的客戶端上，靠先執行一次普通安裝來發現依賴的生命週期腳本。

1. 以停用依賴腳本的方式進行初始安裝，或使用有文件記載的預設拒絕政策，並搭配失敗即關閉的強制執行。
2. 核准之前，檢視確切的腳本原始碼與套件版本。
3. 在安裝邊界記錄最窄的原生允許／拒絕政策，並提交。
4. 以該政策執行乾淨的 frozen/immutable 安裝，並確認必要的套件仍能建置。

**特定時間點的快照：** 套件管理器的預設值與指令名稱變動很快。依賴這張表之前，先對照所固定客戶端的最新官方文件驗證。

| 管理器版本 | 原生政策 |
|---|---|
| 未驗證是否支援細粒度核准的 npm | 以 `npm ci --ignore-scripts` 進行初始安裝，或在打算全專案阻擋時持久設定 `ignore-scripts=true`。保持腳本停用，或在允許任何已審查的依賴腳本之前刻意升級。 |
| npm 11.18.x（已於 11.18.0 驗證） | 未審查的依賴腳本預設會執行並顯示警告。在一般安裝之前強制 `strict-allow-scripts=true`，再於安裝邊界使用不感知 workspace 的 `npm install-scripts ls`；核准要固定版本，拒絕則以整個名稱為範圍。 |
| npm 12.x（已於 12.0.1 驗證） | 預設會跳過未審查的依賴腳本；`strict-allow-scripts=true` 會讓它們的存在在執行前就使安裝失敗。使用相同的 `npm install-scripts` 審查與核准流程。 |
| pnpm 11+ | 使用 `pnpm approve-builds` 並提交 `allowBuilds` 決策；`strictDepBuilds` 預設為 `true`，所以未審查的建置會失敗。 |
| pnpm 10.26–10.x | 明確設定 `allowBuilds`，或以 `pnpm approve-builds` 搭配舊式的 `onlyBuiltDependencies` / `ignoredBuiltDependencies` 清單。設定 `strictDepBuilds: true`；它在 v10 的預設值是 `false`。 |
| pnpm 10.1–10.25 | `pnpm approve-builds` 會記錄舊式清單；在支援的版本（10.3+）啟用 `strictDepBuilds`。 |
| 較舊或未知的 pnpm | 以 `pnpm install --frozen-lockfile --ignore-scripts` 進行初始安裝。除非所固定的版本有可強制執行的政策文件，否則保持腳本停用。 |
| Yarn 4.14+ | 依賴的 postinstall 預設停用。只以頂層的 `dependenciesMeta.<package>.built: true` 給予必要的例外。 |
| Yarn 2–4.13 | 在 `.yarnrc.yml` 中設定 `enableScripts: false`，再只以頂層的 `dependenciesMeta.<package>.built: true` 給予必要的例外；不要全域啟用腳本。 |
| Yarn 1 | 以 `yarn install --ignore-scripts` 進行初始安裝；除非每個必要的例外都依所固定客戶端記載的流程審查過，否則保持腳本停用。 |

權威查核來源：[npm install-scripts](https://docs.npmjs.com/cli/v11/commands/npm-install-scripts/)、[安裝政策](https://docs.npmjs.com/cli/v11/commands/npm-install/)與 [CLI 發布](https://github.com/npm/cli/releases)；[pnpm approve-builds](https://pnpm.io/cli/approve-builds) 與[建置設定](https://pnpm.io/settings#allowbuilds)；[Yarn 安全](https://yarnpkg.com/features/security)與 [manifest](https://yarnpkg.com/configuration/manifest#dependenciesMeta)。

**供應鏈衛生**（公告稽核抓不到新近變成惡意的套件）：
- [ ] 每個專案／workspace 根目錄只提交一份權威的 lockfile，而且 CI 絕不改寫它
- [ ] critical/high 發現已依可到達性分流；延後有原因與審查日期
- [ ] 強制的稽核修復（`npm audit fix --force` 或同等指令）絕不自動執行；已審查修復的 diff 與 changelog
- [ ] 在管理器支援的地方驗證 registry 簽章／來源證明
- [ ] 依賴的生命週期腳本在首次執行前就被阻擋，且只透過所固定管理器的原生政策核准
- [ ] 新依賴已審查擁有權、維護狀況、發布時間、來源證明、遞移依賴圖與 typosquatting

<a id="ai--llm-security"></a>

## AI／LLM 安全

對任何呼叫 LLM 的功能（聊天機器人、摘要工具、agent、RAG）：

- [ ] 模型輸出視為不可信：絕不進入 `eval`／SQL／shell／`innerHTML`／檔案路徑
- [ ] 假設會發生 prompt injection；在程式碼中強制執行權限，而不是在系統提示中
- [ ] 機密、跨租戶資料與完整系統提示不進入情境視窗
- [ ] 限縮工具／agent 權限；破壞性或不可逆的動作需要確認
- [ ] 已設定 token、速率與遞迴／迴圈限制（限制消耗）

<a id="error-handling"></a>

## 錯誤處理

```typescript
// 正式環境：籠統的錯誤，不含內部細節
res.status(500).json({
  error: { code: 'INTERNAL_ERROR', message: 'Something went wrong' }
});

// 絕不在正式環境這樣做：
res.status(500).json({
  error: err.message,
  stack: err.stack,         // 暴露內部細節
  query: err.sql,           // 暴露資料庫細節
});
```

<a id="owasp-top-10-quick-reference"></a>

## OWASP Top 10 快速參考

編號依循 [OWASP Top 10:2025](https://owasp.org/Top10/2025/)。引用類別時附上年份（`A06:2025`），因為 2021 年版對其中幾個相同類別使用了不同編號。

| # | 漏洞 | 預防 |
|---|---|---|
| A01 | 存取控制失效（現已包含 SSRF） | 每個 endpoint 都做認證檢查、驗證擁有權；驗證伺服器端擷取的 URL 並以 allowlist 限制，限制對外請求 |
| A02 | 安全設定錯誤 | 安全標頭、最小權限、安全的預設值 |
| A03 | 軟體供應鏈失效 | 生態系的依賴稽核（`npm audit`、`pip-audit`……）、保持依賴更新、最少依賴、審查新套件與安裝腳本 |
| A04 | 加密失效 | HTTPS、強雜湊、程式碼中沒有機密 |
| A05 | 注入 | 參數化查詢、輸入驗證 |
| A06 | 不安全的設計 | 威脅建模、spec 驅動開發 |
| A07 | 認證失效 | 強密碼、速率限制、session 管理 |
| A08 | 軟體或資料完整性失效 | 驗證更新、簽署產物、不對不可信資料做反序列化 |
| A09 | 安全日誌與告警失效 | 記錄安全事件、對其告警、不記錄機密 |
| A10 | 例外狀況處理不當 | 失敗即關閉、處理每條錯誤路徑、籠統的錯誤 body |

<a id="owasp-top-10-for-llms-quick-reference"></a>

## LLM 版 OWASP Top 10 快速參考

適用於有 LLM 功能的 app。請見 [OWASP GenAI Security Project](https://genai.owasp.org/llm-top-10/)。

| ID | 風險 | 預防 |
|---|---|---|
| LLM01 | Prompt Injection | 不要信任系統提示作為邊界；在程式碼中強制執行權限 |
| LLM02 | 敏感資訊揭露 | 不讓機密／PII 進入提示；過濾輸出 |
| LLM03 | 供應鏈 | 像審查任何依賴一樣審查模型、資料集與 plugin |
| LLM04 | 資料與模型下毒 | 使用可信的模型來源、驗證完整性；審查微調與 RAG 資料 |
| LLM05 | 輸出處理不當 | 把模型輸出視為不可信；驗證、參數化、編碼 |
| LLM06 | 過度授權 | 限縮工具權限；確認破壞性動作 |
| LLM07 | 系統提示外洩 | 假設系統提示可能外洩；不要在其中放任何機密 |
| LLM08 | 向量與 embedding 弱點 | 依租戶分割 RAG embedding；建立索引前驗證文件 |
| LLM09 | 錯誤資訊 | 以引用支撐答案；驗證關鍵主張；保留人類參與 |
| LLM10 | 無上限的消耗 | 限制 token、請求速率與迴圈／遞迴深度 |
