# 協調模式（Orchestration Patterns）

這個 repo 認可的 agent 協調模式參考目錄，以及應避免的反模式。在新增協調多個 persona 的斜線指令，或引入「包裝」既有 persona 的新 persona 之前，請先閱讀本文。

主導規則：**使用者（或斜線指令）就是協調者。Persona 不呼叫其他 persona。** Skill 是 persona 工作流程中必經的環節。

---

## 認可的模式

### 1. 直接呼叫（沒有協調）

單一 persona、單一觀點、單一產物。這是預設，也是最便宜的選項。

```
使用者 → code-reviewer → 報告 → 使用者
```

**何時使用：** 工作是對單一產物的單一觀點，而且你能用一句話描述它。

**範例：**
- 「審查這個 PR」→ `code-reviewer`
- 「找出 `auth.ts` 中的安全問題」→ `security-auditor`
- 「結帳流程缺少哪些測試？」→ `test-engineer`

**成本：** 一次往返。這是你應該一律拿來與協調模式比較的基準。

---

### 2. 單一 persona 的斜線指令

用專案的 skill 包裝一個 persona 的斜線指令。省去使用者每次重新解釋工作流程。

```
/review → code-reviewer（搭配 code-review-and-quality skill）→ 報告
```

**何時使用：** 相同的單一 persona 呼叫以相同設定反覆發生。

**這個 repo 中的範例：** `/review`、`/test`、`/code-simplify`。

**成本：** 與直接呼叫相同。斜線指令只是儲存起來的提示。

**反向訊號：** 如果斜線指令的內容大多是「決定要呼叫哪個 persona」，就刪掉它，讓使用者直接呼叫 persona。

---

### 3. 平行展開並合併

多個 persona 同時處理相同的輸入，各自產生獨立的報告。合併步驟（在主 agent 的情境中）把它們綜合成單一決策。

```
                    ┌─→ code-reviewer    ─┐
/ship → 展開     ───┼─→ security-auditor ─┤→ 合併 → go/no-go + rollback
                    └─→ test-engineer    ─┘
```

**何時使用：**
- 子任務真正獨立（沒有共用的可變狀態、沒有順序依賴）
- 每個 sub-agent 都能從自己的情境視窗受益
- 合併步驟小到可以留在主情境中
- 實際等待時間很重要

**這個 repo 中的範例：** `/ship`。

**成本：** N 個平行的 sub-agent 情境 + 一個合併回合。比直接呼叫高，但實際時間更快，也會產生更好的報告，因為每個 sub-agent 都專注於自己的單一觀點。

**採用這個模式之前的驗證檢查清單：**
- [ ] 我能同時執行所有 sub-agent 而沒有順序問題嗎？
- [ ] 每個 persona 是否會產生不同*種類*的發現，而不只是從不同角度得到相同的發現？
- [ ] 合併步驟放得進主 agent 剩餘的情境嗎？
- [ ] 使用者的等待時間是否長到平行化真的能被感受到？

如果有任何一項答案是「否」，就退回直接呼叫或單一 persona 指令。

---

### 4. 由使用者驅動斜線指令的循序 pipeline

使用者依既定順序執行斜線指令，並在它們之間帶著情境（或 commit 歷史）。沒有協調者 agent，使用者**就是**協調者。

```
使用者執行：  /spec  →  /plan  →  /build  →  /test  →  /review  →  /ship
```

**何時使用：** 工作流程有依賴關係（每一步都需要前一步的輸出），而且步驟之間的人類判斷能增加價值。

**這個 repo 中的範例：** 整個 定義 → 規劃 → 建立 → 驗證 → 審查 → 出貨 生命週期。

**成本：** 每一步一個 sub-agent 情境。協調層免費，因為沒有協調者 agent。

**為什麼不自動化：** LLM「生命週期協調者」會 (a) 因為必須為交接做摘要而失去步驟之間的細微差別，(b) 跳過能及早抓到錯誤方向的人類檢查點，以及 (c) 因轉述回合而讓 token 成本加倍。

---

### 5. 研究隔離（保留情境）

當任務需要閱讀大量不該污染主情境的材料時，產生一個只回傳摘要的研究 sub-agent。

```
主 agent → 研究 sub-agent（閱讀 50 個檔案）→ 摘要 → 主 agent 繼續
```

**何時使用：**
- 主 session 需要保持專注於下游任務
- 調查結果遠小於它所取用的輸入
- 主 agent 之後有思考的空間，能提升決策品質

