# 教師登入測試 v0.1

獨立 GitHub Pages 測試站。建議儲存庫：`Bio-Class-Teacher`。
將 ZIP 內的 `index.html` 放在儲存庫根目錄，Pages 設為 main / (root)。
部署後用一般瀏覽器開啟 `https://pipipopo7410.github.io/Bio-Class-Teacher/`。
使用 Google 登入，確認 UID 出現；Firebase Authentication 使用者清單也應新增該帳戶。
本版不讀寫 Realtime Database，不啟用 Analytics，不授予教師權限，不需要變更安全規則。
HTML 本機預覽只展示介面，實際登入需已授權 HTTPS 網域（或已授權 localhost）。
本版使用 Firebase CDN SDK，需要網路；採用 session persistence，關閉分頁後不保證保留登入。
真實 Google 登入、iPad Safari 與部署尚未實測。
