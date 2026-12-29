---
name: security-and-hardening
description: 強化程式碼以抵禦漏洞。在稽核輸入處理函式的漏洞、處理使用者輸入、認證、資料儲存或外部整合，或檢查登入流程能否抵禦 OWASP Top Ten 時使用。在建立任何接受不可信資料、管理使用者 session 或 session cookie，或與第三方服務互動的功能時使用。在稽核依賴的已知漏洞、分流套件管理器的稽核發現，或評估新套件的供應鏈風險時使用。在涉及個人資料或隱私法規遵循（GDPR、CCPA）時使用。
---

# 安全與強化（Security and Hardening）

## 概觀

Web 應用程式的安全優先開發實務。把每個外部輸入都當成有敵意的、把每個機密都視為神聖，並把每個授權檢查都視為必要。安全不是一個階段，而是對每一行觸及使用者資料、認證或外部系統之程式碼的限制。

## 何時使用

- 建立任何接受使用者輸入的東西
- 實作認證或授權
- 儲存或傳輸敏感資料
- 與外部 API 或服務整合
- 加入檔案上傳、webhook 或 callback
- 處理付款或 PII 資料

## 流程：先做威脅建模

沒有威脅模型就硬加上的控制措施只是猜測。強化之前，花五分鐘像攻擊者一樣思考：

1. **描繪信任邊界。** 不可信的資料在哪裡跨進你的系統？HTTP 請求、表單欄位、檔案上傳、webhook、第三方 API、訊息佇列，以及 **LLM 輸出**；再加上那些因為由作業系統交給你而看似內部的本機值：另一個行程的命令列或環境、共用 volume 上的檔名、job payload 中的路徑。信任取決於*誰寫了*這個值，而不是哪個管道送來的。每個邊界都是攻擊面。
2. **列出資產。** 什麼值得偷或破壞？憑證、PII、付款資料、管理操作、資金流動。
3. **對每個邊界套用 STRIDE**，把它當成快速的視角，而不是儀式：

| 威脅 | 問什麼 | 典型的緩解措施 |
|---|---|---|
| **S**poofing（冒充） | 有人能冒充使用者／服務嗎？ | 認證、簽章驗證 |
| **T**ampering（竄改） | 資料在傳輸中或靜態時能被更改嗎？ | 完整性檢查、參數化查詢、HTTPS |
| **R**epudiation（否認） | 事後能否認某個動作嗎？ | 安全事件的稽核日誌 |
| **I**nformation disclosure（資訊揭露） | 資料會外洩嗎？ | 加密、欄位 allowlist、籠統的錯誤訊息 |
| **D**enial of service（阻斷服務） | 它能被壓垮嗎？ | 速率限制、輸入大小上限、逾時 |
| **E**levation of privilege（權限提升） | 使用者能取得不該有的權限嗎？ | 授權檢查、最小權限 |

4. **在使用案例旁寫下濫用案例。** 對每個功能問「我會怎麼濫用它？」，然後把它變成你的第一個測試。

如果你說不出某個功能的信任邊界，就還沒準備好保護它。這就是 OWASP **A06:2025 Insecure Design**：大多數外洩始於設計，而不是程式碼。

## 三層邊界系統

### 一律要做（沒有例外）

- **在系統邊界驗證所有外部輸入**（API 路由、表單處理函式）
- **把所有資料庫查詢參數化**，絕不把使用者輸入串接進 SQL
- **編碼輸出**以防止 XSS（使用框架的自動跳脫，不要繞過它）
- 所有外部通訊都**使用 HTTPS**
- 以 bcrypt/scrypt/argon2 **雜湊密碼**（絕不儲存明文）
- **設定安全標頭**（CSP、HSTS、X-Frame-Options、X-Content-Type-Options）
- session **使用 httpOnly、secure、sameSite cookie**
- 每次發布前，針對已提交的 lockfile **執行所偵測套件管理器的原生稽核**

### 先詢問（需要人類核准）

- 新增認證流程或變更認證邏輯
- 儲存新類別的敏感資料（PII、付款資訊）
- 新增外部服務整合
- 變更 CORS 設定
- 新增檔案上傳處理函式
- 修改速率限制或節流
- 授予提升的權限或角色

### 絕不能做

- **絕不把機密提交**到版本控制（API 金鑰、密碼、token）
- **絕不記錄敏感資料**（密碼、token、完整信用卡號）
- **絕不信任客戶端驗證**作為安全邊界
- **絕不為了方便而停用安全標頭**
- **絕不對使用者提供的資料使用 `eval()` 或 `innerHTML`**
- **絕不把 session 存放在客戶端可存取的儲存空間**（用 localStorage 存放認證 token）
- **絕不向使用者暴露 stack trace** 或內部錯誤細節

