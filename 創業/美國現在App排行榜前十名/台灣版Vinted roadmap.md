我建議把「台灣版 Vinted」當成一個真正的創業產品來規劃，而不是單純練習開發 App。

整體採取 先驗證市場 → 開發 MVP → 小規模上線 → 建立交易系統 → 商業化 五個階段。
台灣版 Vinted — Product Roadmap
產品開發路線圖
規劃版本 1.0

預估週期：24 週｜個人開發者路線｜以台灣市場為目標
1. Phase 1 — Market Validation
   Week 1–2
   市場研究與產品定位
   - [ ] 研究 Vinted 核心功能與商業模式
   - [ ] 分析旋轉拍賣、蝦皮
   - [ ] 決定第一個目標商品類別
   - [ ] 定義目標使用者
   - [ ] 確認差異化價值
   - [ ] 定義 MVP 範圍
   交付物：Product Requirement Document（PRD）
2. Phase 2 — MVP Development
   Week 3–10
   建立第一版 App
   - [ ] User Registration / Login
   - [ ] LINE Login
   - [ ] User Profile
   - [ ] Product Listing
   - [ ] Product Details
   - [ ] Product Search
   - [ ] Category / Filter
   - [ ] Favorites
   - [ ] In-app Chat
   - [ ] LINE Product Sharing
   - [ ] Report / Block User
   交付物：可操作的 Android / iOS MVP
3. Phase 3 — Beta Launch
   Week 11–14
   小規模市場測試
   - [ ] Google Play Beta 上架
   - [ ] 招募第一批賣家
   - [ ] 招募第一批買家
   - [ ] 測試刊登流程
   - [ ] 測試搜尋及聯絡流程
   - [ ] 收集使用者回饋
   - [ ] 修正 UX 問題
   目標：100 位賣家、300 件商品
   
   這是測試目標，不是市場需求預測。
4. Phase 4 — Transaction System
   Week 15–20
   建立正式交易能力
   - [ ] Order Management
   - [ ] Payment Integration
   - [ ] Refund Handling
   - [ ] Shipping Integration
   - [ ] Order Tracking
   - [ ] Buyer Protection
   - [ ] Seller Rating
   - [ ] Transaction History
   - [ ] LINE Order Notifications
   交付物：完整交易流程
   
   金流及保障機制須先確認合作服務與法規要求。
5. Phase 5 — Monetization & Growth
   Week 21–24
   商業化與成長
   - [ ] Buyer Protection Fee
   - [ ] Product Boost
   - [ ] Seller Promotion
   - [ ] Referral Program
   - [ ] Conversion Analytics
   - [ ] Revenue Analytics
   - [ ] User Retention Analysis
   交付物：具備初步營收能力的正式產品

1. 技術架構建議
考慮你的 Angular 開發背景，我建議不要更換太多技術。
Frontend










Angular + Ionic

推薦


Backend










Supabase

- Authentication
- PostgreSQL
- Storage
- Realtime
  
  External Services
- LINE Login / Messaging API
- 台灣第三方支付
- 超商物流服務
- Push Notifications
  
  Development Tools
- GitHub / GitLab
- AI Coding Agent
- Reusable Skills
- CI/CD

架構原則：前端與後端透過 API 分離，避免未來換技術或擴充平台時受到限制。
2. MVP 功能範圍
第一版不要把 Vinted 所有功能都做出來。

我會把功能分成三個優先層級：
功能	MVP	後續
LINE Login	必須	
商品刊登	必須	
商品搜尋	必須	
商品收藏	必須	
商品分享 LINE	必須	
站內聊天	必須	
訂單管理		第二階段
金流		第二階段
物流整合		第二階段
買家保障		第二階段
商品推廣		第三階段
推薦演算法		第三階段

3. 核心商業指標 KPI
不能只看下載量。

我會追蹤：
KPI	意義
Registered Users	註冊人數
Active Users	活躍使用者
Active Sellers	活躍賣家
Product Listings	商品刊登數
Product Views	商品瀏覽量
Conversion Rate	商品瀏覽到成交比例
GMV	商品交易總額
Revenue	平台營收
Retention	使用者留存率

