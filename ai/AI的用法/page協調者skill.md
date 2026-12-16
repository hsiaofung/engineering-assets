# 我需要寫一個協調者skill 類似主管，呼叫各skill工作?
建議要。目前各 skill 是「單工」，完整頁面需要你手動拆。加一個協調者可以讓你一次下整頁，由它依序呼叫。

## 建議設計

| 項目 | 內容 |
|------|------|
| 名稱 | `compute-page-orchestrator` |
| 類型 | `orchestrator` |
| 觸發 | **這次是開發 page** / **這次是開發整頁** |
| 職責 | 拆解頁面 → 依序呼叫其他 skill → 彙整結果 |

## 工作流程

```
這次是開發 page + 頁面描述 / Figma
        │
        ▼
1. 解析頁面組成
   - Capacity / Header 區塊
   - List 表格（欄位、sort、checkbox）
   - Toolbar actions（有幾個）
        │
        ▼
2. 呼叫 compute-resource-list
   → 產出 list 頁骨架（含 trackBy、pageChange、capacity）
        │
        ▼
3. 暫停，等你確認 list 沒問題
        │
        ▼
4. 對每個 action 呼叫 compute-action-dialog
   （action skill 內部已會呼叫 compute-access-rules）
        │
        ▼
5. 彙整：列出改了哪些檔、還缺什麼
```

## 為什麼要暫停

list 規則跟 action 規則差異大。一次跑完容易在 list 還沒對時就開始生 dialog。暫停讓你先看表格行為，再決定要接哪些 action。

## 跟現有 skill 的關係

- **不取代** list / action skill，只負責調度
- list skill 仍由「這次是開發 list」觸發
- action skill 仍由「這次是開發 action」觸發
- 協調者只在「這次是開發 page」時介入

---

要我直接建立嗎？  
確認兩點即可：

1. 觸發詞用「這次是開發 page」可以嗎？
2. list 完成後要暫停等你確認，還是直接接著做 action？

# 用法:
已建立 `compute-page-orchestrator`。

## 觸發

- **這次是開發 page**
- **這次是開發整頁**

## 流程

1. 解析頁面（header / list / toolbar actions）
2. 呼叫 `compute-resource-list` 做 list 骨架
3. **暫停**，列出檔案與 placeholder 按鈕，等你確認
4. 你回「list ok」或「繼續」後，才逐個呼叫 `compute-action-dialog`
5. 彙整結果

## 使用範例

```
這次是開發 page
做 BIOS Firmware 頁面
- 上方 Capacity（Used / Free / Total）
- 下方 table：Upload File、State、Size、Description、Create Time、Owner
- 有 checkbox
- toolbar：upload、edit、delete、refresh
```

List 完成後我會停下來。你確認後再繼續 action。

檔案位置：`.grok/skills/compute-page-orchestrator/`