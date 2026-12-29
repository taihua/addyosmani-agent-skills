---
name: ci-cd-and-automation
description: 自動化 CI/CD pipeline 的設定。在設定或修改建置與部署 pipeline 時使用。當你需要自動化品質關卡、在 CI 中設定測試執行器，或建立部署策略時使用。
---

# CI/CD 與自動化（CI/CD and Automation）

## 概觀

自動化品質關卡，讓任何變更都必須通過測試、lint、型別檢查與建置才能到達正式環境。CI/CD 是其他所有 skill 的強制執行機制：它抓到人類與 agent 遺漏的東西，而且對每一個變更都一致地執行。

**向左移（Shift Left）：** 在 pipeline 中盡早抓出問題。在 lint 抓到的 bug 花幾分鐘；同一個 bug 在正式環境抓到要花好幾小時。把檢查往上游移：靜態分析在測試之前，測試在 staging 之前，staging 在正式環境之前。

**更快就是更安全：** 更小的批次與更頻繁的發布會降低風險，而不是提高。含 3 個變更的部署比含 30 個的更容易除錯。頻繁發布也能建立對發布流程本身的信心。

## 何時使用

- 為新專案設定 CI pipeline
- 新增或修改自動化檢查
- 設定部署 pipeline
- 變更應該觸發自動化驗證時
- 除錯 CI 失敗

## 品質關卡 Pipeline

每個變更在合併之前都要通過這些關卡：

```
開啟 Pull Request
    │
    ▼
  LINT 檢查          eslint、prettier
    ↓ 通過
  型別檢查           tsc --noEmit
    ↓ 通過
  單元測試           jest/vitest
    ↓ 通過
  建置               npm run build
    ↓ 通過
  整合測試           API/DB 測試
    ↓ 通過
  端到端（選用）     Playwright/Cypress
    ↓ 通過
  安全稽核           npm audit
    ↓ 通過
  BUNDLE 大小        bundlesize 檢查
    │
    ▼
  可以審查
```

**任何關卡都不能跳過。** 如果 lint 失敗，就修正 lint，不要停用規則。如果測試失敗，就修正程式碼，不要跳過測試。

## GitHub Actions 設定

### 基本 CI Pipeline

```yaml
# .github/workflows/ci.yml
name: CI

on:
  pull_request:
    branches: [main]
  push:
    branches: [main]

jobs:
  quality:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6

      - uses: actions/setup-node@v6
        with:
          node-version: '22'
          cache: 'npm'

      - name: Install dependencies
        run: npm ci

      - name: Lint
        run: npm run lint

      - name: Type check
        run: npx tsc --noEmit

      - name: Test
        run: npm test -- --coverage

      - name: Build
        run: npm run build

      - name: Security audit
        run: npm audit --audit-level=high
```

### 加上資料庫整合測試

```yaml
  integration:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:16
        env:
          POSTGRES_DB: testdb
          POSTGRES_USER: ci_user
          POSTGRES_PASSWORD: ${{ secrets.CI_DB_PASSWORD }}
        ports:
          - 5432:5432
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5

    steps:
      - uses: actions/checkout@v6
      - uses: actions/setup-node@v6
        with:
          node-version: '22'
          cache: 'npm'
      - run: npm ci
      - name: Run migrations
        run: npx prisma migrate deploy
        env:
          DATABASE_URL: postgresql://ci_user:${{ secrets.CI_DB_PASSWORD }}@localhost:5432/testdb
      - name: Integration tests
        run: npm run test:integration
        env:
          DATABASE_URL: postgresql://ci_user:${{ secrets.CI_DB_PASSWORD }}@localhost:5432/testdb
```

> **注意：** 即使是只供 CI 使用的測試資料庫，憑證也要使用 GitHub Secrets，而不是寫死的值。這能養成好習慣，也能避免測試憑證在其他情境中被意外重複使用。

### 端到端測試

