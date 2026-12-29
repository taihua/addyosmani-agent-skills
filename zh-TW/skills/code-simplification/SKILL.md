---
name: code-simplification
description: 為了清晰而簡化程式碼。在不改變行為的前提下，為提升清晰度而重構程式碼時使用。當程式碼能運作，卻比應有的更難閱讀、維護或擴充時使用。在審查累積了不必要複雜度的程式碼時使用。當被要求簡化、清理，或減少某個已能運作的函式或模組的巢狀層級時使用，即使程式碼是直接貼在對話中，而且其他東西都不需要改變。
---

# 程式碼簡化（Code Simplification）

> 靈感來自 [Claude Code Simplifier plugin](https://github.com/anthropics/claude-plugins-official/blob/main/plugins/code-simplifier/agents/code-simplifier.md)。這裡改編成不限模型、以流程驅動、適用於任何 AI 寫程式 agent 的 skill。

## 概觀

在保持完全相同行為的前提下，藉由減少複雜度來簡化程式碼。目標不是更少的行數，而是更容易閱讀、理解、修改與除錯的程式碼。每次簡化都必須通過一個簡單的測試：「團隊新成員理解它的速度，會比理解原本的版本更快嗎？」

## 何時使用

- 功能已可運作、測試也通過，但實作感覺比需要的更沉重
- 程式碼審查中標示了可讀性或複雜度問題
- 遇到深層巢狀的邏輯、很長的函式或不清楚的名稱
- 重構在時間壓力下寫成的程式碼
- 整合散落在各檔案中的相關邏輯
- 合併引入重複或不一致的變更之後

**何時不該使用：**

- 程式碼已經乾淨易讀：不要為簡化而簡化
- 你還不了解程式碼在做什麼：先理解再簡化
- 程式碼對效能至關重要，而「更簡單」的版本會慢得量測得出來
- 你即將完全重寫這個模組：簡化要丟掉的程式碼只是浪費力氣

## 五項原則

### 1. 完全保持行為

不要改變程式碼做的事，只改變它的表達方式。所有輸入、輸出、副作用、錯誤行為與邊界情況都必須保持相同。如果不確定某項簡化是否保持行為，就不要做。

```
每次變更之前都要問：
→ 對每個輸入都會產生相同的輸出嗎？
→ 會維持相同的錯誤行為嗎？
→ 會保持相同的副作用與順序嗎？
→ 所有既有測試不經修改仍然通過嗎？
```

### 2. 遵循專案慣例

簡化代表讓程式碼與程式碼庫更一致，而不是強加外部偏好。簡化之前：

```
1. 閱讀 CLAUDE.md／專案慣例
2. 研究鄰近的程式碼如何處理類似模式
3. 配合專案在以下方面的風格：
   - import 順序與模組系統
   - 函式宣告風格
   - 命名慣例
   - 錯誤處理模式
   - 型別標註的詳細程度
```

破壞專案一致性的簡化不是簡化，而是無謂的攪動。

### 3. 清晰優於聰明

當精簡的版本需要停下來思考才能讀懂時，明確的程式碼比精簡的程式碼更好。

```typescript
// 不清楚：密集的三元運算子鏈
const label = isNew ? 'New' : isUpdated ? 'Updated' : isArchived ? 'Archived' : 'Active';

// 清楚：易讀的對應
function getStatusLabel(item: Item): string {
  if (item.isNew) return 'New';
  if (item.isUpdated) return 'Updated';
  if (item.isArchived) return 'Archived';
  return 'Active';
}
```

```typescript
// 不清楚：帶有行內邏輯的 reduce
const result = items.reduce((acc, item) => ({
  ...acc,
  [item.id]: { ...acc[item.id], count: (acc[item.id]?.count ?? 0) + 1 }
}), {});

// 清楚：有名稱的中間步驟
const countById = new Map<string, number>();
for (const item of items) {
  countById.set(item.id, (countById.get(item.id) ?? 0) + 1);
}
```

### 4. 保持平衡

簡化有一種失敗模式：過度簡化。留意這些陷阱：

- **過度內嵌**：移除為概念命名的輔助函式，會讓呼叫處更難讀
- **合併不相關的邏輯**：把兩個簡單函式併成一個複雜函式，並沒有更簡單
- **移除「不必要的」抽象**：有些抽象是為了可擴充性或可測試性而存在，不是為了複雜
- **以行數為最佳化目標**：目標不是更少行數，而是更容易理解

### 5. 限定於變更範圍

預設簡化最近修改過的程式碼。除非明確要求擴大範圍，否則避免順手重構不相關的程式碼。沒有限定範圍的簡化會在 diff 中製造雜訊，並有非預期回歸的風險。

## 簡化流程

### 步驟 1：動手之前先理解（Chesterton 的柵欄）

在改變或移除任何東西之前，先理解它為什麼存在。這就是 Chesterton 的柵欄：如果你看到一道柵欄橫在路上，又不明白它為什麼在那裡，就不要拆掉它。先理解原因，再判斷那個原因是否仍然適用。

```
簡化之前，先回答：
- 這段程式碼的職責是什麼？
- 什麼呼叫它？它呼叫什麼？
- 邊界情況與錯誤路徑是什麼？
- 有定義預期行為的測試嗎？
- 為什麼會這樣寫？（效能？平台限制？歷史原因？）
- 查看 git blame：這段程式碼原本的情境是什麼？
```

如果答不出這些，你就還沒準備好簡化。先閱讀更多情境。

### 步驟 2：找出簡化的機會

掃描這些模式，每一個都是具體的訊號，而不是模糊的異味：

**結構複雜度：**

| 模式 | 訊號 | 簡化方式 |
|---------|--------|----------------|
| 深層巢狀（3 層以上） | 控制流程難以追蹤 | 把條件抽成 guard clause 或輔助函式 |
| 很長的函式（50 行以上） | 多重職責 | 拆成名稱具描述性的聚焦函式 |
| 巢狀三元運算子 | 需要在腦中維護堆疊才能解析 | 換成 if/else 鏈、switch 或查找物件 |
| 布林參數旗標 | `doThing(true, false, true)` | 換成 options 物件或分開的函式 |
| 重複的條件式 | 多處有相同的 `if` 檢查 | 抽成命名良好的判斷函式 |

**命名與可讀性：**

| 模式 | 訊號 | 簡化方式 |
|---------|--------|----------------|
| 籠統的名稱 | `data`、`result`、`temp`、`val`、`item` | 改名以描述內容：`userProfile`、`validationErrors` |
| 縮寫的名稱 | `usr`、`cfg`、`btn`、`evt` | 除非縮寫通用（`id`、`url`、`api`），否則使用完整單字 |
| 誤導的名稱 | 名為 `get` 卻也會改變狀態的函式 | 改名以反映實際行為 |
| 說明「做什麼」的註解 | `count++` 上方的 `// increment counter` | 刪除註解：程式碼已經夠清楚 |
| 說明「為什麼」的註解 | `// Retry because the API is flaky under load` | 保留：它們承載了程式碼無法表達的意圖 |

**冗餘：**

| 模式 | 訊號 | 簡化方式 |
|---------|--------|----------------|
| 重複的邏輯 | 多處有相同的 5 行以上 | 抽成共用函式 |
| 無用程式碼 | 無法到達的分支、未使用的變數、被註解掉的區塊 | 移除（在確認真的無用之後） |
| 不必要的抽象 | 沒有增加價值的包裝 | 把包裝內嵌，直接呼叫底層函式 |
| 過度設計的模式 | 工廠的工廠、只有一種策略的策略模式 | 換成簡單直接的做法 |
| 多餘的型別斷言 | 轉型成已經推斷出的型別 | 移除斷言 |

### 步驟 3：漸進地套用變更

一次做一項簡化。每次變更之後執行測試。**把重構變更與功能或 bug 修復變更分開提交。** 既重構又新增功能的 PR 是兩個 PR，把它們拆開。

```
對每項簡化：
1. 進行變更
2. 執行測試套件
3. 如果測試通過 → 提交（或繼續下一項簡化）
4. 如果測試失敗 → 還原並重新考慮
```

避免把多項簡化批次放進單一未經測試的變更。如果有東西壞掉，你需要知道是哪項簡化造成的。

**500 規則：** 如果重構會觸及超過 500 行，就投資在自動化（codemod、sed 腳本、AST 轉換），而不是手動變更。那種規模的手動編輯容易出錯，審查起來也令人疲憊。

### 步驟 4：驗證結果

完成所有簡化之後，退一步評估整體：

```
比較前後：
- 簡化後的版本真的更容易理解嗎？
- 你是否引入了與程式碼庫不一致的新模式？
- diff 是否乾淨、可審查？
- 隊友會核准這個變更嗎？
```

如果「簡化後」的版本更難理解或審查，就還原。不是每次簡化嘗試都會成功。

## 各語言指引

### TypeScript / JavaScript

```typescript
// 簡化：不必要的 async 包裝
// 之前
async function getUser(id: string): Promise<User> {
  return await userService.findById(id);
}
// 之後
function getUser(id: string): Promise<User> {
  return userService.findById(id);
}

// 簡化：冗長的條件賦值
// 之前
let displayName: string;
if (user.nickname) {
  displayName = user.nickname;
} else {
  displayName = user.fullName;
}
// 之後
const displayName = user.nickname || user.fullName;

// 簡化：手動建立陣列
// 之前
const activeUsers: User[] = [];
for (const user of users) {
  if (user.isActive) {
    activeUsers.push(user);
  }
}
// 之後
const activeUsers = users.filter((user) => user.isActive);

// 簡化：多餘的布林回傳
// 之前
function isValid(input: string): boolean {
  if (input.length > 0 && input.length < 100) {
    return true;
  }
  return false;
}
// 之後
function isValid(input: string): boolean {
  return input.length > 0 && input.length < 100;
}
```

### Python

```python
# 簡化：冗長的字典建立
# 之前
result = {}
for item in items:
    result[item.id] = item.name
# 之後
result = {item.id: item.name for item in items}

# 簡化：以提早回傳處理巢狀條件式
# 之前
def process(data):
    if data is not None:
        if data.is_valid():
            if data.has_permission():
                return do_work(data)
            else:
                raise PermissionError("No permission")
        else:
            raise ValueError("Invalid data")
    else:
        raise TypeError("Data is None")
# 之後
def process(data):
    if data is None:
        raise TypeError("Data is None")
    if not data.is_valid():
        raise ValueError("Invalid data")
    if not data.has_permission():
        raise PermissionError("No permission")
    return do_work(data)
```

### React / JSX

```tsx
// 簡化：冗長的條件渲染
// 之前
function UserBadge({ user }: Props) {
  if (user.isAdmin) {
    return <Badge variant="admin">Admin</Badge>;
  } else {
    return <Badge variant="default">User</Badge>;
  }
}
// 之後
function UserBadge({ user }: Props) {
  const variant = user.isAdmin ? 'admin' : 'default';
  const label = user.isAdmin ? 'Admin' : 'User';
  return <Badge variant={variant}>{label}</Badge>;
}

// 簡化：穿過中間元件的 prop drilling
// 之前：考慮 context 或組合是否能更好地解決。
// 這需要判斷：標示出來，不要自動重構。
```

## 常見的自我合理化

| 自我合理化 | 現實 |
|---|---|
| 「它能動，沒必要去碰」 | 能動但難讀的程式碼，壞掉時也會難修。現在簡化，能為未來每次變更節省時間。 |
| 「行數更少就一定更簡單」 | 1 行的巢狀三元運算子並不比 5 行的 if/else 簡單。簡單在於理解的速度，而不是行數。 |
| 「我順便快速簡化一下這段不相關的程式碼」 | 沒有限定範圍的簡化會製造嘈雜的 diff，並讓你原本無意更改的程式碼有回歸風險。保持專注。 |
| 「型別讓它能自我說明」 | 型別記錄的是結構，不是意圖。命名良好的函式對*為什麼*的說明，勝過型別簽章對*是什麼*的說明。 |
| 「這個抽象以後可能有用」 | 不要保留臆測性的抽象。如果現在沒用到，它就是沒有價值的複雜度。移除它，需要時再加回來。 |
| 「原作者一定有他的理由」 | 也許吧。查看 git blame，套用 Chesterton 的柵欄。但累積的複雜度往往沒有理由，只是在壓力下反覆修改的殘留。 |
| 「我在加這個功能時順便重構」 | 把重構與功能工作分開。混合的變更更難審查、還原，也更難在歷史中理解。 |

## 警訊

- 需要修改測試才能通過的簡化（你很可能改變了行為）
- 「簡化後」的程式碼比原本更長、更難追蹤
- 依你的偏好、而不是專案慣例來改名
- 因為「這樣程式碼更乾淨」而移除錯誤處理
- 簡化你沒有完全理解的程式碼
- 把許多簡化批次放進一個難以審查的大 commit
- 未經要求就重構目前任務範圍外的程式碼

## 驗證

完成一輪簡化之後：

- [ ] 所有既有測試不經修改就能通過
- [ ] 建置成功且沒有新的警告
- [ ] Linter／formatter 通過（沒有風格退步）
- [ ] 每項簡化都是可審查的漸進變更
- [ ] diff 乾淨，沒有混入不相關的變更
- [ ] 簡化後的程式碼遵循專案慣例（對照 CLAUDE.md 或同等文件檢查）
- [ ] 沒有移除或削弱任何錯誤處理
- [ ] 沒有留下無用程式碼（未使用的 import、無法到達的分支）
- [ ] 隊友或審查 agent 會認為這個變更是淨改善而核准
