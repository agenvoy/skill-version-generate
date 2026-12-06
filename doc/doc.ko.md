# version-generate - 문서

최종 업데이트: 2026-12-07

> [README](./README.ko.md)로 돌아가기

## 사전 요구 사항

- `SKILL.md` 스킬을 로드하고 셸 명령을 실행할 수 있는 에이전트 하네스
- Git (`git log`의 `%(trailers)` 형식과 `git ls-remote --heads` 사용)
- 대상 프로젝트가 Git 저장소여야 함
- `git config user.name`과 `user.email`이 설정되어 있어야 함 (미설정 시 중단)
- `gh` CLI (선택 사항): 인증된 경우 배포자의 GitHub 핸들을 자동 입력, 미인증 시 생략

## 설치

`<skills-dir>`은 하네스가 스캔하는 스킬 디렉터리입니다.

### GitHub에서 클론

```bash
git clone https://github.com/agenvoy/skill-version-generate.git \
    <skills-dir>/version-generate
```

### 설치 확인

```bash
ls <skills-dir>/version-generate/SKILL.md
ls <skills-dir>/version-generate/references/
```

두 경로가 모두 존재해야 하며, `SKILL.md`는 `references/` 아래 단계별 규칙을 상대 경로로 링크합니다.

## 설정

### 배포자 신원

스킬은 `git config`만 읽으며 별도의 설정 파일이 없습니다.

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

### GitHub 핸들 (선택 사항)

```bash
gh auth login
```

인증되면 frontmatter에 `released_by.github`가 포함되며, 미인증 시 해당 줄이 생략되고 출력에는 영향을 주지 않습니다.

## 사용법

### 기본 실행

```bash
/version-generate
```

다음 순서로 실행됩니다.

1. `git config user.name` / `user.email` 검증
2. 원격 태그를 가져와 비교 브랜치 `<remote>/<--branch>`(원격은 `origin` 우선, 없으면 첫 번째 `git remote`) 또는 원격 `main`, 이어서 `master`에 병합된 최신 `vX.Y.Z` 선택 (원격이 없으면 로컬 태그, 태그가 없으면 `v0.0.0`)
3. `git diff $LATEST_TAG..HEAD`의 순 차이로 항목을 결정하고 커밋 로그는 해시, 작성자, PR 정보에만 사용
4. 태그를 분류하고 다음 버전 계산
5. `.doc/version-generate/<NEW_VERSION>.md` 작성
6. `.doc/version-generate/CHANGELOG.md` 상단에 새 버전 추가

### 출력 파일 예시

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

`<details>` 번역 블록, Breaking Changes, 바닥글을 포함한 전체 템플릿은 `references/04-output-template.md`에 있습니다.

### 다른 브랜치와 비교

```bash
/version-generate --branch develop
```

`<remote>/develop`에 병합된 최신 태그를 기준으로 사용합니다. 원격에 해당 브랜치가 없거나 git 원격 없이 `--branch`를 지정하면 생성이 중단됩니다.

### 프리릴리스 철회 통합

이전 태그가 미공개 상태이고 범위에 BREAKING 변경이 포함된 경우 버전명과 철회를 선언합니다.

```bash
/version-generate v0.12.1 keep minor, i will remove v0.12.0 tag
```

기준 태그는 철회된 버전 직전의 릴리스로 되돌아가고, `breaking`은 `false`가 되며, 문서 상단에 supersede 안내가 추가되고 철회된 버전의 `.md`와 인덱스 항목이 제거됩니다. 이후 다음을 실행합니다.

```bash
git tag -d v0.12.0
git push --delete origin v0.12.0
```

이전 태그가 이미 공개되어 참조된 경우에는 적용되지 않으며 마이그레이션 안내와 함께 MAJOR 버전이 올라갑니다.

### 기존 문서 자가 복구

작성 전 매 실행마다 스킬 루트의 `CHANGELOG.md`를 읽고 각 "Breaking changes" 항목을 대상 프로젝트의 기존 `.doc/version-generate/vA.B.C.md` 파일 및 인덱스와 대조하여 일치 항목을 최신 사양에 맞게 제자리에서 수정하고 응답에 일치 항목과 수정 내역을 나열합니다. 여러 릴리스 뒤처진 프로젝트도 한 번의 실행으로 최신화됩니다(예):

- 구형 `### Version Mapping (SemVer)` 테이블 제거
- `.doc/vA.B.C.md` 또는 루트 수준 버전 파일을 `.doc/version-generate/`로 이동

## 설정 레퍼런스

### 인수

| 인수 | 형식 | 기본값 | 설명 |
|------|------|--------|------|
| `--branch` | `--branch <name>` 또는 `--branch=<name>` | 원격 `main`, 없으면 `master` | 병합된 최신 `vX.Y.Z`를 비교 기준으로 사용할 브랜치 |

### 태그 및 버전 증가

| 태그 | 범위 | 버전 영향 |
|------|------|-----------|
| `BREAKING` | 호환성 변경 | MAJOR (+1.0.0) |
| `FEAT` | 새 기능 | MINOR (+0.1.0) |
| `FIX` / `UPDATE` / `ADD` / `REMOVE` / `REFACTOR` / `PERF` / `SECURITY` | 수정 및 조정 | PATCH (+0.0.1) |
| `STYLE` / `DOC` / `TEST` / `CHORE` | 비기능 변경 | 증가 없음 (`type: none`, 인덱스 유지) |

