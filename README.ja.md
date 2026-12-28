# Renovate

[English](./README.md) | 日本語

Nozomi 推奨の [Renovate](https://docs.renovatebot.com/) 共有設定です。

<!-- Main Image -->
<br>
<div align="center">
  <img src="https://media.giphy.com/media/FsSCH3UTQHIfnLHmBj/giphy.gif" alt="reborn" width="480" />
</div>
<div align="right">
  <small>via GIPHY</small>
</div>
<br>
<!-- shields -->
<div align="center">
  <a target="_blank" href="https://badge.fury.io/js/@nozomiishii%2Frenovate">
    <img alt="npm version" src="https://badge.fury.io/js/@nozomiishii%2Frenovate.svg">
  </a>
  <a target="_blank" href="https://open.vscode.dev/nozomiishii/renovate">
    <img alt="Open in VSCode" src="https://img.shields.io/static/v1?logo=visualstudiocode&label=&message=Open%20in%20VSCode&labelColor=2c2c32&color=007acc&logoColor=007acc">
  </a>
  <a target="_blank" href="https://twitter.com/nozomiishii_dev">
    <img alt="twitter" src="https://img.shields.io/twitter/follow/nozomiishii_dev?style=social&label=Follow">
  </a>
</div>
<br>

## クイックスタート

CLI で `.github/renovate.json` を生成します。

```bash
npx -y @nozomiishii/renovate@latest
```

手動で作成する場合は `.github/renovate.json` に次を記述します。

```json
{
  "extends": ["github>nozomiishii/renovate"]
}
```

Renovate App の追加や Dependabot alerts・security updates の設定手順は [リポジトリへの導入](docs/リポジトリへの導入.md) を参照してください。

## 設定

共有設定はすべて [default.json](./default.json) にまとめています。各オプションの意図はインラインコメントを参照してください。

## カスタマイズ

リポジトリごとに挙動を調整する場合は `.github/renovate.json` で上書きします。よくある設定例は次のガイドにまとめています。

- [`packageRules` の書き方](docs/packageRulesの書き方.md): パッケージのグループ化、`allowedVersions` によるバージョン制限、`match*` の絞り込み
- [JSONata カスタムマネージャー](docs/JSONataカスタムマネージャー.md): JSON・YAML・TOML の独自フィールドからのバージョン抽出（正規表現の例は [default.json](./default.json) を参照）
- [自動マージ方針](docs/自動マージ方針.md): リポジトリやパッケージ単位での自動マージ抑止

## ドキュメント

設計判断や運用ノウハウの一覧は [docs/README.md](docs/README.md) を参照してください。
