# 核心規約（AI 寫 code 時應自動套用）

> 從 Hugh 2023-10 ~ 2026-07 對全隊 review comment 歸納。選錄標準不是出現次數，而是「AI 預設不會這樣做，但講了就會照做」的背景約束——次數只是輔助判斷。格式/拼字類問題 AI 本來就不會犯，收在 [full-rules.md](full-rules.md) 的人工 checklist 部分；DB schema 規約獨立見 hpc-schema skill；這裡收錄的 14 條是寫 code 當下就該遵守的規約，跟 [../SKILL.md](../SKILL.md) 的 17 項「回頭複查既有 diff」清單分工互補、不重複。

1. 寫死的字串/數字/固定值要抽成有意義命名的常數或 enum；物件常數加 `as const`。
2. 重複邏輯、過長方法、或塞在 return/物件字面值中的複雜運算，抽成獨立方法或共用 util；高度相似的方法要合併，不要重複實作。
3. 變數/方法/參數/class 命名要具體明確，避免縮寫或單字母（如 a/b/d/k/v/result/i）。
4. null 與 undefined 處理要語意一致：資料庫沒有值就回傳 null，不要被共用工具方法一併清除；存取可能為 null/undefined 的屬性要用 `?.` 搭配 `??`。
5. 沒用到的檔案、程式碼、import、參數、變數、套件依賴，以及除錯用的 test/log 陳述式，提交前要清除。
6. 多層巢狀 if 優先改寫成 early return（`if (!condition) return;`）或反轉條件，取代不必要的巢狀。
7. 變數/方法/class/DTO 欄位要用 JSDoc（`/** ... */`）撰寫說明，放在宣告的正上方；不要只靠 `@ApiProperty`。
8. 註解掉的程式碼如果沒有明確要保留的理由就要刪除；有理由保留要加註說明或 TODO。
9. 三元運算式內不要呼叫方法、組合物件、或嵌套其他三元運算式/判斷；複雜條件先在上面用獨立 statement 算好變數。
10. 設定值（外部服務網域、連線帳密、API host/URL、連線池設定等）不要寫死在程式碼裡，透過 ConfigService／環境變數取得。
11. 不要在程式碼中留下 `console.log` 或測試用的除錯 log，一律使用注入的 Logger 服務輸出。
12. 方法參數超過三個，或方法內出現內嵌的匿名物件型別，抽成獨立的 type/interface/class 並給予有意義的命名。
13. 金額或需要精算的小數數值要用 Decimal（decimal.js）處理並宣告為 string，不要用原生 number（避免浮點誤差；健保申報場景尤其不能出錯）。
14. TypeORM Entity 不要宣告由資料庫/系統自動產生與維護的欄位（如 `creationDatetime`、`lastUpdateDatetime`、`deactivationDatetime`、`createdBy`）；建立/更新 entity 時也不需要手動指定這些欄位。
