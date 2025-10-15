# 使用範例和配置說明

## 快速開始

### 1. 環境設定

#### 建立專案目錄
```bash
mkdir line-bot-ai-assistant
cd line-bot-ai-assistant
```

#### 初始化 Node.js 專案
```bash
npm init -y
```

#### 安裝依賴套件
```bash
npm install @line/bot-sdk express openai dotenv
```

### 2. 環境變數配置

建立 `.env` 檔案：
```bash
# LINE Bot 配置
CHANNEL_ACCESS_TOKEN=your_channel_access_token_here
CHANNEL_SECRET=your_channel_secret_here

# OpenAI 配置
OPENAI_API_KEY=sk-your_openai_api_key_here

# 伺服器配置
PORT=3000
NODE_ENV=development
```

### 3. 基本應用程式

建立 `app.js` 檔案：
```javascript
require('dotenv').config();

const express = require('express');
const line = require('@line/bot-sdk');
const { Configuration, OpenAIApi } = require("openai");

// OpenAI 配置
const configuration = new Configuration({
  apiKey: process.env.OPENAI_API_KEY,
});
const openai = new OpenAIApi(configuration);

// LINE Bot 配置
const config = {
  channelAccessToken: process.env.CHANNEL_ACCESS_TOKEN,
  channelSecret: process.env.CHANNEL_SECRET,
};
const client = new line.Client(config);

// Express 應用程式
const app = express();

// Webhook 端點
app.post('/callback', line.middleware(config), (req, res) => {
  Promise
    .all(req.body.events.map(handleEvent))
    .then((result) => res.json(result))
    .catch((err) => {
      console.error(err);
      res.status(500).end();
    });
});

// 事件處理函數
async function handleEvent(event) {
  if (event.type !== 'message' || event.message.type !== 'text') {
    return Promise.resolve(null);
  }

  try {
    const { data } = await openai.createChatCompletion({
      model: "gpt-3.5-turbo",
      messages: [
        {
          role: 'system',
          content: '你是 AI 助理，用繁體中文回答問題。'
        },
        {
          role: 'user',
          content: event.message.text,
        }
      ],
      max_tokens: 500,
    });

    const [choices] = data.choices;
    const message = { 
      type: 'text', 
      text: choices.message.content.trim() || '抱歉，我沒有話可說了。' 
    };

    return client.replyMessage(event.replyToken, message);
  } catch (error) {
    console.error('OpenAI API 錯誤:', error);
    const errorMessage = { 
      type: 'text', 
      text: '抱歉，我現在無法回應，請稍後再試。' 
    };
    return client.replyMessage(event.replyToken, errorMessage);
  }
}

// 健康檢查端點
app.get('/health', (req, res) => {
  res.json({ 
    status: 'healthy', 
    timestamp: new Date().toISOString() 
  });
});

// 啟動伺服器
const port = process.env.PORT || 3000;
app.listen(port, () => {
  console.log(`伺服器運行在 http://localhost:${port}`);
});
```

### 4. 啟動應用程式

```bash
node app.js
```

## 進階使用範例

### 1. 多種訊息類型支援

```javascript
async function handleEvent(event) {
  if (event.type !== 'message') {
    return Promise.resolve(null);
  }

  let userMessage = '';
  
  switch (event.message.type) {
    case 'text':
      userMessage = event.message.text;
      break;
    case 'image':
      userMessage = '你傳送了一張圖片，請描述你想要了解什麼？';
      break;
    case 'sticker':
      userMessage = '你傳送了一個貼圖，有什麼問題需要我幫助嗎？';
      break;
    case 'location':
      userMessage = `你分享了位置：${event.message.address || '未知位置'}，需要什麼協助？`;
      break;
    default:
      userMessage = '我收到了你的訊息，有什麼可以幫助你的嗎？';
  }

  // 處理 AI 回應...
}
```

### 2. 對話歷史管理

```javascript
// 簡單的記憶體儲存（生產環境建議使用資料庫）
const conversationHistory = new Map();

