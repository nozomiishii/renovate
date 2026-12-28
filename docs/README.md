---
tags:
  - index
  - renovate
aliases:
  - ドキュメント一覧
  - renovate docs
---

# ドキュメント一覧

`nozomiishii/renovate` の共有設定（[default.json](../default.json)）に関する設計判断や運用ノウハウを、1 ノート 1 話題でまとめています。各オプションの意図は [default.json](../default.json) のコメントを参照してください。

- [リポジトリへの導入](リポジトリへの導入.md): GitHub App 導入、`.github/renovate.json` 配置、Dependabot security updates 無効化
- [更新スケジュール](更新スケジュール.md): 毎日 0:00-4:59 JST に更新する理由と月曜の `lockFileMaintenance`
- [サプライチェーン攻撃対策](サプライチェーン攻撃対策.md): 3 日間の待機を Renovate 側で持つ理由と pnpm 側の設定方針
- [自動マージ方針](自動マージ方針.md): `major` 更新を含めて CI 基準で自動マージする理由と注意点
- [Mend ホスト版の反映遅れ](Mendホスト版の反映遅れ.md): OSS リリースとの時差と現行バージョンの確認方法
- [`packageRules` の書き方](packageRulesの書き方.md): `match*`・`groupName`・`allowedVersions` などの書き方と注意点
- [JSONata カスタムマネージャー](JSONataカスタムマネージャー.md): 独自ファイルから依存関係を抽出するときの注意点
- [ローカル検証](ローカル検証.md): `renovate --platform=local` と `pnpm validate` による手元確認
