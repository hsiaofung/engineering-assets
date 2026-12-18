# UI/API Review Guideline（Draft）

> **狀態：Draft，待 FE TL / Team review**
> 本文件整理自個人筆記（README.md），供 FE 團隊討論是否採用為一致做法；確認後再與 UX / BE sync。
> 標示「建議」的部分是新增的提案，標示「待確認」的部分尚未有結論。

## 1. 目的與原則

- 透過一致的流程，讓責任清楚、可追蹤。
- Review 以可驗證的結果結案，不以口頭承諾結案。
- 標準流程：**Review → Confirm → Fix → Contract Update → Verify → Close**
- FE 負責發現問題、描述現象、確認 impact；目前沒有明確 component owner 時，不由 FE 自行替各方決定負責人，而是交由決策者（主管 Jeffrey）確認。
- Review 的產出是「已確認的規格」，不是「未來會有的規格」。

## 2. Review 標準

### 2.1 UX 面

- 使用者能否快速找到資料。
- 使用者能否清楚理解資訊。
- 使用者能否順利完成操作。
- 使用者能否不因為動畫而等待。

### 2.2 API 面（建議新增）

- **命名**：endpoint、欄位、enum 的命名是否清楚且一致。
- **Request / Response 結構**：欄位是否足以支援 UI 所需的資料與狀態。
- **Error code 與 error message**：不同失敗原因能否區分，是否提供可顯示給使用者的訊息。
- **分頁**：列表 API 的分頁、排序、篩選方式。
- **版本**：API 版本規則是否一致。
- **權限**：是否定義 `x-permission`，以及 FE 需要依權限呈現的行為。
- **跨模組一致性**：與其他模組相同類型的 API 是否設計一致。
- **Figma 行為與 API 是否相符**：UI 上的每個操作、狀態、錯誤呈現，API 是否都能支援。

## 3. 嚴重程度與追蹤

| 等級 | 定義 | 處理方式 |
|---|---|---|
| **Critical** | BE 功能未實作或有問題，導致 FE 某個功能無法實作或驗證（被 block） | 直接向 BE 與主管 Jeffrey 反映被阻擋；請 Jeffrey 協助跟催；FE 需主動持續追蹤 |
| **Normal** | 不影響實作的問題 | 在 GitLab 列為 Q-xxx 追蹤即可 |

**跟催時程**

1. 在 GitLab task comment 提出問題後，若 BE 未回覆，2–3 天後透過 Teams 發訊息給對方。
2. 若仍未回覆，立即反映給 Jeffrey。

## 4. 主流程

| 步驟 | 動作 | 負責人 |
|---|---|---|
| 0. 前置檢查 | 確認所有相關模組都部署在同一個環境（同一個 Server，例如 `10.147.123.99:8328`）。環境不一致時，即使 API review 沒有問題也無法開發 | FE |
| 1. Review 請求 | UX 發訊息要求 review | UX |
| 2. Review | FE 檢查 Figma 與 Swagger，並將 task 狀態改為 review | FE |
| 3. Confirm | 在 GitLab task 發 comment，列出需要釐清的問題（Q-xxx） | FE |
| 4. 回覆與 Fix | BE / UX 回覆問題，並完成需要的修改 | BE / UX |
| 5. Contract Update | Swagger / API contract 更新（以團隊共同使用的正式 contract 為準） | BE / Arch |
| 6. Verify | 負責 issue 的人通知 FE 可以驗證；FE 在開發環境驗證 | 負責 issue 的人、FE |
| 7. Close | 驗證通過後才 Close review | FE |

> 「BE 回覆」不等於結案；需完成 Contract Update 與 FE 驗證後才能 Close。

## 5. Review 狀態（建議）

為了讓完成條件保持嚴謹、同時讓進度看得出來，建議將狀態拆開：

| 狀態 | 意義 | FE 可做的事 |
|---|---|---|
| Review 中 | 問題整理中、等待各方回覆 | 準備 review 內容 |
| **已釐清、待 contract 更新** | 問題已有結論，但正式 Swagger / API contract 尚未更新 | 依已確認的部分先開發；未確認的部分以 Q-xxx 追蹤 |
| **Closed** | 正式 contract 已更新，且 FE 已驗證 | — |

狀態名稱與在 GitLab 上的呈現方式待確認。

## 6. Temporary API Spec 的處理

情境：正式的 Swagger（arch review 後）尚未完成，但先提供一份可供 FE 開發的 API spec。決策者：Jeffrey。

**結論**

