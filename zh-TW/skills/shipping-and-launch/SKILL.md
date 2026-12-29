---
name: shipping-and-launch
description: 為正式環境上線做準備。在準備部署到正式環境，或詢問出貨前需要具備什麼時使用。當你需要上線前檢查清單、設定監控、規劃分階段推出，或需要 rollback 策略時使用。
---

# 出貨與上線（Shipping and Launch）

## 概觀

有信心地出貨。目標不只是部署，而是安全地部署：監控已到位、rollback 計畫已備妥，並清楚了解成功是什麼樣子。每次上線都應該可逆、可觀測且漸進。

## 何時使用

- 首次把功能部署到正式環境
- 對使用者發布重大變更
- 遷移資料或基礎設施
- 開放 beta 或搶先體驗計畫
- 任何帶有風險的部署（也就是全部）

## 上線前檢查清單

### 程式碼品質

- [ ] 所有測試通過（單元、整合、端到端）
- [ ] 建置成功且沒有警告
- [ ] Lint 與型別檢查通過
- [ ] 程式碼已審查並核准
- [ ] 沒有應在上線前解決的 TODO 註解
- [ ] 正式環境程式碼中沒有 `console.log` 除錯敘述
- [ ] 錯誤處理涵蓋預期的失敗模式

### 安全

- [ ] 程式碼或版本控制中沒有機密
- [ ] 生態系的依賴稽核（`npm audit`、`pip-audit`、`cargo audit`……）顯示沒有 critical 或 high 漏洞
- [ ] 所有面向使用者的 endpoint 都有輸入驗證
- [ ] 認證與授權檢查已到位
- [ ] 已設定安全標頭（CSP、HSTS 等）
- [ ] 認證 endpoint 有速率限制
- [ ] CORS 設定為特定來源（不是萬用字元）

### 效能

- [ ] Core Web Vitals 在「良好」門檻內
- [ ] 關鍵路徑中沒有 N+1 查詢
- [ ] 圖片已最佳化（壓縮、響應式尺寸、延遲載入）
- [ ] Bundle 大小在預算內
- [ ] 資料庫查詢有適當的索引
- [ ] 已為靜態資源與重複查詢設定快取

### 無障礙

- [ ] 所有互動元素都可以用鍵盤導覽
- [ ] 螢幕閱讀器能傳達頁面內容與結構
- [ ] 色彩對比符合 WCAG 2.1 AA（文字 4.5:1）
- [ ] modal 與動態內容的焦點管理正確
- [ ] 錯誤訊息具描述性，並與表單欄位關聯
- [ ] axe-core 或 Lighthouse 中沒有無障礙警告

### 基礎設施

- [ ] 已在正式環境設定環境變數
- [ ] 已套用資料庫遷移（或已準備好套用）
- [ ] 已設定 DNS 與 SSL
- [ ] 已為靜態資源設定 CDN
- [ ] 已設定日誌與錯誤回報
- [ ] 健康檢查 endpoint 存在且有回應

### 文件

- [ ] README 已更新任何新的設定需求
- [ ] API 文件是最新的
- [ ] 已為任何架構決策撰寫 ADR
- [ ] Changelog 已更新
- [ ] 面向使用者的文件已更新（如適用）

## Feature Flag 策略

在 feature flag 後面出貨，把部署與發布解耦：

```typescript
// 檢查 feature flag
const flags = await getFeatureFlags(userId);

if (flags.taskSharing) {
  // 新功能：任務分享
  return <TaskSharingPanel task={task} />;
}

// 預設：既有行為
return null;
```

**Feature flag 生命週期：**

```
1. 以 flag 關閉部署        → 程式碼在正式環境中，但未啟用
2. 為團隊／beta 啟用       → 在正式環境中進行內部測試
3. 逐步推出                → 5% → 25% → 50% → 100% 的使用者
4. 在每個階段監控          → 留意錯誤率、效能、使用者回饋
5. 清理                    → 完整推出後移除 flag 與無用的程式碼路徑
```

**規則：**
- 每個 feature flag 都有負責人與到期日
- 在完整推出後 2 週內清理 flag
- 不要巢狀使用 feature flag（會產生指數級的組合）
- 在 CI 中測試 flag 的兩種狀態（開與關）

