# version-generate - Architecture

Last updated: 2026-12-07

> Back to [README](../README.md)

## Overview

```mermaid
graph TB
    User[User runs /version-generate] --> Skill[SKILL.md<br/>Core contract]
    Skill --> S0[00 Releaser validation]
    Skill --> S1[01 Version detection]
    Skill --> S2[02 Net change collection]
    Skill --> S3[03 Classify and bump]
    Skill --> S4[04 Output template]
    Skill --> S5[05 Index update]
    Skill --> S6[06 Rules and edge cases]
    S0 --> Git[git config / gh]
    S1 --> Tags[git fetch / tag / remote]
    S2 --> Diff[git diff / git log]
    S4 --> Out[.doc/version-generate/vX.Y.Z.md]
    S5 --> Index[.doc/version-generate/CHANGELOG.md]
```

## Module: SKILL.md (Core Contract)

Defines the entry source (net diff), hard prerequisites, output locations, and SemVer mapping; step details are linked from `references/` by relative path.

```mermaid
graph LR
    subgraph Contract[SKILL.md]
        A[Entry = net diff] --> B[Hard prerequisites]
        B --> C[Two output files]
        C --> D[SemVer mapping]
        D --> E[Run steps 0 → 5<br/>abort on any failure]
    end
    E --> Scripts[references/00–06]
```

## Module: Releaser Validation and Version Detection (00, 01)

```mermaid
graph TB
    subgraph Validate[00 Releaser Validation]
        V1[git config user.name / email] --> V2{Both set?}
        V2 -->|No| Abort[Abort, no output]
        V2 -->|Yes| V3[gh api user<br/>optional]
    end
    subgraph Detect[01 Version Detection]
        D1[git fetch --tags --force] --> D2{Has remote?<br/>origin, else first}
        D2 -->|Yes| B1{--branch given?}
        B1 -->|Yes| B2[BASE_BRANCH = given]
        B1 -->|No| B3[BASE_BRANCH = main, else master]
        B2 --> B4{REMOTE/BASE_BRANCH exists?}
        B3 --> B4
        B4 -->|No| BAbort[Abort]
        B4 -->|Yes| D3[Latest tag merged<br/>into REMOTE/BASE_BRANCH]
        D2 -->|No| B5{--branch given?}
        B5 -->|Yes| BAbort
        B5 -->|No| D4[Latest local tag]
        D3 --> D5{Tag found?}
        D4 --> D5
        D5 -->|No| D6[LATEST_TAG = v0.0.0]
        D5 -->|Yes| D7[LATEST_TAG]
        D7 --> D8[Normalize REMOTE_URL]
        D6 --> D8
    end
    V3 --> D1
```

## Module: Net Change Collection (02)

The net diff decides whether an entry exists; the commit log only supplies attributes.

```mermaid
graph TB
    subgraph Collect[02 Collect Changes]
        C1[git diff --name-status / --stat] --> C2[Identify changed areas]
        C3[git log full commit data] --> C4[Reconcile]
        C2 --> C4
        C4 -->|Zero net diff| Drop[Drop]
        C4 -->|Net diff present| C5[Merge same topic<br/>keep all hashes]
        C5 --> C6{Conventional subject?}
        C6 -->|Yes| C7[Map type to tag]
        C6 -->|No| C8[Classify from net diff]
        C7 --> C9{Has ! or BREAKING CHANGE?}
        C9 -->|Yes| C10{Still incompatible in net diff?}
        C10 -->|Yes| C11[BREAKING]
        C10 -->|No| Drop
        C9 -->|No| C12[Regular entry]
        C8 --> C12
        C3 --> C13[contributors / co_authors<br/>including cancelled commits]
    end
```

## Module: Classify and Bump (03)

```mermaid
graph TB
    subgraph Bump[03 Classify and Bump]
        B1{LATEST_TAG = v0.0.0?} -->|Yes| B2[v0.1.0]
        B1 -->|No| B3{Any BREAKING?}
        B3 -->|Yes| B4[MAJOR]
        B3 -->|No| B5{Any FEAT?}
        B5 -->|Yes| B6[MINOR]
        B5 -->|No| B7{Any PATCH tag?}
        B7 -->|Yes| B8[PATCH]
        B7 -->|No| B9[type: none]
    end
```

## Module: Output and Index (04, 05)

```mermaid
graph TB
    subgraph Output[04 Output Template]
        O1[Frontmatter<br/>releaser / contributors / compare] --> O2[Summary<br/>1–3 sentence theme]
        O2 --> O3{breaking?}
        O3 -->|Yes| O4[Breaking Changes<br/>Before / After / Migration]
        O3 -->|No| O5[Changes]
        O4 --> O5
        O5 --> O6[Scope<br/>English only]
        O6 --> O7[*** + footer]
    end
    subgraph Index[05 Index Update]
        I1{type = none?} -->|Yes| I2[Leave untouched]
        I1 -->|No| I3[Prepend one summary line]
    end
    O7 --> I1
```

## Data Flow

```mermaid
sequenceDiagram
    participant User
    participant Agent as Agent Harness
    participant Skill as SKILL.md + references/
    participant Git
    participant FS as .doc/version-generate/

    User->>Agent: /version-generate [args]
    Agent->>Skill: Load skill definition
    Skill->>Git: git config user.name / email
    alt Missing
        Skill-->>User: Abort
    else Present
        Skill->>Git: Fetch tags, pick base tag on REMOTE/BASE_BRANCH
        Skill->>Git: git diff $LATEST_TAG..HEAD
        Skill->>Git: git log $LATEST_TAG..HEAD
        Skill->>Skill: Reconcile, classify, compute version
        alt Empty net diff
            Skill-->>User: No net changes
        else BREAKING without migration
            Skill-->>User: Abort and request migration
        else Normal
            Skill->>FS: Fix existing docs per skill CHANGELOG.md
            Skill->>FS: Write vX.Y.Z.md
            opt type is not none
                Skill->>FS: Prepend CHANGELOG.md
            end
            Skill-->>User: New version and file path
        end
    end
```

## Supersede State Machine

```mermaid
stateDiagram-v2
    [*] --> Default
    Default --> CheckSupersede: User names version and keeps minor
    CheckSupersede --> Default: No withdrawal declared
    CheckSupersede --> Default: Previous tag already public
    CheckSupersede --> Supersede: Withdraw adjacent unpublished tag
    Supersede --> Rebase: LATEST_TAG falls back one release
    Rebase --> Merge: Merge all commits in range
    Merge --> Emit: breaking false + supersede note
    Emit --> Cleanup: Remove withdrawn .md and index entry
    Cleanup --> [*]: Remind to delete tag
    Default --> [*]: Bump by default rules
```

***

©️ 2026 [Pardn Chiu (邱敬幃)](https://www.linkedin.com/in/pardnchiu)
