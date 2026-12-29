# 關於這份繁體中文翻譯

這個資料夾是本 repo 的**繁體中文對照翻譯**，目錄結構與原文一一對應：`zh-TW/skills/<name>/SKILL.md` 對應 `/skills/<name>/SKILL.md`，其餘依此類推。唯一的例外是斜線指令：原文在 `.claude/commands/`，譯文放在 [`claude-commands/`](claude-commands/)，避免工具把譯文當成真正的指令載入。

> **注意：這裡的檔案是「閱讀用」的。** 真正被 agent 載入執行的，仍然是原本 `skills/` 底下的英文檔。翻譯版的 `SKILL.md` 保留了相同的 frontmatter `name`，如果把 `zh-TW/skills/` 也安裝進 agent，會出現同名的重複 skill。想實際使用中文版，請只安裝其中一份。

## 翻譯範圍

| 原文 | 狀態 |
| --- | --- |
| `README.md` | 已翻譯：[README.md](README.md) |
| `skills/`（26 個 skill 與其參考文件） | 已翻譯：[skills/](skills/) |
| `references/` | 已翻譯：[references/](references/) |
| `agents/` | 已翻譯：[agents/](agents/) |
| `.claude/commands/` | 已翻譯：[claude-commands/](claude-commands/) |
| `docs/` | 已翻譯：[docs/](docs/) |
| `evals/`、`hooks/`、`scripts/` | 不翻譯（測試資料、程式與維護者文件） |
| `CONTRIBUTING.md`、`AGENTS.md`、`CLAUDE.md` 等維護文件 | 不翻譯 |
| `.gemini/commands/`、`commands/` | 不翻譯（內容與 `.claude/commands/` 對應） |

## 翻譯原則

- skill 名稱、指令（如 `/test`）、檔名、路徑、可執行的程式碼、frontmatter 的 key 一律保留英文。
- frontmatter 中的 `description`、提示與輸出範本、程式碼註解有翻譯（它們是文字內容）。
- 供直接複製使用的長篇參考實作（例如 floor-guard 腳本）保留英文，另附中文重點說明。
- 關鍵術語第一次出現時會附上英文，方便對照原文。
- 靠空格對齊的 ASCII 圖，有些保留英文並附中文說明，有些改畫成不受中文字寬影響的形式。
- `skills/<name>/references/shared/` 是由根目錄 `references/` 產生的副本，不重複翻譯；skill 譯文裡提到這些路徑時，對應的中文版在 [`references/`](references/)。
- 標題翻成中文後，原本的英文錨點會失效，所以被連結到的標題前面有 `<a id="..."></a>`，讓 `#英文錨點` 仍可跳轉。
- 指向未翻譯檔案的連結，會連到原文。

## 與原文同步

[`.upstream-commit`](.upstream-commit) 記錄譯文所依據的原文 commit。要找出之後有變動的原文，在 repo 根目錄執行：

```bash
git diff --stat "$(cat zh-TW/.upstream-commit)" HEAD -- . ':!zh-TW'
```

更新完對應的譯文後，再把 `.upstream-commit` 改成新的 commit。

上游專案[不接受翻譯](../CONTRIBUTING.md#translations)，這份翻譯只維護在這個 fork。
