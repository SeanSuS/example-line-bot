# LINE Bot AI 助理 API 文檔

## 概述

這是一個基於 Express.js 的 LINE Bot 應用程式，整合了 OpenAI GPT-3.5-turbo 模型，提供智能對話功能。該應用程式可以接收 LINE 用戶的訊息，並使用 AI 助理進行回應。

## 技術棧

- **Node.js** - 運行時環境
- **Express.js** - Web 框架
- **LINE Bot SDK** - LINE Bot 開發套件
- **OpenAI API** - AI 對話功能
- **dotenv** - 環境變數管理

## 專案結構

```
/workspace
├── app.js              # 主要應用程式檔案
├── package.json        # 專案依賴和腳本
├── Dockerfile         # Docker 容器配置
├── fly.toml           # Fly.io 部署配置
└── pnpm-lock.yaml     # 依賴鎖定檔案
```

## 環境變數配置

在運行應用程式之前，需要設定以下環境變數：

```bash
# LINE Bot 配置
CHANNEL_ACCESS_TOKEN=your_line_channel_access_token
CHANNEL_SECRET=your_line_channel_secret

# OpenAI 配置
OPENAI_API_KEY=your_openai_api_key

# 伺服器配置（可選）
PORT=3000
```

## API 端點

### POST /callback

LINE Bot 的 webhook 端點，用於接收 LINE 平台的事件通知。

**請求格式：**
- Content-Type: `application/json`
- 請求體：LINE Bot 事件陣列

**回應格式：**
- Content-Type: `application/json`
- 回應體：處理結果陣列

**範例請求：**
```json
{
  "events": [
    {
      "type": "message",
      "replyToken": "reply_token_here",
      "source": {
        "userId": "user_id_here",
        "type": "user"
      },
      "timestamp": 1234567890123,
      "message": {
        "type": "text",
        "text": "你好，AI 助理！"
      }
    }
  ]
}
```

**範例回應：**
```json
[
  {
    "status": "success"
  }
]
```

## 核心函數

### handleEvent(event)

處理 LINE Bot 事件的異步函數。

**參數：**
- `event` (Object): LINE Bot 事件物件

**功能：**
1. 檢查事件類型是否為文字訊息
2. 調用 OpenAI API 生成回應
3. 使用 LINE Bot SDK 回覆訊息

**範例：**
```javascript
const event = {
  type: 'message',
  message: {
    type: 'text',
    text: '你好'
  },
  replyToken: 'reply_token_here'
};

await handleEvent(event);
```

## 配置物件

### LINE Bot 配置

```javascript
const config = {
  channelAccessToken: process.env.CHANNEL_ACCESS_TOKEN,
  channelSecret: process.env.CHANNEL_SECRET,
};
```

### OpenAI 配置

```javascript
const configuration = new Configuration({
  apiKey: process.env.OPENAI_API_KEY,
});
```

## 使用範例

### 1. 本地開發

```bash
# 安裝依賴
npm install

# 設定環境變數
cp .env.example .env
# 編輯 .env 檔案，填入必要的 API 金鑰

# 啟動開發伺服器
npm start
```

### 2. Docker 部署

```bash
# 建構 Docker 映像
docker build -t line-bot-ai .

# 運行容器
docker run -p 3000:3000 \
  -e CHANNEL_ACCESS_TOKEN=your_token \
  -e CHANNEL_SECRET=your_secret \
  -e OPENAI_API_KEY=your_key \
  line-bot-ai
```

### 3. Fly.io 部署

```bash
# 安裝 Fly CLI
curl -L https://fly.io/install.sh | sh

# 登入 Fly.io
fly auth login

# 部署應用程式
fly deploy
```

## LINE Bot 設定

### 1. 建立 LINE Bot 頻道

