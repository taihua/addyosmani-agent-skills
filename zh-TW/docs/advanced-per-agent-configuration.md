# 進階的各 agent 設定（Advanced per-agent configuration）

這個 repository 中的 skill 刻意保持可攜。每個 `SKILL.md` 的 frontmatter 都只使用 [Agent Skills 規格](https://agentskills.io)定義的欄位，所以同一個檔案能在 Claude Code、Cursor、Gemini CLI、Antigravity 與任何其他符合規格的客戶端上運作。

有好幾個 agent 也支援額外的執行期控制：模型路由、工具限制、回合上限、執行隔離。這些控制很有價值，但它們是廠商專屬的，不屬於共用、可攜的 frontmatter。這份文件說明每個 agent 支援哪些控制、它們該放在哪裡，以及如何以選擇加入的方式套用而不破壞可攜性。

這是各 agent 設定的權威參考，並取代先前在頂層 `SKILL.md` frontmatter 加入廠商欄位的做法。`kind`、`model`、`temperature`、`max_turns`、`tools` 與 `context` 等欄位不得出現在 skill 的頂層。如下所述，它們屬於 `metadata` 底下，或獨立的各 agent 轉接檔案。

## 原則

1. **保持 `SKILL.md` 可攜。** Agent Skills 規格把頂層 frontmatter 保留給 `name`、`description`、`license`、`compatibility`、`metadata` 與實驗性的 `allowed-tools`。廠商或客戶端專屬的屬性屬於 `metadata` 底下，不屬於頂層。
2. **不保證未知的頂層欄位會被忽略。** 許多解析器只讀取 `name` 與 `description`，並默默丟棄其餘部分，但嚴格符合規格的驗證器或客戶端可能標示或拒絕無法辨識的頂層鍵。把廠商欄位放在 `metadata` 底下，能讓檔案在各處都符合規格。
3. **選擇加入，而不是全域套用。** 執行期控制應該由使用者為自己的 agent 與工作流程加入，而不是寫死在 repository 每個 skill 中的預設值。
4. **優先使用產生，而不是手動編輯。** 當設定是重複而機械化的，就從單一事實來源產生，而不是手動維護多份副本。見[以腳本自動化](#automating-with-scripts)。

## 廠商欄位該放在哪裡

| 欄位類型 | 範例 | 正確的位置 |
|---|---|---|
| 規格欄位 | `name`、`description`、`license`、`compatibility` | `SKILL.md` 的頂層 frontmatter |
| 廠商 metadata | 模型提示、路由標籤 | `SKILL.md` 中的 `metadata` 鍵底下 |
| 執行期協調 | subagent 定義、回合上限、工具 allowlist | 獨立的各 agent 轉接檔案（見下方各 agent） |

## Claude Code

Claude Code 讀取 `name` 與 `description` 進行發現。自訂指令與 skill 共用相同的 frontmatter，所以以下的 `context` 與 `allowed-tools` 欄位，在 `.claude/commands/*.md` 與 `.claude/skills/*/SKILL.md` 中都能運作。

- **`context: fork`** 在隔離的 subagent 情境中執行指令或 skill，而不是在目前的對話中。這提供情境隔離、從乾淨狀態可重複執行、執行 token 花在 fork 而不是主 session，以及更乾淨的交接（只有結果會浮現回來）。選用的 **`agent`** 欄位選擇由哪種 subagent 類型執行 fork（例如 `agent: Plan`）；預設是 `general-purpose`。
- **`allowed-tools`** 會預先核准工具；它不會限制工具。列出的工具在呼叫該指令或 skill 的回合中執行時不會跳出權限提示，而且授權會在你的下一則訊息時清除。工具池中不會移除任何東西。
- **`disallowed-tools`** 才是真正進行限制的欄位：在 skill 啟用期間，它會從可用工具池中移除列出的工具，這正是審查或稽核等被動階段最小權限所需要的。這項限制同樣在你的下一則訊息時清除。注意它是 Claude Code 的欄位，不是規格的六個欄位之一，所以應放在本機副本或轉接檔案中；放在已發布的 `SKILL.md` 中，會因非預期的鍵錯誤而無法通過打包。

這些是 Claude Code 的慣例。讓共用、已發布的 `SKILL.md` 只使用規格欄位；改在你自己的本機指令或 skill 副本中套用這些執行期控制。

## Gemini CLI 與 Antigravity

Gemini CLI 與 Antigravity 以相同方式發現 skill：它們比對 `name` 與 `description`，再視需要載入完整 skill。執行期協調位於獨立的資源中，而不在 skill 的 frontmatter。

- **Subagent 定義**位於 `.gemini/agents/*.md`，與 skill 不同。它們的 schema 要求 `name` 與 `description`，並接受 `kind`（`local` 或 `remote`）、`model`、`temperature`、`max_turns` 與 `tools`。注意這是 subagent 的 schema，不是 skill 的 schema：兩者不應合併成一個 `SKILL.md`。
- **模型路由**可以把較輕的任務（格式化、文件、git 操作）送到較快的模型，並把較強的模型保留給認知要求高的工作（除錯、安全稽核、介面設計）。
- **工具限制**對每個 subagent 強制執行最小權限，也會從提示中削減未使用的工具 schema。
- **回合上限**（`max_turns`）限制執行，避免失控的修正迴圈。

### 模型指引

Google 建議對 Gemini 3.x 模型省略 `temperature`，改用 `thinking_level`。不要在導向 3.x 模型的 skill 或 subagent 上寫死 `temperature`，並隨模型演進重新檢視這項指引。`thinking_level` 是模型設定，不是 subagent 欄位：在 Gemini CLI 的模型設定中設定它，而不是在 agent 檔案中。

```yaml
# .gemini/agents/security-auditor.md
---
name: security-auditor
description: 找出程式碼中的安全漏洞。
kind: local
model: gemini-3-pro   # 3.x 模型不設定 temperature
tools: [read_file, grep_search]
max_turns: 10
---
```

<a id="automating-with-scripts"></a>

## 以腳本自動化

手動在每個 skill 中維護各 agent 的 metadata 既重複又容易不同步，也很容易出錯。更好的做法是保留單一事實來源，並產生各 agent 專屬的輸出：

- 產生器讀取每個 skill 的設定對應（每個 skill 在特定 agent 上應使用哪個模型、工具 allowlist、回合上限與隔離方式）。
- 對 metadata 類型的欄位，它把欄位注入每個 `SKILL.md` 的 `metadata` 鍵底下，讓檔案維持符合規格。
- 對協調類型的欄位，它輸出 agent 預期的獨立轉接檔案，例如 `.gemini/agents/*.md` subagent 定義，而不動到 `SKILL.md`。

產生的方式也讓工具能驗證**語意，而不只是形狀**：確認模型名稱是已知的模型、工具名稱是真實的工具、`max_turns` 是正整數，以及 `temperature`（在仍適用之處）是範圍內的有效數字。只檢查形狀，會讓 `parseInt("1.5")` 或 `parseFloat("0.2oops")` 這類無效值溜過去。

## 狀態

這份文件彙整了 [#272](https://github.com/addyosmani/agent-skills/pull/272)、[#36](https://github.com/addyosmani/agent-skills/pull/36) 與 [#35](https://github.com/addyosmani/agent-skills/issues/35) 的討論，它們全都已關閉，改採這個做法。它是各 agent 設定的唯一參考：在保持共用 skill 可攜的同時，把每個 agent 提供的進階控制記錄為選擇加入的項目。上述以腳本進行的自動化是提案，在任何實作之前仍待達成共識。
