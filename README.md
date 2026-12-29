# 顏碩均 Ryan Yen｜個人入口主站與作品架構

本儲存庫採用**單一入口頁、雙平台分工**架構：

- **https://yenstdi.github.io/** → 直接讀取根目錄 `index.html`（GitHub Pages 分支部署，無需 CI/CD）
- **https://ryanai.ai.studio/** → 根目錄同樣呈現 `index.html`，同時承載所有需要編譯或動態執行的互動作品（`apps/*`）

---

## 檔案架構總覽

```text
.
├── index.html                 # 雙平台共用的個人履歷與作品入口頁（純靜態、零相依）
├── favicon.ico                # 網站分頁圖示
├── apps/                      # React / TypeScript 互動作品（由 ryanai.ai.studio 自動編譯上線）
│   └── README.md              # 新增互動作品與入口連結規範
├── cloudrun/                  # 獨立容器化後端 / Python / AI 服務（手動部署至 Google Cloud Run）
│   └── README.md              # Cloud Run 子專案結構與部署指令
├── README.md                  # 專案總覽與架構說明
├── package.json               # Vite / React 建置與預覽環境設定（ryanai.ai.studio 使用）
├── vite.config.ts             # 自動掃描 index.html 與 apps/*/index.html 多頁打包設定
├── tsconfig.json              # TypeScript 檢查設定
├── bun.lock                   # 套件鎖定檔
└── metadata.json              # ryanai.ai.studio 網站標題、描述與發佈中繼資料
```

---

## 平台分工與更新方式

| 類型 | 存放位置 | 託管網址 | 更新方式 |
| --- | --- | --- | --- |
| 個人入口主站（純靜態 HTML） | `index.html` | `https://yenstdi.github.io/` 與 `https://ryanai.ai.studio/` | 推到 GitHub 即自動更新 `yenstdi.github.io`；按 Publish 同步 `ryanai.ai.studio` |
| React / 互動視覺化作品 | `apps/<name>/` | `https://ryanai.ai.studio/apps/<name>/` | 於 AI Studio 按 **Publish** 建置上線 |
| 獨立後端 / API / LLM 服務 | `cloudrun/<name>/` | 自訂 Cloud Run 服務網址（`*.run.app`） | 依 `cloudrun/README.md` 執行 `gcloud run deploy` |

### GitHub Pages 設定（無需 CI/CD）

在 GitHub 儲存庫 **Settings → Pages → Build and deployment → Source** 選擇：
- **Deploy from a branch** → Branch 選 **`main`**、Folder 選 **`/ (root)`**

### 入口頁跨網域連結原則

在 `index.html` 連向 `apps/` 底下的互動作品時，一律填寫完整網址 `https://ryanai.ai.studio/apps/<name>/`，確保訪客無論從 `yenstdi.github.io` 或 `ryanai.ai.studio` 進入都能無縫開啟。
