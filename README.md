# LINE Bot AI 助理 - 完整文檔

## 專案概述

這是一個基於 Express.js 的 LINE Bot 應用程式，整合了 OpenAI GPT-3.5-turbo 模型，提供智能對話功能。該應用程式可以接收 LINE 用戶的訊息，並使用 AI 助理進行回應。

## 技術棧

- **Node.js** - 運行時環境
- **Express.js** - Web 框架
- **LINE Bot SDK** - LINE Bot 開發套件
- **OpenAI API** - AI 對話功能
- **dotenv** - 環境變數管理

## 文檔結構

### 📚 主要文檔

1. **[API 文檔](API_DOCUMENTATION.md)** - 完整的 API 參考文檔
   - 概述和技術棧
   - API 端點說明
   - 核心函數文檔
   - 配置物件說明
   - 使用範例
   - 錯誤處理
   - 監控和日誌
   - 效能考量
   - 安全性
   - 故障排除

2. **[Express 路由文檔](EXPRESS_ROUTES.md)** - Express.js 路由詳細說明
   - 路由概覽
   - 詳細路由說明
   - 中間件說明
   - 錯誤處理
   - 效能考量
   - 安全考量
   - 監控和日誌
   - 測試範例

3. **[LINE Bot 函數文檔](LINE_BOT_FUNCTIONS.md)** - LINE Bot 相關函數詳細說明
   - 核心函數
   - LINE Bot 客戶端
   - 事件類型處理
   - 訊息模板
   - 錯誤處理
   - 測試
   - 最佳實踐

4. **[OpenAI 整合文檔](OPENAI_INTEGRATION.md)** - OpenAI API 整合詳細說明
   - 初始化配置
   - API 調用
   - 訊息格式
   - 回應處理
   - 進階功能
   - 錯誤處理
   - 效能優化
   - 測試
   - 最佳實踐
   - 成本控制

5. **[使用範例和配置說明](USAGE_EXAMPLES.md)** - 實用的使用範例和配置指南
   - 快速開始
   - 進階使用範例
   - 配置選項
   - 測試範例
   - 部署範例

6. **[部署指南](DEPLOYMENT_GUIDE.md)** - 完整的部署指南
   - 部署前準備
   - 本地開發部署
   - Docker 部署
   - 雲端部署
   - 監控和維護
   - 故障排除
   - 備份和恢復
   - 更新和升級

## 快速開始

### 1. 環境設定

```bash
# 克隆專案
git clone <repository-url>
cd line-bot-ai-assistant

# 安裝依賴
npm install

# 設定環境變數
cp .env.example .env
# 編輯 .env 檔案，填入必要的 API 金鑰
```

### 2. 環境變數配置

```bash
# LINE Bot 配置
CHANNEL_ACCESS_TOKEN=your_channel_access_token
CHANNEL_SECRET=your_channel_secret

# OpenAI 配置
OPENAI_API_KEY=sk-your_openai_api_key

# 伺服器配置
PORT=3000
```

### 3. 啟動應用程式

```bash
# 開發模式
npm start

# 或使用 PM2
pm2 start app.js --name line-bot-ai
```

## 主要功能

### 🤖 AI 對話功能
- 整合 OpenAI GPT-3.5-turbo 模型
- 支援繁體中文和台灣用語
- 智能問題分析和建議

### 📱 LINE Bot 整合
- 接收 LINE 用戶訊息
- 自動回覆 AI 生成內容
- 支援多種訊息類型

### 🚀 高效能架構
- Express.js 非阻塞處理
- 並行事件處理
- 錯誤處理和重試機制

### 🔧 易於部署
- Docker 容器化支援
- 多平台部署指南
- 環境變數配置

## 專案結構

```
/workspace
├── app.js                      # 主要應用程式檔案
├── package.json                # 專案依賴和腳本
├── Dockerfile                  # Docker 容器配置
├── fly.toml                    # Fly.io 部署配置
├── pnpm-lock.yaml             # 依賴鎖定檔案
├── API_DOCUMENTATION.md        # 主要 API 文檔
├── EXPRESS_ROUTES.md           # Express 路由文檔
├── LINE_BOT_FUNCTIONS.md       # LINE Bot 函數文檔
├── OPENAI_INTEGRATION.md       # OpenAI 整合文檔
├── USAGE_EXAMPLES.md           # 使用範例文檔
├── DEPLOYMENT_GUIDE.md         # 部署指南
└── README.md                   # 專案總覽（本檔案）
```

## 部署選項

### 🐳 Docker 部署
```bash
docker build -t line-bot-ai .
docker run -p 3000:3000 \
  -e CHANNEL_ACCESS_TOKEN=your_token \
  -e CHANNEL_SECRET=your_secret \
  -e OPENAI_API_KEY=your_key \
  line-bot-ai
```

### ☁️ 雲端部署
- **Fly.io**: 簡單的容器部署
- **Heroku**: 傳統 PaaS 部署
- **AWS EC2**: 自管理伺服器
- **Google Cloud Run**: 無伺服器容器

### 🏠 本地部署
- 直接 Node.js 運行
- PM2 進程管理
- Nginx 反向代理

## 監控和維護

### 📊 健康檢查
- `/health` 端點監控
- 自動重啟機制
- 日誌記錄和分析

### 🔍 錯誤處理
- 完整的錯誤捕獲
- 詳細的錯誤日誌
- 自動重試機制

### 📈 效能監控
- 回應時間監控
- 記憶體使用追蹤
- API 調用統計

## 安全考量

### 🔐 API 金鑰保護
- 環境變數儲存
- 不在程式碼中硬編碼
- 定期輪換金鑰

### 🛡️ 請求驗證
- LINE Bot 簽名驗證
- HTTPS 強制使用
- 輸入資料驗證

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

## 更新日誌

### v1.0.0
- 初始版本
- 基本 LINE Bot 功能
- OpenAI GPT-3.5-turbo 整合
- Docker 和雲端部署支援
- 完整的文檔系統

---

*此文檔最後更新於 2024 年*

## 相關連結

- [LINE Developers Console](https://developers.line.biz/)
- [OpenAI API 文檔](https://platform.openai.com/docs)
- [Express.js 文檔](https://expressjs.com/)
- [Node.js 文檔](https://nodejs.org/docs/)