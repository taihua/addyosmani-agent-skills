---
description: 定義並強制執行這個專案的品質標準：訪談、合理的預設值、CONSTRAINTS.md
disable-model-invocation: true
---

呼叫 agent-skills:constraint-driven-development skill。

$ARGUMENTS

沒有參數時的預設行為：為這個 repository 設定限制。

1. **先偵測。** 閱讀 package.json / pyproject.toml / go.mod、測試執行器、既有的 lint 設定、目前的覆蓋率輸出、CI 工作流程，以及使用中的 agent harness。用兩行回報你找到什麼。絕不詢問任何你讀得到的東西。

2. **訪談，最多四個問題。** 一次一個，每個都附上你的最佳猜測與可用的預設值，讓「我不知道」仍能產生可運作的設定：
   - 底線之外還要哪些面向（覆蓋率、安全、效能、無障礙、架構）
   - 任務中途檢查失敗時，要阻擋還是警告
   - 目標數字，還是量測今天的值並維持住
   - 交回工作之前可容忍的最慢檢查

3. **撰寫 CONSTRAINTS.md**，放在 repo 根目錄，包含底線（Floor）一節、強制執行的數字、附上今日數值的僅量測指標，以及附有負責人與到期日的例外表。每個數字都需要寫明理由。

4. **安裝每個選定面向所需的東西。** 有數字卻沒有工具支撐的面向只是願望。使用業界事實標準的工具，讓既有設定繼續運作：程式碼掃描用 Semgrep、機密用 gitleaks（一律加 `--redact`）、依賴用 osv-scanner、無障礙用 axe-core、web vitals 用 Lighthouse、bundle 用 size-limit、邊界用 dependency-cruiser、斷言品質用 Stryker。在 CONSTRAINTS.md 的每條規則旁記錄確切的指令。無障礙與效能需要執行中的 URL；如果專案沒有，就說明並捨棄該面向，而不是捏造檢查。把指令以 check:fast / check:task / check:full 加入 package.json。

5. **依成本安排每項檢查。** 型別、lint 與機密放在編輯迴圈（幾秒）。相關測試與變更行覆蓋率放在任務結束時（90 秒以內）。其他一切放在審查時或 CI。把檢查範圍限定於 diff，而不是整個 repo。

6. **讓 agent 指向它。** 在 CLAUDE.md 加入一行，告訴 agent 閱讀 CONSTRAINTS.md，並且絕不為了讓變更通過而削弱它。

7. **驗證。** 對目前的分支執行這些限制。如果有使用者不同意的失敗項目，現在就修正限制，而不是留下一道大家會學著忽略的關卡。

子指令：
- `/constraints check`：對這個分支執行目前的限制並回報
- `/constraints guard`：檢查 diff 是否削弱標準：降低門檻、跳過或刪除測試、新的抑制註解、未完成的 stub、新的例外
- `/constraints ratchet`：把今天量測的值記錄為不得下降的底線
