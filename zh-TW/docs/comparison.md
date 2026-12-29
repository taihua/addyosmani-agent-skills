<!--
  這份文件是給評估本專案的開發者看的。它「不是」skill，
  也不打算載入 agent 的情境。它放在 docs/，
  以免進入 agent 的工作集合。
-->

# agent-skills 與其他專案的比較（How agent-skills compares）

人們常問 **agent-skills** 與他們最常聽到的另外兩個「給程式設計 agent 的 skill」集合有什麼關係：**Superpowers**（Jesse Vincent / obra）與 **Matt Pocock 的 skill**。三者都很好、有許多共同的 DNA，也都值得學習。這一頁誠實地描繪它們在*形態*上的差異，讓你可以選擇適合自己工作方式的那一個，或從三者各取所需。

> **TL;DR**：它們為不同的時刻最佳化。**agent-skills** 組織*整個產品生命週期*（定義、規劃、建立、驗證、審查、出貨），具備審查 persona、反自我合理化防護，以及 repo 內的評測框架，用來檢查 skill 是否真的能正確路由並表現。**Superpowers** 側重*自主、重推理*的執行，使用 subagent、嚴格的 pipeline 與 worktree 隔離。**Matt Pocock 的 skill** 是從一位專家的日常工作流程提煉出的*犀利、有主見的 Claude Code 工具組*，招牌是「grill me」質問迴圈。抽象地說，沒有哪個是「最好」的；取決於你眼前的工作。

---

## 一覽

| | **agent-skills** | **Superpowers** | **Matt Pocock 的 skill** |
|---|---|---|---|
| **核心理念** | 把完整的資深工程生命週期編碼成 skill | 建立在可組合 skill 之上的完整開發*方法論* | 一位專家的 Claude Code 工作流程，開源且持續演進 |
| **組織原則** | SDLC **階段**（從定義到出貨），前方有 meta-skill 路由器 | 單一有紀律的迴圈：腦力激盪、規劃、執行、審查 | 精選的工具箱，含聚焦且可組合的指令 |
| **目錄規模** | 26 個 skill，橫跨整個生命週期 | 約 14 個 skill，深耕內層建造迴圈 | 約 30 個 skill，分為 engineering / productivity / in-progress / deprecated |
| **生命週期涵蓋** | 廣：點子精煉、API 與 UI 設計、安全、效能、CI/CD、可觀測性、淘汰、ADR、上線 | 深但窄：TDD、除錯、規劃、審查、撰寫 skill | 偏重定義與建立：質問、PRD、issue、TDD、架構、bug 分流、知識管理 |
| **進入點** | 與階段 1:1 對應的斜線指令（`/spec` `/plan` `/build` `/test` `/review` `/code-simplify` `/ship`，加上 `/webperf` 與 `/a11y` 專家稽核），並有 `/build auto` 完整計畫模式 | 以 skill 串接的 pipeline（`brainstorming`、`writing-plans`、`subagent-driven-development`） | 斜線指令（`/grill-me`、`/tdd`、`/to-prd`、`/diagnosing-bugs`、`/grill-with-docs`） |
| **獨特機制** | 每個 skill 都有反自我合理化表格與警訊；`/ship` 中平行的審查 **persona**；參考檢查清單；CI 中的**三層評測框架** | Subagent 驅動開發，搭配任務審查者（spec + 品質）與修正迴圈；git worktree 隔離；會撰寫 skill 的 skill，並經過壓力測試 | **質問**基本元件（一次一個問題、走訪設計樹）；以接縫為基礎的 TDD；明確區分使用者呼叫與模型呼叫；issue tracker 整合 |
| **品質量測** | 對目錄執行觸發、路由與行為評測（在 repo 內，部分在 CI 中） | 壓力測試方法論是其理念核心；評測套件本身現在位於另一個 repo | repo 內沒有提供 |
| **工具涵蓋** | Claude Code、Cursor、Gemini CLI、Antigravity、OpenCode、Windsurf、Copilot、Kiro、Codex、Command Code，以及 `npx skills` CLI | 涵蓋面最廣、變動最活躍者之一：Claude Code、Codex、Cursor、Copilot CLI、OpenCode、Kimi、Factory Droid、Antigravity、Pi | 以 Claude Code 為先，透過 `npx skills add` 發布；其他 agent 可用但契合度不一 |
| **治理** | 積極審查並合併社群貢獻；每個 skill 都附評測 | 大多由一人撰寫；有大量未合併的社群 PR 積壓 | 一人撰寫、自行合併，在公開環境中開發 |
| **最適合** | 帶著功能走過每個階段，每階段都有人類檢查點 | 長時間、自主、重推理或探索性的工作 | 務實、久經考驗的日常迴圈，在需求與 TDD 上最強 |