## 分階段推出

### 推出順序

```
1. 部署到 staging
   └── 在 staging 環境執行完整測試套件
   └── 手動對關鍵流程做煙霧測試

2. 部署到正式環境（feature flag 關閉）
   └── 確認部署成功（健康檢查）
   └── 查看錯誤監控（沒有新錯誤）

3. 為團隊啟用（對內部使用者開啟 flag）
   └── 團隊在正式環境中使用該功能
   └── 24 小時監控期

4. Canary 推出（對 5% 使用者開啟 flag）
   └── 監控錯誤率、延遲、使用者行為
   └── 比較指標：canary 與基準
   └── 24-48 小時監控期
   └── 只有所有門檻都通過才前進（見下表）

5. 逐步增加（25% -> 50% -> 100%）
   └── 每一步都做同樣的監控
   └── 任何時候都能退回前一個百分比

6. 完整推出（對所有使用者開啟 flag）
   └── 監控 1 週
   └── 清理 feature flag
```

### 推出決策門檻

在每個階段用這些門檻決定要前進、暫停，還是 rollback：

| 指標 | 前進（綠） | 暫停並調查（黃） | Rollback（紅） |
|--------|-----------------|-------------------------------|-----------------|
| 錯誤率 | 在基準的 10% 以內 | 高於基準 10-100% | >2 倍基準 |
| P95 延遲 | 在基準的 20% 以內 | 高於基準 20-50% | 高於基準 >50% |
| 客戶端 JS 錯誤 | 沒有新的錯誤類型 | 新錯誤出現在 <0.1% 的 session | 新錯誤出現在 >0.1% 的 session |
| 業務指標 | 持平或正向 | 下降 <5%（可能是雜訊） | 下降 >5% |

### 何時 Rollback

出現以下情況就立即 rollback：
- 錯誤率增加超過基準的 2 倍
- P95 延遲增加超過 50%
- 使用者回報的問題暴增
- 偵測到資料完整性問題
- 發現安全漏洞

## 監控與可觀測性

### 要監控什麼

```
應用程式指標：
├── 錯誤率（總計與各 endpoint）
├── 回應時間（p50、p95、p99）
├── 請求量
├── 活躍使用者
└── 關鍵業務指標（轉換、互動）

基礎設施指標：
├── CPU 與記憶體使用率
├── 資料庫連線池使用量
├── 磁碟空間
├── 網路延遲
└── 佇列深度（如適用）

客戶端指標：
├── Core Web Vitals（LCP、INP、CLS）
├── JavaScript 錯誤
├── 從客戶端角度看到的 API 錯誤率
└── 頁面載入時間
```

### 錯誤回報

```typescript
// 設定帶有回報功能的 error boundary
class ErrorBoundary extends React.Component<React.PropsWithChildren> {
  state = { hasError: false };

  static getDerivedStateFromError() {
    return { hasError: true };
  }

  componentDidCatch(error: Error, info: React.ErrorInfo) {
    // 回報到錯誤追蹤服務
    reportError(error, {
      componentStack: info.componentStack,
      userId: getCurrentUser()?.id,
      page: window.location.pathname,
    });
  }

  render() {
    if (this.state.hasError) {
      return <ErrorFallback onRetry={() => this.setState({ hasError: false })} />;
    }
    return this.props.children;
  }
}

// 伺服器端錯誤回報
app.use((err: Error & { status?: number }, req: Request, res: Response, next: NextFunction) => {
  if (err.status && err.status >= 400 && err.status < 500) return res.status(err.status).json({ error: { code: 'CLIENT_ERROR', message: err.message } });

  reportError(err, {
    method: req.method,
    url: req.url,
    userId: req.user?.id,
  });

  // 不要向使用者暴露內部細節
  res.status(500).json({
    error: { code: 'INTERNAL_ERROR', message: 'Something went wrong' },
  });
});
```

### 上線後驗證

上線後的第一個小時內：

```
1. 確認健康 endpoint 回傳 200
2. 查看錯誤監控 dashboard（沒有新的錯誤類型）
3. 查看延遲 dashboard（沒有退步）
4. 手動測試關鍵使用者流程
5. 確認日誌正常流入且可讀
6. 確認 rollback 機制有效（可以的話做一次演練）
```

