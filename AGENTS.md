# Personal Site

bidri の個人サイト（Astro 静的サイト、パッケージマネージャーは `bun`、GitHub Pages で `bidri.dev` に配信）。

## Dependency Management

- **固定バージョンのみ** — `^` / `~` 禁止。
- **公開から 7 日以上経過したバージョンのみ採用**（セキュリティ更新を除く）。
- **GitHub Actions (`uses:`)**: タグ参照のまま `.github/workflows/actions.lock` で commit 固定。追加・変更時は `gh actions-lock` を実行して同じ PR でコミットする（手編集禁止）。
- **更新は Renovate (`.github/renovate.json5`) に任せる** — 手でバージョンを上げない。Renovate PR で CI が落ちたら PR を閉じずにそのブランチで修正する。

## Skills

- **modern-web-guidance** — UI・CSS・アクセシビリティ・パフォーマンス実装時に使用する。