*（我們刻意省略星數與採用數據：不同部落格引用的數字差異極大，而且每週都在變。三者都有活躍的使用與維護。）*

---

## 三個專案，用它們自己的話來說

### Superpowers（obra）

一套建立在可組合 skill 之上的完整軟體開發*方法論*。它押注於**自主性與事前推理**。一個 session 會執行刻意線性的 pipeline：蘇格拉底式的腦力激盪，寫出註明日期的 spec 並只允許一次交接；詳細的計畫，寫到可以由「品味不佳又沒有背景資訊的熱情初階工程師」執行；接著是 subagent 驅動的執行，由全新的 subagent 實作每個任務，任務審查者在結案前對 spec 符合度與程式碼品質兩者簽核，對標示的任何問題都有修正迴圈，最後再以能力最強的模型審查整個分支。Git worktree 讓平行工作保持隔離，而它的 `writing-skills` skill 把 TDD 套用到文件本身：沒有先有失敗測試的 skill 就不出貨。

它的優勢很實在：交出一大塊工作，回來時就有審查過的結果，而且有強力的防護避免 agent 以自我合理化繞過流程。取捨則是這份紀律的反面。涵蓋範圍窄（它是內層迴圈的建造方法論，不是從安全到上線的生命週期）、單一 pipeline 對小變更可能顯得沉重，而近期的方向一直是在償還這項成本，例如合併為單一任務審查者，換得約兩倍的速度與一半的 token。社群最強烈要求的多 agent 團隊執行，目前還沒有內建。

**Repo：** <https://github.com/obra/superpowers>

### Matt Pocock 的 skill

Matt 開源了他實際使用的 Claude Code skill，這個集合已成長為廣泛而有主見的工具箱，並在公開環境中組織，甚至有可見的 `in-progress/` 與 `deprecated/` 目錄，示範了這些 skill 所宣揚的紀律。它的重心不是 TDD，而是**質問（grilling）**：一個可重複使用的質問迴圈，一次問一個問題，走訪設計樹的每個分支並依序解決依賴，為每個問題提供建議答案，能讀程式碼庫就不發問，而且在你確認共同理解之前拒絕繼續。`grill-me` 與 `grill-with-docs` 是它的薄包裝。它的 TDD skill 也很獨特，而且樂於離經叛道（「重構不是迴圈的一部分」，它屬於程式碼審查），並且刻意區分使用者呼叫與模型呼叫的 skill，把 agent 情境視為稀缺預算。

它的優勢在於真實與犀利：這是一位非常優秀的工程師實際出貨的方式，不是委員會想像中的框架，而需求質問迴圈真的非常出色。取捨在於：實務上以 Claude Code 為先（其他 agent 會浮現可靠性上的毛邊）、repo 內沒有評測可抓回歸、建立階段之後的生命週期涵蓋薄弱，而且有些 skill 與個人設定精靈及 tracker 慣例耦合。近期的工作正從單一 session 的 skill，推向透過 issue tracker 的多 session 協調（進行中的 `wayfinder`）。

