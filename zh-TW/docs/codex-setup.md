# 在 Codex 使用 agent-skills（Using agent-skills with Codex）

這個 repository 也是一個 [Codex plugin](https://developers.openai.com/codex/plugins/build)。Codex 取用與 Claude Code 相同的根目錄 `skills/`，所以沒有複製或重複任何檔案。

## 安裝

```bash
codex plugin marketplace add addyosmani/agent-skills
codex plugin add agent-skills@agent-skills
```

> 需要 Codex CLI v0.122 或更新版本。在較舊的版本中，指令是 `codex marketplace add`。請見 [Codex CLI 文件](https://developers.openai.com/codex/cli)。

第一個指令把這個 repository 註冊為 `agent-skills` marketplace。第二個指令從該 marketplace 安裝並啟用 `agent-skills` plugin。安裝後開新的 Codex session，才會發現這些 skill。

本機 clone 也可以：

```bash
codex plugin marketplace add /path/to/your/clone
codex plugin add agent-skills@agent-skills
```

## 使用方式

安裝之後，在 Codex 聊天中以 `@` 呼叫 skill（例如 `@spec-driven-development`），或直接描述任務，讓 Codex 選擇正確的 skill。`skills/` 底下全部 26 個 skill 都可使用。

[Codex 使用漸進式揭露](https://developers.openai.com/codex/skills)：它從每個 skill 的 `name` 與 `description` 開始，視需要選擇 skill，選中後才載入完整的 `SKILL.md`。不要再把 `using-agent-skills/SKILL.md` 貼到 `AGENTS.md`、系統提示或其他常駐情境：那會把這個套件的元路由器疊在 Codex 的原生路由器上，增加不必要的路由工作。這個 meta-skill 可以隨套件保持安裝；這項警告只針對預先載入它的完整指示。

## 運作原理

- `.codex-plugin/plugin.json`：repo 根目錄的 Codex plugin manifest。把 `skills` 指向 `./skills/`，並提供 Codex 需要的 metadata。
- `.agents/plugins/marketplace.json`：marketplace 項目，宣告 repo 根目錄（`./`）為 plugin 來源。
- `skills/<name>/SKILL.md`：保持不變。Codex 與 Claude Code 使用相同的 `name` + `description` frontmatter 格式，所以一個檔案能服務兩個平台。

`.claude/commands/` 中的斜線指令與 `agents/` 中的 persona 仍是 Claude Code 專屬。`hooks/` 底下的 `SessionStart` 腳本，是給沒有原生 skill 路由之宿主工具的獨立輔助程式，兩個 plugin 都沒有接上它。在 Codex 上，請直接呼叫底層的 skill，而不是斜線指令（例如用 `@spec-driven-development` 而不是 `/spec`）。