**範例：**「在整個 monorepo 中找出這個已淘汰 API 的每個呼叫處」、「摘要這 30 份 ADR 對快取的說法」。

**成本：** 一個隔離的 sub-agent 情境。只要替代做法是把好幾百個檔案載入主情境，就值得。

**在 Claude Code 上，請使用內建的 `Explore` subagent**，而不是定義自訂的研究 persona。`Explore` 在 Haiku 上執行、不得使用寫入／編輯工具，而且就是為這個模式打造的。只有在 `Explore` 不適用時（例如你需要模型推斷不出來的領域專屬系統提示），才定義自訂的研究 subagent。

---

## Claude Code 相容性

這份目錄不限 harness，但大多數讀者會在 Claude Code 上執行。以下說明每個模式如何對應到 Claude Code 的基本元件，以及平台在哪些地方替我們強制執行規則。

### Persona 放在哪裡

Plugin subagent 放在 plugin 根目錄的 `agents/`。這個 repo 是一個 plugin（`.claude-plugin/plugin.json`），所以啟用 plugin 時會自動發現 `agents/code-reviewer.md`、`agents/security-auditor.md` 與 `agents/test-engineer.md`。不需要設定路徑。

### Subagent 與 Agent Teams

Claude Code 有兩種平行化的基本元件。模式 3（平行展開並合併）對應到 **subagent**。如果你需要能彼此交談的隊友，就改用 **Agent Teams**。

| | Subagent | Agent Teams |
|--|-----------|-------------|
| 協調 | 主 agent 展開，sub-agent 只回報 | 隊友互相傳訊、共用任務清單 |
| 情境 | 每個 subagent 有自己的情境視窗 | 每個隊友有自己的情境視窗 |
| 何時使用 | 產生報告的獨立任務 | 需要討論的協作工作 |
| 狀態 | 穩定 | 實驗性：需要 `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1` |
| 成本 | 較低 | 較高：每個隊友都是獨立的 Claude 實例 |

**這個 repo 中的 persona 在兩種模式下都能運作。** 以 subagent 產生時（例如由 `/ship`），它們向主 session 回報發現。以隊友產生時（`Spawn a teammate using the security-auditor agent type…`），它們可以直接質疑彼此的發現。persona 定義相同，只有產生時的情境不同。

一個細節：persona 中的 `skills` 與 `mcpServers` frontmatter 欄位，在以 subagent 執行時會生效，但**以隊友執行時會被忽略**；隊友會和一般 session 一樣，從你的專案與使用者設定載入 skill 與 MCP 伺服器。如果某個 persona 依賴載入特定的 skill 或 MCP 伺服器，就在 session 層級設定，讓它在兩種模式下都可用。

### 平台強制執行的規則

這份目錄中有兩條規則不只是慣例，Claude Code 會強制執行：

- **「Subagent 不能產生其他 subagent」**（文件原文）。反模式 B（persona 呼叫 persona）與反模式 D（深層 persona 樹）在 Claude Code 上依其構造就不可能存在。
- **「沒有巢狀團隊」**：隊友不能產生自己的團隊。相同的反模式在團隊層級也被阻擋。

這代表你可以採用這份目錄中的模式，而不必擔心貢獻者不小心建出反模式。它們會直接載入失敗。

### 該知道的內建 subagent

定義自訂 subagent 之前，先檢查以下是否已涵蓋該角色：

| 內建 | 用途 |
|----------|---------|
| `Explore` | 唯讀的程式碼庫搜尋與分析。用於模式 5（研究隔離）。 |
| `Plan` | 計畫模式期間的唯讀研究。 |
| `general-purpose` | 同時需要探索與修改的多步驟任務。 |

不要重新定義這些。把你的專家 persona（code-reviewer、security-auditor、test-engineer）疊加在它們之上。

### Plugin agent 的 frontmatter 限制

Plugin subagent **不**支援 `hooks`、`mcpServers` 或 `permissionMode` frontmatter 欄位，它們會被默默忽略。如果未來某個 persona 需要其中任何一個，使用者必須改把檔案複製到 `.claude/agents/` 或 `~/.claude/agents/`。

在 plugin agent 中**可以**運作的欄位是：`name`、`description`、`tools`、`disallowedTools`、`model`、`maxTurns`、`skills`、`memory`、`background`、`effort`、`isolation`、`color`、`initialPrompt`。如果想最佳化成本，可以逐 persona 使用 `model`（例如 `test-engineer` 的覆蓋掃描用 Haiku、`code-reviewer` 用 Sonnet、`security-auditor` 用 Opus）。