**Repo：** <https://github.com/mattpocock/skills> · 相關：<https://github.com/mattpocock/agent-rules-books>

### agent-skills（本專案）

agent-skills 把**整個產品生命週期**組織成 skill，並以 meta-skill（`using-agent-skills`）把任務導向正確的那一個。每個 skill 都帶有**常見的自我合理化**表格（agent 用來跳過步驟的藉口，逐一反駁）與**警訊**。斜線指令與生命週期階段一對一對應；`/build auto` 一次執行整個核准的計畫；`/ship` 則平行展開審查 **persona**（`code-reviewer`、`security-auditor`、`test-engineer`、`web-performance-auditor`），再合併成 go/no-go。它在每個階段保留人類檢查點，附有包括完成的定義在內的七份參考檢查清單，並在大多數主要 agent 工具上運作，其中好幾個只需單一指令即可安裝。

較新、也是目前差異所在的是：repo 內有**三層評測框架**。第 1 層檢查結構，第 2 層檢查每個 skill 的描述是否帶有使用者實際會說的詞彙，且沒有兩個 skill 在路由上衝突（具確定性，在 CI 中執行），第 3 層則以每個 skill 的期望為 agent 的真實執行軌跡評分。另外兩者目前都沒有提供這種 repo 內、涵蓋整個目錄的量測。反過來誠實的取捨是：agent-skills 不像 Superpowers 那樣有單一而有主見的「執行流程」，而三者都還沒有妥善解決持久的跨 session 記憶。

---

## 真實的正面比較：Superpowers 與 agent-skills

Om Mishra 進行了一項對照實驗：在 Claude Code 中使用相同模型、相同 repo、相同提示，只改變 skill 框架，並寫成文章：

