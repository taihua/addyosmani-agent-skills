# 開發者上手指南（Developer Onboarding）

這份指南是給**在** agent-skills repository 本身工作的人：貢獻 skill、修正文件、改善評測 harness。如果你想在自己的專案中*使用* skill，請改看 [getting-started.md](getting-started.md)。

這是導覽，不是規則手冊。規則位於 [CONTRIBUTING.md](../../CONTRIBUTING.md)（貢獻流程）、[skill-anatomy.md](skill-anatomy.md)（skill 格式）與 [evals/README.md](../../evals/README.md)（評測框架）；這份文件告訴你何時該讀哪一份，以及各部分如何組合。

---

## 1. 心智模型

這個 repo 有五個可組合的層次。了解每一層*的用途*，能避免最常見的貢獻錯誤（把參考材料放進 skill、建立會導向其他 persona 的 persona、在 skill 之間重複內容）。

| 層次 | 位置 | 工作 | 一詞概括 |
|---|---|---|---|
| **Skill** | `skills/<name>/SKILL.md` | 帶有驗證關卡的逐步工作流程 | *如何做* |
| **Persona** | `agents/<role>.md` | 具有觀點與輸出格式的角色 | *誰來做* |
| **指令** | `.claude/commands/`、`.gemini/commands/`、`commands/` | 面向使用者的進入點；協調層 | *何時做* |
| **參考資料** | `references/*.md` | Skill 隨需取用的檢查清單 | *檢查什麼* |
| **評測** | `evals/cases/<name>.json` | 證明 skill 正確觸發與表現 | *有沒有效* |

兩條值得及早內化的結構規則：

- **使用者（或斜線指令）就是協調者。** Persona 絕不呼叫其他 persona；唯一認可的多 persona 模式是平行展開加上合併步驟（見 [references/orchestration-patterns.md](../references/orchestration-patterns.md)）。
- **不要重複，要引用。** Skill 連結到其他 skill 與 `references/`，而不是重述內容。同樣的規則也適用於文件，包括這一份。

一個常讓人絆倒的範圍注意事項：repo 根目錄的 `AGENTS.md` 與 `CLAUDE.md`，是用來設定在*這個 repo* 上工作的 agent。它們不是可重複使用的資產，設定指南絕不能叫使用者把它們複製到自己的專案；可重複使用的資產是 skill。

注意指令存在於三個平行的目錄（Claude Code、Gemini CLI、Antigravity）。動到其中一個，CI 就會檢查全部三者的一致性，見 §3。

## 2. 本機設定

```bash
git clone https://github.com/addyosmani/agent-skills.git
cd agent-skills
```

沒有建置步驟，也沒有 `package.json`；驗證器是單純的 Node 腳本。你需要：

- **Node 24**（CI 固定的版本），用於 `scripts/` 驗證器
- **bash**（建議加上 `jq`），用於 hook 回歸測試
- **`gh` CLI**，用於提議 skill 之前檢查重複的 PR
- **Claude Code**，只有想在本機執行第 3 層行為評測時才需要

要以本機 checkout 實際試用套件：

```bash
claude --plugin-dir /path/to/agent-skills
```

## 3. 驗證迴圈

這個 repo 言行一致：驗證對 skill 不可妥協，對 repo 的貢獻也同樣不可妥協。CI 不靠 Claude Code CLI 執行的一切，你都可以在幾秒內於本機執行。以下就是那一組，依每項檢查涵蓋的內容分組（工作流程把它們分散在好幾個 job 中）：

```bash
# 第 1 層，結構：frontmatter、命名、必要章節、版型與行數預算
node scripts/validate-skills.js

# 從 skill 到 references/ 的連結可以解析，包括 #anchor 片段
node scripts/validate-reference-links.js

# 每個 plugin manifest 都帶有相同版本
node scripts/validate-versions.js

# 三個指令目錄之間的指令一致性與描述同步
node scripts/validate-commands.js

# spec/plan/todo 產物路徑在每個指令介面與文件中一致
node scripts/validate-artifact-paths.js

# 驗證器與評測執行器的單元測試
# （在 PowerShell 上，請列出檔案而不是使用 glob）
node --test scripts/*-test.js scripts/lib/*-test.js

# 第 2 層，觸發與路由：正面提示排在前 k 名，負面提示不衝突。
# CI 強制執行 rank-1 底線，所以請用與 CI 相同的方式執行。
node scripts/run-evals.js --min-rank1 95

# 第 3 層，行為（隨需，會耗用 token；--dry-run 會印出計畫）
node scripts/run-evals.js --behavioral <skill-name> --dry-run

# Hook 回歸測試，動到 hooks/ 底下的任何東西或
# skills/using-agent-skills/SKILL.md 時必須執行（session-start 腳本會嵌入該檔案）
bash hooks/session-start-test.sh
bash hooks/sdd-cache-test.sh
bash hooks/simplify-ignore-test.sh
```

CI 在 Ubuntu 上執行這一組，再於 macOS 與 Windows 上重新執行驗證器與單元測試，讓路徑處理與換行字元也受到檢驗。另有兩個 job 需要 Claude Code CLI，不在上方區塊中：`claude plugin validate .` 檢查 marketplace 與 plugin manifest，而 marketplace 安裝（`claude plugin marketplace add ./`，再 `claude plugin install agent-skills@addy-agent-skills --scope user`）證明 plugin 可以從 checkout 安裝。如果你動到 `plugin.json`、`.claude-plugin/` manifest 或安裝路徑讀取的任何東西，就執行這些。當工作流程增加步驟時，這個區塊也應增加相同的一行；如果兩者不一致，以[工作流程檔案](../../.github/workflows/test-plugin-install.yml)為事實來源。

