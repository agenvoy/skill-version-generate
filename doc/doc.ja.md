# version-generate - ドキュメント

最終更新: 2026-12-07

> [README](./README.ja.md) に戻る

## 前提条件

- `SKILL.md` スキルを読み込みシェルコマンドを実行できるエージェントハーネス
- Git（`git log` の `%(trailers)` 形式と `git ls-remote --heads` を使用）
- 対象プロジェクトが Git リポジトリであること
- `git config user.name` と `user.email` が設定済みであること（未設定時は中止）
- `gh` CLI（任意）：認証済みの場合はリリース担当者の GitHub ハンドルを自動補完、未設定時は省略

## インストール

`<skills-dir>` はハーネスがスキャンするスキルディレクトリです。

### GitHub からクローン

```bash
git clone https://github.com/agenvoy/skill-version-generate.git \
    <skills-dir>/version-generate
```

### インストールの確認

```bash
ls <skills-dir>/version-generate/SKILL.md
ls <skills-dir>/version-generate/references/
```

両方のパスが存在する必要があります。`SKILL.md` は `references/` 配下のステップ規則に相対パスでリンクしています。

## 設定

### リリース担当者の識別情報

このスキルは `git config` のみを参照し、独立した設定ファイルは持ちません。

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

### GitHub ハンドル（任意）

```bash
gh auth login
```

認証済みの場合、Frontmatter に `released_by.github` が含まれます。未認証時はその行が省略され、出力には影響しません。

## 使い方

### 基本

```bash
/version-generate
```

以下の順序で実行されます。

1. `git config user.name` / `user.email` を検証
2. リモートタグを取得し、比較ブランチ `<remote>/<--branch>`（リモートは `origin` 優先、なければ最初の `git remote`）またはリモートの `main` → `master` にマージ済みの最新 `vX.Y.Z` を取得（リモートなし時はローカルタグ、タグなし時は `v0.0.0`）
3. `git diff $LATEST_TAG..HEAD` のネット差分からエントリを決定し、commit log はハッシュ・作成者・PR 情報の補完にのみ使用
4. タグを分類して次期バージョンを算出
5. `.doc/version-generate/<NEW_VERSION>.md` を出力
6. 新バージョンを `.doc/version-generate/CHANGELOG.md` の先頭に追加

### 出力ファイル例

```markdown
---
version: v1.3.0
previous: v1.2.3
date: 2026-04-25
type: minor
breaking: false
released_by:
  name: Jane Doe
  email: jane@example.com
contributors:
  - Jane Doe <jane@example.com>
compare: https://github.com/foo/bar/compare/v1.2.3...v1.3.0
---

> v1.2.3 -> v1.3.0

## Summary

Adds an OAuth2 login path and hardens session handling.

## Changes

### FEAT
- Add OAuth2 login flow (#142, @alice) [a3f9c2d]

## Scope

- `pkg/auth/` — FEAT
```

`<details>` 翻訳ブロック、Breaking Changes、フッターを含む完全なテンプレートは `references/04-output-template.md` にあります。

### 別ブランチとの比較

```bash
/version-generate --branch develop
```

`<remote>/develop` にマージ済みの最新タグを基準とします。リモートにそのブランチが存在しない場合、または git リモートがない状態で `--branch` を指定した場合は中止します。

### プレリリース撤回の統合

前のタグが未公開であり、範囲内に BREAKING 変更が含まれる場合はバージョン名と撤回を宣言します。

```bash
/version-generate v0.12.1 keep minor, i will remove v0.12.0 tag
```

ベースタグは撤回対象の 1 つ前のリリースへ戻り、`breaking` は `false` になり、先頭に supersede note が付与され、撤回版の `.md` とインデックスエントリが削除されます。その後、以下を実行します。

```bash
git tag -d v0.12.0
git push --delete origin v0.12.0
```

前のタグがすでに公開・参照されている場合は適用されず、移行ガイド付きで MAJOR バンプされます。

### 既存ドキュメントの自己修復

書き込み前に毎回スキル自身のルート `CHANGELOG.md` を読み込み、「破壊的変更」の各項目を対象プロジェクトの既存 `.doc/version-generate/vA.B.C.md` およびインデックスと照合し、該当箇所を最新仕様に合わせてその場で修正し、一致項目と編集内容を応答に一覧表示します。複数リリース遅れたプロジェクトも 1 回の実行で追従できます（例）：

- 旧式の `### Version Mapping (SemVer)` テーブルの削除
- `.doc/vA.B.C.md` またはルート直下のバージョンファイルを `.doc/version-generate/` へ移動

## 設定リファレンス

### 引数

| 引数 | 形式 | デフォルト | 説明 |
|------|------|------------|------|
| `--branch` | `--branch <name>` または `--branch=<name>` | リモート `main`、なければ `master` | マージ済みの最新 `vX.Y.Z` を比較基準とするブランチ |

### タグとバージョンバンプ

