# hpc-toolkit

hepiuscare 專案開發規約的 Claude Code Plugin，內含兩個 skill 與對應的 slash command：

- `hpc-code-review` — MR / commit / push 前自查清單（`/hpc-toolkit:review` 直接觸發）
- `hpc-schema` — DB migration SQL 規約（`/hpc-toolkit:schema` 直接觸發）

skill 會在對話情境符合時自動生效；slash command 則是想要「現在就跑一次檢查」時手動觸發用。

## 安裝（給隊友）

> 這是私人 repo，需要先請作者把你加為 collaborator。

```
/plugin marketplace add sumver7220/hpc-claude-plugin
/plugin install hpc-toolkit@hpc-toolkit-marketplace
```

## 更新（給隊友）

```
/plugin marketplace update
```

若版本沒變化，先確認作者是否已推送新版並 bump 過 `.claude-plugin/plugin.json` 與 `marketplace.json` 的 `version`。

## 維護（給作者）

1. 修改 `skills/` 或 `commands/` 底下的內容
2. 同步 bump `.claude-plugin/plugin.json` 與 `.claude-plugin/marketplace.json` 的 `version`（兩處要一致）
3. commit、push 到 GitHub repo
4. 通知隊友執行 `/plugin marketplace update`
