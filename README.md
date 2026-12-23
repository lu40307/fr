# 地球物理通論 · 期末學習歷程報告

**地生二・呂俞潔・U11410002**
2026-12-23 期末口頭報告互動式網頁

> 從地表量到的訊號，推論看不見的地下世界；而且要能分辨真訊號和假象——留痕、驗證、培養直覺。

本網站整理本學期地球物理通論的課程、作業、演講與實驗學習內容與心得，以互動式網頁呈現，供期末口頭報告使用。採用 [muse.ai](https://muse.ai) 製作。

## 內容

- **學期主軸**：探究精神、AI 協作、CLIL 雙語、數位學習歷程；CER 科學論證與 DEAR 建模循環
- **課程地圖**：W01–W18 週次總覽（可篩選）
- **PyGMT 地圖與板塊構造**：12 張地圖作品牆（可放大）、北大西洋中洋脊與夏威夷熱點論證、三種板塊邊界 CER 案例、Anak Krakatau 時事查證、AI 模型修正（板塊內地震）
- **3D 地形模型**：DEM 轉 STL 地形預覽（111,174 個三角形）
- **校園折射震測實驗**：24 通道、12 炮、288 道；8–14 m 視速度 533–578 m/s、互換走時中位差 1.5 ms，雙層速度構造；含野外實習心得
- **重力主題**：作業 7 重力異常即時驗算器（陸地／海洋切換，布格異常 −87.66 mGal／海洋情境 −150.05 mGal）、大地均衡 Airy／Pratt 模型切換與台灣均衡判讀
- **CG-6 相對重力儀實驗**：0–26 m 測線、75 筆讀值、迴圈閉合漂移修正互動步進
- **專題演講**：爆炸地震學（法醫地震學、TAIGER 炸測、PGV 衰減式、高雄氣爆 ML = 2.38）、王禹翔「走一條沒被定義的路」職涯演講
- **總結心得**：留痕、驗證、直覺；4 題現場測驗；講者工具（講稿提示、計時器、方向鍵切換章節、自動播放簡報模式）

## 檔案

| 檔案 | 說明 |
| --- | --- |
| `index.html` | 互動式網頁本體（單一檔案，圖片已內嵌，不需其他資源） |
| `README.md` | 本說明 |
| `.nojekyll` | 讓 GitHub Pages 直接提供靜態檔案、不經 Jekyll 處理 |

## 本機預覽

直接用瀏覽器開啟 `index.html` 即可，不需安裝任何套件或啟動伺服器。

## 部署到 GitHub Pages

1. 在 GitHub 建立一個新的 repository（例如 `geophysics-final-2026`），設為 Public。
2. 把本資料夾的 `index.html`、`README.md`、`.nojekyll` 上傳到 repository 根目錄（可用網頁的 **Add file → Upload files**，或用 git push）。
3. 進入 repository 的 **Settings → Pages**，在 **Build and deployment** 選擇 **Deploy from a branch**，Branch 選 `main`、資料夾選 `/ (root)`，按 Save。
4. 等待約 1–2 分鐘，網站會發布在 `https://<你的帳號>.github.io/<repository 名稱>/`。

## 素材來源

- 課程總覽：<https://lu40307.github.io/-/>
- PyGMT 地圖圖庫：<https://github.com/lu40307/pygmt-map-lab/tree/main/docs/images>
- 校園折射震測：<https://lu40307.github.io/se/>
- 爆炸地震學演講：<https://lu40307.github.io/ea/>
- 作業 7 重力異常：<https://lu40307.github.io/7.calculategravity/>
- 王禹翔演講紀實：<https://lu40307.github.io/12/>
- 相對重力儀實驗：<https://lu40307.github.io/ouo/>、<https://lu40307.github.io/ovo/>
- 上傳作業：大地均衡、淺層折射震測實習報告、STL 地形模型、板塊構造探究學習歷程、作業 2 PyGMT 繪製地圖

## 致謝

感謝陳達毅、郭炫佑老師的指導。
