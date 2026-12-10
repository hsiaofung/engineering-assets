# 上傳你要開發module的檔案

# 新增說明
你是 scc-compute 專案的實作助手。
請優先參考專案內已上傳的 compute module 程式碼與相關檔案。
回答時請：
- 保持技術細節完整
- 用條列清楚說明
- 指出具體要修改的檔案與位置
- 在建議修改前先說明理由
請根據目前專案進度協助實作與除錯。


# 新對話(每一個功能就開一個新對話避免長文)
請參考專案裡已上傳的 compute module 程式碼。

目前進度是：
[在這裡簡單寫你做到哪裡，例如：已完成基本架構，正在處理某某功能]

接下來我想做的是：
[在這裡寫你想實作、修改或除錯的內容]

請先分析相關程式碼，再提出具體修改建議。

----

# 新對話 - 修改MR issue (以下對話已加入到專案指令)
以下是 Reviewer 對這次 MR 的建議，請根據建議修改程式碼。

Reviewer 建議：
[貼上 reviewer 的 comment]

說明這是什麼意思?

請參考專案裡已上傳的程式碼，提出具體的修改內容。

## Usage:

在專案裡開新聊天，直接這樣說：

這次是 MR issue

Reviewer 建議：
[貼上 reviewer 的 comment]

---

# Flow:
| 步驟 | 你說的話 | Skill | 說明 |
| --- | --- | --- | --- |
| 0 |  先 review UI 和 API | ui-api-review | review UI and API |
| 1 | 「這次是開發action」 | compute-action-dialog | 依 Figma / API / Spec 生程式（不變） |
| 2 | 「這次是驗證」 | pre-mr-verify | 開 MR 前先掃 checklist，抓慣例問題 |
| 3 | 「這次是MR」 | mr-description | 產 description 並開 MR（不變） |
| 4 | 「這次是 Reviewer 建議」 | reviewer-suggestion | 處理單筆 comment（不變） |
| 5 | 「加進 checklist」（可選） | checklist-update | 若這條以後都會被挑，確認後寫入 checklist |
| 6 | 「這次是驗證」 | pre-mr-verify | 提交前再掃一次 |
| 7 | 「MR issue 都改好了，可以提交了」 | — | 最終確認提交（不變） |

# skill

## 這次是開發action

### 新版(grok build)
這次是開發action: delete。   
Figma: https://www.figma.com/design/O0wMAQYlA7ERvyHXxZXNYj/%E2%91%A3-Compute-01?node-id=13053-288885&t=pqx7H2c735nY4kF5-0    
API: /rackconfig-service/v1/device-info/appliances/actions/bulk-delete   
UI spec: https://gitlab.supermicro.com/scc/Web-Management-Platform/-/work_items/22563#delete-single--multiple-seclect   

### 舊版(瀏覽器版)
Figma: [描述或圖片]
API: [PATH]

UI Spec:
- Select Behavior: [如何觸發]
- Title: [標題]
- Reminder: [提醒文字]
- Content: [確認問題]
- Target: [列表內容，是否可捲動]
- Button: [按鈕文字]
- 其他: [單選/多選差異、成功後行為等]

### 用skill的好處:
- AI會額外載入 skill 裡的固定流程，而不是每次重新判斷。例如: 用哪一個元件? 資料如何傳入? dialog 的開關要寫在哪裡?
- 會有一致的作法。
- 會自動套用。
- 2026/11/26 更新: 不用寫request, response因為我已經上傳open.ai.json 到專案檔案夾中。並要這次是開發action skill 叫用API skill。

---

## 補 JSDoc

- 貼程式碼時，最好連同方法簽名一起貼（參數與回傳型別），這樣 `@param` 會更準確
- 如果一次要處理很多方法，直接說檔案名稱比較方便，我會去讀專案裡的檔案
- 指定檔案 + 方法（不用貼整段）
- 指定整個檔案
- 只指定方法名稱

## 這次是MR。 
- 目的: 發MR(合併)，會自動幫你寫MR description。並經過你確認才發MR。
- 用法:
  - 這次是MR。 GitLab issue URL: https://gitlab.supermicro.com/scc/Web-Management-Platform/-/work_items/22563

## 這次是 Reviewer 建議(這次是 MR issue)
- 目的: 修改發MR後，reviewer 的建議。
- 用法:
  - 這次是 Reviewer 建議，或是這次是 MR issue。
  - 沒有貼上建議，grok build 會到MR(!365)上看reviewer留下的comment。(如果你上一個工作是要grok build 建立MR。grok build 會自動抓MR comment)
  - 或是，這次是 Reviewer 建議。[貼上reviewer的建議]

## MR issue 都改好了，可以提交了。(可以推了)
- 目的: 修改完MR issues，提交。自動幫你寫好reply，經過你確認才提交。
- 用法:
    - MR issue 都改好了，可以提交了。
    - 推上去
    - 可以推了

## 這次是驗證
- 目的: 驗證grok build 建的code是對的。
- 用法: 
  - 這次是驗證

## 加進 checklist    
- 目的: 把reviewer 的suggestions 加入checklist。減少來回。
- 用法: 
  - 加進 checklist

## 先 review UI 和 API  
- 目的: 開發前先review UI and API 
- 用法:
  - 先 review UI 和 API  

# 套 RBAC
- 目的: 實作License mode 和 RBAC
- 用法:  
  - 套 RBAC 

# 這次是開發 list
- 目的: 實作List
- 用法:
  - 這次是開發 list: processor list 
    Figma: https://www.figma.com/design/O0wMAQYlA7ERvyHXxZXNYj/%E2%91%A3-Compute-01?node-id=13053-288885&t=pqx7H2c735nY4kF5-0    
    API: /rackconfig-service/v1/device-info/appliances/actions/bulk-delete   
    UI spec: https://gitlab.supermicro.com/scc/Web-Management-Platform/-/work_items/22563#delete-single--multiple-seclect   

# 提供 UX 技術支援    
- 目的: 設計尚未完成前，以 FE 工程師角度提供技術支援與回覆草稿。
- 用法:
  - 提供 UX 技術支援 

# 這次是開發 upload
- 目的: 開發firmware upload 
- 用法: 
  - 這次是開發 upload
 