1. 前往 [LINE Developers Console](https://developers.line.biz/)
2. 建立新的 Provider 和 Channel
3. 選擇 "Messaging API" 作為 Channel 類型
4. 取得 Channel Access Token 和 Channel Secret

### 2. 設定 Webhook URL

1. 在 Channel 設定中，設定 Webhook URL：
   ```
   https://your-domain.com/callback
   ```
2. 啟用 "Use webhook"
3. 驗證 webhook 設定

### 3. 設定回應模式

- 關閉 "Auto-reply messages"
- 關閉 "Greeting messages"

## OpenAI 整合

### 模型配置

- **模型**: `gpt-3.5-turbo`
- **最大 Token 數**: 500
- **溫度**: 預設值 (0.7)

### 系統提示詞

AI 助理被設定為：
- 扮演全能助理角色
- 使用繁體中文和台灣用語
- 分析問題並提供建議和答案

### 範例對話

**用戶輸入：**
```
你好，我想了解如何學習程式設計
```

**AI 回應：**
```
你好！學習程式設計是一個很棒的選擇！以下是一些建議：

1. **選擇程式語言**：建議從 Python 或 JavaScript 開始
2. **線上資源**：Codecademy、freeCodeCamp、Coursera
3. **實作專案**：從簡單的計算機開始，逐步增加複雜度
4. **加入社群**：GitHub、Stack Overflow、程式設計論壇

有什麼特定的程式語言或領域想要了解嗎？
```

## 錯誤處理

### 常見錯誤

1. **環境變數未設定**
   ```
   Error: Missing required environment variables
   ```

2. **LINE Bot 驗證失敗**
   ```
   Error: LINE Bot authentication failed
   ```

3. **OpenAI API 錯誤**
   ```
   Error: OpenAI API request failed
   ```

### 錯誤回應

當發生錯誤時，系統會：
1. 記錄錯誤到控制台
2. 回傳 HTTP 500 狀態碼
3. 向用戶發送預設錯誤訊息

## 監控和日誌

### 日誌輸出

應用程式會輸出以下日誌：
- 伺服器啟動訊息
- 錯誤訊息和堆疊追蹤
- LINE Bot 事件處理狀態

### 健康檢查

可以透過以下方式檢查應用程式狀態：
```bash
curl http://localhost:3000/health
```

## 效能考量

### 並發處理

- 使用 Promise.all 並行處理多個事件
- 支援最多 25 個並發連接（Fly.io 配置）

### 回應時間

- OpenAI API 回應時間：通常 1-3 秒
- LINE Bot 回應時間：通常 2-5 秒

## 安全性

### API 金鑰保護

- 使用環境變數儲存敏感資訊
- 不在程式碼中硬編碼 API 金鑰

### LINE Bot 驗證

- 使用 LINE Bot SDK 的中間件進行請求驗證
- 驗證 Channel Secret 確保請求來源

## 故障排除

### 常見問題

1. **Webhook 驗證失敗**
   - 檢查 Channel Secret 是否正確
   - 確認 Webhook URL 可訪問

2. **OpenAI API 無回應**
   - 檢查 API 金鑰是否有效
   - 確認 API 額度是否充足

3. **Docker 建構失敗**
   - 檢查 Dockerfile 語法
   - 確認 Node.js 版本相容性

### 除錯技巧

1. 啟用詳細日誌：
   ```javascript
   console.log('Event received:', JSON.stringify(event, null, 2));
   ```

2. 測試 OpenAI 連接：
   ```javascript
   const testResponse = await openai.createChatCompletion({
     model: "gpt-3.5-turbo",
     messages: [{ role: "user", content: "Hello" }]
   });
   ```

## 版本歷史

### v1.0.0
- 初始版本
- 基本 LINE Bot 功能
- OpenAI GPT-3.5-turbo 整合
- Docker 和 Fly.io 部署支援

## 貢獻指南

1. Fork 專案
2. 建立功能分支
3. 提交變更
4. 發送 Pull Request

## 授權

ISC License

## 支援

如有問題或建議，請透過以下方式聯繫：
- 建立 GitHub Issue
- 發送 Email 至開發團隊

---

*此文檔最後更新於 2024 年*