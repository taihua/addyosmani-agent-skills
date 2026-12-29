# 在 GitHub Copilot CLI 使用 agent-skills（Using agent-skills with GitHub Copilot CLI）

獨立的 `copilot` 命令列工具會把這個 repository 當成 plugin 安裝，並發現 `skills/` 中的每個 skill。若是在 VS Code 中使用 Copilot，請改看 [copilot-setup.md](copilot-setup.md)，兩者的設定與呼叫模式不同。

## 安裝

**從這個 repository 的 marketplace**：先註冊，再從中安裝。`addy-agent-skills` 是這個 repository 宣告的 marketplace 名稱，不是 GitHub 通用的 registry，而且只有在 `marketplace add` 之後才能解析這個名稱：

```bash
copilot plugin marketplace add addyosmani/agent-skills
copilot plugin install agent-skills@addy-agent-skills
```

**直接從 repository**，不註冊 marketplace：

```bash
copilot plugin install addyosmani/agent-skills
```

**從本機 clone**，進行 session 範圍的開發安裝：

```bash
git clone https://github.com/addyosmani/agent-skills.git
copilot --plugin-dir /path/to/agent-skills
```

`--plugin-dir` 只為該 session 載入 plugin，不會持久安裝任何東西；編輯 skill 時使用它。

## 驗證

```bash
copilot plugin list   # agent-skills@addy-agent-skills
copilot skill list    # plugin 的 skill，與內建 skill 並列
```

在互動式 session 中，`/skills list` 會顯示相同的目錄。

## 你會得到什麼，不會得到什麼

根目錄的 `plugin.json` 是 Copilot CLI 讀取的 manifest。它的優先順序高於屬於 Claude Code 的 `.claude-plugin/plugin.json`。它的 `$schema` 行宣告這是 [Agent Plugins 1.0.0](https://agent-plugins.org) manifest，會讓 CLI 切換到 Agent Plugins 模式。這份 manifest 沒有設定元件路徑，所以會退回預設值：

- **Skill：可用。** 沒有明確路徑時，CLI 使用慣例的 `skills/` 目錄，並在那裡發現 skill。
- **生命週期指令：不可用。** 在 Agent Plugins 模式中，CLI 只從 `com.github.copilot/commands/` 讀取指令，而這個 repo 沒有該目錄，所以沒有東西會註冊 `/spec`、`/plan`、`/build`、`/test`、`/review` 或 `/ship`。那些檔案位於 `.claude/commands/`，是 Claude Code 指令。

manifest 的優先順序與各元件的預設路徑，請見 [CLI plugin 參考](https://docs.github.com/en/copilot/reference/copilot-cli-reference/cli-plugin-reference)與[建立 plugin](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/plugins-creating)。

## 使用方式

指名你想要的 skill，或描述任務讓 agent 導向它：

> 使用 spec-driven-development skill 為[該功能]撰寫 spec。

> 使用 test-driven-development skill：先為這個 bug 寫一個失敗的測試，再修復它。

> 使用 code-review-and-quality skill 審查我已暫存的變更。

## 疑難排解

| 症狀 | 要檢查什麼 |
|---------|---------------|
| `plugin install` 無法解析 `agent-skills@addy-agent-skills` | 先執行 `copilot plugin marketplace add addyosmani/agent-skills`，只有註冊 marketplace 之後才能解析那個名稱。或直接安裝 repository。 |
| 已安裝 plugin 但沒有 skill | 用 `copilot plugin list` 確認 plugin，再用 `copilot skill list`（或 session 中的 `/skills list`）查看發現了什麼。如果清單是空的，對照 [1.0.0 schema](https://agent-plugins.org/schemas/1.0.0/plugin.schema.json) 檢查根目錄的 `plugin.json`：在 Agent Plugins 模式中，任何 schema 錯誤（例如 `author` 是字串而不是物件）都是致命的，CLI 不會載入任何 skill。 |
| 找不到 `/spec`、`/build` 等 | 這是預期行為，不是安裝損壞：根目錄的 manifest 沒有註冊任何指令。請改以名稱要求 skill。 |
| 已在本機變更 skill，但 CLI 顯示舊副本 | 開啟全新的 session，或以指向你 clone 的 `--plugin-dir` 執行。 |
