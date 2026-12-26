---
tags:
  - renovate
  - mend
aliases:
  - Mend ホスト版
  - 反映遅れ
  - updatedInVer
---

# Mend ホスト版の反映遅れ

GitHub App で動く Mend ホスト版 Renovate は、OSS リリース最新より数日遅れてバージョンが上がります。新しい版の組み込みマネージャーやオプションを前提にした設定変更を先にマージすると、Mend 側が追いつくまで対象の依存更新が検出されなくなったり設定検証で失敗したりします。新しい機能に依存する変更は、Mend 側がそのバージョンへ上がってからマージします。

## Mend 側の現行バージョンを確認する方法

Mend 側で動いているバージョンは、次の 2 か所で確認できます。

| 確認場所 | 見方 | 更新タイミング |
| --- | --- | --- |
| Renovate PR のデバッグコメント | PR 本文末尾の `renovate-debug` コメント内の base64 文字列をデコードし、`updatedInVer` を見る | PR 作成スケジュール日のみ更新 |
| Dependency Dashboard の `Detected dependencies` | 新機能で検出されるはずの依存関係が一覧に出ていれば反映済みと判断する | 実行ごとに更新 |
