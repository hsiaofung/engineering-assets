**翻譯（繁體中文）：**

### 探索 GET 請求

市面上有許多工具可用來探索和與 REST API 互動，你甚至可以直接透過終端機使用 CURL 來操作。

練習檔案的 codespace 已預先安裝 VS Code 的 REST Client 擴充功能，讓你可以建立請求並儲存以便日後使用。當你開啟任何副檔名為 `.http` 或 `.rest` 的檔案時，REST Client 就會自動啟用。在練習檔案中，已提供一個起始檔案：`requests.http`。你可以自由建立更多這類檔案。

接下來，我們就用這個擴充功能來探索 GET 請求。

### 讓 REST API 可供 VS Code 使用

在查詢 REST API 之前，你需要先讓它可供 VS Code 存取。這需要將連接埠從 Private 改為 Public：

1. 在底部面板選擇 **Ports** 分頁。
2. 找到 `8000` 連接埠的那一列。
3. 在「Visibility」欄位中，右鍵點擊「Private」。
4. 在彈出選單中選擇「Port Visibility → Public」。

### 設定 REST API URL 的變數

REST Client VS Code 擴充功能支援[變數](https://marketplace.visualstudio.com/items?itemName=humao.rest-client#variables)。這些變數讓你可以快速修改內容，而不必重複輸入。由於 codespace 自動產生的 REST API URL 又長又不好記，將它設成變數會讓操作方便許多。

最簡單的方式是在同一個檔案中定義並使用變數：

1. 在底部面板選擇 **Ports** 分頁。
2. 找到 `8000` 連接埠的那一列。
3. 在「Forwarded Address」欄位中複製 URL。
4. 開啟 `requests.http` 檔案。
5. 在檔案最上方輸入 `@baseURL`，接著空一格，然後貼上剛剛複製的 URL。

之後你就可以這樣使用變數：`{{baseURL}}`。

你可以使用 `@` 符號加上變數名稱，建立任意數量的變數。

對於多檔案專案，你也可以將變數設定在 `.vscode/settings.json` 檔案中。如果這樣做，記得先從你的檔案中移除重複的變數，以免發生衝突。

1. 在設定檔中找到這個屬性：
   ```json
   "rest-client.environmentVariables": {
     "local": {}
   }
   ```
2. 將游標放在 `"local"` 後面的大括號內，建立新的一行，並加入以下內容：`"baseURL": "[你的隨機網址]"`，同時記得移除 URL 結尾的 `/`：
   ```json
   "rest-client.environmentVariables": {
     "local": {
       "baseURL": "https://some-random-name-8000.app.github.dev"
     }
   }
   ```
3. 開啟 `requests.http`。
4. 在編輯器最底部的狀態列中，點擊「No Environment」。這會在編輯器最上方開啟一個選擇器。
5. 在選擇器中選擇「local」。
6. 在檔案中，以相同方式使用變數：`{{baseURL}}`。

### 從 REST API 取得使用者清單

要從 REST API 取得所有使用者的清單，你需要向 `/users` 端點發送 GET 請求：

1. 開啟 `requests.http` 檔案。
2. 輸入 `GET`，接著是 `baseURL` 變數（或直接貼上 REST API URL），再加上 `/users` 端點，例如：`GET {{baseURL}}/users`。
3. 點擊請求正上方的「Send request」按鈕，右側會開啟新的面板顯示 REST 回應。

回應分頁會顯示標頭（headers）和回應主體（response body）。

**注意：** 因為你使用的是 GitHub Codespaces，標頭中會有一個非常長的 Set-Cookie 值，你需要往下捲動才能看到回應主體。

### 根據使用者 ID 取得特定使用者

要取得特定使用者，GET 請求需要包含使用者 ID。

1. 在回應主體中，複製 `userID` 欄位的值。
2. 在 `requests.http` 中建立幾行空行，然後加入新的請求：
   `GET {{baseURL}}/users/[userID]`。
3. 選擇「Send Request」，回應面板就會更新。

### REST API 中的 GET 端點

現在你已經知道如何使用 REST Client 發送 GET 請求，可以開始探索這個 API 並嘗試不同的請求。所有可用的 GET 端點都會列在 FastAPI UI 中。供參考，這些端點包括：

- `GET /users/` — 取得所有使用者
- `GET /users/{user_id}` — 根據 ID 取得指定使用者
- `GET /books/` — 取得所有書籍
- `GET /books/{isbn}` — 根據 ISBN 取得指定書籍