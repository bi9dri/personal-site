# Personal site

## 依存管理

- 依存バージョンは固定のみ（`^` / `~` 禁止）。公開から 7 日以上経過したバージョンのみ採用する（セキュリティ更新を除く）。
- 依存更新は Renovate（`.github/renovate.json5`）に任せ、手動でバージョンを上げない。Renovate PR で CI が落ちたら PR を閉じずにそのブランチで修正する。
- GitHub Actions の `uses:` はタグ参照のままにし、追加・変更時は `gh actions-lock` を実行して `.github/workflows/actions.lock` を同じ PR でコミットする（手編集禁止）。