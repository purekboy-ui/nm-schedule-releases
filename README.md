# 核醫排程工作站 NM-Schedule

Windows Portable 核醫排程工作站的正式發行下載區，提供版本說明、完整程式包與更新資訊。

**[下載最新正式版](https://github.com/purekboy-ui/nm-schedule-releases/releases/latest)** — 不需登入 GitHub 或 Google 帳號。

## 本版變更

- **排程列印**　預覽與紙本內文固定 9 點。切換螢幕字級不會改變列印字級和分頁。
- **A4 分頁**　依實際列高排版，只有最後一頁補空格。超長備註跨頁時標示「備註（續）」與病歷號。
- **每日排程**　可搜尋當日備註，按「定位」回到整天名單。欄名列可直接新增案件。

## 原機更新

**先儲存並確認備份成功**，記下「軟體更新」顯示的實際資料位置。關閉程式，將原程式及完整資料夾備存到院方核准的位置。

- **v2027.2.0 至 v2027.7.0**　從原捷徑重開，在「軟體更新」按「檢查更新」，看到 v2027.8.0 後按「更新並重新啟動」。
- **v0.32.1 或 v2027.1.0**　下載[原機更新包](https://github.com/purekboy-ui/nm-schedule-releases/releases/download/v2027.8.0/NM-Schedule-v2027.8.0-update.zip)，只替換原目錄中的 `nm-schedule.exe`，保留 `data`、`WebView2Loader.dll` 和 `update-config.json`。

使用同一台電腦、同一個 Windows 帳戶及原捷徑。重開後到「關於軟體 → 軟體更新」核對 v2027.8.0 和原資料位置，確認舊排程、未來排程、異動、Ra-223 療程、範本和備份設定。資料空白或路徑不同時，請停止輸入並聯絡資訊室，勿重新匯入或覆寫備份。

沿用原工作區與備份設定。請保留升級前成對的程式與資料，勿用舊版直接開啟更新後的工作區。

[原機更新核對單（A4 PDF）](https://github.com/purekboy-ui/nm-schedule-releases/releases/download/v2027.8.0/NM-Schedule-v2027.8.0-checklist.pdf)　｜　[新電腦完整安裝包](https://github.com/purekboy-ui/nm-schedule-releases/releases/download/v2027.8.0/NM-Schedule-v2027.8.0-portable.zip)

程式內更新會核對清單簽章與主程式雜湊。本版未使用 Windows Authenticode 簽章，若院方限制執行，請洽資訊室。

## Ra-223 排程

同一療程前後兩次注射至少須相隔 28 天。單針改期會同時檢查前一針與下一針，略過已取消和暫停的空格。整批改期及恢復也會檢查間隔。舊資料若已有不足 28 天的預約，會保留原日期，請到「六針總表」核對提醒。

點選針次即可整批改期或暫停，從最早的暫停針次恢復。保留手填評估日。使用暫停功能後，舊版無法辨識新增的暫停欄位。請先備存原程式及實際資料夾，勿用舊版開啟含暫停紀錄的工作區或備份。

## 個人年曆與自動備份

在「Ra-223 月曆 → 列印」選擇單一個案，先確認預覽和頁數，再按「選擇印表機並列印」。請妥善保管含有電話及病歷號的紙張。

舊設定維持原樣。請在「設定與備份 → 資料備份」選擇限權的 NAS 專用目錄，按「啟用自動備份」。啟用後會自動儲存已套用的異動，並在背景備份。換機用「檢查或還原備份」選回原位置。請一起保存 NM-Schedule-Keys 及 NM-Schedule-auto 目錄，能讀取兩者的人均可還原。舊 .nm.age 加密檔仍需舊復原碼。

## 初次安裝

在最新 Release 的 Assets 下載 `-portable.zip`，完整解壓縮到可寫入的資料夾，再開啟 `nm-schedule.exe`。GitHub 自動產生的 Source code 壓縮檔不含程式。醫院電腦的軟體執行、防毒與網路政策仍依資訊室規定。

## 版本號

2027 系列首版為 v2027.1.0，依序為產品年度、正式發行序號、修補序號。內部測試不升正式版號。

本 repo 只提供正式發行檔與說明，不含病人或工作資料。原始碼備份另行管理。

## 檔案完整性與版本檢查

每個 Release 附 Portable ZIP 與 `SHA256SUMS-v2027.8.0.txt`，便於核對下載完整性。`latest.json` 與 `latest.json.sig` 供程式使用既有 RSA 公鑰驗證版本資訊。雜湊或版本資訊簽章不等於 Windows Authenticode 簽章，也不保證防毒允許執行。

正式入口固定為 `/releases/latest`；後續版本沿用同一入口。