기존 태그가 없으면 첫 버전은 항상 `v0.1.0`입니다.

### Conventional Commits 매핑

| Conventional | 내부 태그 |
|--------------|-----------|
| `feat` | FEAT |
| `fix` | FIX |
| `perf` | PERF |
| `refactor` | REFACTOR |
| `docs` | DOC |
| `test` | TEST |
| `style` | STYLE |
| `chore` / `build` / `ci` | CHORE |
| `security` | SECURITY |
| `revert` | 대상도 범위 내이면 둘 다 제외, 배포된 기능 되돌리기면 REMOVE |
| 임의 type + `!` | BREAKING 추가 (순 차이 검증 통과 필수) |

Conventional 형식에 맞지 않는 제목은 순 차이에서 직접 분류합니다.

### 순 차이 처리

| 범위 내 발생 사항 | 처리 |
|-------------------|------|
| 파일 추가 후 삭제 | 미기재 (REMOVE로도 기재 안 함) |
| 변경 후 되돌림 | 미기재 |
| 여러 커밋에 걸친 동일 주제 | 1개 항목으로 병합하고 모든 해시를 쉼표로 구분 |
| feat 이후 fix로 수정 | 수정된 형태를 설명하는 FEAT로만 기재 |
| BREAKING 이후 되돌림 | 미기재, 마이그레이션 불필요 |
| 순 차이가 비어 있음 | "no net changes" 출력 후 생성 건너뜀 |

### Frontmatter 필드

| 필드 | 출처 | 필수 |
|------|------|------|
| `version` | 다음 버전 | 예 |
| `previous` | 기준 태그 | 예 |
| `date` | 오늘 날짜 (`YYYY-MM-DD`) | 예 |
| `type` | `major` / `minor` / `patch` / `none` | 예 |
| `breaking` | `true` / `false` | 예 |
| `released_by.name` / `.email` | `git config` | 예 |
| `released_by.github` | `gh api user` | 불가 시 생략 |
| `contributors` | 범위 내 중복 제거된 작성자 (상쇄 커밋 포함) | 예 |
| `co_authors` | 중복 제거된 `Co-authored-by` 트레일러 | 비어 있으면 생략 |
| `compare` | `<remote>/compare/<previous>...<version>` | 비 GitHub 원격 시 생략 |

### 항목 형식

| 사례 | 예시 |
|------|------|
| 전체 | `Add OAuth2 login flow (#142, @alice) [a3f9c2d]` |
| PR 없음 | `Add OAuth2 login flow (@alice) [a3f9c2d]` |
| 최소 | `Add OAuth2 login flow [a3f9c2d]` |
| 병합 커밋 | `Add OAuth2 login flow (#142, @alice) [a3f9c2d, b8e4d1f]` |

주 문장이 약 25단어를 넘거나 3개 이상의 사실을 연결할 때는 짧은 주 문장 + 4칸 들여쓰기 하위 항목(항목당 1개 사실)으로 나눕니다. `(#PR, @author) [hash]` 접미사는 주 문장에만 남기고 번역도 동일 구조를 유지하며 인덱스 카운트는 주 문장만 포함합니다.

```markdown
- Add manual human verification to `fetch_page` (@pardnchiu) [5e34c416, dd72e5d1]
    - Ask the user whether to verify manually when a headed fetch hits a challenge
    - Open a browser window and wait up to 5 minutes
```

### 섹션 규칙

| 섹션 | 규칙 |
|------|------|
| Summary | 1–3문장, 영어 ≤ 80단어, 중국어 ≤ 120자, 구체적 이름 ≤ 2개, 주제만 기술 |
| Breaking Changes | `breaking: true`일 때만 존재, Before / After / Migration 필수 |
| Changes | 항목당 하나의 순 차이, 최종 상태 기술 |
| Scope | 영어만 사용, `` - `<path>` — TAG1, TAG2 `` 형식, 번역 없음 |

### 마스터 인덱스 항목

```markdown
- [v1.3.0](./v1.3.0.md) — 2026-04-25 — 1 feat, 1 fix
```

버전 증가 관련 태그만 `breaking → feat → fix → update → security → refactor → perf → add → remove` 순으로 집계하며 BREAKING은 `⚠️ N breaking`으로 표시합니다.

### 중단 조건

| 사례 | 결과 |
|------|------|
| `git config user.name` / `user.email` 누락 | Step 0에서 중단, 파일 미작성 |
| `--branch` 대상 또는 미지정 시 원격 `main` / `master`가 원격에 없음 | Step 1에서 중단 |
| git 원격 없이 `--branch` 지정 | Step 1에서 중단 |
| BREAKING에 마이그레이션 내용 누락 | 중단 후 입력 요청 |
| 태그 이후 커밋 없음 또는 순 차이가 비어 있음 | 생성 건너뜀 |

***

©️ 2026 [Pardn Chiu (邱敬幃)](https://www.linkedin.com/in/pardnchiu)
