# version-generate - 技術文件

最後更新：2026-12-07

> 返回 [README](./README.zh.md)

## 前置需求

- 可載入 `SKILL.md` skill 並執行 shell 指令的 agent harness
- Git（使用 `git log` 的 `%(trailers)` 格式與 `git ls-remote --heads`）
- 目標專案必須是 Git 儲存庫
- `git config user.name` 與 `user.email` 必須已設定（缺失即中止）
- `gh` CLI（選用）：已登入時自動填入發版者 GitHub handle，未安裝或未登入則省略

## 安裝

`<skills-dir>` 為所用 harness 掃描的 skill 目錄。

### 從 GitHub 複製

```bash
git clone https://github.com/agenvoy/skill-version-generate.git \
    <skills-dir>/version-generate
```

### 確認安裝

```bash
ls <skills-dir>/version-generate/SKILL.md
ls <skills-dir>/version-generate/references/
```

兩個路徑都必須存在；`SKILL.md` 以相對連結引用 `references/` 下的分步規則。

## 設定

### 發版者身分

skill 只讀取 `git config`，沒有獨立設定檔。

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

### GitHub handle（選用）

```bash
gh auth login
```

登入後 frontmatter 會帶入 `released_by.github`；未登入時該行省略，不影響產出。

## 使用方式

### 基本用法

```bash
/version-generate
```

依序執行：

1. 驗證 `git config user.name`／`user.email`
2. 抓取遠端 tag，取已合併進比較分支的最新 `vX.Y.Z`：`<remote>/<--branch>`（remote 優先 `origin`，否則第一個 `git remote`），未指定時依序為遠端 `main`、`master`（無 remote 時用本地 tag，無 tag 時為 `v0.0.0`）
3. 以 `git diff $LATEST_TAG..HEAD` 淨差異決定條目，commit log 只提供 hash、作者與 PR
4. 分類標籤並計算新版號
5. 產出 `.doc/version-generate/<NEW_VERSION>.md`
6. 將新版本 prepend 至 `.doc/version-generate/CHANGELOG.md`

### 產出檔案範例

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

完整範本（含 `<details>` 中文翻譯區塊、Breaking Changes 與 footer）見 `references/04-output-template.md`。

### 指定比較分支

```bash
/version-generate --branch develop
```

以 `<remote>/develop` 上已合併的最新 tag 作為基準。該分支在遠端不存在，或沒有任何 remote 卻指定 `--branch` 時中止。

### Pre-release 撤回合併

上一個 tag 尚未公開、區間內又有 BREAKING 時，可指定版號並宣告撤回：

```bash
/version-generate v0.12.1 keep minor, i will remove v0.12.0 tag
```

base tag 退回被撤回版本的前一版、`breaking: false`、首段加入 supersede note，並刪除被撤回版本的 `.md` 與索引條目。完成後自行執行：

```bash
git tag -d v0.12.0
git push --delete origin v0.12.0
```

上一個 tag 已公開被引用時不適用，仍升 MAJOR 並寫 Migration。

### 既有產物自我修復

每次執行寫入前，先讀本 skill 根目錄的 `CHANGELOG.md`，把「破壞性變更」逐項比對目標專案既有的 `.doc/version-generate/vA.B.C.md` 與主索引，命中就直接改成最新規範，並在回應中列出命中項與改動。落後多版的專案一次就能補齊，例如：

- 移除舊版 `### Version Mapping (SemVer)` 表格
- 把 `.doc/vA.B.C.md` 或根目錄的版本檔搬進 `.doc/version-generate/`

## 設定參考

### 參數

| 參數 | 格式 | 預設 | 說明 |
|------|------|------|------|
| `--branch` | `--branch <name>` 或 `--branch=<name>` | 遠端 `main`，不存在則 `master` | 以該分支上已合併的最新 `vX.Y.Z` 作為比較基準 |

### 標籤與升版

| 標籤 | 範圍 | 版本影響 |
|------|------|----------|
| `BREAKING` | 破壞性變更 | MAJOR（+1.0.0） |
| `FEAT` | 新功能 | MINOR（+0.1.0） |
| `FIX` / `UPDATE` / `ADD` / `REMOVE` / `REFACTOR` / `PERF` / `SECURITY` | 修正與調整 | PATCH（+0.0.1） |
| `STYLE` / `DOC` / `TEST` / `CHORE` | 非功能變更 | 不升版（`type: none`，不更新索引） |

