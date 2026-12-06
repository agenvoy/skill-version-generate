# version-generate - 아키텍처

최종 업데이트: 2026-12-07

> [README](./README.ko.md)로 돌아가기

## 개요

```mermaid
graph TB
    User[사용자가 /version-generate 실행] --> Skill[SKILL.md<br/>핵심 계약]
    Skill --> S0[00 배포자 검증]
    Skill --> S1[01 버전 감지]
    Skill --> S2[02 순 변경 수집]
    Skill --> S3[03 분류 및 증가]
    Skill --> S4[04 출력 템플릿]
    Skill --> S5[05 인덱스 갱신]
    Skill --> S6[06 규칙 및 경계 사례]
    S0 --> Git[git config / gh]
    S1 --> Tags[git fetch / tag / remote]
    S2 --> Diff[git diff / git log]
    S4 --> Out[.doc/version-generate/vX.Y.Z.md]
    S5 --> Index[.doc/version-generate/CHANGELOG.md]
```

## Module: SKILL.md (핵심 계약)

항목 출처(순 차이), 필수 사전 조건, 출력 위치, SemVer 매핑을 정의하며 각 단계 세부 규칙은 `references/`에서 상대 경로로 연결됩니다.

```mermaid
graph LR
    subgraph Contract[SKILL.md]
        A[항목 = 순 차이] --> B[필수 사전 조건]
        B --> C[2개 출력 파일]
        C --> D[SemVer 매핑]
        D --> E[0 → 5단계 실행<br/>실패 시 즉시 중단]
    end
    E --> Scripts[references/00–06]
```

## Module: 배포자 검증 및 버전 감지 (00, 01)

```mermaid
graph TB
    subgraph Validate[00 배포자 검증]
        V1[git config user.name / email] --> V2{모두 설정됨?}
        V2 -->|아니요| Abort[중단, 출력 없음]
        V2 -->|예| V3[gh api user<br/>선택 사항]
    end
    subgraph Detect[01 버전 감지]
        D1[git fetch --tags --force] --> D2{원격 있음?<br/>origin 우선, 없으면 첫 번째}
        D2 -->|예| B1{--branch 지정?}
        B1 -->|예| B2[BASE_BRANCH = 지정값]
        B1 -->|아니요| B3[BASE_BRANCH = main, 없으면 master]
        B2 --> B4{REMOTE/BASE_BRANCH 존재?}
        B3 --> B4
        B4 -->|아니요| BAbort[중단]
        B4 -->|예| D3[REMOTE/BASE_BRANCH에<br/>병합된 최신 태그]
        D2 -->|아니요| B5{--branch 지정?}
        B5 -->|예| BAbort
        B5 -->|아니요| D4[로컬 최신 태그]
        D3 --> D5{태그 있음?}
        D4 --> D5
        D5 -->|아니요| D6[LATEST_TAG = v0.0.0]
        D5 -->|예| D7[LATEST_TAG]
        D7 --> D8[REMOTE_URL 정규화]
        D6 --> D8
    end
    V3 --> D1
```

## Module: 순 변경 수집 (02)

항목 존재 여부는 순 diff가 결정하며, commit log는 속성만 보완합니다.

```mermaid
graph TB
    subgraph Collect[02 변경 수집]
        C1[git diff --name-status / --stat] --> C2[변경 영역 식별]
        C3[git log 전체 커밋 데이터] --> C4[대조]
        C2 --> C4
        C4 -->|순 차이 없음| Drop[제외]
        C4 -->|순 차이 있음| C5[동일 주제 병합<br/>모든 해시 유지]
        C5 --> C6{Conventional 제목?}
        C6 -->|예| C7[type을 태그로 매핑]
        C6 -->|아니요| C8[순 diff에서 분류]
        C7 --> C9{! 또는 BREAKING CHANGE 포함?}
        C9 -->|예| C10{순 diff에서도 비호환?}
        C10 -->|예| C11[BREAKING]
        C10 -->|아니요| Drop
        C9 -->|아니요| C12[일반 항목]
        C8 --> C12
        C3 --> C13[contributors / co_authors<br/>상쇄 커밋 포함]
    end
```

## Module: 분류 및 증가 (03)

```mermaid
graph TB
    subgraph Bump[03 분류 및 증가]
        B1{LATEST_TAG = v0.0.0?} -->|예| B2[v0.1.0]
        B1 -->|아니요| B3{BREAKING 있음?}
        B3 -->|예| B4[MAJOR]
        B3 -->|아니요| B5{FEAT 있음?}
        B5 -->|예| B6[MINOR]
        B5 -->|아니요| B7{PATCH 태그 있음?}
        B7 -->|예| B8[PATCH]
        B7 -->|아니요| B9[type: none]
    end
```

## Module: 출력 및 인덱스 (04, 05)

```mermaid
graph TB
    subgraph Output[04 출력 템플릿]
        O1[Frontmatter<br/>배포자 / 기여자 / compare] --> O2[Summary<br/>1–3문장 주제]
        O2 --> O3{breaking?}
        O3 -->|예| O4[Breaking Changes<br/>Before / After / Migration]
        O3 -->|아니요| O5[Changes]
        O4 --> O5
        O5 --> O6[Scope<br/>영어만]
        O6 --> O7[*** + 바닥글]
    end
    subgraph Index[05 인덱스 갱신]
        I1{type = none?} -->|예| I2[유지]
        I1 -->|아니요| I3[요약 1줄 상단 추가]
    end
    O7 --> I1
```

## 데이터 흐름

```mermaid
sequenceDiagram
    participant User as 사용자
    participant Agent as Agent Harness
    participant Skill as SKILL.md + references/
    participant Git
    participant FS as .doc/version-generate/

    User->>Agent: /version-generate [args]
    Agent->>Skill: 스킬 정의 로드
    Skill->>Git: git config user.name / email
    alt 누락
        Skill-->>User: 중단
    else 존재
        Skill->>Git: 태그 가져오기, REMOTE/BASE_BRANCH 기준 태그 선택
        Skill->>Git: git diff $LATEST_TAG..HEAD
        Skill->>Git: git log $LATEST_TAG..HEAD
        Skill->>Skill: 대조, 분류, 버전 계산
        alt 빈 순 diff
            Skill-->>User: 순 변경 없음
        else 마이그레이션 없는 BREAKING
            Skill-->>User: 중단 후 마이그레이션 요청
        else 정상
            Skill->>FS: 스킬 CHANGELOG.md에 따라 기존 문서 복구
            Skill->>FS: vX.Y.Z.md 작성
            opt type이 none이 아님
                Skill->>FS: CHANGELOG.md 상단 추가
            end
            Skill-->>User: 새 버전 및 파일 경로
        end
    end
```

## Supersede 상태 머신

```mermaid
stateDiagram-v2
    [*] --> Default
    Default --> CheckSupersede: 사용자가 버전을 지정하고 minor 유지
    CheckSupersede --> Default: 철회 선언 없음
    CheckSupersede --> Default: 이전 태그가 이미 공개됨
    CheckSupersede --> Supersede: 인접 미공개 태그 철회
    Supersede --> Rebase: LATEST_TAG를 이전 릴리스로 후퇴
    Rebase --> Merge: 범위 내 모든 커밋 병합
    Merge --> Emit: breaking false + supersede note
    Emit --> Cleanup: 철회된 .md 및 인덱스 항목 제거
    Cleanup --> [*]: 태그 삭제 안내
    Default --> [*]: 기본 규칙으로 버전 증가
```

***

©️ 2026 [Pardn Chiu (邱敬幃)](https://www.linkedin.com/in/pardnchiu)