### 平行產生多個 subagent

在 Claude Code 中，平行展開（模式 3）需要**在單一 assistant 回合中發出多個 Agent 工具呼叫**。依序的回合會讓執行變成循序。`/ship` 明確指出了這一點。任何新的協調者指令都應該這樣做。

---

## 實作範例：以 Agent Teams 進行競爭假設除錯

這個範例展示何時該使用 **Agent Teams**，而不是 `/ship` 的 subagent 展開。這兩個模式遠看很像，都會產生相同的三個 persona，但價值來自不同的地方。

### 情境

> *結帳偶爾會卡住約 30 秒才完成。大約每 50 個 session 發生一次。日誌中沒有錯誤。從上週的發布之後開始。*

可能的根本原因（互斥，全都符合症狀）：

1. 新的付款確認流程中的 race condition
2. 偶爾落入緩慢同步網路呼叫的認證檢查
3. 隨購物車大小增長的查詢缺少索引
4. 不穩定的第三方 API，其 SDK 在逾時之前默默重試

單一 agent 會選第一個看似合理的理論，然後停止調查。`/ship` 式的 subagent 展開會讓每個 persona 獨立回報，但它們的報告永遠不會交會，所以沒有任何東西能排除錯誤的理論。

這正是 Agent Teams 文件描述的情況：*「當多位獨立調查者積極嘗試反駁彼此時，存活下來的理論更有可能是真正的根本原因。」*

### 為什麼這*不是* `/ship` 的工作

| | `/ship`（subagent） | Agent Teams |
|--|--------------------|-------------|
| Sub-agent 看到 | 相同的 diff，不同的視角 | 共用的任務清單、彼此的訊息 |
| 輸出 | 三份獨立報告 → 一次合併 | 對抗式辯論 → 有共識的根本原因 |
| 何時適合 | 你想要對已知產物的裁決 | 你想在假設之中*找出*產物 |

`/ship` 是裁決；Agent Teams 是調查。

### 設定（每個環境一次）

Agent Teams 是實驗性功能。在 `~/.claude/settings.json` 中：

```json
{
  "env": {
    "CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS": "1"
  }
}
```

需要 Claude Code v2.1.32 或更新版本。這個 repo 中的 persona 會自動被採用，不需要手動撰寫團隊設定檔。

### 觸發提示

以自然語言輸入到主導 session：

```
使用者回報，上週發布之後，結帳會間歇性卡住約 30 秒。
日誌中沒有錯誤。

建立一個 agent 團隊，以互相競爭的假設來除錯。使用既有的
agent 類型產生三位隊友：

  - code-reviewer：調查結帳程式碼路徑中的 race condition
                   與阻塞呼叫
  - security-auditor：調查認證檢查、session 處理，
                      以及最近新增的任何同步網路呼叫
  - test-engineer：提出能區分各假設的測試，
                   並檢查結帳的覆蓋缺口

讓他們直接互相傳訊，質疑彼此的理論。隨著共識浮現更新發現。
只有當兩位隊友都同意他們能反駁其他理論時才收斂。
```

主導者會參照既有的 persona 名稱產生三位隊友。persona 內容會作為額外指示**附加**到每位隊友的系統提示（在主導者安裝的團隊協調指示之上）；上方的觸發提示則成為他們的任務。

### 會發生什麼

1. 每位隊友在自己的情境視窗中執行，從自己的視角探索程式碼庫。
2. 隊友使用 `message` 直接把發現傳給彼此。主導者不必轉達。
3. 共用的任務清單顯示誰在調查什麼，隨時可用 `Ctrl+T`（行程內模式）或在 tmux 窗格中（分割模式）查看。
4. 當 `code-reviewer` 找到應該循序執行的 `Promise.all` 時，它會傳訊給 `security-auditor`，確認認證呼叫不是 race 的一部分。`security-auditor` 檢查後回覆：不是確認 race 就是真正的問題，就是提出反證。
5. `test-engineer` 為占上風的理論提出聚焦的整合測試，團隊在宣告共識之前用它來驗證。
6. 主導者綜合收斂的發現並呈現給你。

你可以用 `Shift+Down` 循環切換並輸入文字，打斷任何隊友；這對重新引導走錯路的調查者很有用。

### 何時清理

當調查找到根本原因時，告訴主導者：

```
清理團隊
```

一律透過主導者清理，而不是透過隊友（依據文件：隊友缺乏清理所需的完整團隊情境）。

### 成本預期

