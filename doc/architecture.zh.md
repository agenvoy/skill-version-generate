# version-generate - 架構

最後更新：2026-12-07

> 返回 [README](./README.zh.md)

## 概覽

```mermaid
graph TB
    User[使用者呼叫 /version-generate] --> Skill[SKILL.md<br/>核心契約]
    Skill --> S0[00 發版者驗證]
    Skill --> S1[01 版本偵測]
    Skill --> S2[02 收集淨變更]
    Skill --> S3[03 分類與升版]
    Skill --> S4[04 輸出模板]
    Skill --> S5[05 更新索引]
    Skill --> S6[06 規則與邊界案例]
    S0 --> Git[git config / gh]
    S1 --> Tags[git fetch / tag / remote]
    S2 --> Diff[git diff / git log]
    S4 --> Out[.doc/version-generate/vX.Y.Z.md]
    S5 --> Index[.doc/version-generate/CHANGELOG.md]
```

## Module: SKILL.md（核心契約）

定義條目來源（淨差異）、硬性前置條件、輸出位置與 SemVer 映射；各步驟細節以相對連結指向 `references/`。

```mermaid
graph LR
    subgraph Contract[SKILL.md]
        A[條目 = 淨差異] --> B[硬性前置條件]
        B --> C[輸出兩個檔案]
        C --> D[SemVer 映射]
        D --> E[執行順序 0 → 5<br/>任一失敗即中止]
    end
    E --> Scripts[references/00–06]
```

## Module: 發版者驗證與版本偵測（00、01）

```mermaid
graph TB
    subgraph Validate[00 發版者驗證]
        V1[git config user.name / email] --> V2{皆存在?}
        V2 -->|否| Abort[中止，不產出]
        V2 -->|是| V3[gh api user<br/>選用]
    end
    subgraph Detect[01 版本偵測]
        D1[git fetch --tags --force] --> D2{有 remote?<br/>優先 origin}
        D2 -->|是| B1{指定 --branch?}
        B1 -->|是| B2[BASE_BRANCH = 指定值]
        B1 -->|否| B3[BASE_BRANCH = main，否則 master]
        B2 --> B4{REMOTE/BASE_BRANCH 存在?}
        B3 --> B4
        B4 -->|否| BAbort[中止]
        B4 -->|是| D3[取已合併進<br/>REMOTE/BASE_BRANCH 的最新 tag]
        D2 -->|否| B5{指定 --branch?}
        B5 -->|是| BAbort
        B5 -->|否| D4[取本地最新 tag]
        D3 --> D5{有 tag?}
        D4 --> D5
        D5 -->|否| D6[LATEST_TAG = v0.0.0]
        D5 -->|是| D7[LATEST_TAG]
        D7 --> D8[正規化 REMOTE_URL]
        D6 --> D8
    end
    V3 --> D1
```

## Module: 收集淨變更（02）

淨 diff 決定條目是否存在，commit log 只提供屬性。

```mermaid
graph TB
    subgraph Collect[02 收集變更]
        C1[git diff --name-status / --stat] --> C2[切出真正變更的區塊]
        C3[git log 完整 commit 資料] --> C4[對帳]
        C2 --> C4
        C4 -->|淨差異為零| Drop[丟棄]
        C4 -->|有淨差異| C5[同主題合併<br/>保留全部 hash]
        C5 --> C6{符合 Conventional?}
        C6 -->|是| C7[依 type 映射標籤]
        C6 -->|否| C8[依淨 diff 內容歸類]
        C7 --> C9{含 ! 或 BREAKING CHANGE?}
        C9 -->|是| C10{淨 diff 仍不相容?}
        C10 -->|是| C11[BREAKING]
        C10 -->|否| Drop
        C9 -->|否| C12[一般條目]
        C8 --> C12
        C3 --> C13[contributors / co_authors<br/>含被抵銷的 commit]
    end
```

## Module: 分類與升版（03）

```mermaid
graph TB
    subgraph Bump[03 分類與升版]
        B1{LATEST_TAG = v0.0.0?} -->|是| B2[v0.1.0]
        B1 -->|否| B3{有 BREAKING?}
        B3 -->|是| B4[MAJOR]
        B3 -->|否| B5{有 FEAT?}
        B5 -->|是| B6[MINOR]
        B5 -->|否| B7{有 PATCH 標籤?}
        B7 -->|是| B8[PATCH]
        B7 -->|否| B9[type: none]
    end
```

## Module: 輸出與索引（04、05）

```mermaid
graph TB
    subgraph Output[04 輸出模板]
        O1[Frontmatter<br/>發版者 / 貢獻者 / compare] --> O2[Summary<br/>1–3 句主軸]
        O2 --> O3{breaking?}
        O3 -->|是| O4[Breaking Changes<br/>Before / After / Migration]
        O3 -->|否| O5[Changes]
        O4 --> O5
        O5 --> O6[Scope<br/>僅英文]
        O6 --> O7[*** + footer]
    end
    subgraph Index[05 更新索引]
        I1{type = none?} -->|是| I2[不更新]
        I1 -->|否| I3[prepend 一行摘要]
    end
    O7 --> I1
```

## 資料流

```mermaid
sequenceDiagram
    participant User as 使用者
    participant Agent as Agent Harness
    participant Skill as SKILL.md + references/
    participant Git
    participant FS as .doc/version-generate/

    User->>Agent: /version-generate [args]
    Agent->>Skill: 載入 skill 定義
    Skill->>Git: git config user.name / email
    alt 缺失
        Skill-->>User: 中止
    else 存在
        Skill->>Git: fetch tags、取 REMOTE/BASE_BRANCH 上的基準 tag
        Skill->>Git: git diff $LATEST_TAG..HEAD
        Skill->>Git: git log $LATEST_TAG..HEAD
        Skill->>Skill: 對帳、分類、計算新版號
        alt 淨 diff 為空
            Skill-->>User: 無淨變更
        else BREAKING 缺 Migration
            Skill-->>User: 中止並要求補充
        else 正常
            Skill->>FS: 依 skill CHANGELOG.md 修正既有產物
            Skill->>FS: 寫入 vX.Y.Z.md
            opt type 不為 none
                Skill->>FS: prepend CHANGELOG.md
            end
            Skill-->>User: 新版號與檔案路徑
        end
    end
```

## Supersede 狀態機

```mermaid
stateDiagram-v2
    [*] --> Default
    Default --> CheckSupersede: 使用者指定版號並保留 minor
    CheckSupersede --> Default: 未宣告撤回上一版
    CheckSupersede --> Default: 上一版已公開被引用
    CheckSupersede --> Supersede: 撤回相鄰且未公開的 tag
    Supersede --> Rebase: LATEST_TAG 退回前一版
    Rebase --> Merge: 合併區間全部 commit
    Merge --> Emit: breaking false + supersede note
    Emit --> Cleanup: 刪除撤回版 .md 與索引條目
    Cleanup --> [*]: 提醒刪除 tag
    Default --> [*]: 依預設規則升版
```

***

©️ 2026 [Pardn Chiu (邱敬幃)](https://www.linkedin.com/in/pardnchiu)
