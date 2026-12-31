# 實驗影片固定間隔取樣與數據繪圖工具 — Antigravity 專案移交文件

**更新日期**：2026 年 12 月 31 日  
**部署目標**：GitHub Pages（Public 公開儲存庫，根目錄 `index.html` + `chart.umd.min.js`）  
**主要情境**：學生用平板掃描 QR Code 開啟，橫向操作，純前端離線／校園內網穩定使用，一站完成「影片取樣記錄 → 繪圖與趨勢線分析 → 匯出圖表與 Excel」

---

## 一、儲存庫檔案結構

| 檔案 | 說明 |
| :--- | :--- |
| `index.html` | 整合後主應用（含頂部雙分頁切換、影片取樣模組、數據繪圖與趨勢線分析模組、純 JS Excel `.xlsx` 引擎） |
| `chart.umd.min.js` | 本地同站載入之 Chart.js v4.4.4 UMD 檔案（不依賴第三方 CDN） |
| `AGENTS.md` | Antigravity 常駐工作區規則與不可退化規範 |
| `HANDOFF.md` | 本移交文件（架構地圖、歷史脈絡、回歸測試清單） |

---

## 二、專案背景與重大決策脈絡

1. **初始階段**：建立平板橫向影片固定間隔取樣器，確立「按虛擬鍵盤 `Enter` 自動推進且鍵盤不收合」與零外部相依架構。
2. **明確放棄的功能**：曾實作類 Tracker 的空間校正桿、座標軸、量角器與物體軌跡追蹤，但壓縮平板操作空間且過於複雜，已**全面移除**（勿重新加回）。
3. **實測迭代與工具整合（本次重大更新）**：
   - **影片取樣端 11 項改進**：
     1. 虛擬鍵盤彈出時自動收合右側 `#controlPanel`（影片撐滿全寬，附 `⚙ 設定` 展開鈕）。
     2. 點擊鎖定前置欄或手動聚焦既有列即可同步跳轉預覽該列影片畫面。
     3. 播放列新增 `−1格` / `+1格` 逐格微調鍵，方便對齊實驗起點。
     4. 新增「起點歸零 (`Δt`)」相對時間開關（底層仍保留影片原始時間，顯示／複製／Excel／送入繪圖同步切換）。
     5. 影格單位步進與連續取樣改為影格整數累加，消除長影片浮點數累計誤差。
     6. 匯入新影片且表格有舊數據時彈窗詢問保留或清空；「從起點開始」不再誤改已有數據表末列空白列時間。
     7. `#topBar` 與 `#tableToolbar` 具備水平捲動陰影提示，且精簡按鈕標籤使 1024px 橫向平板完整顯示不截斷。
     8. 修正 `playPauseBtn` 僅於 `video.play()` 成功後才標記 `state.videoPrimed = true`。
     9. 縮放擴充為四段（`1.0x / 1.5x / 2.2x / 3.5x`）並新增 `↻ 旋轉`（`0° / 90° / 180° / 270°` 自動計算不裁切比例）。
     10. 數據欄預設鎖定數字鍵盤（`123` / `inputmode="decimal"`＋非數字過濾＋工具列不失焦 `±` 負號鍵），且表頭可單欄切換為文字輸入（`文` / `inputmode="text"`），表頭欄位名稱保持自由文字。
     11. 雙軌匯出：保留 `📋 複製數據`（TSV 三層降級備援），新增純 JS 零相依 `📥 Excel`（`.xlsx` 真實數值型態匯出）。
   - **與「實驗數據分析與趨勢線繪圖工具」雙工具合併**：
     - 改採本地同站 `./chart.umd.min.js`（v4.4.4），兼顧校園網路穩定性與完整互動圖表，並具備離線降級保護。
     - 頂部雙分頁切換：`🎬 ① 影片取樣記錄` ｜ `📈 ② 數據繪圖與趨勢線分析`。
     - 支援「**覆蓋開始新分析**」與「**追加為新實驗組**（實驗 2、實驗 3…）」，並保留繪圖端「不載入影片直接手動輸入或貼上試算表數據」的獨立能力。

