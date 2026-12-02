# scc-compute 這類後台管理系統，開發者最需要知道的 8 個設計觀念

以下是針對 **scc-compute 這類後台管理系統**，開發者最需要知道的 8 個設計觀念。  
這些觀念足夠讓你跟我溝通需求、初步判斷 mockup 是否合理，以及跟 UX 討論。

---

### 1. 資訊層級（Information Hierarchy）
同一個畫面裡，資訊要有主次之分。

- **主要訊息**：使用者最需要看到的（例如「確定要執行 BMC Reset？」）
- **次要說明**：補充資訊（例如影響範圍、注意事項）
- **Reminder / Warning**：需要特別提醒的內容
- **操作區**：按鈕區

**應用**：Dialog 裡主訊息要最大最醒目，Reminder 要有視覺區隔（背景色、icon、邊框），不要跟主訊息混在一起。

---

### 2. 主要操作 vs 次要操作（Primary vs Secondary Action）
一個畫面通常只有一個主要操作。

- 主要按鈕（Confirm / Apply / Save）放在右邊，樣式較醒目
- 次要按鈕（Cancel / Close）放在左邊，樣式較弱
- 危險操作（Reset、Delete）要用警示色，並搭配確認機制

**應用**：UID Blink/Off、BMC Reset 的 Confirm 按鈕都應靠右，且危險操作要有明確視覺提示。

---

### 3. 一致性（Consistency）
新功能的畫面風格、互動模式要跟現有功能對齊。

- Dialog 結構盡量跟現有 UID / BMC Reset 一致
- 表格欄位命名、寬度、statusTag 用法要統一
- 錯誤處理方式要一致（有 Execution Result 就搭配 Error Dialog，不是有的用 toast 有的用 dialog）

**應用**：你描述新 action 時可以說「請比照 BMC Unit Reset 的 Dialog 結構」。

---

### 4. 狀態回饋（Status Feedback）
使用者執行動作後，必須清楚知道結果。

- Loading：按鈕進入 loading 狀態，防止重複點擊
- Success / Failed：用 statusTag 或明確結果表格呈現
- 整體失敗：跳出 Error Dialog
- 部分成功：用表格逐筆顯示結果與原因

**應用**：所有有 Execution Result 的 action，都要有 loading 防護 + 結果表格 + 錯誤處理。

---

### 5. 操作防護與確認（Confirmation & Guardrail）
破壞性或影響較大的操作需要確認。

- 需要確認的操作要有 Confirm Dialog
- Dialog 裡要說明「會發生什麼事」
- 有需要時加上 Reminder
- 防止 double-submit（loading 狀態 disable 按鈕）

**應用**：BMC Reset、UID 控制這類操作都應遵循這個模式。

---

### 6. 錯誤可理解性（Error Clarity）
錯誤訊息要讓使用者知道「發生什麼事」以及「可能原因」。

- 不要只顯示 HTTP status code
- 盡量顯示可讀的 reason（例如 `Timeout (HTTP 504)`）
- 多筆操作時，要能看出哪一筆失敗、為什麼失敗

**應用**：Execution Result 表格的 Reason 欄位要清楚，不要只寫 Failed。

---

### 7. 選擇與作用範圍（Selection Scope）
使用者要清楚知道「這個動作會作用在哪些項目」。

- 單選 / 多選的限制要明確（例如 Assign Location 不支援多選）
- 作用範圍要在 Dialog 裡顯示出來（例如顯示選取的 IP 或數量）
- 切頁或改變 selection 時，要正確清除舊的 targets

**應用**：多選限制、切頁 clear selection 都是這個觀念的延伸。

---

### 8. 密度與可讀性（Density & Readability）
後台系統資訊量大，但不能擠到難以閱讀。

- 表格欄位不要過窄導致內容被截斷
- Dialog 內容要有適當留白，不要全部黏在一起
- 相關資訊要群組在一起（例如 Reminder 區塊獨立）
- 狀態用顏色 + 文字雙重表達，不要只靠顏色

**應用**：Execution Result 表格的欄位寬度、Dialog 內區塊間距都屬於這個範疇。

---

### 使用方式建議

之後你描述需求時，可以這樣說：

> 「這次是開發。  
> 我想新增 XXX action。  
> 請比照 BMC Reset 的結構（一致性），  
> Dialog 裡要有主訊息 + Reminder 區塊（資訊層級），  
> Confirm 按鈕靠右（主要操作），  
> 並搭配 Execution Result + Error Dialog（狀態回饋）。  
> 請先出 mockup。」

這樣我產出的圖會更接近你要的方向，你也比較容易判斷是否 OK。

需要我把這 8 點整理成一份可直接貼給團隊的簡短文件嗎？