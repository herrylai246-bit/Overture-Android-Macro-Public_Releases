# Overture哥のAndroid Macro

Sol's RNG 的 Android 天氣 Macro。

天氣變了就丟 Discord。走 Roblox 自己寫進 logcat 的資料，所以不是 OCR、也不用一直截圖。Eden 除外，那個遊戲不會寫進 log，只能靠畫面抓。

還在持續修穩定度跟各種手機相容，有問題再跟我講就好。

---

## 它會幹嘛

- 天氣開始 / 結束推到 Discord
- Glitched / Dreamspace / Cyberspace 會自動 `@everyone`
- 盡量抓出目前是哪個 Roblox 帳號
- 每個天氣可以單獨開關，也可以自己上傳縮圖
- Eden 過場可以另外開（畫面辨識 + 截圖通知）
- 主頁有偵測紀錄，App 裡可以測 Webhook、檢查更新

一般天氣：Corruption、Eggland、Heaven、Hell、Normal、Null、Rainy、Sand Storm、Snowy、Starfall、Windy  
稀有：Cyberspace、Dreamspace、Glitched

---

## 你需要這些

- Android 9 以上
- [Shizuku](https://shizuku.rikka.app/)
- 一個 Discord Webhook
- Roblox 開著 Sol's RNG

下載：[Releases](https://github.com/herrylai246-bit/Overture-Android-Macro-Public_Releases/releases)  
檔名是 `Overture-Android-Macro-release.apk`。安裝時如果手機擋不明來源，打開就好。

---

## 設定

1. 裝 [Shizuku](https://play.google.com/store/apps/details?id=moe.shizuku.privileged.api)，打開並啟動服務，讓它一直待在背景。
2. 打開 Macro，貼上 Webhook，按一次「測試 Webhook」。
3. 填私人伺服器連結（會出現在 Discord 訊息裡給別人點）。
4. 想關某些天氣、或換縮圖的話，去「天氣設定」。
5. 按「設定 Shizuku 權限」，再按「開始偵測」。
6. 沒動靜就按「裝置診斷」，把內容複製出來再問我。

開始後 Discord 會收到已開始。停的時候會再丟已停止，還有這次偵到哪些天氣。

---

## 模擬器

部分模擬器很容易踩雷，請先看完：

- Shizuku 一定要裝在**同一個**跑 Roblox 的實例裡
- 設定 → Other → ADB debugging 選 **Enable remote connection**
- **關掉 Eco Mode**。官方就是拿來把非前景實例降速的，Roblox 看起來還開著，天氣資料會突然停
- 不要把那個實例最小化 / 暫停。多開的話，跑 Macro 的那一個留在前景
- Macro 跟 Shizuku 都不要被省電殺掉

如果只偵到幾個天氣然後整個沒了：打開裝置診斷，看 `Last Roblox line` / `Last RPC line`。  
系統 log 還在跳、但 Roblox 那兩行停住，幾乎就是 Eco Mode 或日誌被擋。

---

## 小米 / vivo / OPPO 那些

中國品牌手機很愛擋 log，所以：

- 偵測期間 **Shizuku 不要關**
- 小米如果 Shizuku 說 ADB 權限受限：開發人員選項打開「USB 偵錯（安全設定）」，再重開 Shizuku
- vivo 如果完全讀不到 Roblox 紀錄：撥號盤打 `*#*#112#*#*`（有的機型是 `*#558#`），開「日誌 / Record Log」→ 一般 → 開始記錄

App 裡有一個「OEM 日誌相容模式」，vivo 建議開著。

---

## 常見問題

**Q: 為什麼要 Shizuku？拿掉不行嗎？**  
A: 有些手機授權一次 `READ_LOGS` 之後可以拿掉。小米、vivo、LDPlayer 通常不行，偵測時要一直開著。

**Q: 開始了但 Discord 沒東西？**  
A: 先確認人在 Sol's RNG 裡面。再按裝置診斷。還沒進遊戲、Shizuku 死了、或日誌被系統丟掉，看起來都會像「沒反應」。

**Q: Eden 呢？**  
A: 跟天氣偵測是分開的。要給螢幕擷取權限，遊戲畫面也要看得到。只通知，不會幫你收。

**Q: 我登入了 Roblox，然後 Macro 自己停了？**  
A: 那是「伺服器類型偵測」。開了之後只會在你自己的私服跑；進到公開服或別人的私服就會停，避免誤報報。不想用就登出。

**Q: 更新怎麼裝？**  
A: App 裡按檢查更新。簽章不一樣的話會請你先移除舊版，設定通常還在。

---

## 它大概怎麼動

```
Roblox 寫 [BloxstrapRPC] 進 logcat
        ↓
Shizuku 幫 Macro 讀 log
        ↓
天氣變了 → Discord
```

Eden 不走這條，走畫面。
