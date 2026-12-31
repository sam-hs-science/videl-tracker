# 實驗影片固定間隔取樣與數據繪圖工具 — Antigravity 專案規則

## 1. 語言與回應規範
- 所有介面文字、註解、提示訊息與回覆一律使用**台灣繁體中文**。
- 修改程式碼前先確認影響範圍；若有破壞下列「不可退化規範」的風險，必須先向使用者說明並取得同意。
- 避免主動加入使用者未要求的功能（例如重新加回已移除的 Tracker 空間校正桿、座標軸、量角器或物體軌跡追蹤）。

## 2. 專案定位與架構硬性限制
- **核心檔案結構（部署至 GitHub Pages 根目錄）**：
  - `index.html`：整合「① 影片取樣記錄」與「② 數據繪圖與趨勢線分析」兩大模組的主網頁。
  - `chart.umd.min.js`：本地同站載入的 Chart.js v4.4.4 UMD 檔案（由 `index.html` 以 `./chart.umd.min.js` 引入）。
- **零外部 CDN 相依**：嚴禁引入任何外部 `https://` CDN 連結（包含 Tailwind CDN、React、OpenCV.js、外部字型或外部 Chart.js CDN），確保校園防火牆與全班同時掃描 QR Code 時可穩定秒開；若 `chart.umd.min.js` 載入失敗，影片取樣與 Excel/TSV 匯出功能仍必須能獨立運作。
- **純前端本地運算**：影片透過 `URL.createObjectURL()` 於瀏覽器本地載入，Excel（`.xlsx`）由純 JS 引擎（`buildXlsxBlob` / `createZipBlob`）於瀏覽器產生，不設後端伺服器與 API。
- **雙模組樣式與程式隔離**：
  - 頂部由 `#appModeBar` 切換 `#videoWorkspaceView`（深色、`100dvh` 鎖定）與 `#analysisWorkspaceView`（淺色報告風格）。
  - 所有繪圖分析模組 CSS 必須嚴格限定於 `#analysisWorkspaceView` 作用域內；兩模組 JS 必須維持獨立 IIFE，僅透過 `window.__AppShared`、`window.__VideoBridge` 與 `window.__AnalysisBridge` 溝通。
- **主要目標環境**：平板橫向（Landscape，如 1024×768）螢幕，重點相容 iPadOS Safari、Android Chrome，並針對 LINE / FB / IG 等內建瀏覽器（WebView）提供提示與備援。
- **禁止原生阻斷對話框**：嚴禁在任何模組使用 `window.alert()` 或 `window.confirm()`（易被平板 WebView 封鎖），一律使用內建的 `#confirmModal`、`#choiceModal`、`#endOfVideoModal`、`#fallbackCopyModal` 與 `showToast()`。

## 3. 核心程式碼不可退化規範（Do Not Break）

### A. 影片播放、解碼、縮放與旋轉
- `<video id="videoPlayer">` **不可加上 `controls` 屬性**（iPad Safari 暫停時中央巨大播放鈕會遮蔽實驗儀器讀數），且必須保留 `playsinline webkit-playsinline preload="auto" muted`。
- 必須保留 `primeIfNeeded` 靜音解碼喚醒邏輯，且**只有在 `video.play()` Promise 成功（或 `play` 事件觸發）後**才可設定 `state.videoPrimed = true`（`playPauseBtn` 亦須遵守，不可在 `play()` 解析前預先標記）。
- 保留四段縮放（`1.0x`、`1.5x`、`2.2x`、`3.5x`）、`90°` 旋轉（`0°/90°/180°/270°` 與 `computeRotationFitScale()` 防裁切換算）與 `setPointerCapture` 單指拖曳平移（`setupVideoPan()`）。
- 保留逐格微調（`#frameBackBtn` `−1格` / `#frameFwdBtn` `+1格`）與 `generateTestVideo()` 內建 12 秒測試計時影片產生器（含 MP4/WebM MIME 偵測與無參數 `MediaRecorder` 降級重試）。

### B. 平板虛擬鍵盤與輸入防誤觸
- **所有可輸入的文字框／數字框必須保留 `.no-ios-zoom`（`font-size: 16px !important`）**，防止 iPad Safari 聚焦時自動放大畫面。
- **數據欄數字鍵盤鎖定與文字欄相容**：
  - 影格數欄（`data-kind="frame"`）必須保留 `type="text"` 與 `inputmode="numeric"`。
  - 時間欄（`data-kind="time"`）與預設數字型數據欄（`dataType: 'number'`）必須保留 `type="text"` 與 `inputmode="decimal"`；表頭欄位名稱（`.col-name-input`）與切換為文字模式（`文` / `dataType: 'text'`）之數據欄必須保留自由文字輸入（`inputmode="text"`）。
  - 數字鎖定欄位過濾非數字字元時，**嚴禁在正常輸入合法數字、小數點 `.` 或負號 `-` 時覆寫 `input.value`**（避免吃掉小數點或游標跳動）；格式正規化僅可在 `blur` 執行。
  - 保留 `#toggleSignBtn`（`±`）按鈕之 `pointerdown` / `mousedown` `e.preventDefault()`，確保平板點擊變號時不失焦、不收合虛擬鍵盤。
