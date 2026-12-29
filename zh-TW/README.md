# 繁體中文翻譯

這個資料夾是本 repo 的**繁體中文對照翻譯**，目錄結構與原文一一對應：`zh-TW/skills/<name>/SKILL.md` 對應 `/skills/<name>/SKILL.md`，其餘依此類推。

> **注意：這裡的檔案是「閱讀用」的。** 真正被 agent 載入執行的，仍然是原本 `skills/` 底下的英文檔。翻譯版的 `SKILL.md` 保留了相同的 frontmatter `name`，如果把 `zh-TW/skills/` 也安裝進 agent，會出現同名的重複 skill。想實際使用中文版，請只安裝其中一份。

## 翻譯進度

| 原文 | 狀態 |
| --- | --- |
| [`skills/test-driven-development/SKILL.md`](../skills/test-driven-development/SKILL.md) | [已翻譯](skills/test-driven-development/SKILL.md) |
| 其他檔案 | 尚未翻譯 |

## 翻譯原則

- skill 名稱、指令（如 `/test`）、檔名、路徑、可執行的程式碼、frontmatter 的 key 一律保留英文。
- frontmatter 中的 `description` 與程式碼註解有翻譯（它們是文字內容）。
- 關鍵術語第一次出現時會附上英文，方便對照原文。
- 靠空格對齊的 ASCII 圖保留英文，並在圖下附中文說明，因為中文字寬會讓圖形錯位。
- `skills/<name>/references/shared/` 是由根目錄 `references/` 產生的副本，不重複翻譯。

## 與原文同步

[`.upstream-commit`](.upstream-commit) 記錄譯文所依據的原文 commit。要找出之後有變動的原文，在 repo 根目錄執行：

```bash
git diff --stat "$(cat zh-TW/.upstream-commit)" HEAD -- . ':!zh-TW'
```

更新完對應的譯文後，再把 `.upstream-commit` 改成新的 commit。
