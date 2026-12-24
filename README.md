# 核醫排程工作站 NM-Schedule

Windows Portable 核醫排程工作站的正式發行下載區，提供版本說明、完整程式包與更新資訊。

**[下載最新正式版](https://github.com/purekboy-ui/nm-schedule-releases/releases/latest)** — 不需登入 GitHub 或 Google 帳號。

## 原機更新

已使用 v2027.2.0 或 v2027.3.0 時，先備存原程式與實際資料夾，再按「軟體更新 → 更新並重新啟動」。

從 v0.32.1 或 v2027.1.0 可直接升級至 v2027.3.1。按「軟體更新」中的「檢查更新」，再按「前往下載頁面」。請選擇檔名以 `-update.zip` 結尾的更新包。

1. 先儲存並確認備份完成，記下「軟體更新」顯示的實際資料位置。關閉程式，備存完整程式和實際資料夾。
2. 解壓縮後只替換原程式目錄的 `nm-schedule.exe`。保留 `data`、`WebView2Loader.dll`、`update-config.json` 和其他設定。
3. 在同一台電腦以原 Windows 帳戶從原捷徑啟動，確認程式內的版本、資料位置、舊排程與製表人、範本、字級及備份路徑。若資料空白請先關閉並檢查路徑。

[下載原機更新核對單（A4 PDF）](https://github.com/purekboy-ui/nm-schedule-releases/releases/download/v2027.3.1/NM-Schedule-v2027.3.1-checklist.pdf)

本版首次讀取既有工作區時會建立並驗證原機加密備份。升級至 v2027.3.1 後，下次有新版可直接按「軟體更新」→「更新並重新啟動」。若院方限制執行，請洽資訊室。

## 個人年曆與自動備份

在「Ra-223 月曆 → 列印」選擇單一個案，先確認預覽和頁數，再按「選擇印表機並列印」。本次修正 Ra-223 年曆和總表可能顯示空白的問題。請妥善保管含有電話及病歷號的紙張。

舊設定維持原樣。請在「設定與備份 → 資料備份」選擇限權的 NAS 專用目錄，按「啟用自動備份」。啟用後會自動儲存已套用的異動，並在背景備份。換機用「檢查或還原備份」選回原位置。請一起保存 NM-Schedule-Keys 及 NM-Schedule-auto 目錄，能讀取兩者的人均可還原。舊 .nm.age 加密檔仍需舊復原碼。

## 初次安裝

在最新 Release 的 Assets 下載 `-portable.zip`，完整解壓縮到可寫入的資料夾，再開啟 `nm-schedule.exe`。GitHub 自動產生的 Source code 壓縮檔不含程式。醫院電腦的軟體執行、防毒與網路政策仍依資訊室規定。

## 版本號

2027 系列首版為 v2027.1.0，依序為產品年度、正式發行序號、修補序號。內部測試不升正式版號。

本 repo 只提供正式發行檔與說明，不含病人或工作資料。原始碼備份另行管理。

## 檔案完整性與版本檢查

每個 Release 附 Portable ZIP 與 `SHA256SUMS.txt`，便於核對下載完整性。`latest.json` 與 `latest.json.sig` 供程式使用既有 RSA 公鑰驗證版本資訊。雜湊或版本資訊簽章不等於 Windows Authenticode 簽章，也不保證防毒允許執行。

正式入口固定為 `/releases/latest`；後續版本沿用同一入口。