## 強化控制措施

以下規則是工作流程；每一項的具體實作都在 [references/hardening-patterns.md](references/hardening-patterns.md)。寫到那段程式碼時再打開你需要的章節，不要提前。

### 注入、XSS 與存取控制

- 把每個查詢參數化。絕不用輸入字串組出 SQL、NoSQL 或 shell 指令。
- 透過框架的自動跳脫編碼輸出。如果無法避免原始 HTML，先用 allowlist 淨化工具處理。
- 對每個請求檢查**授權**，而不只是認證：已認證的使用者必須擁有該特定資源，或獲准使用它（A01:2025、IDOR）。

模式：[注入](references/hardening-patterns.md#injection)、[XSS](references/hardening-patterns.md#cross-site-scripting-xss)、[存取控制](references/hardening-patterns.md#broken-access-control)。

### 認證與 session

- 以 bcrypt（≥12 輪）、scrypt 或 argon2 雜湊密碼。session 機密來自環境，絕不來自程式碼。
- session cookie 要設為 `httpOnly`、`secure`，以及 `sameSite: 'lax'` 或 `'strict'`（CSRF 防禦；`'none'` 會在跨站請求中送出 cookie），並設定有上限的 `maxAge`。

模式：[認證](references/hardening-patterns.md#broken-authentication)。

### 標頭、CORS 與回應

- 每個回應都有安全標頭（helmet 或框架的對應功能）；CSP 從 `default-src 'self'` 開始，之後只收緊、不放寬。
- CORS 限制為設定中明確列出的來源。絕不把 `*` 與憑證併用。
- 在任何回應之前移除敏感欄位（`passwordHash`、重設 token）。錯誤 body 保持籠統；內部細節只進伺服器日誌。

模式：[設定錯誤](references/hardening-patterns.md#security-misconfiguration)、[敏感資料外洩](references/hardening-patterns.md#sensitive-data-exposure)。

### 輸入驗證與上傳

- 在邊界用 schema 驗證：以 allowlist 限定形狀、長度、列舉、格式。以 422 與結構化細節拒絕；下游程式碼只使用解析後且具型別的值。
- 上傳：以 allowlist 限定 MIME 類型、限制大小，重要時驗證內容（magic bytes）。副檔名什麼也證明不了。

模式：[Schema 驗證](references/hardening-patterns.md#schema-validation-at-boundaries)、[檔案上傳](references/hardening-patterns.md#file-upload-safety)。

### 伺服器端擷取（SSRF）

任何受使用者影響的 URL（webhook、從 URL 匯入、圖片代理、連結預覽）都可能被對準內部服務。以 allowlist 限定 scheme 與 host、解析**所有** DNS 紀錄並拒絕任何私有或保留位址（IPv4 與 IPv6 的 loopback、link-local `169.254.169.254`、私有、unique-local），並禁止重新導向。這項檢查仍有 DNS rebinding 的 TOCTOU 落差：對高風險的介面，要固定解析出的 IP，或在前方放置過濾代理。

模式：[SSRF](references/hardening-patterns.md#server-side-request-forgery-ssrf)。

### 對推導出的路徑執行破壞性操作

刪除、搬移或覆寫的安全程度，取決於指定目標的那個值，而信任取決於*誰寫了*那個值，不是哪個管道送來的：另一個行程的命令列，和表單欄位一樣可由攻擊者控制。形狀檢查證明的是格式良好，不是授權。呼叫之前，三項都必須成立：解析後的目標（已解析符號連結）位於 **allowlist 中的根目錄**之下；至少在該根目錄**下一層**；並帶有**在操作之前讀取的擁有權證據**。拒絕時，記錄被拒的目標並停止；絕不退回到更廣的預設路徑。

為什麼這項檢查比讀起來更弱（標記的自我證明、檢查與使用之間的 race）：[破壞性路徑](references/hardening-patterns.md#destructive-operations-on-derived-paths)。實作程式碼：`references/shared/security-checklist.md`。

### 速率限制

對 API 做一般限制，對認證 endpoint 嚴格限制（約每 15 分鐘 10 次嘗試）。一旦有超過一個行程提供服務，記憶體內的計數器就會默默變成 `max × instances`，或在 serverless 上永遠不觸發：要以共用儲存支援限制器。

模式：[速率限制](references/hardening-patterns.md#rate-limiting)。

### 機密

機密來自環境。`.env.example` 以占位值提交；真實的 `.env*` 檔案與金鑰資料都加入 gitignore；提交前 grep 已暫存的 diff。**機密一到達遠端就已經外洩：先輪替，再清除歷史。**

模式：[機密管理](references/hardening-patterns.md#secrets-management)。

### 依賴與供應鏈

1. **找出安裝邊界與管理器。** 使用擁有 lockfile 的 workspace 根目錄；只有當獨立的巢狀專案位於該 workspace 之外時，才使用它。交叉比對 `packageManager`（如果有）、lockfile 與 CI；如果不一致或有互相競爭的 lockfile，就停下來。固定管理器版本。
2. **在首次執行之前阻擋依賴腳本。** 以停用腳本或有文件記載、預設拒絕的政策進行初始安裝，檢視待處理腳本的原始碼，只核准最低限度，提交政策，再以乾淨的 frozen/immutable 安裝驗證。絕不全面核准。
3. **每次發布之前，針對已提交的 lockfile 執行原生稽核。** 依**可到達性**（執行、建置、測試、部署路徑）與是否有修正可用，來分流 critical/high。絕不自動套用強制修復（`npm audit fix --force` 或同等指令），因為強制修正可能跨越宣告的依賴範圍；要預覽、閱讀 changelog，並測試每次升級。每次延後都要記錄原因與審查日期。
4. **稽核只會比對已知公告。** 它們抓不到新近變成惡意或 typosquat 的套件（`cross-env` 與 `crossenv`）。一起審查新依賴、lockfile diff 與腳本政策變更：擁有權、維護狀況、發布時間、來源證明、遞移依賴圖。在支援的地方驗證 registry 簽章（`npm audit signatures`、`pnpm audit signatures`），並把缺少簽章視為需要調查的訊號，而不是已遭入侵的自動證明（A03:2025、LLM03）。

分流決策樹：[依賴稽核分流](references/hardening-patterns.md#dependency-audit-triage)。管理器對照表與安裝腳本關卡：`references/shared/security-checklist.md`。

### 個人資料與隱私

強化問的是「攻擊者能讀到它嗎？」隱私問的是「*我們*到底該不該持有它，又該持有多久？」要保護、處理外洩與法遵時，成本最低的資料，就是你從未蒐集的資料；把個人資料視為要盡量減少的負債。

- **新增欄位時就分類**（非個人、PII、敏感），並依類別處理。你無法保護找不到的資料，也無法兌現對它的刪除請求。
- **只為寫明的目的蒐集。** 「以後可能有用」是潛在的外洩範圍，不是目的。不要讓 PII 進入遙測（`observability-and-instrumentation` skill 從維運角度提出相同的觀點）。
- **預先設定保留期，然後真的刪除。** 每個個人資料儲存都需要 TTL 與可運作的刪除路徑，包括備份、快取、搜尋索引與分析副本。
- **支援你所在司法管轄區要求的當事人權利**（GDPR、CCPA 等）：匯出、更正、刪除。設計 schema 時，要讓使用者的資料可以找到、可以抹除，而不是不可逆地散落在各系統。
- **同意把關蒐集與第三方分享，而且可稽核。** 把 PII 送給分析、廣告或 LLM 供應商就是分享；供應商需要簽訂資料處理協議。把地區做成可設定的政策，而不是寫死的假設。

分類表：[資料分類](references/hardening-patterns.md#data-classification)。隱私事故會啟動外洩通報的倒數；用 `debugging-and-error-recovery` skill 進行事後檢討。

### AI／LLM 功能

呼叫 LLM（聊天機器人、摘要工具、agent、RAG）會增加新的攻擊面；把它對應到 [OWASP Top 10 for LLM Applications（2025）](https://genai.owasp.org/llm-top-10/)：

- **模型輸出是不可信的輸入**（LLM05）。絕不讓它進入 `eval`、SQL、shell、`innerHTML` 或檔案路徑；要防禦性地解析、對照 schema 驗證，再編碼。
- **提示可能被劫持**（LLM01）。情境中的不可信文字（使用者訊息、擷取到的頁面、PDF）可能帶有指示。系統提示不是安全邊界；要在程式碼中強制執行權限。
- **不要讓機密、其他租戶的資料與完整系統提示進入情境視窗**（LLM02、LLM07）；限縮工具權限、驗證每個工具參數，並確認破壞性動作（LLM06）；限制 token、請求速率與遞迴深度（LLM10）；依租戶分割 RAG embedding，並在建立索引前驗證文件（LLM08）。

模式：[LLM 輸出處理](references/hardening-patterns.md#llm-output-handling)。

## 審查檢查清單

簽核之前，走過 `references/shared/security-checklist.md`：它涵蓋認證、授權、輸入、資料保護與隱私、標頭與 CORS、依賴與供應鏈、AI/LLM 與錯誤處理，以及 OWASP 快速參考表。

## 常見的自我合理化

| 自我合理化 | 現實 |
|---|---|
| 「這是內部工具，安全不重要」 | 內部工具也會遭入侵。攻擊者會瞄準最弱的環節。 |
| 「我們之後再加上安全」 | 事後補上安全，比一開始就內建難 10 倍。現在就加。 |
| 「沒有人會想利用這個」 | 自動掃描器會找到它。靠隱匿的安全不是安全。 |
| 「框架會處理安全」 | 框架提供的是工具，不是保證。你仍需要正確使用它們。 |
| 「這只是原型」 | 原型會變成正式環境。從第一天就養成安全習慣。 |
| 「在這裡做威脅建模太誇張了」 | 花五分鐘問「我會怎麼攻擊它？」，能防止之後任何控制措施都補不了的設計缺陷。 |
| 「這只是 LLM 輸出，只是文字而已」 | 那段「文字」可能是 SQL 敘述、script 標籤或 shell 指令。把它當成任何不可信的輸入。 |
| 「稽核通過了，所以這個依賴是安全的」 | 稽核比對的是已知公告。它們偵測不到新近變成惡意的套件，也不會讓未經審查的安裝腳本變得可以安全執行。 |
| 「現在先蒐集，以後可能需要」 | 你沒持有的資料不會外洩、不會被傳喚調閱，也不會刪錯。「可能需要」是外洩範圍，不是目的。 |
| 「我們會手動處理刪除請求」 | 手動抹除會漏掉備份、快取與分析副本。如果 schema 找不到使用者的資料，你就無法兌現請求；要為此設計。 |
| 「法規遵循是法務的問題，不是我們的」 | 匯出、刪除、保留與同意都是 schema 與程式碼。在你把 PII 散落到十個系統之後，法務沒辦法再硬加上去。 |

## 警訊

- 使用者輸入直接傳入資料庫查詢、shell 指令或 HTML 渲染
- 目標來自 payload、設定值或另一個行程命令列的刪除、搬移或覆寫，只靠路徑的形狀檢查來防護
- 原始碼或 commit 歷史中有機密
- API endpoint 沒有認證或授權檢查
- 缺少 CORS 設定，或使用萬用字元（`*`）來源
- 認證 endpoint 沒有速率限制，或在超過一個實例前方使用記憶體內的限制器
- 向使用者暴露 stack trace 或內部錯誤
- 依賴有已知的重大漏洞、同一個安裝邊界有互相競爭的 lockfile、安裝無法重現，或全面核准腳本
- 伺服器擷取使用者提供的 URL 卻沒有 allowlist（SSRF）
- LLM／模型輸出傳入查詢、DOM、shell 或 `eval`
- 把機密、PII 或完整系統提示放進 LLM 情境視窗
- 蒐集個人資料卻沒有寫明目的、保留上限或刪除路徑
- 沒有同意或資料處理協議，就把 PII 送給分析／廣告／LLM 供應商
- 「刪除我的帳號」只是切換一個旗標，個人資料卻仍留在儲存與備份中

## 驗證

實作與安全相關的程式碼之後：

- [ ] 原生稽核沒有未緩解且可到達的 critical/high 發現；CI 保留權威的 lockfile，並阻擋未審查的依賴腳本
- [ ] 原始碼或 git 歷史中沒有機密
- [ ] 所有使用者輸入都在系統邊界驗證
- [ ] 破壞性的檔案系統操作會先解析符號連結，再於執行前驗證 allowlist 根目錄、最小深度與擁有權
- [ ] 每個受保護的 endpoint 都檢查認證與授權
- [ ] 回應中有安全標頭（用瀏覽器 DevTools 檢查）
- [ ] 錯誤回應不會暴露內部細節
- [ ] 認證 endpoint 已啟用速率限制，而且在超過一個實例提供服務時由共用儲存支援
- [ ] 伺服器端的 URL 擷取有對照 allowlist 驗證（沒有 SSRF）
- [ ] LLM／模型輸出在使用前經過驗證與編碼（如果有 AI 功能）
- [ ] 個人資料已分類、依寫明的目的最小化，並有保留上限
- [ ] 刪除與匯出請求能端到端運作（包括備份、快取與分析副本）
