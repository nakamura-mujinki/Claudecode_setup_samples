# CLAUDE.md の書き方ガイド

「`CLAUDE.md` って何を書けばいいの？」の答え。

---

## CLAUDE.md とは何か

Claude Code が **会話開始時に必ず読み込む** プロジェクト説明ファイル。
ここに書いた内容は「人間に引き継ぎ資料を渡す」のと同じ効果を持つ。

### 3階層で読まれる

Claude Code は以下の **3階層** で CLAUDE.md を読む（全部マージされる）：

1. `~/.claude/CLAUDE.md` — **各開発者の個人グローバル**（チーム非共有）
2. `{project}/CLAUDE.md` — **プロジェクトレベル** ← ★ここがチーム共有のターゲット
3. `{project}/{subdir}/CLAUDE.md` — **サブディレクトリ固有**（例: `frontend/CLAUDE.md`）

→ チームで揃えるのは **プロジェクトレベル**。個人の好みはグローバルに書け。

---

## 書くべき内容（優先度順）

### 🥇 Must（ここを書かないと CC は迷子）

1. **プロジェクトの目的**（1-2文で、何のためのコード？）
2. **開発環境コマンド**（起動・ビルド・テスト・型チェック）
3. **技術スタック**（言語 / FW / DB / デプロイ先）
4. **Don't リスト**（やってほしくないこと = 実行時の破壊リスク）

### 🥈 Should（あるとかなり精度が上がる）

5. 主要ディレクトリ構造
6. 必要な環境変数リスト
7. よく使うコマンド（マイグレーション、デプロイ等）
8. 外部連携（API、社内サービス）
9. 既知の地雷 / TODO

### 🥉 Nice to have

10. アーキテクチャ決定（ADR）へのリンク
11. Figma / デザインシステム参照
12. 関連する Slack チャネル / Issue トラッカー

---

## `@import` 機能を使え

CLAUDE.md は **他の .md を inline で読み込める**：

```markdown
@.claude/rules/coding-style.md
@.claude/rules/security.md
@docs/architecture.md
```

→ これで **会社標準ルール** を DRY に継承できる。
プロジェクト CLAUDE.md には「差分」だけ書けば良い。

---

## ❌ 書いてはいけないもの

| NG | 理由 |
|---|---|
| API キー / トークン / パスワード | Git履歴に永遠に残る。`.env.local`を使え |
| 社外秘の顧客名 / 契約情報 | リポが漏れた時の被害拡大 |
| 個人名への揶揄や内輪ネタ | ハラスメントリスク＆離職時に残る |
| 長い実装コード | CLAUDE.md は「説明書」。コードは `src/` に置け |
| 大量の冗長な文章 | 上限は書いた分だけ毎回 context token を食う |

---

## 良い例・悪い例

### ❌ 悪い例（曖昧すぎ）

```markdown
# My Project

This is a web app.
Uses React and some database.
Don't break things.
```

これだと Claude Code は推測で動く → 型違いライブラリを入れたり、間違ったDBコマンドを実行したりする。

### ✅ 良い例

```markdown
# Customer Portal

社内向けの顧客管理ダッシュボード。営業チームが日次で使う。

## 開発環境
- ローカルポート: 3000
- 起動: `pnpm dev`
- ビルド: `pnpm build`
- テスト: `pnpm test`

## 技術スタック
- Next.js 15 (App Router) + TypeScript
- PostgreSQL (Supabase) + Drizzle ORM
- デプロイ: Vercel

## Don't
- `migrations/` の既存ファイルを編集するな（新規作成のみ）
- 本番DBに直接SQL実行するな（必ず migration で）
- `any` 型を使うな（strict モード必須）

## 社内規約
@.claude/rules/coding-style.md
@.claude/rules/security.md
```

→ これなら Claude Code は正しい技術スタックで、正しいコマンドで動く。

---

## メンテのコツ

- **新しい技術スタック導入時**は CLAUDE.md を更新する
- **「このルール書いたっけ？」と聞かれる**のは CLAUDE.md の不足サイン
- **PR レビューで同じ指摘を繰り返してる** → CLAUDE.md に書けば自動化される
- **テンプレート穴埋めしっぱなし** は典型的アンチパターン。定期的に読み返せ

---

## CLAUDE.md が大きくなりすぎたら

1 ファイルで 300 行超えたら再構造化を検討：
- サブディレクトリ用 `subdir/CLAUDE.md` に分割
- 長大な説明は `docs/` に外出しして `@docs/xxx.md` でimport
- 社内標準部分は `.claude/rules/` に移して全プロジェクトで共有
