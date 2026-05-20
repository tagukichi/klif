# プロジェクト規約

## プロジェクト概要
静的HTML/CSS/JSでサイトを実装し、後工程でWordPressのオリジナルテーマに変換する案件です。
**WordPress化を前提とした構造・命名にすること。** 後の移行コストを最小化することを最優先します。

## 技術スタック
- マークアップ: HTML5(セマンティックに記述)
- スタイリング: 素のCSS(プリプロセッサ不使用)
- JavaScript: jQuery(WordPress同梱のため互換性重視)+ 必要に応じてVanilla JS
- 画像: `<img>` タグ、必要に応じて `<picture>` で出し分け
- 最終形態: WordPressオリジナルテーマ(後工程で自作)

## サイトマップ

```
トップページ (/)
├ 最新情報 (/news/)
│   └ 詳細 (/news/single.html)
├ 事業内容 (/service/)
├ 会社情報 (/about/)
│   ├ ごあいさつ (/about/)
│   ├ 企業理念 (/about/philosophy.html)
│   ├ 会社概要 (/about/company.html)
│   ├ 沿革 (/about/history.html)
│   ├ アクセス (/about/access.html)
│   └ プライバシーポリシー (/about/privacy.html)
├ ブログ (/blog/)
│   └ 詳細 (/blog/single.html)
├ 店舗情報 (/shop/)
│   └ 詳細 (/shop/single.html)
├ お問合せ (/contact/)
├ 採用情報 (/recruit/)
└ サイトマップ (/sitemap/)
```

### WordPress化時の対応(参考)
- 最新情報 / ブログ / 店舗情報: カスタム投稿タイプ + Archive/Singleテンプレート
- 会社情報配下: 固定ページ
- 詳細ページ(single.html)は WP化時に `single-{post_type}.php` として変換

## ディレクトリ構成

```
/
├── index.html              # トップページ
├── about/                  # 会社情報
│   ├── index.html          # ごあいさつ
│   ├── philosophy.html     # 企業理念
│   ├── company.html        # 会社概要
│   ├── history.html        # 沿革
│   ├── access.html         # アクセス
│   └── privacy.html        # プライバシーポリシー
├── news/
│   ├── index.html          # 一覧(WP化時にArchive)
│   └── single.html         # 詳細(WP化時にSingle)
├── service/
│   └── index.html          # 事業内容
├── blog/
│   ├── index.html          # ブログ一覧(Archive)
│   └── single.html         # ブログ詳細(Single)
├── shop/
│   ├── index.html          # 店舗情報一覧(Archive)
│   └── single.html         # 店舗情報詳細(Single)
├── contact/
│   └── index.html          # お問合せ
├── recruit/
│   └── index.html          # 採用情報
├── sitemap/
│   └── index.html          # サイトマップ
├── assets/
│   ├── css/
│   │   ├── style.css       # メインCSS(全体を統合)
│   │   ├── foundation.css  # リセット + 変数 + ベース要素
│   │   ├── layout.css      # Header / Footer / Container 等のレイアウト
│   │   ├── component.css   # 再利用可能なコンポーネント(Button, Card等)
│   │   └── page/           # ページ固有CSS
│   │       ├── top.css
│   │       ├── about.css
│   │       └── ...
│   ├── js/
│   │   ├── main.js         # メインJS(jQuery使用)
│   │   └── lib/            # 外部ライブラリ
│   └── images/
│       ├── common/         # 全ページ共通画像(ロゴ、アイコン等)
│       └── [page-name]/    # ページ固有画像
└── CLAUDE.md
```

## レスポンシブ方針
- **ブレークポイント**:
  - SP: 〜750px
  - TAB: 751px〜1200px
  - PC: 1201px〜
- **TABはPCデザインを流用**(基本的にPCと同じ、必要に応じて微調整のみ)
- 同一HTML/CSSファイル内でメディアクエリで切り替え(PC版SP版を別ファイルにしない)
- **モバイルファースト**で記述: SPをベースに、`min-width: 751px` でPC/TAB対応

