# soxx-app

只負責兩件事：

1. 定時跑 `.github/workflows/update.yml`，到私有 repo 取資料、算完、**加密**。
2. 把加密後的結果發布到 GitHub Pages。

這個 repo 裡**沒有**任何策略邏輯、沒有原始資料、沒有未加密的結果。
`data.enc` 是 AES-256-GCM 密文，沒有密碼解不開。
