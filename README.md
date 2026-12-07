# 剛剛數位小教室｜教師授權驗證 v0.2

## 更新與部署
- 由 v0.1 修改，保留原本 Google 登入、登出與 UID 複製。
- 登入後向 Firebase Realtime Database 發送唯讀請求 `/teachers/{目前登入 UID}`，只有布林值 true 表示授權成功；null、false 表示未授權，其他格式或讀取失敗不授權。
- 重新驗證、12 秒查詢逾時、斷線提示；不啟用 Analytics、不寫入資料、不收集學生資料。尚無課堂管理功能。
- 使用同一 Firebase 專案及原先設定好的安全規則，不須更改 Firebase。
- 解壓縮 ZIP，將 index.html、README.md 上傳至原 Bio-Class-Teacher 儲存庫 main 根目錄，覆蓋教師測試頁 v0.1。三個正式教材不動。
- GitHub Pages 部署完成後，前往 https://pipipopo7410.github.io/Bio-Class-Teacher/ ，確認頁首 v0.2，登入或按重新驗證，應顯示「教師授權驗證成功」及「已取得教師資格」。
- 本機 HTML 僅供預覽；實際登入需要已授權的 HTTPS 網域及網路。

## 測試
JavaScript 語法檢查；Node 模擬 DOM、Firebase Auth 與唯讀 HTTP 回應，測試 true、null、false、字串 true、401、500、斷線、重新驗證、登出及預覽。瀏覽器自動化受環境限制，實際 Firebase 查詢、跨帳號安全規則及 iPad 仍待實測。此版只顯示查詢當下的資格，未來所有課堂資料操作仍必須由伺服器安全規則逐次授權，不以網頁顯示作為安全邊界。
