---
description: 依 hepiuscare DB schema 規約審查 migration SQL
argument-hint: [migration 檔案路徑，或直接貼上 SQL]
allowed-tools: Skill
---

使用 Skill 工具載入 `hpc-schema` skill（列表中可能顯示為 `hpc-schema` 或 `hpc-toolkit:hpc-schema`），然後依照該 skill 的規約逐條審查目標 migration SQL。

審查目標：$ARGUMENTS

若上面未指定目標，則尋找目前變更中新增或修改的 migration SQL 檔案進行審查。
