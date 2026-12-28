# Renovate

English | [日本語](./README.ja.md)

Nozomi's Recommended [Renovate](https://docs.renovatebot.com/) Config.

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

## Quick Start

Create `.github/renovate.json` with the CLI:

```bash
npx -y @nozomiishii/renovate@latest
```

Or create `.github/renovate.json` manually:

```json
{
  "extends": ["github>nozomiishii/renovate"]
}
```

For adding the Renovate GitHub App and configuring Dependabot alerts and security updates, see [Repository Setup](docs/リポジトリへの導入.md) (Japanese).

## Configuration

All shared settings are defined in [default.json](./default.json). See the inline comments (Japanese) for the intent behind each option.

## Customization

To adjust behavior per repository, override options in `.github/renovate.json`. Common patterns are documented in the guides below:

- [`packageRules` Guide](docs/packageRulesの書き方.md) (Japanese): grouping related packages, capping versions with `allowedVersions`, and narrowing `match*` rules
- [JSONata Custom Managers](docs/JSONataカスタムマネージャー.md) (Japanese): tracking versions in custom JSON, YAML, and TOML fields (see [default.json](./default.json) for regex examples)
- [Automerge Policy](docs/自動マージ方針.md) (Japanese): opting out of automerge per repository or package

## Docs

Design decisions and operational notes are collected in [docs/README.md](docs/README.md) (Japanese).
