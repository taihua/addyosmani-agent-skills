# agent-skills 入門（Getting Started with agent-skills）

agent-skills 可搭配任何接受 Markdown 指示的 AI 程式設計 agent。這份指南涵蓋通用做法。各工具專屬的設定請見專門的指南。

想在設定自己的專案之前先看實作範例嗎？
[互動教學](https://skills.addy.ie/tutorials/)會帶你走過
全新專案的建造、既有專案的功能，以及安全的自動化迴圈，
並附上可複製的提示，適用於 Claude Code、Codex 或任何其他 agent。

## Skill 如何運作

每個 skill 都是一個 Markdown 檔案（`SKILL.md`），描述特定的工程工作流程。載入 agent 的情境後，agent 會遵循該工作流程，包括驗證步驟、要避免的反模式與結束條件。

**Skill 不是參考文件。** 它們是 agent 遵循的逐步流程。

## 快速開始（任何 agent）

### 1. Clone repository

```bash
git clone https://github.com/addyosmani/agent-skills.git
```

### 2. 選擇 skill

瀏覽 `skills/` 目錄。每個子目錄都包含一個 `SKILL.md`，內含：
- **何時使用**：表示適用這個 skill 的觸發條件
- **流程**：逐步的工作流程
- **驗證**：如何確認工作已完成
- **常見的自我合理化**：agent 可能用來跳過步驟的藉口
- **警訊**：違反該 skill 的跡象

### 3. 把 skill 載入你的 agent

把相關的 `SKILL.md` 內容複製到你 agent 的系統提示、規則檔或對話中。最常見的做法：

**系統提示：** 在 session 開始時貼上 skill 內容。

**規則檔：** 把 skill 內容加到專案的規則檔（CLAUDE.md、.cursorrules 等）。

**對話：** 給予指示時引用 skill：「這項變更請遵循 test-driven-development 流程。」

### 4. 需要時使用 meta-skill 進行發現

如果你的 agent 沒有原生的 skill 路由，就從載入 `using-agent-skills` skill 開始。它包含一張流程圖，把任務類型對應到適當的 skill。

如果你的宿主工具已能從描述發現並啟用 skill，就不要再把 `using-agent-skills` 貼到常駐的系統提示或規則檔。那會為相同任務造成兩個路由器。請改為安裝個別的 skill，讓宿主工具隨需啟用。

### 既有專案不需要遷移

使用你 agent 的一般設定方式，從既有專案的根目錄安裝套件，
然後繼續在該專案中工作。Skill 會在任務相符時啟用；
它們不需要新的 repository 版型，也不需要
一次性轉換既有程式碼。

不要把這個 repository 根目錄的 `AGENTS.md` 或 `CLAUDE.md` 複製到專案中。
那些檔案是用來設定 agent-skills 本身的貢獻者。只加入 skill，
以及你的 agent 平常會讀取的專案專屬指示。若要在既有程式碼庫中
漸進推行，請遵循[導入指南](adoption-guide.md)。

## 建議設定

要推行到真實專案嗎？**[導入指南](adoption-guide.md)**涵蓋兩條端到端的路徑：全新專案從第一天起採用完整生命週期，以及既有程式碼庫漸進、驗證優先的推行。以下設定是快速版本。

### 最精簡（從這裡開始）

把三個必要的 skill 載入你的規則檔：

1. **spec-driven-development**：用來定義要建造什麼
2. **test-driven-development**：用來證明它有效
3. **code-review-and-quality**：用來在合併前驗證品質

這三個涵蓋 AI 輔助開發中最關鍵的品質缺口。

### 完整生命週期

若要全面涵蓋，依階段載入 skill：

```
開始專案：    spec-driven-development → planning-and-task-breakdown
開發期間：    incremental-implementation + test-driven-development
合併之前：    code-review-and-quality + security-and-hardening
部署之前：    shipping-and-launch
```

### 感知情境的載入

不要一次載入所有 skill，那會浪費情境。載入與目前任務相關的 skill：

- 在處理 UI？載入 `frontend-ui-engineering`
- 在除錯？載入 `debugging-and-error-recovery`
- 在設定 CI？載入 `ci-cd-and-automation`

## Skill 解剖

每個 skill 都遵循相同的結構：

```
YAML frontmatter（name、description）
├── 概觀：這個 skill 做什麼
├── 何時使用：觸發條件
├── 核心流程：逐步的工作流程
├── 範例：程式碼範例與模式
├── 常見的自我合理化：藉口與反駁
├── 警訊：違反該 skill 的跡象
└── 驗證：結束條件檢查清單
```

完整規格請見 [skill-anatomy.md](skill-anatomy.md)。

## 使用 agent

`agents/` 目錄包含預先設定的 agent persona：

| Agent | 用途 |
|-------|---------|
| `code-reviewer.md` | 五面向程式碼審查 |
| `test-engineer.md` | 測試策略與撰寫 |
| `security-auditor.md` | 漏洞偵測 |
| `web-performance-auditor.md` | Core Web Vitals 與效能稽核（透過 `/webperf`） |
| `accessibility-auditor.md` | WCAG 2.2 AA 符合性稽核（透過 `/a11y`） |

需要專門審查時載入 agent 定義。例如，請你的程式設計 agent「使用 code-reviewer agent persona 審查這項變更」，並提供 agent 定義。

## 使用指令

`.claude/commands/` 目錄包含 Claude Code 的斜線指令：

| 指令 | 呼叫的 skill |
|---------|---------------|
| `/spec` | spec-driven-development |
| `/constraints` | constraint-driven-development |
| `/plan` | planning-and-task-breakdown |
| `/build` | incremental-implementation + test-driven-development |
| `/build auto` | planning-and-task-breakdown → incremental-implementation + test-driven-development（整個計畫，一次核准） |
| `/test` | test-driven-development |
| `/review` | code-review-and-quality |
| `/code-simplify` | code-simplification |
| `/ship` | shipping-and-launch |
| `/webperf` | web-performance-auditor（專家 agent，僅限 web app） |
| `/a11y` | accessibility-engineering + accessibility-auditor（專家稽核，僅限介面） |

> **注意：** 以 Claude Code plugin 安裝時，你可能會看到類似
> _"Default commands/ folder is ignored because the manifest sets 'commands'"_ 的警告。
> 這是預期行為。根目錄的 `commands/` 目錄屬於 Antigravity CLI，
> 並刻意與 `.claude/commands/` 分開。所有 Claude Code 斜線指令
> 都會從 `.claude/commands/` 正確載入；這項警告只是表面上的。

## 使用參考資料

`references/` 目錄包含補充的檢查清單：

| 參考資料 | 搭配使用 |
|-----------|----------|
| `testing-patterns.md` | test-driven-development |
| `performance-checklist.md` | performance-optimization |
| `security-checklist.md` | security-and-hardening |
| `accessibility-checklist.md` | frontend-ui-engineering |
| `definition-of-done.md` | 所有 skill／每個變更 |
| `observability-checklist.md` | observability-and-instrumentation |
| `orchestration-patterns.md` | doubt-driven-development |

需要超出 skill 涵蓋範圍的詳細模式時，載入參考資料。

## Spec 與任務產物

`/spec` 與 `/plan` 指令會建立工作產物（`SPEC.md`、`tasks/plan.md`、`tasks/todo.md`）。在工作進行期間，把它們視為**持續更新的文件**：

- 開發期間把它們納入版本控制，讓人類與 agent 有共同的事實來源。
- 範圍或決策改變時更新它們。
- 如果你的 repo 不想長期保留這些檔案，就在合併之前刪除，或把資料夾加入 `.gitignore`；工作流程不要求它們永久存在。

<a id="working-across-sessions"></a>

### 跨 session 工作

相同的產物就是 session 之間的交接。小任務可以在一個 session 中跑完整個生命週期。任何非瑣碎的工作，每個階段使用全新的 session（spec → plan → build → review）能讓情境保持聚焦；把工作往前帶的是核准過的檔案，不是對話：

- spec：`SPEC.md`，或你的 spec 實際所在之處
- `tasks/plan.md` 與 `tasks/todo.md`，或計畫指定的外部 tracker（如果你使用的話）

**切換之前**，確認這些檔案反映了仍然適用的決策、你核准的範圍、尚未解決的問題、下一個任務，以及目前的驗證狀態（執行了哪些測試、對照什麼）。

**在新的 session 中**，做任何事之前先閱讀實際的檔案並查看 `git status`。不要假設有你在產物中看不到的核准。把記錄下來的「測試通過」視為針對特定基準的主張：如果程式碼之後有變動、如果它沒說明對什麼執行了什麼，或你即將觸碰它涵蓋的區域，就重新執行它涵蓋的檢查。如果基準仍然成立，就採信它並進行下一個任務；重點是檢查要與變動的內容成比例，而不是每次交接都跑完整套件。

#### 任務邊界重啟與 Ralph 迴圈

`/build auto` 可以在一個 session 中執行整個核准的計畫。它不要求也不會為每個任務啟動全新的行程。它逐任務的狀態更新、驗證結果與 commit，讓每個已完成的任務都成為可重啟的邊界，所以有能力的外部 harness 可以在那裡結束並恢復，而不依賴聊天歷史。

Shell 層級的「Ralph 迴圈」是 harness 的行為，不是另一個 skill 工作流程。如果你使用它，只在目前的任務到達已記錄的邊界之後才重啟；重新進入時，先閱讀持久的產物與 repository 狀態，再選擇下一個待辦任務。行程結束不代表任務通過，而重啟也不得繞過核准關卡。交接檢查清單請見 `context-engineering` skill 的**可重新啟動的 Session 邊界**一節。

這不需要 `/spec` 與 `/plan` 包裝，一般的請求在任何 agent 中都能運作，包括只安裝了 skill 的 `npx skills add`：

> 閱讀 SPEC.md，再把它拆成小而可驗證的任務，附上驗收條件與依賴順序。存到 tasks/plan.md 與 tasks/todo.md。先不要寫產品程式碼，先把計畫給我看。

> 閱讀 SPEC.md、tasks/plan.md 與 tasks/todo.md，再檢查實際狀況：`git status`，加上重新執行已記錄的驗證狀態不再涵蓋的任何檢查。告訴我下一個未勾選的任務與任何仍未解決的事項，然後停止：我會在你開始之前確認範圍。如果計畫看起來不完整，就說明缺了什麼，而不是重寫它。

## 提示

1. 任何非瑣碎的工作都**從 spec-driven-development 開始**
2. 撰寫程式碼時**一律載入 test-driven-development**
3. **不要跳過驗證步驟**，它們就是重點所在
4. **有選擇地載入 skill**，情境並非越多越好
5. **使用 agent 進行審查**，不同觀點會抓到不同問題
