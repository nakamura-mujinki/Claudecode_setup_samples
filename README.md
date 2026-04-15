# Claude Code Setup Samples

Claude Code をチームで使い始めるための **初期セットアップテンプレート集**。

新規プロジェクトでも既存プロジェクトでも、このリポの構成をコピーするだけで、
会社標準の規約 / agent / hooks / commands が揃った状態で Claude Code を使い始められます。

---

## このリポに入っているもの

```
.
├── CLAUDE.md                    # プロジェクト説明用テンプレ（穴埋め式）
├── .claude/
│   ├── settings.json            # 会社推奨 Hooks（TS型チェック、Prettier、doc blocker等）
│   ├── agents/                  # 9個の標準エージェント
│   │   ├── planner.md
│   │   ├── architect.md
│   │   ├── code-reviewer.md
│   │   ├── security-reviewer.md
│   │   ├── tdd-guide.md
│   │   ├── build-error-resolver.md
│   │   ├── refactor-cleaner.md
│   │   ├── e2e-runner.md
│   │   └── doc-updater.md
│   ├── commands/                # 10個の標準スラッシュコマンド
│   │   ├── plan.md              # /plan
│   │   ├── code-review.md       # /code-review
│   │   ├── tdd.md               # /tdd
│   │   ├── build-fix.md         # /build-fix
│   │   ├── refactor-clean.md    # /refactor-clean
│   │   ├── e2e.md               # /e2e
│   │   ├── test-coverage.md     # /test-coverage
│   │   ├── update-codemaps.md   # /update-codemaps
│   │   ├── update-docs.md       # /update-docs
│   │   └── learn.md             # /learn
│   └── rules/                   # 8つの社内規約
│       ├── agents.md
│       ├── coding-style.md      # KISS / DRY / YAGNI / 命名規則
│       ├── development-workflow.md
│       ├── git-workflow.md      # commit / PR フォーマット
│       ├── patterns.md          # Repository / API response format
│       ├── performance.md       # モデル選択戦略
│       ├── security.md          # OWASP対応チェック
│       └── testing.md           # 80%カバレッジ / TDD
└── docs/
    ├── ONBOARDING.md            # CC初めての人向け
    ├── CLAUDE_MD_GUIDE.md       # CLAUDE.md の書き方ガイド
    └── MCP_SETUP.md             # MCP（外部ツール連携）の基本
```

---

## 使い方（新規プロジェクト）

### 方法 A: GitHub の "Use this template" ボタン（推奨）

1. このリポの画面右上 **"Use this template"** をクリック
2. 新しいリポ名 / 公開範囲を指定して作成
3. 作ったリポをローカルにclone
4. `CLAUDE.md` の `{...}` プレースホルダーを埋める
5. VS Code で開いて Claude Code を起動 → 即稼働

### 方法 B: 既存プロジェクトに後付け

```bash
# このリポをクローン
git clone https://github.com/nakamura-mujinki/Claudecode_setup_samples.git /tmp/cc-starter

# 自分のプロジェクトにコピー
cd /path/to/your/project
cp -r /tmp/cc-starter/.claude .
cp /tmp/cc-starter/CLAUDE.md .

# CLAUDE.md を編集
code CLAUDE.md

# コミット
git add .claude CLAUDE.md
git commit -m "chore: add Claude Code setup"
```

---

## 最初に読むべき順番

1. [docs/ONBOARDING.md](docs/ONBOARDING.md) ← **Claude Code 初めての人はここから**
2. [docs/CLAUDE_MD_GUIDE.md](docs/CLAUDE_MD_GUIDE.md) ← CLAUDE.md をちゃんと書きたい人
3. [docs/MCP_SETUP.md](docs/MCP_SETUP.md) ← 外部ツール連携したくなったら

---

## 前提

- Claude Code がインストール済み（VS Code 拡張 / デスクトップアプリ / CLI いずれか）
- Git / Node.js が使える
- Anthropic アカウントへのログイン済み

Claude Code 未インストールの場合:
- VS Code: マーケットプレイスで "Claude Code" を検索してインストール
- CLI: `npm install -g @anthropic-ai/claude-code`

---

## カスタマイズ方針

- **`.claude/rules/` は触らない** ← 会社共通なので、プロジェクト固有のルールは `CLAUDE.md` に書く
- **`.claude/settings.json` の `permissions.allow` は追加OK** ← プロジェクト固有ツールがあれば足してよい
- **`.claude/agents/` `.claude/commands/` は追加OK、削除は非推奨** ← 共通 agent/command はなるべく使い回す
- **プロジェクト固有の agent が必要なら** 新規 `.md` を `.claude/agents/` に追加
