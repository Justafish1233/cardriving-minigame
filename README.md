# 酒駕？別上路 — 公路安全模擬小遊戲

純 HTML、CSS、JavaScript 的響應式安全駕駛宣導小遊戲（支援手機與電腦）。GitHub Pages 可直接託管 `index.html`。

## 遊戲體驗特色

- **開頭風險說明**：於開始畫面說明喝酒開車會造成的「反應與判斷力下降」、「視線模糊與複視」及「平衡與方向感失準」。
- **延遲操控與視線模糊**：模擬酒後神經反應延遲（180ms–420ms）、畫面動態失焦模糊與重影，以及車體／視野搖晃。
- **結束自動登記與署名更名**：遊戲結束後自動先以「匿名駕駛」將成績寫入 Supabase（及本機備份）；若玩家輸入姓名簽名，則會更新該筆紀錄的 `player_name`，蓋章後跳轉至排行榜。
- **回饋表單連結**：在遊戲結束畫面以高對比醒目樣式顯示 Google 表單回饋網址。

## 啟用與更新跨裝置共用排行榜

排行榜使用 Supabase；尚未設定或無法連線時，成績會保存在目前瀏覽器的 `localStorage`。

1. 建立一個 Supabase 專案。
2. 在 Supabase SQL Editor 執行 `leaderboard.sql`（若原本已建表，重新執行即可補上只允許將「匿名駕駛」更新為玩家姓名的 `UPDATE (player_name)` 權限與 RLS policy）。
3. 從 Project Settings → API 複製 Project URL 與 anon/publishable key，填入 `leaderboard-config.js` 的 `url` 與 `publishableKey`。
4. 將 `index.html`、`leaderboard-config.js`、`leaderboard.sql` 一起部署。

前端只使用可公開的 anon/publishable key。資料表的 RLS policy 允許訪客讀取排行榜、自動新增成績，並僅允許針對尚未署名的「匿名駕駛」紀錄修改 `player_name`，無法竄改存活秒數、金幣數或他人已署名的紀錄。
