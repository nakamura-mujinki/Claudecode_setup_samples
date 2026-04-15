# {Project Name}

> このファイルは Claude Code がプロジェクトのコンテキストとして読み込むガイダンスファイルです。
> プレースホルダー `{...}` を実プロジェクトの内容で置き換えてください。

## プロジェクト概要

{1-2文で、このプロジェクトが何をするものか / 誰のために作っているかを書く}

## 開発環境

- **ローカルポート**: {例: 3000 / 5173}
- **起動コマンド**: `{npm run dev}`
- **ビルドコマンド**: `{npm run build}`
- **テストコマンド**: `{npm test}`
- **型チェック**: `{npx tsc --noEmit}`

## 技術スタック

- **言語 / フレームワーク**: {例: TypeScript + React 19 + Vite}
- **データベース / BaaS**: {例: PostgreSQL / Supabase}
- **デプロイ先**: {例: Vercel / AWS / 社内K8s}
- **主要ライブラリ**: {例: TanStack Query, Tailwind CSS}

## 必要な環境変数

`.env.local` に以下を定義：

| 変数 | 用途 | 例 |
|---|---|---|
| `{VITE_API_URL}` | {API接続先} | `http://localhost:8080` |
| `{DATABASE_URL}` | {DB接続文字列} | `postgres://...` |

## 社内規約の継承

以下のルールファイルを自動的に参照します（会社標準）：

@.claude/rules/coding-style.md
@.claude/rules/security.md
@.claude/rules/git-workflow.md
@.claude/rules/testing.md
@.claude/rules/development-workflow.md

## このプロジェクト固有のルール

### Do（推奨）

- {例: 新機能は必ず `tdd-guide` agent を通してからコミット}
- {例: DBスキーマ変更は migration + rollback スクリプトをセットで}

### Don't（禁止）

- {例: `main` ブランチへの直接 push}
- {例: 本番DBへの破壊的クエリ（DROP / TRUNCATE）}
- {例: secrets をコードに直書き}

## 主要ディレクトリ

```
{src/           - アプリケーション本体
 src/components - UIコンポーネント
 src/lib        - ユーティリティ
 tests/         - テスト
 supabase/      - DBマイグレーション}
```

## よく使うコマンド

```bash
# {マイグレーション実行}
{supabase db push}

# {型生成}
{npm run gen:types}

# {デプロイ}
{vercel --prod}
```

## 外部連携

- **{サービス名}**: {接続情報どこに書くか（例: .env.localの〇〇）}
- **{社内APIゲートウェイ}**: {VPN必要 / トークン取得手順の場所}

## チームへのメモ

{チームメンバー向けの申し送り / TODO / 注意点があれば}
