# 產品上市認證導覽

用五個問題（測什麼、誰來做、怎麼證明、賣到哪、上市後）說明產品要賣到歐盟、美國、中國、台灣時，需要哪些測試、標章和發證者。內含互動心智圖、認證選擇器，以及四個實例：刷卡機、聯網病患監測器、藍牙居家血壓計、醫療軟體（SaMD）。

內容依 2026 年 12 月 1 日查證的官方來源整理，來源列在頁面最下方。

## 檔案

- `index.html`：整個網站只有這一個檔案，不需要建置或安裝套件。字型從 Google Fonts 載入。

## 用 GitHub Pages 發布

1. 建立一個新的 repository，把 `index.html` 和 `README.md` 上傳到根目錄。
2. 到 repository 的 **Settings → Pages**。
3. 在 **Build and deployment** 的 Source 選 **Deploy from a branch**，Branch 選 `main`、資料夾選 `/ (root)`，按 Save。
4. 約一兩分鐘後，網址會顯示在同一頁：`https://<帳號>.github.io/<repository 名稱>/`。

## 頁面網址

網頁用網址的 `#` 切換畫面，可以直接分享特定畫面：

- `#overview`：總覽心智圖
- `#selector`：認證選擇器
- `#case-pos`：刷卡機
- `#case-monitor`：聯網病患監測器
- `#case-bp`：藍牙居家血壓計
- `#case-samd`：醫療軟體

## 注意

- 這是**內部版**：頁面上標有「Applus+」（Applus+ 集團有相關資格）和「需確認」（官方來源未能逐案確認）的標記。公開的 repository 和 GitHub Pages 任何人都看得到；如果只給內部看，請把 repository 設為 private（GitHub Pages 對 private repository 的支援依方案而定）。
- 本頁是學習用整理，不是法規判定。實際案件需依產品細節由主管機關、公告機構或實驗室確認。
