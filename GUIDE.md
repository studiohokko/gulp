# GULP 使い方ガイド

**案件に着手しているとき**に読むファイル。スニペット・CF7・ACF・AI の使い方など。

案件が始まったとき（テンプレコピー・Local 設定・`_variables.scss` 初期化）は **[案件開始フロー.md](案件開始フロー.md)** を参照。本番公開・移行時は **[公開・移行フロー.md](公開・移行フロー.md)** を参照。

## 目次

- [このフォルダは何？](#このフォルダは何)
- [フォルダマップ](#フォルダマップ)
- [`dev_liquid` / `dev_clamp` / `dev` の違い](#dev_liquid--dev_clamp--dev-の違い)
- [日常の作業](#日常の作業)
- [Cursor スニペット](#cursor-スニペット)
  - [汎用 HTML](#汎用-html)
  - [SCSS 汎用](#scss-汎用)
  - [Contact Form 7 — タグ単体](#contact-form-7--タグ単体)
  - [Contact Form 7 — 行・ブロック](#contact-form-7--行ブロック)
  - [Contact Form 7 — SCSS](#contact-form-7--scssscssjson)
  - [Contact Form 7 — JS](#contact-form-7--js)
  - [CF7 の作り方（スニペット）](#cf7-の作り方スニペット)
  - [ACF](#acfhtmljson)
- [AI の使い方](#ai-の使い方)
- [Playwright MCP（WordPress 管理画面）](#playwright-mcpwordpress-管理画面)
- [Figma MCP + Playwright MCP](#figma-mcp--playwright-mcp)
- [画像の alt 属性（AI）](#画像の-alt-属性ai)
- [SCSS の空セレクタ（AI）](#scss-の空セレクタai)
- [`.cursor/rules/` の中身](#cursorrules-の中身)
- [クイックリファレンス](#クイックリファレンス)

> 目次のリンクは GitHub 準拠のアンカーで作成。Cursor 内プレビューでジャンプしない場合は見出しを直接検索してください。

---

## このフォルダは何？

**`~/Desktop/GULP/` = コピー元の「型置き場」**

日常のコーディングは **案件フォルダ（テーマ or LP プロジェクト）** で行い、GULP 本体は新規案件開始時にコピーするだけです。

```
GULP（金庫）  →  コピー  →  案件フォルダ（作業机）
                              + Cursor スニペット（ショートカット）
```

---

## フォルダマップ

| パス | 何？ | いつ触る？ |
|---|---|---|
| **`dev_liquid/`** | リキッドレイアウト用 Gulp 環境 | 新規案件開始時にコピー（基本） |
| **`dev_clamp/`** | rem + clamp 用 Gulp 環境 | 固定は `rm()`、可変は `clamp(48, 64, sp)` |
| **`dev/`** | px 固定レイアウト用 Gulp 環境 | リキッドも clamp も使わない案件 |
| **`wordpress初期設定/`** | WP テーマ用 PHP 雛形（`404.php` / `_p-404.scss` 同梱） | WP 案件開始時 |
| **`.cursor/rules/`** | AI 用コーディング規約 | Cursor で GULP / テーマを開いたとき |
| **`prompts/`** | Figma / Playwright / alt 属性 / コードレビュー / 空セレクタ 等の AI 依頼テンプレート | WP 管理画面・Figma 連携・alt・レビュー・空セレクタを AI に任せるとき |
| **`案件開始フロー.md`** | 案件開始時の手順 | 新規案件のセットアップ |
| **`公開・移行フロー.md`** | 本番公開・移行時の手順 | AIOM エクスポート前 |
| **`GUIDE.md`** | このファイル | 着手後のコーディング |

---

## `dev_liquid` / `dev_clamp` / `dev` の違い

| | **`dev_liquid/`** | **`dev_clamp/`** | **`dev/`** |
|---|---|---|---|
| レイアウト | **リキッド**（`html` font-size を vw → `rm()` が伸縮） | **rem + clamp**（固定は `rm(24)`、可変は `clamp(48, 64, sp)`） | **px 固定** |
| いつ使う | **基本**（WP も LP も） | 文字サイズ変更・拡大を rem に乗せたい案件 | デザインが px 固定指定 |
| WP | ○ | ○ | △（非推奨） |
| LP / 静的 | ○ | ○ | ○ |

### clamp の書き方（`dev_clamp`）

`html` に vw の font-size は書かない。

```scss
padding-block: rm(24);          // 固定
padding-block: clamp(48, 64, sp); // $sp-camp → SPインナー
font-size: clamp(32, 44, pc);     // 768 → PCインナー
```

第3引数は `sp` / `pc` が基本。`md`（550→768）、`tb`（768→1024）、`lg`（PCインナー幅 1300→PCカンプ）も指定できる。スニペットは **`c`**。

名前は `mq` と同じだが、幅は別。`mq(pc)` は 768px 以上でスタイルを当てる。`clamp(..., pc)` は 768px で最小、PCインナー（中身 1200 + 左右余白で 1300）で最大になり、そこで止まる。`mq(tb)` が 1023 までなのは「1024px 未満」の書き方のためで、`clamp` の終点は 1024。`@include mq(pc)` の中に書いても、第3引数は自動では変わらない。

### BrowserSync の切替（`dev_liquid` 共通）

`.env` の `BS_PROXY` で動作が変わります。

| `BS_PROXY` | 用途 |
|---|---|
| `http://example.local/` 等 | WordPress（Local をプロキシ） |
| **空** | LP / 静的 HTML（`public/` を直接配信） |

### リキッドの font-size ゾーン（`dev_liquid` / `_base.scss` 【4】）

| 幅 | 状態 |
|---|---|
| 〜549px | SP リキッド |
| 550〜767px | 549px 時点の文字サイズで頭打ち |
| 768〜1299px | PC リキッド（`$pc-inner-sum` 基準） |
| 1300px〜 | 16px 固定 |

詳細・パターン切替・`mq(lg)` / `mq-sp-fixed` の使い方 → **`.cursor/rules/coding-guide.mdc`**

---

## 日常の作業

| やること | どこで |
|---|---|
| PHP / SCSS コーディング | **案件フォルダ** |
| スニペット入力 | Cursor（`cf7-text`, `section`, `mq` 等） |
| CF7 フォーム HTML | 一時 `.html` でスニペット展開 → CF7 管理画面へコピー |
| ACF / JS | 基本は手書き。わからない部分だけ AI に依頼 |
| コーディング規約 | `.cursor/rules/coding-guide.mdc`（AI 向け） |

### 余白・英字（忘れやすい規約）

正本は **`.cursor/rules/coding-guide.mdc`**。要点だけ。

| ルール | 書き方 |
|---|---|
| 要素同士の間隔 | `margin-block-start` / `padding-block-start`（**`*-end` は使わない**） |
| セクション・カードの内余白 | `padding` / `padding-block` でまとめて取ってよい |
| 見た目が大文字の英字 | HTML は小文字（`thanks`）、CSS で `text-transform: uppercase` |
| 移動・拡大・回転 | `translate` / `scale` / `rotate`（`transform:` にはまとめない） |

コードレビュー（「レビューして」）でも、`*-end` での余白と大文字の直書きを見る。

---

## Cursor スニペット

場所: `~/Library/Application Support/Cursor/User/snippets/`

- **`html.json`** → メイン（`.html` / `.php` 両方で使用。`scope: html,php` 設定済み）
- **`scss.json`** → `.scss` で効く
- **`javascript.json`** → `.js` で効く
- **`markdown.json`** → `.md` で効く（`wp-playwright` / `figma-text` / `figma-page` / `figma-playwright`）
- **`php.json`** → 未使用（`html.json` に統一）

### 汎用 HTML

| prefix | 内容 |
|---|---|
| `section` / `section-h` | セクション骨組み |
| `img-php` / `picture-php` | 画像（WP） |
| `img-html` / `picture_html` | 画像（静的） |
| `header_base` | ヘッダー雛形（静的 HTML） |
| `header-base-php` | ヘッダー + ドロワー（WP パス付き） |
| `drawer` | ドロワー（js_drawer） |
| `accordion` | アコーディオン |
| `tab-change` | タブ切替 |
| `br-sp` / `br-pc` | 改行 |
| `a_target` / `target` | 外部リンク |

### SCSS 汎用

| prefix | 内容 |
|---|---|
| `mq` | `@include mq(pc)` ブロック |
| `c` | `clamp(最小, 最大, sp/pc/md/tb/lg)` |
| `cmt` / `cmtmin` / `cmtsmall` | コメント |
| `hover` | any-hover セット |
| `maiauto`, `main`, `pain` 等 | 論理プロパティ |

### Contact Form 7 — タグ単体

`*` 付き = 必須デフォルト。任意にしたいときは `*` を削除。

| prefix | 内容 |
|---|---|
| `cf7-tag-text` | text* |
| `cf7-tag-email` | email* |
| `cf7-tag-tel` | tel* |
| `cf7-tag-textarea` | textarea*（placeholder 本文形式） |
| `cf7-tag-select` | select* |
| `cf7-tag-radio` | radio* |
| `cf7-tag-checkbox` | checkbox* |
| `cf7-tag-file` | file*（必須） |
| `cf7-tag-file-opt` | file（任意） |
| `cf7-tag-acceptance` | 同意チェック |
| `cf7-tag-submit` | 送信ボタン |

### Contact Form 7 — 行・ブロック

| prefix | 内容 |
|---|---|
| `cf7-table` | `<table class="p-form__table">` 開始 |
| `cf7-text` | 氏名 |
| `cf7-kana` | 氏名カタカナ |
| `cf7-tel` | 電話番号 |
| `cf7-email` | メール |
| `cf7-textarea` | お問合せ内容 |
| `cf7-file-block` | ファイル1件（任意） |
| `cf7-files` | ファイル行（block を複数入れる枠） |
| `cf7-radio` / `cf7-checkbox` | ラジオ / チェックボックス行 |
| `cf7-privacy-text` | プライバシー説明文 |
| `cf7-privacy-check` | acceptance チェック版 |
| `cf7-submit` | 送信ボタン |
| `cf7-autop` | functions.php — 自動 p タグ無効 |
| `cf7-shortcode` / `cf7-page` | PHP ショートコード出力 |

### Contact Form 7 — SCSS（`scss.json`）

| prefix | 内容 |
|---|---|
| `cf7-p-form` | table / privacy / button 本体 |
| `cf7-p-form-full` | ホバー・フォーカス追加分 |
| `cf7-p-form-item` / `cf7-p-form-head` | 行・ラベル |
| `cf7-c-form-text` / `cf7-c-form-textarea` | input / textarea |
| `cf7-c-form-select` / `cf7-c-form-privacy` | select / 同意 UI |
| `cf7-p-form-radios` / `cf7-p-form-checkboxes` | ラジオ / チェック |
| `cf7-c-form-file` | ファイル UI |
| `cf7-wpcf7` | CF7 エラー表示等 |

### Contact Form 7 — JS

| prefix | 内容 |
|---|---|
| `cf7-form-file-js` | `js_formFile()` ファイル UI |

### CF7 の作り方（スニペット）

1. 一時 `.html` ファイルを Cursor で開く
2. 以下の順でスニペット展開:

```
cf7-table
  cf7-text
  cf7-kana
  cf7-tel
  cf7-email
  （ファイル必要なら cf7-files + cf7-file-block × 枚数）
  cf7-textarea
（table 閉じ）
cf7-privacy-text
cf7-submit
```

3. CF7 管理画面のフォームタブへコピペ
4. SCSS は `cf7-p-form` 等を `project/_p-form.scss` 等に展開
5. ファイル添付あり → `cf7-form-file-js` + `main.js` で import

**プラグイン設定:** Contact Form 7 + reCAPTCHA 連携。`functions.php` に `cf7-autop`（`wordpress初期設定` 同梱済み）。

### ACF（`html.json`）

| prefix | 内容 |
|---|---|
| `acf-get` | テキスト + if 表示 |
| `acf-get-front` | フロントページ固定フィールド |
| `acf-get-option` | オプションページ |
| `acf-group` | グループ（配列アクセス） |
| `acf-repeater` | foreach 方式リピーター |
| `acf-have-rows` | have_rows 方式リピーター |
| `acf-image` / `acf-image-group` | 画像 |
| `acf-wysiwyg` / `acf-link` | WYSIWYG / リンク |

`.php` テンプレートを Cursor で開いて `acf-` と入力。

---

## AI の使い方

詳細: `.cursor/rules/ai-workflow.mdc`

| 自分で書く | AI に任せる |
|---|---|
| PHP / SCSS の HTML 構造 | ACF 読み込み PHP |
| クラス命名・レイアウト | JS（ドロワー、Swiper 等） |
| | 定型的 functions.php |
| | **WP 管理画面操作**（Playwright MCP・依頼時のみ） |
| | **画像の alt 入力**（パスから画像を見て書き込む・依頼時のみ） |
| | **コードレビュー**（「レビューして」・結果は `QUALITY_CHECK.md`） |
| | **SCSS の空セレクタ**（クラス名から Element / Modifier を抽出し、空ルールだけ追加） |

**依頼例:**
```
この HTML に ACF リピーター xxx を当てはめて PHP だけ。SCSS は触らない。
js_drawer の JS だけ作って。
alt入れて。front-page.php を対象に。
このフォルダ全体の alt をルールに従って入力して。
レビューして。
p-header の空セレクタを出して。
```

**避ける:** 「トップ全部作って」

---

## Playwright MCP（WordPress 管理画面）

Local の wp-admin（固定ページ + AIOSEO 等）を AI に操作させるとき → **`prompts/wp-admin-playwright.md`** を開き、`【】` を書き換えて Agent チャットにコピペ。

- 前提: Playwright MCP を Cursor に追加済み・Local 起動中
- ショートカット: `.md` 編集時にスニペット **`wp-playwright`**（`markdown.json`）でも同じ文面を展開できる

詳細・短縮版・向き不向きはテンプレートファイル内に記載。

---

## Figma MCP + Playwright MCP

Figma から文言・ページ名・スラッグを取得し、コード入力や固定ページ作成、Local 表示確認まで AI に任せるとき → **`prompts/figma-playwright.md`** を開き、`【】` を書き換えて Agent チャットにコピペ。

| やりたいこと | テンプレのセクション | スニペット |
|---|---|---|
| Figma 文言 → PHP/HTML | A | `figma-text` |
| Figma → 固定ページ作成 | B | `figma-page` |
| 文言入力 → 表示確認 | C | `figma-playwright` |

- 前提: Figma MCP 認証済み・Playwright MCP 追加済み・Local 起動中
- Figma URL は **`node-id` 付き**（フレーム選択 → Copy link）

詳細・短縮版・向き不向きはテンプレートファイル内に記載。

---

## コードレビュー（AI）

公開・納品前にコード上の実害を洗いたいとき → **`prompts/code-review.md`**。判定ルールの正本。

1. 案件のサイト（テーマ / LP）を開く
2. 「**レビューして**」と言う
3. 結果はワークスペース直下の **`QUALITY_CHECK.md`**
4. コードは直さない（指摘と直し方だけ書く）

---

## 画像の alt 属性（AI）

対象の HTML/PHP を指定して alt を入力させるとき → **`prompts/alt-attributes.md`**。判定ルールの正本。

1. 対象のファイルまたはフォルダを指定する（開いておいても可）
2. 「**alt入れて**」または「**このフォルダ全体の alt を入力して**」と言う
3. AI が `src` のパスから画像ファイルを見て、空の alt を書き込む
4. 迷ったもの・ACF 画像・ファイル未配置は最後にまとめて確認する

- 画像のアップロードは不要
- 装飾・前後重複は `alt=""`、テキスト画像は画像内の文字をそのまま
- ショートカット: `.md` 編集時にスニペット **`alt-prompt`**（`markdown.json`）

---

## SCSS の空セレクタ（AI）

クラス名から Element と Modifier を抜き、対応する `_クラス名.scss` に空のセレクタだけ足すとき → **`prompts/scss-selectors.md`**。ルールの正本。

1. 案件のサイト（テーマ / LP）を開く
2. クラス名を指定して「**p-header の空セレクタを出して**」と言う
3. 既存の `@use` と既存の CSS は残し、未記述のセレクタだけ追加する
4. 別 Block・ユーティリティ・JS 用クラスは入れない

---

## `.cursor/rules/` の中身

| ファイル | 用途 |
|---|---|
| `coding-guide.mdc` | FLOCSS/BEM、パス、WP 設定等の基本ルール（AI が常時参照） |
| `coding-patterns.mdc` | ドロワー/モーダル/アコーディオン/タブ/グリッド計算/WP初期設定詳細（該当する実装時のみ AI が自動参照） |
| `alt-attributes.mdc` | 画像 alt の自動入力（「alt入れて」のとき自動参照。正本は `prompts/alt-attributes.md`） |
| `ai-workflow.mdc` | 手書き優先・AI 依頼方針 |
| `code-review.mdc` | 「レビューして」のとき自動参照。正本は `prompts/code-review.md` |
| `scss-selectors.mdc` | クラス名から空セレクタを出すとき自動参照。正本は `prompts/scss-selectors.md` |

テーマフォルダだけ Cursor で開いている場合は、`.cursor/rules/` をテーマ側にコピーしてください。

---

## クイックリファレンス

```
案件開始            → 案件開始フロー.md
公開・移行          → 公開・移行フロー.md
リキッド（基本）     → dev_liquid/
clamp（rem）        → dev_clamp/
px 固定             → dev/
WP 案件             → dev_liquid または dev_clamp + wordpress初期設定 + BS_PROXY あり
LP / 静的           → dev_liquid / dev_clamp / dev + BS_PROXY 空
CF7                 → スニペット cf7-* → CF7 管理画面へコピー
ACF                 → スニペット acf-* または AI に PHP だけ依頼
WP 管理画面（AI）   → prompts/wp-admin-playwright.md
Figma + 表示確認   → prompts/figma-playwright.md
画像 alt（AI）      → prompts/alt-attributes.md
レビュー（AI）      → prompts/code-review.md
空セレクタ（AI）    → prompts/scss-selectors.md
着手後・忘れた      → この GUIDE.md
```