---

## 三、程式碼架構地圖（`index.html`）

整支程式採「共用工具 IIFE ＋ 影片取樣 IIFE ＋ 繪圖分析 IIFE」三層隔離架構：

### 1. `<style>` 區塊
- **影片取樣樣式**：`:root` 深色變數、`--app-height: 100dvh`、`#appShell` 滿版 Flexbox、`.scroll-hint-bar` 捲動陰影提示、`body.keyboard-open:not(.panel-expanded)` 自動收合 `#controlPanel`、`@media (max-width: 640px)` 窄螢幕覆蓋。
- **主分頁列樣式**：`#appModeBar`、`#videoWorkspaceView`、`#analysisWorkspaceView`。
- **繪圖分析樣式**：完整包覆於 `#analysisWorkspaceView` 作用域內（淺色白底報告風格），與深色影片區零衝突。

### 2. HTML 結構主要 DOM ID
- **全域與分頁列**：`#webviewBanner`、`#appModeBar`、`#tabVideoBtn`、`#tabAnalysisBtn`、`#videoWorkspaceView`、`#analysisWorkspaceView`。
- **分頁一（影片取樣）**：
  - 頂部列：`#topBar`、`#importVideoBtn`、`#videoFileInput`、`#testVideoBtn`、`#videoNameBadge`、`#fpsButtons`、`#fpsInput`。
  - 影片與播放列：`#videoViewport`、`#videoTransformLayer`、`#videoPlayer`、`#videoZoomBadge`、`#playPauseBtn`、`#videoScrubber`、`#frameBackBtn`、`#frameFwdBtn`、`#stepBackBtn`、`#stepFwdBtn`、`#zoom1Btn`/`#zoom15Btn`/`#zoom22Btn`/`#zoom35Btn`、`#rotateVideoBtn`、`#toggleControlPanelBtn`。
  - 取樣設定面板：`#controlPanel`、`#startTimeInput`、`#relativeTimeCheckbox`、`#useCurrentTimeBtn`、`#stepValueInput`、`#stepComputedHint`、`#unitSecBtn`、`#unitFrameBtn`、`#startRecordingBtn`。
  - 表格工具列：`#tableToolbar`、`#rowCountBadge`、`#metaColumnModeSelect`、`#decRowBtn`、`#incRowBtn`、`#decColBtn`、`#colCountDisplay`、`#incColBtn`、`#toggleSignBtn`、`#toggleEditModeBtn`、`#copyTsvBtn`、`#exportXlsxBtn`、`#sendToAnalysisBtn`、`#clearAllBtn`。
- **分頁二（數據繪圖與趨勢線分析）**：
  - Stage 1 設定與輸入：`#setup-screen`、`#x-name`、`#x-unit`、`#y-name`、`#y-unit`、`#manual-input-section`、`#sheet-input-section`、`#btn-confirm`。
  - Stage 2 分析工作區：`#analysis-screen`、`#main-chart`、`#trendline-rows-container`、`#chk-show-eq`、`#chk-show-r2`、`#btn-reset-eq-pos`、`#live-thead`、`#live-tbody`、`#btn-live-undo`、`#btn-export-chart-png`、`#btn-export-table-png`、`#btn-export-table-excel`。
- **彈窗與提示（含 `z-index`）**：`#confirmModal`（`99990`）、`#choiceModal`（`99995`）、`#endOfVideoModal`（`99999`）、`#fallbackCopyModal`（`100000`）、`#toastContainer`（`100010`）。

