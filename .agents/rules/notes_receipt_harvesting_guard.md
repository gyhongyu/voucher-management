---
trigger: model_decision
description: "當從 Lotus Notes 收集/檢索出差單據、Uber 或發票郵件時"
---

# 🛡️ Notes 收據信匣隔離、防跨匣翻垃圾桶與跨月對齊規範

<RULE[notes_receipt_harvesting_invariant]>
1. ⛔【嚴禁行為 (Anti-Pattern)】：
   - 翻出 Trash 垃圾桶或 Sent 郵件誤導用戶、未經用戶要求擅自跨渠道查 Gmail、以單一自然月機械截斷跨月底行程、導出成功後不將原收據移至垃圾桶且反覆詢問用戶
2. ✅【標準做法 (Standard Practice)】：
   - 允許同時檢索 `Uber` 與 `Inbox` 信匣（`Inbox` 須嚴格限定 Uber 乘車收據主旨或 `noreply@uber.com`，排除預約與 Support 信件），以 `note_id` 去重；PDF 物理落盤且 size > 0 後**預設自動呼叫 `move-to-trash`** 安全移至垃圾桶（唯有明確需要保留時才加 `--keep-mail`）；行程跨月底時主動依真實日期窗口納入次月上旬連貫單據
</RULE[notes_receipt_harvesting_invariant]>
