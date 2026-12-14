---
tags:
  - renovate
  - docker
aliases:
  - regex custom manager の docker 依存
  - custom.regex
  - pinDigests
  - "docker:pinDigests"
  - 1password/op
  - Dependency Dashboard Errored
---

# docker datasource の digest pin が update-failure になる

[default.json](../default.json) では `matchManagers: ["custom.regex"]` と `matchDatasources: ["docker"]` の組み合わせに `pinDigests: false` を設定し、バージョン番号の更新だけを動かしています。

## なぜ update-failure が起きるか

`config:best-practices` に含まれる [`docker:pinDigests`](https://docs.renovatebot.com/presets-docker/#dockerpindigests) は datasource が `docker` の依存すべてに digest pin を適用するため、`@sha256:...` を書けないワークフロー入力値で Renovate の更新が失敗するためです。

```text
# renovate: コメントで docker datasource を最新バージョンの確認先にする
  │
  ▼
config:best-practices の docker:pinDigests が datasource で一致する
  │
  ▼
version: 入力には @sha256:... を書く場所がない
  │
  ▼
書き換える場所がなく更新処理が失敗し、Dependency Dashboard に Errored が毎回残る
```

- Dockerfile のイメージ参照は `FROM node:24.19.0@sha256:...` のようにタグの後ろへ digest を書けるため成立します。
- 一方、GitHub Actions の `1password/load-secrets-action` は [zizmor の unpinned-tools](https://docs.zizmor.sh/audits/#unpinned-tools) を満たすため `version:` に具体的なバージョン番号の指定が必要ですが、`op` CLI は npm や GitHub Releases で配布されていないため、Docker Hub の `1password/op` を最新バージョンの確認先として使っています。
  - `version:` は action が 1Password CDN から CLI バイナリを取得するための文字列であり、Docker イメージ参照ではありません。

```yaml
- uses: 1password/load-secrets-action@<sha> # action 本体の digest pin は uses 側で実施
  with:
    # renovate: datasource=docker depName=1password/op versioning=semver
    version: "2.38.1"
```

## 検討した選択肢

動作を壊さずにバージョン追従と zizmor の要件を両立するため、次の 3 案から選んでいます。

| 案 | 評価 |
| --- | --- |
| `custom.regex` × `docker` だけ `pinDigests: false` にする | 成立しない digest pin だけを外し、バージョン番号の更新と zizmor 要件を維持できる（採用） |
| `version:` に `@sha256:...` を書き足す | action がバージョン番号として解釈できず壊れるうえ、固定されるのは Docker イメージのハッシュであり実際に取得する 1Password CDN の CLI バイナリを守れない |
| datasource を `docker` 以外にする | `1password/op` のように npm や GitHub Releases に無いツールのバージョン確認先として代替がない |

## 注意点

無効化するのは `custom.regex` × `docker` の digest pin だけですが、同じ組み合わせの他ルールにも一律で適用されます。

- Dockerfile などの Docker 向け manager の digest pin や、`lefthook.yaml` の `bunx` 追従（`custom.regex` × `npm`）には影響しません。
- `customManagers:dockerfileVersions`・`customManagers:makefileVersions` や、利用側リポジトリで独自に追加した `custom.regex` manager で、`@sha256:...` を書ける Docker イメージ参照を扱う場合も、このルールにより digest pin が無効になります。
  - 対象の依存で digest pin が必要なときは、利用側リポジトリの `packageRules` で個別に上書きします。

## 見直しのタイミング

最新バージョンの確認先として `docker` を使う必要がなくなったときに、対象ルールの要否を見直します。

- `op` CLI など追従対象のツールが GitHub Releases や npm などで公式にバージョン一覧を公開するようになったら、datasource を切り替えて本ルールの要否を見直します。
