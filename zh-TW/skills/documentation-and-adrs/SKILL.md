---
name: documentation-and-adrs
description: 記錄決策與文件，並偵測文件是否已與它所描述的程式碼脫節。當你需要記錄架構決策（ADR）或設計選擇背後的推理、變更公開 API、出貨功能、文件可能過時或與所描述的程式碼不同步、要弄清楚哪些模組文件仍然準確，或要設定檢查讓文件無法再默默過時的時候使用。
---

# 文件與 ADR（Documentation and ADRs）

## 概觀

記錄決策，而不只是程式碼。最有價值的文件捕捉的是*為什麼*：導致某個決策的情境、限制與取捨。程式碼展示*建造了什麼*；文件說明*為什麼這樣建造*，以及*考慮過哪些替代方案*。這份情境對未來在程式碼庫中工作的人類與 agent 至關重要。

## 何時使用

- 做出重大的架構決策
- 在互相競爭的做法之間選擇
- 新增或變更公開 API
- 出貨會改變使用者可見行為的功能
- 帶新團隊成員（或 agent）進入專案
- 發現自己一再解釋同一件事

**何時不該使用：** 不要記錄顯而易見的程式碼。不要加上重述程式碼內容的註解。不要為用完即丟的原型寫文件。

## 架構決策紀錄（ADR）

ADR 捕捉重大技術決策背後的推理。它們是你能寫的價值最高的文件。

### 何時撰寫 ADR

- 選擇框架、函式庫或主要依賴
- 設計資料模型或資料庫 schema
- 選擇認證策略
- 決定 API 架構（REST、GraphQL 或 tRPC）
- 在建置工具、代管平台或基礎設施之間選擇
- 任何難以逆轉、代價高昂的決策

### 先配合既有慣例

建立 ADR 之前，先檢視可取得的 repository 情境，看是否已有既定慣例：既有的 ADR、專案指示，以及與 ADR 相關的設定或工具（例如 `.adr-dir` 檔）。既定慣例優先於以下預設。請配合：

- **位置與格式**：例如 `docs/adr/*.md`、`Documentation/Decisions/*.rst`、MADR 版型或 `adr-tools` 設定。配合既有的目錄、副檔名與標記語言（Markdown 或 reStructuredText）。
- **編號與命名**：延續既有的序號與檔名模式（`ADR-004-Title.rst`、`0004-title.md`……）；不要從 001 重新開始，或引入第二套方案。
- **章節標題**：重複使用專案的標題組合，而不是強加這份範本的標題。

如果可取得的證據互相衝突，就把衝突攤開，而不是默默引入另一套方案。只有在無法確立任何慣例時，才套用以下預設。

### ADR 範本

把 ADR 存放在 `docs/decisions/`，並以序號編號（除非專案已使用其他位置，見上文）：

```markdown
# ADR-001：使用 PostgreSQL 作為主要資料庫

## 狀態
提議中 | 已接受 | 已由 ADR-XXX 取代 | 已淘汰

## 日期
2025-01-15

## 情境
我們的任務管理應用程式需要一個主要資料庫。關鍵需求：
- 關聯式資料模型（具有關聯的使用者、任務、團隊）
- 任務狀態變更需要 ACID 交易
- 支援對任務內容做全文檢索
- 有代管服務可用（團隊小、維運能力有限）

## 決策
使用 PostgreSQL 搭配 Prisma ORM。

## 考慮過的替代方案

### MongoDB
- 優點：schema 彈性、容易上手
- 缺點：我們的資料本質上是關聯式的；需要手動管理關聯
- 不採用：把關聯式資料放在文件儲存中，會導致複雜的 join 或資料重複

### SQLite
- 優點：零設定、內嵌、讀取快速
- 缺點：並行寫入支援有限，正式環境沒有代管服務
- 不採用：不適合正式環境的多使用者 web 應用程式

### MySQL
- 優點：成熟、支援廣泛
- 缺點：PostgreSQL 有更好的 JSON 支援、全文檢索與生態系工具
- 不採用：PostgreSQL 更符合我們的功能需求

## 後果
- Prisma 提供型別安全的資料庫存取與遷移管理
- 我們可以使用 PostgreSQL 的全文檢索，而不必加入 Elasticsearch
- 團隊需要 PostgreSQL 知識（標準技能，風險低）
- 使用代管服務（Supabase、Neon 或 RDS）
```

### ADR 生命週期

```
提議中 → 已接受 →（已取代 或 已淘汰）
```

