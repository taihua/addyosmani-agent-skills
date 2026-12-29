---
name: git-workflow-and-versioning
description: 建立 git 工作流程的結構化實務。在進行任何程式碼變更時使用。在提交、建立分支、解決衝突、把雜亂工作樹中未提交的工作拆成乾淨的原子化 commit、開啟或審查 pull request（PR）、推送到遠端，或需要跨多個平行工作流組織工作時使用。在發布版本、選擇語意化版本的升級幅度、建立 tag 或撰寫 changelog 時使用。當被要求為變更撰寫 commit 訊息或 changelog 項目，或把變更拆成多個 commit 時使用，即使 diff 是直接貼在對話中，而且訊息看起來很容易寫。
---

# Git 工作流程與版本管理（Git Workflow and Versioning）

## 概觀

Git 是你的安全網。把 commit 當成存檔點、把分支當成沙盒、把歷史當成文件。在 AI agent 高速產生程式碼的情況下，有紀律的版本控制是讓變更可管理、可審查且可逆的機制。

## 何時使用

一律使用。每個程式碼變更都要流經 git。

## 核心原則

### 主幹開發（Trunk-Based Development，建議）

讓 `main` 隨時可部署。在短期的功能分支上工作，並於 1-3 天內合併回去。長期的開發分支是隱藏成本：它們會分歧、產生合併衝突，並延遲整合。DORA 研究一再顯示，主幹開發與高績效工程團隊相關。

```
main ──●──●──●──●──●──●──●──●──●──  （隨時可部署）
        ╲      ╱  ╲    ╱
         ●──●─╱    ●──╱    ← 短期功能分支（1-3 天）
```

這是建議的預設做法。使用 gitflow 或長期分支的團隊，可以把這些原則（原子化 commit、小變更、具描述性的訊息）套用到自己的分支模型；commit 紀律比特定的分支策略更重要。

- **開發分支是成本。** 分支每存在一天，就累積一天的合併風險。
- **發布分支可以接受。** 當你需要在 main 持續前進的同時穩定某個版本時。
- **Feature flag 勝過長期分支。** 優先把未完成的工作部署在 flag 後面，而不是讓它在分支上放好幾週。

### 1. 及早提交，經常提交

每個成功的增量都有自己的 commit。不要累積大量未提交的變更。

```
工作模式：
  實作切片 → 測試 → 驗證 → 提交 → 下一個切片

不要這樣：
  實作一切 → 希望它能動 → 巨大的 commit
```

Commit 是存檔點。如果下一個變更弄壞了什麼，你可以立刻還原到上一個已知良好的狀態。

### 2. 原子化 Commit

每個 commit 只做一件合乎邏輯的事：

```
# 好：每個 commit 自成一體
git log --oneline
a1b2c3d Add task creation endpoint with validation
d4e5f6g Add task creation form component
h7i8j9k Connect form to API and add loading state
m1n2o3p Add task creation tests (unit + integration)

# 不好：全部混在一起
git log --oneline
x1y2z3a Add task feature, fix sidebar, update deps, refactor utils
```

### 3. 具描述性的訊息

Commit 訊息說明*為什麼*，而不只是*做了什麼*：

```
# 好：說明意圖
feat: add email validation to registration endpoint

Prevents invalid email formats from reaching the database.
Uses Zod schema validation at the route handler level,
consistent with existing validation patterns in auth.ts.

# 不好：描述從 diff 就看得出的東西
update auth.ts
```

**格式：**
```
<type>: <簡短描述>

<選用的內文，說明為什麼，而不是做了什麼>
```

**類型：**
- `feat`：新功能
- `fix`：修復 bug
- `refactor`：既不修復 bug 也不新增功能的程式碼變更
- `test`：新增或更新測試
- `docs`：僅文件
- `chore`：工具、依賴、設定

### 4. 把關注點分開

不要把格式變更與行為變更合在一起。不要把重構與功能合在一起。每種類型的變更都應該是獨立的 commit，最好也是獨立的 PR：

```
# 好：關注點分開
git commit -m "refactor: extract validation logic to shared utility"
git commit -m "feat: add phone number validation to registration"

# 不好：關注點混合
git commit -m "refactor validation and add phone number field"
```

**把重構與功能工作分開。** 重構變更與功能變更是兩個不同的變更，請分開提交。這讓每個變更更容易審查、還原，也更容易在歷史中理解。小型清理（變數改名）可由審查者斟酌納入功能 commit。

### 5. 控制變更大小

每個 commit／PR 以約 100 行為目標。超過約 1000 行的變更應該拆分。如何拆解大型變更，請見 `code-review-and-quality` 中的拆分策略。

```
約 100 行  → 容易審查，容易還原
約 300 行  → 單一合乎邏輯的變更可接受
約 1000 行 → 拆成更小的變更
```

## 分支策略

### 功能分支

```
main（隨時可部署）
  │
  ├── feature/task-creation    ← 每個分支一個功能
  ├── feature/user-settings    ← 平行工作
  └── fix/duplicate-tasks      ← 修復 bug
```

