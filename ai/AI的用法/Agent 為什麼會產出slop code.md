Agent 會產出 slop code（看起來能跑、但冗長難維護的程式碼），通常不是因為不會寫，而是幾個結構性原因疊加起來：

- **目標偏向「趕快讓眼前這題過關」**：Agent 沒有長期維護 repo 的痛感，為了降低出錯機率，很容易用最省事的防禦式寫法硬湊（像是亂加 `try/catch`、過度檢查 `null/undefined`、用 `as any` 壓掉型別錯誤、直接複製貼上），而不是回頭修根因。
- **上下文不夠，沒沿用專案既有抽象**：如果沒先讀懂你們現有的共用元件、utility 和命名慣例，它就會照自己的習慣重造輪子，結果同一個功能在專案裡長出好幾種風格。
- **規格有模糊地帶，它靠猜幫你「全包」**：需求沒寫死的地方，Agent 為了怕漏，常會多塞一堆用不到的 fallback、過度設計的參數、或是把程式碼本身已經寫明的事再用註解重講一遍。
- **缺少硬性的驗證卡關**：如果沒有嚴格的 TypeScript、ESLint、architecture boundary（像你們的 `shared-boundary`）或測試把關，草稿等級的程式碼就會直接過關。
- **模型的樣板慣性**：沒給限制時，模型容易套用網路教學常見的 boilerplate，把本來 10 行就能講清楚的邏輯包成 50 行。

實務上最有效的防法，通常不是口頭叫它「寫乾淨一點」，而是把**既有範例先指給它、開嚴格的 lint/typecheck/test、控制單次改動範圍**，並在收尾固定多跑一輪只負責刪冗碼的 review 或 deslop 檢查。


# 現在的情況是: agent writes slop code -> human verifies it -> issues found

# 進階到: agent writes food code  -> agent verifies it -> issues found

# 自動化: 觸發 + 迴圈
  - 觸發: 客戶來信、Slack 訊息 
  - 監控: 產品上線發現一成使用者app當機。
  - 派工: 派agent 重現問題 + 修好。
  - 審查: 交給工程師審批MR。

# poteto 金字塔
  - code base : 不會copy 錯誤的程式碼
  - 靜態分析: typescript、lint  
  - 測試: E2E的隨機測試。模仿人隨意點擊。
  - skills : 寫給agent看的文字。
  - 人工審查。

 # 每糾正agent 一次，就把這規則往上推。 變成程式能自動擋下的規則。

 # skills 為什麼貴?
 1. 因為每一次對話開始都會先塞skills，每次對話都會先付這筆token。把所有說明都讀一遍。這很燒token。