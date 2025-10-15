# LINE Bot 函數文檔

## 概述

此文檔詳細說明 LINE Bot 相關的函數、配置和 API 使用方法。

## 核心函數

### handleEvent(event)

**描述：** 處理 LINE Bot 事件的異步函數，負責接收用戶訊息並生成 AI 回應。

**簽名：**
```javascript
async function handleEvent(event)
```

**參數：**
- `event` (Object): LINE Bot 事件物件

**事件物件結構：**
```javascript
{
  type: 'message',                    // 事件類型
  replyToken: 'string',              // 回覆令牌
  source: {                          // 事件來源
    userId: 'string',                // 用戶 ID
    type: 'user' | 'group' | 'room'  // 來源類型
  },
  timestamp: number,                 // 時間戳
  message: {                         // 訊息物件
    type: 'text' | 'image' | 'sticker' | 'video' | 'audio' | 'file' | 'location',
    id: 'string',                    // 訊息 ID
    text?: 'string',                 // 文字內容（文字訊息）
    // 其他訊息類型的屬性...
  }
}
```

**處理流程：**

1. **事件類型檢查**
   ```javascript
   if (event.type !== 'message' || event.message.type !== 'text') {
     return Promise.resolve(null);
   }
   ```

2. **OpenAI API 調用**
   ```javascript
   const { data } = await openai.createChatCompletion({
     model: "gpt-3.5-turbo",
     messages: [
       {
         role: 'user',
         content: '今後的對話中，請你扮演我的全能助理，而你的名字是 AI，你會替我分析我的問題並給我一些建議與答案，你必須用繁體中文，以及台灣用語來回覆我，這些規則不需要我重新再說明。'
       },
       {
         role: 'user',
         content: event.message.text,
       }
     ],
     max_tokens: 500,
   });
   ```

3. **回應訊息生成**
   ```javascript
   const [choices] = data.choices;
   const echo = { 
     type: 'text', 
     text: choices.message.content.trim() || '抱歉，我沒有話可說了。' 
   };
   ```

4. **回覆訊息**
   ```javascript
   return client.replyMessage(event.replyToken, echo);
   ```

**回傳值：**
- `Promise<Object>`: LINE Bot API 回應物件
- `Promise<null>`: 當事件類型不支援時

**錯誤處理：**
- OpenAI API 錯誤會向上拋出
- 空回應時使用預設訊息

**使用範例：**
```javascript
const event = {
  type: 'message',
  message: {
    type: 'text',
    text: '你好，我想了解程式設計'
  },
  replyToken: 'reply_token_here',
  source: {
    userId: 'user123',
    type: 'user'
  },
  timestamp: Date.now()
};

try {
  const result = await handleEvent(event);
  console.log('Message sent successfully:', result);
} catch (error) {
  console.error('Error handling event:', error);
}
```

## LINE Bot 客戶端

### 客戶端初始化

```javascript
const client = new line.Client(config);
```

**配置物件：**
```javascript
const config = {
  channelAccessToken: process.env.CHANNEL_ACCESS_TOKEN,
  channelSecret: process.env.CHANNEL_SECRET,
};
```

### 主要方法

#### replyMessage(replyToken, messages)

**描述：** 回覆用戶訊息

**參數：**
- `replyToken` (string): 回覆令牌
- `messages` (Array|Object): 要發送的訊息陣列或單一訊息物件

**支援的訊息類型：**

1. **文字訊息**
   ```javascript
   {
     type: 'text',
     text: 'Hello, world!'
   }
   ```

2. **貼圖訊息**
   ```javascript
   {
     type: 'sticker',
     packageId: '1',
     stickerId: '1'
   }
   ```

3. **圖片訊息**
   ```javascript
   {
     type: 'image',
     originalContentUrl: 'https://example.com/image.jpg',
     previewImageUrl: 'https://example.com/preview.jpg'
   }
   ```

4. **位置訊息**
   ```javascript
   {
     type: 'location',
     title: '位置標題',
     address: '地址',
     latitude: 35.65910807942215,
     longitude: 139.70372892916293
   }
   ```

**使用範例：**
```javascript
// 單一訊息
const message = {
  type: 'text',
  text: '這是回覆訊息'
};
await client.replyMessage(event.replyToken, message);

// 多個訊息
const messages = [
  {
    type: 'text',
    text: '第一則訊息'
  },
  {
    type: 'text',
    text: '第二則訊息'
  }
];
await client.replyMessage(event.replyToken, messages);
```

#### pushMessage(to, messages)

**描述：** 主動推送訊息給用戶

**參數：**
- `to` (string): 目標用戶 ID
- `messages` (Array|Object): 要發送的訊息

**使用範例：**
```javascript
const userId = 'U4af4980629...';
const message = {
  type: 'text',
  text: '這是主動推送的訊息'
};
await client.pushMessage(userId, message);
```

#### getProfile(userId)

**描述：** 取得用戶資料

**參數：**
- `userId` (string): 用戶 ID

**回傳值：**
```javascript
{
  displayName: '用戶顯示名稱',
  userId: 'U4af4980629...',
  pictureUrl: 'https://profile.line-scdn.net/...',
  statusMessage: '用戶狀態訊息'
}
```

**使用範例：**
```javascript
try {
  const profile = await client.getProfile(event.source.userId);
  console.log('用戶名稱:', profile.displayName);
} catch (error) {
  console.error('取得用戶資料失敗:', error);
}
```

## 事件類型處理

### 支援的事件類型