- 從 `main`（或團隊的預設分支）建立分支
- 保持分支短命（1-3 天內合併），長期分支是隱藏成本
- 合併後刪除分支
- 對未完成的功能，優先使用 feature flag 而不是長期分支

### 分支命名

```
feature/<簡短描述>   → feature/task-creation
fix/<簡短描述>       → fix/duplicate-tasks
chore/<簡短描述>     → chore/update-deps
refactor/<簡短描述>  → refactor/auth-module
```

## 使用 Worktree

平行的 AI agent 工作可使用 git worktree 同時執行多個分支：

```bash
# 在新的功能分支上建立 worktree
git worktree add -b feature/task-creation ../project-feature-a
git worktree add -b feature/user-settings ../project-feature-b

# 若為既有分支，先傳入路徑：
# git worktree add ../project-feature-a feature/task-creation

# 每個 worktree 都是有自己分支的獨立目錄
# Agent 可以平行工作而互不干擾
ls ../
  project/              ← main 分支
  project-feature-a/    ← task-creation 分支
  project-feature-b/    ← user-settings 分支

# 完成後，合併並清理
git worktree remove ../project-feature-a
```

好處：
- 多個 agent 可以同時處理不同功能
- 不需要切換分支（每個目錄都有自己的分支）
- 如果某個實驗失敗，刪除 worktree 即可，不會損失任何東西
- 變更在明確合併之前都是隔離的

## 存檔點模式

```
Agent 開始工作
    │
    ├── 進行一個變更
    │   ├── 測試通過？ → 提交 → 繼續
    │   └── 測試失敗？ → 還原到上一個 commit → 調查
    │
    ├── 進行另一個變更
    │   ├── 測試通過？ → 提交 → 繼續
    │   └── 測試失敗？ → 還原到上一個 commit → 調查
    │
    └── 功能完成 → 所有 commit 形成乾淨的歷史
```

這個模式代表你永遠不會損失超過一個增量的工作。如果 agent 失控，`git reset --hard HEAD` 會帶你回到上一個成功的狀態。

## 變更摘要

任何修改之後，提供結構化的摘要。這讓審查更容易、記錄範圍紀律，並揭露非預期的變更：

```
進行的變更：
- src/routes/tasks.ts：為 POST endpoint 加入驗證 middleware
- src/lib/validation.ts：使用 Zod 新增 TaskCreateSchema

我（刻意）沒有動的東西：
- src/routes/auth.ts：有類似的驗證缺口，但不在範圍內
- src/middleware/error.ts：錯誤格式可以改善（另開任務）

潛在疑慮：
- Zod schema 是嚴格的，會拒絕多餘的欄位。請確認這是期望的行為。
- 新增 zod 為依賴（gzip 後 72KB），已在 package.json 中
```

這個模式能及早抓到錯誤的假設，也給審查者一張清楚的變更地圖。「沒有動的東西」一節特別重要：它顯示你遵守了範圍紀律，沒有擅自大肆整修。

## Commit 前的衛生習慣

供機器取用的 status、diff 與歷史輸出，請使用 `references/shared/agent-first-clis.md` 中的穩定 Git 格式與安全邊界。

每次提交之前：

```bash
# 1. 檢查即將提交的內容
git diff --staged

# 2. 確認沒有機密（只列出相符的檔名；只要有輸出就要檢視）
git diff --staged -i -G'password|secret|api_key|token' --name-only

# 3. 執行測試
npm test

# 4. 執行 lint
npm run lint

# 5. 執行型別檢查
npx tsc --noEmit
```

用 git hook 自動化：

```json
// package.json（使用 lint-staged + husky）
{
  "lint-staged": {
    "*.{ts,tsx}": ["eslint --fix", "prettier --write"],
    "*.{json,md}": ["prettier --write"]
  }
}
```

## 處理產生的檔案

- 只有在專案預期需要時，才**提交產生的檔案**（例如 `package-lock.json`、Prisma migration）
- **不要提交**建置輸出（`dist/`、`.next/`）、環境檔（`.env`）或 IDE 設定（`.vscode/settings.json`，除非是共用的）
- **要有 `.gitignore`**，涵蓋：`node_modules/`、`dist/`、`.env`、`.env.local`、`*.pem`

## 用 Git 除錯

```bash
# 找出是哪個 commit 引入了 bug
git bisect start
git bisect bad HEAD
git bisect good <known-good-commit>
# Git 會簽出中間點；在每一點執行你的測試以縮小範圍

# 檢視最近的變更
git log --oneline -20
git diff HEAD~5..HEAD -- src/

# 找出最後修改特定行的人
git blame src/services/task.ts

# 在 commit 訊息中搜尋關鍵字
git log --grep="validation" --oneline
```

## 發布與版本管理

