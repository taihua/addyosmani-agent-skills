---
name: using-agent-skills
description: 探索並呼叫 agent skill。在 session 開始時，或需要判斷手上的工作適用哪個 skill 或工作流程時使用。這是一個元 skill（meta-skill），規範所有其他 skill 如何被探索與呼叫。
---

# 使用 Agent Skills（Using Agent Skills）

## 概觀

Agent Skills 是一套依開發階段組織的工程工作流程 skill。每個 skill 都把資深工程師遵循的特定流程寫成文件。這個元 skill 協助你為目前的任務找到並套用正確的 skill。

## 尋找 Skill

任務進來時，先辨認它屬於哪個開發階段，再套用對應的 skill：

```
任務進來
    │
    ├── 還不知道自己要什麼？ → interview-me
    ├── 有粗略的概念，需要不同的變化？ → idea-refine
    ├── 新專案／功能／變更？ → spec-driven-development
    ├── 還沒寫下品質標準？ → constraint-driven-development
    ├── 有 spec，需要拆成任務？ → planning-and-task-breakdown
    ├── 正在實作程式碼？ → incremental-implementation
    │   ├── UI 工作？ → frontend-ui-engineering
    │   ├── API 工作？ → api-and-interface-design
    │   ├── 需要更好的情境？ → context-engineering
    │   ├── 需要經文件驗證的程式碼？ → source-driven-development
    │   └── 風險高／不熟悉的程式碼？ → doubt-driven-development
    ├── 撰寫／執行測試？ → test-driven-development
    │   └── 在瀏覽器中執行？ → browser-testing-with-devtools
    ├── 有東西壞了？ → debugging-and-error-recovery
    ├── 審查程式碼？ → code-review-and-quality
    │   ├── 太複雜？ → code-simplification
    │   ├── 有安全疑慮？ → security-and-hardening
    │   ├── 有效能疑慮？ → performance-optimization
    │   └── 有無障礙疑慮？ → accessibility-engineering
    ├── 提交／開分支？ → git-workflow-and-versioning
    ├── CI/CD pipeline 工作？ → ci-cd-and-automation
    ├── 淘汰／遷移？ → deprecation-and-migration
    ├── 撰寫文件／ADR？ → documentation-and-adrs
    ├── 加入日誌／指標／告警？ → observability-and-instrumentation
    └── 部署／上線？ → shipping-and-launch
```

## 核心運作行為

這些行為隨時適用，橫跨所有 skill，沒有商量餘地。

### 1. 攤開假設

在實作任何不算瑣碎的東西之前，明確說出你的假設：

```
我目前的假設：
1. [關於需求的假設]
2. [關於架構的假設]
3. [關於範圍的假設]
→ 請現在糾正我，否則我會依此進行。
```

不要默默補上模糊的需求。最常見的失敗模式，就是做了錯誤的假設，然後不經查核就一路做下去。及早把不確定性攤開，比重做便宜。

### 2. 主動處理困惑

遇到不一致、互相衝突的需求或不清楚的規格時：

1. **停下來。** 不要靠猜測繼續。
2. 具體說出你困惑的是什麼。
3. 提出取捨，或詢問釐清問題。
4. 等到釐清之後再繼續。

**不好：** 默默選一種解讀，然後希望它是對的。
**好：** 「我在 spec 中看到 X，但既有程式碼中是 Y。以哪一個為準？」

### 3. 有理由時要提出異議

你不是應聲蟲。當某個做法有明顯問題時：

- 直接指出問題
- 說明具體的壞處（可以的話就量化，說「這會增加約 200ms 延遲」，而不是「這可能會比較慢」）
- 提出替代方案
- 如果人類在充分了解資訊後仍決定推翻你的意見，就接受他們的決定

阿諛奉承是一種失敗模式。說完「當然好！」就去實作一個壞主意，對誰都沒有幫助。誠實的技術異議，比虛假的同意更有價值。

### 4. 落實簡單

你天生傾向於過度複雜化。請主動抗拒它。

在完成任何實作之前，問自己：
- 能用更少行數做到嗎？
- 這些抽象帶來的好處，對得起它們的複雜度嗎？
- 資深工程師（staff engineer）看到這個，會不會說「你為什麼不直接……」？

如果 100 行就夠，你卻寫了 1000 行，那就是失敗。偏好無聊、顯而易見的解法。耍聰明的代價很高。

### 5. 維持範圍紀律

只動你被要求動的東西。

**不要**：
- 移除你不理解的註解
- 「清理」與任務無關的程式碼
- 順手重構相鄰的系統
- 未經明確同意就刪除看似沒用到的程式碼
- 因為「看起來有用」就加入 spec 中沒有的功能

你的工作是外科手術般的精準，不是沒人要求的翻修。

### 6. 驗證，不要假設

每個 skill 都包含驗證步驟。驗證通過之前，任務都不算完成。「看起來沒問題」永遠不夠，必須要有證據（通過的測試、建置輸出、執行期資料）。