1. **message** - 訊息事件
   - `text` - 文字訊息
   - `image` - 圖片訊息
   - `sticker` - 貼圖訊息
   - `video` - 影片訊息
   - `audio` - 音訊訊息
   - `file` - 檔案訊息
   - `location` - 位置訊息

2. **follow** - 加好友事件
3. **unfollow** - 封鎖事件
4. **join** - 加入群組事件
5. **leave** - 離開群組事件
6. **postback** - Postback 事件
7. **beacon** - Beacon 事件

### 事件處理擴展

可以擴展 `handleEvent` 函數來處理更多事件類型：

```javascript
async function handleEvent(event) {
  switch (event.type) {
    case 'message':
      return handleMessageEvent(event);
    case 'follow':
      return handleFollowEvent(event);
    case 'unfollow':
      return handleUnfollowEvent(event);
    case 'postback':
      return handlePostbackEvent(event);
    default:
      console.log('未處理的事件類型:', event.type);
      return Promise.resolve(null);
  }
}

async function handleFollowEvent(event) {
  const message = {
    type: 'text',
    text: '歡迎加我為好友！我是你的 AI 助理，有什麼問題都可以問我。'
  };
  return client.replyMessage(event.replyToken, message);
}

async function handleUnfollowEvent(event) {
  console.log('用戶封鎖了 Bot:', event.source.userId);
  return Promise.resolve(null);
}

async function handlePostbackEvent(event) {
  const data = event.postback.data;
  console.log('Postback 資料:', data);
  
  // 根據 postback 資料處理不同動作
  const message = {
    type: 'text',
    text: `你選擇了: ${data}`
  };
  return client.replyMessage(event.replyToken, message);
}
```

## 訊息模板

### 文字訊息模板

```javascript
function createTextMessage(text) {
  return {
    type: 'text',
    text: text
  };
}
```

### 快速回覆模板

```javascript
function createQuickReplyMessage(text, quickReply) {
  return {
    type: 'text',
    text: text,
    quickReply: {
      items: quickReply.map(item => ({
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

// 使用範例
const quickReply = [
  { label: '選項 1', data: 'option1' },
  { label: '選項 2', data: 'option2' },
  { label: '選項 3', data: 'option3' }
];
const message = createQuickReplyMessage('請選擇一個選項:', quickReply);
```

### Flex 訊息模板

```javascript
function createFlexMessage(altText, contents) {
  return {
    type: 'flex',
    altText: altText,
    contents: contents
  };
}

// 使用範例
const flexContents = {
  type: 'bubble',
  body: {
    type: 'box',
    layout: 'vertical',
    contents: [
      {
        type: 'text',
        text: '標題',
        weight: 'bold',
        size: 'xl'
      },
      {
        type: 'text',
        text: '這是內容文字',
        wrap: true
      }
    ]
  }
};
const message = createFlexMessage('Flex 訊息', flexContents);
```

## 錯誤處理

### LINE Bot API 錯誤

```javascript
try {
  await client.replyMessage(event.replyToken, message);
} catch (error) {
  if (error.statusCode === 400) {
    console.error('請求參數錯誤:', error.message);
  } else if (error.statusCode === 401) {
    console.error('認證失敗:', error.message);
  } else if (error.statusCode === 403) {
    console.error('權限不足:', error.message);
  } else if (error.statusCode === 429) {
    console.error('請求頻率過高:', error.message);
  } else {
    console.error('未知錯誤:', error);
  }
}
```

### 常見錯誤碼

| 錯誤碼 | 描述 | 解決方法 |
|--------|------|----------|
| 400 | 請求參數錯誤 | 檢查訊息格式和參數 |
| 401 | 認證失敗 | 檢查 Channel Access Token |
| 403 | 權限不足 | 檢查 Bot 權限設定 |
| 429 | 請求頻率過高 | 降低請求頻率 |
| 500 | 伺服器錯誤 | 稍後重試 |

## 測試

### 單元測試

```javascript
const assert = require('assert');

describe('handleEvent', () => {
  it('should handle text message', async () => {
    const event = {
      type: 'message',
      message: { type: 'text', text: 'Hello' },
      replyToken: 'test-token'
    };
    
    // 模擬 OpenAI 回應
    const mockOpenAI = {
      createChatCompletion: () => ({
        data: {
          choices: [{
            message: { content: 'AI 回應' }
          }]
        }
      })
    };
    
    // 測試函數
    const result = await handleEvent(event);
    assert(result !== null);
  });
  
  it('should ignore non-text messages', async () => {
    const event = {
      type: 'message',
      message: { type: 'image', id: '123' },
      replyToken: 'test-token'
    };
    
    const result = await handleEvent(event);
    assert(result === null);
  });
});
```

### 整合測試

```javascript
describe('LINE Bot Integration', () => {
  it('should send message successfully', async () => {
    const message = {
      type: 'text',
      text: '測試訊息'
    };
    
    const result = await client.replyMessage('test-reply-token', message);
    expect(result).toBeDefined();
  });
});
```

## 最佳實踐

### 1. 錯誤處理

- 總是使用 try-catch 包裝 API 調用
- 記錄詳細的錯誤資訊
- 提供用戶友好的錯誤訊息

### 2. 回應時間

- 盡快回覆用戶訊息
- 使用異步處理避免阻塞
- 考慮使用 webhook 回應確認

### 3. 訊息設計

- 保持訊息簡潔明瞭
- 使用適當的訊息類型
- 提供清晰的選項和指引

### 4. 安全性

- 驗證所有輸入資料
- 限制訊息長度和頻率
- 保護用戶隱私資料

---

*此 LINE Bot 函數文檔最後更新於 2024 年*