Commit 是*你*追蹤變更的方式；**版本**則是你的*取用者*追蹤變更的方式。一旦有其他東西依賴你的程式碼（另一個團隊、已發布的套件、已部署的客戶端），對於「我在執行什麼，升級安全嗎？」這個問題，「main 上最新的」就不再是足夠的答案。版本號與 changelog 就是回答它的契約。

### 語意化版本（Semantic Versioning）

任何有取用者的東西都使用 `MAJOR.MINOR.PATCH` 版本，並讓數字承載意義：

```
  MAJOR  破壞性變更：取用者必須修改程式碼才能升級
  MINOR  新功能，向後相容：可安全升級
  PATCH  修復 bug，向後相容：可安全升級
```

這個數字是承諾，所以要讓程式碼名副其實。改變了取用者所依賴行為的「patch」，是偽裝過的主要變更（Hyrum 定律，見 `api-and-interface-design` skill）。不確定變更是否具破壞性時，就假設它是；意外的主要版本，遠比弄壞取用者便宜。

### 為版本加上 tag，並讓 tag 成為事實來源

發布是歷史中不可變的一點，不是會移動的分支。為它加上 tag，讓它隨時可以重現：

```bash
git tag -a v1.4.0 -m "Release 1.4.0"
git push origin v1.4.0
```

從 tag 推導版本，而不是在散落各處的檔案中手動編輯，這樣產物、tag 與 changelog 就永遠不會不一致。

### 維護一份為人類而寫的 changelog

Changelog 不是 `git log`。它是經過整理、面向取用者的答案，回答「改變了什麼，我需要在意嗎？」：依 `Added / Changed / Fixed / Deprecated / Removed / Security` 分組，最新的在最上面，每個項目都圍繞對使用者的影響來敘述，而不是內部機制。

```markdown
## [1.4.0] - 2025-06-12
### Added
- 透過 CSV 批次匯入任務
### Fixed
- 週期性任務到期日的時區偏移
### Deprecated
- `GET /v1/tasks/all`：請改用分頁的 `GET /v1/tasks`（將於 2.0 移除）
```

在做出變更的同一個變更中撰寫項目，趁影響還記憶猶新，而不是在發布時從 commit 考古中重建。破壞性變更要有遷移說明與淘汰期（遵循 `deprecation-and-migration` skill）；實際出貨發布是 `shipping-and-launch` skill 的工作，這一節則是提供給它的版本契約。

## 常見的自我合理化

| 自我合理化 | 現實 |
|---|---|
| 「功能完成時我再提交」 | 一個巨大的 commit 無法審查、除錯或還原。提交每個切片。 |
| 「訊息不重要」 | 訊息就是文件。未來的你（與未來的 agent）需要理解改變了什麼、為什麼。 |
| 「我之後再全部 squash」 | Squash 會毀掉開發的敘事。從一開始就偏好乾淨的增量 commit。 |
| 「分支增加負擔」 | 短期分支是免費的，還能防止互相衝突的工作相撞。問題在於長期分支：要在 1-3 天內合併。 |
| 「我之後再拆分這個變更」 | 大型變更更難審查、部署風險更高，也更難還原。在提交之前拆分，而不是之後。 |
| 「我不需要 .gitignore」 | 直到含有正式環境機密的 `.env` 被提交為止。立刻設定好。 |
| 「只是小修正，升 patch 就好」 | 檢查取用者能觀察到什麼。改變了他們所依賴的行為就是 major，不論 diff 大小。 |
| 「changelog 不就是 commit log」 | Commit 是給你看的；changelog 是給取用者看的，依影響整理。從原始 commit 產生會埋沒重要的內容。 |
| 「我們在發布時再寫 changelog」 | 到那時影響得靠記憶重建，而且有一半已經遺漏。隨變更一起撰寫項目。 |

## 警訊

- 累積大量未提交的變更
- 像「fix」、「update」、「misc」這樣的 commit 訊息
- 格式變更與行為變更混在一起
- 專案中沒有 `.gitignore`
- 提交 `node_modules/`、`.env` 或建置產物
- 與 main 嚴重分歧的長期分支
- 對共用分支強制推送
- 以 minor 或 patch 版本出貨破壞性變更
- 發布沒有 tag，或手動編輯的版本號與 tag 不同步
- 面向使用者的發布沒有 changelog 項目，或 changelog 只是倒出 commit 訊息

## 驗證

對每個 commit：

- [ ] Commit 只做一件合乎邏輯的事
- [ ] 訊息說明為什麼，並遵循類型慣例
- [ ] 提交前測試通過
- [ ] diff 中沒有機密
- [ ] 沒有把純格式變更與行為變更混在一起
- [ ] `.gitignore` 涵蓋標準的排除項目

對每次發布（任何有取用者的東西）：

- [ ] 版本升級與變更相符：破壞性 → major、新增 → minor、修復 → patch
- [ ] 發布已加上 tag，而且版本由 tag 推導，而不是手動編輯而不同步
- [ ] changelog 有這個版本經過整理、人類可讀、依影響分組的項目
