# Express 路由文檔

## 路由概覽

此應用程式使用 Express.js 框架，提供以下路由：

| 方法 | 路徑 | 描述 | 中間件 |
|------|------|------|--------|
| POST | `/callback` | LINE Bot webhook 端點 | `line.middleware(config)` |

## 詳細路由說明

### POST /callback

**描述：** LINE Bot 的主要 webhook 端點，用於接收來自 LINE 平台的所有事件通知。

**中間件：** `line.middleware(config)`
- 驗證 LINE Bot 請求的簽名
- 解析請求體為 JavaScript 物件
- 確保請求來自 LINE 平台

**請求處理流程：**

```javascript
app.post('/callback', line.middleware(config), (req, res) => {
  Promise
    .all(req.body.events.map(handleEvent))
    .then((result) => res.json(result))
    .catch((err) => {
      console.error(err);
      res.status(500).end();
    });
});
```

**步驟說明：**

1. **接收請求**：LINE 平台發送事件到 `/callback` 端點
2. **中間件處理**：`line.middleware(config)` 驗證請求
3. **事件映射**：將 `req.body.events` 中的每個事件傳遞給 `handleEvent` 函數
4. **並行處理**：使用 `Promise.all` 同時處理多個事件
5. **回應處理**：
   - 成功：回傳處理結果陣列
   - 失敗：記錄錯誤並回傳 HTTP 500

**請求格式：**

```json
{
  "events": [
    {
      "type": "message",
      "replyToken": "nHuyWiB7yP5Zw52FIkcQobQuGDXCTA",
      "source": {
        "userId": "U4af4980629...",
        "type": "user"
      },
      "timestamp": 1462629479859,
      "message": {
        "type": "text",
        "id": "325708",
        "text": "Hello, world"
      }
    }
  ],
  "destination": "U4af4980629..."
}
```

**回應格式：**

**成功回應 (200 OK)：**
```json
[
  {
    "status": "success"
  }
]
```

**錯誤回應 (500 Internal Server Error)：**
```json
{
  "error": "Internal Server Error"
}
```

## 中間件說明

### line.middleware(config)

**來源：** `@line/bot-sdk`

**功能：**
- 驗證 LINE Bot 請求的 X-Line-Signature 標頭
- 解析 JSON 請求體
- 將解析後的事件陣列放入 `req.body.events`

**配置參數：**
```javascript
const config = {
  channelAccessToken: process.env.CHANNEL_ACCESS_TOKEN,
  channelSecret: process.env.CHANNEL_SECRET,
};
```

**驗證流程：**
1. 檢查 `X-Line-Signature` 標頭是否存在
2. 使用 Channel Secret 計算請求體雜湊值
3. 比較計算結果與標頭值
4. 驗證失敗時回傳 401 Unauthorized

## 錯誤處理

### 全局錯誤處理

應用程式使用 Express 的錯誤處理機制：

```javascript
.catch((err) => {
  console.error(err);
  res.status(500).end();
});
```

**錯誤類型：**

1. **驗證錯誤**：LINE Bot 簽名驗證失敗
2. **處理錯誤**：事件處理過程中發生錯誤
3. **API 錯誤**：OpenAI API 調用失敗
4. **網路錯誤**：LINE Bot API 調用失敗

### 錯誤回應策略

- **客戶端錯誤 (4xx)**：由 LINE Bot SDK 中間件處理
- **伺服器錯誤 (5xx)**：由應用程式錯誤處理器處理
- **日誌記錄**：所有錯誤都會記錄到控制台

## 效能考量

### 並行處理

```javascript
Promise.all(req.body.events.map(handleEvent))
```

**優點：**
- 同時處理多個事件
- 提高回應速度
- 減少總處理時間

**注意事項：**
- 所有事件必須成功處理，否則整個請求失敗
- 建議監控並發數量，避免超過 API 限制

### 回應時間優化

1. **非阻塞處理**：使用 Promise 避免阻塞
2. **快速回應**：盡快回傳 HTTP 200 狀態
3. **異步處理**：事件處理在背景進行

## 安全考量

### 請求驗證

- **簽名驗證**：確保請求來自 LINE 平台
- **HTTPS 強制**：生產環境必須使用 HTTPS
- **來源檢查**：驗證請求來源 IP（可選）

### 資料保護

- **敏感資訊**：不在日誌中記錄敏感資料
- **錯誤訊息**：不向客戶端洩露內部錯誤詳情
- **API 金鑰**：使用環境變數儲存

## 監控和日誌

### 請求日誌

建議添加請求日誌中間件：

```javascript
app.use((req, res, next) => {
  console.log(`${new Date().toISOString()} - ${req.method} ${req.path}`);
  next();
});
```

### 回應時間監控

```javascript
app.use((req, res, next) => {
  const start = Date.now();
  res.on('finish', () => {
    const duration = Date.now() - start;
    console.log(`Request processed in ${duration}ms`);
  });
  next();
});
```

## 測試

### 單元測試範例

```javascript
const request = require('supertest');
const app = require('./app');

describe('POST /callback', () => {
  it('should handle valid LINE Bot event', async () => {
    const event = {
      type: 'message',
      message: { type: 'text', text: 'Hello' },
      replyToken: 'test-token'
    };
    
    const response = await request(app)
      .post('/callback')
      .send({ events: [event] })
      .expect(200);
      
    expect(response.body).toBeInstanceOf(Array);
  });
});
```

### 整合測試

```javascript
describe('LINE Bot Integration', () => {
  it('should process message and return response', async () => {
    // 模擬 LINE Bot 事件
    const mockEvent = {
      type: 'message',
      message: { type: 'text', text: '測試訊息' },
      replyToken: 'test-reply-token'
    };
    
    // 測試事件處理
    const result = await handleEvent(mockEvent);
    expect(result).toBeDefined();
  });
});
```

## 部署注意事項

### 環境變數

確保以下環境變數已正確設定：

```bash
CHANNEL_ACCESS_TOKEN=your_channel_access_token
CHANNEL_SECRET=your_channel_secret
OPENAI_API_KEY=your_openai_api_key
PORT=3000
```

### Webhook URL 設定

在 LINE Developers Console 中設定正確的 webhook URL：

```
https://your-domain.com/callback
```

### 健康檢查端點

建議添加健康檢查端點：

```javascript
app.get('/health', (req, res) => {
  res.json({ status: 'healthy', timestamp: new Date().toISOString() });
});
```

---

*此路由文檔最後更新於 2024 年*