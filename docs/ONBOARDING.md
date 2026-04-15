# Claude Code オンボーディング

「Claude Code 使い始めるけど何から手を付ければいい？」に答える最短ガイド。

---

## 1. Claude Code とは

Anthropic 社が提供する AI ペアプログラミングツール。
コードを書く・レビューする・テストする・リファクタする・バグを直す、を **あなたの指示で自律的にやる**。

使える形態：
- **VS Code 拡張**（推奨・チーム導入向け）
- **デスクトップアプリ**（Mac / Windows）
- **CLI**（`claude` コマンド、ターミナル派向け）

---

## 2. インストール

### VS Code 拡張（一番おすすめ）

1. VS Code を開く
2. 拡張機能マーケットプレイスで `Claude Code` を検索
3. インストール → Anthropic アカウントでログイン

### CLI

```bash
npm install -g @anthropic-ai/claude-code
claude  # 最初の起動でログインプロンプト
```

---

## 3. プロジェクトを CC 対応にする

このテンプレートを使うのが最速：

```bash
# 新規プロジェクトなら: GitHub の "Use this template" ボタン
# 既存プロジェクトなら: 以下を実行
cd your-project
curl -sL https://github.com/nakamura-mujinki/Claudecode_setup_samples/archive/main.tar.gz | tar xz --strip-components=1 --wildcards '*/.claude' '*/CLAUDE.md'
```

これで `.claude/` と `CLAUDE.md` がプロジェクトに配置される。

---

## 4. CLAUDE.md を埋める（**ここが大事**）

`CLAUDE.md` はプロジェクトの「説明書」。Claude Code が起動時に必ず読む。
`{...}` のプレースホルダーを **プロジェクト実態に合わせて埋める**。

最低限埋めてほしい項目：
- プロジェクト概要（1-2文）
- 開発環境（起動・ビルド・テストコマンド）
- 技術スタック
- Don't（やってほしくないこと）

---

## 5. 初めての会話

VS Code で Claude Code パネルを開いて、以下を試してみる：

| やりたいこと | 話しかけ方 |
|---|---|
| 機能の設計を考えたい | `/plan ユーザー認証機能を追加したい` |
| コードレビューしてほしい | `/code-review` |
| TDDで新機能作りたい | `/tdd 〇〇機能を作りたい` |
| ビルドが壊れた | `/build-fix` |
| デッドコード消したい | `/refactor-clean` |

スラッシュコマンドなしで普通に話しかけてもOK。

---

## 6. チーム使う時の約束

### 🟢 推奨

- コミット前に `code-reviewer` agent を通す（`/code-review`）
- 新機能は `tdd-guide` agent で TDD する（`/tdd`）
- 会社規約（`.claude/rules/`）は読まれるので、個別指示が不要
- わからなくなったら `@.claude/rules/coding-style.md` みたいに参照できる

### 🔴 注意

- `.claude/rules/` は **共通ルール** なので、プロジェクト固有のことは **CLAUDE.md に書く**
- API キーや秘匿情報を Claude Code に渡さない（`.env.local` 経由で）
- `main` ブランチへの直接 push はしない（hooks で警告が出る場合あり）
- 生成AIのハルシネーションは常にありえる → **最終レビューは人間**

---

## 7. トラブルシューティング

| 症状 | 対処 |
|---|---|
| エージェントが動かない | `.claude/agents/` に `.md` ファイルがあるか確認 |
| Hookが効かない | `.claude/settings.json` の JSON 構文エラー確認 |
| ルールが読まれてない | CLAUDE.md 内に `@.claude/rules/xxx.md` のimport記述があるか確認 |
| `claude` コマンドがない | `npm install -g @anthropic-ai/claude-code` |

---

## 8. 次に読むもの

- [CLAUDE_MD_GUIDE.md](CLAUDE_MD_GUIDE.md) — CLAUDE.md をちゃんと書きたくなったら
- [MCP_SETUP.md](MCP_SETUP.md) — DB や外部サービスと連携したくなったら
- [Claude Code 公式ドキュメント](https://docs.claude.com/en/docs/claude-code)