```css
/* 例 */
.c-header { /* SP styles */ }
@media (min-width: 751px) {
  .c-header { /* PC/TAB styles */ }
}
```

## CSS設計
**BEM記法 + FLOCSS風プレフィックス**で命名する。

### プレフィックス規則
| プレフィックス | 用途 | 例 |
|---|---|---|
| `l-` | Layout(ヘッダー、フッター、メインなど大枠) | `.l-header`, `.l-footer`, `.l-container` |
| `c-` | Component(再利用可能な小〜中規模UI) | `.c-button`, `.c-card`, `.c-form` |
| `p-` | Page(特定ページ固有のスタイル) | `.p-top__hero`, `.p-about__message` |
| `u-` | Utility(汎用クラス、最小限) | `.u-hidden`, `.u-text-center` |
| `js-` | JavaScript用フック(スタイル指定しない) | `.js-menu-toggle`, `.js-modal` |
| `is-` | 状態を表すクラス | `.is-active`, `.is-open` |

### BEM記法
- `.block__element--modifier` 形式
- 例: `.c-card`, `.c-card__title`, `.c-card__title--large`

### ルール
- ID指定でのスタイリングは避け、クラスで指定
- `!important` は原則禁止(やむを得ない場合のみコメント付きで使用)
- リセットCSSは **destyle.css** または **ress.css** 相当を `foundation.css` に組み込む
- セレクタの入れ子は浅く保つ(深くても2階層まで)

### クラス命名の例

```html
<header class="l-header">
  <div class="l-header__inner">
    <h1 class="l-header__logo">
      <a href="/" class="l-header__logo-link">
        <img src="/assets/images/common/logo.svg" alt="サイト名">
      </a>
    </h1>
    <nav class="l-header__nav">
      <ul class="l-header__nav-list">
        <li class="l-header__nav-item"><a href="/about/">会社情報</a></li>
      </ul>
    </nav>
    <button class="c-hamburger js-menu-toggle" aria-label="メニュー">
      <span class="c-hamburger__line"></span>
    </button>
  </div>
</header>
```

## JavaScript方針
- **jQuery使用**(WordPress標準同梱のため互換性重視)
- jQueryのバージョンは **jQuery 3.x系**(WordPress同梱と合わせる)
- 動的UI(ハンバーガーメニュー、スライダー、スムーススクロール、アコーディオン等)はjQueryで実装可
- グローバル汚染を避けるため、IIFEで囲む
- JS用のフックは `js-` プレフィックスを使用(スタイル指定はしない)

```javascript
// 例: main.js
(function ($) {
  'use strict';

  $(function () {
    // ハンバーガーメニュー
    $('.js-menu-toggle').on('click', function () {
      $(this).toggleClass('is-active');
      $('.js-menu').toggleClass('is-open');
    });

    // スムーススクロール
    $('a[href^="#"]').on('click', function (e) {
      // ...
    });
  });
})(jQuery);
```

## 画像の扱い
- 画像は `assets/images/` 配下に配置
- ファイル名はkebab-case(例: `hero-banner.jpg`)
- パスは**ルート相対パス**で記述(`/assets/images/...`)
  - WP化時に `<?php echo get_template_directory_uri(); ?>/assets/images/...` に一括置換しやすい形
- ロゴ等のアイコン類は可能ならSVG
- 必要に応じてPC/SPで画像を出し分け(`<picture>` 要素)

```html
<!-- 推奨 -->
<img src="/assets/images/common/logo.svg" alt="ロゴ">

<!-- PC/SP出し分け -->
<picture>
  <source media="(min-width: 751px)" srcset="/assets/images/top/hero-pc.jpg">
  <img src="/assets/images/top/hero-sp.jpg" alt="">
</picture>
```

## デザイントークン(Figma Variables連携)
Figma Variables を **CSSカスタムプロパティ** として `:root` に定義し、各CSSから参照する。
定義場所: `assets/css/foundation.css`