### 3. `<script>` 模組與橋接介面
- **`window.__AppShared`**：`showToast`、`openConfirmModal`、`openChoiceModal`、`switchMainTab`、`buildXlsxBlob`（純 JS CRC32 + ZIP STORE `.xlsx` 引擎）。
- **`window.__VideoBridge`**：`onTabActivated()`（切回影片頁時重新計算縮放與捲動提示）。
- **`window.__AnalysisBridge`**：`hasData()`、`importFromVideo(payload, mode)`（支援 `'replace'` 與 `'append'`）、`onTabActivated()`（切回分析頁時自動 `chartInstance.resize()`）。
- **`localStorage` 鍵名**：`web_video_interval_logger_v4`（向下相容舊格式）
  ```json
  {
    "fps": 30,
    "startTime": 0,
    "relativeTimeMode": false,
    "stepValue": 5,
    "stepUnit": "sec",
    "metaColumnMode": "time",
    "columns": [{ "id": "col_1", "name": "數據 1", "dataType": "number" }],
    "rows": [{ "id": "row_xxx", "frame": 0, "time": 0, "values": [""] }]
  }
  ```

---

## 四、回歸測試清單（每次修改後必測）

1. **測試影片與基礎載入**：開啟頁面確認無任何 JS 錯誤或 404；點擊「載入測試計時影片」確認 `0/12s` $\rightarrow$ `12/12s` 正常載入，無原生播放遮罩。
2. **四段縮放、旋轉與逐格微調**：測試 `1.0x / 1.5x / 2.2x / 3.5x` 縮放平移、`↻ 旋轉`（`0° → 90° → 180° → 270°` 不裁切）與 `−1格` / `+1格` 精準跳格。
3. **小數輸入與起點歸零（`Δt`）**：起點輸入 `1.2`、間隔輸入 `3.5`，確認小數點不被吃掉；勾選「起點歸零 (`Δt`)」確認表頭變為 `相對時間 (s)`、數值自 `0.000` 起算。
4. **連續輸入、結尾偵測與鍵盤收合**：點擊「從起點開始連續記錄」，輸入並按 `Enter` 連續推進至結尾，確認末列不殘留空白列且跳出結尾彈窗；鍵盤彈出時確認右側設定面板自動收合、可由 `⚙ 設定` 展開。
5. **點擊舊列預覽與雙模式**：鎖定模式下點擊舊列時間欄或數據格，確認影片跳回該時間點；切換「✏️ 修改模式」編輯時間與影格確認雙向換算（含相對時間模式）且按 `Enter` 不新增列。
6. **數字鍵盤鎖定、`±` 負號與 `文` 文字欄**：確認預設數字欄擋下非數字英文字元但不吃小數點與負號；點擊 `±` 不收合鍵盤並切換負號；新增欄位並切換 `123` $\rightarrow$ `文`，確認可自由輸入中文備註。
7. **雙軌匯出（TSV ＋ Excel `.xlsx`）**：分別測試 `📋 複製數據` 與 `📥 Excel`，確認欄位與前置欄／相對時間完全一致，且 `.xlsx` 檔可用 Excel / Google 試算表正常開啟無亂碼、數值可直接運算。
8. **影片 → 繪圖分析串接與追加實驗組**：點擊 `📈 繪圖分析`（或結尾彈窗內按鈕），確認自動跳過 `文` 文字欄並繪出散布圖、趨勢線與 $R^2$；切回分頁一再次點擊 `📈 繪圖分析`，確認出現 `#choiceModal`，選擇「➕ 追加為新實驗組」後圖表與數據表正確疊加顯示兩組實驗。
9. **繪圖端獨立使用與匯出**：不匯入影片直接切至分頁二，測試手動輸入／試算表貼上、散布圖／長條圖切換、拖曳方程式框、復原鍵與「數據圖 PNG / 表格 PNG / Excel」三種匯出。
10. **新影片防呆與持久化**：已有數據時匯入新影片，確認出現保留／清空確認彈窗；重新整理頁面確認 `localStorage` 正確還原。
