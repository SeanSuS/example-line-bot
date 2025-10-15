# OpenAI 整合文檔

## 概述

此文檔詳細說明 OpenAI API 的整合方式、配置選項和使用方法。

## 初始化配置

### 基本設定

```javascript
const { Configuration, OpenAIApi } = require("openai");

const configuration = new Configuration({
  apiKey: process.env.OPENAI_API_KEY,
});

const openai = new OpenAIApi(configuration);
```

### 環境變數

```bash
# 必需的環境變數
OPENAI_API_KEY=sk-your-openai-api-key-here

# 可選的環境變數
OPENAI_ORG_ID=org-your-organization-id
OPENAI_BASE_PATH=https://api.openai.com/v1
```

## API 調用

### createChatCompletion

**描述：** 創建聊天完成請求，這是與 GPT 模型互動的主要方法。

**基本語法：**
```javascript
const response = await openai.createChatCompletion({
  model: "gpt-3.5-turbo",
  messages: [...],
  max_tokens: 500,
  temperature: 0.7,
  // 其他參數...
});
```

### 參數說明

#### 必需參數

1. **model** (string)
   - 要使用的模型名稱
   - 支援的模型：`gpt-3.5-turbo`, `gpt-4`, `gpt-4-turbo-preview`
   - 預設值：`gpt-3.5-turbo`

2. **messages** (Array)
   - 對話訊息陣列
   - 每個訊息包含 `role` 和 `content`

#### 可選參數

1. **max_tokens** (number)
   - 回應的最大 token 數
   - 預設值：根據模型而定
   - 建議值：100-2000

2. **temperature** (number)
   - 控制回應的隨機性
   - 範圍：0.0-2.0
   - 預設值：1.0
   - 較低值 = 更確定性回應
   - 較高值 = 更創意性回應

3. **top_p** (number)
   - 核採樣參數
   - 範圍：0.0-1.0
   - 預設值：1.0

4. **frequency_penalty** (number)
   - 頻率懲罰
   - 範圍：-2.0-2.0
   - 預設值：0

5. **presence_penalty** (number)
   - 存在懲罰
   - 範圍：-2.0-2.0
   - 預設值：0

6. **stop** (Array|string)
   - 停止序列
   - 當遇到這些序列時停止生成

## 訊息格式

### 訊息物件結構

```javascript
{
  role: 'system' | 'user' | 'assistant',
  content: 'string'
}
```

### 角色說明

1. **system** - 系統角色
   - 設定 AI 的行為和個性
   - 通常放在對話開始
   - 影響整個對話的風格

2. **user** - 用戶角色
   - 用戶的輸入訊息
   - 問題或請求

3. **assistant** - 助手角色
   - AI 的回應
   - 通常由 API 自動生成

### 實際使用範例

```javascript
const messages = [
  {
    role: 'system',
    content: '你是一個專業的程式設計導師，擅長解釋複雜的技術概念。'
  },
  {
    role: 'user',
    content: '什麼是 JavaScript 的閉包？'
  },
  {
    role: 'assistant',
    content: '閉包是 JavaScript 中一個重要的概念...'
  },
  {
    role: 'user',
    content: '能給我一個實際的例子嗎？'
  }
];
```

## 回應處理

### 回應結構

```javascript
{
  data: {
    id: 'chatcmpl-123',
    object: 'chat.completion',
    created: 1677652288,
    model: 'gpt-3.5-turbo',
    choices: [
      {
        index: 0,
        message: {
          role: 'assistant',
          content: 'AI 回應內容'
        },
        finish_reason: 'stop'
      }
    ],
    usage: {
      prompt_tokens: 9,
      completion_tokens: 12,
      total_tokens: 21
    }
  }
}
```

### 提取回應內容

```javascript
const { data } = await openai.createChatCompletion({
  model: "gpt-3.5-turbo",
  messages: messages,
  max_tokens: 500,
});

// 提取回應內容
const [choices] = data.choices;
const responseText = choices.message.content.trim();

// 檢查完成原因
const finishReason = choices.finish_reason;
if (finishReason === 'stop') {
  console.log('正常完成');
} else if (finishReason === 'length') {
  console.log('因長度限制而停止');
} else if (finishReason === 'content_filter') {
  console.log('因內容過濾而停止');
}
```

## 進階功能

### 流式回應

```javascript
const stream = await openai.createChatCompletion({
  model: "gpt-3.5-turbo",
  messages: messages,
  stream: true,
});

for await (const chunk of stream) {
  const content = chunk.choices[0]?.delta?.content || '';
  if (content) {
    process.stdout.write(content);
  }
}
```

### 函數調用

```javascript
const response = await openai.createChatCompletion({
  model: "gpt-3.5-turbo",
  messages: messages,
  functions: [
    {
      name: "get_weather",
      description: "取得指定城市的天氣資訊",
      parameters: {
        type: "object",
        properties: {
          city: {
            type: "string",
            description: "城市名稱"
          }
        },
        required: ["city"]
      }
    }
  ],
  function_call: "auto"
});
```

### 自定義停止序列

```javascript
const response = await openai.createChatCompletion({
  model: "gpt-3.5-turbo",
  messages: messages,
  stop: ["\n\n", "用戶:", "AI:"]
});
```

## 錯誤處理

### 常見錯誤類型

1. **API 金鑰錯誤**
   ```javascript
   try {
     const response = await openai.createChatCompletion({...});
   } catch (error) {
     if (error.status === 401) {
       console.error('API 金鑰無效');
     }
   }
   ```

2. **配額超限**
   ```javascript
   try {
     const response = await openai.createChatCompletion({...});
   } catch (error) {
     if (error.status === 429) {
       console.error('API 配額已用完');
     }
   }
   ```

