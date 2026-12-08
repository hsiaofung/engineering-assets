**REST 與授權／驗證（REST and Authorization/Authentication）**

從 REST API 取得的回應，取決於你發出請求時所擁有的授權層級。

大多數 REST API 都提供分級存取：所有使用者都可以提交有限的 GET、HEAD 和 OPTIONS 請求；部分使用者可以提交 POST 請求；只有極少數使用者可以提交 PUT、PATCH 和 DELETE 請求。

為了快速觀察這點，我們可以對同一個資源發送兩次 HEAD 請求。

首先是未驗證的請求。在這個未驗證請求中，下方第 10 行的 Allow 標頭顯示：Allow: GET，這表示任何人都可以對此資源發送 GET 請求，但不能發送其他請求。

現在讓我們看看，如果我在請求中加入授權標頭會發生什麼事。我回到請求中，輸入 Authorization:，然後指定這是基本驗證（Basic authentication），並提供我的使用者名稱與密碼。

在繼續之前先說明：我目前使用的本地 WordPress 網站設定的是 Basic 驗證，這非常不安全。你可以看到我是以明文傳遞使用者名稱與密碼。這在任何線上環境中都絕對不會發生。

在真實世界中與 REST API（包括 WordPress REST API）互動時，通常會遇到更穩健的授權協定，例如 JSON Web Tokens（JWT）與 OAuth 2，這些協定都經過加密，並需要多層授權。

本範例使用 Basic 驗證，只是為了這個課程的簡單示範。

當我傳送帶有使用者名稱與密碼的驗證標頭，且該帳號具有完整權限時，右側的回應就會改變。

最明顯的是第 12 行，Allow 現在顯示：GET, POST, PUT, PATCH, 以及 DELETE，這等於讓我對這個資源擁有完整控制權。

另外也會出現一些額外的標頭，包括 Expires、Cache-Control 和 Keep-Alive，這些標頭會告訴客戶端：「你現在已經通過驗證並登入了，但你可能會在某個時間點被登出，屆時就必須重新登入，才能讓一切正常運作。」

不過這不是重點。真正重要的是，你可以清楚看到：當你對 REST API 進行授權後，REST API 的回應可能會大幅改變，而你能對該 REST API 執行的操作也會跟著改變。