# version-generate - アーキテクチャ

最終更新: 2026-12-07

> [README](./README.ja.md) に戻る

## 概要

```mermaid
graph TB
    User[ユーザーが /version-generate を実行] --> Skill[SKILL.md<br/>コア契約]
    Skill --> S0[00 リリース担当者検証]
    Skill --> S1[01 バージョン検出]
    Skill --> S2[02 ネット変更収集]
    Skill --> S3[03 分類とバンプ]
    Skill --> S4[04 出力テンプレート]
    Skill --> S5[05 インデックス更新]
    Skill --> S6[06 規則と境界ケース]
    S0 --> Git[git config / gh]
    S1 --> Tags[git fetch / tag / remote]
    S2 --> Diff[git diff / git log]
    S4 --> Out[.doc/version-generate/vX.Y.Z.md]
    S5 --> Index[.doc/version-generate/CHANGELOG.md]
```

## Module: SKILL.md（コア契約）

エントリ元（ネット差分）、必須前提条件、出力先、SemVer マッピングを定義します。各ステップの詳細は `references/` 配下へ相対パスでリンクされています。

```mermaid
graph LR
    subgraph Contract[SKILL.md]
        A[エントリ = ネット差分] --> B[必須前提条件]
        B --> C[2 つの出力ファイル]
        C --> D[SemVer マッピング]
        D --> E[ステップ 0 → 5 実行<br/>失敗時は即中止]
    end
    E --> Scripts[references/00–06]
```

## Module: リリース担当者検証とバージョン検出（00, 01）

```mermaid
graph TB
    subgraph Validate[00 リリース担当者検証]
        V1[git config user.name / email] --> V2{両方設定済み?}
        V2 -->|いいえ| Abort[中止、出力なし]
        V2 -->|はい| V3[gh api user<br/>任意]
    end
    subgraph Detect[01 バージョン検出]
        D1[git fetch --tags --force] --> D2{リモートあり?<br/>origin 優先、なければ先頭}
        D2 -->|はい| B1{--branch 指定?}
        B1 -->|はい| B2[BASE_BRANCH = 指定値]
        B1 -->|いいえ| B3[BASE_BRANCH = main、なければ master]
        B2 --> B4{REMOTE/BASE_BRANCH 存在?}
        B3 --> B4
        B4 -->|いいえ| BAbort[中止]
        B4 -->|はい| D3[REMOTE/BASE_BRANCH に<br/>マージ済みの最新タグ]
        D2 -->|いいえ| B5{--branch 指定?}
        B5 -->|はい| BAbort
        B5 -->|いいえ| D4[ローカル最新タグ]
        D3 --> D5{タグあり?}
        D4 --> D5
        D5 -->|いいえ| D6[LATEST_TAG = v0.0.0]
        D5 -->|はい| D7[LATEST_TAG]
        D7 --> D8[REMOTE_URL を正規化]
        D6 --> D8
    end
    V3 --> D1
```

## Module: ネット変更収集（02）

エントリが存在するかどうかはネット差分が決定し、commit log は属性のみを補完します。

```mermaid
graph TB
    subgraph Collect[02 変更収集]
        C1[git diff --name-status / --stat] --> C2[変更箇所を特定]
        C3[git log 全コミット情報] --> C4[突合]
        C2 --> C4
        C4 -->|ネット差分ゼロ| Drop[除外]
        C4 -->|ネット差分あり| C5[同一トピックを統合<br/>全ハッシュ保持]
        C5 --> C6{Conventional 件名?}
        C6 -->|はい| C7[type をタグにマップ]
        C6 -->|いいえ| C8[ネット差分から分類]
        C7 --> C9{! または BREAKING CHANGE あり?}
        C9 -->|はい| C10{ネット差分でも非互換?}
        C10 -->|はい| C11[BREAKING]
        C10 -->|いいえ| Drop
        C9 -->|いいえ| C12[通常エントリ]
        C8 --> C12
        C3 --> C13[contributors / co_authors<br/>相殺コミット含む]
    end
```

## Module: 分類とバンプ（03）

```mermaid
graph TB
    subgraph Bump[03 分類とバンプ]
        B1{LATEST_TAG = v0.0.0?} -->|はい| B2[v0.1.0]
        B1 -->|いいえ| B3{BREAKING あり?}
        B3 -->|はい| B4[MAJOR]
        B3 -->|いいえ| B5{FEAT あり?}
        B5 -->|はい| B6[MINOR]
        B5 -->|いいえ| B7{PATCH タグあり?}
        B7 -->|はい| B8[PATCH]
        B7 -->|いいえ| B9[type: none]
    end
```

## Module: 出力とインデックス（04, 05）

```mermaid
graph TB
    subgraph Output[04 出力テンプレート]
        O1[Frontmatter<br/>担当者 / 貢献者 / compare] --> O2[Summary<br/>1〜3 文の主題]
        O2 --> O3{breaking?}
        O3 -->|はい| O4[Breaking Changes<br/>Before / After / Migration]
        O3 -->|いいえ| O5[Changes]
        O4 --> O5
        O5 --> O6[Scope<br/>英語のみ]
        O6 --> O7[*** + フッター]
    end
    subgraph Index[05 インデックス更新]
        I1{type = none?} -->|はい| I2[変更なし]
        I1 -->|いいえ| I3[1 行サマリーを先頭追加]
    end
    O7 --> I1
```

## データフロー

```mermaid
sequenceDiagram
    participant User as ユーザー
    participant Agent as Agent Harness
    participant Skill as SKILL.md + references/
    participant Git
    participant FS as .doc/version-generate/

    User->>Agent: /version-generate [args]
    Agent->>Skill: スキル定義を読み込む
    Skill->>Git: git config user.name / email
    alt 未設定
        Skill-->>User: 中止
    else 設定済み
        Skill->>Git: タグ取得、REMOTE/BASE_BRANCH の基準タグ選択
        Skill->>Git: git diff $LATEST_TAG..HEAD
        Skill->>Git: git log $LATEST_TAG..HEAD
        Skill->>Skill: 突合、分類、バージョン計算
        alt ネット差分が空
            Skill-->>User: 変更なし
        else BREAKING に移行ガイドなし
            Skill-->>User: 中止して移行ガイドを要求
        else 通常
            Skill->>FS: スキル CHANGELOG.md に従い既存文書を修復
            Skill->>FS: vX.Y.Z.md を書き込む
            opt type が none 以外
                Skill->>FS: CHANGELOG.md の先頭へ追記
            end
            Skill-->>User: 新バージョンとファイルパス
        end
    end
```

## Supersede 状態機械

```mermaid
stateDiagram-v2
    [*] --> Default
    Default --> CheckSupersede: ユーザーが版を指定し minor を維持
    CheckSupersede --> Default: 撤回宣言なし
    CheckSupersede --> Default: 前タグがすでに公開済み
    CheckSupersede --> Supersede: 隣接する未公開タグを撤回
    Supersede --> Rebase: LATEST_TAG を 1 つ前へ戻す
    Rebase --> Merge: 範囲内の全コミットを統合
    Merge --> Emit: breaking false + supersede note
    Emit --> Cleanup: 撤回版の .md とインデックスを削除
    Cleanup --> [*]: タグ削除を通知
    Default --> [*]: デフォルト規則でバンプ
```

***

©️ 2026 [Pardn Chiu (邱敬幃)](https://www.linkedin.com/in/pardnchiu)