**["Superpowers vs Agent-Skills: Faster Shipping, Safer Reasoning"](https://www.linkedin.com/pulse/superpowers-vs-agent-skills-faster-shipping-safer-reasoning-om-mishra-dzakf/)**，作者 Om Mishra

公平地摘要：

- **agent-skills** 更快進入寫程式（約 8 分鐘對約 12 分鐘），並執行**更多驗證**（7 次對 5 次，包括完整測試套件）。更廣的驗證抓到了當下功能*之外*的相容性問題，那是功能專屬測試漏掉的。就該任務而言，他認為它在**驗證深度**上占優。
- **Superpowers** 投入更多**事前架構推理**；對於演進正式系統，以及沒有既定模式可循的探索性工作，他仍偏好以它作為日常主力。
- Token 效率實質上相同；兩者都重新規劃了一次。

這是一位開發者的單一任務實驗，不是基準測試，但它具體說明了核心取捨：**廣泛而有紀律的驗證，對上大量的事前推理**。他自己的結論最誠實：依任務選工具。

---

## 如何決定使用哪一個

一覽表告訴你它們的形態。以下是實務上如何選擇。

### 從你的工作形態開始

- **從頭到尾的完整功能？** agent-skills。三者之中只有它帶你從 spec 走過安全、效能與上線，每個階段都有檢查點，所以不會有東西默默跳過審查或上線前檢查。
- **想交出去就離開的一大塊模糊工作？** Superpowers。它的 pipeline 與 subagent 審查就是為了長時間執行，並交回已對照 spec 審查過的結果而打造。
- **快速、聚焦的日常迴圈，尤其是在寫程式之前把需求弄對？** Matt Pocock 的 skill。質問迴圈是三者中最犀利的需求工具，而且這個工具組不會妨礙你。

### 再衡量你真正在意的事

- **涵蓋廣度**（安全、效能、CI/CD、可觀測性、上線）：agent-skills 是明確的選擇；其他兩者聚焦於內層迴圈。
- **長時間執行的自主性**：Superpowers，這是它的設計目標。
- **小變更的低儀式感**：Pocock 的工具組最輕；agent-skills 提供中間檔位（小變更可以直接跳到 `/test` 與 `/review`）；Superpowers 的流程最重。
- **對 skill 本身有效的信心**：只有 agent-skills 在 repo 內有涵蓋整個目錄的評測，所以描述或路由的回歸會讓 CI 失敗，而不是之後以神秘的「為什麼 skill 沒觸發」浮現。
- **需求質問**：Pocock 的質問是參考實作；agent-skills 的 `interview-me` 精神相近，並正在加入選用的協作模式。
- **平台廣度**：agent-skills 與 Superpowers 幾乎到處都能執行；Pocock 在 Claude Code 上最自在。
- **每一步的人類關卡，或放手執行**：agent-skills 預設設有檢查點；Superpowers 刻意減少執行中途的確認。

### 具體情境

- *「出貨一個新 endpoint，合併前要有認證、測試與安全審查。」* agent-skills：從 `/spec` 到 `/ship`，最後展開 security-auditor 與 test-engineer persona。
- *「連夜重構一個棘手的子系統，早上再審查。」* Superpowers：把計畫交給它，讓 subagent 驅動開發與任務審查者執行。
- *「我有個模糊的點子，而且一直讓 agent 猜需求。」* 用 Pocock 的 `grill-me`（或 agent-skills 的 `interview-me`），在寫任何程式碼之前確定意圖。
- *「以測試優先修一個明確的 bug。」* 任何一個都行；使用你已經安裝的最輕的那個。
- *「讓一個工程團隊在整個 repo 中標準化使用 agent 的方式。」* agent-skills：階段指令、persona 與共用檢查清單給團隊共同的詞彙，評測則讓自訂 skill 保持誠實。
- *「撰寫自己的 skill，並知道它們會正確觸發。」* agent-skills，並對那些不容許被自我合理化繞過的 skill，借用 Superpowers 的壓力測試紀律。

### 個人與團隊

對個人開發者來說，品味與動能勝出：選擇預設值與你既有工作方式相符的那個，而儀式感最低的選項往往是最常被使用的。對團隊來說，考量轉向共同的結構與可強制執行的護欄：具名的階段、審查 persona、檢查清單，以及會讓 CI 失敗的評測，正是讓五個人（與他們的 agent）收斂到相同標準、而不是五套私人工作流程的東西。agent-skills 就是為這種情況打造的，不過團隊當然也能在其中採用 Superpowers 的審查紀律或 Pocock 的質問迴圈。

### 共同的前沿（三者皆然）

三者都還沒有妥善解決**持久的跨 session 記憶**：agent 在一個 session 中學到的東西，很少能乾淨地帶到下一個。三者都在圍繞著它打轉（學習紀錄檔、交接產物、以 tracker 支撐的規劃地圖）。如果這是你的瓶頸，請知道你正處在它們目前所能提供的邊緣，並預期暫時要自己拼接一些東西。

---

## 組合使用

你不必只選一個，但組合時要小心。這些是 Markdown skill，不是執行環境，所以挑選*個別* skill 的效果很好：在你的主要設定旁引入 Pocock 的 `grill-me`、Superpowers 的隔離模式，或特定的檢查清單。

行不通的是**同時**把其中兩個當成**啟用中的路由器**。疊加的 meta-skill 會爭奪指令名稱（`/tdd` 在兩處定義）、在路由邏輯上競爭，並帶入不同的 TDD 理念，所以你得到的是不可預測的行為，而不是兩者的優點。選一個框架作為主要路由器，再從其他框架單點借用。

---

## 來源

- Superpowers：<https://github.com/obra/superpowers>
- Matt Pocock 的 skill：<https://github.com/mattpocock/skills>
- Om Mishra，*Superpowers vs Agent-Skills*：<https://www.linkedin.com/pulse/superpowers-vs-agent-skills-faster-shipping-safer-reasoning-om-mishra-dzakf/>

*發現這裡對其他專案的描述有不正確之處？請開 issue 或 PR。我們寧可公平，也不要討好。*
