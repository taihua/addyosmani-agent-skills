---
name: constraint-driven-development
description: 把專案的品質標準建立成書面契約，並阻止 agent 悄悄降低它。訪問使用者哪些面向重要，在他們心中沒有數字時提供合理的預設門檻，把一切記錄在 CONSTRAINTS.md，並監看 diff 中標準是否被削弱：新的 @ts-ignore 或 eslint-disable 抑制註解、被跳過或刪除的測試、被拿掉的斷言、未實作的 stub、被調低的門檻。當沒有寫下品質標準、使用者說「set up constraints（設定限制）」或「define our standards（定義我們的標準）」、使用者想把他們在乎的面向（無障礙、網頁效能、覆蓋率）設成強制執行的限制、agent 不斷靜音檢查或跳過測試來變綠燈、你需要覆蓋率或效能門檻卻不知該選什麼數字，或 agent 寫出的程式碼多到沒人會讀時使用。
---

# 限制驅動開發（Constraint-Driven Development）

## 概觀

這個套件中的其他 skill 描述什麼是好的。`code-review-and-quality` 給你五個面向。`test-driven-development` 給你一個循環。`security-and-hardening` 給你一份威脅清單。這些全都存在於 agent 會讀、但未必會遵守的文字中，而且沒有一樣能撐過 session 結束。

這個 skill 產出不同的東西：一份關於**這個專案的**標準的書面紀錄，附有數字，能比對話活得更久，也能機械化地檢查。

原因很重要。以前程式碼是你寫的，讀一遍就知道好不好。agent 一個下午寫的量，比你那一週會讀的還多，所以判斷就從你的腦中移到圍繞著迴圈執行的檢查裡。那些檢查必須存在，必須有你真正選定的數字，而且必須在夠靠近工作的地方觸發，讓 agent 修正自己的輸出。

規格驅動開發說明要做什麼。測試驅動開發證明它能運作。限制驅動開發則定義「好到可以出貨」是什麼意思，而且是在任何人於 pull request 中爭論之前。

## 何時使用

在以下情況套用這個 skill：

- 開始一個專案或重大功能，而沒有寫下品質標準
- 使用者要求「設定限制」、「加入品質關卡」、「定義我們的標準」，或「別讓 agent 出貨垃圾」
- agent 產出的量已經沒有人逐行閱讀
- CI 有檢查，但沒人說得出哪些會擋下合併、哪些只是裝飾
- 覆蓋率、效能或無障礙的數字在每個 PR 中爭論，而不是一次決定
- 你即將執行 `/build auto` 或任何自主迴圈，而它和 main 之間唯一的屏障，是一套同樣由 agent 寫的測試

**何時不該使用：**

- 專案已經有 `CONSTRAINTS.md`，而使用者沒有要改它：改為閱讀並遵守
- 一次性腳本、spike、用完即丟的原型
- 使用者現在想要程式碼審查（`code-review-and-quality`）或建立 CI pipeline（`ci-cd-and-automation`）
- 產品與市場契合之前、預期壽命只有兩週的程式碼：下方的底線仍然值得，其他則不必

## 載入限制

訪問需要在場的使用者。**不要在非互動情境中執行**（CI、`/loop`、自主執行）。如果缺少限制，而你身處其中之一，就套用下方的底線、註明你這麼做了，並把其餘部分標示出來留給人類處理。

## 流程

### 步驟 1：先偵測，再詢問

能讀到的就絕不要問。在第一個問題之前，先收集：

| 內容 | 去哪裡看 |
|------|---------------|
| 語言與技術堆疊 | `package.json`、`pyproject.toml`、`go.mod`、`Cargo.toml` |
| 測試執行器 | 開發依賴、`test` 腳本、既有測試檔 |
| 既有 linter | `eslint.config.*`、`biome.json`、`.ruff.toml` |
| 目前覆蓋率 | `coverage/` 輸出，或執行一次測試套件 |
| CI | `.github/workflows/`、`.gitlab-ci.yml` |
| Agent harness | `.claude/`、`.codex/`、`AGENTS.md` |

用兩行回報你找到的東西，然後只問剩下的部分。

