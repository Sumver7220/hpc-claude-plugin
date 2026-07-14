# 完整規約（AI 需要細節時才讀）

> 來源：Hugh 對 hepiuscare 全隊 2023-10 ~ 2026-07 review comment 的歸納（rules.md）。這裡收錄的是「其餘」規約——已經在 [../SKILL.md](../SKILL.md) 自查清單、或 [core-rules.md](core-rules.md) 14 條核心規約裡出現過的項目不重複列出。每條標示可自動化程度：🟡 AI 可遵守（可直接照做）／🔴 只能人腦（需要判斷力，AI 不一定能自動抓到）／🔵 值得提案（現有工具設定沒真正擋下，屬於流程/工具問題）。

## 一、通用 Code Style

- **R-3 格式排版交給 Prettier/IDE**：縮排、空格、多行屬性、自我封閉標籤等排版要交給 Prettier/IDE 格式化工具自動處理，並確認存檔自動格式化（format on save）已生效，不要手動調整造成不一致或讓整個檔案被重新格式化混入不相關的 diff。（出現 35 次，🔵 值得提案：建議 pre-commit format hook 或 CI format check，不要假設個人編輯器設定已生效）

- **R-12 用陣列方法取代手寫迴圈**：善用 `findIndex`、`filter`、`reduce` 等陣列方法取代手寫迴圈與累加變數，讓陣列處理邏輯更精簡易讀。（出現 9 次，🟡）

- **R-13 日期時間用專案既有共用工具**：日期／時間相關轉換與格式化（民國年互轉、日期最小值、當日起始時間等）要使用專案既有的共用工具方法（如 date-extension、TODAY 常數、formatService），不要重複手刻邏輯。（出現 8 次，🟡）

- **R-14 方法/屬性預設宣告為私有**：方法/屬性預設宣告為私有（用 `private` 關鍵字或 `#`），只有真的需要被其他類別/元件使用時才轉為公開；同一專案內要統一使用 `private` 或 `#` 其中一種寫法，不要混用；不要用底線前綴假裝私有。（出現 7 次，🟡；frontend：屬性命名避免不必要的底線前綴，若要表示私有應該用 TypeScript 的 `#private` 語法）

- **R-15 用 optional chaining/nullish coalescing 簡化判斷**：善用 optional chaining（`?.`）與 nullish coalescing（`??`），以及 `filter(Boolean)`/`filter(code => code)` 這類簡寫，取代冗長的手動判斷式，讓程式碼更精簡。（出現 6 次，🟡）

- **R-16 Angular 元件標籤自我封閉**：沒有子內容的 Angular 元件標籤，優先用自我封閉語法 `<tag ... />`，避免把 `>` 或 `</tag>` 單獨留在下一行，減少誤讀風險。（出現 6 次，🟡）

- **R-17 用 JS/TS 原生方法簡化程式碼**：能用 `Array.isArray()`、`?.forEach`、`.filter()`、`.includes()` 或解構賦值取代的手動迴圈、中間變數與 if/else 判斷，就直接簡化寫法（例如布林值直接賦值判斷式的結果，不需要 if/else 分別 set true/false）。（出現 6 次，🟡）

- **R-18 巢狀 if 表達 AND/OR 要改用 && 串接**：避免用多層巢狀 if 表達其實是 AND/OR 關係的條件，改用 `&&` 串接或 `Array.includes` 簡化；能獨立成一行陳述式的邏輯不要刻意包在巢狀區塊裡。（出現 4 次，🟡）

- **R-19 外層已判斷存在時內層不用重複防呆**：外層已經用 if 判斷保證某個值存在時，內層不需要再重複寫 `|| ''` 之類的防呆 fallback。（出現 3 次，🟡）

## 二、命名慣例

- **R-25 提交前檢查拼字**：提交前檢查變數/方法/屬性名稱的拼字是否正確（如 diagonosis→diagnosis、canel→cancel、filteByCreateBy→filterByCreatedBy）；物件屬性 key 尤其要跟實際的 schema/介面完全一致，打錯字會讓資料在儲存/比對時被忽略或產生非預期結果，且不是編譯期就能發現。（出現 12 次，🟡）

