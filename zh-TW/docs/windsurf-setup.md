# 在 Windsurf 使用 agent-skills（Using agent-skills with Windsurf）

## 設定

### 專案規則

Windsurf 使用 `.windsurfrules` 存放專案專屬的 agent 指示：

```bash
# 用你最重要的 skill 建立合併的規則檔
cat /path/to/agent-skills/skills/test-driven-development/SKILL.md > .windsurfrules
printf '\n---\n\n' >> .windsurfrules
cat /path/to/agent-skills/skills/incremental-implementation/SKILL.md >> .windsurfrules
printf '\n---\n\n' >> .windsurfrules
cat /path/to/agent-skills/skills/code-review-and-quality/SKILL.md >> .windsurfrules
```

### 全域規則

想在所有專案使用的 skill，可加到 Windsurf 的全域規則：

1. 開啟 Windsurf → Settings → AI → Global Rules
2. 貼上你最常用的 skill 內容

## 建議設定

讓 `.windsurfrules` 聚焦在 2-3 個必要的 skill，以維持在情境限制內：

```
# .windsurfrules
# 這個專案必要的 agent-skills

[貼上 test-driven-development 的 SKILL.md]

---

[貼上 incremental-implementation 的 SKILL.md]

---

[貼上 code-review-and-quality 的 SKILL.md]
```

## 使用提示

1. **有所選擇**：Windsurf 的情境有限。選擇能處理你最大品質缺口的 skill。
2. **在對話中引用**：處理特定階段時，把額外的 skill 內容貼到聊天中（例如建立認證時貼上 `security-and-hardening`）。
3. **把 references 當成檢查清單**：貼上 `references/security-checklist.md`，並請 Windsurf 逐項驗證。
