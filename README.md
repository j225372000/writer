# 內部文件中文寫作技能

用臺灣繁體中文撰寫、潤飾及審閱內部報告，適用於國際金融分析、央行政策、研究摘譯、銀行業務調查與主管摘要。

## 一句話啟動

技能已安裝並可供本次對話使用，或已依下方步驟讀取時，只要說「用內部文風」。一般討論維持原有語氣。只說「以上」會取同一議題的相關討論，指定段落則只處理該段。

| 直接輸入 | 預期結果 |
|---|---|
| 以上用內部文風。 | 將討論整理成正式文字。若提供的是完整草稿，預設潤飾。 |
| 第二點用內部文風潤飾。 | 保留編號，只交付第二點修訂稿。 |
| 用內部文風重寫這段。 | 重新安排指定段落的論述順序。 |
| 用內部文風審稿。 | 逐句列出修改前、修改後及修改理由，另列待確認事項。 |
| 用內部文風摘要，限150字。 | 保留關鍵數據與限制，依指定字數濃縮。 |

執行模式決定交付內容，文體決定寫法。兩者可搭配，例如「用內部文風審閱這份主管摘要」會交付審稿對照表。

## 第一次使用｜主管逐句審稿

在可讀取 GitHub 的對話中，附上經授權的文件或貼上原文，再複製下列指令。請勿將待審文件上傳至此公開儲存庫。

```text
請讀取 https://github.com/j225372000/writer/blob/main/internal-report-zh-tw/SKILL.md
依主檔指示讀取相關文體、寫作規則及審稿表。若無法讀取，請告知缺少哪些檔案。

請以主管角度逐句審閱附件，按原文順序列出「修改前｜修改後｜修改理由」。
原句已妥適者註明「保留」。保留原意、數據、預測來源及判斷強度。
請將數據矛盾、比較基準不明及需要查證的內容另列為「送核前待確認事項」，
不要把尚待確認的推測寫入修改稿。
```

若對話無法存取 GitHub，可[下載儲存庫 ZIP](https://github.com/j225372000/writer/archive/refs/heads/main.zip)，解壓縮後將 [SKILL.md](internal-report-zh-tw/SKILL.md)、[寫作程序](internal-report-zh-tw/references/writing-principles.md)、[文風指南](internal-report-zh-tw/references/style.md)、[審稿表](internal-report-zh-tw/evaluation/review-checklist.md) 及所需文體檔附在對話中，將第一行改為「請讀取隨附的技能檔案」。

## 其他常用指令

在同一對話已讀取技能後，可直接使用以下指令。新對話請保留上方指令的前兩行，再換成所需任務。

| 任務 | 可複製的指令 |
|---|---|
| 內部潤飾 | 保留原有標題、段落及列點，調整用字、搭配與語序，只交付修訂稿。 |
| 內部重寫 | 依問題、證據及結論重整全文，保留原有資料來源與限制，不自行增加建議。 |
| 國際摘譯 | 將附件摘譯為繁體中文研究報告，交代研究對象、期間、主要發現及限制，區分相關性與因果。 |
| 主管摘要 | 濃縮為200字內，首句交代主要判斷，再列關鍵數據與例外。原文有請示時才列核示事項。 |

## 選擇文體

- [國際金融分析](internal-report-zh-tw/styles/international-finance.md) 適用於年度展望、市場趨勢及跨國比較。
- [央行政策及會議](internal-report-zh-tw/styles/monetary-policy.md) 區分正式決議、委員意見及市場預期。
- [研究摘譯](internal-report-zh-tw/styles/research-translation.md) 整理文獻、研究方法及實證結果。
- [銀行業務調查](internal-report-zh-tw/styles/banking-analysis.md) 核對調查範圍、比較基期及適用門檻。
- [主管摘要](internal-report-zh-tw/styles/executive-summary.md) 保留影響決策的條件與例外。

## 審稿示例（自擬）

| 修改前 | 修改後 | 修改理由 |
|---|---|---|
| 問了10家銀行，8家回覆，裡面5家調高報價。 | 經洽10家銀行，其中8家回覆。回覆銀行中，5家調高報價。 | 分清受訪與回覆家數，避免將5家誤寫為全體受訪銀行的多數。 |

更多內容見[逐句對照](internal-report-zh-tw/examples/before-after.md)、[段落改寫](internal-report-zh-tw/examples/paragraph-rewriting.md)及[測試案例](internal-report-zh-tw/evaluation/test-cases.md)。

## 安裝與更新

GitHub 保存技能原始檔。連結或下載不會自動安裝至 ChatGPT。若使用支援技能的工具，請依該工具的匯入方式保留完整的 `internal-report-zh-tw` 目錄及子目錄。已安裝且支援以名稱呼叫的環境，可輸入 `$internal-report-zh-tw 請逐句審閱附件`。使用本機副本者需自行更新，或在新對話中指定讀取 main 分支的最新版。
