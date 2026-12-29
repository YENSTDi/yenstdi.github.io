# Cloud Run 動態作品目錄 (`cloudrun/`)

此目錄用於集中存放需要 **後端 API、伺服器端機密金鑰、資料庫或容器化執行環境** 的作品展示（例如 LLM / RAG / AI Agent / FastAPI / Node.js 服務），與根目錄的靜態個人主站（`index.html`）完全區隔，不會被 GitHub Pages 靜態流程誤部署。

---

## 建議子目錄結構

每個獨立部署至 Google Cloud Run 的作品建議建立一個專屬子資料夾：

```text
cloudrun/
├── README.md
└── <project-name>/
    ├── Dockerfile          # 容器建置檔（監聽 $PORT，預設 8080）
    ├── .dockerignore
    ├── app / src           # 後端或全端應用程式碼
    └── README.md           # 該作品的架構與環境變數說明
```

---

## 部署至 Google Cloud Run 範本

進入對應的作品子目錄後，可透過 `gcloud` 直接從原始碼建置並部署：

```bash
gcloud run deploy <service-name> \
  --source ./cloudrun/<project-name> \
  --region asia-east1 \
  --allow-unauthenticated
```

若服務需要機密金鑰（如 LLM API Key、資料庫連線字串），建議使用 Secret Manager 或 Cloud Run 環境變數注入，切勿將金鑰寫入儲存庫：

```bash
gcloud run services update <service-name> \
  --region asia-east1 \
  --set-env-vars "APP_ENV=production"
```

---

## 串接回個人主站

服務部署上線取得 `https://<service-name>-xxxx.a.run.app`（或自訂網域）後，直接於根目錄的 `index.html`「公開專案」或「代表專案」區塊加入該連結，即可從 `https://yenstdi.github.io/` 統一導流展示。