- **R-26 一律駝峰式命名，含縮寫**：變數/屬性/型別命名一律遵循駝峰式命名（變數用小駝峰、型別/class 用大駝峰），即使遇到專有名詞縮寫也要照駝峰規則（例如 `isRo` 而非 `isRO`、`ChargeItemDto` 而非 `ChargeItemDTO`），物件屬性 key 也不例外。（出現 5 次，🟡）

- **R-27 命名要精確反映實際型別/語意**：`is` 開頭的屬性要真的是 boolean、加了複數 s 的屬性不該只有單一值、`xxxCode` 卻存 display 名稱等命名與實際內容/型別不符的情況要修正，避免誤導後續維護者。（出現 4 次，🟡；與「避免縮寫」是不同層面——這條是名稱要跟實際型別/語意一致，不是簡潔度問題）

- **R-28 常數/enum key 用 SCREAMING_SNAKE_CASE**：常數與 enum 的 key 命名一律使用全大寫加底線分隔（`SCREAMING_SNAKE_CASE`），且同一專案內的 state/常數命名風格要統一，不要一部分用小駝峰、一部分用全大寫底線混用。（出現 4 次，🟡）

## 三、型別與 TypeScript

- **R-32 避免不必要的型別斷言**：避免不必要的型別斷言（`as`/`as never`）或轉換（如資料本身已是字串卻還呼叫 `toString()`）；如果是缺少 `await` 導致型別不正確，補上 `await` 而不是用 `as` 蓋過型別檢查。（出現 10 次，🟡）

- **R-33 回傳多值用具名物件而非無語意 tuple**：回傳或組合多個值時，不要用沒有語意的陣列/tuple（如 `[string, string]`）表示，應該用具名物件屬性，避免之後看程式碼時看不出每個位置分別代表什麼意思。（出現 5 次，🟡）

- **R-34 Update 型別用 Partial<T>**：Update 方法的輸入或欄位可選版本，優先用 TypeScript 內建的 `Partial<T>` 工具型別，不要手動重新宣告所有欄位並加上 `?` 或自訂受限參數型別，避免之後新增欄位還要調整多處。（出現 3 次，🟡）

- **R-35 呼叫 Promise 方法不要漏 await**：呼叫回傳 Promise 的方法時不要漏掉 `async`/`await`，否則非同步操作沒有被正確等待，程式可能提前往下執行或拿到未 resolve 的 Promise。（出現 3 次，🟡）

- **R-36 DTO 欄位要有對應 validator**：DTO 欄位要有對應的 class-validator（如 `@IsBoolean`、`@IsString`、日期格式驗證）與 `@Transform`，確保輸入格式驗證正確、不要遺漏。（出現 3 次，🟡）

## 四、NestJS / 後端架構

- **R-38 交給全域 Exception Filter，不要重複 try-catch**：專案已經有全域 Exception Filter（含 hpc-nest-common 的 hpc-global-exception.filter）統一處理例外，多餘的 try-catch、手動 `logger.error`、或在 catch 內手動呼叫 rollback（transaction 遇到 throw 就會自動 rollback）都應該移除，讓例外往外拋即可。（出現 11 次，🟡）

- **R-42 Request DTO 不用 constructor，Update DTO 用 PartialType**：Request 類型的 DTO 不需要 constructor（不會在專案內被實例化）；Response 類型的 DTO 建議提供 constructor 方便建立物件；Update DTO 可以用 `extends PartialType(CreateDto)` / `PickType` 繼承 Create DTO，減少重複宣告並自動套用對應的 validator/transform。（出現 6 次，🟡）

- **R-45 路徑參數要加 Pipe 驗證**：Controller 路徑參數（如 id、uuid）要加上 `ParseUUIDPipe` / `ParseIntPipe` 等 Pipe，在進入 controller 前先驗證格式是否正確。（出現 3 次，🟡）

- **R-46 QueryBuilder 條件字串用 Entity 的 camelCase**：TypeORM QueryBuilder 的 `where`/`andWhere` 條件字串中，要參考 Entity 上宣告的小駝峰（camelCase）屬性名稱，不要直接寫資料庫的 snake_case 欄位名稱（否則會查詢失敗或找不到欄位）。（出現 3 次，🟡）

## 五、Angular / 前端

- **R-50 路由設定通常不需要 redirectTo**：路由設定通常不需要使用 `redirectTo`，直接在對應路徑上設定 `loadComponent` 即可。（出現 2 次，🟡）
