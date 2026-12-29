# 互動應用與動態作品目錄 (`apps/`)

此目錄用於存放 **React / TypeScript / Vite 編譯型互動作品**（無法直接由 GitHub Pages 純靜態讀取的專案），統一由 **https://ryanai.ai.studio/** 編譯並對外提供服務。

---

## 目錄規範

每個新作品在 `apps/` 底下建立獨立資料夾，只要包含 `index.html`，根目錄的 `vite.config.ts` 就會自動偵測並納入建置，無需手動修改設定檔：

```text
apps/
├── README.md
└── <app-name>/
    ├── index.html          # 作品入口頁（引入該目錄下的 main.tsx）
    ├── main.tsx            # React 掛載入口
    ├── App.tsx             # 作品主元件
    └── ...                 # 其他元件、演算法與樣式
```

---

## 發佈與入口頁串接規則

1. **對應網址**：新增 `apps/<app-name>/index.html` 並於 AI Studio 按 **Publish** 後，網址為：
   `https://ryanai.ai.studio/apps/<app-name>/`
2. **跨站導流（重要）**：在根目錄 `index.html` 加入作品連結時，統一寫完整的 **`https://ryanai.ai.studio/apps/<app-name>/`** 網址。這樣無論訪客是從 `https://yenstdi.github.io/` 或 `https://ryanai.ai.studio/` 進來，點擊都能正常開啟編譯後的互動應用。

---

## 純靜態作品（例外）

不需要編譯的作品（單一 `index.html`，沒有 React）兩個網站都能直接開啟，首頁可以用相對路徑連結。

| 作品 | 說明 |
| --- | --- |
| `project-maps/` | 過往 16 個專案的互動架構圖。內容都在 `index.html` 的 `P`（專案）與 `M`（方法說明）兩個常數，新增專案只要多加一筆；網址加上 `#<id>` 可直接開啟該專案。 |