無既有 tag 時新版號固定為 `v0.1.0`。

### Conventional Commits 映射

| Conventional | 內部標籤 |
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
| `revert` | 被還原對象也在區間內 → 兩者皆不列；還原已發布功能 → REMOVE |
| 任一 type + `!` | 追加 BREAKING（須通過淨差異驗證） |

subject 不符 Conventional 格式時，直接依淨 diff 內容歸類。

### 淨差異處理

| 區間內發生 | 處理 |
|------------|------|
| 新增檔案後又刪除 | 不列（連 REMOVE 都不列） |
| 改動後又改回 | 不列 |
| 同主題跨多個 commit | 合併為 1 條，`[hash]` 逗號分隔列出全部 |
| feat 後被 fix 修正 | 只列 FEAT，描述修正後形態 |
| BREAKING 後被還原 | 不列，不要求 Migration |
| 淨 diff 全為空 | 輸出「無淨變更」並跳過生成 |

### Frontmatter 欄位

| 欄位 | 來源 | 必要 |
|------|------|------|
| `version` | 新版號 | 是 |
| `previous` | 基準 tag | 是 |
| `date` | 今日日期（`YYYY-MM-DD`） | 是 |
| `type` | `major` / `minor` / `patch` / `none` | 是 |
| `breaking` | `true` / `false` | 是 |
| `released_by.name` / `.email` | `git config` | 是 |
| `released_by.github` | `gh api user` | 缺失則省略 |
| `contributors` | 區間去重作者（含被抵銷的 commit） | 是 |
| `co_authors` | `Co-authored-by` trailer 去重 | 空則省略 |
| `compare` | `<remote>/compare/<previous>...<version>` | 非 GitHub remote 則省略 |

### 條目格式

| 情境 | 範例 |
|------|------|
| 完整 | `Add OAuth2 login flow (#142, @alice) [a3f9c2d]` |
| 無 PR | `Add OAuth2 login flow (@alice) [a3f9c2d]` |
| 最小 | `Add OAuth2 login flow [a3f9c2d]` |
| 多 commit 合併 | `Add OAuth2 login flow (#142, @alice) [a3f9c2d, b8e4d1f]` |

主句超過約 25 個英文字，或串起三個以上事實時，改成「短主句 + 4 空白縮排子項」，一個子項一個事實。`(#PR, @author) [hash]` 只放在主句，翻譯維持相同結構，索引統計只數主句。

```markdown
- Add manual human verification to `fetch_page` (@pardnchiu) [5e34c416, dd72e5d1]
    - Ask the user whether to verify manually when a headed fetch hits a challenge
    - Open a browser window and wait up to 5 minutes
```

### 區段規則

| 區段 | 規則 |
|------|------|
| Summary | 1–3 句、英文 ≤ 80 words、中文 ≤ 120 漢字、具體名稱 ≤ 2 個，只寫版本主軸 |
| Breaking Changes | 僅 `breaking: true` 時出現，必須含 Before／After／Migration |
| Changes | 每條目一項淨差異，描述最終狀態 |
| Scope | 一律英文，格式 `` - `<path>` — TAG1, TAG2 ``，不附翻譯 |

### 主索引條目

```markdown
- [v1.3.0](./v1.3.0.md) — 2026-04-25 — 1 feat, 1 fix
```

只統計升版相關標籤，順序 `breaking → feat → fix → update → security → refactor → perf → add → remove`，BREAKING 顯示為 `⚠️ N breaking`。

### 中止條件

| 情境 | 結果 |
|------|------|
| `git config user.name`／`user.email` 缺失 | 步驟 0 中止，不產出任何檔案 |
| `--branch` 指定的分支（未指定時為 `main`／`master`）在 remote 不存在 | 步驟 1 中止 |
| 沒有任何 remote 卻指定 `--branch` | 步驟 1 中止 |
| BREAKING 缺少 Migration 內容 | 中止並要求補充 |
| 自 tag 後無提交或淨 diff 為空 | 跳過生成 |

***

©️ 2026 [Pardn Chiu (邱敬幃)](https://www.linkedin.com/in/pardnchiu)