async function handleEvent(event) {
  if (event.type !== 'message' || event.message.type !== 'text') {
    return Promise.resolve(null);
  }

  const userId = event.source.userId;
  const userMessage = event.message.text;
  
  // 取得對話歷史
  let messages = conversationHistory.get(userId) || [
    {
      role: 'system',
      content: '你是 AI 助理，用繁體中文回答問題。'
    }
  ];
  
  // 添加用戶訊息
  messages.push({
    role: 'user',
    content: userMessage
  });
  
  // 限制對話歷史長度
  if (messages.length > 20) {
    messages = [
      messages[0], // 保留系統訊息
      ...messages.slice(-19) // 保留最近 19 條訊息
    ];
  }

  try {
    const { data } = await openai.createChatCompletion({
      model: "gpt-3.5-turbo",
      messages: messages,
      max_tokens: 500,
    });

    const [choices] = data.choices;
    const aiResponse = choices.message.content.trim();
    
    // 添加 AI 回應到歷史
    messages.push({
      role: 'assistant',
      content: aiResponse
    });
    
    // 儲存更新後的對話歷史
    conversationHistory.set(userId, messages);
    
    const message = { 
      type: 'text', 
      text: aiResponse || '抱歉，我沒有話可說了。' 
    };

    return client.replyMessage(event.replyToken, message);
  } catch (error) {
    console.error('OpenAI API 錯誤:', error);
    const errorMessage = { 
      type: 'text', 
      text: '抱歉，我現在無法回應，請稍後再試。' 
    };
    return client.replyMessage(event.replyToken, errorMessage);
  }
}
```

### 3. 快速回覆功能

```javascript
function createQuickReplyMessage(text, quickReplyItems) {
  return {
    type: 'text',
    text: text,
    quickReply: {
      items: quickReplyItems.map(item => ({
        type: 'action',
        action: {
          type: 'postback',
          label: item.label,
          data: item.data
        }
      }))
    }
  };
}

async function handleEvent(event) {
  if (event.type === 'postback') {
    return handlePostbackEvent(event);
  }
  
  if (event.type !== 'message' || event.message.type !== 'text') {
    return Promise.resolve(null);
  }

  const userMessage = event.message.text;
  
  // 檢查是否為問候語
  if (userMessage.includes('你好') || userMessage.includes('嗨')) {
    const quickReplyItems = [
      { label: '天氣查詢', data: 'weather' },
      { label: '新聞摘要', data: 'news' },
      { label: '翻譯功能', data: 'translate' },
      { label: '程式設計問題', data: 'programming' }
    ];
    
    const message = createQuickReplyMessage(
      '你好！我是你的 AI 助理，有什麼可以幫助你的嗎？',
      quickReplyItems
    );
    
    return client.replyMessage(event.replyToken, message);
  }
  
  // 處理一般對話...
}

async function handlePostbackEvent(event) {
  const data = event.postback.data;
  let responseText = '';
  
  switch (data) {
    case 'weather':
      responseText = '請告訴我你想查詢哪個城市的天氣？';
      break;
    case 'news':
      responseText = '我可以幫你搜尋最新的新聞資訊，請告訴我你感興趣的主題。';
      break;
    case 'translate':
      responseText = '我可以幫你翻譯文字，請告訴我你想要翻譯的內容和目標語言。';
      break;
    case 'programming':
      responseText = '我是程式設計專家，有什麼程式相關的問題都可以問我！';
      break;
    default:
      responseText = '我收到了你的選擇，請告訴我更多詳細資訊。';
  }
  
  const message = { type: 'text', text: responseText };
  return client.replyMessage(event.replyToken, message);
}
```

### 4. 錯誤處理和重試機制

```javascript
async function callOpenAIWithRetry(messages, maxRetries = 3) {
  for (let attempt = 1; attempt <= maxRetries; attempt++) {
    try {
      const response = await openai.createChatCompletion({
        model: "gpt-3.5-turbo",
        messages: messages,
        max_tokens: 500,
      });
      
      return response;
    } catch (error) {
      console.error(`OpenAI API 調用失敗 (嘗試 ${attempt}/${maxRetries}):`, error.message);
      
      if (attempt === maxRetries) {
        throw error;
      }
      
      // 等待後重試
      await new Promise(resolve => setTimeout(resolve, 1000 * attempt));
    }
  }
}