其中最重要的是：

每個月到底有多少商品成功成交？

這才是二手交易平台真正的生命線。
4. 24 週時程規劃
預估每階段週數，非實際工時。


0 週3 週6 週9 週市場驗證MVP 開發Beta 測試交易系統商業化















24 週是積極的個人開發目標。金流、物流合作或法規確認若遇到延遲，時程需要調整。

5. 我建議的實際執行順序
我不建議現在就開始建立 Angular 專案。

先把產品定義清楚，否則很容易寫到一半才發現功能範圍不合理。

接下來應該建立這五份文件：
Project Documents
Phase 1

1. Product Vision
   
   產品目標、目標使用者、核心價值。
2. Market Analysis
   
   Vinted、旋轉拍賣、蝦皮的競爭分析。
3. PRD
   
   功能需求、使用情境、操作流程。
4. UI/UX Specification
   
   畫面、Navigation、共用元件。
5. Technical Design
   
   系統架構、資料模型、API、技術選型。

6. 第一個決策：產品定位
這是 Roadmap 裡面唯一我希望先確定的事情。
A. 第一版商品定位

綜合型二手交易平台（接近 Vinted）

專注二手服飾、鞋包

專注學生二手市場


B. 第一版平台

Android + iOS（Ionic）

先做 Web App，再做手機 App

先做 Android

確定產品方向
我的傾向是先做綜合型平台，但先限制商品分類；技術上用 Ionic，避免同時維護兩套 App。

這個專案最重要的原則：先做出可以讓真實使用者完成商品刊登與交易的產品，再逐步增加功能。

# 這樣需要多少成本(錢)?
以你目前規劃的方向：

- 台灣版 Vinted
- 綜合型二手交易平台（服飾、鞋包、生活用品）
- Angular + Ionic
- Android + iOS
- LINE Login、商品分享
- 初期由你自己開發，不外包

我的估算是：

**第一版 MVP 約 NT$3,000～15,000 就可以開始；如果要做到正式營運、金流、物流及交易保障，初期準備 NT$10萬～20萬元會比較合理。**

這裡要區分「把 App 做出來」和「讓平台正式營運」，兩者成本差很多。

# **1. 第一階段：MVP 開發成本**

低成本起步

| 項目                | 預估成本         |
| ----------------- | ------------ |
| Google Play 開發者帳號 | 約 NT$800     |
| Apple Developer   | 約 NT$3,200／年 |
| 網域                | NT$400～800／年 |
| Supabase          | 初期可免費        |
| 雲端圖片儲存            | 初期可免費或低額     |
| LINE Login        | 初期可低成本使用     |
| UI 設計工具           | 可先使用免費方案     |
| AI Coding 工具      | NT$0～3,000   |
| 其他雜支              | NT$500～1,000 |

第一版 MVP 預估現金支出

# **NT$3,000～15,000**

假設自行開發、不支付外包費、不計算自己的工時。

這個階段先完成：

- LINE 登入
- 商品刊登
- 商品搜尋
- 商品收藏
- 站內聊天
- 商品分享

暫時不做複雜金流及物流。

# **2. 第二階段：正式營運成本**

當開始有真實使用者，免費服務可能就不夠用了。

| 項目           | 每月預估                |
| ------------ | ------------------- |
| Supabase Pro | 約 NT$800            |
| 圖片儲存及流量      | NT$0～1,000          |
| 網域           | 約 NT$35～70（年費攤提）    |
| LINE 官方帳號    | NT$0～1,000+         |
| 監控、備份及其他服務   | NT$0～500            |
| **合計**       | **約 NT$835～3,370+** |

Supabase Pro 官方起價為 US$25/月，免費方案則有使用量限制及閒置暫停機制。