即使你從不碰 harness，三個評測層級也值得了解，因為第 2 層亮紅燈通常代表*修正你 skill 的描述*，而不是修正評測：第 2 層是路由的詞彙近似（對描述做詞幹化的 TF-IDF），它針對的兩種失敗模式是：描述缺少使用者實際會說的詞彙，以及過於寬泛的描述排名勝過正確的 skill。完整的設計、schema 與信任等級規則請見 [evals/README.md](../../evals/README.md)。

每個 PR 之前執行相關的子集。通過第 1 層 + 第 2 層 + 指令一致性的 PR 才能審查；沒通過的，會在有人閱讀內容之前就因機械性問題被退回。

## 4. 貢獻路徑

### 路徑 1：修正或改善既有的 skill（最常見，最適合作為第一個 PR）

1. 讓變更聚焦且最小；保留 skill 的結構與語氣。
2. 如果你變更了 frontmatter 的 `description`，預期會影響第 2 層；執行 `node scripts/run-evals.js`，並檢查該 skill 的觸發提示仍有排名。
3. 執行第 1 層確認 frontmatter 仍然有效。

### 路徑 2：提議新的 skill（門檻較高，請做事前檢查）

目錄已涵蓋生命週期的大部分，所以舉證責任在於缺口。撰寫任何東西之前，執行 [CONTRIBUTING.md](../../CONTRIBUTING.md#before-proposing-a-new-skill) 中的事前檢查：搜尋目錄、檢查開啟中的 PR（`gh pr list --state open`；已經存在近似重複的群集）、確認點子符合 [skill-anatomy.md](skill-anatomy.md)，並在 PR 描述中明確說明缺口的理由。如果它與既有的 skill 重疊，聚焦地編輯那個 skill 勝過新增目錄。

新的 skill 以一組出貨，而不是單一檔案：`skills/<kebab-case-name>/SKILL.md`、相符的 `evals/cases/<name>.json`，以及只有在附上可執行的輔助程式時才有的 `scripts/` 目錄（參考材料放在 `references/`，絕不放在 skill 內）。確切的 frontmatter 規則、章節解剖與評測案例的最低數量，位於 [CONTRIBUTING.md](../../CONTRIBUTING.md#structure) 與 [skill-anatomy.md](skill-anatomy.md)；請從那裡取得，而不是從這份導覽，這樣兩者才不會飄移。

有一點值得內化而不是查閱：撰寫觸發提示時，改述使用者實際的說法；把描述複製到提示中是在鑽評測的漏洞，什麼也說明不了。

### 路徑 3：文件、參考資料、harness

- 文件與 skill **只使用英文**；不接受翻譯，因為它們會飄移（理由見 [CONTRIBUTING.md](../../CONTRIBUTING.md#translations)）。
- 對 `scripts/run-evals.js` 或評測 schema 的變更，應與 skill-creator 的 `evals.json` schema 保持相容（行為層級逐字採用；這項相容性是功能，不是巧合）。
- 任何觸及 `hooks/` 或 `skills/using-agent-skills/SKILL.md`（session-start 腳本會嵌入它）的變更，都需要三個 hook 回歸測試（§3）。任何觸及 `scripts/` 的變更都需要其單元測試。

## 5. PR 前檢查清單

- [ ] 第 1 層綠燈：`node scripts/validate-skills.js`；如果動到連結至 `references/` 的 skill，加上 `node scripts/validate-reference-links.js`
- [ ] 以 CI 執行的方式讓第 2 層綠燈：`node scripts/run-evals.js --min-rank1 95`
- [ ] 如果動到任何指令目錄，指令一致性與產物路徑綠燈：`node scripts/validate-commands.js` 與 `node scripts/validate-artifact-paths.js`
- [ ] 如果動到 `scripts/`，單元測試綠燈：`node --test scripts/*-test.js scripts/lib/*-test.js`
- [ ] 如果動到 `hooks/` 或 `using-agent-skills`，hook 測試綠燈：`bash hooks/session-start-test.sh`、`bash hooks/sdd-cache-test.sh`、`bash hooks/simplify-ignore-test.sh`
- [ ] 新 skill → 已有評測案例檔，且達到觸發／行為的最低數量
- [ ] 新 skill → PR 描述中說明缺口的理由；已檢查目錄與開啟中的 PR
- [ ] 沒有重複內容；改用交叉引用
- [ ] 變更小而聚焦（這個 repo 自己的 `code-review-and-quality` 變更大小指引，也適用於這裡的貢獻）

## 6. 建議閱讀順序

1. [README.md](../README.md)：目錄與生命週期圖（10 分鐘）
2. `skills/using-agent-skills/SKILL.md`：從 agent 的角度看路由如何運作
3. 從頭到尾讀一個成熟的 skill（例如 `test-driven-development`）：以範例內化其解剖
4. [skill-anatomy.md](skill-anatomy.md)：格式規格，此時你已有背景脈絡
5. [evals/README.md](../../evals/README.md)：三個層級與案例格式
6. [CONTRIBUTING.md](../../CONTRIBUTING.md) + [AGENTS.md](../../AGENTS.md)：規則與僅限本 repo 的 agent 設定
