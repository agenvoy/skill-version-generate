# 步驟 1：版本偵測

取得最新語義化標籤，並組出 GitHub compare link 前綴。

**前置條件：** 有 `origin` remote 時，必須先確認遠端比較分支的標籤狀態，才能繼續後續步驟——避免 local tag 落後或漂移於 feature branch 上，導致版本升級基準錯誤。

**比較分支：** 使用者以 `--branch <name>` 指定時用 `origin/<name>`；未指定時依序取遠端 `main`、`master`。指定的分支或預設的 `main`／`master` 在遠端不存在即中止，不回退到本地 tag。

```bash
BASE_BRANCH="$BRANCH_ARG"

# --force 覆蓋遠端已移動的 tag（避免 "would clobber existing tag" 讓本地殘留舊值）
git fetch --tags --force --quiet 2>/dev/null

if git remote get-url origin >/dev/null 2>&1; then
    if [ -z "$BASE_BRANCH" ]; then
        for candidate in main master; do
            if git ls-remote --exit-code --heads origin "$candidate" >/dev/null 2>&1; then
                BASE_BRANCH="$candidate"
                break
            fi
        done
    fi

    if [ -z "$BASE_BRANCH" ] || ! git fetch --quiet origin "$BASE_BRANCH" 2>/dev/null; then
        echo "ERROR: origin/${BASE_BRANCH:-main|master} not found; pass --branch <name>" >&2
        exit 1
    fi

    # 有 remote：LATEST_TAG 必須是 merged 進 origin/$BASE_BRANCH 的標籤，不採信 local-only 或 feature branch 上的標籤
    LATEST_TAG=$(git tag -l 'v[0-9]*.[0-9]*.[0-9]*' --sort=-v:refname --merged "origin/$BASE_BRANCH" | head -1)
else
    if [ -n "$BASE_BRANCH" ]; then
        echo "ERROR: --branch requires an origin remote" >&2
        exit 1
    fi

    # 無 remote（純本地 repo）：回退為 local tag
    LATEST_TAG=$(git tag -l 'v[0-9]*.[0-9]*.[0-9]*' --sort=-v:refname | head -1)
fi

if [ -z "$LATEST_TAG" ]; then
    LATEST_TAG="v0.0.0"
fi

# 將 SSH / HTTPS git URL 正規化為 https://github.com/{owner}/{repo}
REMOTE_URL=$(git config --get remote.origin.url \
    | sed -E 's#(git@github\.com:|https://github\.com/)([^/]+/[^/]+)(\.git)?$#https://github.com/\2#')
```

## 輸出變數

| 變數 | 說明 |
|---|---|
| `BRANCH_ARG` | 輸入：`--branch` 的值；未指定為空 |
| `BASE_BRANCH` | 比較分支名（指定值，或遠端 `main`／`master`）；無 remote 時為空 |
| `LATEST_TAG` | 最新 `vX.Y.Z` 標籤（有 remote 時限定 merged 進 `origin/$BASE_BRANCH`）；無標籤則為 `v0.0.0` |
| `REMOTE_URL` | `https://github.com/{owner}/{repo}`；非 GitHub remote 時為原始 URL |
