> 這是主 README 的繁體中文翻譯，僅供閱讀。安裝指令安裝的是上游的英文版 skill。翻譯範圍、原則與同步方式見 [TRANSLATING.md](TRANSLATING.md)。

# Agent Skills

**給 AI 程式設計 agent 使用的正式環境等級工程 skill。**

Skill 把資深工程師建造軟體時使用的工作流程、品質關卡與最佳實務編碼下來。這些 skill 經過包裝，讓 AI agent 在開發的每個階段都能一致地遵循。

<a href="https://trendshift.io/repositories/25200" target="_blank"><img src="https://trendshift.io/api/badge/repositories/25200" alt="addyosmani%2Fagent-skills | Trendshift" style="width: 250px; height: 55px;" width="250" height="55"/></a>

![Addy's Agent Skills](https://addyosmani.com/assets/images/addys-agent-skills.jpg)

```
  DEFINE          PLAN           BUILD          VERIFY         REVIEW          SHIP
 ┌──────┐      ┌──────┐      ┌──────┐      ┌──────┐      ┌──────┐      ┌──────┐
 │ Idea │ ───▶ │ Spec │ ───▶ │ Code │ ───▶ │ Test │ ───▶ │  QA  │ ───▶ │  Go  │
 │Refine│      │  PRD │      │ Impl │      │Debug │      │ Gate │      │ Live │
 └──────┘      └──────┘      └──────┘      └──────┘      └──────┘      └──────┘
  /spec          /plan          /build        /test         /review       /ship
```

圖示說明：六個階段依序為定義（精煉點子）、規劃（spec／PRD）、建立（實作程式碼）、驗證（測試與除錯）、審查（品質關卡）、出貨（上線）。

---

## 指令

10 個對應到開發生命週期的斜線指令。每個指令都會自動啟用正確的 skill。

| 你在做什麼 | 指令 | 關鍵原則 |
|-------------------|---------|---------------|
| 定義要建造什麼 | `/spec` | 先 spec 再程式碼 |
| 規劃如何建造 | `/plan` | 小而原子的任務 |
| 漸進地建造 | `/build` | 一次一個切片 |
| 證明它有效 | `/test` | 測試就是證明 |
| 設定品質標準 | `/constraints` | 決定一次，處處強制執行 |
| 合併之前審查 | `/review` | 改善程式碼健康 |
| 稽核 web 效能 | `/webperf` | 最佳化之前先量測 |
| 稽核無障礙 | `/a11y` | 自動化只是冒煙測試；手動驗證才算完成稽核 |
| 簡化程式碼 | `/code-simplify` | 清楚勝過聰明 |
| 出貨到正式環境 | `/ship` | 越快越安全 |

在 Claude Code 中，這些會以 plugin 指令安裝。當內建指令同名時（例如 `/review`），請使用帶命名空間的形式：`/agent-skills:review`。

有了 spec 之後，想減少手動步驟嗎？**`/build auto`** 會產生計畫，並在一次核准後實作每個任務：你核准一次計畫，然後它自主執行。它移除的是任務*之間*的人類介入，不是驗證：每個任務仍以測試驅動並個別提交，遇到失敗或有風險的步驟就會暫停。

Skill 也會依你正在做的事自動啟用：設計 API 會觸發 `api-and-interface-design`，建立 UI 會觸發 `frontend-ui-engineering`，依此類推。

---

<a id="quick-start"></a>

## 快速開始

**最快的方式：任何 agent，一個指令。** 開放的 [skills CLI](https://github.com/vercel-labs/skills) 可安裝到 70 多種 agent（Claude Code、Cursor、Codex、Copilot、Cline 等）：

```bash
npx skills add addyosmani/agent-skills            # 安裝全部 26 個 skill
npx skills add addyosmani/agent-skills --list     # 安裝前先瀏覽
```

或取用個別的 skill：

```bash
npx skills add addyosmani/agent-skills --skill code-review-and-quality   # 合併前的五面向審查
npx skills add addyosmani/agent-skills --skill interview-me              # 需求質問，一次一個問題
npx skills add addyosmani/agent-skills --skill test-driven-development   # 強制執行紅燈-綠燈-重構
```

偏好原生整合？在下方選擇你的工具。

<details>
<summary><b>Claude Code（建議）</b></summary>

**從 marketplace 安裝：**

```
/plugin marketplace add addyosmani/agent-skills
/plugin install agent-skills@addy-agent-skills
```

> **SSH 錯誤？** Marketplace 透過 SSH clone repo。如果你沒有在 GitHub 上設定 SSH 金鑰，可以[加入你的 SSH 金鑰](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account)，或在加入 marketplace 的步驟中使用完整的 HTTPS URL，強制以 HTTPS clone：
> ```bash
> /plugin marketplace add https://github.com/addyosmani/agent-skills.git
> /plugin install agent-skills@addy-agent-skills
> ```
>
> 如果在 Windows 或 macOS 上，`/plugin install` 仍以 `git@github.com: Permission denied (publickey)` 失敗，建議的 workaround 是設定一次 Git，為子行程的 clone 把 GitHub SSH URL 改寫為 HTTPS：
> ```bash
> git config --global url."https://github.com/".insteadOf git@github.com:
> ```

**本機／開發：**

```bash
git clone https://github.com/addyosmani/agent-skills.git
claude --plugin-dir /path/to/agent-skills
```

</details>

<details>
<summary><b>Cursor</b></summary>

把工作流程 skill 放在 `.cursor/skills/` 底下（從 `agent-skills/skills/` 同步），簡短的政策放在 `.cursor/rules/*.mdc`；不要把完整的 skill 貼到規則中。這兩個目錄都位於你的專案；這個 repo 沒有附帶 `.cursor/` 資料夾。見 [docs/cursor-setup.md](docs/cursor-setup.md)。

</details>

<details>
<summary><b>Antigravity CLI</b></summary>

以原生 plugin 安裝 skill 與 subagent。在受影響的 Antigravity CLI 版本中，舊式指令 TOML 會回報為已轉換，但無法發現其包裝指令；請直接呼叫底層帶命名空間的 skill。見 [docs/antigravity-setup.md](docs/antigravity-setup.md#lifecycle-workflows-and-command-compatibility)。

**從 repo 安裝：**

```bash
agy plugin install https://github.com/addyosmani/agent-skills.git
```

**從本機 clone 安裝：**

```bash
git clone https://github.com/addyosmani/agent-skills.git
agy plugin install ./agent-skills
```

</details>

<details>
<summary><b>Gemini CLI</b></summary>

以原生 skill 安裝以供自動發現，或加到 `GEMINI.md` 作為持久情境。見 [docs/gemini-cli-setup.md](docs/gemini-cli-setup.md)。

**從 repo 安裝：**

```bash
gemini skills install https://github.com/addyosmani/agent-skills.git --path skills
```

**從本機 clone 安裝：**

```bash
gemini skills install ./agent-skills/skills/
```

</details>

<details>
<summary><b>Windsurf</b></summary>

把 skill 內容加到你的 Windsurf 規則設定。見 [docs/windsurf-setup.md](docs/windsurf-setup.md)。

</details>

<details>
<summary><b>OpenCode</b></summary>

把 skill 複製到 `.opencode/skills/`（或 `~/.config/opencode/skills/`）、加入專案本機的 `AGENTS.md`，並使用內建的 `skill` 工具進行 agent 驅動的執行。可以在 `.opencode/commands/` 底下加入選用的斜線指令。

見 [docs/opencode-setup.md](docs/opencode-setup.md)。

</details>

<details>
<summary><b>GitHub Copilot</b></summary>

把 `agents/` 中的 agent 定義當成 Copilot persona 使用，並把 skill 內容放在 `.github/copilot-instructions.md`。生命週期斜線指令（`/spec`、`/plan`、`/build`、`/test`、`/review`、`/ship`）是 Claude Code 指令，不會出現在 Copilot 中；請改以名稱呼叫 skill（`/spec-driven-development`……）。見 [docs/copilot-setup.md](docs/copilot-setup.md)。

使用獨立的 `copilot` CLI？以 plugin 安裝，見 [docs/copilot-cli-setup.md](docs/copilot-cli-setup.md)。

</details>

<details>
  <summary><b>Kiro IDE 與 CLI</b></summary>
  Kiro 的 skill 位於 ".kiro/skills/" 底下，可存放在專案或全域層級。Kiro 也支援 Agents.md。請見 Kiro 文件 https://kiro.dev/docs/skills/
</details>

<details>
<summary><b>Codex</b></summary>

以原生 Codex plugin 安裝（Codex CLI v0.122+）：

```bash
codex plugin marketplace add addyosmani/agent-skills
codex plugin add agent-skills@agent-skills
```

第一個指令註冊 marketplace；第二個安裝 plugin。Codex 透過 `.codex-plugin/plugin.json` 直接讀取根目錄的 `skills/`。安裝之後，在聊天中以 `@` 呼叫 skill（例如 `@spec-driven-development`）。本機安裝與疑難排解請見 [docs/codex-setup.md](docs/codex-setup.md)。

</details>

<details>
<summary><b>Command Code</b></summary>

以內建的 `cmd skills` 指令原生安裝。Command Code 會 clone repo、發現每個 `SKILL.md`，並安裝到 `.commandcode/skills/`：

```bash
cmd skills add addyosmani/agent-skills            # 選擇要安裝的 skill（專案）
cmd skills add addyosmani/agent-skills --global   # 為所有專案安裝（~/.commandcode/skills/）
cmd skills add addyosmani/agent-skills -s spec-driven-development  # 安裝特定的 skill
```

已安裝的 skill 會出現在 TUI 斜線選單中，例如 `/spec-driven-development`。見 [docs/commandcode-setup.md](docs/commandcode-setup.md)。

</details>

<details>
<summary><b>其他 agent</b></summary>

Skill 是單純的 Markdown，可搭配任何接受系統提示或指示檔的 agent。見 [docs/getting-started.md](docs/getting-started.md)。可以安裝這個套件、但沒有列在上方的宿主工具，見 [docs/other-hosts.md](docs/other-hosts.md)。

</details>



---

## 導入

已經安裝了嗎？如何推行這個套件取決於你的程式碼庫。**[導入指南](docs/adoption-guide.md)**涵蓋兩條路徑：全新專案從第一天起採用完整生命週期，或既有程式碼庫採用漸進、驗證優先的推行。

---

<a id="all-26-skills"></a>

## 全部 26 個 skill

上方的指令是進入點。這個套件總共包含 26 個 skill：25 個生命週期 skill，加上 `using-agent-skills` meta-skill。每個 skill 都是結構化的工作流程，帶有步驟、驗證關卡與反自我合理化表格。你也可以直接引用任何 skill。

### Meta：找出適用哪個 skill

| Skill | 做什麼 | 何時使用 |
|-------|-------------|----------|
| [using-agent-skills](skills/using-agent-skills/SKILL.md) | 把進來的工作對應到正確的 skill 工作流程，並定義共用的運作規則 | 開始 session，或決定適用哪個 skill |

### 定義：釐清要建造什麼

| Skill | 做什麼 | 何時使用 |
|-------|-------------|----------|
| [interview-me](skills/interview-me/SKILL.md) | 一次一個問題的訪談，找出使用者真正想要的，而不是他們認為自己應該想要的，直到約 95% 的信心 | 要求不夠明確，或使用者說「interview me」／「grill me」 |
| [idea-refine](skills/idea-refine/SKILL.md) | 以結構化的發散／收斂思考，把模糊的點子變成具體的提案 | 你有需要探索的粗略概念 |
| [spec-driven-development](skills/spec-driven-development/SKILL.md) | 在寫任何程式碼之前，撰寫涵蓋目標、指令、結構、程式碼風格、測試與邊界的 PRD | 開始新專案、功能或重大變更 |
| [constraint-driven-development](skills/constraint-driven-development/SKILL.md) | 以合理的預設門檻訪談你的品質標準、撰寫 CONSTRAINTS.md、依成本安排每項檢查，並抓出為了變綠燈而讓檢查噤聲或跳過測試的 agent | 沒有寫下任何標準，或 agent 產出的內容多到沒人讀得完 |

### 規劃：拆解

| Skill | 做什麼 | 何時使用 |
|-------|-------------|----------|
| [planning-and-task-breakdown](skills/planning-and-task-breakdown/SKILL.md) | 把 spec 拆解成小而可驗證的任務，附上驗收條件與依賴順序 | 你有 spec，需要可實作的單位 |

### 建立：撰寫程式碼

| Skill | 做什麼 | 何時使用 |
|-------|-------------|----------|
| [incremental-implementation](skills/incremental-implementation/SKILL.md) | 薄的垂直切片：實作、測試、驗證、提交。Feature flag、安全的預設值、易於 rollback 的變更 | 任何觸及超過一個檔案的變更 |
| [test-driven-development](skills/test-driven-development/SKILL.md) | 紅燈-綠燈-重構、測試金字塔（80/15/5）、測試大小、DAMP 勝過 DRY、Beyonce Rule、瀏覽器測試 | 實作邏輯、修復 bug 或改變行為 |
| [context-engineering](skills/context-engineering/SKILL.md) | 在正確的時機提供 agent 正確的資訊：規則檔、情境打包、MCP 整合 | 開始 session、切換任務，或輸出品質下降時 |
| [source-driven-development](skills/source-driven-development/SKILL.md) | 讓每個框架決策都以官方文件為依據：驗證、引用來源、標示未驗證的內容 | 你想為任何框架或函式庫取得權威、附來源的程式碼 |
| [doubt-driven-development](skills/doubt-driven-development/SKILL.md) | 以全新情境對進行中的每個非瑣碎決策做對抗式審查：CLAIM → EXTRACT → DOUBT → RECONCILE → STOP，並可選用由使用者授權的跨模型升級 | 風險很高（正式環境、安全、不可逆）、在不熟悉的程式碼中工作，或自信的輸出現在驗證比日後除錯便宜 |
| [frontend-ui-engineering](skills/frontend-ui-engineering/SKILL.md) | 元件架構、設計系統、狀態管理、響應式設計、WCAG 2.1 AA 無障礙 | 建立或修改面向使用者的介面 |
| [api-and-interface-design](skills/api-and-interface-design/SKILL.md) | 契約優先設計、Hyrum's Law、One-Version Rule、錯誤語意、邊界驗證 | 設計 API、模組邊界或公開介面 |

### 驗證：證明它有效

| Skill | 做什麼 | 何時使用 |
|-------|-------------|----------|
| [browser-testing-with-devtools](skills/browser-testing-with-devtools/SKILL.md) | 以 Chrome DevTools MCP 取得即時執行期資料：DOM 檢查、console 日誌、網路追蹤、效能剖析 | 建立或除錯任何在瀏覽器中執行的東西 |
| [debugging-and-error-recovery](skills/debugging-and-error-recovery/SKILL.md) | 五步驟分流：重現、定位、縮減、修復、防護。停線規則、安全的備援 | 測試失敗、建置壞掉或行為不如預期 |

### 審查：合併之前的品質關卡

| Skill | 做什麼 | 何時使用 |
|-------|-------------|----------|
| [code-review-and-quality](skills/code-review-and-quality/SKILL.md) | 五面向審查、變更大小（約 100 行）、嚴重程度標籤（Nit/Optional/FYI）、審查速度規範、拆分策略 | 合併任何變更之前 |
| [code-simplification](skills/code-simplification/SKILL.md) | Chesterton's Fence、Rule of 500，在完全保持行為的前提下減少複雜度 | 程式碼能運作，但比應有的更難閱讀或維護 |
| [security-and-hardening](skills/security-and-hardening/SKILL.md) | 預防 OWASP Top 10、認證模式、機密管理、依賴稽核、三層邊界系統 | 處理使用者輸入、認證、資料儲存或外部整合 |
| [performance-optimization](skills/performance-optimization/SKILL.md) | 先量測的做法：Core Web Vitals 目標、剖析工作流程、bundle 分析、反模式偵測 | 有效能需求，或你懷疑出現退步 |
| [accessibility-engineering](skills/accessibility-engineering/SKILL.md) | 依 WCAG 2.2 AA 稽核既有介面並修正找到的違規：axe-core 與 pa11y 指令、鍵盤與螢幕閱讀器測試、嚴重程度分流 | 出貨之前稽核頁面或元件的無障礙 |

### 出貨：有信心地部署

| Skill | 做什麼 | 何時使用 |
|-------|-------------|----------|
| [git-workflow-and-versioning](skills/git-workflow-and-versioning/SKILL.md) | Trunk-based development、原子 commit、變更大小（約 100 行）、以 commit 作為存檔點的模式 | 進行任何程式碼變更（一律適用） |
| [ci-cd-and-automation](skills/ci-cd-and-automation/SKILL.md) | Shift Left、越快越安全、feature flag、品質關卡 pipeline、失敗回饋迴圈 | 設定或修改建置與部署 pipeline |
| [deprecation-and-migration](skills/deprecation-and-migration/SKILL.md) | 程式碼即負債的心態、強制與建議性淘汰、遷移模式、移除殭屍程式碼 | 移除舊系統、遷移使用者或讓功能退場 |
| [documentation-and-adrs](skills/documentation-and-adrs/SKILL.md) | 架構決策紀錄、API 文件、內嵌文件標準：記錄*為什麼* | 做出架構決策、變更 API 或出貨功能 |
| [observability-and-instrumentation](skills/observability-and-instrumentation/SKILL.md) | 結構化日誌、RED 指標、OpenTelemetry 追蹤、以症狀為基礎的告警：邊建造邊埋設 | 加入遙測，或出貨任何在正式環境執行的東西 |
| [shipping-and-launch](skills/shipping-and-launch/SKILL.md) | 上線前檢查清單、feature flag 生命週期、分階段推出、rollback 程序、監控設定 | 準備部署到正式環境 |

---

## Agent persona

為有針對性的審查預先設定的專家 persona：

| Agent | 角色 | 觀點 |
|-------|------|-------------|
| [code-reviewer](agents/code-reviewer.md) | 資深 Staff Engineer | 以「staff engineer 會核准這個嗎？」為標準的五面向程式碼審查 |
| [test-engineer](agents/test-engineer.md) | QA 專家 | 測試策略、覆蓋率分析與 Prove-It 模式 |
| [security-auditor](agents/security-auditor.md) | 安全工程師 | 漏洞偵測、威脅建模、OWASP 評估 |
| [web-performance-auditor](agents/web-performance-auditor.md) | Web 效能工程師 | 具備快速／深度模式與指標誠實規則的 Core Web Vitals 稽核；透過 `/webperf` 執行 |
| [accessibility-auditor](agents/accessibility-auditor.md) | 無障礙工程師 | 附計分卡的 WCAG 2.2 AA 稽核，發現依真實使用者影響排序；透過 `/a11y` 執行 |

決策矩陣、協調規則，以及 persona 如何與 skill 和斜線指令組合，請見 [docs/agents.md](docs/agents.md)。

---

## 參考檢查清單

Skill 在需要時取用的快速參考材料：

| 參考資料 | 涵蓋內容 |
|-----------|--------|
| [definition-of-done.md](references/definition-of-done.md) | 每個變更都要通過的全專案常設標準，並與各任務的驗收條件對照 |
| [testing-patterns.md](references/testing-patterns.md) | 測試結構、命名、mock、React/API/端到端範例、反模式（JavaScript/TypeScript） |
| [security-checklist.md](references/security-checklist.md) | Commit 前檢查、認證、輸入驗證、標頭、CORS、OWASP Top 10 |
| [performance-checklist.md](references/performance-checklist.md) | Core Web Vitals 目標、前端／後端檢查清單、量測指令 |
| [accessibility-checklist.md](references/accessibility-checklist.md) | 鍵盤導覽、螢幕閱讀器、視覺設計、ARIA、測試工具 |
| [observability-checklist.md](references/observability-checklist.md) | 值班問題、結構化日誌、RED/USE 指標、追蹤、以症狀為基礎的告警、上線前關卡 |
| [orchestration-patterns.md](references/orchestration-patterns.md) | 認可的多 persona 協調模式、反模式，以及「persona 不呼叫 persona」規則 |

---

## Skill 如何運作

每個 skill 都遵循一致的解剖結構：

```
SKILL.md
├── Frontmatter
│   ├── name：lowercase-hyphen-name
│   └── description：引導 agent 完成[任務]。用於……
├── 概觀           → 這個 skill 做什麼
├── 何時使用       → 觸發條件
├── 流程           → 逐步的工作流程
├── 自我合理化     → 藉口 + 反駁
├── 警訊           → 出問題的跡象
└── 驗證           → 證據要求
```

**關鍵設計選擇：**

- **是流程，不是散文。** Skill 是 agent 遵循的工作流程，不是它們閱讀的參考文件。每個都有步驟、檢查點與結束條件。
- **反自我合理化。** 每個 skill 都包含一張表格，列出 agent 用來跳過步驟的常見藉口（例如「我之後再加測試」），並附上有文件的反駁。
- **驗證不可妥協。** 每個 skill 都以證據要求結尾：測試通過、建置輸出、執行期資料。「看起來沒問題」絕不足夠。
- **漸進式揭露。** `SKILL.md` 是進入點。輔助參考資料只在需要時載入，讓 token 用量維持最低。

---

## 專案結構

可攜的核心位於共用目錄。宿主工具專屬的路徑是原生的發現慣例，不是品牌別名；重新命名或合併它們，會弄壞掃描那些確切位置的工具。

| 層次／取用者 | Repository 路徑 | 用途 |
|---|---|---|
| 共用工作流程核心 | `skills/`（26 個 skill） | 每個整合都使用的可攜 `SKILL.md` 工作流程 |
| 共用審查材料 | `agents/`（5 個 persona）、`references/`（7 份檢查清單） | 安裝整個 repo 時附帶的專家審查者與套件層級檢查清單 |
| Claude Code 轉接 | `.claude/commands/`（10 個指令）、`.claude-plugin/`、`hooks/` | 斜線指令包裝、marketplace metadata 與生命週期 hook |
| Gemini CLI 轉接 | `.gemini/commands/`（10 個指令） | Gemini 原生的 TOML 指令包裝 |
| Antigravity CLI 轉接 | `commands/`（10 個指令）、`plugin.json` | 舊式 TOML 包裝與根目錄 plugin manifest；見[已知的包裝限制](docs/antigravity-setup.md#lifecycle-workflows-and-command-compatibility) |
| Codex 轉接 | `.codex-plugin/`、`.agents/plugins/` | Codex plugin metadata 與 marketplace 註冊；Codex 直接取用 `skills/` |
| GitHub Copilot CLI 轉接 | `plugin.json` | 根目錄 plugin metadata；Copilot CLI 依慣例發現 `skills/`，不會註冊生命週期包裝 |
| 貢獻者工具 | `scripts/`、`evals/`（26 個案例檔）、`.github/workflows/` | 驗證、路由評測與 CI |
| 文件 | `docs/` | 通用指引與各工具的設定指南 |

沒有納入版本控制之轉接目錄的工具，會把共用的 `skills/` 核心安裝或複製到自己的原生位置。[快速開始](#quick-start)連結了每個受支援宿主工具的設定指南。

---

## 為什麼要用 Agent Skills？

AI 程式設計 agent 預設走最短路徑，這往往代表跳過 spec、測試、安全審查，以及讓軟體可靠的實務。Agent Skills 給 agent 結構化的工作流程，強制執行資深工程師對正式環境程式碼所抱持的相同紀律。

每個 skill 都編碼了得來不易的工程判斷：*何時*寫 spec、測試*什麼*、*如何*審查，以及*何時*出貨。這些不是通用的提示，而是有主見、流程驅動的工作流程，正是它們區分了正式環境品質與原型品質的工作。

Skill 融入了 Google 工程文化的最佳實務，包括 [Software Engineering at Google](https://abseil.io/resources/swe-book) 與 Google 的[工程實務指南](https://google.github.io/eng-practices/)中的概念。你會在 API 設計中看到 Hyrum's Law、在測試中看到 Beyonce Rule 與測試金字塔、在程式碼審查中看到變更大小與審查速度規範、在簡化中看到 Chesterton's Fence、在 git 工作流程中看到 trunk-based development、在 CI/CD 中看到 Shift Left 與 feature flag，還有一個把程式碼視為負債的專門淘汰 skill。這些不是抽象原則，而是直接嵌入 agent 所遵循的逐步工作流程中。

---

## 與其他專案的比較

想知道它與 [Superpowers](https://github.com/obra/superpowers) 或 [Matt Pocock 的 skill](https://github.com/mattpocock/skills) 相比如何？請見 **[docs/comparison.md](docs/comparison.md)**，其中誠實地並列比較三者形態上的差異與各自適用的時機，並附上一項對照的[正面比較實驗](https://www.linkedin.com/pulse/superpowers-vs-agent-skills-faster-shipping-safer-reasoning-om-mishra-dzakf/)連結。

---

## 貢獻

Skill 應該**具體**（可行動的步驟，不是模糊的建議）、**可驗證**（有明確的結束條件與證據要求）、**經過實戰考驗**（以真實工作流程為基礎），而且**精簡**（只包含引導 agent 所需的內容）。

格式規格請見 [docs/skill-anatomy.md](docs/skill-anatomy.md)，指南請見 [CONTRIBUTING.md](../CONTRIBUTING.md)；要套用模型路由、工具限制與其他各 agent 執行期控制，而不破壞可攜的 `SKILL.md` frontmatter，請見 [docs/advanced-per-agent-configuration.md](docs/advanced-per-agent-configuration.md)。

---

## 團隊

agent-skills 由以下成員建造與維護：

| | 姓名 | GitHub | 角色 |
|---|------|--------|------|
| <img src="https://github.com/addyosmani.png?size=120" width="60" height="60" alt="Addy Osmani"> | **Addy Osmani** | [@addyosmani](https://github.com/addyosmani) | 創作者 |
| <img src="https://github.com/federicobartoli.png?size=120" width="60" height="60" alt="Federico Bartoli"> | **Federico Bartoli** | [@federicobartoli](https://github.com/federicobartoli) | 協作者 |
| <img src="https://github.com/nucliweb.png?size=120" width="60" height="60" alt="Joan León"> | **Joan León** | [@nucliweb](https://github.com/nucliweb) | 協作者 |

---

## 授權

MIT：在你的專案、團隊與工具中使用這些 skill。
