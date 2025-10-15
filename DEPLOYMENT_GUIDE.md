# 部署指南

## 概述

此文檔提供 LINE Bot AI 助理應用程式的完整部署指南，包括本地開發、Docker 容器化、雲端部署等多種方式。

## 部署前準備

### 1. 系統需求

- **Node.js**: 16.x 或更高版本
- **npm**: 8.x 或更高版本
- **記憶體**: 最少 512MB RAM
- **磁碟空間**: 最少 1GB 可用空間

### 2. 必要帳號和服務

- **LINE Developers Console** 帳號
- **OpenAI** API 帳號
- **部署平台** 帳號（如 Fly.io、Heroku、AWS 等）

### 3. 環境變數準備

確保您已準備好以下環境變數：

```bash
# LINE Bot 配置
CHANNEL_ACCESS_TOKEN=your_channel_access_token
CHANNEL_SECRET=your_channel_secret

# OpenAI 配置
OPENAI_API_KEY=sk-your_openai_api_key

# 伺服器配置
PORT=3000
NODE_ENV=production
```

## 本地開發部署

### 1. 克隆專案

```bash
git clone <repository-url>
cd line-bot-ai-assistant
```

### 2. 安裝依賴

```bash
# 使用 npm
npm install

# 或使用 pnpm
pnpm install

# 或使用 yarn
yarn install
```

### 3. 環境變數設定

建立 `.env` 檔案：

```bash
cp .env.example .env
```

編輯 `.env` 檔案：

```bash
# LINE Bot 配置
CHANNEL_ACCESS_TOKEN=your_channel_access_token
CHANNEL_SECRET=your_channel_secret

# OpenAI 配置
OPENAI_API_KEY=sk-your_openai_api_key

# 伺服器配置
PORT=3000
NODE_ENV=development
```

### 4. 啟動應用程式

```bash
# 開發模式
npm run dev

# 或直接啟動
node app.js
```

### 5. 測試應用程式

```bash
# 健康檢查
curl http://localhost:3000/health

# 預期回應
{"status":"healthy","timestamp":"2024-01-01T00:00:00.000Z"}
```

## Docker 部署

### 1. 建立 Dockerfile

```dockerfile
# 使用官方 Node.js 映像作為基礎映像
FROM node:16-alpine

# 設定工作目錄
WORKDIR /app

# 複製 package.json 和 package-lock.json
COPY package*.json ./

# 安裝依賴套件
RUN npm ci --only=production

# 複製應用程式檔案
COPY . .

# 建立非 root 用戶
RUN addgroup -g 1001 -S nodejs
RUN adduser -S nodejs -u 1001

# 變更檔案擁有者
RUN chown -R nodejs:nodejs /app
USER nodejs

# 暴露端口
EXPOSE 3000

# 健康檢查
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
  CMD node healthcheck.js

# 啟動應用程式
CMD ["node", "app.js"]
```

### 2. 建立健康檢查檔案

建立 `healthcheck.js`：

```javascript
const http = require('http');

const options = {
  hostname: 'localhost',
  port: process.env.PORT || 3000,
  path: '/health',
  method: 'GET',
  timeout: 2000
};

const req = http.request(options, (res) => {
  if (res.statusCode === 200) {
    process.exit(0);
  } else {
    process.exit(1);
  }
});

req.on('error', () => {
  process.exit(1);
});

req.on('timeout', () => {
  req.destroy();
  process.exit(1);
});

req.end();
```

### 3. 建立 .dockerignore

```dockerignore
node_modules
npm-debug.log
.env
.git
.gitignore
README.md
Dockerfile
.dockerignore
coverage
.nyc_output
```

### 4. 建構和運行 Docker 容器

```bash
# 建構 Docker 映像
docker build -t line-bot-ai .

# 運行容器
docker run -d \
  --name line-bot-ai \
  -p 3000:3000 \
  -e CHANNEL_ACCESS_TOKEN=your_token \
  -e CHANNEL_SECRET=your_secret \
  -e OPENAI_API_KEY=your_key \
  -e NODE_ENV=production \
  line-bot-ai

# 檢查容器狀態
docker ps

# 查看日誌
docker logs line-bot-ai

# 停止容器
docker stop line-bot-ai

# 移除容器
docker rm line-bot-ai
```

