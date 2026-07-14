# hpc-toolkit

hepiuscare 專案開發規約的 Claude Code Plugin，內含兩個 skill：

- `hpc-code-review` — MR / commit / push 前自查清單
- `hpc-schema` — DB migration SQL 規約

## 安裝（給隊友）

```
/plugin marketplace add <這個 repo 的 git URL>
/plugin install hpc-toolkit@hpc-toolkit-marketplace
```

## 更新（給隊友）

```
/plugin marketplace update
```

若版本沒變化，先確認作者是否已推送新版並 bump 過 `.claude-plugin/plugin.json` 與 `marketplace.json` 的 `version`。

## 維護（給作者）

1. 修改 `skills/` 底下的內容
2. 同步 bump `.claude-plugin/plugin.json` 與 `.claude-plugin/marketplace.json` 的 `version`（兩處要一致）
3. commit、push 到公司內部 git repo
4. 通知隊友執行 `/plugin marketplace update`
