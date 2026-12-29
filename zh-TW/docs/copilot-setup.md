# 在 GitHub Copilot 使用 agent-skills（Using agent-skills with GitHub Copilot）

這份指南涵蓋 VS Code 中的 Copilot。獨立的 `copilot` 命令列工具請見 [copilot-cli-setup.md](copilot-cli-setup.md)。

**安裝實際上給你的是：** skill。每個已安裝的 skill 都會成為以其 frontmatter `name` 命名的斜線指令：`/spec-driven-development`、`/test-driven-development` 等。`npx skills add addyosmani/agent-skills` 與下方的手動複製都只安裝 skill。這兩種方式都不會複製這個 repo 的簡短生命週期包裝（`/spec`、`/plan`、`/build`、`/test`、`/review`、`/ship`），它們是位於 `.claude/commands/` 的 Claude Code 指令。請使用完整的 skill 名稱，或加入自己的別名，見[生命週期工作流程](#lifecycle-workflows)。

> **`/spec`、`/plan`、`/build`、`/test`、`/review`、`/code-simplify`、`/webperf` 與 `/ship` 絕不會出現在 Copilot 中。** 它們是 Claude Code 指令，而 Copilot 不讀取 `.claude/commands/`。安裝之後看不到它們是預期行為，不是漏了步驟。請改以 skill 自己的名稱呼叫：以 `/spec-driven-development` 代替 `/spec`、以 `/planning-and-task-breakdown` 代替 `/plan`，依此類推；完整對應請見[生命週期工作流程](#lifecycle-workflows)。在 VS Code 上，如果你想要簡短形式，可以自行加入[簡短別名](#optional-short-spec-style-aliases)。

## 設定

### Copilot 指示

Copilot 支援在你的 repository 中使用 `.github/skills`、`.claude/skills` 或 `.agents/skills` 目錄建立 agent skill。

```bash
mkdir -p .github/skills/test-driven-development .github/skills/code-review-and-quality

# 為必要的 skill 建立檔案
cat /path/to/agent-skills/skills/test-driven-development/SKILL.md > .github/skills/test-driven-development/SKILL.md
cat /path/to/agent-skills/skills/code-review-and-quality/SKILL.md > .github/skills/code-review-and-quality/SKILL.md
```

無論使用這兩種方式中的哪一種，結果都是在這三個專案路徑之一底下，每個 skill 目錄有一個 `SKILL.md`。以全域／使用者旗標執行的安裝程式會寫到其他地方，請查看其輸出中使用的路徑。在 Copilot Chat 中執行 `/skills` 開啟 **Configure Skills** 選單，確認發現了什麼。

更多細節請參考 [為 GitHub Copilot 建立 agent skill](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/coding-agent/create-skills) 與 VS Code 的 [agent skill](https://code.visualstudio.com/docs/agent-customization/agent-skills) 指南。

### Agent persona（*.agent.md）

Copilot 支援專門的 agent persona。使用 agent-skills 的 agent：

> **重要：** GitHub Copilot 要求自訂 agent 檔案命名為 `*.agent.md`。
> 命名為 `*.md` 的檔案會被 Copilot 默默忽略。
> 詳情請見 [VS Code 自訂 agent 文件](https://code.visualstudio.com/docs/copilot/customization/custom-agents#_custom-agent-file-structure)。

```bash
# 建立 agents 目錄並複製 agent 定義
mkdir -p .github/agents
cp /path/to/agent-skills/agents/code-reviewer.md .github/agents/code-reviewer.agent.md
cp /path/to/agent-skills/agents/test-engineer.md .github/agents/test-engineer.agent.md
cp /path/to/agent-skills/agents/security-auditor.md .github/agents/security-auditor.agent.md
```

在 Copilot Chat 中呼叫 agent：
- `@code-reviewer Review this PR`
- `@test-engineer Analyze test coverage for this module`
- `@security-auditor Check this endpoint for vulnerabilities`

### 自訂指示（使用者層級）

想在所有 repository 使用的 skill：

1. 開啟 VS Code → Settings → GitHub Copilot → Custom Instructions
2. 加入你最常用的 skill 摘要

## 建議設定

### .github/copilot-instructions.md

GitHub Copilot 透過 `.github/copilot-instructions.md` 支援專案層級的指示。

```markdown
# 專案程式碼標準

## 測試
- 先寫測試再寫程式碼（TDD）
- 對 bug：先寫失敗的測試，再修復（Prove-It 模式）
- 測試層級：單元 > 整合 > 端到端（使用能捕捉該行為的最低層級）
- 每次變更後執行 `npm test`

## 程式碼品質
- 從五個面向審查：正確性、可讀性、架構、安全、效能
- 每個 PR 都必須通過：lint、型別檢查、測試、建置
- 程式碼或版本控制中沒有機密

## 實作
- 以小而可驗證的增量建造
- 每個增量：實作 → 測試 → 驗證 → 提交
- 絕不把格式變更與行為變更混在一起

## 邊界
- 一律要做：提交前執行測試、驗證使用者輸入
- 先詢問：資料庫 schema 變更、新依賴
- 絕不能做：提交機密、移除失敗的測試、跳過驗證
```

### 專門的 agent

在 Copilot Chat 中使用這些 agent 進行有針對性的審查工作流程。

<a id="lifecycle-workflows"></a>

## 生命週期工作流程

Skill 預設可由使用者呼叫，所以一旦被發現，整個生命週期就能以 skill 自己的名稱使用，不需要額外設定：

| 工作流程 | Copilot 呼叫方式 | 備註 |
|----------|--------------------|-------|
| 定義 | `/spec-driven-development` | 在寫程式碼之前撰寫結構化的 spec |
| 規劃 | `/planning-and-task-breakdown` | 產生 `tasks/plan.md` 與 `tasks/todo.md` |
| 建立 | `/incremental-implementation` | 搭配 `/test-driven-development`；一次一個切片 |
| 驗證 | `/test-driven-development` | 紅燈-綠燈-重構，對 bug 使用 Prove-It |
| 審查 | `/code-review-and-quality` | 五面向審查 |
| 稽核無障礙 | `/accessibility-engineering` | WCAG 2.2 AA 稽核；repository 的簡短指令包裝是 `/a11y` |
| 出貨 | `/shipping-and-launch` | 上線就緒程度 |

輸入 `/` 瀏覽這個工作區實際載入了什麼。

自然語言是備案，無論斜線指令是否出現，在任何 Copilot 介面都能運作：

> 使用 spec-driven-development skill 為[該功能]撰寫 spec。

> 使用 code-review-and-quality skill 審查我已暫存的變更。

<a id="optional-short-spec-style-aliases"></a>

### 選用：簡短的 `/spec` 式別名

VS Code 的 extension-host 本機 agent 支援位於 `.github/prompts/<name>.prompt.md` 的 [prompt 檔案](https://code.visualstudio.com/docs/agent-customization/prompt-files)，每一個都會成為 `/<name>` 斜線指令。Agent Host **不**使用 prompt 檔案，在那裡請使用上方的 skill 名稱。

別名只是通往單一 skill 的薄捷徑，僅此而已。這些別名沒有實作這個 repo 的 Claude Code 指令中的協調：`/build auto` 的單次核准、規劃加實作流程，以及 `/ship` 的平行 persona 展開。在 Copilot 上重現它是另一項獨立工作，不是單一檔案的別名能涵蓋的。預設優先使用 skill 名稱；只有在簡短形式值得多一個檔案時才使用別名。

建立一個別名，且不覆寫既有檔案：

```bash
mkdir -p .github/prompts
[ -e .github/prompts/spec.prompt.md ] || cat > .github/prompts/spec.prompt.md <<'EOF'
---
description: 在寫程式碼之前撰寫結構化的 spec
---

使用 spec-driven-development skill。

針對目標與目標使用者、核心功能與驗收條件、
技術堆疊的偏好與限制，以及已知的邊界提出釐清問題。
然後撰寫涵蓋目標、指令、專案結構、程式碼風格、
測試策略與邊界的 spec。存成專案根目錄的 SPEC.md，
並在撰寫任何程式碼之前與我確認。
EOF
```

重新載入視窗，然後輸入 `/spec`。

其餘的別名，執行相同的 `mkdir`/`cat` 區塊並換掉檔名（檔名*就是*指令名稱），`description` 與內文則取自下表。**取代 `---` frontmatter 以下的整個內文**，而不只是 skill 名稱：spec 內文中關於 SPEC.md 與釐清問題的指示只屬於定義階段，留著它們會讓 `/plan` 或 `/test` 去寫 spec。

| 別名檔案 | `description` | 完整內文：frontmatter 以下的所有內容 |
|------------|---------------|--------------------------------------------------|
| `.github/prompts/plan.prompt.md` | 把核准的 spec 拆成有順序、可驗證的任務 | 使用 planning-and-task-breakdown skill。閱讀 spec，再把工作拆成小而可獨立驗證的任務，每個都有驗收條件與明確的依賴順序。把結果存到 `tasks/plan.md` 與 `tasks/todo.md`。不要寫任何產品程式碼；把計畫給我看並等待我核准。 |
| `.github/prompts/build.prompt.md` | 以測試優先實作下一個規劃的任務 | 使用 incremental-implementation 與 test-driven-development skill。閱讀 `tasks/plan.md` 與 `tasks/todo.md`，再取下一個未勾選的任務，而且只做那一個。先寫失敗的測試、讓它通過、重構、執行套件，並勾選任務。到此停止並回報變更了什麼。 |
| `.github/prompts/test.prompt.md` | 在滿足測試的程式碼之前先寫測試 | 使用 test-driven-development skill。對新行為，在任何實作之前先寫一個捕捉它的失敗測試。對 bug，先以失敗的測試重現它，再修復。每一步之後執行套件，並把紅燈與綠燈的輸出給我看。 |

請自行撰寫內文，或取自此表，而不是逐字複製 `.claude/commands/*.md`：那些檔案以 `agent-skills:<name>` 引用 skill，這是 Claude Code 的 plugin 命名空間，對 Copilot 沒有意義。

### 如果 skill 斜線指令沒有出現

先排除預期的情況：如果你只缺少簡短的生命週期包裝（`/spec`、`/plan`、`/build`、`/test`、`/review`、`/ship`），就沒有任何問題，它們是 Claude Code 指令，絕不會出現在 Copilot 中（見頂端的說明）。以下步驟適用於 skill 自己的名稱（例如 `/spec-driven-development`）也缺少的情況。

依序檢查以下各項；`/spec-driven-development` 缺少與 `/spec` 缺少的原因不同：

1. **檢查 skill 放在哪裡。** 每個 skill 都需要自己的目錄，內含 `SKILL.md`。這份指南使用的專案層級路徑是 `.github/skills/`、`.claude/skills/` 與 `.agents/skills/`；但以全域／使用者旗標執行的安裝程式會寫到工作區之外（`~/.agents/skills/` 與同等路徑），所以不在這三處的 skill 可能只是安裝在個人範圍。對照 [VS Code agent skill 文件](https://code.visualstudio.com/docs/agent-customization/agent-skills)確認實際路徑，如果你想要專案範圍，就重新安裝到專案中。
2. **檢查 frontmatter。** `name` 必須存在且有效，它*就是*斜線指令。frontmatter 選擇不允許使用者呼叫的 skill 不會出現。
3. **檢查 Configure Skills 選單。** 執行 `/skills` 並確認該 skill 在這裡已啟用。
4. **開啟全新的 session。** 新加入的 skill 不一定會在對話中途被採用。
5. **檢查 host。** 如果 `/spec-driven-development` 可用而你的 `/spec` 別名不行，你很可能在 Agent Host 上，它不讀取 prompt 檔案。
6. **檢查版本。** VS Code（**Help → About**）與 Copilot Chat 擴充功能；skill 作為斜線指令是近期的功能，所以任何一個落後就更新。

## 使用提示

1. **保持指示精簡**：Copilot 指示在聚焦時效果最好。摘要關鍵規則，而不是放入完整的 skill 檔案。
2. **使用 agent 進行審查**：code-reviewer、test-engineer 與 security-auditor agent 是為 Copilot 的 agent 模型設計的。
3. **在聊天中引用**：處理特定階段時，把相關的 skill 內容貼到 Copilot Chat 作為情境。
4. **與 PR 審查結合**：設定 Copilot 使用 code-reviewer agent persona 審查 PR。
