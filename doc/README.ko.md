최종 업데이트: 2026-12-07

> [!NOTE]
> 이 README는 [SKILL](https://github.com/agenvoy/skill-readme-generate)로 생성되었습니다.<br>
> 이 skill의 구현은 모두 agent가 생성했으며, 개발자는 입출력만 조정했습니다.

***

<p align="center">
<strong>STRUCTURED CHANGELOGS WITH SEMVER AUTOMATION AND TRACEABILITY!</strong>
</p>

<p align="center">
<a href="../LICENSE"><img src="https://img.shields.io/github/license/agenvoy/skill-version-generate?include_prereleases&style=for-the-badge" alt="License"></a>
</p>

<p align="center">
<a href="../README.md">English</a> · <a href="./README.zh.md">繁體中文</a> · <a href="./README.ja.md">日本語</a> · <strong>한국어</strong>
</p>

***

> 순 차이 항목, 자동 SemVer 증가, 추적 가능한 릴리스 메타데이터를 지원하는 Agent Skill 변경 로그 및 릴리스 노트 생성기

## 목차

- [기능](#기능)
- [아키텍처](#아키텍처)
- [라이선스](#라이선스)
- [Author](#author)

## 기능

> `/version-generate` · [문서](./doc.ko.md)

- **순 차이 기반 항목** — 로컬 전용 태그가 아니라 원격 브랜치(`--branch`, 기본값 main / master)의 최신 태그와 HEAD 사이의 순 diff에서만 항목을 추출하므로 추가 후 삭제되거나 변경 후 되돌려진 변경 사항은 포함되지 않습니다.
- **자동 SemVer 버전 증가** — BREAKING > FEAT > PATCH 순으로 다음 버전을 결정하며 기존 태그가 없으면 `v0.1.0`부터 시작합니다.
- **이중 검증된 호환성 변경** — BREAKING 항목은 순 diff에서도 비호환성이 남아 있을 때만 인정되며 마이그레이션 안내가 없으면 생성을 중단합니다.
- **추적 가능한 릴리스 메타데이터** — Frontmatter에 배포자, 기여자, 공동 작성자, 비교 링크를 기록하고 각 항목에 PR, 작성자, 모든 관련 커밋 해시를 남깁니다.
- **프리릴리스 철회 통합** — 미공개 이전 태그를 철회할 때 내부 재편으로 인한 BREAKING을 동일 마이너 릴리스에 병합해 실제로 존재하지 않았던 메이저 점프를 방지합니다.

## 아키텍처

> [전체 아키텍처](./architecture.ko.md)

```mermaid
graph TB
    A[사용자가 /version-generate 실행] --> B[SKILL.md 계약]
    B --> C[references/ 단계 규칙]
    C --> D[git config / tag / diff / log]
    D --> E[.doc/version-generate/vX.Y.Z.md]
    D --> F[.doc/version-generate/CHANGELOG.md]
```

## 라이선스

이 프로젝트는 [MIT LICENSE](../LICENSE) 라이선스를 따릅니다.

## Author

Just [open an issue](https://github.com/agenvoy/skill-version-generate/issues/new) to share an idea.

<a href="https://github.com/agenvoy/skill-version-generate/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=agenvoy/skill-version-generate&cache_bust=2026-12-07" alt="skill-version-generate contributors" />
</a>

***

©️ 2026 [Pardn Chiu (邱敬幃)](https://www.linkedin.com/in/pardnchiu)
