# 專案交接同步庫 (change)

此 repository 用於跨裝置、跨對話同步個人所有專案的開發進度、交接文檔與對話記錄。

## 目錄結構

```text
change/
├── README.md
├── templates/
│   └── HANDOVER_TEMPLATE.md
└── projects/
    └── <專案名稱>/
        ├── HANDOVER.md          # 該專案的最新進度與交接摘要（每次「交接」覆蓋更新）
        └── logs/
            └── YYYY-MM-DD.md    # 依日期紀錄的詳細交接與對話摘要（同日多次交接會附加段落）
```

## 使用方式

- **「交接」**：整理目前專案的進度、已完成事項、**尚未解決的問題與待決策事項**、待辦事項、重要決策與對話摘要，更新至 `projects/<專案名稱>/HANDOVER.md`，並將本次詳細記錄寫入/附加至 `projects/<專案名稱>/logs/YYYY-MM-DD.md`。
- **「工作」**：讀取 `projects/<專案名稱>/HANDOVER.md`（必要時搭配最近一次 `logs/`），快速恢復專案上下文，並**優先列出先前尚未解決的問題與待決策事項，讓使用者先下判斷**再開始執行。