三位 Sonnet 隊友調查約 10–15 分鐘，成本明顯高於由 `/ship` 以 subagent 產生相同的三個 persona。理由在於*結論的品質*：對於修錯代價很高的正式環境除錯，多出的 token 很划算。例行的 PR 審查則繼續使用 `/ship`。

### 這個情境中的反模式

**不要**把它重建成展開 subagent 的 `/debug` 斜線指令。Subagent 不能互相傳訊，你會失去讓這個模式奏效的對抗式辯論。如果某個工作流程一再出現，把上方的觸發提示記錄成程式碼片段，而不是包成誤用 subagent 的斜線指令。

### 何時*不該*使用 Agent Teams

- 對已知 diff 做出邁向正式環境的裁決 → 使用 `/ship`（subagent）。
- 對單一產物的單一專家觀點 → 直接呼叫 persona。
- 循序的生命週期（spec → plan → build）→ 使用者驅動的斜線指令（模式 4）。
- 大量閱讀、摘要很小的研究 → 內建的 `Explore` subagent。

只有當隊友**需要**互相質疑才能得出正確答案時，才使用 Agent Teams。

---

## 反模式

### A. 路由 persona（「元協調者」）

工作是決定要呼叫哪個其他 persona 的 persona。

```
/work → router-persona →「這需要審查」→ code-reviewer → router（轉述）→ 使用者
```

**為什麼會失敗：**
- 純粹的路由層，沒有領域價值
- 增加兩次轉述 → 資訊流失 + 約 2 倍 token 成本
- 使用者早就知道自己想要審查；他們大可直接呼叫 `/review`
- 重複了斜線指令與 `AGENTS.md` 中意圖對應已經做的工作

**改成這樣做：** 新增或改進斜線指令。在 `AGENTS.md` 中記錄意圖 → 指令的對應。

---

### B. 呼叫另一個 persona 的 persona

看到認證程式碼時，在內部呼叫 `security-auditor` 的 `code-reviewer`。

**為什麼會失敗：**
- Persona 是為了產生單一觀點而設計的；把它們串接起來就違背了這一點
- 呼叫方 persona 傳遞的摘要，會失去被呼叫 persona 所需的情境
- 失敗模式倍增（以哪個 persona 的輸出格式為準？適用誰的規則？）
- 對使用者隱藏成本

**改成這樣做：** 讓呼叫方 persona 在報告中*建議*後續稽核。由使用者或斜線指令執行第二輪。

---

### C. 會轉述的循序協調者

代替使用者依序呼叫 `/spec`、`/plan`、`/build` 等的 agent。

**為什麼會失敗：**
- 失去能抓到錯誤方向的人類檢查點
- 每次交接都會摘要情境，在長 pipeline 中累積飄移
- Token 成本加倍：每一步都有協調者回合 + sub-agent 回合
- 恰好在判斷最重要的時點剝奪使用者的主導權

**改成這樣做：** 讓使用者繼續擔任協調者。在 `README.md` 中記錄建議的順序，由使用者呼叫。

---

### D. 深層 persona 樹

`/ship` 呼叫 `pre-ship-coordinator`，它再呼叫 `quality-coordinator`，後者再呼叫 `code-reviewer`。

**為什麼會失敗：**
- 每一層都增加延遲與 token，卻沒有決策價值
- 除錯變成多層級的調查
- 末端的 persona 因多次摘要而失去情境

**改成這樣做：** 讓協調深度最多為 1（斜線指令 → persona）。合併在主 agent 中進行。

---

## 決策流程

考慮新的協調工作流程時，走過這個流程：

```
工作是對單一產物的單一觀點嗎？
├── 是 → 直接呼叫。停止。
└── 否 → 相同的組合會重複出現嗎？
         ├── 否 → 臨時直接呼叫。停止。
         └── 是 → 子任務是獨立的嗎？
                  ├── 否 → 由使用者循序執行斜線指令（模式 4）。
                  └── 是 → 平行展開並合併（模式 3）。
                           對照上方檢查清單驗證。
                           如果任何檢查不通過 → 退回單一 persona 指令（模式 2）。
```

---

## 何時在這份目錄中新增模式

只有在以下條件都成立之後，才新增項目：

1. 你已在實際工作中使用該模式至少兩次
2. 你能指出這個 repo 中展示它的具體產物
3. 你能說明為什麼既有模式行不通
4. 你能描述它的反模式陰影（人們會誤建成什麼）

過早加入的目錄項目，會變成沒人遵循的願望式文件。