```yaml
  e2e:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - uses: actions/setup-node@v6
        with:
          node-version: '22'
          cache: 'npm'
      - run: npm ci
      - name: Install Playwright
        run: npx playwright install --with-deps chromium
      - name: Build
        run: npm run build
      - name: Run E2E tests
        run: npx playwright test
      - uses: actions/upload-artifact@v6
        if: failure()
        with:
          name: playwright-report
          path: playwright-report/
```

## 把 CI 失敗回饋給 Agent

CI 搭配 AI agent 的威力在於回饋迴圈。當 CI 失敗時：

```
CI 失敗
    │
    ▼
複製失敗輸出
    │
    ▼
交給 agent：
「CI pipeline 失敗，錯誤如下：
[貼上具體錯誤]
修正問題，並在再次推送前於本機驗證。」
    │
    ▼
Agent 修正 → 推送 → CI 再次執行
```

**關鍵模式：**

```
Lint 失敗 → Agent 執行 `npm run lint -- --fix` 並提交
型別錯誤  → Agent 閱讀錯誤位置並修正型別
測試失敗  → Agent 遵循 debugging-and-error-recovery skill
建置錯誤  → Agent 檢查設定與依賴
```

## 部署策略

### 預覽部署

每個 PR 都有一個供手動測試的預覽部署：

```yaml
# 在 PR 上部署預覽（Vercel/Netlify 等）
deploy-preview:
  runs-on: ubuntu-latest
  if: github.event_name == 'pull_request'
  steps:
    - uses: actions/checkout@v6
    - name: Deploy preview
      run: npx vercel --token=${{ secrets.VERCEL_TOKEN }}
```

### Feature Flag

Feature flag 把部署與發布解耦。把未完成或有風險的功能部署在 flag 後面，你就能：

- **出貨程式碼而不啟用它。** 及早合併到 main，準備好時再啟用。
- **不重新部署就能 rollback。** 停用 flag，而不是還原程式碼。
- **以 canary 推出新功能。** 先為 1% 的使用者啟用，再 10%，再 100%。
- **執行 A/B 測試。** 比較有無該功能時的行為。

```typescript
// 簡單的 feature flag 模式
if (featureFlags.isEnabled('new-checkout-flow', { userId })) {
  return renderNewCheckout();
}
return renderLegacyCheckout();
```

**Flag 生命週期：** 建立 → 為測試啟用 → Canary → 完整推出 → 移除 flag 與無用程式碼。永遠存在的 flag 會變成技術債，所以建立時就要設定清理日期。

### 分階段推出

```
PR 合併到 main
    │
    ▼
  Staging 部署（自動）
    │ 手動驗證
    ▼
  正式環境部署（手動觸發，或在 staging 之後自動進行）
    │
    ▼
  監控錯誤（15 分鐘時間窗）
    │
    ├── 偵測到錯誤 → Rollback
    └── 乾淨 → 完成
```

### Rollback 計畫

每次部署都應該可逆：

```yaml
# 手動 rollback 工作流程
name: Rollback
on:
  workflow_dispatch:
    inputs:
      version:
        description: '要 rollback 到的版本'
        required: true

jobs:
  rollback:
    runs-on: ubuntu-latest
    steps:
      - name: Rollback deployment
        env:
          VERSION: ${{ inputs.version }}
          VERCEL_TOKEN: ${{ secrets.VERCEL_TOKEN }}
        run: |
          # 部署指定的前一個版本。透過 env 傳遞輸入，
          # 絕不要把它內插到腳本中（shell injection）。runner 沒有
          # 登入 Vercel，所以 CLI 需要明確提供 token。
          npx vercel rollback "$VERSION" --token "$VERCEL_TOKEN" --yes
```

## 環境管理

```
.env.example       → 已提交（給開發者的範本）
.env                → 不提交（本機開發）
.env.test           → 已提交（測試環境，沒有真實機密）
CI 機密             → 存放在 GitHub Secrets／vault
正式環境機密        → 存放在部署平台／vault
```

CI 絕不應該擁有正式環境的機密。CI 測試要使用另外的機密。

