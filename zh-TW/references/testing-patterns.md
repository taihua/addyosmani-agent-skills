# 測試模式參考（JavaScript/TypeScript）（Testing Patterns Reference）

JavaScript/TypeScript 測試模式的快速參考（Jest、React Testing Library、Supertest 與 Playwright），說明 `test-driven-development` skill 中的通用原則。這些原則（Arrange-Act-Assert、命名、mock 紀律、反模式）適用於任何生態系；這裡展示的語法與工具則是 JS/TS 專屬。在其他技術堆疊中，請以 repository 自己的測試框架與指令遵循相同原則。

## 目錄

- [測試結構（Arrange-Act-Assert）](#test-structure-arrange-act-assert)
- [測試命名慣例](#test-naming-conventions)
- [常見斷言](#common-assertions)
- [Mock 模式](#mocking-patterns)
- [React／元件測試](#reactcomponent-testing)
- [API／整合測試](#api--integration-testing)
- [端到端測試（Playwright）](#e2e-testing-playwright)
- [測試反模式](#test-anti-patterns)

<a id="test-structure-arrange-act-assert"></a>

## 測試結構（Arrange-Act-Assert）

```typescript
it('describes expected behavior', () => {
  // Arrange：設定測試資料與前置條件
  const input = { title: 'Test Task', priority: 'high' };

  // Act：執行受測的動作
  const result = createTask(input);

  // Assert：驗證結果
  expect(result.title).toBe('Test Task');
  expect(result.priority).toBe('high');
  expect(result.status).toBe('pending');
});
```

<a id="test-naming-conventions"></a>

## 測試命名慣例

```typescript
// 模式：[單元] [預期行為] [條件]
describe('TaskService.createTask', () => {
  it('creates a task with default pending status', () => {});
  it('throws ValidationError when title is empty', () => {});
  it('trims whitespace from title', () => {});
  it('generates a unique ID for each task', () => {});
});
```

<a id="common-assertions"></a>

## 常見斷言

```typescript
// 相等
expect(result).toBe(expected);           // 嚴格相等（===）
expect(result).toEqual(expected);        // 深度相等（物件／陣列）
expect(result).toStrictEqual(expected);  // 深度相等 + 型別相符

// 真假值
expect(result).toBeTruthy();
expect(result).toBeFalsy();
expect(result).toBeNull();
expect(result).toBeDefined();
expect(result).toBeUndefined();

// 數字
expect(result).toBeGreaterThan(5);
expect(result).toBeLessThanOrEqual(10);
expect(result).toBeCloseTo(0.3, 5);      // 浮點數

// 字串
expect(result).toMatch(/pattern/);
expect(result).toContain('substring');

// 陣列／物件
expect(array).toContain(item);
expect(array).toHaveLength(3);
expect(object).toHaveProperty('key', 'value');

// 錯誤
expect(() => fn()).toThrow();
expect(() => fn()).toThrow(ValidationError);
expect(() => fn()).toThrow('specific message');

// 非同步
await expect(asyncFn()).resolves.toBe(value);
await expect(asyncFn()).rejects.toThrow(Error);
```

<a id="mocking-patterns"></a>

## Mock 模式

### Mock 函式

```typescript
const mockFn = jest.fn();
mockFn.mockReturnValue(42);
mockFn.mockResolvedValue({ data: 'test' });
mockFn.mockImplementation((x) => x * 2);

expect(mockFn).toHaveBeenCalled();
expect(mockFn).toHaveBeenCalledWith('arg1', 'arg2');
expect(mockFn).toHaveBeenCalledTimes(3);
```

### Mock 模組

```typescript
// Mock 整個模組
jest.mock('./database', () => ({
  query: jest.fn().mockResolvedValue([{ id: 1, title: 'Test' }]),
}));

// Mock 特定的匯出
jest.mock('./utils', () => ({
  ...jest.requireActual('./utils'),
  generateId: jest.fn().mockReturnValue('test-id'),
}));
```

### 只在邊界使用 Mock

```
要 mock 這些：                 不要 mock 這些：
├── 資料庫呼叫                 ├── 內部工具函式
├── HTTP 請求                  ├── 業務邏輯
├── 檔案系統操作               ├── 資料轉換
├── 外部 API 呼叫              ├── 驗證函式
└── 時間／日期（需要時）       └── 純函式
```

<a id="reactcomponent-testing"></a>

## React／元件測試

```tsx
import { render, screen, fireEvent, waitFor } from '@testing-library/react';

describe('TaskForm', () => {
  it('submits the form with entered data', async () => {
    const onSubmit = jest.fn();
    render(<TaskForm onSubmit={onSubmit} />);

    // 以無障礙角色／標籤尋找元素（而不是 test ID）
    await screen.findByRole('textbox', { name: /title/i });
    fireEvent.change(screen.getByRole('textbox', { name: /title/i }), {
      target: { value: 'New Task' },
    });
    fireEvent.click(screen.getByRole('button', { name: /create/i }));

    await waitFor(() => {
      expect(onSubmit).toHaveBeenCalledWith({ title: 'New Task' });
    });
  });

  it('shows validation error for empty title', async () => {
    render(<TaskForm onSubmit={jest.fn()} />);

    fireEvent.click(screen.getByRole('button', { name: /create/i }));

    expect(await screen.findByText(/title is required/i)).toBeInTheDocument();
  });
});
```

<a id="api--integration-testing"></a>

## API／整合測試

```typescript
import request from 'supertest';
import { app } from '../src/app';

describe('POST /api/tasks', () => {
  it('creates a task and returns 201', async () => {
    const response = await request(app)
      .post('/api/tasks')
      .send({ title: 'Test Task' })
      .set('Authorization', `Bearer ${testToken}`)
      .expect(201);

    expect(response.body).toMatchObject({
      id: expect.any(String),
      title: 'Test Task',
      status: 'pending',
    });
  });

  it('returns 422 for invalid input', async () => {
    const response = await request(app)
      .post('/api/tasks')
      .send({ title: '' })
      .set('Authorization', `Bearer ${testToken}`)
      .expect(422);

    expect(response.body.error.code).toBe('VALIDATION_ERROR');
  });

  it('returns 401 without authentication', async () => {
    await request(app)
      .post('/api/tasks')
      .send({ title: 'Test' })
      .expect(401);
  });
});
```

<a id="e2e-testing-playwright"></a>

## 端到端測試（Playwright）

```typescript
import { test, expect } from '@playwright/test';

test('user can create and complete a task', async ({ page }) => {
  // 前往頁面並認證
  await page.goto('/');
  await page.getByRole('textbox', { name: /email/i }).fill('test@example.com');
  await page.getByLabel(/password/i).fill('testpass123');
  await page.getByRole('button', { name: /log in/i }).click();

  // 建立任務
  await page.getByRole('button', { name: /new task/i }).click();
  await page.getByRole('textbox', { name: /title/i }).fill('Buy groceries');
  await page.getByRole('button', { name: /create/i }).click();

  // 確認任務出現
  // listitem 不會從內容取得無障礙名稱，所以用文字篩選
  const task = page.getByRole('listitem').filter({ hasText: /buy groceries/i });
  await expect(task).toBeVisible();

  // 完成任務
  await task.getByRole('checkbox', { name: /complete buy groceries/i }).check();
  await expect(task).toHaveCSS('text-decoration-line', 'line-through');
});
```

<a id="test-anti-patterns"></a>

## 測試反模式

| 反模式 | 問題 | 更好的做法 |
|---|---|---|
| 測試實作細節 | 重構時就會壞掉 | 測試輸入／輸出 |
| 什麼都用 snapshot | 沒有人審查 snapshot 的 diff | 斷言具體的值 |
| 共用可變狀態 | 測試互相污染 | 每個測試各自 setup/teardown |
| 測試第三方程式碼 | 浪費時間，那不是你的 bug | Mock 邊界 |
| 跳過測試以通過 CI | 隱藏真正的 bug | 修正或刪除測試 |
| 永久使用 `test.skip` | 無用程式碼 | 移除或修正它 |
| 過於寬鬆的斷言 | 抓不到回歸 | 要具體 |
| 沒有處理非同步錯誤 | 錯誤被吞掉、假性通過 | 非同步測試一律使用 `await` |
