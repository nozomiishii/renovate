---
tags:
  - index
  - renovate
aliases:
  - ドキュメント一覧
  - renovate docs
---

# ドキュメント一覧

`nozomiishii/renovate` の共有設定（[default.json](../default.json)）に関する設計判断を、1 ノート 1 話題でまとめています。各オプションの意図は [default.json](../default.json) のコメント、リポジトリに限らない Renovate の運用知識は [brain: renovate.md](https://github.com/nozomiishii/brain/blob/main/brain/main/renovate.md) を参照してください。

- [更新スケジュール](更新スケジュール.md): 毎日 0:00-4:59 JST に更新する理由と月曜の `lockFileMaintenance`
- [サプライチェーン攻撃対策](サプライチェーン攻撃対策.md): 3 日間の待機を Renovate 側で持つ理由と pnpm 側の設定方針
- [自動マージ方針](自動マージ方針.md): `major` 更新を含めて CI 基準で自動マージする理由と注意点
