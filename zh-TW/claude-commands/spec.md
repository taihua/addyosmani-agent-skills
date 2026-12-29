---
description: 啟動 spec 驅動開發：在寫程式碼之前撰寫結構化的規格
disable-model-invocation: true
---

呼叫 agent-skills:spec-driven-development skill。

先檢查專案根目錄是否已有 SPEC.md，這決定適用哪個流程。

**新 spec**（沒有 SPEC.md，或請求與它描述的內容無關）：從了解使用者想建造什麼開始。針對以下內容提出釐清問題：
1. 目標與目標使用者
2. 核心功能與驗收條件
3. 技術堆疊的偏好與限制
4. 已知的邊界（一律要做、先詢問、絕不能做的事）

然後產生涵蓋全部六個核心領域的結構化 spec：目標、指令、專案結構、程式碼風格、測試策略與邊界。

如果請求把數個可獨立測試的能力綁在一起，先依該 skill 的階段 0 提出能力地圖（模組 id、依賴方向、建造順序）並取得核准，再依依賴順序為每個模組撰寫 spec。

把 spec 存成專案根目錄的 SPEC.md，並在繼續之前與使用者確認。

**Delta spec**（SPEC.md 已存在，而這次請求是對它描述內容的變更）：不要覆寫它，而是依該 skill 的「Spec 的演進」一節，寫一份只涵蓋該變更的 delta spec（例如 SPEC-<change-slug>.md），並在繼續之前與使用者確認。
