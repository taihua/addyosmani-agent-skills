# Skill 解剖（Skill Anatomy）

這份文件描述 agent-skills skill 檔案的結構與格式。貢獻新 skill 或理解既有 skill 時，請以此為指南。

## 檔案位置

每個 skill 都位於 `skills/` 底下自己的目錄：

```
skills/
  skill-name/
    SKILL.md           # 必要：skill 定義
    scripts/           # 選用：skill 工作流程使用的可執行輔助程式
    references/        # 選用：skill 專屬的參考文件
    supporting-file.md # 選用：隨需載入的參考材料
```

`SKILL.md` 是唯一必要的檔案。只有在 skill 真的需要時才加入 `scripts/` 或 `references/`，較簡單的 skill 則完全省略。

## SKILL.md 格式

### Frontmatter（必要）

```yaml
---
name: skill-name-with-hyphens
description: 引導 agent 完成[任務／工作流程]。用於[具體的觸發條件]。
---
```

**規則：**
- `name`：小寫、以連字號分隔。必須與目錄名稱相符。
- `description`：以第三人稱說明 skill 做什麼開頭，再包含一個或多個明確的「Use when」觸發條件。同時包含*做什麼*與*何時*。最多 1024 個字元。
- 頂層鍵限於 [Agent Skills 規格](https://agentskills.io)的欄位：`name`、`description`、`license`、`compatibility`、`metadata` 與 `allowed-tools`。`model`、`tools`、`max_turns` 或 `context` 等廠商或執行期控制，放在 `metadata` 底下或各 agent 的轉接檔案中；見 [docs/advanced-per-agent-configuration.md](advanced-per-agent-configuration.md)。驗證器會拒絕任何其他頂層鍵。

已發布的名稱是相容性識別碼。特別是
`browser-testing-with-devtools` 是穩定的上游名稱，因為其他
skill 直接引用它。下游目錄可以重新命名它，但別名或
遷移對應由該目錄負責；這個 repository 不維護
僅供下游使用的別名。

**為什麼這很重要：** Agent 透過閱讀描述來發現 skill。描述會注入系統提示，所以必須告訴 agent 這個 skill 提供什麼，以及何時啟用它。不要摘要工作流程：如果描述包含流程步驟，agent 可能遵循摘要，而不去閱讀完整的 skill。

### 標準章節（建議模式）

上述的 frontmatter 契約是必要的。下方的章節版型是建議模式，不是僵化的範本：只要能清楚達成相同目的，同等的標題也可以接受。

```markdown
# Skill 標題

## 概觀
用一兩句話說明這個 skill 做什麼、為什麼重要。

## 何時使用
- 觸發條件的項目清單（症狀、任務類型）
- 何時**不該**使用（排除條件）

## [核心流程／工作流程／步驟]
主要的工作流程，拆成編號的步驟或階段。
在有幫助之處加入程式碼範例。
在有決策點之處使用流程圖（ASCII）。

## [特定技巧／模式]
針對特定情境的詳細指引。
程式碼範例、範本、設定。

## 常見的自我合理化
| 自我合理化 | 現實 |
|---|---|
| Agent 用來跳過步驟的藉口 | 這個藉口為什麼是錯的 |

## 警訊
- 顯示違反該 skill 的行為模式
- 審查時要留意的事

## 驗證
完成 skill 的流程後，確認：
- [ ] 結束條件的檢查清單
- [ ] 證據要求
```

## 各章節的目的

### 概觀
Skill 的「電梯簡報」。應該回答：這個 skill 做什麼？agent 為什麼應該遵循它？

### 何時使用
幫助 agent 與人類判斷這個 skill 是否適用於目前的任務。同時包含正面的觸發條件（「在 X 時使用」）與負面的排除條件（「不用於 Y」）。

### 核心流程
Skill 的核心。這是 agent 遵循的逐步工作流程。必須具體且可行動，而不是模糊的建議。

**好：**「執行 `npm test` 並確認所有測試通過」
**不好：**「確保測試有效」

### 常見的自我合理化
精心設計的 skill 最具特色的部分。這些是 agent 用來跳過重要步驟的藉口，並附上反駁。它們防止 agent 以自我合理化逃避遵循流程。

想想 agent 每次說「我之後再加測試」或「這很簡單，可以跳過 spec」的時候，這些都應該放在這裡，並附上基於事實的反駁。

### 警訊
違反該 skill 的可觀察跡象。在程式碼審查與自我監控時很有用。

### 驗證
結束條件。Agent 用來確認 skill 流程已完成的檢查清單。每個勾選框都應能以證據驗證（測試輸出、建置結果、截圖等）。

## 輔助檔案

只有在以下情況才建立輔助檔案：
- 參考材料超過 100 行（讓主要的 SKILL.md 保持聚焦）
- 需要程式碼工具或腳本
- 檢查清單長到足以獨立成檔

模式與原則在 50 行以下時保持內嵌。

如果 skill 不需要可執行的輔助程式，不要只為了與其他 skill 一致而建立空的 `scripts/` 目錄。空目錄只會增加雜訊，而不會改變 skill 的運作方式。

<a id="shared-references"></a>

## 共用參考資料

由超過一個 skill 使用的檢查清單（測試、安全、效能、無障礙、完成的定義）位於 repository 根目錄的 `references/`，刻意*不*放在任何 skill 目錄內。

這是套件層級的設計選擇。Agent Skills 規格把 skill 描述為自成一體的目錄，但這裡有好幾個 skill 指向相同的檢查清單。把它們放在一起會被迫二選一：把檢查清單複製到每個使用它的 skill，或選一個 skill「擁有」它，讓其他 skill 伸手進那個目錄。兩者都會隨時間飄移。位於 repo 根目錄的單一副本則維持為事實來源。

單一 skill 的安裝只會複製 `skills/<name>/`，所以每個 skill 都在 `skills/<name>/references/shared/` 帶著自己所用之共用檢查清單的副本，並以 `references/shared/security-checklist.md` 連結。`node scripts/sync-shared-references.js` 會從根目錄的檔案寫出那些副本：編輯根目錄的檢查清單或新增指向它的連結之後，執行這個腳本。`shared/` 屬於該腳本，每次執行都會重寫，所以絕不要手動編輯或在那裡新增檔案。每份副本都與根目錄檔案逐位元組相同，所以 git 只儲存一次；`.gitattributes` 把這些副本標記為 `linguist-generated`，讓 GitHub 在 diff 中收合它們；CI 以 `--check` 執行該腳本，當副本缺少、過時或不再被連結時就會失敗。符號連結可以避免副本，但 Git for Windows 預設會把它們取出成純文字檔。

目前的慣例：只由一個 skill 使用的材料，是該 skill 目錄內的輔助檔案；跨 skill 共用的材料放在 `references/`，每個使用它的 skill 都連結到 `skills/<name>/references/shared/` 中產生的副本。

## 情境效率

Skill 隨需載入：啟動時只有 skill 的名稱與描述在情境中。只有當 agent 判斷 skill 相關時，才會載入完整的 `SKILL.md`。要讓載入保持便宜：

- **讓 `SKILL.md` 少於 500 行。** 把詳細的參考材料移到輔助檔案。
- **撰寫具體的描述。** 精確的描述能幫助 agent 在正確時刻啟用 skill，其他時候則略過。
- **使用漸進式揭露。** 引用只在工作流程到達時才閱讀的輔助檔案。
- **優先使用腳本而不是內嵌程式碼。** 執行腳本不會消耗情境，只有輸出會。內嵌的程式碼區塊每次載入都要付出代價。
- **讓檔案引用維持一層深。** 從 `SKILL.md` 直接連結到輔助檔案，而不是透過中間文件串接。

## 腳本要求

當 skill 在 `scripts/` 底下附上可執行的輔助程式時，每個腳本都遵循以下慣例：

- 使用 `#!/bin/bash` shebang。
- 使用 `set -e` 以便快速失敗。
- 把狀態訊息寫到 stderr：`echo "Message" >&2`。
- 把機器可讀的輸出（JSON）寫到 stdout。
- 為暫存檔加入清理 trap。
- 以 `skills/<skill-name>/scripts/<script>.sh` 引用腳本路徑（相對於 repo）。

## 撰寫原則

1. **流程勝過知識。** Skill 是工作流程，不是參考文件。是步驟，不是事實。
2. **具體勝過籠統。**「執行 `npm test`」勝過「驗證測試」。
3. **證據勝過假設。** 每個驗證勾選框都需要證明。
4. **反自我合理化。** 每個可能被跳過的步驟，都需要在自我合理化表格中有反駁。
5. **漸進式揭露。** 主要的 SKILL.md 是進入點。輔助檔案只在需要時載入。
6. **留意 token。** 每個章節都必須證明自己值得存在。如果移除它不會改變 agent 的行為，就移除它。
7. **模型中立。** 寫下程序，而不是 workaround。見[寫下程序，而不是 workaround](#write-the-procedure-not-the-workaround)。

<a id="write-the-procedure-not-the-workaround"></a>

## 寫下程序，而不是 workaround

這個套件中的 skill 會在許多 agent 與模型世代上執行。因為某個模型會弄錯特定呼叫而存在的步驟，在其他每個模型上都是負債：它限制了原本能直接解決任務的 agent，也耗用較強模型做實際工作所需的回合。跨模型遷移的量測（[WikiSkill, arXiv:2608.27454](https://arxiv.org/abs/2608.27454)）顯示，針對某個模型的執行失敗而撰寫的 skill，可能讓較強的模型表現*比完全沒有 skill 時更差*。

**規則：** 如果某個步驟不指名某個模型、模型版本或某個 agent 的私有工具名稱就無法說明理由，它就屬於 issue，而不屬於 skill。描述能力（「執行聚焦的測試指令」、「寫入檔案」），而不是某個執行環境碰巧提供的機制（`run_command`、`write_to_file`）。

提出 skill 內容之前，檢查兩種壞味道：

- **過度規範的機制。** 只說明目標就足夠之處，卻規定確切的指令形式或序列化細節。如果理由是「否則模型 X 會弄錯」，它就是 workaround，不是程序。
- **破碎的診斷。** 用多步驟的檢查序列，去確認一個步驟就能確認的事。每個額外的步驟都耗用回合，而回合預算有限。

這裡談的是 skill 的*內容*；`references/` *路徑*的可攜性是另一個問題（見[共用參考資料](#shared-references)）。

## 命名慣例

- Skill 目錄：`lowercase-hyphen-separated`
- Skill 檔案：`SKILL.md`（一律大寫）
- 輔助檔案：`lowercase-hyphen-separated.md`
- 共用參考資料：存放在根目錄的 `references/`，不放在 skill 目錄內（原因見[共用參考資料](#shared-references)）。
- Skill 專屬的參考資料：單一輔助文件可以作為獨立檔案留在 skill 目錄中（即上方的 `Supporting files` 項目）；當數份相關文件隨 skill 一起移動時，針對自成一體、可發布的 skill，新興的慣例是把它們集中在 skill 目錄內的 `references/` 目錄，讓 skill 帶著自己的輔助文件。

## 跨 skill 引用

以名稱引用其他 skill：

```markdown
撰寫測試時遵循 `test-driven-development` skill。
如果建置壞掉，使用 `debugging-and-error-recovery` skill。
```

不要在 skill 之間重複內容，改用引用與連結。

## 必要與建議

必要：

- `skills/<skill-name>/SKILL.md` 檔案
- 帶有 `name` 與 `description` 的有效 YAML frontmatter
- 同時包含 skill 做什麼與何時使用的描述

建議：

- 上方所示的標準章節流程
- 對該 skill 讀起來更自然時，使用 `How It Works`、`Core Process` 或 `Workflow` 等同等標題
- 只有在能讓主要的 `SKILL.md` 保持聚焦時，才使用輔助檔案