| タグ | 範囲 | バージョン影響 |
|------|------|----------------|
| `BREAKING` | 破壊的変更 | MAJOR (+1.0.0) |
| `FEAT` | 新機能 | MINOR (+0.1.0) |
| `FIX` / `UPDATE` / `ADD` / `REMOVE` / `REFACTOR` / `PERF` / `SECURITY` | 修正と調整 | PATCH (+0.0.1) |
| `STYLE` / `DOC` / `TEST` / `CHORE` | 非機能変更 | バンプなし（`type: none`、インデックス未変更） |

既存タグがない場合、最初のバージョンは常に `v0.1.0` になります。

### Conventional Commits マッピング

| Conventional | 内部タグ |
|--------------|----------|
| `feat` | FEAT |
| `fix` | FIX |
| `perf` | PERF |
| `refactor` | REFACTOR |
| `docs` | DOC |
| `test` | TEST |
| `style` | STYLE |
| `chore` / `build` / `ci` | CHORE |
| `security` | SECURITY |
| `revert` | 対象も範囲内なら両方除外。公開済み機能の取り消しなら REMOVE |
| 任意の type + `!` | BREAKING を付与（ネット差分チェックの通過が必須） |

Conventional 形式に一致しない件名は、ネット差分から直接分類されます。

### ネット差分の扱い

| 範囲内の出来事 | 処理 |
|----------------|------|
| ファイル追加後に削除 | 記載しない（REMOVE としても記載しない） |
| 変更後に元に戻す | 記載しない |
| 複数コミットに跨る同一トピック | 1 エントリに統合し、全ハッシュをカンマ区切りで記載 |
| feat 後に fix で修正 | 修正後の状態として FEAT のみ記載 |
| BREAKING 後に元に戻す | 記載しない（移行ガイド不要） |
| ネット差分が空 | 「no net changes」を出力して生成をスキップ |

### Frontmatter フィールド

| フィールド | 取得元 | 必須 |
|------------|--------|------|
| `version` | 次期バージョン | はい |
| `previous` | 基準タグ | はい |
| `date` | 本日の日付（`YYYY-MM-DD`） | はい |
| `type` | `major` / `minor` / `patch` / `none` | はい |
| `breaking` | `true` / `false` | はい |
| `released_by.name` / `.email` | `git config` | はい |
| `released_by.github` | `gh api user` | 利用不可時は省略 |
| `contributors` | 範囲内の重複除去済み作成者（相殺コミット含む） | はい |
| `co_authors` | 重複除去済み `Co-authored-by` トレーラー | 空時は省略 |
| `compare` | `<remote>/compare/<previous>...<version>` | 非 GitHub リモート時は省略 |

### エントリ形式

| ケース | 例 |
|--------|-----|
| 完全 | `Add OAuth2 login flow (#142, @alice) [a3f9c2d]` |
| PR なし | `Add OAuth2 login flow (@alice) [a3f9c2d]` |
| 最小 | `Add OAuth2 login flow [a3f9c2d]` |
| 統合コミット | `Add OAuth2 login flow (#142, @alice) [a3f9c2d, b8e4d1f]` |

主文が約 25 語を超える場合、または 3 つ以上の事実を連結する場合は、短い主文＋4 スペースインデントの子項目（1 項目 1 事実）に分割します。`(#PR, @author) [hash]` は主文にのみ残し、翻訳でも同じ構造を維持し、インデックスの集計には主文のみを数えます。

```markdown
- Add manual human verification to `fetch_page` (@pardnchiu) [5e34c416, dd72e5d1]
    - Ask the user whether to verify manually when a headed fetch hits a challenge
    - Open a browser window and wait up to 5 minutes
```

### セクション規則

| セクション | ルール |
|------------|--------|
| Summary | 1〜3 文、英語 ≤ 80 words、中国語 ≤ 120 文字、固有名 ≤ 2、主題のみ |
| Breaking Changes | `breaking: true` の場合のみ出力。Before / After / Migration が必須 |
| Changes | エントリごとに 1 つのネット差分、最終状態を記述 |
| Scope | 英語のみ、`` - `<path>` — TAG1, TAG2 `` 形式、翻訳なし |

### マスターインデックスエントリ

```markdown
- [v1.3.0](./v1.3.0.md) — 2026-04-25 — 1 feat, 1 fix
```

バージョンバンプ対象のタグのみを `breaking → feat → fix → update → security → refactor → perf → add → remove` 順で集計し、BREAKING は `⚠️ N breaking` と表示します。

### 中止条件

| ケース | 結果 |
|--------|------|
| `git config user.name` / `user.email` 未設定 | Step 0 で中止、ファイル出力なし |
| `--branch` 指定ブランチ（未指定時はリモート `main` / `master`）がリモートに不在 | Step 1 で中止 |
| git リモートなしで `--branch` を指定 | Step 1 で中止 |
| BREAKING に移行ガイドがない | 中止して追記を要求 |
| タグ以降コミットなし、またはネット差分が空 | 生成をスキップ |

***

©️ 2026 [Pardn Chiu (邱敬幃)](https://www.linkedin.com/in/pardnchiu)
