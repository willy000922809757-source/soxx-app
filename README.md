# soxx-app

只負責兩件事：

1. 定時跑 `.github/workflows/update.yml`，到私有 repo 取資料、算完、**加密**。
2. 把加密後的結果發布到 GitHub Pages。

這個 repo 裡**沒有**任何策略邏輯、沒有原始資料、沒有未加密的結果。
`data.enc` 是 AES-256-GCM 密文，沒有密碼解不開。

## 需要的設定

| 類型 | 名稱 | 用途 |
|---|---|---|
| Secret | `SRC_TOKEN` | 讀私有 repo 的 fine-grained PAT（Contents: Read-only）|
| Secret | `DATA_PASSWORD` | 解開網頁資料的密碼 |
| Secret | `DISPATCH_TOKEN` | 讓網頁自己叫重算的 PAT（Actions: Read and write，僅本 repo）|
| Variable | `SRC_REPO` | 私有 repo 名稱 |
| Pages | — | Settings → Pages → Source 設成 **GitHub Actions** |

`DISPATCH_TOKEN` 會被注入到**加密後**的 `data.enc` 裡，所以只有知道
`DATA_PASSWORD` 的人拿得到；它的權限只有「觸發重算」，讀不到也改不了任何東西。
沒設這個 secret 的話網頁自動重算會停用，其餘功能照常。

> GitHub 的 cron 是「盡力而為」，實測一天只觸發一次還延遲三小時，
> 所以真正讓資料保持最新的是「網頁自己觸發」那條路，排程只是備援。
