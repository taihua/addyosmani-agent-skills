# 在 Command Code 使用 agent-skills（Using agent-skills with Command Code）

[Command Code](https://commandcode.ai) 有原生的 skill 系統。內建的 `cmd skills` 指令會 clone 一個 GitHub repo、遞迴找出每個 `SKILL.md`，並安裝你選擇的 skill。

Command Code 的執行檔是 `cmd`（別名有 Windows 上的 `cmdc`，以及 `command-code`）。以下範例使用 `cmd`。

## 安裝

**專案範圍**（安裝到目前 git 根目錄的 `.commandcode/skills/`，這是預設）：

```bash
cmd skills add addyosmani/agent-skills
```

在互動式終端機中，它會顯示多選清單，讓你從 26 個 skill 中選擇要安裝哪些。以管線或非互動方式呼叫時，會安裝所有找到的 skill。

**安裝特定的 skill：**

```bash
cmd skills add addyosmani/agent-skills -s spec-driven-development
```

**使用者範圍**（安裝到 `~/.commandcode/skills/`，每個專案都可使用）：

```bash
cmd skills add addyosmani/agent-skills --global
```

**其他支援的形式：**

```bash
cmd skills add addyosmani/agent-skills@main            # 特定分支
cmd skills add addyosmani/agent-skills/skills/interview-me   # repo 中的特定路徑
cmd skills add addyosmani/agent-skills --force         # 已安裝時覆寫／更新
```

## 管理

```bash
cmd skills list                       # 列出已安裝的 skill（專案 + 使用者 + 內建）
cmd skills remove spec-driven-development           # 移除專案範圍的 skill
cmd skills remove spec-driven-development --global  # 移除使用者範圍的 skill
```

在 `add` 加上 `--force` 會重新擷取並覆寫既有的 skill，這就是更新到最新版本的方式。

## 使用方式

已安裝的 skill 會自動被發現，並以 `[skill]` 標記出現在 TUI 斜線選單中：

```
/spec-driven-development   [skill] Write a spec before writing code…
```

輸入 `/` 來瀏覽，或開始輸入 skill 名稱來篩選。使用 `/skills` 啟用／停用 skill。

## Skill 存放在哪裡

Command Code 從以下位置發現 skill（專案項目相對於最近的 git 根目錄解析）：

| 範圍 | 路徑 |
|-------|------|
| 專案 | `.commandcode/skills/<name>/SKILL.md` |
| 專案（agents 相容） | `.agents/skills/<name>/SKILL.md` |
| 使用者 | `~/.commandcode/skills/<name>/SKILL.md` |
| 使用者（agents 相容） | `~/.agents/skills/<name>/SKILL.md` |

`cmd skills add` 會寫入 `.commandcode/skills/`（專案）或 `~/.commandcode/skills/`（`--global`）。
