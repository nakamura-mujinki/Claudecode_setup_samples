# 秘密情報 (Secrets) の取り扱いガイド

Claude Code をチームで使う際の、API キー / DB 接続文字列 / トークン類の取扱い方針。
**Level 1 を標準、Level 2 を推奨オプション、Level 3 を本番移行時の目標**として提示する。
BIPROGY 社内プロジェクトでの段階的な採用を想定している。

> **本ドキュメントのスコープ**: 開発フェーズでの secret の扱い。本番運用 (CI/CD・
> アプリ実行時の secret 取得) は Level 3 側でのカバーを想定している。

---

## 0. 原則 (必ず守る)

1. **`.env.local` は git に絶対コミットしない** (`.gitignore` 済みを前提)。
2. **Claude Code の会話ログに secrets を貼らない**。エージェントには
   **「環境変数名」と「値の在り処」だけ**を伝え、実値は常に環境変数経由で渡す。
3. **公開接頭辞 (`VITE_*` / `NEXT_PUBLIC_*` / `REACT_APP_*`) に secret を入れない**。
   クライアントバンドルにそのまま焼かれる。
4. **本番値を開発者ローカルに配らない**。ダミー値 / 開発専用キーを発行する。
5. **キー漏洩疑いがあれば即ローテーション**。発行元での無効化を最優先。
6. **エージェントの書込権限は hooks で最小化**。`.claude/settings.json` の
   `permissions` で `Read(./.env*)` / `Bash(cat .env*)` を deny に入れる。

---

## 1. 三つのレベル (A / B / C 三案)

### Level 1 / 案 A — `.env.local` 方式 (既定)

**位置付け**: PoC / チーム内開発 / 個人開発の延長

```
プロジェクト/
├── .env.example   ← git管理。キー名と用途のみ記載
├── .env.local     ← git管理しない。各自が手元で埋める
└── .gitignore     ← .env.local / .env.*.local を必ず無視
```

| 観点 | 内容 |
|---|---|
| 導入コスト | **ほぼゼロ** (既存 `.gitignore` があれば即日) |
| 追加費用 | ¥0 |
| 利点 | 誰でも即日使える / 追加ツール不要 / 言語・OS 非依存 |
| 欠点 | 値が平文でローカルに残る (ディスク暗号化に依存) / 配布/更新運用が属人的 / 誤って `.env` で git 追跡事故の可能性 |
| 向く場面 | 〜5名のチーム / 使い捨て PoC / 顧客データを扱わないプロジェクト |

**運用ルール**:
- 値の共有は 1Password Private Vault / 社内暗号化ストレージ経由で行う。**Slack / Teams 直貼り禁止**。
- 新メンバー加入時は、オーナーが `.env.example` に沿って値を **再発行** して渡す (使い回さない)。
- `.env.local` は各自のマシンのディスク暗号化 (BitLocker / FileVault) が前提。

---

### Level 2 / 案 B — 1Password CLI (`op`) 方式

**位置付け**: 複数拠点 / 業務委託混在 / 顧客環境に踏み込む開発

```bash
# .env.local を作らず、実行時に op が値を注入する
op run --env-file=.env.op -- npm run dev
op run --env-file=.env.op -- dotnet run
op run --env-file=.env.op -- uv run python main.py
```

`.env.op` は **参照だけ** を書く。これは git 管理しても OK:

```
DATABASE_URL=op://DevVault/ProjectX-DB/connection_string
ANTHROPIC_API_KEY=op://DevVault/ProjectX-Anthropic/credential
JWT_SECRET=op://DevVault/ProjectX-JWT/password
```

| 観点 | 内容 |
|---|---|
| 導入コスト | **中** (1Password Business 契約 + 各自 CLI セットアップ) |
| 追加費用 | 1Password Business : **約 $7.99/user/月** (数百人規模だと年数千万円級) |
| 利点 | secret がローカルディスクに平文で落ちない / 監査ログ・アクセス権限・ローテーションが中央管理 / メンバー変動時は Vault 権限の着脱だけで済む / `.env.local` を読むリスクを構造的に排除できる |
| 欠点 | ライセンス費用 / CLI 操作ハードルが初心者にやや高い / オフライン環境で詰む (キャッシュ設定要) |
| 向く場面 | 10〜100名 / 外注込み / 複数顧客環境を並行して扱う |

**運用ルール**:
- Vault は `ProjectX/Dev` / `ProjectX/Stg` / `ProjectX/Prod` で **明確分割**。
- **本番 Vault への開発者アクセスは原則禁止**、オペレーターのみ。
- `op whoami` が CI/CD で失敗したら即座にアラート。
- Claude Code に対しては `.env.local` 自体を作らない運用なので、
  `permissions.deny` で `.env.local` への参照を完全に締める構成が取れる。

---

### Level 3 / 案 C — Vault 系 (HashiCorp Vault / AWS Secrets Manager / Azure Key Vault)

**位置付け**: 本番運用 / 顧客データを扱う段階 / 監査要件あり

| 観点 | 内容 |
|---|---|
| 導入コスト | **高** (インフラ構築 + アクセス制御設計 + 監査ログ運用) |
| 追加費用 | マネージド版は数万円〜/月 + インフラ運用工数 |
| 利点 | 動的シークレット発行 (短命トークン) が可能 / 厳密な IAM 連携・監査証跡 / PCI / ISMS / 官公庁要件への適合が容易 / アプリは起動時に取得、ローカルに残さない運用が自然 |
| 欠点 | 開発者が直接叩くのには重い (Level 1/2 と併用が現実解) / 初期構築の工数大 / Claude Code からの直接連携は未成熟 → MCP サーバ経由が候補 |
| 向く場面 | 官公庁 / 金融系本番 / 複数サービスから同じ秘匿情報を参照する基盤 |

