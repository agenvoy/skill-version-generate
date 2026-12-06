# version-generate - Documentation

Last updated: 2026-12-07

> Back to [README](../README.md)

## Prerequisites

- An agent harness that loads `SKILL.md` skills and can run shell commands
- Git (uses the `git log` `%(trailers)` format and `git ls-remote --heads`)
- The target project must be a Git repository
- `git config user.name` and `user.email` must be set (generation aborts otherwise)
- `gh` CLI (optional): fills in the releaser's GitHub handle when authenticated; omitted otherwise

## Installation

`<skills-dir>` is the skill directory your harness scans.

### Clone from GitHub

```bash
git clone https://github.com/agenvoy/skill-version-generate.git \
    <skills-dir>/version-generate
```

### Verify Installation

```bash
ls <skills-dir>/version-generate/SKILL.md
ls <skills-dir>/version-generate/references/
```

Both paths must exist; `SKILL.md` links to the step rules under `references/` by relative path.

## Configuration

### Releaser Identity

The skill reads only from `git config`; there is no separate config file.

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

### GitHub Handle (Optional)

```bash
gh auth login
```

Once authenticated, the frontmatter includes `released_by.github`; otherwise that line is omitted and output is unaffected.

## Usage

### Basic

```bash
/version-generate
```

Runs in order:

1. Validate `git config user.name` / `user.email`
2. Fetch remote tags and take the latest `vX.Y.Z` merged into the comparison branch: `<remote>/<--branch>` (remote is `origin`, else the first `git remote`), or the remote `main`, then `master` (local tags when there is no remote, `v0.0.0` when there are none)
3. Decide entries from the net `git diff $LATEST_TAG..HEAD`, using the commit log only for hashes, authors, and PRs
4. Classify tags and compute the next version
5. Write `.doc/version-generate/<NEW_VERSION>.md`
6. Prepend the new version to `.doc/version-generate/CHANGELOG.md`

### Example Output File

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

The full template, including the `<details>` translation blocks, Breaking Changes, and footer, lives in `references/04-output-template.md`.

### Compare Against Another Branch

```bash
/version-generate --branch develop
```

Uses the latest tag merged into `<remote>/develop` as the base. Generation aborts when the branch is missing on the remote, or when `--branch` is given without any git remote.

### Pre-Release Supersede

When the previous tag is unpublished and the range contains a BREAKING change, name the version and declare the withdrawal:

```bash
/version-generate v0.12.1 keep minor, i will remove v0.12.0 tag
```

The base tag falls back to the release before the withdrawn one, `breaking` becomes `false`, a supersede note opens the file, and the withdrawn version's `.md` and index entry are removed. Afterwards, run:

```bash
git tag -d v0.12.0
git push --delete origin v0.12.0
```

This does not apply when the previous tag is already public and referenced; the release still bumps MAJOR with migration guidance.

### Self-Repair of Existing Docs

Before writing, every run reads the skill's own root `CHANGELOG.md` and checks each "Breaking changes" item against the target project's existing `.doc/version-generate/vA.B.C.md` files and index, fixes every hit in place to match the current spec, and lists the hits and edits in its response. A project several releases behind catches up in one run, for example:

- Removing the legacy `### Version Mapping (SemVer)` table
- Moving `.doc/vA.B.C.md` or root-level version files into `.doc/version-generate/`

## Configuration Reference

### Arguments

| Argument | Format | Default | Description |
|----------|--------|---------|-------------|
| `--branch` | `--branch <name>` or `--branch=<name>` | Remote `main`, else `master` | Branch whose latest merged `vX.Y.Z` becomes the comparison base |

### Tags and Version Bumps

| Tag | Scope | Version Impact |
|-----|-------|----------------|
| `BREAKING` | Breaking change | MAJOR (+1.0.0) |
| `FEAT` | New feature | MINOR (+0.1.0) |
| `FIX` / `UPDATE` / `ADD` / `REMOVE` / `REFACTOR` / `PERF` / `SECURITY` | Fixes and adjustments | PATCH (+0.0.1) |
| `STYLE` / `DOC` / `TEST` / `CHORE` | Non-functional changes | No bump (`type: none`, index untouched) |