- **不要刪除舊的 ADR。** 它們保存了歷史情境。
- 決策改變時，寫一份新的 ADR，引用並取代舊的那一份。

## 行內文件

### 何時要註解

註解*為什麼*，而不是*做什麼*：

```typescript
// 不好：重述程式碼
// 把計數器加 1
counter += 1;

// 好：說明不明顯的意圖
// 速率限制使用固定時間窗，在前一個時間窗到期後的第一個請求時開啟，
// 而不是依時鐘排程。已知的缺口：客戶端可以在重置前一刻用完
// 全部額度，重置後立刻再用一次（瞬間 2 倍）
if (now - windowStart > WINDOW_SIZE_MS) {
  counter = 0;
  windowStart = now;
}
```

### 何時「不要」註解

```typescript
// 不要註解不言自明的程式碼
function calculateTotal(items: CartItem[]): number {
  return items.reduce((sum, item) => sum + item.price * item.quantity, 0);
}

// 不要為現在就該做的事留下 TODO 註解
// TODO: add error handling  ← 直接加上就好

// 不要留下被註解掉的程式碼
// const oldImplementation = () => { ... }  ← 刪掉它，git 有歷史
```

### 記錄已知的陷阱

```typescript
/**
 * 重要：這個函式必須在第一次渲染之前呼叫。
 * 如果在 hydration 之後呼叫，會造成未套用樣式的內容閃現，
 * 因為 SSR 期間無法取得 theme context。
 *
 * 完整的設計理由請見 ADR-003。
 */
export function initializeTheme(theme: Theme): void {
  // ...
}
```

## API 文件

針對公開 API（REST、GraphQL、函式庫介面）：

### 與型別寫在一起（TypeScript 建議做法）

```typescript
/**
 * 建立新任務。
 *
 * @param input - 建立任務的資料（標題必填，描述選填）
 * @returns 建立的任務，含伺服器產生的 ID 與時間戳記
 * @throws {ValidationError} 如果標題為空或超過 200 個字元
 * @throws {AuthenticationError} 如果使用者未認證
 *
 * @example
 * const task = await createTask({ title: 'Buy groceries' });
 * console.log(task.id); // "task_abc123"
 */
export async function createTask(input: CreateTaskInput): Promise<Task> {
  // ...
}
```

### REST API 使用 OpenAPI／Swagger

```yaml
paths:
  /api/tasks:
    post:
      summary: Create a task
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/CreateTaskInput'
      responses:
        '201':
          description: Task created
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Task'
        '422':
          description: Validation error
```

## README 結構

每個專案都應該有一份 README，涵蓋：

```markdown
# 專案名稱

用一段話描述這個專案做什麼。

## 快速開始
1. Clone 這個 repo
2. 安裝依賴：`npm install`
3. 設定環境：`cp .env.example .env`
4. 執行開發伺服器：`npm run dev`

## 指令
| 指令 | 說明 |
|---------|-------------|
| `npm run dev` | 啟動開發伺服器 |
| `npm test` | 執行測試 |
| `npm run build` | 正式環境建置 |
| `npm run lint` | 執行 linter |

## 架構
專案結構與關鍵設計決策的簡短概觀。
細節連結到 ADR。

## 貢獻
如何貢獻、程式碼標準、PR 流程。
```

## Changelog 維護

針對已出貨的功能：

```markdown
# Changelog

## [1.2.0] - 2025-01-20
### Added
- 任務分享：使用者可以與團隊成員分享任務 (#123)
- 指派任務時的 email 通知 (#124)

### Fixed
- 快速點擊建立按鈕時出現重複任務 (#125)

### Changed
- 任務清單現在每頁載入 50 個項目（原為 20），以改善 UX (#126)
```

## 給 Agent 的文件

針對 AI agent 情境的特別考量：

- **CLAUDE.md／規則檔**：記錄專案慣例，讓 agent 遵循
- **Spec 檔**：保持 spec 更新，讓 agent 建造正確的東西
- **ADR**：幫助 agent 理解過去為何做出那些決策（避免重新決定）
- **行內陷阱說明**：防止 agent 落入已知的陷阱

## 文句審查

檢查技術內容之後，為將會使用它的人審查文句。更清楚的措辭不得改變決策或其限制。

1. 標記編輯後必須保留的細節：名稱、數字與單位、指令、路徑、連結、條件、取捨與不確定性。對照可取得的程式碼與決策情境檢查它們；無法證實的就標示出來。
2. 把老套的開場白、宣傳性的形容詞與重複的摘要，換成讀者需要的具體資訊。不要用捏造的範例或更強的保證，來取代沒有根據的主張。保留必要的技術性重複與專案既定的術語。
3. 把編輯後的文件與原文及其來源比較。還原任何遺失的限定語或但書，確認指令與程式碼範例仍如文件所述運作，並說明任何未解決的事實問題，而不是用文句修飾把它掩蓋掉。