### 步驟 2：四個問題，各有預設值

遵循 `interview-me` 一次一個問題的紀律，但有一處不同：這裡的每個問題都有預設值，所以「我不知道」也是完整的答案，仍能產生可用的設定。

```
問 1：除了底線之外，你想強制執行哪些？
    (a) 新程式碼的測試覆蓋率
    (b) 安全掃描
    (c) 效能預算
    (d) 無障礙
    (e) 架構邊界
猜測：(a) 和 (b)。你已經有測試執行器，而且在處理使用者輸入。
不確定時的預設：(a) 和 (b)。
說明每個選項的代價：(c) 和 (d) 需要執行中的 URL，(e) 需要撰寫規則檔。
```

```
問 2：當 agent 任務進行到一半時檢查失敗，應該阻擋還是警告？
猜測：阻擋。你在無人看管的情況下執行 agent，沒人讀的警告也就只是個警告。
不確定時的預設：底線一律阻擋，其他項目前兩週只警告。
```

```
問 3：你心中有目標數字，還是要我量測目前的狀況並守住那條線？
猜測：量測。大多數團隊沒有數字，而憑空編出來的會被忽略。
不確定時的預設：量測並守住。見下方「棘輪」。
```

```
問 4：在 agent 把工作交回之前，你能容忍最慢的檢查要多久？
猜測：大約 90 秒。再久你就會不想執行它了。
不確定時的預設：任務結束時 90 秒，CI 中不限。
```

到四個就停。十二個問題的訪談，會產生沒人看得懂的設定，和一個後悔開始的使用者。

### 步驟 3：撰寫 CONSTRAINTS.md

在 repo 根目錄放一個檔案。任何 harness 上的任何 agent 都能讀它，而對它的變更也會出現在該出現的地方：審查中。

```markdown
# 限制

Last reviewed: <YYYY-MM-DD> by @<owner>

## 底線（一律執行，無需設定）

- 不得新增抑制註解：`@ts-ignore`、`eslint-disable`、`# noqa`、`# type: ignore`
- 不得有未實作的 stub：`throw new Error("Not implemented")`、空的 `catch {}`
- 沒有在 commit 訊息中說明理由，不得跳過或刪除測試
- 原始碼中不得有機密
- 不得為了讓變更通過而削弱這個檔案

## 以數字強制執行

| 面向 | 規則 | 檢查工具 | 執行時機 |
|-----------|------|-----------|---------|
| 型別 | 零型別錯誤 | `tsc --noEmit` | 每次編輯 |
| Lint | 依我們的設定零錯誤 | `biome check` | 每次編輯 |
| 機密 | 原始碼中沒有機密 | `gitleaks dir . --redact` | 每次編輯 |
| 覆蓋率 | 變更行覆蓋率 ≥ 80% | `vitest run --coverage` + git diff | 任務結束、CI |
| 安全：程式碼 | 沒有 high 以上的問題 | `npm run check:security` | CI |
| 安全：依賴 | 沒有 high 以上的問題 | `osv-scanner scan source -r .` | CI |
| 無障礙 | 零 critical 或 serious | `npm run check:a11y` | 預覽部署 |
| 效能 | LCP ≤ 2500ms、CLS ≤ 0.1 | `lighthouse $PREVIEW_URL --output=json` | 預覽部署 |

每一列都要指出產生判定的指令。有數字、但這一欄沒有指令的面向，
是願望，不是限制。

## 有量測，但尚未強制執行

| 指標 | 目前 | 方向 |
|--------|-------|-----------|
| 專案覆蓋率 | 62.4% | 不得下降 |
| Bundle 大小（main） | 184 kB | 不得增加 |

## 例外

