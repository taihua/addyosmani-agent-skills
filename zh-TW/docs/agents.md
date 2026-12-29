# Agent Persona（Agent Personas）

以單一觀點扮演單一角色的專家 persona。每個 persona 都是一個 Markdown 檔案，由你的 harness（Claude Code、Cursor、Copilot 等）當成系統提示取用。

| Persona | 角色 | 最適合 |
|---------|------|----------|
| [code-reviewer](../agents/code-reviewer.md) | 資深 Staff Engineer | 合併前的五面向審查 |
| [security-auditor](../agents/security-auditor.md) | 安全工程師 | 漏洞偵測、OWASP 式稽核 |
| [test-engineer](../agents/test-engineer.md) | QA 工程師 | 測試策略、覆蓋率分析、Prove-It 模式 |
| [web-performance-auditor](../agents/web-performance-auditor.md) | Web 效能工程師 | Core Web Vitals 稽核、載入／渲染／網路分析 |
| [accessibility-auditor](../agents/accessibility-auditor.md) | 無障礙工程師 | WCAG 2.2 AA 符合性稽核、鍵盤與螢幕閱讀器審查、對比 |

## Persona 與 skill、指令的關係

三個層次，各有不同的工作：

| 層次 | 它是什麼 | 範例 | 組合中的角色 |
|-------|-----------|---------|------------------|
| **Skill** | 帶有步驟與結束條件的工作流程 | `code-review-and-quality` | *如何做*：從 persona 或指令內部呼叫 |
| **Persona** | 具有觀點與輸出格式的角色 | `code-reviewer` | *誰來做*：採取某個觀點、產生報告 |
| **指令** | 面向使用者的進入點 | `/review`、`/ship` | *何時做*：組合 persona 與 skill |

使用者（或斜線指令）就是協調者。**Persona 不呼叫其他 persona。** Skill 是 persona 工作流程中必經的環節。

## 何時使用哪一種

### 直接呼叫 persona
當你想對目前的變更取得單一觀點，且使用者在場參與時選擇這個。

- 「審查這個 PR」→ 直接呼叫 `code-reviewer`
- 「`auth.ts` 有安全問題嗎？」→ 直接呼叫 `security-auditor`
- 「結帳流程缺少哪些測試？」→ 直接呼叫 `test-engineer`
- 「稽核產品頁的 Core Web Vitals」→ 直接呼叫 `web-performance-auditor`
- 「這個頁面能用螢幕閱讀器操作嗎？」→ 直接呼叫 `accessibility-auditor`

### 斜線指令（背後是單一 persona）
當有可重複的工作流程，否則你每次都得重新解釋時選擇這個。

- `/webperf` → 包裝 `web-performance-auditor`，對 web app 進行以效能為重點的稽核
- `/a11y` → 包裝 `accessibility-auditor`，進行 WCAG 2.2 AA 稽核

`/review` 與 `/test` 不是 persona 包裝。它們在主 session 中執行 `code-review-and-quality` 與 `test-driven-development` skill，也就是對話情境所在之處。若要在全新情境中取得 `code-reviewer` 或 `test-engineer`，請直接呼叫 persona 或執行 `/ship`。

### 斜線指令（協調者：展開）
只有當**獨立**的調查可以平行執行，並產生由單一 agent 合併的報告時，才選擇這個。

- `/ship` → 平行展開到 `code-reviewer` + `security-auditor` + `test-engineer`，再把它們的報告綜合成 go/no-go 決策

這是本 repo 唯一認可的協調模式。完整的模式目錄與反模式請見 [references/orchestration-patterns.md](../references/orchestration-patterns.md)。

## 決策矩陣

```
工作是對單一產物的單一觀點嗎？
├── 是 → 直接呼叫 persona
└── 否 → 子任務是獨立的嗎（沒有共用的可變狀態、沒有順序）？
         ├── 是 → 平行展開的斜線指令（例如 /ship）
         └── 否 → 由使用者循序執行斜線指令（/spec → /plan → /build → /test → /review）
```

## 實作範例：有效的協調

`/ship` 是本 repo 中典型的展開式協調者：

```
/ship
  ├──（平行）code-reviewer    → 審查報告
  ├──（平行）security-auditor → 稽核報告
  └──（平行）test-engineer    → 覆蓋率報告
                  ↓
        合併階段（主 agent）
                  ↓
        go/no-go 決策 + rollback 計畫
```

為什麼這樣可行：
- 每個 sub-agent 處理相同的 diff，但產生**不同的觀點**
- 它們彼此沒有依賴 → 真正的平行化，實際節省等待時間
- 每個都在全新的情境視窗中執行 → 主 session 保持整潔
- 合併步驟很小，而且能受益於完整情境，所以留在主 agent

## 實作範例：無效的協調（不要這樣建）

一個工作是「決定要呼叫哪個其他 persona」的 `meta-orchestrator` persona：

```
/work-on-pr → meta-orchestrator
                  ↓（決定「這需要審查」）
              code-reviewer
                  ↓（回傳）
              meta-orchestrator（轉述結果）
                  ↓
              使用者
```

為什麼會失敗：
- 純粹的路由層，沒有領域價值
- 增加兩次轉述 → 資訊流失 + 2 倍 token 成本
- 使用者早就知道自己想要審查；讓他們直接呼叫 `/review`
- 重複了斜線指令與 `AGENTS.md` 意圖對應已經做的工作

## Persona 的規則

1. 一個 persona 就是一個角色加上一種輸出格式。如果發現自己在加入第二個角色，就建立第二個 persona。
2. **Persona 不呼叫其他 persona。** 組合是斜線指令或使用者的工作。在 Claude Code 上，這也是平台的硬性限制（*「subagent 不能產生其他 subagent」*），所以這條規則會替你強制執行。
3. Persona 可以呼叫 skill（*如何做*）。
4. 每個 persona 檔案都以「組合方式」區塊結尾，說明它的定位。

## 與 Claude Code 的互通

本 repo 的 persona 設計成不需修改，就能當成 Claude Code subagent 與 Agent Teams 隊友運作：

- **作為 subagent：** 啟用這個 plugin 時會自動發現（不需要設定路徑）。使用 Agent 工具並指定 `subagent_type: code-reviewer`（或 `security-auditor`、`test-engineer`）。`/ship` 是典型範例。
- **作為 Agent Teams 隊友**（實驗性，需要 `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`）：產生隊友時引用相同的 persona 名稱。Persona 的內容會作為額外指示**附加到**隊友的系統提示（不是取代），所以你的 persona 文字位於主導者安裝的團隊協調指示（SendMessage、任務清單工具等）之上。

Subagent 只把結果回報給主 agent。Agent Teams 讓隊友彼此直接傳訊。報告就足夠時使用 subagent；當 sub-agent 需要質疑彼此的發現時（例如競爭假設除錯），使用 Agent Teams。完整的對應請見 [references/orchestration-patterns.md](../references/orchestration-patterns.md)。

Plugin agent 不支援 `hooks`、`mcpServers` 或 `permissionMode` frontmatter，這些欄位會被默默忽略。在這裡撰寫新 persona 時避免依賴它們。

## 新增 persona

1. 以既有 persona 使用的相同 frontmatter 格式建立 `agents/<role>.md`。
2. 定義角色、範圍、輸出格式與規則。
3. 在底部加入**組合方式**區塊（何時直接呼叫／透過什麼呼叫／不要從另一個 persona 呼叫）。
4. 把 persona 加入本檔案頂端的表格。
5. 如果這個 persona 開啟了新的協調模式，就記錄在 `references/orchestration-patterns.md`，而不是在 persona 檔案中自行發明模式。
