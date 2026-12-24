# 專案交接文檔：工作文件

- **最後更新時間**：2026-12-24 11:10 (UTC+8)
- **工作目錄**：`c:\Users\lung\Documents\antigrevipti\工作文件`
- **關聯 Repo**：`hcvs6305000/doc`（Private，描述：工作文件，https://github.com/hcvs6305000/doc）
- **目前狀態**：進行中

---

## 1. 專案目標與目前階段

建立集中管理「工作文件」的本機目錄與 GitHub 私人儲存庫（`hcvs6305000/doc`），用於產出、整理與備份各類行政及教學文件。目前已完成儲存庫建置、LibreOffice 安裝，以及首份正式「家長同意書」（Word / HTML / Markdown 三版本）的製作與遠端同步。

---

## 2. 本次完成事項

1. **檢視交接儲存庫狀態**：檢查 `hcvs6305000/change` 的目錄結構、最近 commits 與 GitHub Pages / PWA 設定狀態。
2. **建立並命名專案儲存庫**：建立 Private Repo `hcvs6305000/work-docs`，後依需求更名為 **`hcvs6305000/doc`**（Description：`工作文件`），並初始化提交 `README.md`（`4158729`）與 `.gitignore`（`de9c634`）。
3. **製作標準格式家長同意書**：
   - 主題：學生返校加強程式設計暨協助科內整理儀器
   - 日期與時間：中華民國 116 年 1 月 20 日（2027-01-20，星期三）13:00–16:00
   - 地點與主辦：海青資訊科 7301 教室／海青資訊科／陳勇志 老師（聯絡電話已完整填寫於私人 repo 與本機檔案中）
   - 欄位：標準通知聯、虛線裁切線、資訊科班級座號、學生姓名、學生與家長同意勾選及簽名欄位、關係、緊急聯絡電話、備註、填寫日期。
   - 產出並同步至 `hcvs6305000/doc`：
     - `家長同意書_2027-01-20.docx`（commit `0992c5f`，A4 標楷體標準 Word 檔）
     - `家長同意書_2027-01-20.html`（commit `4256069`，可列印 A4 網頁版）
     - `家長同意書_2027-01-20.md`（commit `7d21a36`，Markdown 純文字版）
4. **安裝本機 Office 檢視／編輯軟體**：透過 `winget` 安裝 **LibreOffice 26.8.4.1**，並以 LibreOffice 開啟 `家長同意書_2027-01-20.docx` 完成檢查。

---

## 3. 尚未解決的問題與待決策事項

1. **本機尚未安裝 `git` 指令**
   - **現象與影響**：目前環境 PATH 無 `git`，本地資料夾沒有 `.git` 追蹤，皆透過 `gh api` 逐檔上傳。
   - **選項**：
     - A. 維持透過 `gh api` 同步（免裝 Git）。
     - B. 安裝 Git for Windows 並將本地資料夾綁定 `hcvs6305000/doc` 的 `origin`，方便日後批次管理與版本比對。
2. **`hcvs6305000/doc` 的檔案分類結構**
   - **現象與影響**：目前檔案直接放在根目錄，若未來累積多份文件可能會較雜亂。
   - **選項**：維持根目錄平放，或依年份／類型建立子資料夾（如 `2027/`、`家長同意書/`）。
3. **`hcvs6305000/change` 為 Public Repo 的個資控管**
   - **現象與影響**：因啟用 GitHub Pages，`change` 目前為公開儲存庫（本次交接已刻意不在 `change` 記錄老師完整手機號碼）。
   - **選項**：維持在 `change` 僅記錄去識別化進度摘要（敏感資料僅放 Private 的 `doc`），或評估調整 `change` 可見性。
4. **LibreOffice 安裝後的系統重啟**
   - **現象與影響**：`winget` 安裝完成後提示重開機完成收尾（目前 `soffice.exe` 已可正常開啟編輯）。下次方便時重開機即可。

---

## 4. 待辦事項（Next Steps）

1. 確認上述待決策事項（是否安裝 Git、檔案分類方式）。
2. 依後續行政／教學需求新增其他工作文件並同步至 `hcvs6305000/doc`。

---

## 5. 重要決策與注意事項

- GitHub Repo 名稱不支援中文字元，決議使用 `hcvs6305000/doc`，將「工作文件」設為 Description，並保持 **Private**。
- 指導老師姓名為「**陳勇志**」（勇敢的勇）。
- 本機無 Python / MS Word 環境，`.docx` 係以 PowerShell `System.IO.Compression.ZipArchive`（使用 forward slash 路徑）直接產生標準 OOXML，確保 Word 與 LibreOffice 皆可正常開啟。

---

## 6. 關鍵檔案與常用指令

- 本機工作區：`c:\Users\lung\Documents\antigrevipti\工作文件`
  - `README.md`、`.gitignore`
  - `家長同意書_2027-01-20.docx` / `.html` / `.md`
- 以 LibreOffice 開啟 Word 檔：
  ```powershell
  Start-Process 'C:\Program Files\LibreOffice\program\soffice.exe' '"c:\Users\lung\Documents\antigrevipti\工作文件\家長同意書_2027-01-20.docx"'
  ```

---

## 7. 最近交接記錄

- [2026-12-24 交接記錄](logs/2026-12-24.md)