- **虛擬鍵盤不收合與影片可視最大化**：
  - 在 `startContinuousRecordingFromStart()` 與 `handleTableEnterKey()` 中，`focusCell()` 必須在**使用者事件內同步呼叫**（並以 `state.isProgrammaticFocus` 避免 `focusin` 預覽干擾自動定位），使用 `input.focus({ preventScroll: true })` 搭配 `window.scrollTo(0, 0)` 與 `setupVisualViewportSync()`（`--app-height` + `body.keyboard-open`）。
  - `body.keyboard-open:not(.panel-expanded)` 時自動收合右側 `#controlPanel` 讓影片區撐滿全寬，並保留 `#toggleControlPanelBtn` 供隨時展開。
- **中文輸入法組字防護**：`keydown` 處理 `Enter` 時必須保留 `if (e.isComposing || e.keyCode === 229) return;`。
- 在 `@media (max-width: 640px)` 中保留 `#workspaceTop, body.keyboard-open #workspaceTop` 並列覆蓋，避免窄螢幕直向彈出鍵盤時右欄遭擠壓。

### C. 雙重影片結尾邊界偵測與精準步進
- 必須保留 `getEffectiveDuration()`（同時參考 `video.duration` 與 `state.knownDuration`），並保留 `resolveVideoDurationAndSeek()` 處理錄製 WebM 回傳 `duration === Infinity` 的情況。
- 前進取樣時維持兩層檢查：
  1. 定位前預檢（`dur !== null` 時比對 `baseTime >= dur - 0.002 || nextTime > dur + 0.002`）。
  2. 定位後實體比對（`evaluateBoundaryCheck()`）：超時門檻維持 `1200ms`，並保留 `video.seeking` 最多 2 輪重試，避免高畫質長影片誤判結尾或誤刪空白列。
- 只有在 `!fromTimeout && !hasFiniteNativeDuration && actual > 0.1 && video.readyState >= 2` 時才更新 `state.knownDuration`。
- 連續點擊 `◀ 後退` / `前進 ▶` 或 `−1格` / `+1格` 時，基準時間須採用 `video.seeking && state.lastRequestedSeekTime !== null ? state.lastRequestedSeekTime : video.currentTime`。
- 當前進單位為 `frame`（影格）時，連續取樣與步進須以影格整數累加再由 `calcTimeFromFrame()` 換算時間，避免浮點數累計誤差。

### D. 數據表格雙模式、相對時間與防呆
- `state.metaColumnMode`（`'time'` 預設 / `'frame'` / `'both'`）與 `state.relativeTimeMode`（起點歸零 `Δt`）必須同時控制表格顯示、TSV 複製、Excel 匯出與送入繪圖分析；底層 `state.rows` 始終保留 `frame` 與影片原始 `time`，切換模式不可遺失隱藏數值。
- 鎖定模式（`state.editMode === false`）：前置欄為 `readOnly`，點擊鎖定前置欄或手動聚焦既有列可同步預覽該列影片畫面；末列按 `Enter` 自動推進並新增列。
- 修改模式（`state.editMode === true`）：解鎖前置欄並依 `state.fps`（及 `relativeTimeMode`）雙向換算同步預覽影片；`Enter` 僅切換欄位，**不可推進影片或自動新增列**。
- 保留至少 1 個自訂數據欄；刪除含數據之欄列、全部清除、或匯入新影片且表格有舊數據時，必須經由 `openConfirmModal()` 確認。
- 已有有效數據時點擊「從起點開始連續記錄」，不可覆寫既有列或末列空白列之時間，須於表尾新增一列並提示。

### E. 剪貼簿複製、Excel 匯出、繪圖串接、彈窗層級與資料持久化
- `copyTableToClipboard()` 必須保留三層降級：`document.execCommand('copy')`（含 `finally` 移除暫存 `<textarea>`）$\rightarrow$ `navigator.clipboard.writeText()` $\rightarrow$ `openFallbackCopyModal()`；輸出 TSV 必須透過 `sanitizeTsvCell()` 清除 Tab 與換行。
- 保留純 JS Excel（`.xlsx`）匯出引擎（`window.__AppShared.buildXlsxBlob`），數值欄以真實數值型態 `<c t="n">` 寫入、文字與表頭以 XML 跳脫之 `inlineStr` 寫入。
- 影片端送入繪圖分析（`sendVideoTableToAnalysis()`）自動過濾文字欄（`文`）；若分析端已有數據，必須經由 `#choiceModal` 讓使用者選擇「追加為新實驗組」或「覆蓋開始新分析」。
- **嚴禁亂調 `z-index` 層級順序**：
  - `#confirmModal`: `99990`
  - `#choiceModal`: `99995`
  - `#endOfVideoModal`: `99999`
  - `#fallbackCopyModal`: `100000`
  - `#toastContainer`: `100010`
- `localStorage` 鍵名為 `web_video_interval_logger_v4`；若未來變更資料結構，必須確保 `loadState()` 向下相容舊格式（含缺省 `relativeTimeMode` 與 `columns[].dataType`）。
- 結束彈窗開啟後保留 `350ms` 的 `Enter` 防誤關保護（`state.endModalOpenedAt`）。

## 4. 修改後驗證要求
- 每次修改 `index.html` 後，必須確認：所有 `<script>` 區塊通過 `node --check` 無語法錯誤、無殘留佔位符（如 `// ... existing code ...`）、無外部 CDN 連結、無原生 `alert()`/`confirm()`、所有 HTML 標籤完整閉合、`.xlsx` 產出通過 ZIP 與 XML 結構驗證，並對照 `HANDOFF.md` 中的回歸測試清單逐項驗證。
