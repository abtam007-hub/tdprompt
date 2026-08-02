# tdprompt

RAG 加密貨幣情資資料庫的文件交接區。存放要上傳／交接給學長的情資來源清單與參考文獻，供 AWS 端 RAG 系統建置使用。

**目標幣種**：BTC、ETH、SOL、BNB、XRP

## 目錄結構

```text
aws交給學長/
├── 情資列表/
│   ├── REALTIME AGENT CORE情資.json   # 情資來源總表（主要登記檔）
│   ├── CRAWL RESOURCE.json            # 實際爬蟲狀態表（crawled / not_crawled）
│   └── 來源標題分類與HML價值清單.md    # 人工整理的來源索引（依分類與價值分層）
└── ESSAY/                             # 12 篇金融／行為經濟學術論文 PDF
```

## 情資列表說明

### 三個檔案的關係

1. **`REALTIME AGENT CORE情資.json`** — 情資來源的**主登記檔**。依五大分類收錄所有規劃中的來源，每個來源記錄 URL、價值等級、是否即時、選擇理由與關注重點。檔尾附 `USER_TEMPLATE`，新增來源時複製模板填入對應 CATEGORY 區塊。
2. **`CRAWL RESOURCE.json`** — **實際爬蟲狀態表**。分為 `crawled`（已納入爬蟲）與 `not_crawled`（尚未爬取）兩區。部分來源與主登記檔不同，是爬蟲實作時的調整，例如：
   - `CME_FedWatch` 工具頁為即時 widget（iframe 嵌入、無文章可爬），實際改爬 `CME_OpenMarkets` 部落格。
   - `Glassnode_Insights` 的 RSS 只有最近 15 篇，改爬首頁列表 + 分頁以涵蓋 2019 年至今全部歷史。
3. **`來源標題分類與HML價值清單.md`** — 人工整理的快速索引，將所有來源依 category tag 與 H/M/L 價值分層列出，並附各價值層的判定準則。

### 來源分類（category）

| 標籤 | 內容 |
| ---- | ---- |
| `#macro` | 總體經濟數據（FRED、CME、SEC 等） |
| `#chain` | 鏈上活動資訊（區塊瀏覽器、CryptoQuant、Glassnode 等） |
| `#price` | 價格／衍生品／技術分析（Coinglass、Binance、DEX Screener 等） |
| `#news` | 新聞／機構研報（大摩、小摩、BlackRock、a16z 等） |
| `#media` | 社群／情緒指標（X、Reddit、Google Trends 等） |

### 價值分層（LEVEL）

- **HIGH（H）**：不可篡改的鏈上數據、官方權威總經數據、即時衍生品數據、頂級機構獨家研報
- **MEDIUM（M）**：主流加密財經新聞、技術分析圖表、二次彙整的市場指標
- **LOW（L）**：一般社群討論、搜尋趨勢等高噪聲來源，僅供情緒分析輔助

### 主要欄位

| 欄位 | 意義 |
| ---- | ---- |
| `URL` | 來源網址 |
| `CATEGORY` | 所屬分類標籤 |
| `LEVEL` | 價值等級（HIGH / MEDIUM / LOW） |
| `REAL_TIME` | `true`=即時、`false`=非即時 |
| `INFO` | 選擇理由（為什麼選這個來源） |
| `FOCUS` | 關注價值（具體要看什麼數據） |
| `WEIGHT_TIER` | 指標屬性：`LEADING`（領先）／`COINCIDENT`（同步）／`LAGGING`（滯後） |
| `NOTE` | 備註（付費、登入限制、額外連結等） |
| `CRYPTO` | 對應的原生區塊鏈幣種（僅鏈上來源） |

## ESSAY 論文庫

12 篇金融／行為經濟學經典論文 PDF，檔名以價值分層為前綴（`H-`／`M-`／`L-`，對應 HIGH／MEDIUM／LOW），與情資來源使用同一套分層邏輯，例如：

- `H-SOME SIMPLE ECONOMICS OF THE BLOCKCHAIN.pdf`
- `M-The Adaptive Markets Hypothesis.pdf`
- `L-NARRATIVE ECONOMICS.pdf`

## 新增情資來源

1. 打開 `REALTIME AGENT CORE情資.json`，複製檔尾 `USER_TEMPLATE.TEMPLATE`。
2. 填入欄位後，貼到對應的 `CATEGORY_*` 區塊。
3. 同步更新 `來源標題分類與HML價值清單.md` 的分類與價值清單。
4. 若該來源要納入爬蟲，於 `CRAWL RESOURCE.json` 的 `crawled` 或 `not_crawled` 區塊登記。
