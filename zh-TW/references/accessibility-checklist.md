# 無障礙檢查清單（Accessibility Checklist）

WCAG 2.2 AA 合規的快速參考。建立介面時使用 `frontend-ui-engineering`，稽核與修正介面時使用 `accessibility-engineering`。

## 目錄

- [必要檢查](#essential-checks)
- [常見 HTML 模式](#common-html-patterns)
- [測試工具](#testing-tools)
- [快速參考：ARIA Live Region](#quick-reference-aria-live-regions)
- [常見反模式](#common-anti-patterns)

<a id="essential-checks"></a>

## 必要檢查

### 鍵盤導覽
- [ ] 所有互動元素都可以用 Tab 鍵取得焦點
- [ ] 焦點順序遵循視覺／邏輯順序
- [ ] 焦點可見（取得焦點的元素有外框／焦點環）
- [ ] 自訂 widget 支援鍵盤（Enter 觸發、Escape 關閉）
- [ ] 沒有鍵盤陷阱（使用者總能用 Tab 離開元件）
- [ ] 頁面頂部有「跳至內容」連結，（至少）在取得鍵盤焦點時可見
- [ ] Modal 開啟時把焦點限制在內部，關閉時還原焦點

### 螢幕閱讀器
- [ ] 所有圖片都有 `alt` 文字（裝飾性圖片使用 `alt=""`）
- [ ] 所有表單輸入都有關聯的標籤（`<label>` 或 `aria-label`）
- [ ] 按鈕與連結有描述性文字（不是「點這裡」）
- [ ] 只有圖示的按鈕有 `aria-label`
- [ ] 頁面有一個 `<h1>`，而且標題沒有跳級
- [ ] 動態內容變更會被朗讀（`aria-live` 區域）
- [ ] 表格有帶 scope 的 `<th>` 標頭

### 視覺
- [ ] 一般文字對比 ≥ 4.5:1，大型文字 ≥ 3:1（至少 18pt / 24 CSS px，或粗體時 14pt / 約 18.67 CSS px）。不要把未達標的對比比例四捨五入到門檻。
- [ ] UI 元件對背景的對比 ≥ 3:1
- [ ] 顏色不是傳達資訊的唯一方式
- [ ] 文字可放大到 200% 而不破壞版面
- [ ] 沒有每秒閃爍超過 3 次的內容

### 表單
- [ ] 每個輸入都有可見的標籤
- [ ] 必填欄位有標示（不只靠顏色）
- [ ] 錯誤訊息具體，並與欄位關聯
- [ ] 錯誤狀態不只靠顏色呈現（圖示、文字、邊框）
- [ ] 表單送出錯誤有摘要，且可取得焦點
- [ ] 已知欄位使用 autocomplete（例如 `type="email" autocomplete="email"`）

### 內容
- [ ] 已宣告語言（`<html lang="en">`）
- [ ] 頁面有描述性的 `<title>`
- [ ] 連結與周圍文字有所區別（不只靠顏色）
- [ ] 觸控目標符合 24x24 CSS px（SC 2.5.8，AA），包含其間距與例外規則；44x44 CSS px 是加強的 AAA 目標（SC 2.5.5）
- [ ] 有意義的空狀態（不是空白畫面）

<a id="common-html-patterns"></a>

## 常見 HTML 模式

### 按鈕與連結

```html
<!-- 動作使用 <button> -->
<button onClick={handleDelete}>Delete Task</button>

<!-- 導覽使用 <a> -->
<a href="/tasks/123">View Task</a>

<!-- 絕不把 div/span 當按鈕 -->
<div onClick={handleDelete}>Delete</div>  <!-- 不好 -->
```

### 表單標籤

```html
<!-- 明確的標籤關聯 -->
<label for="email">Email address</label>
<input id="email" type="email" required />

<!-- 隱含的包覆 -->
<label>
  Email address
  <input type="email" required />
</label>

<!-- 隱藏的標籤（優先使用可見標籤） -->
<input type="search" aria-label="Search tasks" />
```

### ARIA 角色

```html
<!-- 導覽 -->
<nav aria-label="Main navigation">...</nav>
<nav aria-label="Footer links">...</nav>

<!-- 狀態訊息 -->
<div role="status" aria-live="polite">Task saved</div>

<!-- 警示訊息 -->
<div role="alert">Error: Title is required</div>

<!-- Modal 對話框 -->
<dialog aria-modal="true" aria-labelledby="dialog-title">
  <h2 id="dialog-title">Confirm Delete</h2>
  ...
</dialog>

<!-- 載入狀態 -->
<div role="status" aria-busy="true" aria-label="Loading tasks">
  <Spinner />
</div>
```

### 無障礙清單

```html
<ul role="list" aria-label="Tasks">
  <li>
    <input type="checkbox" id="task-1" aria-label="Complete: Buy groceries" />
    <label for="task-1">Buy groceries</label>
  </li>
</ul>
```

<a id="testing-tools"></a>

## 測試工具

```bash
# 自動化稽核（固定版本，讓瀏覽器驅動程式的行為可重現）
npx --yes @axe-core/cli@4.13.0 http://localhost:3000 --exit
npx --yes pa11y@9.1.1 http://localhost:3000

# 在瀏覽器中
# Chrome DevTools → Lighthouse → Accessibility
# Chrome DevTools → Elements → Accessibility tree

# 螢幕閱讀器測試
# macOS: VoiceOver (Cmd + F5)
# Windows: NVDA（免費）或 JAWS
# Linux: Orca
```

<a id="quick-reference-aria-live-regions"></a>

## 快速參考：ARIA Live Region

| 值 | 行為 | 用於 |
|-------|----------|---------|
| `aria-live="polite"` | 在下一次停頓時朗讀 | 狀態更新、已儲存的確認 |
| `aria-live="assertive"` | 立即朗讀 | 錯誤、有時效性的警示 |
| `role="status"` | 與 `polite` 相同 | 狀態訊息 |
| `role="alert"` | 與 `assertive` 相同 | 錯誤訊息 |

<a id="common-anti-patterns"></a>

## 常見反模式

| 反模式 | 問題 | 修正 |
|---|---|---|
| 用 `div` 當按鈕 | 無法取得焦點，不支援鍵盤 | 使用 `<button>` |
| 缺少 `alt` 文字 | 螢幕閱讀器看不到圖片 | 加上描述性的 `alt` |
| 只靠顏色的狀態 | 色盲使用者看不出來 | 加上圖示、文字或圖樣 |
| 自動播放媒體 | 令人迷失方向，無法停止 | 加上控制項，不要自動播放 |
| 沒有 ARIA 的自訂下拉選單 | 鍵盤／螢幕閱讀器無法使用 | 使用原生 `<select>` 或正確的 ARIA listbox |
| 移除焦點外框 | 使用者看不到自己在哪裡 | 為外框加上樣式，不要移除 |
| 空的連結／按鈕 | 只朗讀「連結」而沒有描述 | 加上文字或 `aria-label` |
| `tabindex > 0` | 破壞自然的 Tab 順序 | 只使用 `tabindex="0"` 或 `-1` |
