# Overture哥のAndroid Macro

Overture哥のAndroid Macro 透過 Android 裝置上的 Roblox 遊戲紀錄追蹤 Sol's RNG 天氣，並將天氣變化傳送到 Discord。App 亦支援私人伺服器驗證、Sinister S.／P. 通知及獨立的 Eden 畫面偵測。

**[下載 Android v1.7.2 APK（官方更新伺服器）](https://macro.114514.hk/api/download/1795089425955-8eff1afbe75b-Overture-Android-Macro-v1.7.2.apk)** · [GitHub 版本紀錄](https://github.com/herrylai246-bit/Overture-Android-Macro-Public_Releases/releases)

## 安裝與更新

- **首次安裝**：需要 Android 9 或以上、Roblox，以及一個可接收通知的 Discord Webhook。在手機下載並開啟上方 APK；如 Android 要求安裝權限，依畫面提示允許該下載來源安裝。
- **已有舊版**：在 App 內按 **檢查更新**。目前更新伺服器提供 v1.7.2，GitHub Releases 最新列出 v1.7.0。從 GitHub 安裝後亦可在 App 內更新。
- **使用模擬器**：請將 Macro、Roblox 和 Shizuku 安裝在同一個 Android 實例。APK 包含 ARM 32 位及 64 位元原生元件，模擬器需支援其中一種架構或相應的轉譯功能。

## 第一次使用

1. 安裝並啟動 Shizuku，回到 Macro 按 **設定 Shizuku 權限**。看到可開始偵測的狀態後再繼續。若 App 提示此裝置需要保持 Shizuku 開啟，請在偵測期間讓服務繼續執行。[Shizuku 官方設定指南](https://shizuku.rikka.app/guide/setup/)
2. 填入 **Discord Webhook 網址** 和 **伺服器連結**，按 **測試 Webhook**，確認訊息送達預期的頻道。伺服器連結會出現在通知中，請選擇適合分享該連結的頻道。
3. 如只希望回報本人私服，在 **伺服器類型偵測（選用）** 按 **登入 Roblox**，使用擁有該私服的帳戶。
4. 按 **開始偵測**，再開啟 Roblox 進入 Sol's RNG。之後可在 Macro 主頁查看偵測紀錄。

## 偵測與通知

| 功能 | 說明 |
| --- | --- |
| 天氣 | 記錄天氣的開始和結束。可在「天氣設定」選擇一般天氣通知及自訂縮圖。Glitched、Dreamspace 和 Cyberspace 會在 Discord 標註 `@everyone`。 |
| Sinister S.／P. | Graveyard 或 Pumpkin Moon 持續滿 3 分鐘，而且 Roblox 紀錄仍在更新時，分別推斷 Sinister S. 或 Sinister P. 出現。兩種通知可分別開關，也可指定要標註的 Discord 使用者。 |
| 私服驗證 | 開啟後，天氣及 Sinister 通知須等目前伺服器確認屬於登入帳戶才會發送。v1.7.2 可在私服驗證連續逾時三次並因此漏報天氣時，提醒一次指定的 Discord 使用者。 |
| Eden | 在 Eden 區塊獨立啟動。請保持遊戲畫面可見，並依 App 提示授權螢幕擷取。偵測到過場時可發送 Discord 通知及截圖。 |

## 排解問題

**Discord 收到測試訊息，但一直沒有天氣通知？** 開啟 **裝置診斷**，查看 `Last Roblox line` 和 `Last RPC line`。前者是最近讀到 Roblox 紀錄的時間，後者是最近讀到遊戲天氣訊息的時間。若兩者都停止更新，先確認 Shizuku 仍在執行、Roblox 仍在遊戲內。使用模擬器時，也請確認該實例沒有被暫停或受 Eco Mode 限制。

**讀到天氣，但畫面顯示正在等待私服驗證？** 保持 Macro 偵測中，使用已登入的帳戶重新加入自己的私服，讓 App 取得新的入服紀錄。

**部分手機一直讀不到 Roblox 紀錄？** 可在 App 內試用 **OEM 日誌相容模式**，再重新開始偵測。若仍有問題，回報時請附上 App 版本、Android 版本、手機或模擬器型號，以及問題發生時間。分享裝置診斷前，請先檢視內容並遮蔽私人連結及 Webhook 網址。

## 鳴謝與相關專案

鳴謝 **multiscope** 與 **j.jaram** 帶來的開發靈感。電腦使用者可參閱 [Overture哥のMulti Macro Windows 版](https://github.com/herrylai246-bit/Overture-Multi-Macro#readme)。
