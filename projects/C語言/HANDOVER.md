# C語言 交接文檔

- **最後更新**：2026-12-24 09:43 (UTC+8)
- **工作目錄 / Repo**：`c:\Users\lung\Documents\antigrevipti\C語言`（Vercel 專案：`hcvs-c`）
- **目前狀態**：待測試（本機前端＋API 中介層已就緒，待進行功能測試與 Notion 連線設定）

## 1. 專案目標與目前階段
- **目標**：為高職資訊科一年級（HCVS）打造的「C 語言互動式教學與作業管理平台」（16 週 × 每週 3 堂課，共 48 節），提供免安裝開發環境的瀏覽器 C 語言模擬器、5 種視覺化互動實驗室、隨堂測驗、學生作業繳交（IndexedDB + Notion 雲端同步）與教師批改後台。
- **目前階段**：已完成專案完整架構盤點，並解決 Windows 本機無法直接跑 `vercel dev` 的問題，改由 Vite 開發伺服器內建 `/api/*` 中介層直接執行 Vercel Serverless Functions，目前在 `http://localhost:5173/` 可同時測試前端與 API。

## 2. 本次完成事項
- [x] 完成 `C語言` 專案全架構閱讀與盤點（React 19 + TypeScript + Vite 8 + Tailwind v4 + Vercel Serverless Functions）。
- [x] 在 `vite.config.ts` 新增開發專用外掛 `localVercelApiPlugin()`（`apply: 'serve'`），於本機 `vite` 開發伺服器掛載 `/api/*` 路由，自動載入 `.env` / `.env.local` 並透過 `server.ssrLoadModule` 執行 `api/teacher-login.ts`、`api/submissions.ts`、`api/grade.ts`。
- [x] 驗證 `npm.cmd run build`（`tsc -b && vite build`）通過零錯誤，確認正式建置不受影響。
- [x] 啟動本機開發伺服器 `http://localhost:5173/` 並實測 `GET /api/teacher-login` 與 `GET /api/submissions` 均正常回傳 JSON。

## 3. 待辦事項（Next Steps）
- [ ] **資安修補（高優先）**：將 `.env` 加入 `.gitignore`（目前僅忽略 `*.local`），並整理根目錄 `.env` 中非標準格式的純文字筆記與明文 Notion API Key，改將標準 `KEY=VALUE` 移至 `.env.local`。
- [ ] **本機 Notion 雲端連線實測**：於 `.env.local` 設定 `NOTION_TOKEN` 與 `NOTION_DATABASE_ID` 後重啟開發伺服器，完整測試學生繳交作業、成績同步與教師後台批改寫回 Notion。
- [ ] **功能驗證**：測試 16 週課程切換、瀏覽器 C 語言模擬器（`cSimulator.ts`）、5 種互動實驗室（`InteractiveLab.tsx`）與教師登入後台（預設 `teacher` / `hcvs2026`）。
- [ ] **Notion 查詢分頁修補**：`api/submissions.ts` 目前查詢 Notion 僅設 `page_size: 100` 且未處理 `next_cursor`，若全班累計超過 100 筆作業需補上分頁遞迴。
- [ ] **文件與專案整潔**：更新 `README.md`（目前仍為 Vite 範本）、修正 `package.json` 的 `name`（目前為 `"c-"`）並視需要清理未用範本圖檔。

## 4. 重要決策與注意事項
- **Windows `vercel dev` 限制與解法**：本機 Vercel CLI 68.6.0 使用 `builders-vlt` 快取建立 symlink，在未開啟 Windows 開發人員模式時會報 `EPERM: operation not permitted, symlink`。已決議採用 **方案 3**：在 `vite.config.ts` 以 `localVercelApiPlugin`（`apply: 'serve'`）於本機開發時直接代理執行 `api/*.ts`，不影響 Vercel 正式部署。
- **PowerShell 執行原則**：本機 Windows PowerShell 禁止載入 `npm.ps1`，執行 npm 指令時請使用 `npm.cmd`。
- **C 語言模擬器邊界**：`src/utils/cSimulator.ts` 為教學用正則轉譯器（C → JS），內建 `MAX_STEPS = 50,000` 防無窮迴圈；進階指標、複雜 `struct` 或 `fopen` 檔案讀寫僅有限支援。

## 5. 關鍵檔案與指令
- **核心設定與本機 API 中介層**：`vite.config.ts`、`vercel.json`、`package.json`
- **後端 Serverless API**：`api/_lib.ts`、`api/teacher-login.ts`、`api/submissions.ts`、`api/grade.ts`
- **前端核心**：`src/App.tsx`、`src/data/curriculum*.ts`、`src/utils/cSimulator.ts`、`src/utils/api.ts`、`src/utils/storage.ts`
- **常用指令**：
  - 啟動本機開發（含 `/api/*`）：`npm.cmd --prefix c:\Users\lung\Documents\antigrevipti\C語言 run dev`（預設 `http://localhost:5173/`）
  - 型別檢查與正式建置：`npm.cmd --prefix c:\Users\lung\Documents\antigrevipti\C語言 run build`
  - Lint 檢查：`npm.cmd --prefix c:\Users\lung\Documents\antigrevipti\C語言 run lint`

## 6. 最近交接記錄
- 詳見 `logs/2026-12-24.md`