- FE **可以**依 temporary spec 先開發。
- Temporary API Spec ≠ API Review Completed。Review **不能 Close**，要等團隊共同使用的正式 API contract（arch review 後）更新，並經 FE 驗證。
- 這段期間狀態為「已釐清、待 contract 更新」（見第 5 節）。

**原因**：若 temporary spec 也算完成，可能發生：FE 依 temporary spec 驗證 → Arch review 後 API 修改 → FE 需要重新調整，但 review record 已經顯示完成，降低 review 的價值。

**需註明的風險**：在 review 紀錄中指出日後可能有 rework 或 integration issue 的風險。

## 7. 情境處理表

| 情境 | 觸發條件 | 處理方式 | 負責人 / 決策者 | 結案條件 |
|---|---|---|---|---|
| BE 未回覆問題 | GitLab comment 提出問題後沒有回覆 | 2–3 天後透過 Teams 發訊息；仍未回覆則立即反映給 Jeffrey | FE 跟催；決策者 Jeffrey | BE 回覆並進入主流程後續步驟 |
| BE 未提供所需欄位 | API 缺少 UI 需要的欄位 | 更新 Q-xxx 內容；在 GitLab 用 reply to comment 通知 UX 釐清 | 決策者 Jeffrey | Swagger / API contract 更新 + FE 驗證 |
| BE 口頭承諾提供欄位 | 只有口頭答應，contract 尚未更新 | 以 Q-xxx 追蹤，不以口頭承諾結案 | 決策者 Jeffrey | Swagger / API contract 更新 + FE 驗證 |
| Pending issue | 尚未開始實作或尚未決定方案 | 以 Q-xxx 追蹤 | 決策者 Jeffrey | 有解決方案 + Swagger / API contract 更新 + FE 驗證 |
| Figma 缺 UI | Figma 缺少某個 UI（例如 SCC 3.0 有、新版沒有的元件） | 透過 Teams 向 UI/UX 確認是否需要、是否會補 UI spec；同步在 GitLab comment；列 Q-xxx（設計補充待完成）。若 UX 表示會補，回覆「等更新後再確認 behavior」 | UX | UX 補上 UI spec 或確認不需要，並確認 behavior |
| API drift | 開發中某個 API 行為（例如 query parameter）之前可用、現在不行，但 API spec 有規定 | 視為 API contract / implementation mismatch（API drift）。先釐清 provider implementation，不讓 consumer 默默配合錯誤行為。在 Q-xxx 記錄現象並附上 spec 依據（對應的 spec 段落），回報給負責的 BE owner。依規定以 Arch API spec 為準 | BE owner；依 Arch API spec | Implementation 修正為符合 spec + FE 驗證 |
| 前端元件整合問題 | 開發中整合共用元件時發現問題 | 先查 User Guide → 透過 Teams 與 owner 溝通；若 owner 表示 User Guide 有寫，可用 AI 檢查 User Guide 做 double confirm（建議使用公司核准的 AI 工具，待確認公司規定）→ 若依設定仍有問題，確認是設定還是元件本身問題 → 元件問題則定位 component owner，由 shared component 修正 | Component owner | 確認 User Guide 已有說明，或 shared component 修正完成 |
| Performance risk | 發現可能的效能風險 | 先確認 UX behavior → 與 BE 確認 API / data contract 能否支援 → FE 做 prototype + mock data 進行 performance benchmark → 在 weekly sync 說明會使用目前的開發資源 → 請主管明確決定是否評估 | 決策者：主管 | Decision 已做出並留下紀錄 |
| 需求 / 設計 / spec 仍在討論中 | FE 已依目前確認版本實作，但需求、UX 設計或 API spec 後續可能調整 | UX 部分：由 UX 負責告知變更。API 部分：**目前沒有流程（缺口，待決議）**；建議由 Arch 在 contract 變更時主動通知 FE | UX；API 部分待決議（Arch） | 變更已通知 FE 並反映在 spec / contract |
| 被 block 無法實作 | BE 功能未實作或有問題，導致 FE 功能無法實作 | 列為 Critical；直接向 BE 與主管反映被阻擋；請 Jeffrey 協助跟催並持續追蹤（訊息範例見下方） | BE；決策者 Jeffrey | 問題修正並部署，FE 驗證通過 |
| BE 修改後由誰通知 FE 驗證 | BE 修改完成，但修改、merge、部署不是同一個人 | 由負責該 issue 的人負責到部署環境的問題被修正，並通知 FE 可以驗證（已與 Jeffrey 確認） | 負責 issue 的人 | FE 能在開發環境驗證並通過 |
| BE 多個模組行為不一致 | API review 或整合時發現不同模組的 API 設計或行為不一致 | 對照既有 Design Guide、Spec 與 API contract 確認是否有明確規範；若規範不明確，由主管協調相關 BE owner 與 Arch 確認原因與適用情境；決定統一或保留有明確理由的差異 | 主管協調 BE owner 與 Arch | 決議記錄在正式的 Design Guide、Spec 或 API contract，後續 API review 依此檢查 |
| UX 與 BE 預期行為不一致（技術限制） | BE 實作的行為與 UX 設計不同 | FE 不因為 BE 已經這樣實作就默默接受。與 UX、BE 確認行為差異，以及使用者能否順利完成操作；可能由 BE 修改或 UX 調整。若涉及產品需求取捨，FE 說明原始需求與技術能力的差異、兩種方案的影響，由主管決定 | 決策者 Jeffrey（決定是否接受產品需求，而非技術細節） | 決議有紀錄，並反映在 spec / contract |

