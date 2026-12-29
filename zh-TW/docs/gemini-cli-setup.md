# 在 Gemini CLI 使用 agent-skills（Using agent-skills with Gemini CLI）

## 設定

### 選項 1：以 skill 安裝（建議）

Gemini CLI 有原生的 skill 系統，會自動發現 `.gemini/skills/` 或 `.agents/skills/` 目錄中的 `SKILL.md` 檔案。每個 skill 在符合你的任務時隨需啟用。

**從 repo 安裝：**

```bash
gemini skills install https://github.com/addyosmani/agent-skills.git --path skills
```

**或從本機 clone 安裝：**

```bash
git clone https://github.com/addyosmani/agent-skills.git
gemini skills install /path/to/agent-skills/skills/
```

**只為特定工作區安裝：**

```bash
gemini skills install /path/to/agent-skills/skills/ --scope workspace
```

以工作區範圍安裝的 skill 會放在 `.gemini/skills/`（或 `.agents/skills/`）。使用者層級的 skill 會放在 `~/.gemini/skills/`。

安裝之後，以下列方式驗證：

```
/skills list
```

Gemini CLI 會自動把 skill 名稱與描述注入提示。當它辨識出相符的任務時，會先徵求啟用該 skill 的許可，再載入完整指示。

### 選項 2：GEMINI.md（持久情境）

如果你希望某些 skill 一律作為持久的專案情境載入（而不是隨需啟用），就把它們加到專案的 `GEMINI.md`：

```bash
# 以核心 skill 作為持久情境建立 GEMINI.md
cat /path/to/agent-skills/skills/incremental-implementation/SKILL.md > GEMINI.md
echo -e "\n---\n" >> GEMINI.md
cat /path/to/agent-skills/skills/code-review-and-quality/SKILL.md >> GEMINI.md
```

你也可以從獨立檔案匯入，以模組化的方式組織：

```markdown
# 專案指示

@skills/test-driven-development/SKILL.md
@skills/incremental-implementation/SKILL.md
```

使用 `/memory show` 確認已載入的情境，並在變更後以 `/memory reload` 重新整理。

> **Skill 與 GEMINI.md：** Skill 是隨需的專業知識，只在相關時啟用，讓你的情境視窗保持乾淨。GEMINI.md 提供每次提示都會載入的持久情境。階段專屬的工作流程使用 skill，常駐的專案慣例使用 GEMINI.md。

## 建議設定

### 常駐（GEMINI.md）

把這些加入為每個 session 的持久情境：

- `incremental-implementation`：以小而可驗證的切片建造
- `code-review-and-quality`：五面向審查

### 隨需（Skill）

把這些安裝為 skill，讓它們只在相關時啟用：

- `test-driven-development`：實作邏輯或修復 bug 時啟用
- `spec-driven-development`：開始新專案或功能時啟用
- `frontend-ui-engineering`：建立 UI 時啟用
- `security-and-hardening`：安全審查期間啟用
- `performance-optimization`：效能工作期間啟用

## 進階設定

### MCP 整合

這個套件中的許多 skill 利用 [Model Context Protocol（MCP）](https://modelcontextprotocol.io/)工具與環境互動。例如：

- `browser-testing-with-devtools` 使用 `chrome-devtools` MCP 擴充功能。
- `performance-optimization` 能受益於與效能相關的 MCP 工具。

要啟用它們，請在 Gemini CLI 設定（`~/.gemini/settings.json`，或專案中的 `.gemini/settings.json`）的 `mcpServers` 底下設定相關的 MCP 伺服器。

### Session hook

Gemini CLI 支援 session 生命週期 hook。你可以用它們在 session 開始時自動注入情境或執行驗證腳本。

要重現其他工具上的 `agent-skills` 體驗，可以設定一個 `SessionStart` hook，提醒你有哪些可用的 skill，或載入 meta-skill。這個 repo 中的 `hooks/session-start.sh` 就是現成的腳本：它把 `using-agent-skills` meta-skill 以標準的 `SessionStart` JSON 封裝輸出到 stdout。

### 明確載入情境

你可以在提示中以 `@` 符號引用任何 skill，把它明確載入目前的 session：

```markdown
使用 @skills/test-driven-development/SKILL.md skill 實作這項修復。
```

當你想確保遵循特定工作流程、而不等待自動發現時，這很有用。

## 斜線指令

這個 repo 在 `.gemini/commands/` 底下附有 10 個斜線指令：8 個生命週期指令，加上 `/webperf` 與 `/a11y` 專家稽核。從專案根目錄執行時，Gemini CLI 會自動發現它們。

| 指令 | 做什麼 |
|---------|--------------|
| `/spec` | 在寫程式碼之前撰寫結構化的 spec |
| `/constraints` | 定義並強制執行專案的品質標準 |
| `/planning` | 把工作拆成小而可驗證的任務 |
| `/build` | 漸進地實作下一個任務 |
| `/test` | 執行 TDD 工作流程：紅燈、綠燈、重構 |
| `/review` | 五面向程式碼審查 |
| `/code-simplify` | 減少複雜度而不改變行為 |
| `/ship` | 透過平行 persona 展開執行上線前檢查清單 |
| `/webperf` | 稽核面向瀏覽器的 app 的 Core Web Vitals 與效能問題 |
| `/a11y` | 稽核介面的 WCAG 2.2 AA 符合性，並分流找到的違規 |

每個指令都會自動呼叫對應的 skill，不需要手動載入。

> **注意：** 請使用 `/planning` 而不是 `/plan`，因為 `/plan` 與 Gemini CLI 的內部指令名稱衝突。

## 使用提示

1. **優先使用 skill 而不是 GEMINI.md**：Skill 隨需啟用，讓你的情境視窗保持聚焦。只有想要一律載入時，才把 skill 放進 GEMINI.md。
2. **Skill 描述很重要**：每個 SKILL.md 的 frontmatter 都有 `description` 欄位，告訴 agent 何時啟用它。這個 repo 中的描述清楚說明 skill *做什麼*以及*何時*該觸發，已針對所有支援工具（Claude Code、Gemini CLI 等）的自動發現最佳化。
3. **使用 agent 進行審查**：要求結構化的程式碼審查時，複製 `agents/code-reviewer.md` 的內容。
4. **與參考資料結合**：處理測試或效能等特定品質領域時，引用 `references/` 中的檢查清單。
