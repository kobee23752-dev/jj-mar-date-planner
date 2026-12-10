# JJ & Mar 約會空檔小幫手

兩個人各自上傳 Google 日曆匯出檔（.ics 或 .zip），網頁會把雙方行程分成三條時間軸（Mar、JJ、一起有空），並提供約會許願池，可以把想去的地方排進共同空檔。頁首顯示合照與在一起的天數（2026-11-15 起）。

- 線上版（Claude Artifact）：https://claude.ai/artifact/U5outbMGpYCunwP6PAJtaX
- 單一檔案 `index.html`，日曆在瀏覽器內解析。

網址加上 `#r-房間密碼` 會用 Firebase 即時資料庫兩人共用（日曆、許願池、合照）；沒有房間密碼時是單機模式，資料只存在這台裝置。房間密碼不放在這個 repo。