With no existing tag, the next version is always `v0.1.0`.

### Conventional Commits Mapping

| Conventional | Internal Tag |
|--------------|--------------|
| `feat` | FEAT |
| `fix` | FIX |
| `perf` | PERF |
| `refactor` | REFACTOR |
| `docs` | DOC |
| `test` | TEST |
| `style` | STYLE |
| `chore` / `build` / `ci` | CHORE |
| `security` | SECURITY |
| `revert` | Target also in range → drop both; reverts a released feature → REMOVE |
| Any type + `!` | Adds BREAKING (must pass the net-diff check) |

Subjects that do not match the Conventional format are classified directly from the net diff.

### Net-Diff Handling

| In the Range | Handling |
|--------------|----------|
| File added then deleted | Not listed (not even as REMOVE) |
| Changed then reverted | Not listed |
| One topic across several commits | Merged into one entry, all hashes comma-separated |
| feat later fixed | Listed only as FEAT, describing the fixed form |
| BREAKING later reverted | Not listed, no migration required |
| Empty net diff | Prints "no net changes" and skips generation |

### Frontmatter Fields

| Field | Source | Required |
|-------|--------|----------|
| `version` | Next version | Yes |
| `previous` | Base tag | Yes |
| `date` | Today (`YYYY-MM-DD`) | Yes |
| `type` | `major` / `minor` / `patch` / `none` | Yes |
| `breaking` | `true` / `false` | Yes |
| `released_by.name` / `.email` | `git config` | Yes |
| `released_by.github` | `gh api user` | Omitted when unavailable |
| `contributors` | Deduplicated authors in range (including cancelled commits) | Yes |
| `co_authors` | Deduplicated `Co-authored-by` trailers | Omitted when empty |
| `compare` | `<remote>/compare/<previous>...<version>` | Omitted for non-GitHub remotes |

### Entry Format

| Case | Example |
|------|---------|
| Full | `Add OAuth2 login flow (#142, @alice) [a3f9c2d]` |
| No PR | `Add OAuth2 login flow (@alice) [a3f9c2d]` |
| Minimal | `Add OAuth2 login flow [a3f9c2d]` |
| Merged commits | `Add OAuth2 login flow (#142, @alice) [a3f9c2d, b8e4d1f]` |

When a main sentence exceeds about 25 words or chains three or more facts, split it into a short main sentence plus 4-space indented sub-items, one fact each. The `(#PR, @author) [hash]` suffix stays on the main sentence, the translation keeps the same structure, and index counts include main sentences only.

```markdown
- Add manual human verification to `fetch_page` (@pardnchiu) [5e34c416, dd72e5d1]
    - Ask the user whether to verify manually when a headed fetch hits a challenge
    - Open a browser window and wait up to 5 minutes
```

### Section Rules

| Section | Rule |
|---------|------|
| Summary | 1–3 sentences, ≤ 80 English words, ≤ 120 Chinese characters, ≤ 2 concrete names, theme only |
| Breaking Changes | Present only when `breaking: true`; must include Before / After / Migration |
| Changes | One net difference per entry, describing the final state |
| Scope | English only, formatted as `` - `<path>` — TAG1, TAG2 ``, no translation |

### Master Index Entry

```markdown
- [v1.3.0](./v1.3.0.md) — 2026-04-25 — 1 feat, 1 fix
```

Counts only bump-relevant tags, ordered `breaking → feat → fix → update → security → refactor → perf → add → remove`, with BREAKING shown as `⚠️ N breaking`.

### Abort Conditions

| Case | Result |
|------|--------|
| `git config user.name` / `user.email` missing | Step 0 aborts; no files written |
| `--branch` target, or remote `main` / `master` when unspecified, missing on the remote | Step 1 aborts |
| `--branch` given without any git remote | Step 1 aborts |
| BREAKING without migration content | Aborts and asks for it |
| No commits or empty net diff since the tag | Generation skipped |

***

©️ 2026 [Pardn Chiu (邱敬幃)](https://www.linkedin.com/in/pardnchiu)