[image](https://www.google.com/s2/favicons?domain=https://supabase.com\&sz=32)

Supabase+1



LINE 官方帳號目前有免費輕用量方案，免費訊息額度為每月 200 則；中用量方案為 NT$1,000/月、3,000 則訊息。

[image](https://www.google.com/s2/favicons?domain=https://vos.line-scdn.net\&sz=32)

vos.line-scdn.net



這裡還沒有計入交易金流費用。

# **3. 第三階段：金流及物流成本**

這是二手交易平台比較特殊的地方。

例如使用 TapPay：

- 超商物流有每件約 NT$60～65 的參考價格。
- ATM 虛擬帳號最低手續費約 NT$15。
- 信用卡及其他支付方式另有費率，實際需要向服務商詢價。

[image](https://www.google.com/s2/favicons?domain=https://www.tappaysdk.com\&sz=32)

tappaysdk.com+1

注意：物流費原則上可以由買家負擔，不一定是平台成本；金流手續費則需要設計由誰吸收。

另外還要考慮：

- 退款及退貨成本
- 交易糾紛處理
- 客服
- 詐騙及異常交易防範
- 發票及稅務

這些才是正式經營平台時真正需要準備的預算。

# **4. 上架費用：Google Play vs Apple App Store**

| 項目              | 費用                | 收費方式 |
| --------------- | ----------------- | ---- |
| Google Play     | US$25（約 NT$820）   | 一次性  |
| Apple Developer | US$99（約 NT$3,200） | 每年   |

官方資料：[Apple Developer](https://developer.apple.com/help/account/membership/program-enrollment/?utm_source=chatgpt.com)、[Apple 開發者計畫](https://developer.apple.com/programs?utm_source=chatgpt.com)。

所以如果兩個平台都上架，第一年光開發者帳號約 NT$4,000。

# **5. 三種創業預算比較**

這是我幫你整理的現金預算，不包含你自己的開發工時。

**方案 A：先驗證產品**

# **NT$5,000～15,000**

最低成本起步

- 基本商品刊登、搜尋、收藏
- LINE Login
- Web 或測試版 App
- 不做站內金流

**方案 B：正式 MVP**

# **NT$15,000～30,000**

我最推薦

- Android + iOS
- 商品刊登、搜尋、收藏
- 站內聊天
- LINE 分享與通知
- 基本雲端服務
- 小規模 Beta 測試

**方案 C：具備完整交易能力**

# **NT$100,000～200,000**

正式商業化

- 完整訂單系統
- 第三方金流
- 物流整合
- 退款及交易保障
- 客服與營運準備
- 法規及資安相關支出預備金

以上是自行開發情境下的規劃預算，不是廠商報價；實際金額會受功能、合作服務商、公司設立及法遵需求影響。

# **6. 我會建議你怎麼花這筆錢？**

我不建議一開始就準備 20 萬元。

我會這樣分配：

| 階段        | 預算上限          |
| --------- | ------------- |
| 產品研究與設計   | NT$2,000      |
| MVP 開發及上架 | NT$10,000     |
| Beta 測試   | NT$3,000      |
| 初期雲端與服務費  | NT$2,000      |
| 預備金       | NT$3,000      |
| **總計**    | **NT$20,000** |

這樣就能用兩萬元左右，開始測試這個創業構想。

但有一點：這個預算不包含公司設立、正式金流、法律顧問及大規模行銷。正式收款前要另外處理這些問題。

# **7. 我想強調一件事**

你之前問過 Google Play 上架是不是只要 25 美元。

其實這正是 App 創業的一個優勢：

**你可以用相對低的現金成本，先把產品做出來，測試市場是否願意使用。**

你有 Angular 開發經驗，又正在研究 AI Skills 和 AI Coding。

所以你最大的投入可能不是現金，而是自己的開發時間。

我的建議是：

第一款 App 的資金策略

# **先投入 NT$20,000**

**先完成一個能上架、能刊登商品、能讓買賣雙方互動的產品。**

等到有真實使用者、有商品、有交易需求，再投入下一筆資金。

這樣即使最後市場驗證不成功，損失也控制得住。

**我認為第一款 App 的目標，不是一次就打造出另一個 Vinted，而是用兩萬元左右驗證自己能不能建立一個真正有人使用的產品。**