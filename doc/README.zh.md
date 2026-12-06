最後更新：2026-12-07

> [!NOTE]
> 此 README 由 [SKILL](https://github.com/agenvoy/skill-readme-generate) 生成。<br>
> 此 skill 的實作內容全由 agent 生成，開發者僅針對 input / output 進行調整。

***

<p align="center">
<strong>STRUCTURED CHANGELOGS WITH SEMVER AUTOMATION AND TRACEABILITY!</strong>
</p>

<p align="center">
<a href="../LICENSE"><img src="https://img.shields.io/github/license/agenvoy/skill-version-generate?include_prereleases&style=for-the-badge" alt="License"></a>
</p>

<p align="center">
<a href="../README.md">English</a> · <strong>繁體中文</strong> · <a href="./README.ja.md">日本語</a> · <a href="./README.ko.md">한국어</a>
</p>

***

> Agent Skill changelog 與 release note 產生器，具備淨差異條目、版本號自動升級與可追溯發版資訊

## 目錄

- [功能特點](#功能特點)
- [架構](#架構)
- [授權](#授權)
- [Author](#author)

## 功能特點

> `/version-generate` · [完整文件](./doc.zh.md)

- **淨差異即條目** — 條目只來自遠端分支（`--branch` 指定，預設 main／master）最新 tag 到 HEAD 的淨 diff，不採信本地 tag，區間內新增又刪除、改出去又改回的變更一律不列。
- **SemVer 自動升版** — 依 BREAKING > FEAT > PATCH 決定新版號，無 tag 時從 `v0.1.0` 起算。
- **Breaking 雙重把關** — BREAKING 必須在淨 diff 中仍不相容才成立，成立後缺少 Migration 指引即中止不產出。
- **可追溯發版資訊** — frontmatter 記錄發版者、貢獻者、co-author 與 compare 連結，每條目附 PR、作者與全部貢獻 commit hash。
- **Pre-release 撤回合併** — 撤回尚未公開的上一版時，把內部重塑的 BREAKING 併入同 minor 發布，不產生不存在過的大版本階躍。

## 架構

> [完整架構](./architecture.zh.md)

```mermaid
graph TB
    A[使用者呼叫 /version-generate] --> B[SKILL.md 核心契約]
    B --> C[references/ 分步規則]
    C --> D[git config / tag / diff / log]
    D --> E[.doc/version-generate/vX.Y.Z.md]
    D --> F[.doc/version-generate/CHANGELOG.md]
```

## 授權

本專案採用 [MIT LICENSE](../LICENSE)。

## Author

Just [open an issue](https://github.com/agenvoy/skill-version-generate/issues/new) to share an idea.

<a href="https://github.com/agenvoy/skill-version-generate/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=agenvoy/skill-version-generate&cache_bust=2026-12-07" alt="skill-version-generate contributors" />
</a>

***

©️ 2026 [Pardn Chiu (邱敬幃)](https://www.linkedin.com/in/pardnchiu)
