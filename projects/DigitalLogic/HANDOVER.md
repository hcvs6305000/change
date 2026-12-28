# DigitalLogic 專案交接文檔

- **最後更新時間**：2026-12-28 15:01 (UTC+8)
- **工作目錄**：`c:\Users\lung\Documents\antigrevipti\數位邏輯`
  - 獨立部署專案：`數位邏輯/digital-logic-site/`（Vercel 正式站：https://digital-logic-site.vercel.app/digital-logic/ ）
  - 多科目整合平台：`數位邏輯/MTS-main/MTS-main/`
- **目前狀態**：已完成（獨立站已完成資安正規化並部署至 Vercel 正式環境且驗證通過）

---

## 1. 專案目標與目前階段

維護與強化「數位邏輯」課程互動教學網站（含 U01–U08 單元講義、互動實驗室、評分表、加權學期成績表，以及 `MTS-main` 整合平台）。目前已完成全站資安正規化、自動化單元測試，並將獨立版 `digital-logic-site` 部署上線至 Vercel 正式環境。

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
- **獨立站正式部署與驗證**：
  - 依使用者決策，獨立版 `digital-logic-site` 維持公開（不加裝登入閘門）。
  - 部署至 Vercel 正式環境：`https://digital-logic-site.vercel.app/digital-logic/`（Deployment ID：`dpl_DPEBnK4YzfrUkWH1VrTbbef5zTLq`，狀態 `READY`）。
  - 實測線上回傳 `HTTP 200 OK`，確認 7 項安全標頭（CSP、HSTS、X-Content-Type-Options、X-Frame-Options、Referrer-Policy、Permissions-Policy、X-Robots-Tag）皆已正確生效。

---

## 3. 尚未解決的問題與待決策事項

1. **`MTS-main` 整合平台是否需要同步推送／部署？**
   - **背景**：`數位邏輯/MTS-main/MTS-main/` 已同步套用全套前端資安強化、`vercel.json`、`middleware.js`、`login.html` 與 `local-server.mjs` 修補，但本次僅部署獨立版 `digital-logic-site`。
   - **可行選項**：
     - A. 若 `MTS-main` 僅為本機參考範本，維持現狀即可。
     - B. 若 `MTS-main` 有對應的遠端 Git / Vercel 專案，於下次工作時同步推送與部署。

---

## 4. 待辦事項（Next Steps）

1. 確認是否需要同步部署 `MTS-main` 整合平台。
2. 後續若新增數位邏輯單元或互動實驗室功能，皆沿用 `engine/security.js` 工具並遵循既定 CSP 白名單。

---

## 5. 重要決策與注意事項

- **獨立站權限決策（2026-12-28 確認）**：`digital-logic-site` 保持公開，不加裝 `middleware.js` 登入閘門（評分資料僅存於瀏覽器 `localStorage`）。
- **Windows 部署指令注意**：PowerShell 預設封鎖 `vercel.ps1`，部署時改執行 `vercel.cmd --prod --yes`。
- `digital-logic-site` 與 `MTS-main/MTS-main` 的 `engine/` 幾乎共用同一套程式碼，唯一差異在 `catalog-page.js` 第 30 行（「← 全部科目」返回連結的條件顯示），同步修改時需保留此差異。
- `digital-logic-site` 僅載入 Google Fonts 與 YouTube nocookie，CSP 不需開放 `cdn.jsdelivr.net`；`MTS-main` 因 3D 互動單元使用 Three.js，CSP 保留 `https://cdn.jsdelivr.net`。

---

## 6. 關鍵檔案與常用指令

- `數位邏輯/digital-logic-site/vercel.json` — 獨立站安全標頭與 CSP 設定
- `數位邏輯/digital-logic-site/engine/security.js` — 共用前端資安工具
- `數位邏輯/MTS-main/MTS-main/middleware.js` — Vercel Routing Middleware 登入閘門
- `數位邏輯/MTS-main/MTS-main/local-server.mjs` — 本機測試伺服器（`node local-server.mjs`）
- 獨立站部署指令（於 `數位邏輯/digital-logic-site` 執行）：`vercel.cmd --prod --yes`

---

## 7. 最近交接記錄

- [logs/2026-12-28.md](logs/2026-12-28.md)
