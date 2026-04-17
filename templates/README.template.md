# {Project Name}

> このREADMEは **BIPROGY Claude Code 導入テンプレート (v0.2 / 2026-04-17)** から派生した利用プロジェクト用の雛形です。
> `{...}` プレースホルダーを自プロジェクトの実情報に置き換えてください。
> 書き終わったら、本ブロックごと削除して構いません。
> 元ネタ: [Claudecode_setup_samples](https://github.com/nakamura-mujinki/Claudecode_setup_samples)

---

## 1. 概要 / Overview

{1〜3行で、このプロジェクトが「何をするものか」「誰のためか」「どの業務領域か」を書く}

| 項目 | 値 |
|---|---|
| プロダクト / 担当部署 | {例: 官公庁案件A / ○○SE部} |
| プロジェクトフェーズ | {例: PoC / 内製MVP / 既存システム改修} |
| Claude Code 利用範囲 | {例: 設計〜実装〜レビュー全工程 / テスト工程のみ} |
| 契約プラン | {Pro / Team / Enterprise} |
| 技術スタック | {例: Node 20 + Next.js / Python 3.12 + FastAPI / .NET 8} |

## 2. 前提環境 / Prerequisites

- **Claude Code**: VS Code 拡張 / Desktop / CLI のいずれかに **チームで統一**する
- **ランタイム**: {例: Node.js 20.x LTS / Python 3.12 / .NET 8}
- **パッケージマネージャ**: {例: npm / pnpm / uv / dotnet}
- **OS**: {例: Windows 11 / macOS 14+}
- **Git**: 2.40 以上
- **認証**: Anthropic / BIPROGY 発行アカウント (Team / Enterprise 契約)
- **社内ネットワーク要件**: {例: 社内VPN / プロキシ設定必須 / なし}

## 3. セットアップ手順 / Setup

### 3.1 リポジトリ取得

```bash
git clone {repository-url}
cd {project-directory}
```

### 3.2 依存関係インストール

```bash
# Node
npm install            # または pnpm install / yarn install

# Python (推奨: uv)
uv sync

# .NET
dotnet restore
```

### 3.3 環境変数ファイル準備

> **重要**: `.env.local` は **絶対に git にコミットしない** (`.gitignore` で除外済み)。

```bash
# 言語に合ったテンプレートから複製
cp .env.example .env.local              # 共通ベース
# または
cp .env.example.node .env.local         # Node 系
cp .env.example.python .env.local       # Python 系
cp .env.example.dotnet .env.local       # .NET 系

# 値を埋める
code .env.local
```

秘密情報 (APIキー / DB接続文字列 など) の取扱い方針は
[`docs/SECRETS.md`](docs/SECRETS.md) を参照 (Level 1〜3 の選択基準あり)。

### 3.4 Claude Code 起動

```bash
# VS Code から
code .

# CLI から
claude
```

初回起動時、プロジェクト直下の `CLAUDE.md` と `.claude/` 配下が自動的に読み込まれる。

## 4. よく使うコマンド / Common Commands

| 目的 | コマンド |
|---|---|
| 開発サーバー起動 | `{npm run dev / uv run uvicorn app:app --reload / dotnet watch}` |
| ビルド | `{npm run build / uv build / dotnet build}` |
| テスト | `{npm test / pytest / dotnet test}` |
| 型チェック | `{npx tsc --noEmit / mypy . / dotnet build}` |
| Lint / Format | `{npm run lint / ruff check && ruff format / dotnet format}` |
| DB マイグレーション | `{supabase db push / alembic upgrade head / dotnet ef database update}` |
| Claude Code 状態確認 | `claude /status` |
| モデル切替 | `claude /model` |

## 5. ディレクトリ構成 / Directory Layout

```
.
├── CLAUDE.md              # Claude Code 用プロジェクト説明 (必読・最重要)
├── README.md              # 本ファイル
├── .env.example           # 環境変数の雛形 (git管理する)
├── .env.local             # 実値 (各自ローカル、git管理しない)
├── .gitignore             # .env*.local を必ず含める
├── .claude/               # Claude Code 設定一式
│   ├── agents/            # 9 個の標準サブエージェント
│   ├── commands/          # 標準スラッシュコマンド
│   ├── rules/             # 会社共通ルール (編集禁止)
│   ├── skills/            # 任意: プロジェクト特化スキル
│   └── settings.json      # Hooks / 権限設定
├── docs/
│   ├── ONBOARDING.md      # Claude Code 初心者向けガイド
│   ├── CLAUDE_MD_GUIDE.md # CLAUDE.md 書き方ガイド
│   ├── MCP_SETUP.md       # 外部ツール連携
│   ├── SECRETS.md         # 秘密情報の扱い方 (Level 1〜3)
│   └── adr/               # Architecture Decision Record
├── scripts/               # 自動化・CI 補助スクリプト
├── .github/workflows/     # CI (PR 時の Claude レビュー等)
└── {src/ | app/ | ...}    # プロジェクト本体
```

## 6. Claude Code 利用ルール / Usage Rules

### 6.1 チームで必ず守ること (Must)

- `.claude/rules/` 配下の会社共通ルールは **編集しない**。プロジェクト固有ルールは `CLAUDE.md` に追記する。
- **Secrets をエージェントの会話ログに貼らない**。`.env.local` または 1Password / Vault 経由で渡す。
- **公開接頭辞** (`VITE_*` / `NEXT_PUBLIC_*` / `REACT_APP_*`) に secret を入れない。バンドルに焼かれる。
- PR レビューは `security-reviewer` / `code-reviewer` エージェントを通す (推奨)。
- エージェントによるファイル書込みは **hooks** で承認ゲートを通す (`.claude/settings.json`)。
- **`.env.local` の読み込みを deny** する設定を推奨:
  ```json
  { "permissions": { "deny": ["Read(./.env*)", "Bash(cat .env*)"] } }
  ```

### 6.2 推奨 (Should)

- `/init` で CLAUDE.md をベース生成し、プロジェクト固有の「禁止事項・用語集・判断基準」を書き足す。
- 長時間タスクは **Plan モード** で一旦計画を出させてから実行に移す。
- 契約プランが Pro の場合、使用量超過時は `/model` で軽量モデルに切替えて作業継続する。

### 6.3 プロジェクト固有ルール

{例: 本プロジェクトでは `supabase db push` / `alembic upgrade` / `dotnet ef database update`
を Claude が自動実行することを禁止。マイグレーションは人間レビュー後に手動実行とする。}

## 7. CLAUDE.md テンプレ (最小構成)

`CLAUDE.md` には以下の観点を書くことを推奨:

1. **プロジェクトの目的・コンテキスト** (1 段落)
2. **技術スタック** (言語 / フレームワーク / 主要ライブラリ)
3. **ディレクトリ構成の意図** (なぜその構造か)
4. **用語集** (業務用語 / 略語 / 顧客固有語)
5. **必要な環境変数** (キー名・用途・値の在り処のみ。**実値は書かない**)
6. **禁止事項 / 要確認事項** (DB直接操作・本番API呼び出し・大量ファイル削除など)
7. **開発ワークフロー** (ブランチ戦略・コミット規約・レビュー基準)

詳細は [`docs/CLAUDE_MD_GUIDE.md`](docs/CLAUDE_MD_GUIDE.md) を参照。

## 8. トラブルシューティング / Troubleshooting

| 症状 | 原因と対処 |
|---|---|
| `.env.local` が読まれない | ファイル名 / 改行コード / 権限 / 置き場所 (プロジェクト直下) を確認 |
| エージェントが secret を要求してくる | `CLAUDE.md` の「必要な環境変数」節を更新し、参照先を明示 |
| Hook が動かない | `.claude/settings.json` の `permissions.allow` を確認 |
| レート / 使用量超過 | `claude /status` で使用量確認、`/model` で軽量モデルへ切替 |
| プロキシ配下で接続失敗 | `.env.local` に `HTTPS_PROXY` / `NO_PROXY` を設定 |
| Windows で改行 (CRLF) によりスクリプトが動かない | `.gitattributes` で `* text=auto eol=lf` を設定 |

## 9. 連絡先 / Contacts

- **プロジェクトオーナー**: {氏名 / メール / Slack チャンネル}
- **Claude Code 導入支援 (BIPROGY)**: {担当チーム / 連絡先}
- **セキュリティインシデント時のエスカレーション先**: {連絡先 / 社内手順 URL}

## 10. ライセンス / License

{社内利用限定 / MIT / Apache-2.0 など}

---

### 改訂履歴

| 日付 | バージョン | 内容 | 担当 |
|---|---|---|---|
| 2026-04-17 | 0.2 | Node/Python/.NET の言語別 .env 雛形に対応。CLAUDE.md テンプレ節追加。 | 中村 |
| 2026-04-16 | 0.1 | 初版 | 中村 |
