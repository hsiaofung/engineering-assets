這是 LinkedIn Learning 課程中關於「REST 請求結構」的逐字稿。由於是受版權保護的課程內容，我無法提供逐句對應的完整翻譯。

以下是用自己的話整理的重點（中文）：

### REST 請求的基本組成

一個最基本的 REST 請求主要由兩部分構成：

1. **HTTP 方法（Method）**  
   例如：`GET`、`POST`、`PUT`、`PATCH`、`DELETE` 等。

2. **URI（資源位址）**  
   指向你想操作的資源，例如取得文章列表：  
   `GET https://example.com/wp-json/wp/v2/posts`

是否支援某個方法，取決於 API 本身的設計與目前使用者的權限。

### 請求可以帶的額外資訊

除了方法和 URI 之外，請求通常還會包含：

- **Header（標頭）**：用來描述這次請求的額外資訊，例如：
  - `Content-Type`（資料格式，例如 `application/json`）
  - 認證資訊（Authentication）
  - 語言、快取控制等

- **Body（主體）**：當要新增或更新資料時才需要。  
  Body 的格式必須與 Header 中宣告的 `Content-Type` 一致。例如宣告 `application/json`，就必須傳送 JSON 格式的資料。

### 實際例子（建立新文章）

發送 `POST` 請求到相同的 posts 資源，並在 Header 中帶上認證資訊與 `Content-Type: application/json`，再在 Body 放入要建立的文章資料。

### 實務上的做法

在一般應用程式中，很少手動組裝這些請求，通常會用程式碼（最常見是 JavaScript）來發送與處理。

- 原生 JavaScript 可用 `fetch` 或 `XMLHttpRequest` 發送 GET 請求。
- 若使用 jQuery，則可用 `$.ajax` 發送 POST 請求並處理回應。

### 總結

REST 請求的核心就是：**方法 + URI**，再視需要加上 Header 與 Body。這些原則適用於所有遵循 REST 風格的 API，不只限於 WordPress。

如果你想看某個部分（例如 Header 常見欄位、或 JavaScript 發送請求的寫法）更詳細的說明，我可以用自己的話再解釋。