# sub3-blog

体重100kgからランニングを始め、減量と走りを続けながらフルマラソン・サブ3を目指す過程を記録する個人ブログのソースです。Astro で静的サイトを生成し、GitHub Pages に公開します。

## 公開URL

- 本番サイト: [https://run.atohs.me](https://run.atohs.me)（`.github/workflows/deploy.yml` の `PUBLIC_SITE_URL`）

## 主な機能

- **4種類の記事**（Content Collections `src/content/blog/`）
  - **Activities** — 走行・トレッキングなど日々の記録（練習ログの一行サマリー付き）
  - **Tips** — 減量・ランニングのコツ
  - **Gears** — シューズやガジェットなどの使用感
  - **News** — サイトに関するお知らせ
- **トップページ** — Tips / Gears / Activities / プロフィールのブロック構成（`src/pages/index.astro`）
- **Activities 月カレンダー** — トップと Activities 記事末尾（`SHOW_ACTIVITIES_CALENDAR` が `true` のとき）
- **カテゴリ・タグ・検索** — `/category/{activities|tips|gears|news}/`、`/tags/`、`/search/`
- **活動種別一覧** — `/activities/menu/{menu}/`
- **Tools** — マラソンペース表・目標タイムからの換算（`/tools/`）
- **OGP 画像** — ビルド時に記事・トップ用 PNG を生成（`satori` + `sharp`）
- **サイトマップ・robots.txt** — `@astrojs/sitemap`、`src/pages/robots.txt.ts`
- **Amazon アソシエイト** — 記事の商品リンクをビルド時に正規化。Gears の商品画像は Amazon Creators API で取得可能（認証情報がある場合）

機能フラグ（`src/config/features.ts`）により、現状 **Activities はトップ・タグ・カテゴリでは表示されますが、サイト横断の記事一覧・検索結果からは除外** されています（`SHOW_PRACTICE_DIARY = false`）。

## 使い方（閲覧者向け）

公開サイト上で次のページから読めます（パスは trailing slash 付き）。

| 内容 | パス |
|------|------|
| トップ | `/` |
| このブログについて | `/about/` |
| Tips / Gears / Activities / News 一覧 | `/category/tips/` など |
| タグ一覧 | `/tags/` |
| 記事検索 | `/search/` |
| プロフィール | `/profile/` |
| ツール | `/tools/` |
| お問い合わせ | `/contact/` |
| プライバシーポリシー | `/privacy/` |

記事本文は Markdown（MDX 可）で管理されています。個人の経験・感想であり、医療やトレーニングの専門的な助言ではありません。

## ローカルでの動かし方

### 必要条件

- [Node.js](https://nodejs.org/) — CI では **20** を使用（`.github/workflows/deploy.yml`）

### セットアップと開発

```bash
npm ci
npm run dev
```

`npm start` も `astro dev` と同じです。デフォルトでは Astro の開発サーバー（通常 `http://localhost:4321`）が起動します。

### ビルドとプレビュー

```bash
npm run build
npm run preview
```

`npm run build` は `astro check` のあと `astro build` を実行し、成果物は `dist/` に出力されます。

ローカルで本番に近い URL を使う場合は、例えば次のように環境変数を渡します（CI と同じ値の例）。

```bash
PUBLIC_SITE_URL=https://run.atohs.me PUBLIC_BASE_PATH=/ npm run build
```

### 環境変数（任意）

Amazon 商品画像の取得や CI 本番ビルドでは、`.env.example` にある変数名を `.env` に設定します（**値はリポジトリに含めない**）。

| 変数名 | 用途 |
|--------|------|
| `AMAZON_ASSOCIATE_TAG` | アソシエイトタグ（未設定時はコード上の既定タグ） |
| `AMAZON_CREATORS_CREDENTIAL_ID` / `AMAZON_CREATORS_CREDENTIAL_SECRET` | Creators API |
| `AMAZON_CREATORS_VERSION` | API バージョン（例: `3.3`） |
| `AMAZON_MARKETPLACE` | マーケットプレイス（例: `www.amazon.co.jp`） |
| `PUBLIC_SITE_URL` / `PUBLIC_BASE_PATH` | サイト URL とベースパス（`astro.config.mjs`） |

Creators API の認証が無い場合でも開発・ビルドは可能ですが、Gears 関連の Amazon 画像取得はスキップされます。

### その他のスクリプト

```bash
npm run capture:og-header
```

OG 用ヘッダー画像のキャプチャ（`scripts/capture-og-header.mjs`）。Puppeteer を使用します。

## 使っている技術

| 区分 | 技術 |
|------|------|
| フレームワーク | [Astro](https://astro.build/) 4（静的出力） |
| コンテンツ | Astro Content Collections、[@astrojs/mdx](https://docs.astro.build/en/guides/integrations-guide/mdx/) |
| スタイル | `src/styles/global.css`、コンポーネントスコープ CSS |
| Markdown | remark / rehype プラグイン（練習ログ、見出し slug、外部リンク、Amazon リンクなど） |
| 画像 | `astro:assets`、`sharp`、OG 生成に `satori` |
| フォント | `@fontsource/inter`、`@fontsource/zen-kaku-gothic-new` ほか |
| デプロイ | GitHub Actions → GitHub Pages（`main` への push） |

詳細な構成は [`docs/COMPONENT_ARCHITECTURE.md`](docs/COMPONENT_ARCHITECTURE.md)、デザイン方針は [`docs/design.md`](docs/design.md) を参照してください。

## 作者

**伊藤祥太（あとーす）**

- Web: [https://atohs.me](https://atohs.me)
- X: [@atohsaaa](https://x.com/atohsaaa)

## リポジトリ

- GitHub: [ATOHSaaa/run](https://github.com/ATOHSaaa/run)