3. **模型不存在**
   ```javascript
   try {
     const response = await openai.createChatCompletion({...});
   } catch (error) {
     if (error.status === 400) {
       console.error('模型不存在或參數錯誤');
     }
   }
   ```

### 完整錯誤處理範例

```javascript
async function callOpenAI(messages) {
  try {
    const response = await openai.createChatCompletion({
      model: "gpt-3.5-turbo",
      messages: messages,
      max_tokens: 500,
    });
    
    return response.data.choices[0].message.content;
  } catch (error) {
    console.error('OpenAI API 錯誤:', error.message);
    
    if (error.status === 401) {
      throw new Error('OpenAI API 金鑰無效');
    } else if (error.status === 429) {
      throw new Error('API 配額已用完，請稍後再試');
    } else if (error.status === 400) {
      throw new Error('請求參數錯誤');
    } else {
      throw new Error('OpenAI API 調用失敗');
    }
  }
}
```

## 效能優化

### Token 使用優化

1. **限制回應長度**
   ```javascript
   const response = await openai.createChatCompletion({
     model: "gpt-3.5-turbo",
     messages: messages,
     max_tokens: 200, // 限制回應長度
   });
   ```

2. **壓縮提示詞**
   ```javascript
   // 簡潔的系統提示詞
   const systemPrompt = '你是 AI 助理，用繁體中文回答。';
   
   // 避免冗長的提示詞
   const messages = [
     { role: 'system', content: systemPrompt },
     { role: 'user', content: userMessage }
   ];
   ```

### 快取機制

```javascript
const cache = new Map();

async function getCachedResponse(messages, cacheKey) {
  if (cache.has(cacheKey)) {
    return cache.get(cacheKey);
  }
  
  const response = await openai.createChatCompletion({
    model: "gpt-3.5-turbo",
    messages: messages,
    max_tokens: 500,
  });
  
  const result = response.data.choices[0].message.content;
  cache.set(cacheKey, result);
  
  return result;
}
```

### 並發控制

```javascript
const semaphore = new Semaphore(5); // 最多 5 個並發請求

async function callOpenAIWithLimit(messages) {
  await semaphore.acquire();
  try {
    return await openai.createChatCompletion({
      model: "gpt-3.5-turbo",
      messages: messages,
      max_tokens: 500,
    });
  } finally {
    semaphore.release();
  }
}
```

## 測試

### 單元測試

```javascript
const assert = require('assert');

describe('OpenAI Integration', () => {
  it('should create chat completion', async () => {
    const messages = [
      { role: 'user', content: 'Hello' }
    ];
    
    const response = await openai.createChatCompletion({
      model: "gpt-3.5-turbo",
      messages: messages,
      max_tokens: 10,
    });
    
    assert(response.data.choices.length > 0);
    assert(response.data.choices[0].message.content);
  });
  
  it('should handle API errors', async () => {
    const invalidConfig = new Configuration({
      apiKey: 'invalid-key',
    });
    const invalidOpenAI = new OpenAIApi(invalidConfig);
    
    try {
      await invalidOpenAI.createChatCompletion({
        model: "gpt-3.5-turbo",
        messages: [{ role: 'user', content: 'Hello' }],
      });
      assert.fail('應該拋出錯誤');
    } catch (error) {
      assert(error.status === 401);
    }
  });
});
```

### 整合測試

```javascript
describe('OpenAI Chat Flow', () => {
  it('should maintain conversation context', async () => {
    const messages = [
      { role: 'system', content: '你是 AI 助理' },
      { role: 'user', content: '我的名字是張三' },
      { role: 'assistant', content: '你好張三！' },
      { role: 'user', content: '你還記得我的名字嗎？' }
    ];
    
    const response = await openai.createChatCompletion({
      model: "gpt-3.5-turbo",
      messages: messages,
      max_tokens: 100,
    });
    
    const content = response.data.choices[0].message.content;
    assert(content.includes('張三'));
  });
});
```

## 最佳實踐

### 1. 提示詞設計

- 使用清晰的系統提示詞
- 提供具體的指令和範例
- 避免模糊或矛盾的指示

### 2. 錯誤處理

- 總是包裝 API 調用
- 提供有意義的錯誤訊息
- 實作重試機制

### 3. 效能考量

- 限制 max_tokens 以控制成本
- 使用適當的 temperature 值
- 考慮快取常見回應

### 4. 安全性

- 保護 API 金鑰
- 驗證用戶輸入
- 過濾敏感內容

### 5. 監控

- 記錄 API 使用量
- 監控回應時間
- 追蹤錯誤率

## 成本控制

### Token 計算

```javascript
function calculateTokens(text) {
  // 粗略估算：1 token ≈ 4 字符（英文）
  // 中文：1 token ≈ 1.5 字符
  return Math.ceil(text.length / 1.5);
}

function estimateCost(promptTokens, completionTokens) {
  const promptCost = promptTokens * 0.0015 / 1000; // GPT-3.5-turbo 輸入成本
  const completionCost = completionTokens * 0.002 / 1000; // GPT-3.5-turbo 輸出成本
  return promptCost + completionCost;
}
```

### 使用量監控

```javascript
let totalTokens = 0;
let totalCost = 0;

async function trackUsage(response) {
  const usage = response.data.usage;
  totalTokens += usage.total_tokens;
  totalCost += estimateCost(usage.prompt_tokens, usage.completion_tokens);
  
  console.log(`總 Token 使用量: ${totalTokens}`);
  console.log(`總成本: $${totalCost.toFixed(4)}`);
}
```

---

*此 OpenAI 整合文檔最後更新於 2024 年*