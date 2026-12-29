# 在 Cursor 使用 agent-skills（Using agent-skills with Cursor）

如何使用目前受支援的專案情境，把 [agent-skills](../README.md) 接到 **Cursor**，而不是使用舊式的單一大檔案或 Kaizen 專屬的版型。

這份指南中的每個 `.cursor/` 路徑都位於**你的**專案（使用者範圍則在 `~/.cursor/` 底下）。這個 repository 沒有附帶 `.cursor/` 目錄：由你建立它並把 skill 同步進去，這就是[步驟 1](#1-install-skills-into-cursorskills) 所做的事。

---

## Cursor 目前支援什麼

Cursor 結合**規則**（簡短的政策）與 **skill**（完整的工作流程）：

| 層 | 路徑 | 角色 |
|-------|------|------|
| **專案規則** | `.cursor/rules/*.mdc` | 常駐或限定檔案範圍的指示（`alwaysApply`、`globs`） |
| **專案 skill** | `.cursor/skills/<skill-name>/SKILL.md` | 由 agent 發現的工作流程；當任務符合 skill 的 `description` 時閱讀 |
| **使用者規則** | Cursor Settings → Rules | 帳號層級的政策 |
| **使用者 skill**（選用） | `~/.cursor/skills/` | 在每個工作區都可使用的全域 skill |

文件：[Rules](https://cursor.com/docs/rules) · [Skills](https://cursor.com/docs/skills)。

### 規則與 skill

- **規則**：精簡、穩定（「使用 conventional commits」、「為公開的 Python API 加上型別標註」）。偏好每個檔案一個關注點；避免貼上大型指南。
- **Skill**：來自這個 repo 的逐步流程（`test-driven-development`、`code-review-and-quality` 等）。**不要**把整個 `SKILL.md` 內文複製到規則中；那會與 `.cursor/skills/` 重複並浪費情境。

### 舊式做法（新設定請避免）

| 舊式 | 優先使用 |
|--------|--------|
| 根目錄 `.cursorrules` | `.cursor/rules/*.mdc` |
| 複製 `SKILL.md` → `.cursor/rules/` | `.cursor/skills/<name>/SKILL.md` |
| 「把 10 個 skill 載入為常駐規則」 | 1–2 條薄的 `alwaysApply` 規則 + 隨需使用的 skill |

---

## 建議的專案版型

```text
your-project/
├── .cursor/
│   ├── rules/                    # 簡短的 .mdc 政策（你自己的）
│   │   └── agent-skills.mdc      # 選用：「使用專案 skill」的指引
│   └── skills/                   # Cursor Agent 載入的內容
│       ├── using-agent-skills/
│       ├── test-driven-development/
│       ├── code-review-and-quality/
│       └── …                     # 從 agent-skills 同步 + 你自己的 skill
└── agent-skills/                 # 選用：git submodule 或 vendor clone
    └── skills/                   # 僅為上游來源
```

**Agent 的事實來源：** `.cursor/skills/`。  
把 `agent-skills/skills/`（或 clone 下來的 [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills)）視為**上游**：同步到 `.cursor/skills/`，不要只編輯上游就期待 Cursor 看得到。

---

## 設定（任何 repository）

<a id="1-install-skills-into-cursorskills"></a>

### 1. 把 skill 安裝到 `.cursor/skills/`

**從 agent-skills 的本機 clone**（在專案根目錄或其他地方）：

```bash
mkdir -p .cursor/skills
rsync -a /path/to/agent-skills/skills/ .cursor/skills/
```

**第一次複製，且不覆寫你的自訂 skill：**

```bash
rsync -a --ignore-existing /path/to/agent-skills/skills/ .cursor/skills/
```

**上游更新之後：**

```bash
rsync -a /path/to/agent-skills/skills/ .cursor/skills/
```

每個 skill 資料夾都必須包含帶有 YAML frontmatter 的 `SKILL.md`，至少要有：

```yaml
---
name: test-driven-development
description: Drives development with tests. Use when implementing logic, fixing bugs, or changing behavior.
---
```

Cursor 使用 `description`（與相關 metadata）決定何時套用 skill。

### 2. 加入最精簡的專案規則（選用但有用）

建立 `.cursor/rules/agent-skills.mdc`：

```markdown
---
description: 使用 .cursor/skills 中的 agent-skills 工作流程
alwaysApply: true
---

在進行非瑣碎的技術工作之前：

1. 透過 `.cursor/skills/using-agent-skills/SKILL.md` 路由。
2. 閱讀並遵循 `.cursor/skills/<name>/SKILL.md` 底下相符的 skill。
3. 當 skill 連結到該資料夾中的 `reference.md` 時，開啟它。
4. 優先使用專案 skill 而不是猜測；使用者不需要每次都說「讀 skill」。
```

為 repo 專屬的標準（風格、語言、技術堆疊）加入**獨立的** `.mdc` 檔案，讓每個檔案保持聚焦。

**規則檔案格式：**

```markdown
---
description: 顯示在 Cursor 規則 UI 中
alwaysApply: false
globs: "**/*.{ts,tsx}"
---

# 你的規則內容
```

| 欄位 | 用途 |
|-------|-----|
| `alwaysApply: true` | 這個專案中的每個聊天 |
| `globs` | 當符合的檔案在情境中時 |
| `alwaysApply: false` + 沒有 globs | 由 agent 要求／手動的規則（Cursor UI） |

### 3. 使用者層級的 skill（選用）

把想在各處使用的 skill 複製或安裝到 `~/.cursor/skills/` 底下。用於不屬於 agent-skills 的技術堆疊通用指南（例如語言模式）。

`.cursor/skills/` 中的專案 skill，對**這個** repo 的工作流程具有優先權。

### 4. 驗證

1. **Settings → Rules**：列出專案的 `.mdc` 檔案。
2. **Agent chat**：`.cursor/skills/` 中的 skill 出現在 skill 清單中（如果你的 Cursor 版本有提供）。
3. 執行一個對應到某個 skill 的任務（例如「以測試優先加入一個功能」）而不指名檔案；路由正常時，agent 應該會開啟 `test-driven-development`。

---

## Agent 應如何使用 skill

1. **發現**：`using-agent-skills` 把任務階段對應到 skill 名稱。
2. **閱讀**：完整流程在 `.cursor/skills/<name>/SKILL.md`。
3. **深入**：當 skill 如此指示時，閱讀 `reference.md`、`references/*.md` 或連結的檢查清單。
4. **組合**：例如 API 切片使用 `incremental-implementation` + `api-and-interface-design`。

如果 agent 偏離，使用者明確的說法（「遵循 TDD」、「使用 code-review-and-quality」）仍然有幫助。

### 階段 → skill（快速對應）

| 你正在… | Skill |
|----------|--------|
| 釐清需求 | `interview-me`、`idea-refine`、`spec-driven-development` |
| 規劃任務 | `planning-and-task-breakdown` |
| 實作 | `incremental-implementation`、`frontend-ui-engineering`、`api-and-interface-design` |
| 測試 | `test-driven-development`、`browser-testing-with-devtools` |
| 除錯 | `debugging-and-error-recovery` |
| 審查 | `code-review-and-quality`、`code-simplification` |
| 安全／效能 | `security-and-hardening`、`performance-optimization` |
| Git／CI／出貨 | `git-workflow-and-versioning`、`ci-cd-and-automation`、`shipping-and-launch` |

完整的樹狀圖：repo 中的 `skills/using-agent-skills/SKILL.md`。

---

## 不該做什麼

| 避免 | 改成這樣做 |
|-------|------------|
| 把所有 skill 貼到一條規則中 | 同步到 `.cursor/skills/` |
| 維護兩份逐漸分歧的副本 | 從上游 `rsync`；提交 `.cursor/skills/` |
| 許多 `alwaysApply: true` 規則 | 一條路由規則 + 聚焦的 globs 規則 |
| 只依賴 `.cursorrules` | 遷移到 `.mdc` + skill |
| 期待 `agent-skills/agents/*.md` 自動載入 | 貼到聊天中，或提煉成簡短的規則 |

---

## 情境提示

- 讓**常駐**規則保持小巧（路由 + 1–2 項不可妥協的事）。
- 讓 **skill** 承載長檢查清單與自我合理化表格。
- 只在需要時加入階段專屬的 **globs** 規則（例如 `**/*.py`、`**/components/**`）。
- 如果跳過了驗證步驟，以 skill 名稱提醒。

---

## `agents/` 目錄

Cursor **不會**自動載入 `agent-skills/agents/` 底下的檔案（例如程式碼審查者 persona）。選項：

- 引用對應的 skill（`code-review-and-quality`）。
- 為單次審查把 agent 的 markdown 貼到聊天中。
- 把**簡短的**檢查清單抽出成 `.mdc` 規則。

---

## 疑難排解

| 症狀 | 檢查 |
|---------|--------|
| 從未使用 skill | `.cursor/skills/<name>/` 底下有 `SKILL.md` 嗎？frontmatter 的 `description` 有效嗎？ |
| 規則被忽略 | 副檔名是 `.mdc` 嗎？`alwaysApply` / `globs` 正確嗎？ |
| 工作流程過時 | 從 `agent-skills/skills/` 重新 `rsync` |
| 指示重複 | 從規則中移除 skill 內容；保留單一來源 |
| 選錯 skill | 縮窄自訂 skill 的 `description`；在聊天中提醒 |
| 以 `/` 附加 skill 後立即出現 "An unexpected error occurred on our servers"，而且該聊天之後的每則訊息也都失敗 | 已知的 Cursor 端問題，在 [#494](https://github.com/addyosmani/agent-skills/issues/494) 中追蹤：Cursor 把附加的 `SKILL.md` 拉進請求，失敗發生在它那一端，而不是 skill 中。開啟新的聊天，並以純文字的名稱引用 skill（「Use the test-driven-development skill to …」），而不是附加它。 |

---

## 檢查清單（新專案）

- [ ] `mkdir -p .cursor/skills` 並從 `agent-skills/skills/` 同步
- [ ] 選用：帶有路由提示的 `.cursor/rules/agent-skills.mdc`
- [ ] 以獨立的小型 `.mdc` 檔案加入 repo 專屬規則
- [ ] 提交 `.cursor/skills/` 與 `.cursor/rules/`（團隊共用行為）
- [ ] 除非舊式工具需要，否則略過巨大的 `.cursorrules`

---

## 另見

- [getting-started.md](getting-started.md)
- [../README.md](../README.md)：Cursor 的簡短說明
- 上游：[github.com/addyosmani/agent-skills](https://github.com/addyosmani/agent-skills)
