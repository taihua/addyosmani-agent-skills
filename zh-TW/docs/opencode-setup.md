# OpenCode 設定（OpenCode Setup）

這份指南說明如何在 OpenCode 使用 Agent Skills。可重複使用的資產是 `skills/` 目錄中的 markdown skill；這個 repository 根目錄的 `AGENTS.md` 檔案僅限本 repo 使用，不應複製到其他專案。

## 概觀

OpenCode 從好幾個位置發現 skill。Agent Skills 提供兩種選用的使用方式：

- **Agent 驅動的工作流程：** 透過內建的 `skill` 工具，以及你為自己的 repository 撰寫的專案本機 `AGENTS.md` 自動選擇 skill。
- **指令驅動的工作流程：** 以 `.opencode/commands/` 手動呼叫生命週期指令（選用）。

## 安裝

你的工作區中不需要這個 repository：在 OpenCode 中開啟**你自己的專案**，只複製你想要的東西進去。放進你專案的有兩樣：skill 目錄（放在 `.opencode/skills/` 等發現路徑底下），以及你為專案撰寫的 `AGENTS.md`。不要複製這個 repository 根目錄的 `AGENTS.md`，它是用來設定 agent-skills 本身的貢獻者。

有兩種方式可以把 skill 放進你的專案：

1. 以 `skills` CLI 安裝（最快）。
2. Clone 這個 repository，手動複製 skill 目錄。

完成任一步驟後，建立你自己的專案本機 `AGENTS.md`，並視需要複製 `.opencode/commands/*.md` 檔案。

### 選項 1：以 `npx skills` 安裝

