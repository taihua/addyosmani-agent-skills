# Agent 優先 CLI 的支援條件（Agent-First CLI Support Criteria）

當某個 skill 建議使用命令列工具，或變更呼叫時所用的旗標時，請使用這份參考。目標是可靠的自動化，而不是偏好的終端機美感。

最後審查：2026-09-05

## 支援決策

只有在以下全部成立時，CLI 才能成為文件中的預設選擇：

1. **非互動：** 它不需要提示、TTY、分頁器或使用者輸入就能完成。
2. **可解析：** 它有文件記載的結構化格式，或穩定的機器可讀格式。顏色、進度條與裝飾性輸出可以停用。
3. **明確的結束語意：** 不必解析散文，就能區分成功、空結果與執行錯誤。
4. **確定性：** 相同輸入會產生穩定的順序與欄位，或呼叫端可以要求或套用穩定的排序。
5. **可安全探查：** 在變更之前，有唯讀、dry-run 或冪等的使用方式可供探索。
6. **持續維護且相容：** 上游專案仍活躍、授權可接受，而且文件中的旗標在該 skill 支援的最低版本上可運作。

如果缺少其中一項，就把該工具視為選用的增強。先檢查它是否存在、提供可攜的備案，而且不要讓工作流程依賴它。

## 建議 CLI 時必要的文件

在建議旁邊或貢獻的 PR 中記錄這些事實：

- 上游文件 URL 與審查日期；
- 旗標依版本而異時，記錄測試過的最低版本；
- 確切的非互動與機器可讀旗標；
- 結束碼的意義，包括空結果的代碼；
- 唯讀或 dry-run 模式、所需權限與備案指令。

不要只為了讓輸出更漂亮就新增依賴。優先使用 repository 已安裝的工具、標準函式庫與平台原生指令。

## 目前 Skill 適用的模式

### 搜尋與情境收集

- 當腳本要解析比對事件時，使用 `rg --json`。若由 agent 直接閱讀，精簡的 `rg -n` 輸出可能比 JSON 事件串流花更少情境。
- 把空的搜尋結果視為資料，而不是當掉。`rg` 沒有符合的行時使用結束碼 1，發生錯誤時使用 2。
- 使用 `--glob` 或明確的路徑限制搜尋範圍。除非任務需要，否則不要掃描產生的輸出或依賴樹。

請見 ripgrep 的 [`--json` 旗標文件](https://github.com/BurntSushi/ripgrep/blob/master/crates/core/flags/defs.rs)與[結束狀態文件](https://github.com/BurntSushi/ripgrep/blob/master/crates/core/flags/doc/template.rg.1)。

### Git 檢視

- 當另一個指令要取用結果時，使用穩定的格式：`git status --porcelain=v1`、`git diff --numstat` 或 `git log --format=...`。
- 適用時，以 `--no-pager` 與 `--no-color` 在擷取的輸出中停用呈現層。
- 變更之前優先使用唯讀檢視。可解析的狀態並不授權 `add`、`commit`、`push` 或改寫歷史。

請見 Git 的 [porcelain 格式保證](https://git-scm.com/docs/git-status#_porcelain_format_version_1)與 [`git diff` 輸出選項](https://git-scm.com/docs/git-diff#Documentation/git-diff.txt---numstat)。

### GitHub 操作

- 以 `gh ... --json <fields>` 只要求需要的欄位，並用 `--jq` 或 `--template` 在本機篩選。
- 在需要認證的工作流程之前執行 `gh auth status`。
- 在自動化中使用明確的 repository 與分支參數；不要依賴互動式的 repository 選擇器。

請見 GitHub CLI 的 [JSON 格式化參考](https://cli.github.com/manual/gh_help_formatting)。

### 靜態分析與 CI

- 使用 repository 已設定的分析工具。當結果要提供給另一個工具時，優先使用其文件記載的 JSON、JSON Lines 或 SARIF 模式。
- 保留分析工具的結束碼與 stderr。不要把失敗的分析轉換成空的發現清單。
- 如果沒有結構化模式，就保留原生文字輸出並記錄其限制，而不是為不穩定的散文加上解析器。

## 事前檢查模式

使用選用的 CLI 之前，確認它已安裝且可以執行：

```bash
if command -v tool-name >/dev/null 2>&1 && tool-name --version >/dev/null 2>&1; then
  tool-name --machine-readable ...
else
  portable-fallback ...
fi
```

把占位內容換成在該 skill 中驗證過的指令。絕不要從這個通用模式捏造執行檔名稱、旗標或備案。

## 審查檢查清單

- [ ] 在執行該 skill 的環境中，這個指令是非互動的。
- [ ] 結構化輸出與結束碼來自上游文件。
- [ ] 空結果仍可與執行失敗區分。
- [ ] 會造成變更的指令有明確的授權或確認邊界。
- [ ] 選用工具有事前檢查與文件記載的備案。
- [ ] 建議中記錄了已驗證的版本與日期。