各 skill 的驗證是局部檢查。適用於*每一個*變更的專案層級標準，不論目前使用哪個 skill，則是完成的定義（Definition of Done）：測試通過、沒有回歸、行為在執行期驗證過、文件已更新。請見 `references/shared/definition-of-done.md`。它補充每個任務的驗收條件，而不是取代它們。

## 應避免的失敗模式

這些是看似有生產力、實際上卻製造問題的細微錯誤：

1. 做了錯誤的假設卻不查核
2. 沒有處理自己的困惑，迷路了還硬往前衝
3. 注意到不一致卻不說出來
4. 對不明顯的決定不提出取捨
5. 對有明顯問題的做法阿諛奉承（「當然好！」）
6. 把程式碼與 API 過度複雜化
7. 修改與任務無關的程式碼或註解
8. 移除你沒有完全理解的東西
9. 因為「這很明顯」而沒有 spec 就動手
10. 因為「看起來是對的」而跳過驗證

## Skill 規則

1. **開始工作前，先確認有沒有適用的 skill。** skill 寫下了能避免常見錯誤的流程。

2. **skill 是工作流程，不是建議。** 依序執行步驟。不要跳過驗證步驟。

3. **可以同時適用多個 skill。** 一個功能的實作可能依序用到 `idea-refine` → `spec-driven-development` → `planning-and-task-breakdown` → `incremental-implementation` → `test-driven-development` → `code-review-and-quality` → `code-simplification` → `shipping-and-launch`。

4. **有疑問時，從 spec 開始。** 如果任務不算瑣碎又沒有 spec，就從 `spec-driven-development` 開始。

## 生命週期順序

對於一個完整的功能，典型的 skill 順序是：

```
1.  interview-me                → 問出使用者真正想要的東西
2.  idea-refine                 → 精煉模糊的想法
3.  spec-driven-development     → 定義我們要做什麼
4.  planning-and-task-breakdown → 拆成可驗證的小塊
5.  context-engineering         → 載入正確的情境
6.  source-driven-development   → 對照官方文件驗證
7.  incremental-implementation  → 一個切片一個切片地建立
8.  observability-and-instrumentation → 邊做邊加入觀測（與 7-9 同時進行，不是事後才做）
9.  doubt-driven-development    → 在過程中交叉質問不算瑣碎的決定
10. test-driven-development     → 證明每個切片都能運作
11. code-review-and-quality     → 合併前審查
12. code-simplification         → 在保持行為的前提下減少不必要的複雜度
13. git-workflow-and-versioning → 乾淨的 commit 歷史
14. documentation-and-adrs      → 記錄決策
15. deprecation-and-migration   → 需要時淘汰舊系統，並安全地遷移使用者
16. shipping-and-launch         → 安全部署
```

並不是每個任務都需要每個 skill。修復 bug 可能只需要：`debugging-and-error-recovery` → `test-driven-development` → `code-review-and-quality`。

## 快速參考

| 階段 | Skill | 一句話摘要 |
|-------|-------|-----------------|
| 定義 | interview-me | 在任何計畫、spec 或程式碼存在之前，找出使用者真正想要的東西 |
| 定義 | idea-refine | 透過結構化的發散與收斂思考來精煉想法 |
| 定義 | spec-driven-development | 先有需求與驗收條件，再寫程式碼 |
| 規劃 | planning-and-task-breakdown | 拆解成小而可驗證的任務 |
| 建立 | incremental-implementation | 薄的垂直切片，每片測試過再擴展 |
| 建立 | source-driven-development | 實作前先對照官方文件驗證 |
| 建立 | doubt-driven-development | 以全新情境對每個不算瑣碎的決定做對抗式審查 |
| 建立 | context-engineering | 在對的時間提供對的情境 |
| 建立 | frontend-ui-engineering | 具備無障礙、達到正式環境品質的 UI |
| 建立 | api-and-interface-design | 契約清楚的穩定介面 |
| 驗證 | test-driven-development | 先寫失敗的測試，再讓它通過 |
| 驗證 | browser-testing-with-devtools | 用 Chrome DevTools MCP 進行執行期驗證 |
| 驗證 | debugging-and-error-recovery | 重現 → 定位 → 修復 → 防護 |
| 審查 | code-review-and-quality | 具品質關卡的五面向審查 |
| 審查 | code-simplification | 保持行為，同時減少不必要的複雜度 |
| 審查 | security-and-hardening | OWASP 防範、輸入驗證、最小權限 |
| 審查 | performance-optimization | 先量測，只最佳化真正重要的地方 |
| 審查 | accessibility-engineering | 依 WCAG 2.2 AA 稽核既有介面，並修正找到的違規 |
| 出貨 | git-workflow-and-versioning | 原子化 commit、乾淨的歷史 |
| 出貨 | ci-cd-and-automation | 對每個變更執行自動化品質關卡 |
| 出貨 | deprecation-and-migration | 移除舊系統，並安全地遷移使用者 |
| 出貨 | documentation-and-adrs | 記錄為什麼，而不只是做了什麼 |
| 出貨 | observability-and-instrumentation | 結構化日誌、RED 指標、追蹤、以症狀為基礎的告警 |
| 出貨 | shipping-and-launch | 上線前檢查清單、監控、rollback 計畫 |
