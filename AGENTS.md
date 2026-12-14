# Repository Guidelines

全リポジトリ共通の Renovate 共有設定（`default.json`）を管理するリポジトリ。

## ドキュメントの入口

設計判断の全体マップは [docs/README.md](docs/README.md) にある。各オプションの意図は [default.json](default.json) のコメントに記載している。

## 作業の決まり

- `default.json` やドキュメントを変更したら、コミット前に `pnpm validate` と `pnpm format` を通す。
