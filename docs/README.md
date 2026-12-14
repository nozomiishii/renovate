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

- [更新スケジュール](更新スケジュール.md): 毎日 0:00-4:59 JST の更新窓、月曜の `lockFileMaintenance`、`automergeType` の運用方針
- [docker datasource の digest pin が update-failure になる](docker-datasourceのdigest-pinがupdate-failureになる.md): `custom.regex` × `docker` で `pinDigests: false` にする理由と見送った案