## 錯誤預算發布關卡

服務的錯誤預算（error budget），也就是 SLO 允許失敗的請求或時間比例，決定了現在出貨是否安全。把它當成客觀的關卡，而不是談判：

```
剩餘預算 > 20%  →  正常出貨；密切監控
剩餘預算 0–20%  →  只能緩慢推出；不做高風險變更
預算耗盡        →  凍結功能工作；完全專注於可靠性
預算重置        →  恢復正常節奏；把讓它恢復的修正固定下來
```

canary 期間的高消耗速率（burn rate，消耗預算的速度高於基準步調）是上方推出門檻表中的**暫停**訊號，與錯誤率升高同等對待。

## Rollback 策略

每次部署在發生之前都需要 rollback 計畫：

```markdown
## [功能／版本] 的 Rollback 計畫

### 觸發條件
- 錯誤率 > 2 倍基準
- P95 延遲 > [X]ms
- 使用者回報 [特定問題]

### Rollback 步驟
1. 停用 feature flag（如適用）
   或
1. 部署前一個版本：`git revert <commit> && git push`
2. 驗證 rollback：健康檢查、錯誤監控
3. 溝通：通知團隊已 rollback

### 資料庫考量
- 遷移 [X] 有對應的 rollback：<已驗證的指令或 runbook 連結>
- 新功能寫入的資料：[保留／清理]

### Rollback 所需時間
- Feature flag：< 1 分鐘
- 重新部署前一個版本：< 5 分鐘
- 資料庫 rollback：< 15 分鐘
```
## 另見

- 每個變更在這份檢查清單之前都必須通過的專案層級完成的定義，請見 `references/shared/definition-of-done.md`
- 上線前的安全檢查，請見 `references/shared/security-checklist.md`
- 上線前的效能檢查清單，請見 `references/shared/performance-checklist.md`
- 上線前的無障礙驗證，請見 `references/shared/accessibility-checklist.md`
- 告警規則與綁定 SLO 的門檻，請見 `observability-and-instrumentation`

## 常見的自我合理化

| 自我合理化 | 現實 |
|---|---|
| 「在 staging 可以動，在正式環境就可以動」 | 正式環境有不同的資料、流量模式與邊界情況。部署後要監控。 |
| 「這個不需要 feature flag」 | 每個功能都能從緊急開關受益。即使是「簡單」的變更也可能弄壞東西。 |
| 「監控是額外負擔」 | 沒有監控，就代表你是從使用者抱怨、而不是 dashboard 發現問題。 |
| 「我們之後再加監控」 | 上線前就加上。看不到的東西無法除錯。 |
| 「rollback 就是承認失敗」 | rollback 是負責任的工程。出貨壞掉的功能才是失敗。 |
| 「錯誤率看起來沒問題，繼續出貨吧」 | 檢查消耗速率，而不只是目前的錯誤率。即使個別門檻都是綠燈，消耗預算比基準快仍是暫停訊號。 |

## 警訊

- 沒有 rollback 計畫就部署
- 正式環境沒有監控或錯誤回報
- 大爆炸式發布（一次全上，沒有分階段）
- 沒有到期日或負責人的 feature flag
- 部署後第一個小時沒人監控
- 正式環境設定靠記憶而不是程式碼完成
- 「現在是星期五下午，出貨吧」
- 錯誤預算已耗盡，功能工作卻照常繼續

## 驗證

部署之前：

- [ ] 上線前檢查清單已完成（所有章節都是綠燈）
- [ ] 已設定 feature flag（如適用）
- [ ] 已記錄 rollback 計畫
- [ ] 已設定監控 dashboard
- [ ] 已通知團隊即將部署

部署之後：

- [ ] 健康檢查回傳 200
- [ ] 錯誤率正常
- [ ] 延遲正常
- [ ] 關鍵使用者流程可運作
- [ ] 日誌正常流入
- [ ] rollback 已測試或確認備妥

對每個已出貨的服務：

- [ ] 錯誤預算政策已到位：知道預算降到 20% 以下與耗盡時該採取什麼行動