## 文件飄移

寫作當時正確的文件，在程式碼往前走之後，讀起來仍然很權威。當文件可能過時時，要依版本控制來判斷，而不是依文件聽起來多有自信：

```bash
code=$(git log -1 --format=%H -- src/rate-limiter.js)
doc=$(git log -1 --format=%H -- docs/rate-limiter.md)
shallow=$(git rev-parse --git-path shallow)
if [ -z "$code" ] || [ -z "$doc" ]; then echo "can't tell: no commit touches one of the paths"
elif [ -f "$shallow" ] && grep -qx -e "$code" -e "$doc" "$shallow"; then
  echo "can't tell: shallow boundary commit, older history was not fetched"
elif [ "$code" = "$doc" ]; then echo "current: changed together"
elif git merge-base --is-ancestor "$doc" "$code"; then echo "stale: code changed after the doc"
elif git merge-base --is-ancestor "$code" "$doc"; then echo "current: doc changed after the code"
else echo "can't tell"; fi
```

無法排序的歷史（分歧的分支、rebase、被淺層邊界切開的一對 commit）代表「無法判斷」（can't tell）。就這樣說；絕不要回報成最新。淺層 clone 會在邊界處失效，因為 git 把最舊的已擷取 commit 當成根：每個最後變更低於切點的路徑都會解析到那個 commit，所以兩個這樣的路徑會被判為相等，檢查就會對從未一起變動的檔案回報「current: changed together」。使用 `--depth 1` 時，那個邊界就是最新的 commit，所以每個路徑都會解析到它。當兩個 commit 都比邊界新時，檢查讀取的內容沒有任何部分被切掉，一般的答案仍然成立，所以不要僅因為 clone 是淺層的就放棄。CI 簽出預設是淺層的，所以當答案很重要時，回答之前先取得歷史（`git fetch --unshallow`）。兩個空的答案（路徑已改名、打錯字、未追蹤的檔案）同樣不是一起變更的證據。

當你修正一份帶有變更紀錄的文件時，附加一筆有日期的項目，說明為什麼改變。絕不要改寫或合併先前的項目：git 會保留舊文字，但這份紀錄是原因的唯一記載。

## 常見的自我合理化

| 自我合理化 | 現實 |
|---|---|
| 「程式碼本身就是文件」 | 程式碼展示做了什麼。它不會展示為什麼、否決了哪些替代方案，或有哪些限制。 |
| 「等 API 穩定了我們再寫文件」 | 為 API 寫文件時，它會更快穩定。文件是設計的第一個測試。 |
| 「沒有人讀文件」 | Agent 會讀。未來的工程師會讀。三個月後的你也會讀。 |
| 「ADR 是額外負擔」 | 10 分鐘的 ADR，能避免六個月後針對同一個決策的 2 小時辯論。 |
| 「註解會過時」 | 關於*為什麼*的註解很穩定。關於*做什麼*的註解會過時，所以你只該寫前者。 |
| 「我既然在這裡，就順手整理一下變更紀錄」 | Git 保存舊文字；紀錄保存原因。改寫它會毀掉推理的唯一副本，卻什麼也沒保留。 |

## 警訊

- 架構決策沒有書面理由
- 公開 API 沒有文件或型別
- README 沒有說明如何執行專案
- 把程式碼註解掉而不是刪除
- 已經放了好幾週的 TODO 註解
- 有重大架構選擇的專案卻沒有 ADR
- 文件重述程式碼，而不是說明意圖
- 變更紀錄被改寫，而不是附加
- 無法判斷文件與程式碼的 commit 順序時，仍宣稱文件是最新的

## 驗證

撰寫文件之後：

- [ ] 所有重大架構決策都有 ADR
- [ ] README 涵蓋快速開始、指令與架構概觀
- [ ] API 函式有參數與回傳型別的文件
- [ ] 已知的陷阱記錄在行內重要之處
- [ ] 沒有殘留被註解掉的程式碼
- [ ] 規則檔（CLAUDE.md 等）是最新且準確的
- [ ] 文句編輯保留了來源細節、決策取捨與限定語，沒有加上缺乏根據的保證
- [ ] 變更紀錄是附加的，而不是改寫的
- [ ] 無法判斷是否過時的文件回報為「無法判斷」，而不是最新
