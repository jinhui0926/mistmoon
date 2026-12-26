# 開啟 Google 登入與雲端存檔

《霧月遠征》不設定也能玩，進度會存在瀏覽器裡。完成以下步驟後，就能用 Google 帳號在電腦、手機、平板之間同步 8 個角色欄位。

需要一個 Google 帳號，約 10 分鐘，使用免費的 Spark 方案即可，不必綁定信用卡。主控台的選單名稱偶爾會調整，找不到時可用頁面上方的搜尋。

## 1. 建立專案

1. 開啟 <https://console.firebase.google.com/>，建立新專案，名稱可填 `mistmoon`。
2. Google Analytics 用不到，可以關閉。

## 2. 啟用 Google 登入

1. 進入 **Security > Authentication**，按「開始使用」。
2. 在 **Sign-in method** 分頁選 **Google**，啟用，選好支援電子郵件後儲存。
3. 在 **Settings** 分頁的 **Authorized domains** 按 **Add domain**，加入 `jinhui0926.github.io`。

少了第 3 步，登入時會出現「這個網址還沒加入 Firebase 的授權網域」。

## 3. 建立 Firestore 資料庫

1. 找到 **Firestore Database**，按「建立資料庫」。
2. 位置選離你近的地區，例如 `asia-east1`（台灣）。建立後不能更改。
3. 選 **正式版模式（production mode）**。
4. 建立後打開 **Rules（規則）** 分頁，把內容全部換成本儲存庫的 [`firestore.rules`](firestore.rules)，按「發布」。

這份規則讓每個人只能讀寫自己的角色。請不要使用「測試模式」，那會讓任何人都能讀寫資料。

## 4. 取得設定並填入遊戲

1. 到 **專案設定 > 一般 > 你的應用程式**，按 `</>` 新增網頁應用程式。名稱隨意，不必勾選 Hosting。
2. 畫面會顯示 `firebaseConfig`。打開 `index.html`，搜尋 `FIREBASE_CONFIG`，填入這四個值：

```js
const FIREBASE_CONFIG = {
  apiKey: '你的 apiKey',
  authDomain: '你的專案.firebaseapp.com',
  projectId: '你的專案 ID',
  appId: '你的 appId'
};
```

這四個值是網頁應用程式的公開識別碼，放在公開儲存庫沒有問題，資料由第 3 步的規則保護。**服務帳戶金鑰（private key 的 JSON 檔）則絕對不要放上來**，這個遊戲也用不到。

3. 存檔並推送到 GitHub，等一兩分鐘讓網頁更新。

## 5. 確認成功

1. 從 `https://jinhui0926.github.io/mistmoon/` 開啟遊戲，按「使用 Google 登入」。直接雙擊檔案開啟時無法登入，這是 Google 的限制。
2. 登入後會詢問是否把這台裝置的角色放進帳號。
3. 用手機開啟同一網址並登入，應該會看到相同的角色。

## 同步方式

- 遊玩時每 30 秒上傳一次；升級、離開遊戲、切到背景時立即上傳。
- 沒有網路時照常存在本機，下次連線再同步。
- 兩台裝置都有新的進度時，遊戲會請你選擇保留哪一份，不會自動覆蓋。

## 線上模式

`firestore.rules` 更新後要重新貼到 Firestore 的 **規則** 分頁並發布，才能使用跨裝置連線和共用倉庫的雲端同步。

Firestore 只負責找到其他玩家並交換連線資訊，遊戲資料由玩家之間直接傳送（WebRTC），所以對方可能得知你的 IP 位址。線上模式預設關閉，可以在遊戲的「隊伍」分頁開關。

## 常見問題

| 訊息 | 處理方式 |
| --- | --- |
| 這個網址還沒加入 Firebase 的授權網域 | 完成第 2 節第 3 步 |
| Firebase 專案還沒啟用 Google 登入 | 完成第 2 節第 2 步 |
| 雲端拒絕存取，請檢查 Firestore 規則 | 重新貼上 `firestore.rules` 並發布 |
| 瀏覽器擋住了登入視窗 | 允許這個網站的彈出式視窗 |
