<p align="center"><img src="docs/cover.png" alt="Docs Site: Write and organize documentation in a block editor." width="100%"></p>

# Docs Site

**Write and organize documentation in a block editor.** Open-source, self-hosted alternative to GitBook.

ブロックエディタで文書を書いて整理するアプリです。GitBookの代わりに、自分の環境で動かせるオープンソースです。

[![CI](https://github.com/postcabinets-jp/docs-site/actions/workflows/ci.yml/badge.svg)](https://github.com/postcabinets-jp/docs-site/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-111111)](LICENSE)
![TypeScript](https://img.shields.io/badge/TypeScript-111111?logo=typescript&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-111111?logo=nextdotjs&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-111111?logo=supabase&logoColor=white)

[English](#english) · [日本語](#日本語)

## English

> **Early stage.** This app has not had a security review. Try it, fork it, and build on it, but don't store real customer data in it yet.

### What it does

- **Pages** — create documentation pages
- **Editor** — save page titles and block content
- **Publication status** — update a page’s published state
- **Page deletion** — remove documentation pages

### Not built yet

- **Creating organizations, sites, and spaces** — no screen yet, so add the first rows in Supabase
- **GitHub sync, real-time co-editing, semantic search, and redirects** — not implemented

### Run it locally

You need Node.js 22 and a [Supabase](https://supabase.com) project.

1. Clone and install.

   ```bash
   git clone https://github.com/postcabinets-jp/docs-site.git
   cd docs-site
   npm install
   ```

2. Run the migration in the Supabase SQL editor.

   - `supabase/migrations/001_initial_schema.sql`

3. Create `.env.local`.

   ```bash
   NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key
   NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co

   # optional / 任意
   NEXT_PUBLIC_SITE_URL=http://localhost:3000
   SUPABASE_SERVICE_ROLE_KEY=your-service-role-key
   ```

4. Start the app and open http://localhost:3000.

   ```bash
   npm run dev
   ```

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https%3A%2F%2Fgithub.com%2Fpostcabinets-jp%2Fdocs-site&env=NEXT_PUBLIC_SUPABASE_ANON_KEY,NEXT_PUBLIC_SUPABASE_URL&project-name=docs-site)

### Stack and tests

Next.js 16 · React 19 · TypeScript 5 · Supabase · Tailwind CSS 4 · Zod 4 · Vitest 4 · Yjs 13

`npm test` runs unit tests for input validation. There are no end-to-end tests yet.

## 日本語

> **開発の初期段階です。** セキュリティの専門的な確認は受けていません。試用や改造は自由ですが、実際の顧客データはまだ入れないでください。

### できること

- **ページ**: 文書ページを作成
- **エディタ**: タイトルとブロックを保存
- **公開状態**: ページの公開状態を更新
- **ページ削除**: 文書ページを削除

### まだできないこと

- **組織・サイト・スペースの作成**: 画面がまだないので、最初のデータはSupabaseで追加します
- **GitHub同期・同時編集・意味検索・リダイレクト**: 未実装です

### 手元で動かす

Node.js 22と[Supabase](https://supabase.com)のプロジェクトが必要です。

1. コードを取得して、必要なパッケージを入れます。

   ```bash
   git clone https://github.com/postcabinets-jp/docs-site.git
   cd docs-site
   npm install
   ```

2. SupabaseのSQLエディタで、次のファイルを実行します。

   - `supabase/migrations/001_initial_schema.sql`

3. 上の英語の手順3と同じ内容で`.env.local`を作ります。

4. `npm run dev`で起動し、http://localhost:3000 を開きます。

`npm test`で入力チェックの単体テストが動きます。画面を通したテストはまだありません。

## License

[MIT](LICENSE)

---

Built by [POSTCABINETS](https://post-cabinets.com) in Osaka, Japan. More projects: [github.com/postcabinets-jp](https://github.com/postcabinets-jp)
