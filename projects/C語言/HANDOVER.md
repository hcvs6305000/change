# C語言 交接文檔

- **最後更新**：2026-12-24 09:47 (UTC+8)
- **工作目錄 / Repo**：`c:\Users\lung\Documents\antigrevipti\C語言`（Vercel 專案：`hcvs-c`）
- **目前狀態**：待測試（本機前端＋API 中介層已就緒，待使用者針對未解問題下判斷並測試）

## 1. 專案目標與目前階段
- **目標**：為高職資訊科一年級（HCVS）打造的「C 語言互動式教學與作業管理平台」（16 週 × 每週 3 堂課，共 48 節），提供免安裝開發環境的瀏覽器 C 語言模擬器、5 種視覺化互動實驗室、隨堂測驗、學生作業繳交（IndexedDB + Notion 雲端同步）與教師批改後台。
- **目前階段**：已完成專案全架構盤點，並透過 `vite.config.ts` 的開發用 `/api/*` 中介層繞開 Windows `vercel dev` symlink 限制，目前 `http://localhost:5173/` 可同時測試前端與 API。

## 2. 本次完成事項
- [x] 完成 `C語言` 專案全架構閱讀與風險盤點（React 19 + TypeScript + Vite 8 + Tailwind v4 + Vercel Serverless Functions）。
- [x] 在 `vite.config.ts` 新增開發專用外掛 `localVercelApiPlugin()`（`apply: 'serve'`），於本機 `vite` 開發伺服器直接載入執行 `api/teacher-login.ts`、`api/submissions.ts`、`api/grade.ts`。
- [x] 驗證 `npm.cmd run build`（`tsc -b && vite build`）通過零錯誤，並實測 `GET /api/teacher-login` 與 `GET /api/submissions` 均正常回應。
- [x] 更新全域交接規範與 `change` 範本：日後說 **「工作」** 時，務必優先條列尚未解決的問題讓使用者先下判斷。

## 3. 尚未解決的問題與待決策事項（下次「工作」優先請使用者下判斷）
> 每次說「工作」時，Agent 必須先列出以下尚未解決的問題，讓使用者決定是否處理與採行方案。

1. **`.env` 憑證外洩風險與格式異常（高優先資安問題）**
   - **現象**：根目錄 `.env` 存放非標準純文字筆記與明文 Notion API Key，且 `.gitignore` 未忽略 `.env`（僅忽略 `*.local`）。
   - **待決策**：是否要立刻將 `.env` 加入 `.gitignore`，並把標準 `NOTION_TOKEN` / `NOTION_DATABASE_ID` 移至 `.env.local`（同時將原 `.env` 備份或移除敏感筆記）？
2. **本機是否要連線真實 Notion 資料庫進行端對端測試**
   - **現象**：目前 `GET /api/submissions` 回傳 `notionConnected: false`，僅能測到教師登入 API 與本機 `localStorage` / `IndexedDB` fallback。
   - **待決策**：本機開發要連真實 Notion 測試庫、維持離線 fallback，還是建立一組測試用 Notion Database？
3. **Notion 查詢 100 筆上限未做分頁（`api/submissions.ts`）**
   - **現象**：`api/submissions.ts` 查詢 Notion 設定 `page_size: 100` 且未處理 `has_more` / `next_cursor`，全班累計超過 100 筆作業時教師後台只會看到最新 100 筆。
   - **待決策**：是否要在下次開發時一併補上 `next_cursor` 迴圈分頁？
4. **專案範本殘留清理**
   - **現象**：`README.md` 仍為 Vite 預設範本、`package.json` 的 `name` 為 `"c-"`、`src/assets/` 留有未用範本圖檔（`hero.png`、`react.svg`、`vite.svg`）。
   - **待決策**：是否需要順手整理並改寫成正式專案文件？

## 4. 待辦事項（Next Steps）
- [ ] 依使用者對上方第 3 節各項問題的判斷進行修補。
- [ ] 完成 16 週課程切換、C 語言模擬器（`cSimulator.ts`）、5 種互動實驗室（`InteractiveLab.tsx`）與教師批改後台的完整功能測試。

## 5. 重要決策與注意事項
- **Windows `vercel dev` 限制與解法**：Vercel CLI 68.6.0 在未開啟 Windows 開發人員模式時會報 `EPERM: operation not permitted, symlink`；已改用 `vite.config.ts` 內建 `localVercelApiPlugin()`（`apply: 'serve'`）於本機開發時直接執行 `api/*.ts`，對 Vercel 正式部署零影響。
- **PowerShell 執行原則**：本機 PowerShell 禁止 `npm.ps1`，請使用 `npm.cmd`。
- **C 語言模擬器邊界**：`src/utils/cSimulator.ts` 為教學用正則轉譯器（C → JS），內建 `MAX_STEPS = 50,000` 防無窮迴圈。

## 6. 關鍵檔案與指令
- **核心設定與本機 API 中介層**：`vite.config.ts`、`vercel.json`、`package.json`
- **後端 Serverless API**：`api/_lib.ts`、`api/teacher-login.ts`、`api/submissions.ts`、`api/grade.ts`
- **前端核心**：`src/App.tsx`、`src/data/curriculum*.ts`、`src/utils/cSimulator.ts`、`src/utils/api.ts`、`src/utils/storage.ts`
- **常用指令**：
  - 啟動本機開發（含 `/api/*`）：`npm.cmd --prefix c:\Users\lung\Documents\antigrevipti\C語言 run dev`（`http://localhost:5173/`）
  - 型別檢查與建置：`npm.cmd --prefix c:\Users\lung\Documents\antigrevipti\C語言 run build`

## 7. 最近交接記錄
- 詳見 `logs/2026-12-24.md`