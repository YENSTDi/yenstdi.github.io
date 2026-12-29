# 顏碩均 Ryan Yen｜個人履歷與作品展示

線上網址：**https://yenstdi.github.io/**

本儲存庫將「**GitHub Pages 純靜態個人主站**」與「**Google Cloud Run 動態作品目錄**」分層管理，並保留根目錄的 Vite 建置設定以支援雲端預覽與開發。

---

## 專案目錄結構

```text
.
├── index.html                           # 個人履歷與作品展示靜態首頁（GitHub Pages 主站）
├── favicon.ico                          # 網站分頁圖示
├── demos/                               # （選用）純靜態前端作品頁，自動部署至 /demos/...
├── cloudrun/                            # Google Cloud Run 動態後端 / AI 作品集中目錄
│   └── README.md                        # Cloud Run 子專案結構與部署指南
├── .github/workflows/deploy-pages.yml   # GitHub Pages 靜態自動部署工作流程
├── README.md                            # 專案架構與部署說明
├── package.json                         # Vite 開發預覽與打包腳本（環境運作所需，不上傳至 Pages）
├── vite.config.ts                       # Vite 建置與預覽伺服器設定
├── tsconfig.json                        # TypeScript 檢查設定
├── bun.lock                             # 套件鎖定檔
└── metadata.json                        # 工作區中繼資料設定
```

---

## 兩套部署架構區隔

### 1. GitHub Pages（純靜態主站與前端展示）

- **涵蓋檔案**：`index.html`、`favicon.ico`、以及選用的 `demos/`。
- **適用情境**：個人簡介、履歷與不依賴後端伺服器／機密金鑰的純前端作品。
- **部署機制**：推送至 `main` 或 `master` 分支後，`.github/workflows/deploy-pages.yml` 只會複製上述靜態檔案發佈至 `https://yenstdi.github.io/`，完全不執行 `npm install`，也不會把 `cloudrun/` 或根目錄設定檔暴露至靜態站。
- **GitHub 設定**：於儲存庫 **Settings → Pages → Source** 選擇 **GitHub Actions**。

### 2. Google Cloud Run（動態後端與 AI 應用展示）

- **涵蓋目錄**：`cloudrun/<project-name>/`（詳見 [`cloudrun/README.md`](./cloudrun/README.md)）。
- **適用情境**：需要後端 API（FastAPI / Express）、安全保存 API Key、資料庫連線，或展示 LLM / RAG / AI Agent 等容器化服務。
- **串接方式**：部署至 Cloud Run 取得服務網址（或綁定自訂網域）後，於根目錄 `index.html` 加上連結即可由個人主站統一導流。

---

## 本機預覽

直接以瀏覽器開啟 `index.html` 即可檢視靜態主站；若要使用 Vite 開發伺服器預覽：

```bash
npm install
npm run dev
```
