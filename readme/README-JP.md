<p align="center">
  <img src="../assets/readme/logo.svg" width="56" height="56" alt="Trapar Waves">
</p>

# Trapar-waves Renovate Config

![GitHub last commit](https://img.shields.io/github/last-commit/Trapar-waves/renovate-config)
![Renovate](https://img.shields.io/badge/renovate-enabled-blue)

---

[English](../README.md) | [中文](./README-CN.md) | [Русский язык](./README-RU.md)

> Trapar Waves 各リポジトリ共通の Renovate preset。

## 使い方

各テンプレートリポジトリの `renovate.json` に次を記述します。

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>Trapar-waves/renovate-config"]
}
```

Renovate は本リポジトリルートの [`default.json`](../default.json) を読み込みます。

## ポリシー概要

- `config:best-practices` をベース（週次 lockfile メンテナンス、changelog リンク、replacements など）
- `minimumReleaseAge`: 1 日、`internalChecksFilter`: flexible
- `rangeStrategy`: bump
- グループ化: React、Rsbuild、`@trapar-waves/*`
- Renovate の自動マージは使いません。PR は作成され、レビュー待ちになります
- 本ワークスペースのスケジュールタスクがマージします（`.claude/skills/workspace-pr-sync`、Orca automation `renovate-pr-sync`）。対象はボット作成の非 major PR のみで、コンフリクト・ドラフト・判定不能な更新タイプはスキップして `.merge-results.json` に記録します
- Major 更新は常に人間がマージします

## ローカル検証

```bash
npx --yes -p renovate renovate-config-validator default.json
```

## 注意事項

- `minimumReleaseAge` は lock file maintenance 系の更新ではサポートが限定的です。詳細は [Renovate ドキュメント](https://docs.renovatebot.com/key-concepts/minimum-release-age) を参照してください。
- `default.json` の変更が `main` にマージされると、本 preset を `extends` するリポジトリは次回の Renovate 実行で反映されます。

## バージョン固定

タグでバージョンを固定できます。例: `github>Trapar-waves/renovate-config#v1.0.0`

## License

MIT License © 2025 Trapar Waves

## 🔗 リンク

- **リポジトリ：** https://github.com/Trapar-waves/renovate-config
- **イシュー：** https://github.com/Trapar-waves/renovate-config/issues
- **ウェブサイト：** https://trapar-waves.github.io/website/
- **ドキュメント：** https://trapar-waves.github.io/website/docs/

---

名前は『エウレカセブン』のトラパー・ウェイヴに由来しています。