### 7.1 補充說明

- **API drift**：原筆記中「確定是有Arch是有mechanism，只是沒有落實到」一句語意不明確，**待確認**（Arch 是否已有相關 mechanism、目前缺少的是哪一段）。
- **UX 與 BE 行為不一致**：例如原本預期 System-level 操作，但因 BE 技術限制只能做到 Drawer-level。請主管確認是否接受目前的技術限制，還是需要進一步評估 System-level API 的可行性。這樣可以避免需求認知落差、責任歸屬不清與後續返工，並留下清楚的決策依據。

### 7.2 被 block 時的訊息範例

```text
Ethan Chiang - TW (SW) Ty Lee - TW (SW)
我剛剛在 .227 重新測試 DMI Update API，目前仍然回傳 502 Bad Gateway。
這個問題已經阻擋我後續的 Task Service 整合，以及 Notification 顯示和跳轉至 Task 頁面的功能開發與驗證。
想請你協助確認一下，上週的 commit 是否已部署到 .227？是否已經修正？
詳細的測試結果與截圖已更新在 GitLab Q-023，謝謝。
https://gitlab.supermicro.com/scc/Web-Management-Platform/-/work_items/22518#note_2621640
```

重點：說明測試環境與結果、被阻擋的功能、需要對方確認的事項、詳細紀錄所在的 Q-xxx。

## 8. 待討論問題與建議結論

### 8.1 Review 前是否要先提供 UI spec？

建議：要，至少提供本次 review 範圍內的 UI spec。沒有 spec 就無法產出「已確認的規格」。Spec 缺少的部分依「Figma 缺 UI」情境列為 Q-xxx，不需要等整份 spec 完成才開始 review。

### 8.2 Review 狀態是否要一直等到 Swagger 更新？

依目前與 Jeffrey 確認的完成條件，要等正式 contract 更新並經 FE 驗證才 Close。建議將狀態拆成「已釐清、待 contract 更新」與「Closed」（見第 5 節），FE 可依已確認的部分先開發，未確認部分掛在 Q-xxx 追蹤。

### 8.3 本流程是否成為團隊共識？

建議成為團隊共識。FE 先有一致的做法，對 UX / BE 說明時才有一致的依據，避免每位成員遇到問題時處理方式不同。

**形成共識的流程**

1. FE 內部整理 Review Flow
2. FE TL / Team 確認哪些是 FE standard
3. 與 UX / BE sync，確認跨團隊協作部分
4. 形成 UI/API Review Guideline

## 9. 後續可討論的改善

目前的 Review completion 定義維持不變；以下是可在 retrospective 或流程討論時提出的效率改善方向（皆為建議，待討論）：

- API Review 是否應有預期完成時間（ETA）？
- UX 是否可以先完成部分 UI Spec？
- API 是否應在 FE review 前先完成大部分確認？
- Pending issue 是否應有 owner 和 ETA？

完成條件可以保持嚴謹，同時改善整體 lead time，兩者並不衝突。

## 10. 待確認事項彙整

- Review 狀態名稱與在 GitLab 上的呈現方式。
- API drift 情境中「Arch 是否已有 mechanism、只是沒有落實」的實際意思。
- 使用 AI 檢查 User Guide 時，公司核准的 AI 工具與相關規定。
- API 變更通知 FE 的流程（目前缺口，建議由 Arch 在 contract 變更時主動通知 FE）。
