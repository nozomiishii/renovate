---
tags:
  - renovate
  - custom-managers
  - jsonata
aliases:
  - JSONata
  - customManagers
  - カスタムマネージャー
---

# JSONata カスタムマネージャー

JSON・YAML・TOML の値を追う場合は、正規表現マネージャーより JSONata カスタムマネージャーの方がキー順や改行の変化に強く書けます。

## 具体例

JSON ファイルから `devEngines.runtime` 内の `bun` バージョンを抽出し、GitHub Releases を参照する例です。

```json
{
  "customManagers": [
    {
      "description": "Track devEngines.runtime Bun version in package.json",
      "customType": "jsonata",
      "fileFormat": "json",
      "managerFilePatterns": ["/(^|/)package\\.json$/"],
      "matchStrings": [
        "$exists(devEngines.runtime[name = 'bun'].version) ? [{\"depName\": \"bun\", \"currentValue\": devEngines.runtime[name = 'bun'].version, \"datasource\": \"github-releases\", \"packageName\": \"oven-sh/bun\", \"extractVersion\": \"^bun-v(?<version>.+)$\"}] : []"
      ]
    }
  ]
}
```

複数の条件を組み合わせるときは `&&` ではなく `and` / `or` を使います。

```text
$exists(devEngines.runtime) and $exists(devEngines.runtime[name = 'node'].version) ? [...] : []
```

## 書くときの注意点

- JSONata に `&&` はないため、`and` / `or` と三項演算子 `cond ? a : b` を使います。三項演算子の `:` は省略できません。
- `bun` のようにツール名と同名の datasource が無いケースがあるため、`datasource` は抽出した値から組み立てず対象ごとに固定で書きます。
  - 過去に使っていた実例は [devEngines 追跡時の設定](https://github.com/nozomiishii/renovate/blob/76a3fbdb8a634ca81ec0bd11c110bc59a0cae6fc/default.json#L225-L258) を参照してください。

## 参考

- [customManagers 設定 (Renovate Docs)](https://docs.renovatebot.com/configuration-options/#custommanagers)
- [JSONata Custom Manager (Renovate Docs)](https://docs.renovatebot.com/modules/manager/jsonata/)
- [JSONata 公式ドキュメント](https://docs.jsonata.org/)
- [JSONata Playground](https://try.jsonata.org)
