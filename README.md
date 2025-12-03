# 🎯 品牌行銷顧問專家系統

基於 Claude Code 的 AI 品牌行銷分析系統，只需提供客戶網站 URL，即可自動產出完整的行銷策略報告。

## ✨ 功能特色

- 🌐 **網站分析** - 技術健康度、內容品質、UX 評估
- 🏷️ **品牌分析** - 定位、視覺識別、品牌訊息
- 📈 **SEO 分析** - On-Page SEO、技術 SEO、內容 SEO
- 🔍 **競品研究** - 競爭者識別、SWOT 分析、差異化機會
- 📱 **社群分析** - 社群現況、聲譽分析、策略建議
- 📋 **策略整合** - 完整行銷策略報告產出

## 🛠️ 使用的 MCP Tools (全部免費)

| MCP Server | 用途 | 免費額度 |
|------------|------|----------|
| Brave Search | 網路搜尋、市場研究 | 2,000 次/月 |
| Playwright | 瀏覽器自動化、截圖 | 無限制 |
| Puppeteer | 網頁截圖、PDF | 無限制 |
| Fetch | 網頁內容抓取 | 無限制 |
| Filesystem | 檔案讀寫 | 無限制 |
| Sequential Thinking | 結構化思考 | 無限制 |

## 🚀 快速開始

### 1. 取得 Brave Search API Key

1. 前往 [Brave Search API](https://brave.com/search/api/)
2. 註冊帳號並取得 API Key
3. 免費方案每月有 2,000 次搜尋額度

### 2. 設定環境變數

```bash
# 複製範例檔案
cp .env.example .env

# 編輯 .env，填入你的 API Key
export BRAVE_API_KEY="your_api_key_here"
```

### 3. 使用 Claude Code

```bash
# 進入專案目錄
cd brand-marketing-consultant

# 啟動 Claude Code
claude
```

### 4. 開始分析

在 Claude Code 中輸入：

```
請分析這個網站並提供行銷策略建議：https://example.com
```

## 📁 專案結構

```
brand-marketing-consultant/
├── .mcp.json                    # MCP 設定檔
├── CLAUDE.md                    # 主要指令檔
├── .env.example                 # 環境變數範例
├── README.md                    # 說明文件
├── agents/                      # Subagent 定義
│   ├── website-analyst.md       # 網站分析師
│   ├── brand-analyst.md         # 品牌分析師
│   ├── seo-specialist.md        # SEO 專家
│   ├── competitor-researcher.md # 競品研究員
│   ├── social-analyst.md        # 社群分析師
│   └── strategy-synthesizer.md  # 策略整合師
└── workspace/                   # 工作目錄
    ├── screenshots/             # 網頁截圖
    ├── data/                    # 原始資料
    ├── analysis/                # 分析結果
    └── reports/                 # 最終報告
```

## 📊 分析流程

```
輸入網站 URL
     │
     ▼
┌─────────────────┐
│  Phase 1: 資料蒐集  │ ← Fetch, Puppeteer, Playwright
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Phase 2: 深度分析  │ ← 5 個 Subagents 平行執行
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Phase 3: 策略整合  │ ← Strategy Synthesizer
└────────┬────────┘
         │
         ▼
   輸出策略報告
```

## 💡 使用範例

### 完整分析
```
請完整分析 https://example.com 並產出策略報告
```

### 指定分析
```
請針對 https://example.com 進行 SEO 分析
請分析 https://example.com 的競爭者
請評估 https://example.com 的社群經營
```

### 快速檢查
```
快速檢查 https://example.com 的品牌定位
```

## 📝 報告產出

分析完成後，報告會儲存於：

```
workspace/reports/
├── {brand}_strategy_report_{date}.md      # 完整策略報告
├── {brand}_executive_summary_{date}.md    # 執行摘要
└── {brand}_action_plan_{date}.md          # 行動計畫
```

## ⚙️ 自訂設定

### 修改 MCP 設定

編輯 `.mcp.json` 可以：
- 新增其他 MCP servers
- 調整參數設定
- 變更工作目錄

### 修改 Agent 行為

編輯 `agents/` 目錄下的 markdown 檔案可以：
- 調整分析維度
- 修改評分標準
- 新增分析項目

## 🔧 故障排除

### MCP 連線失敗
```bash
# 確認 npm 已安裝
npm --version

# 重新安裝 MCP servers
npx -y @modelcontextprotocol/server-brave-search
```

### API 額度用盡
- 檢查 Brave Search 使用量
- 考慮升級方案或等待下月重置

### 網站無法抓取
- 確認網站可正常存取
- 檢查是否有 robots.txt 限制
- 嘗試使用 Playwright 替代 Fetch

## 📈 未來擴充

可加入的付費 MCP：

| MCP | 功能 | 費用 |
|-----|------|------|
| Firecrawl | 進階網站爬取 | $16-499/月 |
| DataForSEO | 專業 SEO 數據 | Pay-as-you-go |
| Ahrefs MCP | 反向連結分析 | $99+/月 |
| Zapier MCP | 8000+ 應用整合 | Free tier |

## 📄 授權

MIT License

## 🤝 貢獻

歡迎提交 Issue 或 Pull Request！

---

Built with ❤️ using Claude Code
