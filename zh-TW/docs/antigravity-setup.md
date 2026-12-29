# 在 Antigravity CLI（agy）使用 agent-skills（Using agent-skills with Antigravity CLI）

`agent-skills` 套件可以作為 Antigravity CLI（`agy`）的原生 plugin 安裝，讓 agent 能使用結構化的工作流程與 persona。

## 設定

### 選項 1：原生 plugin 安裝（建議）

Antigravity CLI 有第一級的 [plugin 系統](https://www.agy.dev/docs/plugins/)，會註冊 skill 與 agent。這個 repository 也帶有舊式的指令 TOML，但受影響的 `agy` 版本不會提供它們轉換後的包裝；見[生命週期工作流程與指令相容性](#lifecycle-workflows-and-command-compatibility)。

**從遠端 repository 安裝：**

```bash
agy plugin install https://github.com/addyosmani/agent-skills.git
```

**從本機 clone 安裝：**

1. Clone repository：
   ```bash
   git clone https://github.com/addyosmani/agent-skills.git
   ```
2. 使用 `agy` 安裝 plugin：
   ```bash
   agy plugin install /path/to/agent-skills
   ```

這會驗證 plugin，並安裝到你的全域 Antigravity 設定目錄（`~/.gemini/config/plugins/agent-skills/`）。

> **注意：** 在目前的 agy 版本中，plugin 會放在 `~/.gemini/config/plugins/` 底下，而不是舊版本使用的舊路徑 `~/.gemini/antigravity-cli/plugins/`。如果你在舊路徑找不到 plugin，請先檢查 `~/.gemini/config/plugins/agent-skills/`。

### 選項 2：從 Gemini CLI 匯入

如果你已在舊有的 Gemini CLI 安裝中安裝了 `agent-skills`，可以直接匯入：
```bash
agy plugin import gemini
```

安裝之後，確認啟用中的 plugin：
```bash
agy plugin list
```

---

<a id="lifecycle-workflows-and-command-compatibility"></a>

## 生命週期工作流程與指令相容性

Antigravity 的[遷移工具](https://www.agy.dev/docs/cli/gcli-migration/)會把 `commands/*.toml` 中的 10 個舊式定義回報為「converted to skills」。在受影響的 `agy` 1.1.x 版本中，驗證會成功，但轉換後的包裝不會出現在斜線指令或 skill 目錄中。因此 `agy plugin validate` 成功只確認檔案格式正確，並不代表 `/build` 與其他簡短包裝可用。這個問題在 [agent-skills #445](https://github.com/addyosmani/agent-skills/issues/445) 與上游的 [antigravity-cli #788](https://github.com/google-antigravity/antigravity-cli/issues/788) 中追蹤。

在該匯入器限制存在期間，請直接使用原生 plugin skill：

| 預期的包裝 | Antigravity 直接呼叫方式 | 備註 |
|------------------|-------------------------------|-------|
| `/spec` | `/agent-skills:spec-driven-development` | 在寫程式碼之前撰寫結構化的 spec |
| `/constraints` | `/agent-skills:constraint-driven-development` | 定義並強制執行專案的品質標準 |
| `/planning` | `/agent-skills:planning-and-task-breakdown` | Antigravity 內建的 `/planning` 指令是另一個計畫模式控制 |
| `/build` | `/agent-skills:incremental-implementation` | 也要呼叫 `/agent-skills:test-driven-development`；只有包裝才有的 `/build auto` 協調無法使用 |
| `/test` | `/agent-skills:test-driven-development` | 執行紅燈-綠燈-重構工作流程 |
| `/review` | `/agent-skills:code-review-and-quality` | 執行五面向審查工作流程 |
| `/code-simplify` | `/agent-skills:code-simplification` | 簡化而不改變行為 |
| `/ship` | `/agent-skills:shipping-and-launch` | 無法使用包裝的自動 persona 展開；請個別呼叫專家 agent |
| `/webperf` | 從 `/agents` 選擇 `web-performance-auditor` | 這個工作流程是 persona，不是 skill |
| `/a11y` | `/agent-skills:accessibility-engineering` | 依 WCAG 2.2 AA 稽核介面，並修正找到的違規 |

不要在 TOML 檔案加入 YAML frontmatter 作為 workaround。Gemini CLI 以嚴格的解析器讀取平行的 TOML 指令格式，而 `---` frontmatter 會讓那些檔案成為無效的 TOML，卻不會改變 Antigravity 的轉換行為。

---

## Skill 與發現

Antigravity 會自動發現 plugin 的 `skills/` 目錄內的 skill。
* Antigravity 視需要把使用者的任務與意圖比對到相關的 skill。
* 如果任務符合某個 skill，agent 會載入該 skill，並在執行前請你授權。

---

## 驗證

要驗證你的本機 plugin 結構正確並包含所有 skill，執行：
```bash
agy plugin validate /path/to/agent-skills
```

然後開啟全新的 session，輸入 `/agent-skills:` 檢視帶命名空間的 skill 目錄。如果驗證器回報指令已轉換，但 `/build` 回傳 `No matches`，請使用上方的直接呼叫方式；重新安裝或加入 TOML `name` 欄位都無法解決這個已知的匯入器限制。

---

## 運作原理

### 1. 隨需啟用 skill
Antigravity CLI 會自動發現已安裝 plugin 之 `skills/` 目錄中的 `SKILL.md` 檔案。Agent 會依每個 skill frontmatter 中的觸發描述，在偵測到相符的開發者意圖時動態啟用適當的工作流程。

例如，當你要求 agent：
- **設計新系統** &rarr; 它會建議／啟用 `spec-driven-development`。
- **實作功能** &rarr; 它會啟用 `incremental-implementation` 與 `test-driven-development`。
- **修復 bug** &rarr; 它會啟用 `debugging-and-error-recovery`。

### 2. 專門的 agent persona
Plugin 會註冊 `agents/` 目錄中可重複使用的 subagent 定義：
- `code-reviewer.md`
- `security-auditor.md`
- `test-engineer.md`

你可以在 session 中直接呼叫這些 persona，或在以 subagent 委派任務時使用。

---

## 設定與自訂

### 專案專屬的強制規範（`AGENTS.md`）
要強制嚴格遵循 skill（例如在寫程式碼之前要求 spec 或計畫），請在工作區根目錄建立專案專屬的 `AGENTS.md`。在其中描述你專案的慣例、測試指令與必要的 skill 工作流程。

這個 repository 根目錄的 `AGENTS.md` 與 `CLAUDE.md`，是用來設定對 Agent Skills 本身做貢獻的 agent。不要把它們複製或連結到你的專案或全域 agent 設定；可重複使用的資產是 `skills/` 中的 skill。見 [Repo-scoped files](../../CONTRIBUTING.md#repo-scoped-files)。

### 沙箱模式
如果你想以受限的終端機權限執行 skill 或腳本（執行第三方驗證測試時較安全），請以下列方式啟動 CLI：

```bash
agy --sandbox
```

---

## 使用提示

1. **保持 plugin 更新：** 你可以用以下指令更新 CLI 或檢查較新的 plugin 版本：
   ```bash
   agy update
   ```
2. **執行前先審查：** 當 agent 使用這些 skill 執行複雜的重構任務時，使用 `Ctrl+r` 進入 **Artifact Review** 畫面，在提交之前審查、編輯或核准程式碼。
3. **控制權限：** 只有在你想略過手動工具核准提示的可信本機專案中，才使用 `--dangerously-skip-permissions` 旗標。
