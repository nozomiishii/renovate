---
tags:
  - renovate
  - package-rules
aliases:
  - packageRules
  - matchDepTypes
  - workarounds:typesNodeVersioning
---

# `packageRules` の書き方

[default.json](../default.json) や個別リポジトリの `.github/renovate.json` で `packageRules` を書くときの注意点をまとめています。

- `matchDatasources` などの `match*` を省くと対象を絞らず全体に効きます。絞り込みたいときだけ指定します。
- `matchDepTypes` は対象マネージャーが `depType` を付与する場合だけ機能します。意図どおりに効かないときはデバッグ出力で `depType` の有無を確認します。
- `@types/node` が非 LTS の奇数メジャー（Current）へ上がるのを防ぐには、`versioning: "node"` を適用する `workarounds:typesNodeVersioning` を使います。
- 依存更新 PR が乱立して `pnpm-lock.yaml` が競合する場合は、`groupName` や `schedule` でまとめます。

## 参考

- [packageRules 設定 (Renovate Docs)](https://docs.renovatebot.com/configuration-options/#packagerules)