全新的 worktree 或 CI 簽出不會包含被 gitignore 的 fixture（`.env`、種子資料、產生的示範內容）。在品質關卡執行之前明確備妥它們，否則關卡驗證的環境就不是你以為的那個。

## CI 之外的自動化

### Dependabot / Renovate

```yaml
# .github/dependabot.yml
version: 2
updates:
  - package-ecosystem: npm
    directory: /
    schedule:
      interval: weekly
    open-pull-requests-limit: 5
```

### Build Cop 角色

指定一個人負責讓 CI 保持綠燈。當建置壞掉時，Build Cop 的工作是修正或還原，而不是由造成損壞的變更作者負責。這能避免大家都以為別人會修，而讓壞掉的建置不斷累積。

### PR 檢查

- **必要的審查：** 合併前至少 1 個核准
- **必要的狀態檢查：** 合併前 CI 必須通過
- **分支保護：** 不得對 main 強制推送
- **自動合併：** 如果所有檢查通過且已核准，就自動合併

## CI 最佳化

當 pipeline 超過 10 分鐘時，依影響大小順序套用這些策略：

```
CI pipeline 很慢？
├── 快取依賴
│   └── 用 setup-node 的 cache 選項（或 actions/cache）快取套件管理器的快取，而不是 node_modules
├── 平行執行 job
│   └── 把 lint、型別檢查、測試、建置拆成各自平行的 job
├── 只執行有變更的部分
│   └── 用路徑篩選跳過不相關的 job（例如只改文件的 PR 跳過端到端測試）
├── 使用 matrix 建置
│   └── 把測試套件分片到多個 runner
├── 最佳化測試套件
│   └── 從關鍵路徑移除緩慢的測試，改為排程執行
└── 使用更大的 runner
    └── 對 CPU 密集的建置使用 GitHub 代管的大型 runner 或自架 runner
```

**範例：快取與平行化**
```yaml
jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - uses: actions/setup-node@v6
        with: { node-version: '22', cache: 'npm' }
      - run: npm ci
      - run: npm run lint

  typecheck:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - uses: actions/setup-node@v6
        with: { node-version: '22', cache: 'npm' }
      - run: npm ci
      - run: npx tsc --noEmit

  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - uses: actions/setup-node@v6
        with: { node-version: '22', cache: 'npm' }
      - run: npm ci
      - run: npm test -- --coverage
```

## 常見的自我合理化

| 自我合理化 | 現實 |
|---|---|
| 「CI 太慢了」 | 最佳化 pipeline（見上方的 CI 最佳化），不要跳過它。5 分鐘的 pipeline 能避免好幾小時的除錯。 |
| 「這個變更很瑣碎，跳過 CI」 | 瑣碎的變更也會弄壞建置。反正瑣碎變更的 CI 也很快。 |
| 「這個測試不穩定，重跑就好」 | 不穩定的測試會掩蓋真正的 bug，也浪費大家的時間。修正不穩定的問題。 |
| 「我們之後再加 CI」 | 沒有 CI 的專案會累積損壞的狀態。第一天就設定好。 |
| 「手動測試就夠了」 | 手動測試無法擴展，也無法重複。能自動化的就自動化。 |

## 警訊

- 專案中沒有 CI pipeline
- 忽略 CI 失敗或讓它靜音
- 為了讓 pipeline 通過而在 CI 中停用測試
- 沒有 staging 驗證就部署到正式環境
- 沒有 rollback 機制
- 機密存放在程式碼或 CI 設定檔中（而不是機密管理工具）
- CI 時間很長卻沒有努力最佳化

## 驗證

設定或修改 CI 之後：

- [ ] 所有品質關卡都存在（lint、型別、測試、建置、稽核）
- [ ] Pipeline 在每個 PR 與推送到 main 時執行
- [ ] 失敗會阻擋合併（已設定分支保護）
- [ ] CI 結果會回饋到開發迴圈
- [ ] 機密存放在機密管理工具中，而不是程式碼中
- [ ] 部署有 rollback 機制
- [ ] 測試套件的 pipeline 在 10 分鐘內完成