### 5. Docker Compose 部署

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
    healthcheck:
      test: ["CMD", "node", "healthcheck.js"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 40s

  # 可選：添加 Nginx 反向代理
  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf
      - ./ssl:/etc/nginx/ssl
    depends_on:
      - line-bot
    restart: unless-stopped
```

建立 `nginx.conf`：

```nginx
events {
    worker_connections 1024;
}

http {
    upstream line-bot {
        server line-bot:3000;
    }

    server {
        listen 80;
        server_name your-domain.com;

        location / {
            proxy_pass http://line-bot;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
        }
    }
}
```

部署指令：

```bash
# 啟動服務
docker-compose up -d

# 查看日誌
docker-compose logs -f

# 停止服務
docker-compose down
```

## 雲端部署

### 1. Fly.io 部署

#### 安裝 Fly CLI

```bash
# macOS
brew install flyctl

# Linux
curl -L https://fly.io/install.sh | sh

# Windows
iwr https://fly.io/install.ps1 -useb | iex
```

#### 登入和初始化

```bash
# 登入 Fly.io
fly auth login

# 初始化應用程式
fly launch

# 設定環境變數
fly secrets set CHANNEL_ACCESS_TOKEN=your_token
fly secrets set CHANNEL_SECRET=your_secret
fly secrets set OPENAI_API_KEY=your_key
```

#### 部署應用程式

```bash
# 部署
fly deploy

# 查看應用程式狀態
fly status

# 查看日誌
fly logs

# 開啟應用程式
fly open
```

### 2. Heroku 部署

#### 安裝 Heroku CLI

```bash
# macOS
brew install heroku/brew/heroku

# Ubuntu
snap install heroku --classic

# Windows
# 下載並安裝 Heroku CLI
```

#### 建立和部署應用程式

```bash
# 登入 Heroku
heroku login

# 建立應用程式
heroku create your-app-name

# 設定環境變數
heroku config:set CHANNEL_ACCESS_TOKEN=your_token
heroku config:set CHANNEL_SECRET=your_secret
heroku config:set OPENAI_API_KEY=your_key
heroku config:set NODE_ENV=production

# 部署
git push heroku main

# 查看日誌
heroku logs --tail

# 開啟應用程式
heroku open
```

### 3. AWS EC2 部署

#### 建立 EC2 實例

1. 登入 AWS Console
2. 啟動 EC2 實例
3. 選擇 Ubuntu 20.04 LTS
4. 配置安全群組（開放 22, 80, 443, 3000 端口）

#### 設定伺服器

```bash
# 連接到 EC2 實例
ssh -i your-key.pem ubuntu@your-ec2-ip

# 更新系統
sudo apt update && sudo apt upgrade -y

# 安裝 Node.js
curl -fsSL https://deb.nodesource.com/setup_16.x | sudo -E bash -
sudo apt-get install -y nodejs

# 安裝 PM2
sudo npm install -g pm2

# 安裝 Nginx
sudo apt install nginx -y
```

#### 部署應用程式

```bash
# 克隆專案
git clone <repository-url>
cd line-bot-ai-assistant

# 安裝依賴
npm install --production

# 設定環境變數
export CHANNEL_ACCESS_TOKEN=your_token
export CHANNEL_SECRET=your_secret
export OPENAI_API_KEY=your_key
export NODE_ENV=production

# 使用 PM2 啟動應用程式
pm2 start app.js --name line-bot-ai
pm2 save
pm2 startup
```

#### 設定 Nginx 反向代理

建立 `/etc/nginx/sites-available/line-bot`：

```nginx
server {
    listen 80;
    server_name your-domain.com;

    location / {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_cache_bypass $http_upgrade;
    }
}
```

啟用站點：

```bash
sudo ln -s /etc/nginx/sites-available/line-bot /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx
```

### 4. Google Cloud Platform 部署

#### 安裝 Google Cloud CLI

```bash
# 下載並安裝 gcloud CLI
curl https://sdk.cloud.google.com | bash
exec -l $SHELL
```

#### 建立和部署

```bash
# 登入
gcloud auth login

# 設定專案
gcloud config set project your-project-id

# 啟用必要 API
gcloud services enable run.googleapis.com
gcloud services enable cloudbuild.googleapis.com

# 部署到 Cloud Run
gcloud run deploy line-bot-ai \
  --source . \
  --platform managed \
  --region asia-east1 \
  --allow-unauthenticated \
  --set-env-vars CHANNEL_ACCESS_TOKEN=your_token,CHANNEL_SECRET=your_secret,OPENAI_API_KEY=your_key
```

## 監控和維護

### 1. 日誌監控

#### 使用 PM2 監控

```bash
# 查看應用程式狀態
pm2 status

# 查看日誌
pm2 logs line-bot-ai

# 重啟應用程式
pm2 restart line-bot-ai

# 停止應用程式
pm2 stop line-bot-ai
```

#### 設定日誌輪轉

建立 `ecosystem.config.js`：

```javascript
module.exports = {
  apps: [{
    name: 'line-bot-ai',
    script: 'app.js',
    instances: 1,
    autorestart: true,
    watch: false,
    max_memory_restart: '1G',
    log_file: './logs/combined.log',
    out_file: './logs/out.log',
    error_file: './logs/error.log',
    log_date_format: 'YYYY-MM-DD HH:mm:ss Z',
    merge_logs: true,
    max_restarts: 10,
    min_uptime: '10s'
  }]
};
```

### 2. 健康檢查

建立健康檢查端點：

```javascript
app.get('/health', (req, res) => {
  const healthcheck = {
    uptime: process.uptime(),
    message: 'OK',
    timestamp: Date.now(),
    status: 'healthy'
  };
  
  try {
    res.status(200).json(healthcheck);
  } catch (error) {
    healthcheck.message = error;
    healthcheck.status = 'unhealthy';
    res.status(503).json(healthcheck);
  }
});
```

### 3. 效能監控

#### 使用 New Relic

```bash
# 安裝 New Relic
npm install newrelic

# 建立 newrelic.js
const newrelic = require('newrelic');
```

#### 使用 DataDog

```bash
# 安裝 DataDog
npm install dd-trace
```

### 4. 安全設定

#### 設定防火牆

```bash
# Ubuntu/Debian
sudo ufw allow 22
sudo ufw allow 80
sudo ufw allow 443
sudo ufw enable

# CentOS/RHEL
sudo firewall-cmd --permanent --add-port=22/tcp
sudo firewall-cmd --permanent --add-port=80/tcp
sudo firewall-cmd --permanent --add-port=443/tcp
sudo firewall-cmd --reload
```

#### 設定 SSL 憑證

使用 Let's Encrypt：

```bash
# 安裝 Certbot
sudo apt install certbot python3-certbot-nginx

# 取得憑證
sudo certbot --nginx -d your-domain.com

# 自動續期
sudo crontab -e
# 添加：0 12 * * * /usr/bin/certbot renew --quiet
```

## 故障排除

### 1. 常見問題

#### 應用程式無法啟動

```bash
# 檢查端口是否被占用
sudo netstat -tulpn | grep :3000

# 檢查 Node.js 版本
node --version

# 檢查依賴是否正確安裝
npm list
```

#### LINE Bot 無法接收訊息

1. 檢查 webhook URL 設定
2. 確認 Channel Secret 正確
3. 檢查伺服器是否可從外網訪問
4. 查看 LINE Bot 日誌

#### OpenAI API 錯誤

1. 檢查 API 金鑰是否有效
2. 確認 API 額度是否充足
3. 檢查網路連接
4. 查看 API 回應錯誤碼

### 2. 日誌分析

```bash
# 查看錯誤日誌
tail -f logs/error.log

# 搜尋特定錯誤
grep "ERROR" logs/combined.log

# 查看最近的日誌
tail -n 100 logs/combined.log
```

### 3. 效能調優

#### 記憶體使用優化

```javascript
// 限制記憶體使用
const maxMemory = 512 * 1024 * 1024; // 512MB
if (process.memoryUsage().heapUsed > maxMemory) {
  console.log('記憶體使用過高，重啟應用程式');
  process.exit(1);
}
```

#### 並發控制

```javascript
const semaphore = new Semaphore(5); // 最多 5 個並發請求

async function processWithLimit(data) {
  await semaphore.acquire();
  try {
    return await processData(data);
  } finally {
    semaphore.release();
  }
}
```

## 備份和恢復

### 1. 應用程式備份

```bash
# 建立備份腳本
#!/bin/bash
DATE=$(date +%Y%m%d_%H%M%S)
BACKUP_DIR="/backup/line-bot-ai"
mkdir -p $BACKUP_DIR

# 備份應用程式檔案
tar -czf $BACKUP_DIR/app_$DATE.tar.gz /app/line-bot-ai-assistant

# 備份環境變數
cp /app/line-bot-ai-assistant/.env $BACKUP_DIR/env_$DATE

# 清理舊備份（保留 30 天）
find $BACKUP_DIR -name "*.tar.gz" -mtime +30 -delete
```

### 2. 資料庫備份（如果使用）

```bash
# MongoDB 備份
mongodump --db line_bot_ai --out /backup/mongodb_$DATE

# PostgreSQL 備份
pg_dump line_bot_ai > /backup/postgresql_$DATE.sql
```

## 更新和升級

### 1. 應用程式更新

```bash
# 停止應用程式
pm2 stop line-bot-ai

# 備份當前版本
cp -r /app/line-bot-ai-assistant /app/backup-$(date +%Y%m%d)

# 更新程式碼
git pull origin main

# 安裝新依賴
npm install --production

# 重啟應用程式
pm2 start line-bot-ai
```

### 2. 依賴套件更新

```bash
# 檢查過期套件
npm outdated

# 更新套件
npm update

# 檢查安全漏洞
npm audit

# 修復安全漏洞
npm audit fix
```

---

*此部署指南最後更新於 2024 年*