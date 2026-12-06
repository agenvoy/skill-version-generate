最終更新: 2026-12-07

> [!NOTE]
> この README は [SKILL](https://github.com/agenvoy/skill-readme-generate) によって生成されました。<br>
> この skill の実装はすべて agent によって生成され、開発者は入出力の調整のみを行っています。

***

<p align="center">
<strong>STRUCTURED CHANGELOGS WITH SEMVER AUTOMATION AND TRACEABILITY!</strong>
</p>

<p align="center">
<a href="../LICENSE"><img src="https://img.shields.io/github/license/agenvoy/skill-version-generate?include_prereleases&style=for-the-badge" alt="License"></a>
</p>

<p align="center">
<a href="../README.md">English</a> · <a href="./README.zh.md">繁體中文</a> · <strong>日本語</strong> · <a href="./README.ko.md">한국어</a>
</p>

***

> ネット差分エントリ、自動 SemVer バンプ、追跡可能なリリースメタデータを備えた Agent Skill 向けの変更履歴・リリースノートジェネレーター

## 目次

- [機能](#機能)
- [アーキテクチャ](#アーキテクチャ)
- [ライセンス](#ライセンス)
- [Author](#author)

## 機能

> `/version-generate` · [ドキュメント](./doc.ja.md)

- **ネット差分エントリ** — ローカルのみのタグではなくリモートブランチ（`--branch`、デフォルト main / master）上の最新タグと HEAD のネット差分のみからエントリを生成するため、追加後に削除・変更後に元に戻された変更は一切含まれません。
- **自動 SemVer バンプ** — BREAKING > FEAT > PATCH の優先順位で次期バージョンを決定し、タグが存在しない場合は `v0.1.0` から開始します。
- **破壊的変更の二重チェック** — BREAKING はネット差分上でも非互換が残る場合のみ採用され、移行ガイドが欠けている場合は生成を中止します。
- **追跡可能なリリースメタデータ** — Frontmatter にリリース担当者、貢献者、共同作成者、比較リンクを記録し、各エントリに PR、作成者、関連する全コミットハッシュを付与します。
- **プレリリース撤回の統合** — 未公開の前タグを撤回する際、内部再編の破壊的変更を同一マイナーリリースへ統合し、公開されなかったメジャーバンプを防ぎます。

## アーキテクチャ

> [完全なアーキテクチャ](./architecture.ja.md)

```mermaid
graph TB
    A[ユーザーが /version-generate を実行] --> B[SKILL.md 契約]
    B --> C[references/ ステップ規則]
    C --> D[git config / tag / diff / log]
    D --> E[.doc/version-generate/vX.Y.Z.md]
    D --> F[.doc/version-generate/CHANGELOG.md]
```

## ライセンス

本プロジェクトは [MIT LICENSE](../LICENSE) の下でライセンスされています。

## Author

Just [open an issue](https://github.com/agenvoy/skill-version-generate/issues/new) to share an idea.

<a href="https://github.com/agenvoy/skill-version-generate/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=agenvoy/skill-version-generate&cache_bust=2026-12-07" alt="skill-version-generate contributors" />
</a>

***

©️ 2026 [Pardn Chiu (邱敬幃)](https://www.linkedin.com/in/pardnchiu)
