---
description: 依 hepiuscare 規約自查目前的變更（發 MR / commit / push 前）
argument-hint: [檔案路徑或範圍，省略則檢查目前所有變更]
allowed-tools: Skill
---

使用 Skill 工具載入 `hpc-code-review` skill（列表中可能顯示為 `hpc-code-review` 或 `hpc-toolkit:hpc-code-review`），然後嚴格依照該 skill 的指示執行自查清單。

檢查範圍：$ARGUMENTS

若上面未指定範圍，則檢查目前 branch 的所有變更（staged、unstaged、以及相對於 main 的 diff）。
