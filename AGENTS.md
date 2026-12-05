# HexWolf Blog

個人ブログ（https://blog.hexwolf.org）。「日記＋たまに技術ネタ」くらいの緩いトーンの記事を置く。

## 技術スタック

- Astro 7（静的サイト生成）、TypeScript strict
- スタイルは素のCSS（コンポーネントの scoped style＋`src/styles/`）。Tailwind、React は使わない
- Markdown: `remark-breaks`（段落内の改行をそのまま改行にする）、自作の`remark-callouts`（`> [!NOTE]`などの注意書き）
- コードブロック: astro-expressive-code（行番号プラグイン付き）
- フォント: Astro の fonts 機能で Noto Sans JP、JetBrains Mono を読み込む
- `@astrojs/sitemap`、`@astrojs/rss`
- ホスティング: Cloudflare Workers（静的アセット、`wrangler.jsonc`）。main に push すると自動でビルド、デプロイされる

## コマンド

| コマンド | 内容 |
|---|---|
| `npm run dev` | 開発サーバー（draft の記事も表示される） |
| `npm run build` | 本番ビルド。変更後はこれが通ることを確認する |
| `npm run preview` | ビルド結果の確認 |
| `npm run new [-- <slug>]` | 記事のひな形を対話で作り、エディタで開く（`scripts/new-post.mjs`） |

## ディレクトリ構成

```
src/
  site.config.ts        サイト情報、プロフィール、カテゴリ定義
  content.config.ts     posts コレクションのスキーマ
  content/posts/        記事（1ファイル＝1記事、ファイル名が slug）
  layouts/Layout.astro  共通レイアウト
  components/           Header、Footer、Pagination など
    post/               記事カード、メタ情報、前後リンク、タグ
    sidebar/            プロフィール、カテゴリ、タグクラウド、目次
  pages/                トップ（ページ送り）、posts/[slug]、categories、tags、archive、about、rss.xml
  lib/                  記事取得の共通処理、remark プラグイン
  styles/               global.css（CSS カスタムプロパティ）、prose.css（記事本文）
public/images/          記事で使う画像（`/images/...`で参照）
docs/                   記事の書き方など（`docs/etc/`は gitignore 済みのモック置き場）
```

## 記事（content）

- 書き方の詳細は`docs/how-to-write-post.md`を参照
- frontmatter: `title`、`date`、`category`は必須。`tags`、`description`、`draft`は任意
- `category`は`src/site.config.ts`の`categories`にある名前（学習ノート、AI、開発環境、雑記）のみ。それ以外はビルドエラー
- `draft: true`の記事は本番に出ない
- タグは既存の表記に揃える
- URL は`/posts/<slug>/`、一覧のページ送りは`/`、`/2/`、`/3/`…。公開済み記事のファイル名は変えない（URL が変わるため）
- 記事本文はユーザーが書く。頼まれない限り書き換えない

## スタイル

- 色はすべて`src/styles/global.css`の CSS カスタムプロパティで管理し、直接値を書かない（将来のダークモード対応のため）
- コードブロックの色も`--code-*`変数経由で`astro.config.mjs`の expressiveCode 設定に渡している

## 注意

- `README.md`、`hexwolf-blog-handoff.md`の技術スタック記述（React、Tailwind）は古い。現状はこのファイルと`package.json`を正とする
