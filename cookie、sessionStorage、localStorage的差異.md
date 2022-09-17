因為http協議為無狀態通訊協定 所以需要cookie等來儲存資訊在瀏覽器

## **Cookie（關閉後清除或可設定時效性）**

比較常用的場景就是判斷用戶是否登錄針對登錄過的用戶，服務器端會在他登錄時往Cookie 插入一段加密過的辨識碼，下次只要讀取這個值就可以判斷用戶是否登錄

- Session 管理帳號登入、購物車、遊戲分數，或任何其他伺服器應該記住的資訊
- 個人化使用者設定、佈景主題，以及其他設定
- 追蹤記錄並分析使用者行為

## **LocalStorage （永久儲存）/ SessionStorage（關閉後清除）**

是HTML5提供兩種在客戶端儲存資料的方法，彌補了cookie儲存量小、不適用於大量資料本地儲存的問題。從字面上的意思就可以看出，sessionStorage將資料儲存在session中，瀏覽器關閉也就沒了；而localStorage則一直將資料儲存在客戶端本地； 不管是sessionStorage，還是localStorage，可使用的API都相同。

- 都是使用 key / value pair 的方式 給值或取值
- 大小預設有 5mb
- 每次 request 不會帶上

![image](https://user-images.githubusercontent.com/58504170/190847226-9b05a6ef-a5ca-4d7e-b6ac-c6b5e86b74c7.png)

[[Cookie、LocalStorage、SessionStorage 差異](https://medium.com/@bebebobohaha/cookie-localstorage-sessionstorage-%E5%B7%AE%E7%95%B0-9e1d5df3dd7f)](https://medium.com/@bebebobohaha/cookie-localstorage-sessionstorage-%E5%B7%AE%E7%95%B0-9e1d5df3dd7f)

session based authentication 目前常用 用cookie來存一個sessionID

最安全HttpOnly打勾 把Cookie