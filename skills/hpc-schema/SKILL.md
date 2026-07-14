---
name: hpc-schema
description: hepiuscare DB migration SQL 規約，涵蓋型別選擇、欄位命名、索引約束、稽核欄位、UUID v7。Use when 使用者撰寫或審查 migration SQL、CREATE TABLE / ALTER TABLE，或提到「migration」「schema」「新增資料表」「加欄位」「改欄位型別」時。
---

# HPC DB Schema 規約（migration 專用）

> 從 Hugh 對 hepiuscare/schema 2023-10 ~ 2026-07 review comment 歸納，寫/審 migration SQL 時適用；與 TS 程式碼撰寫規約（hpc-code-review skill）分開使用。

## 其他 schema 規範

1. 欄位註解中 `(option, type=XxxType)` 的 Type 名稱要採大駝峰（PascalCase）命名並全專案保持一致；且不需要在 comment 中列出該 option 的所有允許值，避免值異動時還要同步改註解。
2. 每張表需包含標準稽核欄位（建立人員/建立時間、更新人員/更新時間，需要時再加停用人員/停用時間），缺少會被要求補上。
3. UUID 一律使用 v7，PK 型別宣告為 UUID 時預設值要用 `uuidv7()`（例如 `xxx_id UUID DEFAULT uuidv7() PRIMARY KEY`），註解也要對應標示 v7。

## 型別選擇

4. MySQL 中代表數量/序號/計數且邏輯上不會是負數的整數欄位（如流水號 PK、sequence、天數、優先順序）應加上 `UNSIGNED`，以取得更大可用範圍並避免誤存負值。
5. 整數型別大小要依欄位實際數值範圍/顆粒度選用精簡型別（如年齡、天數、順序等優先考慮 `SMALLINT` 而非 `BIGINT`/`INT`），決定前需先確認業務上數值可能的量級。
6. 時間相關欄位以 `BIGINT` 儲存毫秒數（epoch ms），型別要選 `BIGINT` 而不是 `INT`（範圍不夠）；需要人類可讀時間時另外用 `GENERATED ALWAYS AS (to_timestamp(xxx_ms / 1000.0)) STORED` 產生對應的 `TIMESTAMPTZ` 欄位。
7. 不使用資料庫原生 `ENUM` 型別（如 MySQL `ENUM(...)`），值集合的限制交由應用程式的 option/type 機制管理，因為並非所有資料庫都支援 ENUM，且日後新增選項會需要改 schema。
8. 金額/數量類欄位若邏輯上可能出現小數，型別要用 `DECIMAL(10,2)` 而非整數型別（如 `SMALLINT`/`BIGINT`），這也是本專案金額/數量欄位一貫採用的型別。

## 欄位命名

9. 欄位命名須避免單一單字（尤其常見英文單字如 route、dose、size、order、left、right、description、condition、remark 等），要組合成至少兩個單字並用底線連接（如 `item_route`、`file_size`、`condition_operator`、`left_sequence`），以免撞到資料庫保留字/關鍵字。
10. 會因組織而異的資料表需要加上 `organization_id` 欄位做隔離，新增資料表時預設要檢查是否需要此欄位。
11. 資料表/欄位命名需加上對應領域前綴，避免無前綴造成語意不清或跨模組混淆（例如手術相關表用 `_main` 後綴、過敏相關表跟隨病患用 `prs_` 前綴、檢驗相關欄位加 `exam`/`lab` 前綴）。

## 索引與約束

12. MySQL 索引/約束宣告常見錯誤需要避免：(a) 欄位已宣告 `FOREIGN KEY` 時不要再額外對同欄位宣告 `INDEX`/`KEY`，會出現 duplicated key 錯誤（FK 已內建索引）(b) 欄位 inline 加 `UNIQUE`，若外面又對同欄位另外宣告 `UNIQUE KEY` 會重複，只能留一個 (c) 主鍵宣告建議明確使用 `PRIMARY KEY` 關鍵字，不要只在欄位後綴 `AUTO_INCREMENT KEY`，其他非主鍵欄位也不要用裸的 `KEY` 修飾詞（易與 `PRIMARY KEY` 語法混淆出錯）(d) 需要多欄位組合唯一時，要宣告複合 `UNIQUE KEY (col1, col2)`，分別對各欄位宣告 `UNIQUE` 不會達成組合唯一效果。
13. 宣告欄位時：邏輯上必填/主鍵欄位要明確標註 `NOT NULL`；可為 NULL 的欄位則不需要額外寫出 `NULL` 關鍵字（因為預設就是可為 NULL，寫了是多餘的）。
14. 資料庫層級不建議加上 `FOREIGN KEY` 約束，改由後端程式邏輯維護關聯完整性；原因：(1) 現階段 table 結構異動頻繁，加 FK 增加維護負擔 (2) FK 的級聯/擋刪除保護容易讓工程師誤以為資料一致性已被保障，反而在移除 FK 後產生認知落差 (3) FK 會影響讀寫效能。

## 相關

新增資料表/欄位涉及的其他 MR 檢查項（是否需要軟刪除欄位、JSONB vs array 選型）見 hpc-code-review skill 的「schema migration」自查清單。
