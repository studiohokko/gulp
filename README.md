# GULP テンプレート

フロントエンド開発用の Gulp + Webpack コピー元。

| タイミング | 読むファイル |
|---|---|
| **案件が始まったとき** | [`案件開始フロー.md`](案件開始フロー.md) |
| **着手後のコーディング** | [`GUIDE.md`](GUIDE.md) |
| **公開・本番移行** | [`公開・移行フロー.md`](公開・移行フロー.md) |

| フォルダ | 用途 |
|---|---|
| `dev_liquid/` | リキッドレイアウト（基本。`html` を vw） |
| `dev_clamp/` | rem + clamp（固定は `rm()`、可変は `clamp(48, 64, sp)`） |
| `dev/` | px 固定レイアウト |
| `wordpress初期設定/` | WP テーマ PHP 雛形 |
| `prompts/` | Figma / Playwright / alt 属性 / 空セレクタ 等の AI 依頼テンプレート |
| `.cursor/rules/` | AI 用コーディング規約 |