async function handleEvent(event) {
  if (event.type !== 'message' || event.message.type !== 'text') {
    return Promise.resolve(null);
  }

  const messages = [
    {
      role: 'system',
      content: '你是 AI 助理，用繁體中文回答問題。'
    },
    {
      role: 'user',
      content: event.message.text,
    }
  ];

  try {
    const response = await callOpenAIWithRetry(messages);
    const [choices] = response.data.choices;
    const message = { 
      type: 'text', 
      text: choices.message.content.trim() || '抱歉，我沒有話可說了。' 
    };

    return client.replyMessage(event.replyToken, message);
  } catch (error) {
    console.error('所有重試都失敗了:', error);
    const errorMessage = { 
      type: 'text', 
      text: '抱歉，服務暫時無法使用，請稍後再試。' 
    };
    return client.replyMessage(event.replyToken, errorMessage);
  }
}
```

### 5. 日誌記錄和監控

```javascript
const winston = require('winston');

// 設定日誌記錄器
const logger = winston.createLogger({
  level: 'info',
  format: winston.format.combine(
    winston.format.timestamp(),
    winston.format.json()
  ),
  transports: [
    new winston.transports.File({ filename: 'error.log', level: 'error' }),
    new winston.transports.File({ filename: 'combined.log' }),
    new winston.transports.Console({
      format: winston.format.simple()
    })
  ]
});

// 請求日誌中間件
app.use((req, res, next) => {
  logger.info('Incoming request', {
    method: req.method,
    url: req.url,
    userAgent: req.get('User-Agent'),
    timestamp: new Date().toISOString()
  });
  next();
});

// 回應時間監控
app.use((req, res, next) => {
  const start = Date.now();
  res.on('finish', () => {
    const duration = Date.now() - start;
    logger.info('Request completed', {
      method: req.method,
      url: req.url,
      statusCode: res.statusCode,
      duration: `${duration}ms`
    });
  });
  next();
});

async function handleEvent(event) {
  logger.info('Processing event', {
    eventType: event.type,
    userId: event.source.userId,
    messageType: event.message?.type
  });

  try {
    // 處理事件...
    logger.info('Event processed successfully', {
      userId: event.source.userId
    });
  } catch (error) {
    logger.error('Event processing failed', {
      error: error.message,
      stack: error.stack,
      userId: event.source.userId
    });
  }
}
```

## 配置選項

### 1. 環境變數完整列表

```bash
# LINE Bot 配置
CHANNEL_ACCESS_TOKEN=your_channel_access_token
CHANNEL_SECRET=your_channel_secret

# OpenAI 配置
OPENAI_API_KEY=sk-your_openai_api_key
OPENAI_ORG_ID=org-your_organization_id
OPENAI_BASE_PATH=https://api.openai.com/v1

# 伺服器配置
PORT=3000
NODE_ENV=production
LOG_LEVEL=info

