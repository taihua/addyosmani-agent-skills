---
name: frontend-ui-engineering
description: 打造達到正式環境品質、無障礙、響應式的使用者介面。在建立或修改介面與頁面、建立元件、實作版面、滿足 WCAG 無障礙要求、管理狀態，或輸出的外觀與感受需要達到正式環境品質、而不是像 AI 產生的時候使用。
---

# 前端 UI 工程（Frontend UI Engineering）

## 概觀

打造無障礙、高效能且視覺精緻、達到正式環境品質的使用者介面。目標是讓 UI 看起來像出自頂尖公司具設計意識的工程師之手，而不是由 AI 產生。這代表真正遵循設計系統、適當的無障礙、深思熟慮的互動模式，而且沒有千篇一律的「AI 美學」。

## 何時使用

- 建立新的 UI 元件或頁面
- 修改既有的使用者介面
- 實作響應式版面
- 加入互動性或狀態管理
- 修正視覺或 UX 問題

## 用專案既有的工具驗證

執行專案自己的測試、型別檢查或 lint 指令。不要只為了檢查你的工作就安裝框架、測試執行器或型別檢查器；如果專案沒有，就對照[驗證](#驗證)清單審查程式碼，並說明哪些項目無法執行。

## 元件架構

### 檔案結構

把與元件相關的一切放在一起：

```
src/components/
  TaskList/
    TaskList.tsx          # 元件實作
    TaskList.test.tsx     # 測試
    TaskList.stories.tsx  # Storybook story（如有使用）
    use-task-list.ts      # 自訂 hook（如果狀態複雜）
    types.ts              # 元件專屬型別（如有需要）
```

### 元件模式

**優先使用組合，而不是設定：**

```tsx
// 好：可組合
<Card>
  <CardHeader>
    <CardTitle>Tasks</CardTitle>
  </CardHeader>
  <CardBody>
    <TaskList tasks={tasks} />
  </CardBody>
</Card>

// 避免：過度設定
<Card
  title="Tasks"
  headerVariant="large"
  bodyPadding="md"
  content={<TaskList tasks={tasks} />}
/>
```

**保持元件聚焦：**

```tsx
// 好：只做一件事
export function TaskItem({ task, onToggle, onDelete }: TaskItemProps) {
  return (
    <li className="flex items-center gap-3 p-3">
      <Checkbox checked={task.done} onChange={() => onToggle(task.id)} />
      <span className={task.done ? 'line-through text-muted' : ''}>{task.title}</span>
      <Button variant="ghost" size="sm" onClick={() => onDelete(task.id)}>
        <TrashIcon />
      </Button>
    </li>
  );
}
```

**將資料擷取與呈現分離：**

```tsx
// 容器：處理資料
export function TaskListContainer() {
  const { tasks, isLoading, error, refetch, toggleTask, deleteTask } = useTasks();

  if (isLoading) return <TaskListSkeleton />;
  if (error) return <ErrorState message="Failed to load tasks" retry={refetch} />;
  if (tasks.length === 0) return <EmptyState message="No tasks yet" />;

  return <TaskList tasks={tasks} onToggle={toggleTask} onDelete={deleteTask} />;
}

// 呈現：處理渲染
export function TaskList({ tasks, onToggle, onDelete }: { tasks: Task[] } & Pick<TaskItemProps, 'onToggle' | 'onDelete'>) {
  return (
    <ul role="list" className="divide-y">
      {tasks.map(task => <TaskItem key={task.id} task={task} onToggle={onToggle} onDelete={onDelete} />)}
    </ul>
  );
}
```

## 狀態管理

**選擇可行的最簡單做法：**

```
區域狀態（useState）              → 元件專屬的 UI 狀態
提升的狀態                        → 在 2-3 個同層元件之間共用
Context                           → 主題、認證、語系（多讀少寫）
URL 狀態（searchParams）          → 篩選、分頁、可分享的 UI 狀態
伺服器狀態（React Query、SWR）    → 帶快取的遠端資料
全域 store（Zustand、Redux）      → 整個 app 共用的複雜客戶端狀態
```

**避免 prop drilling 超過 3 層。** 如果你把 prop 傳過不使用它們的元件，就引入 context 或重組元件樹。

## 遵循設計系統

### 以參考為導向的 UI 品質

當產品需要獨特的視覺方向時，在選擇版面之前先收集證據：

1. 搜尋可信的參考目錄，或使用產品團隊提供的參考。
2. 研究兩三個相關畫面。記錄關於階層、密度、導覽、控制項、響應式行為與互動狀態的決策。
3. 在實作之前，把那些決策整理成一份簡短的設計契約。指出畫面的工作、主要操作、必要狀態、響應式規則，以及要拒絕的模式。
4. 以產品自己的元件、token、內容與視覺語言，重建有用的結構。絕不要複製另一個產品的品牌、專有文字、圖像或完全相同的版面。

把參考當成證據，不是範本。如果沒有參考可用，就記錄假設，並對照產品既有的設計系統驗證結果。

### 避免 AI 美學

AI 產生的 UI 有可辨識的模式。全部都要避免：

| AI 預設 | 為什麼是問題 | 正式環境品質 |
|---|---|---|
| 什麼都用紫色／靛色 | 模型預設使用視覺上「安全」的色盤，讓每個 app 看起來都一樣 | 使用專案實際的色盤 |
| 過多漸層 | 漸層增加視覺雜訊，也與大多數設計系統衝突 | 符合設計系統的純色或細微漸層 |
| 什麼都是圓角（rounded-2xl） | 最大圓角傳達「友善」，卻忽略了真實設計中圓角半徑的階層 | 設計系統中一致的 border-radius |
| 千篇一律的 hero 區塊 | 由範本主導的版面，與實際內容或使用者需求毫無關聯 | 內容優先的版面 |
| Lorem ipsum 風格的文案 | 占位文字會隱藏真實內容才會揭露的版面問題（長度、換行、溢出） | 逼真的占位內容 |
| 到處都是過大的 padding | 處處同樣寬鬆的 padding 會毀掉視覺階層，也浪費螢幕空間 | 一致的間距級距 |
| 現成的卡片網格 | 一致的網格是忽略資訊優先順序與掃視模式的版面捷徑 | 以目的為導向的版面 |
| 大量陰影的設計 | 層層陰影增加的深度會與內容競爭，並拖慢低階裝置的渲染 | 除非設計系統指定，否則使用細微陰影或不用陰影 |

### 間距與版面

使用一致的間距級距。不要自己發明數值：

```css
/* 使用級距：以 0.25rem 遞增（或專案使用的任何級距） */
/* 好 */  padding: 1rem;      /* 16px */
/* 好 */  gap: 0.75rem;       /* 12px */
/* 不好 */   padding: 13px;      /* 不在任何級距上 */
/* 不好 */   margin-top: 2.3rem; /* 不在任何級距上 */
```

### 字體排印

尊重文字階層：

```
h1 → 頁面標題（每頁一個）
h2 → 區段標題
h3 → 子區段標題
body → 預設文字
small → 次要／輔助文字
```

不要跳過標題層級。不要把標題樣式用在非標題內容上。

### 色彩

- 使用語意化的色彩 token：`text-primary`、`bg-surface`、`border-default`，而不是原始的 hex 值
- 確保足夠的對比（一般文字 4.5:1，大型文字 3:1）
- 不要只靠顏色傳達資訊（也要使用圖示、文字或圖樣）

## 無障礙（WCAG 2.1 AA）

每個元件都必須符合這些標準：

對於選單、對話框、分頁標籤、listbox 與 combobox，請完全遵循 [WAI-ARIA APG 模式](https://www.w3.org/WAI/ARIA/apg/patterns/)。

### 鍵盤導覽

```tsx
// 每個互動元素都必須可以用鍵盤操作
<button onClick={handleClick}>Click me</button>        // ✓ 預設可取得焦點
<div onClick={handleClick}>Click me</div>               // ✗ 無法取得焦點
<div role="button" tabIndex={0} onClick={handleClick}    // ✓ 可行，但優先使用 <button>
     onKeyDown={e => {
       if (e.key === 'Enter') handleClick();
       if (e.key === ' ') e.preventDefault();
     }}
     onKeyUp={e => {
       if (e.key === ' ') handleClick();
     }}>
  Click me
</div>
```

### ARIA 標籤

```tsx
// 為沒有可見文字的互動元素加上標籤
<button aria-label="Close dialog"><XIcon /></button>

// 為表單輸入加上標籤
<label htmlFor="email">Email</label>
<input id="email" type="email" />

// 沒有可見標籤時，也可以使用 aria-label
<input aria-label="Search tasks" type="search" />
```

### 焦點管理

```tsx
// 內容改變時移動焦點
function Dialog({ isOpen, onClose }: DialogProps) {
  const closeRef = useRef<HTMLButtonElement>(null);

  useEffect(() => {
    if (isOpen) closeRef.current?.focus();
  }, [isOpen]);

  // 開啟時把焦點限制在對話框內
  return (
    <dialog open={isOpen}>
      <button ref={closeRef} onClick={onClose}>Close</button>
      {/* 對話框內容 */}
    </dialog>
  );
}
```

### 有意義的空狀態與錯誤狀態

```tsx
// 不要顯示空白畫面
function TaskList({ tasks, onCreateTask }: { tasks: Task[]; onCreateTask: () => void }) {
  if (tasks.length === 0) {
    return (
      <div role="status" className="text-center py-12">
        <TasksEmptyIcon className="mx-auto h-12 w-12 text-muted" />
        <h3 className="mt-2 text-sm font-medium">No tasks</h3>
        <p className="mt-1 text-sm text-muted">Get started by creating a new task.</p>
        <Button className="mt-4" onClick={onCreateTask}>Create Task</Button>
      </div>
    );
  }

  return <ul role="list">...</ul>;
}
```

## 響應式設計

先為行動裝置設計，再往外擴展：

```tsx
// Tailwind：行動優先的響應式
<div className="
  grid grid-cols-1      /* 行動裝置：單欄 */
  sm:grid-cols-2        /* 小螢幕：2 欄 */
  lg:grid-cols-3        /* 大螢幕：3 欄 */
  gap-4
">
```

在這些斷點測試：320px、768px、1024px、1440px。

## 載入與轉場

```tsx
// 骨架載入（內容不使用 spinner）
function TaskListSkeleton() {
  return (
    <div className="space-y-3" role="status" aria-busy="true" aria-label="Loading tasks">
      {Array.from({ length: 3 }).map((_, i) => (
        <div key={i} className="h-12 bg-muted animate-pulse rounded" />
      ))}
    </div>
  );
}

// 以樂觀更新提升感知速度
function useToggleTask() {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: toggleTask,
    onMutate: async (taskId) => {
      await queryClient.cancelQueries({ queryKey: ['tasks'] });
      const previous = queryClient.getQueryData(['tasks']);

      queryClient.setQueryData(['tasks'], (old: Task[]) =>
        old.map(t => t.id === taskId ? { ...t, done: !t.done } : t)
      );

      return { previous };
    },
    onError: (_err, _taskId, context) => {
      queryClient.setQueryData(['tasks'], context?.previous);
    },
    // 完成後重新擷取：onMutate 已取消所有進行中的擷取，
    // 而清單最終應該顯示伺服器的版本，而不是猜測值
    onSettled: () => queryClient.invalidateQueries({ queryKey: ['tasks'] }),
  });
}
```

## 另見

詳細的無障礙要求與測試工具，請見 `references/shared/accessibility-checklist.md`。

## 常見的自我合理化

| 自我合理化 | 現實 |
|---|---|
| 「無障礙是有了更好」 | 它是許多司法管轄區的法律要求，也是工程品質標準。 |
| 「我們之後再做響應式」 | 事後補上響應式設計，比一開始就做困難 3 倍。 |
| 「設計還沒定案，所以我先跳過樣式」 | 使用設計系統的預設值。沒有樣式的 UI 會給審查者不好的第一印象。 |
| 「這只是原型」 | 原型會變成正式環境的程式碼。把基礎打好。 |
| 「AI 美學目前還可以」 | 它傳達出低品質。從一開始就使用專案實際的設計系統。 |

## 警訊

- 超過 200 行的元件（把它們拆開）
- 行內樣式或任意的像素值
- 缺少錯誤狀態、載入狀態或空狀態
- 沒有做鍵盤導覽測試
- 以顏色作為狀態的唯一指示（只有紅／綠，沒有文字或圖示）
- 千篇一律的「AI 風格」（紫色漸層、過大的卡片、現成的版面）

## 驗證

建立 UI 之後，用專案自己的工具檢查你能檢查的部分，其餘對照這份清單審查。不要只為了驗證就新增依賴或安裝工具鏈；說明哪些檢查無法執行。

- [ ] 元件渲染時沒有主控台錯誤
- [ ] 所有互動元素都可以用鍵盤操作（用 Tab 走過整個頁面）
- [ ] 螢幕閱讀器能傳達頁面的內容與結構
- [ ] 響應式：在 320px、768px、1024px、1440px 都能運作
- [ ] 適用時，已處理載入、空、錯誤、成功與權限狀態
- [ ] 遵循專案的設計系統（間距、色彩、字體排印）
- [ ] 渲染結果通過最後一道 UI 專屬的完工關卡審查
- [ ] 開發者工具或 axe-core 中沒有無障礙警告
