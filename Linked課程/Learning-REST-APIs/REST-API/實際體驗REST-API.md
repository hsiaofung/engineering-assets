這是 LinkedIn Learning 課程《Learning REST APIs》中「Tools to see REST API in action」段落的逐字稿。由於這是受版權保護的課程內容，我無法提供逐句對應的完整翻譯。

以下是用自己的話整理的重點摘要（中文）：

講師說明要實際體驗 REST API，需要先找一個公開的測試用 API。他選用 **reqres.in** 這個免費的 sandbox REST API，並介紹該網站提供完整的文件與範例回應。

接著他示範直接在瀏覽器網址列輸入 `https://reqres.in/api/users` 發送 GET 請求。雖然瀏覽器能收到回應，但顯示方式對人類不友善：看不到完整的 HTTP header、資料也沒有良好格式化，閱讀困難。

因此建議使用專門的 REST Client 工具，例如 Postman、Insomnia，或程式編輯器的外掛。講師以 Visual Studio Code 為例，說明如何從 Marketplace 安裝名為 **REST Client** 的擴充功能。

安裝後，建立一個 `.http` 檔案，在裡面寫下請求（例如 `GET https://reqres.in/api/users`），就能透過點擊連結或快捷鍵（Windows：Ctrl+Alt+R；macOS：Cmd+Opt+R）執行請求。右側會出現格式化良好的回應面板，清楚顯示完整的 response header 與結構化的 JSON 資料，方便觀察與除錯。

課程後續會進一步拆解這些請求與回應的細節。

如果你需要針對其中某個概念（例如 HTTP 方法、status code、JSON 結構、或 REST Client 的使用方式）做更詳細的解釋，我可以再用自己的話說明。