**移行指針**:
- 開発は Level 1 or 2、**CI/CD とステージング以降で Vault 系**を使う構成が現実的。
- `.env.example` は Level 3 移行後も **「何が必要か」の一次情報** として残す。
- .NET であれば `Microsoft.Extensions.Configuration.AzureKeyVault`、Python なら
  `azure-keyvault-secrets` / `boto3 get_secret_value` を起動時に叩く実装に変える。

---

## 2. 三案比較早見表

| 観点 | 案 A : Level 1 (.env) | 案 B : Level 2 (1Password) | 案 C : Level 3 (Vault) |
|---|---|---|---|
| 導入スピード | 即日 | 1〜2週間 | 1〜2ヶ月 |
| 追加費用 (年額目安) | ¥0 | 開発者数 × 約¥14,000 | インフラ + 人件費 |
| 監査ログ | 無 | 有 (1Password) | 有 (詳細・長期) |
| オフライン可 | ◎ | △ (要キャッシュ) | × (常時接続前提) |
| 開発者の操作負荷 | 低 | 中 | 中〜高 |
| 顧客データ扱える? | 非推奨 | 限定的に可 | 可 |
| キーローテーション容易さ | × | ○ | ◎ |
| Claude Code との相性 | ○ (標準挙動) | ◎ (露出最小) | △ (MCP 連携前提) |
| 推奨規模 | 〜5名 | 10〜100名 | 100名〜 / 本番 |

---

## 3. 本プロジェクトの選択

> **初期状態は Level 1 (案 A)**。以下の条件のいずれかが満たされた時点で Level 2 以上に移行する。

- [ ] 開発チームが **10 名を超えた**
- [ ] **業務委託 / 他社常駐メンバー**が参画した
- [ ] **顧客の実データ (本番 DB ダンプ等) をローカルで触る**必要が出た
- [ ] **セキュリティ部門から「.env 運用 NG」**と指示があった
- [ ] **監査対応** (ISMS / PCI / 官公庁案件) が確定した
- [ ] **Claude Code の契約プランを Team / Enterprise に上げた**
  - 併せて権限境界が明示され、Vault 系移行の現実性が増す

**移行判断フロー (推奨)**:

```
┌ PoC / 5名以下 ──────────────────→ 案 A (Level 1)
├ 10〜100名 / 外部メンバー混在 ───→ 案 B (Level 2) ⇐ 推奨
└ 本番運用 / 監査要件あり ────────→ 案 C (Level 3) + 案 B 併用
```

---

## 4. Claude Code 固有の注意点

### 4.1 `.claude/settings.json` で secret を構造的に遮断する

```json
{
  "permissions": {
    "deny": [
      "Read(./.env)",
      "Read(./.env.local)",
      "Read(./.env.*.local)",
      "Bash(cat .env*)",
      "Bash(printenv)",
      "Bash(env)"
    ]
  }
}
```

これでエージェントが誤って `.env.local` を開いて会話ログに出す事故を構造的に防げる。
それでも必要な場合は、一時的に許可するより **環境変数として渡ったプロセスを介する** 設計にする。

### 4.2 `CLAUDE.md` の書き方

「必要な環境変数」節は、**キー名・用途・どこに値があるか** だけを書く。
**実値は絶対に書かない**。書かれていたらレビューでブロック。

```markdown
## 必要な環境変数
| キー名 | 用途 | 値の在り処 |
|---|---|---|
| DATABASE_URL | 開発用 DB 接続文字列 | 1Password `ProjectX/Dev/db` |
| ANTHROPIC_API_KEY | Anthropic API 直接呼出し | 個人発行。オーナーに依頼 |
```

### 4.3 MCP サーバーを噛ませる場合

MCP 経由で外部 API を叩く場合も、MCP サーバーの起動環境変数に secret を渡す形にし、
Claude Code 側から **値そのものは見えない**ように設計する (MCP は外部プロセスとして動く)。

---

## 5. 事故時のプレイブック

1. **即、キーを無効化** (発行元の管理画面で revoke)。
2. **何分前から何分前まで有効だったか**を切り分ける (git 履歴 / CI/CD ログ / クラウド側監査ログ)。
3. 新しいキーを発行し、`.env.local` / 1Password / Vault のいずれか該当ストアを更新。
4. **インシデントチケットを起票** (BIPROGY 社内手順に従う)。
5. 再発防止策を本ファイル (セクション 5) に追記。

---

## 6. チェックリスト (プロジェクト開始時)

- [ ] `.gitignore` に `.env*.local` が含まれている
- [ ] `.env.example` が言語に合った内容になっている (Node/Python/.NET)
- [ ] `.claude/settings.json` で `.env` 系の Read が deny されている
- [ ] `CLAUDE.md` の「必要な環境変数」節に実値が書かれていない
- [ ] 値の共有手順が決まっている (1Password Private / 暗号化ストレージ)
- [ ] 本番値を開発者ローカルに配布していない
- [ ] 運用レベル (1 / 2 / 3) がドキュメントに明記されている

---

## 7. 改訂履歴

| 日付 | バージョン | 内容 | 担当 |
|---|---|---|---|
| 2026-04-17 | 0.2 | 三案 (A/B/C) の移行判断フロー / CLAUDE.md 記述ガイド / MCP 経由の注意を追記 | 中村 |
| 2026-04-16 | 0.1 | 初版。Level 1〜3 + 選択基準 | 中村 |