| ID | 規則 | 路徑 | 理由 | 負責人 | 到期日 |
|----|------|------|--------|-------|---------|
| W1 | `no-explicit-any` | `src/legacy/**` | 重寫在 ENG-441 中追蹤 | @<owner> | <YYYY-MM-DD> |
```

接著在 `AGENTS.md` 與 `CLAUDE.md` 中加入一行：`Read CONSTRAINTS.md before writing code. Do not weaken it to make a change pass.`（寫程式碼之前先閱讀 CONSTRAINTS.md。不要為了讓變更通過而削弱它。）

> 譯註：`references/floor-guard.md` 的參考實作是靠英文方向詞（如 `must not fall`、`at least`）或 `≥`、`≤` 判斷門檻是放寬還是收緊。如果用中文撰寫 `CONSTRAINTS.md`，請優先使用符號，或在該腳本的樣式中加入中文詞。

### 步驟 4：安裝每個面向所需的工具

選擇一個面向，就代表要安裝某個東西。不要只留給使用者一個數字而沒有機制，也不要在已有事實標準的工具時自己發明檢查器。列出這些工具，是因為整個生態系都以它們的規則格式與門檻為目標，團隊既有的設定才能繼續使用。

| 面向 | 工具 | 安裝 | 執行 | 關卡條件 |
|-----------|------|---------|-----|---------|
| 型別（TS） | tsc | 已具備 | `tsc --noEmit` | 任何錯誤 |
| 型別（Python） | mypy | `pip install mypy` | `mypy .` | 任何錯誤 |
| Lint | 你既有的設定 | 已具備 | `eslint .` / `biome check` / `ruff check` | 任何錯誤 |
| 覆蓋率（JS） | 你的測試執行器 | Vitest：`npm i -D @vitest/coverage-v8`；Jest：已具備 | `vitest run --coverage`（或 `jest --coverage`） | 變更行的覆蓋率 |
| 覆蓋率（Python） | pytest-cov | `pip install pytest-cov` | `pytest --cov --cov-report=lcov` | 同上 |
| 安全：程式碼 | Semgrep | `pipx install semgrep` | `npm run check:security`（見下方） | high 或 critical，包括舊版的 `ERROR` |
| 安全：機密 | gitleaks | `brew install gitleaks` | `gitleaks dir . --redact --no-banner` | 任何發現 |
| 安全：依賴 | osv-scanner | `brew install osv-scanner` | `osv-scanner scan source -r .` | high 以上 |
| 效能：頁面 | Lighthouse | `npm i -D lighthouse` | `lighthouse $URL --output=json --quiet` | LCP、CLS、效能分數 |
| 效能：bundle | size-limit | `npm i -D size-limit @size-limit/preset-app`（函式庫則用：`@size-limit/preset-small-lib`） | `size-limit --json` | 每個進入點的位元組預算 |
| 無障礙 | axe-core | `npm i -D @axe-core/cli` | `npm run check:a11y`（見下方） | 零 critical 或 serious |
| 架構 | dependency-cruiser | `npm i -D dependency-cruiser`，然後 `npx depcruise --init oneshot` | `depcruise src` | 任何 `error` 規則；把 `no-circular` 設為 `error`，因為產生的設定只會警告 |
| 斷言品質 | Stryker | `npm i -D @stryker-mutator/core` | `stryker run --mutate <changed files>` | 突變分數（mutation score） |

有五件事，跳過就會吃虧：

1. **gitleaks 的 `--redact` 不是選用的。** 少了它，比對到的機密會出現在 agent 的對話紀錄中，外洩的金鑰就是這樣跑進日誌、摘要或 commit 訊息的。回報規則與位置，絕不回報值。
2. **Lighthouse 和 axe 需要 URL。** 它們只能對執行中的 app 運作，所以屬於執行期階段，對預覽部署或你先啟動的本機伺服器執行。如果專案沒有 URL 可用（CLI、函式庫、桌面 app），就直說並捨棄這個面向，而不是發明一個無法執行的檢查。
3. **把昂貴的檢查限定在 diff 範圍。** 對整個 repo 執行 `stryker run --mutate` 要花好幾小時，最後會被關掉；只對變更觸及的檔案執行則不到一分鐘。Semgrep 也一樣，它可以接受路徑清單。
4. **覆蓋率不需要再跑一次測試。** 讀取測試套件已經寫出的 lcov，再與 `git diff` 取交集。為了一個數字把套件跑兩遍，是讓大家討厭這件事的最快方法。
5. **Semgrep 的 registry 規則可以免費執行；再散布之前請確認授權。** 如果你的法務團隊在意，`opengrep` 是可直接替換的分支，規則格式與 JSON 輸出相同。

`semgrep scan` 和 `axe` 在有發現時可能以 0 結束；把 [scripts/quality-gate.mjs](../../../skills/constraint-driven-development/scripts/quality-gate.mjs) 複製到專案的 `scripts/` 目錄，以強制執行這些門檻。
把掃描器放在 `&&` 之前，讓失敗的掃描會中止指令。

把每一項都加進專案自己的腳本，這樣不靠 agent 也能重現：

```json
{
  "scripts": {
    "check:fast": "tsc --noEmit && eslint . && gitleaks dir . --redact --no-banner",
    "check:task": "npm run check:fast && vitest run --coverage",
    "check:security": "semgrep scan --config p/default --strict --json > semgrep-results.json && node scripts/quality-gate.mjs semgrep semgrep-results.json",
    "check:a11y": "axe \"$PREVIEW_URL\" --tags wcag2a,wcag2aa,wcag21aa --stdout > axe-results.json && node scripts/quality-gate.mjs axe axe-results.json",
    "check:full": "npm run check:task && npm run check:security && osv-scanner scan source -r ."
  }
}
```

這個對應關係比工具本身更重要。`check:fast` 是編輯後執行的，`check:task` 是 agent 認為完成時執行的，`check:full` 則在 CI 中執行。在預覽可以存取之後，設定好 `PREVIEW_URL` 再執行 `check:a11y`（範例使用 POSIX shell 語法）。

在宣稱任何一列已強制執行之前，用已知的違規與乾淨的對照組實際執行它的 CI 指令。確認違規會失敗、對照組會通過，而且掃描器錯誤也會失敗。對於嚴重程度門檻，也要確認低於門檻的發現會通過。這適用於每個面向，包括覆蓋率與 Lighthouse：光是產生報告，並不會強制執行 `CONSTRAINTS.md` 中的數字。

現在指令存在於兩個地方：`CONSTRAINTS.md` 的「檢查工具」欄，以及這些腳本。`CONSTRAINTS.md` 是正式的來源：它把理由與每個指令放在一起，而且會出現在審查中。腳本只是必須與它一致的便利包裝，不是第二個事實來源；如果兩者有出入，以檔案為準。

### 步驟 5：接到生命週期上

最大的錯誤就是到處執行所有檢查。會讓 agent 停滯的檢查會被關掉，而被關掉的關卡比沒有關卡更糟，因為標準看起來仍然存在。

| 階段 | 指令 | 執行什麼 | 預算 |
|-------|---------|-----------|--------|
| 建立 | `/build` | 型別、lint、機密、底線 | 5 秒以內，僅限變更的檔案 |
| 驗證 | `/test` | 相關測試、變更行的覆蓋率 | 90 秒以內 |
| 審查 | `/review` | 全部，加上下方的防護 | 幾分鐘 |
| 出貨 | `/ship` | 方向檢查、沒有退步 | CI |

兩條讓這一切可以忍受的規則：

1. **限定在 diff 範圍。** 檢查這次變更觸及的行，而不是整個 repo。變更行的覆蓋率是 agent 能改變的數字；專案覆蓋率則是它承接來的。
2. **由成本決定位置。** 任何超過幾秒的檢查都要移出編輯迴圈。對整個 repo 做突變測試要花好幾小時；只對變更觸及的檔案則不到一分鐘，這就是大家會執行與不會執行的檢查之間的差別。

### 步驟 6：守護標準本身

有人會指出，如果程式碼和檢查都是 agent 寫的，那檢查就什麼也證明不了。這話對了一半，值得用工程方法來解決。

agent 不會精心設計巧妙的漏洞。它們碰到紅燈檢查，就走最便宜的路變成綠燈。在審查時留意 diff 中的這五種動作：

1. **門檻被移動了。** 預算調低、嚴重程度調降、檢查從快速階段移除。把 `CONSTRAINTS.md` 與它在分支點的狀態比較。
2. **測試變簡單了。** 加了 `.skip`、刪了測試檔、從留下來的測試中拿掉斷言。
3. **檢查器被靜音了。** 新的 `@ts-ignore` 或 `eslint-disable`。有四種抑制值得特別注意，因為它們會關掉你所依賴的檢查：`istanbul ignore` 把程式碼從覆蓋率中排除而不是測試它，`Stryker disable` 隱藏存活的突變體，`nosemgrep` 和 `gitleaks:allow` 則對安全發現做同樣的事。
4. **工作沒做完。** 會拋出例外的 stub、把失敗變成靜默的空 `catch`、本該是實作的地方只有 `TODO`。
5. **出現了例外。** 例外表格中多了一列沒人討論過的內容。

這些都不需要 `git diff` 以外的工具。收緊標準應該安靜無聲；放寬標準應該大聲響亮。

與有數字的面向不同，底線沒有自己的事實標準工具，所以被要求執行它的 agent 往往會從頭寫一個檢查器，而兩個 agent 會寫出兩個不同的。這個 skill 在 [references/floor-guard.md](references/floor-guard.md) 中附有這五項檢查的參考實作（限定 diff 範圍、結束碼 `0`/`1`/`2`、樣式可依生態系調整）。請調整它，而不是重新發明，理由與每個面向都指定事實標準工具相同：讓機制在不同執行與技術堆疊之間保持一致。

**不是所有檢查都同樣循環論證。** 用一個問題來排序：agent 能不能靠寫出不能運作的程式碼來讓它通過？

- **外部**：axe-core 實作了 WCAG，`osv-scanner` 讀取漏洞資料庫，Lighthouse 量測真實的瀏覽器。agent 無法和這些爭辯。
- **專案**：你的 lint 規則、你的分層邊界。檔案由人類負責。
- **測試套件**：你自己的測試。最有用，也是唯一真正循環論證的。

完全由第三種構成的標準，價值不如包含外部意見的標準。確認至少有一項外部限制存在。

### 步驟 7：棘輪（Ratchet），當你沒有數字時

在覆蓋率 62% 的程式碼庫上設定 80%，你會得到永遠的紅燈建置，接著是一個學會忽略紅燈的團隊。

替代做法不需要任何決定：記錄你目前的位置，然後拒絕變差。把它放進「有量測，但尚未強制執行」表格，附上今天的數字與方向。每次檢查都與記錄的值比較，而不是與願望比較。數字改善時就更新它；下降時，那就是要回報的發現。

這也回應了一個關於訓練的合理質疑。模型因通過測試而得到獎勵，而測試幾秒內就能評估。架構腐化則要幾個月才會顯現，永遠到不了權重裡。棘輪就是那個缺少的懲罰，寫在建置看得到的地方。

## 合理的預設值

當使用者沒有意見時，就用這些。它們的選擇標準是大多數程式碼庫第一天就能達到。

| 限制 | 預設值 | 為什麼是這個數字 |
|------------|---------|-----------------|
| 變更行的覆蓋率 | ≥ 80% | 高到足以逼出測試，又低到容得下一行設定 |
| 專案覆蓋率 | 今天的值，不得下降 | 採用時不需要爭論 |
| 突變分數（如有使用） | 起步 ≥ 60% | 對從未做過突變測試的套件來說很典型；80% 則屬成熟 |
| 依賴漏洞 | 沒有 high 以上的問題 | 低於這個等級的大多是雜訊 |
| LCP | ≤ 2500 ms | Core Web Vitals 的「良好」門檻 |
| CLS | ≤ 0.1 | 同上 |
| 無障礙 | 零 critical 或 serious 的 axe 違規 | moderate 與 minor 往往有爭議 |
| 例外的有效期 | 90 天 | 長到足以規劃修正，短到還記得 |
| 棘輪容差 | 0.5% | 吸收不相關檔案造成的數字飄移 |

數字和理由要一起說明。沒有理由的門檻，會被下一個撞到它的人刪掉。

## 升級路徑

限制有三種強度等級。從第一級開始。

1. **只有書面。** `CONSTRAINTS.md` 存在，agent 會閱讀它。零成本，能抓出無心之過，但仰賴 agent 遵守。
2. **以腳本執行。** 一個執行快速檢查的 `npm run check`（或 `make check`），接到 agent 的編輯後 hook 與你的 CI。具確定性，沒有新的依賴。
3. **由工具支援。** 專用的執行器，處理 diff 範圍、預算、棘輪與防護檢查。當設定超出 shell 腳本能承受的範圍時使用。[references/floor-guard.md](references/floor-guard.md) 中的底線防護參考實作，是其中防護檢查部分的起點。

大多數專案應該停在第 2 級。當你維護的檢查執行 shell 超過大約三十行時，再移到第 3 級。

**第一次執行可以只有底線。** 底線防護只看 diff、不需要安裝任何東西，所以你可以第一天就執行底線，再隨著安裝每個工具逐步加入有數字的面向，而不必先架好所有檢查器才能保護第一個 commit。如果你想讓筆電保持乾淨，會安裝到整台機器的安全工具（gitleaks、osv-scanner）也可以只在 CI 中執行；在「執行時機」欄中宣告每個面向在哪裡執行。

## 常見的自我合理化

| 藉口 | 現實 |
|--------|---------|
| 「等程式碼穩定下來再加限制」 | 程式碼會圍繞著它變動時被允許的一切穩定下來 |
| 「測試就是限制」 | 你自己寫的測試，證明的是你同意你自己；它們沒說明新程式碼的覆蓋率、依賴風險或 bundle 增長 |
| 「我們達不到 80% 覆蓋率」 | 那就不要設 80%。設成今天的數字並守住它 |
| 「這會拖慢 agent」 | 只有在你把慢的檢查放進快速迴圈時才會。那是放錯位置，不是反對限制的理由 |
| 「我會記得我們的標準是什麼」 | agent 不會，而大部分程式碼是它寫的 |
| 「限制會擋住我們出貨」 | 有負責人和日期的例外能讓你解除阻擋。刪除限制則是永遠對所有人解除 |

## 警訊

如果你注意到以下情況，請停下來重新考慮：

- 訪問超過四個問題，或產生了使用者無法解釋的設定
- 設定了程式碼庫今天就不合格的預算，卻沒有達成計畫
- 某個面向寫進 CONSTRAINTS.md 時有數字，背後卻沒有工具
- 已有事實標準的檢查器卻自己手刻一個，忽略了團隊既有的設定
- 每一項限制都由專案自己的測試套件檢查，沒有外部意見
- `CONSTRAINTS.md` 與原本失敗的功能在同一個 commit 中變更
- 例外沒有負責人，或到期日在一年以後
- agent 提議放寬門檻，而不是修正程式碼
- 慢的檢查進了編輯迴圈，已經有人開始加上 `--no-verify`
- `CONSTRAINTS.md` 寫好之後就沒人打開過

## 驗證

符合以下條件時，代表這個 skill 套用得當：

- [ ] `CONSTRAINTS.md` 存在，而且其中每個數字都有說明理由
- [ ] 底線已強制執行，並在目前的程式碼庫上不需變更就能通過
- [ ] 使用者選擇的每個面向都有已安裝的工具，以及今天就能執行的指令
- [ ] 每項限制都說明在哪裡執行，而快速階段保持在幾秒之內
- [ ] 至少有一項限制是外部的（不是由這個專案自己的測試判定）
- [ ] 只量測的指標記錄了今天的值與方向
- [ ] 例外有負責人與到期日
- [ ] `AGENTS.md` 或 `CLAUDE.md` 指向這個檔案
- [ ] 在目前分支上試跑，沒有產生使用者不同意的失敗
- [ ] 每個強制執行的指令在刻意違規與掃描器錯誤時會失敗、在乾淨的對照組上會通過，並保持約定的嚴重程度門檻

## 另見

- `interview-me`：這個 skill 的訪談借用了它一次一個問題的紀律
- `code-review-and-quality`：如何審查；這個 skill 決定審查要強制執行什麼
- `ci-cd-and-automation`：建立執行這些限制的 pipeline
- `test-driven-development`：覆蓋率與突變限制所量測的測試套件
- `security-and-hardening`：安全面向應該包含什麼
- `performance-optimization`：效能數字的來源