# 應用程式配置
MAX_CONVERSATION_LENGTH=20
MAX_TOKENS=500
TEMPERATURE=0.7
```

### 2. 配置檔案範例

建立 `config.js` 檔案：
```javascript
module.exports = {
  // LINE Bot 配置
  line: {
    channelAccessToken: process.env.CHANNEL_ACCESS_TOKEN,
    channelSecret: process.env.CHANNEL_SECRET,
  },
  
  // OpenAI 配置
  openai: {
    apiKey: process.env.OPENAI_API_KEY,
    organization: process.env.OPENAI_ORG_ID,
    basePath: process.env.OPENAI_BASE_PATH,
  },
  
  // 應用程式配置
  app: {
    port: process.env.PORT || 3000,
    environment: process.env.NODE_ENV || 'development',
    logLevel: process.env.LOG_LEVEL || 'info',
  },
  
  // AI 配置
  ai: {
    model: 'gpt-3.5-turbo',
    maxTokens: parseInt(process.env.MAX_TOKENS) || 500,
    temperature: parseFloat(process.env.TEMPERATURE) || 0.7,
    maxConversationLength: parseInt(process.env.MAX_CONVERSATION_LENGTH) || 20,
  }
};
```

### 3. 使用配置檔案

```javascript
const config = require('./config');

// 使用配置
const lineConfig = {
  channelAccessToken: config.line.channelAccessToken,
  channelSecret: config.line.channelSecret,
};

const openaiConfig = new Configuration({
  apiKey: config.openai.apiKey,
  organization: config.openai.organization,
  basePath: config.openai.basePath,
});

// 在 AI 調用中使用配置
const response = await openai.createChatCompletion({
  model: config.ai.model,
  messages: messages,
  max_tokens: config.ai.maxTokens,
  temperature: config.ai.temperature,
});
```

## 測試範例

### 1. 單元測試

建立 `test/app.test.js`：
```javascript
const assert = require('assert');
const request = require('supertest');
const app = require('../app');

describe('LINE Bot Webhook', () => {
  it('should handle text message', async () => {
    const event = {
      type: 'message',
      message: { type: 'text', text: 'Hello' },
      replyToken: 'test-token',
      source: { userId: 'test-user' }
    };
    
    const response = await request(app)
      .post('/callback')
      .send({ events: [event] })
      .expect(200);
      
    assert(Array.isArray(response.body));
  });
  
  it('should return health status', async () => {
    const response = await request(app)
      .get('/health')
      .expect(200);
      
    assert(response.body.status === 'healthy');
  });
});
```

### 2. 整合測試

建立 `test/integration.test.js`：
```javascript
const assert = require('assert');

describe('OpenAI Integration', () => {
  it('should generate response', async () => {
    const { Configuration, OpenAIApi } = require("openai");
    
    const configuration = new Configuration({
      apiKey: process.env.OPENAI_API_KEY,
    });
    const openai = new OpenAIApi(configuration);
    
    const response = await openai.createChatCompletion({
      model: "gpt-3.5-turbo",
      messages: [
        { role: 'user', content: 'Hello' }
      ],
      max_tokens: 10,
    });
    
    assert(response.data.choices.length > 0);
    assert(response.data.choices[0].message.content);
  });
});
```

### 3. 執行測試

```bash
# 安裝測試依賴
npm install --save-dev mocha supertest

# 執行測試
npm test
```

## 部署範例

### 1. Docker 部署

建立 `Dockerfile`：
```dockerfile
FROM node:16-alpine

WORKDIR /app

COPY package*.json ./
RUN npm install --production

COPY . .

EXPOSE 3000

CMD ["node", "app.js"]
```

建立 `docker-compose.yml`：
```yaml
version: '3.8'

services:
  line-bot:
    build: .
    ports:
      - "3000:3000"
    environment:
      - CHANNEL_ACCESS_TOKEN=${CHANNEL_ACCESS_TOKEN}
      - CHANNEL_SECRET=${CHANNEL_SECRET}
      - OPENAI_API_KEY=${OPENAI_API_KEY}
      - NODE_ENV=production
    restart: unless-stopped
```

### 2. 部署指令

```bash
# 建構映像
docker build -t line-bot-ai .

# 運行容器
docker run -p 3000:3000 \
  -e CHANNEL_ACCESS_TOKEN=your_token \
  -e CHANNEL_SECRET=your_secret \
  -e OPENAI_API_KEY=your_key \
  line-bot-ai

# 使用 docker-compose
docker-compose up -d
```

---

*此使用範例文檔最後更新於 2024 年*