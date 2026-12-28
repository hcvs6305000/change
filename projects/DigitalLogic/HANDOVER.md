# DigitalLogic 專案交接文檔

- **最後更新時間**：2026-12-28 14:49 (UTC+8)
- **工作目錄**：`c:\Users\lung\Documents\antigrevipti\數位邏輯`
  - 獨立部署專案：`數位邏輯/digital-logic-site/`（Vercel 專案：`digital-logic-site`）
  - 多科目整合平台：`數位邏輯/MTS-main/MTS-main/`
- **目前狀態**：進行中（已完成資安正規化，待確認後續部署與權限設定）

---

## 1. 專案目標與目前階段

維護與強化「數位邏輯」課程互動教學網站（含 U01–U08 單元講義、互動實驗室、評分表、加權學期成績表，以及 `MTS-main` 整合平台）。目前已完成全站資安正規化與自動化驗證，並建立遠端交接專案 `DigitalLogic`。

---

## 2. 本次完成事項

- **HTTP 安全標頭與防索引**：
  - 更新 `digital-logic-site/vercel.json` 與 `MTS-main/MTS-main/vercel.json`，補齊 `X-Robots-Tag: noindex, nofollow`、`X-Content-Type-Options: nosniff`、`X-Frame-Options: SAMEORIGIN`、`Referrer-Policy`、`Permissions-Policy`、`Strict-Transport-Security` 與 `Content-Security-Policy`。
  - 補齊兩專案 `.gitignore`（排除 `.env`、`.env.*`、`node_modules/`、`*.log` 等）。
- **新增共用前端資安模組**：
  - 建立 `engine/security.js`（兩專案同步），提供 `esc()`（含單引號跳脫）、`safeUrl()`（協定白名單）、`csvCell()`（CSV 公式注入防護）與 `isSafeKey()`（Prototype Pollution 防護）。
- **前端模組 XSS、CSV 注入與權限隔離強化**：
  - 強化 `catalog-page.js`、`unit-doc.js`、`score-form.js`、`gradebook-weighted.js`、`gradebook.js`、`lesson-player.js`、`video-mode.js`（兩專案同步），以及 `MTS-main` 的 `workshop-page.js`、`channel-page.js`。
  - `score-form.js` 於學生身分（`course_role=student`）隱藏「老師評分（全班）」分頁。
- **登入閘門與本機伺服器強化（`MTS-main`）**：
  - `middleware.js` / `login.html`：修補 `safeNext` 反斜線繞過（`/\evil.com`）Open Redirect、加入 `POST /login/` Origin CSRF 檢查與 `formData()` 異常處理、補上 `Cache-Control: no-store`、`TEACHER_ONLY` 改為不分大小寫且涵蓋結尾斜線。
  - `local-server.mjs`：修補 `startsWith` Path Traversal、捕捉 `decodeURIComponent` 防 DoS、封鎖隱藏檔與伺服器設定檔、限制 `GET`/`HEAD`、補上安全標頭並移除 404 路徑反射。
- **自動化驗證**：
  - 通過 `vercel.json` JSON 驗證、20 支 `.js`/`.mjs` 語法檢查、`security.js` 與 `middleware.js` 單元測試。

---

## 3. 尚未解決的問題與待決策事項

1. **獨立版 `digital-logic-site` 是否要加上登入閘門（`middleware.js` + `login.html`）？**
   - **背景**：目前只有 `MTS-main` 有密碼登入閘門，`digital-logic-site` 為公開存取（包含 `grades.html` 與 `score.html`）。
   - **影響**：若直接加入 `middleware.js` 但 Vercel 未設定 `SITE_PASSWORD` 環境變數，全站將會被鎖住無法進入。
   - **可行選項**：
     - A. 保持公開（適合純教學示範，評分資料只存於使用者瀏覽器 `localStorage`）。
     - B. 複製已強化的 `middleware.js` + `login.html` 到 `digital-logic-site`，並在 Vercel 設定 `SITE_PASSWORD`（及選用 `STUDENT_PASSWORD` / `STUDENT_WINDOWS`）。
2. **資安正規化完成後，是否立即部署更新到 Vercel？**
   - **背景**：目前修改皆位於本機 `數位邏輯/`，尚未推送／部署至 Vercel 正式站。
   - **可行選項**：
     - A. 先在瀏覽器本機實測 `digital-logic-site` 與互動實驗室，確認 CSP 無誤報後再部署。
     - B. 直接執行 Vercel 部署。

---

## 4. 待辦事項（Next Steps）

1. 確認上述待決策事項（`digital-logic-site` 是否加登入閘門、部署時機）。
2. 依決策實作登入保護或進行本機瀏覽器驗證（檢查 Console 無 CSP 違規）。
3. 部署更新至 Vercel 並確認正式站安全標頭生效。

---

## 5. 重要決策與注意事項

- `digital-logic-site` 與 `MTS-main/MTS-main` 的 `engine/` 幾乎共用同一套程式碼，唯一差異在 `catalog-page.js` 第 30 行（「← 全部科目」返回連結的條件顯示），同步修改時需保留此差異。
- `digital-logic-site` 僅載入 Google Fonts 與 YouTube nocookie，不需在 CSP 開放 `cdn.jsdelivr.net`；`MTS-main` 因 3D 互動單元使用 Three.js，CSP 保留 `https://cdn.jsdelivr.net`。

---

## 6. 關鍵檔案與常用指令

- `數位邏輯/digital-logic-site/vercel.json` — 獨立站安全標頭與 CSP 設定
- `數位邏輯/digital-logic-site/engine/security.js` — 共用前端資安工具
- `數位邏輯/MTS-main/MTS-main/middleware.js` — Vercel Routing Middleware 登入閘門
- `數位邏輯/MTS-main/MTS-main/local-server.mjs` — 本機測試伺服器（`node local-server.mjs`）

---

## 7. 最近交接記錄

- [logs/2026-12-28.md](logs/2026-12-28.md)
