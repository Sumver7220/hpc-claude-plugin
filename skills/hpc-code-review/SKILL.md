---
name: hpc-code-review
description: hepiuscare 專案發 MR / commit / push 前的自查清單，涵蓋 NestJS、Angular、TypeORM Entity、schema migration 的常見 review 缺失。Use when 使用者準備提交 merge request、commit、push，或說「檢查這個 MR」「review 我的 code」「這樣可以發了嗎」「幫我看一下這次改動」，或在 hepiuscare 專案完成一段功能開發後。
---

# HPC MR 發布前自查清單

> 每條是「5 秒能回答 yes/no」的檢查問句。這裡只放需要人工/AI 回頭複查既有 diff 才抓得到的項目；完整規約敘述、出處與其餘 30+ 條規約見 [references/full-rules.md](references/full-rules.md)。

## 0. 必讀：先讀核心規約，再跑工具（30 秒起跳，機器抓得掉的不要用眼睛看）

- [ ] **讀 [references/core-rules.md](references/core-rules.md)**，逐條核對這次改動——這 14 條是 AI 寫 code 時就該自動遵守的規約，不是選讀的延伸資料，每次 review 都要展開讀取、實際核對，不能只看連結跳過
- [ ] `npx eslint src/`
      → 未使用的 import / 變數 / 參數（三年被念 31 次）
- [ ] `npx prettier --check "src/**/*.{ts,html,scss}"`
      → 排版、縮排、空格（35 次）
- [ ] `grep -rn "console.log" src/`
      → 除錯 log 殘留（13 次）
- [ ] IDE 的 Problems 面板清空了嗎？

原則：機器抓得掉的先跑指令，人腦只查機器抓不到的（下面各節）。

## 新增 Entity

- [ ] **Entity 有沒有暴露自動產生的欄位？**（`deactivationDatetime` / `creationDatetime` / `lastUpdateDatetime` / `createdBy` 不該出現，建立/更新時也不用手動指定）
      → 看 `*.entity.ts`

## 新增 API

- [ ] **controller 路由是否全小寫 + kebab-case？路徑裡有動詞嗎？**（資源階層要能清楚表達，同一個 controller 內的路由命名要一致）
      → 看 `*.controller.ts` 的 `@Controller` / `@Get` / `@Post`
- [ ] **用到假資料/mock 的地方有沒有明確標記？介面設計會不會因為先用假資料，之後接真 API 要大改？**（變數要有 `MOCK_` 前綴或集中在獨立檔案；真的串接完成後要記得移除，不要留在 develop）
      → 搜尋 `MOCK` 關鍵字，對照真實 API 的欄位型別
- [ ] **Store 層裡有沒有幾乎一樣、只是 where 條件不同的重複查詢方法？**（能不能合併成一個帶參數/filter 的方法，或用 subquery 取代手動列欄位）
      → 看 `*.store.ts`
- [ ] **這次改動有沒有「一次要寫多筆、彼此要嘛全部成功要嘛全部失敗」的操作？有包在同一個 queryRunner transaction 裡嗎？**
      → 看 service 裡連續呼叫多次 save/update/delete 的地方
- [ ] **這個 class/service 是不是同時處理了好幾種不相關的業務邏輯？**（例如同一個 method 又準備資料又做判斷，或混了不同領域的邏輯，需要拆分）
      → 看 `*.service.ts` 的方法數與職責範圍

## 前端元件

- [ ] **這裡宣告的 signal/computed/effect 是不是真的需要？**（純衍生值有沒有偷懶用 effect 手動 set，而不是用 `computed()`；不隨時間變的資料不用包成 signal）
      → 看元件裡的 `signal()` / `computed()` / `effect()` 宣告
- [ ] **畫面上有沒有直接寫死中文/英文字給使用者看，沒有包 translate pipe？**（頓號、逗號等 locale 相關的分隔符號有沒有寫死假設中文語系）
      → 看 template 裡裸露的字串
- [ ] **這個元件/頁面是複製既有的做出來的嗎？裡面的 service 名稱、變數命名有沒有跟著新頁面的業務邏輯調整？**（曾發生複製後 service 名稱、變數名稱忘記跟著改，殘留原本元件內容的情況）
      → 看新檔案裡有沒有跟舊元件同名、但語意對不上新頁面的 service/變數

## schema migration

- [ ] **這個欄位選了原生 array 型別，還是拆成過多正規化子表？**（如果這個欄位不會被拿來當查詢/where 條件，能不能改用 JSONB 減少 join）
      → 看 migration SQL 的欄位型別宣告
- [ ] **這張中介表/簡單表要不要加 active + deactivation 欄位支援軟刪除？**（依用途判斷：會不會有 history 表記錄異動、資料是否可能被真的刪除，不是每張表都預設需要）
      → 看 migration SQL、對照這張表的實際用途
      → 型別/命名/索引等其餘 schema 規約見 hpc-schema skill

## 通用（所有 MR 類型都適用）

- [ ] **enum member / interface 欄位 / DTO 欄位是不是每一個都各自有 JSDoc（`/** ... */`）直接寫在該行正上方？**（只在 enum/interface 最上面放一個籠統的整體說明、或每個 member 後面接 `// xxx` 行尾註解，都不算數；複製既有 enum/interface 時尤其容易直接沿用舊檔案的行尾註解寫法，要連這條一起重新檢查，不能因為舊碼已經這樣寫就預設合規）
      → 逐一看每個 enum member / interface 欄位正上方，不是只看檔案最上面那顆 class/enum 級 JSDoc；新檔案與被複製抄過去的舊慣例都要查
- [ ] **null 跟 undefined 有沒有混用？資料庫沒有值的欄位回傳的是 null 還是被共用工具方法一併清成 undefined？**（型別上不會出現 undefined 的欄位有沒有誤標成 undefined；巢狀屬性/外部傳入資料有沒有用 `?.` 搭配 `??` 保護）
      → 看 DTO/回傳型別宣告，跟實際資料庫查詢結果比對
- [ ] **註解寫的邏輯跟現在程式碼實際做的事情還一樣嗎？**（有沒有「後續」「解除」這種模糊詞、或只是重複程式碼本身就看得出來的贅述型註解）
      → 逐一對照有寫註解的地方跟實際邏輯是否同步
- [ ] **這次改動裡的 TODO 是不是都還需要？提交前有沒有回頭確認？**（TODO 要寫清楚還缺什麼、在等什麼；已完成或不再需要的要清掉，不要放著沒人知道要做什麼）
      → 全文搜尋這個 MR 改動裡的 `TODO`
- [ ] **package.json 的版本號有沒有偷加 `^`？Node 版本符合 `.nvmrc` 公告的版本嗎？**（套件升級後，有沒有過期/不需要的 dependency 沒清掉）
      → 看 `package.json` diff 與 `.nvmrc`
- [ ] **這裡的時間處理有沒有假設「現在就是台北時間」？時區轉換邏輯有沒有各處各自寫一份？**
      → 看有沒有共用的時區轉換方法/常數可以用，而不是各自轉換
- [ ] **try/catch 有沒有包在離錯誤發生處很遠的外層，導致同一層的其他方法各自重複包一層？**
      → 看呼叫端跟實際拋錯的方法之間，try/catch 放的位置是否一致

## 需要規約細節時

上面是「查什麼、去哪看」的速查表（含第 0 節必讀的 core-rules.md 14 條）。若要引用完整規約敘述、出現次數，或這份清單沒收錄的其餘規約（RESTful URL、Exception Filter、TypeORM QueryBuilder、Angular redirectTo 等 20 餘條），讀 [references/full-rules.md](references/full-rules.md)。
