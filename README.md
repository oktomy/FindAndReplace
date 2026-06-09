# Find and Replace

> 一個適用於 Windows 的檔案批次搜尋與取代工具，支援正規表達式、多目錄遞迴、字元編碼自動偵測，以及命令列自動化執行。

---

## ✨ 功能特色

- 📁 **目錄/檔案搜尋** — 支援單一檔案或整個目錄樹的批次搜尋
- 🔤 **正規表達式（Regex）** — 完整支援 .NET Regex 語法
- 🔡 **字元編碼自動偵測** — 自動識別 UTF-8、Big5 等編碼，或手動指定
- 🔁 **批次取代** — 直接修改原始檔案，支援多檔同時處理
- 📅 **保留修改日期** — 取代後可維持檔案原始時間戳，不影響版控判斷
- 🔍 **Regex 條件產生器** — 以視覺化介面組合多關鍵字 AND/OR 搜尋規則，自動產生 Regex
- 💻 **命令列模式** — 可整合至批次檔（`.bat`）或 PowerShell 腳本進行自動化排程
- 📋 **搜尋結果預覽** — 點擊結果列即可預覽符合行的上下文，並高亮標示符合文字
- 💾 **設定自動儲存** — 所有欄位設定於下次開啟時自動還原

---

## 🖥️ 系統需求

| 項目 | 需求 |
|------|------|
| 作業系統 | Windows 7 / 10 / 11 |
| .NET Framework | 4.7.2 以上 |

---

## 🚀 快速開始

### GUI 模式

1. 執行 `fnr.exe`
2. 在 **Dir** 欄位選擇目標目錄
3. 在 **搜尋條件** 輸入要尋找的文字
4. 點擊 **搜尋** 確認結果，再點擊 **原檔取代** 執行取代

### 命令列模式

```bat
fnr.exe --cl --find "搜尋字串" --replace "取代字串" --dir "C:\Projects" --fileMask "*.*" --includeSubDirectories
```

**常用參數：**

| 參數 | 說明 |
|------|------|
| `--cl` | 啟用命令列模式（必填） |
| `--find` | 搜尋字串（必填） |
| `--dir` | 目錄路徑（必填） |
| `--fileMask` | 檔案遮罩，如 `*.*`、`*.txt` |
| `--replace` | 取代字串（省略則僅搜尋） |
| `--includeSubDirectories` | 包含子目錄 |
| `--caseSensitive` | 區分大小寫 |
| `--useRegEx` | 啟用正規表達式 |
| `--excludeDir` | 排除指定子目錄（逗號分隔） |
| `--KeepModifiedDate` | 取代後保留原始修改日期 |
| `--useEscapeChars` | 啟用跳脫字元（`\n`、`\t`） |
| `--alwaysUseEncoding` | 強制指定字元編碼 |
| `--logFile` | 輸出結果至指定 log 檔 |
| `--silent` | 抑制命令視窗輸出 |

---

## 📖 詳細使用說明

請參閱 **[完整使用者說明文件](FindAndReplace.App/README.md)**，內容包含：

- 所有設定選項的完整說明與操作邏輯
- Regex 條件產生器的使用方式
- 結果表格與 Preview 的互動操作
- 6 個實際使用情境範例

---

## 🏗️ 專案結構

```
FindAndReplace/
├── FindAndReplace/          # 核心函式庫（搜尋、取代、編碼偵測）
│   ├── Finder.cs            # 搜尋邏輯
│   ├── Replacer.cs          # 取代邏輯
│   ├── FileGetter.cs        # 檔案列舉
│   ├── EncodingDetector.cs  # 編碼自動偵測
│   └── Utils.cs             # 共用工具
├── FindAndReplace.App/      # WinForms GUI 主程式
│   ├── MainForm.cs          # 主視窗邏輯
│   ├── CommandLineOptions.cs # 命令列參數定義
│   └── README.md            # 完整使用說明
└── EncodingTools/           # 編碼工具函式庫
```

---

## 📝 授權

本專案以原始碼形式提供，歡迎自由使用與修改。
