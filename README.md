# 🦠 傳染病監測平台 | Disease Monitor

## 簡介 | Introduction

實時傳染病監測平台，追蹤全球疾病爆發，提供智能預警和數據分析。

Real-time infectious disease monitoring platform tracking global outbreaks with smart alerts and data analytics.

## 功能 | Features

### 🔴 實時監測 | Real-time Monitoring
- 來自 WHO、CDC、ProMED、PAHO 的即時數據
- 自動每 3 小時更新
- 智能警報系統（高/中/低風險）

### 📊 數據視覺化 | Data Visualization
- 互動式地圖（Leaflet）
- 趨勢圖表（Chart.js）
- 地區分佈分析

### 🌐 全球覆蓋 | Global Coverage
- 支援 150+ 國家/地區
- 多語言支援（繁體中文、英文）
- 區域數據對比

### 📱 響應式設計 | Responsive Design
- 支援手機、平板、電腦
- 離線模式支援
- 深色/淺色主題

## 技術架構 | Tech Stack

```
前端 Frontend:
├── HTML5 + CSS3 + JavaScript
├── Chart.js (圖表)
├── Leaflet (地圖)
└── PWA (離線支援)

後端 Backend:
├── Cloudflare Workers
├── Cloudflare Pages (托管)
└── 多源 API 聚合

數據源 Data Sources:
├── WHO (世界衛生組織)
├── CDC (美國疾控中心)
├── ProMED-mail
└── PAHO (泛美衛生組織)
```

## 部署 | Deployment

### 方式一：Cloudflare Pages (推薦)

```bash
# 1. 克隆專案
git clone https://github.com/your-username/disease-monitor.git
cd disease-monitor

# 2. 登入 Cloudflare
npx wrangler login

# 3. 部署
npx wrangler pages deploy . --project-name=disease-monitor
```

### 方式二：本地開發

```bash
# 開發模式
npx wrangler pages dev .

# 或使用 Python
python3 -m http.server 8000
```

### 方式三：GitHub Pages

```bash
# 推送到 GitHub
git push origin main

# 在 GitHub Settings → Pages 中啟用
```

## 文件結構 | File Structure

```
disease-monitor/
├── index.html              # 主頁面
├── functions/
│   └── api/
│       └── index.js        # API 處理器
├── wrangler.toml           # Cloudflare 配置
├── update.sh              # 自動更新腳本
├── package.json           # 項目配置
└── README.md             # 本文件
```

## API 端點 | API Endpoints

| 端點 | 方法 | 說明 |
|------|------|------|
| `/api/alerts` | GET | 獲取最新警報 |
| `/api/stats` | GET | 獲取統計數據 |
| `/api/news` | GET | 獲取新聞 |
| `/api/sources` | GET | 數據源狀態 |
| `/api/predict` | GET | AI 預測 |
| `/health` | GET | 健康檢查 |

## 自動更新 | Auto Update

### Cron 設置（每 3 小時）

```bash
# 手動運行更新
cd ~/opencoder/disease-monitor
bash update.sh

# 或設置系統 cron
crontab -e
# 添加：0 */3 * * * ~/opencoder/disease-monitor/update.sh
```

### 更新內容
1. 從 WHO/CDC/ProMED 獲取最新數據
2. 解析和更新 alerts.json
3. 更新統計數據 stats.json
4. 重新部署到 Cloudflare Pages

## 自定義 | Customization

### 添加新數據源

```javascript
// 在 functions/api/index.js 中添加
async function fetchNewSource() {
    const response = await fetch('YOUR_API_URL');
    const data = await response.json();
    return data.map(item => ({
        title: item.title,
        source: 'YOUR_SOURCE',
        date: new Date().toISOString(),
        level: determineAlertLevel(item.title)
    }));
}
```

### 修改警報閾值

```javascript
// 在 index.html 中
const ALERT_THRESHOLDS = {
    high: 100,    // 確診數 > 100 為高風險
    medium: 50,   // 確診數 > 50 為中風險
    low: 10       // 其餘為低風險
};
```

## 數據來源 | Data Sources

| 來源 | URL | 更新頻率 |
|------|-----|---------|
| WHO | who.int | 實時 |
| CDC | cdc.gov | 每小時 |
| ProMED | promedmail.org | 每 3 小時 |
| PAHO | paho.org | 每小時 |

## 貢獻 | Contributing

1. Fork 本專案
2. 創建分支 (`git checkout -b feature/amazing-feature`)
3. 提交更改 (`git commit -m 'Add amazing feature'`)
4. 推送到分支 (`git push origin feature/amazing-feature`)
5. 開啟 Pull Request

## 授權 | License

本專案採用 MIT 授權 - 詳見 LICENSE 文件。

## 聯繫 | Contact

- 項目維護者： Disease Monitor Team
- 問題回報： GitHub Issues
- 官方網站： https://disease-monitor.pages.dev

---

## English Version

### Features
- Real-time monitoring from WHO, CDC, ProMED, PAHO
- Auto-update every 3 hours
- Smart alert system (High/Medium/Low risk)
- Interactive maps and charts
- Global coverage for 150+ countries
- Responsive design (mobile-friendly)

### Quick Start
```bash
git clone https://github.com/your-username/disease-monitor.git
cd disease-monitor
npx wrangler pages deploy . --project-name=disease-monitor
```

### API
- `GET /api/alerts` - Latest alerts
- `GET /api/stats` - Statistics
- `GET /api/news` - News updates
- `GET /api/sources` - Data source status