```css
:root {
  /* Colors */
  --color-primary: #xxxxxx;
  --color-secondary: #xxxxxx;
  --color-text: #xxxxxx;
  --color-text-light: #xxxxxx;
  --color-bg: #xxxxxx;
  --color-border: #xxxxxx;

  /* Typography */
  --font-family-base: "Noto Sans JP", sans-serif;
  --font-family-en: "Inter", sans-serif;
  --font-size-base: 16px;
  --line-height-base: 1.75;

  /* Spacing */
  --space-xs: 4px;
  --space-sm: 8px;
  --space-md: 16px;
  --space-lg: 32px;
  --space-xl: 64px;

  /* Layout */
  --container-max-width: 1200px;
  --header-height-pc: 80px;
  --header-height-sp: 60px;
}
```

**値はFigma側を正とする**。Figma Variablesに定義されている値をそのまま反映してください。

## WordPress化を見据えた注意事項
**この静的サイトは後工程でオリジナルテーマに変換するため、以下を遵守してください:**

### 1. 共通パーツの分離意識
- Header / Footer / HamburgerMenu / サイドバー(あれば)は HTML的に独立したブロックとして記述
- WP化時に `header.php`, `footer.php`, `sidebar.php` に切り出しやすい構造にする
- **全ページで完全に同一のHTML**で記述する(コピペで揃えること、ページごとに微妙に変えない)

### 2. ページ固有部分と共通部分を明確に
- 各ページの `<main>` 配下のみが固有部分
- それ以外(`<header>`, `<footer>`)は全ページ共通
- `<main>` の前後にコメントを入れる:

```html
<!-- /header -->
<main>
  <!-- ここからページ固有 -->
</main>
<!-- footer -->
```

### 3. 画像パスはルート相対パスで統一
- 必ず `/assets/images/...` の形式
- WP化時に `<?php echo get_template_directory_uri(); ?>/assets/images/...` に一括置換する

### 4. WordPressコアクラスとの衝突回避
以下のクラス名は使わない(WordPressが自動付与するため):
- `.post`, `.page`, `.entry`, `.widget`, `.alignleft`, `.alignright`, `.aligncenter`
- `.wp-*` で始まる名前全般

### 5. 本文コンテンツ領域の意識
- 投稿詳細(`single.html`)の本文部分は、WP化時に `the_content()` で出力される
- その領域は `.entry-content` または `.p-single__body` のような親クラスで囲む
- 親クラス配下のスタイル(h2, h3, p, ul, ol, blockquote, img等)をしっかり定義しておく(投稿エディタで書かれた要素にスタイルが当たるように)

### 6. テンプレート階層を意識した命名
- 一覧ページ → `archive-*.php` 相当 → `index.html`
- 詳細ページ → `single-*.php` 相当 → `single.html`
- アーカイブ系の一覧UI(記事カード等)は再利用前提で設計

### 7. お問合せフォーム
- 静的HTMLでは見た目だけ実装(動作は不要)
- WP化時に **Contact Form 7** または **Snow Monkey Forms** で置き換える想定
- HTMLは `<form>` タグで構造化しておく(ラベル、入力欄、エラー表示領域)

### 8. ループ可能な要素の意識
- 記事一覧、店舗一覧、ブログ一覧などのカードは、**同じ構造を3〜6個並べる**
- WP化時に `while (have_posts())` でループする部分
- 1つのカードが独立して動くようCSSを書く(`.c-card` 単体で完結)

## 制作の進め方(Claude Code向け)
1. **CLAUDE.mdを必読**してから着手すること
2. **デザイントークンを最初に定義**: Figma Variablesを `:root` のCSS変数として `foundation.css` 冒頭に配置
3. **共通コンポーネントから着手**: Header / Footer / HamburgerMenu / グローバルナビ
   - これらは全ページで使い回すため、最初に確定させる
4. **トップページ → 下層ページの順で実装**
5. **各ページはPC版URLとSP版URLが渡されるので、1ページずつ実装**
6. **推測で進めず、不明点は必ず質問してから着手すること**
7. **完了したページを1つずつ報告してください**(まとめて報告しない)
8. 共通コンポーネントを変更する必要が出た場合は、**変更前に必ず確認を取ること**(全ページに影響するため)