最快的方式是開放的 [`skills` CLI](https://github.com/vercel-labs/skills)：

```bash
npx skills add addyosmani/agent-skills            # 安裝選定的 skill
npx skills add addyosmani/agent-skills --list     # 安裝前先瀏覽
```

安裝單一 skill：

```bash
npx skills add addyosmani/agent-skills --skill spec-driven-development
```

`npx skills` 預設安裝到工具專屬的目錄（通常是 `.claude/skills/` 或共用位置）。OpenCode 會發現放在那裡的 skill，因為它讀取 `.claude/skills/<name>/SKILL.md` 與通用的 `.agents/skills/<name>/SKILL.md` 路徑。

如果 skill 落在 OpenCode 不掃描的地方，就把它們複製或以符號連結放到下方列出的發現路徑之一，例如：

```bash
mkdir -p .opencode/skills
cp -r .claude/skills/<skill-name> .opencode/skills/
```

### 選項 2：Clone 這個 repository

1. Clone repository：

```bash
git clone https://github.com/addyosmani/agent-skills.git
```

2. 把想要的 skill 複製到 OpenCode 的 skill 發現路徑之一。

#### 專案本機安裝

```bash
mkdir -p .opencode/skills
cp -r /path/to/agent-skills/skills/<skill-name> .opencode/skills/
```

例如，要安裝 `spec-driven-development` 與 `incremental-implementation`：

```bash
mkdir -p .opencode/skills
cp -r /path/to/agent-skills/skills/spec-driven-development .opencode/skills/
cp -r /path/to/agent-skills/skills/incremental-implementation .opencode/skills/
```

#### 全域安裝

```bash
mkdir -p ~/.config/opencode/skills
cp -r /path/to/agent-skills/skills/<skill-name> ~/.config/opencode/skills/
```

#### 跨工具相容的路徑

OpenCode 也會發現放在 Claude 相容或通用 agent 路徑中的 skill：

- `.claude/skills/<name>/SKILL.md`
- `~/.claude/skills/<name>/SKILL.md`
- `.agents/skills/<name>/SKILL.md`
- `~/.agents/skills/<name>/SKILL.md`

如果你已在 Claude Code 與 OpenCode 之間共用 skill，這些位置任何一個都可以。

### 該複製什麼

複製 `skills/` 底下的目錄（例如 `skills/spec-driven-development/`）。每個目錄都必須包含 `SKILL.md` 檔案。不要複製 repository 根目錄的 `AGENTS.md` 或 `CLAUDE.md`；那些檔案是用來設定這個 repository 本身的開發。

## 專案的 `AGENTS.md`

在**你自己的專案**根目錄建立 `AGENTS.md`。它是告訴 OpenCode 何時以及如何呼叫已安裝 skill 的系統提示。與 `addyosmani/agent-skills` 中僅限該 repo 的 `AGENTS.md` 不同，這個檔案屬於你的專案，應該依你的技術堆疊調整。

以下範本可以貼到你專案的 `AGENTS.md`：

```markdown
# Agent Skills（OpenCode）

這個專案使用安裝在 `.opencode/skills/`（或相容路徑）底下的 skill。

## 核心規則

- 如果任務符合某個 skill，在行動之前先以 `skill` 工具呼叫它。
- Skill 位於 `.opencode/skills/<skill-name>/SKILL.md`。
- 嚴格遵循 skill 工作流程；不要只套用一部分。
- 當 skill 要求 spec、計畫或測試等必要步驟時，絕不跳過。

## 意圖 → Skill 對應

自動把使用者的意圖對應到相符的 skill：

- 功能／新功能性 → `spec-driven-development`，再來是 `incremental-implementation` 與 `test-driven-development`
- 規劃／拆解 → `planning-and-task-breakdown`
- Bug／失敗／非預期行為 → `debugging-and-error-recovery`
- 程式碼審查 → `code-review-and-quality`
- 重構／簡化 → `code-simplification`
- API 或介面設計 → `api-and-interface-design`
- UI 工作 → `frontend-ui-engineering`

## 執行模型

對每個請求：

1. 判斷是否有任何 skill 適用（即使只有很小的可能）。
2. 以 `skill({ name: "<skill-name>" })` 載入 skill。
3. 完全遵循 skill 工作流程。
4. 完成必要步驟之後才進行實作。
```

把它存成專案根目錄的 `AGENTS.md`。OpenCode 會自動載入它。

> **注意：** `addyosmani/agent-skills` repository 內根目錄的 `AGENTS.md` 是給在該 repository 工作的貢獻者使用，不應複製到其他專案。請見 [CONTRIBUTING.md](../../CONTRIBUTING.md#repo-scoped-files)。

## 運作原理

### 1. Skill 發現

OpenCode 走訪以下路徑（先專案本機，再全域）：

- `.opencode/skills/<name>/SKILL.md`
- `~/.config/opencode/skills/<name>/SKILL.md`
- `.claude/skills/<name>/SKILL.md`
- `~/.claude/skills/<name>/SKILL.md`
- `.agents/skills/<name>/SKILL.md`
- `~/.agents/skills/<name>/SKILL.md`

每個 skill 都必須包含 `SKILL.md` 檔案，且其 frontmatter 有有效的 `name` 與 `description`。

### 2. 自動呼叫 skill

當你專案的 `AGENTS.md` 指示 agent 使用 skill 時，agent 會評估每個請求並對應到適當的 skill。

範例：

- 「建造一個功能」→ `incremental-implementation` + `test-driven-development`
- 「設計一個系統」→ `spec-driven-development`
- 「修復一個 bug」→ `debugging-and-error-recovery`
- 「審查這段程式碼」→ `code-review-and-quality`

### 3. 生命週期對應（隱含的指令）

OpenCode 不需要斜線指令，但如果你偏好使用，請見下一節。在 agent 驅動模式中，生命週期以隱含方式對應：

- 定義 → `spec-driven-development`
- 規劃 → `planning-and-task-breakdown`
- 建立 → `incremental-implementation` + `test-driven-development`
- 驗證 → `debugging-and-error-recovery`
- 審查 → `code-review-and-quality`
- 出貨 → `shipping-and-launch`

### 複製選用的斜線指令

如果你偏好明確的指令，就把這個 repository 中的範例指令檔複製到你的專案，並調整成呼叫你安裝的 skill：

```bash
mkdir -p .opencode/commands
cp /path/to/agent-skills/.opencode/commands/*.md .opencode/commands/
```

> **注意：** 這個 repository 的 `main` 目前沒有包含 `.opencode/commands/*.md`。你可以建立自己的指令檔，或關注提議加入它們的 PR #200。一旦存在，就適用上述模式。

典型的指令檔看起來像這樣：

```markdown
---
description: 把工作拆成小而可驗證的任務
---

呼叫 planning-and-task-breakdown skill。閱讀 spec 並建立帶有驗收條件的任務。
```

把它存成 `.opencode/commands/plan.md`，即可在 OpenCode 中啟用 `/plan`。

## 使用範例

### 範例 1：功能開發

使用者：
```
為這個 app 加上認證
```

Agent 行為：
- 偵測到功能工作
- 呼叫 `spec-driven-development`
- 在寫程式碼之前產生 spec
- 進入規劃與實作 skill

### 範例 2：修復 bug

使用者：
```
這個 endpoint 一直回傳 500 錯誤
```

Agent 行為：
- 呼叫 `debugging-and-error-recovery`
- 重現 → 定位 → 修復 → 加上防護

### 範例 3：程式碼審查

使用者：
```
審查這個 PR
```

Agent 行為：
- 呼叫 `code-review-and-quality`
- 套用結構化審查（正確性、設計、可讀性等）

## 對 agent 的期望

為了讓 OpenCode 正確運作，agent 應該：

- 在行動之前一律檢查是否有 skill 適用
- 適用時使用 `skill` 工具載入 skill
- 絕不跳過必要的工作流程（spec、計畫、測試等）
- 不直接跳到實作

這些規則由你專案的 `AGENTS.md` 強制執行，而不是由 skill 的副本本身。

## 限制

- Skill 呼叫取決於模型是否遵從。
- OpenCode 不會自動安裝 skill；請複製或安裝你需要的目錄。

## 總結

1. 安裝你需要的 skill：使用 `npx skills add addyosmani/agent-skills`，或從這個 repository 的 clone 複製到 `.opencode/skills/`（專案）、`~/.config/opencode/skills/`（全域），或跨工具相容的路徑，例如 `.claude/skills/` / `.agents/skills/`。
2. 以上述規則與意圖對應，建立你自己的專案本機 `AGENTS.md`。
3. OpenCode 發現 skill，而你的 `AGENTS.md` 引導 agent 呼叫它們。
4. 視需要加入 `.opencode/commands/*.md` 作為明確的斜線指令。

這讓可重複使用的資產（skill）與 repository 專屬的設定（`addyosmani/agent-skills` 根目錄的 `AGENTS.md`）保持分離。
