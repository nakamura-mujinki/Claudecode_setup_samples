# MCP（Model Context Protocol）セットアップガイド

Claude Code を **外部サービスと連携** させるための MCP（Model Context Protocol）の入門。

---

## MCP って何？

Claude Code に「**追加の手足**」を生やす仕組み。

例:
- `filesystem` MCP → 任意のディレクトリを読み書きできる
- `supabase` MCP → DB のスキーマ確認 / マイグレーション実行
- `vercel` MCP → デプロイ状況の取得
- `github` MCP → Issue / PR 操作（※実際は `gh` CLI で代用可）

---

## 基本的な登録方法

MCP は **プロジェクトレベル** / **ユーザーレベル** の2層で登録できる。

### プロジェクトレベル（推奨・チーム共有向け）

`.mcp.json` をプロジェクトルートに作成：

```json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "./"]
    },
    "supabase": {
      "command": "npx",
      "args": ["-y", "@supabase/mcp-server-supabase"],
      "env": {
        "SUPABASE_ACCESS_TOKEN": "${SUPABASE_ACCESS_TOKEN}"
      }
    }
  }
}
```

→ プロジェクトメンバー全員が同じ MCP を使える。

### ユーザーレベル（個人の好み）

`~/.claude/settings.json` の `mcpServers` に追加。
→ 全プロジェクトで共通して使える。個人ツール向け。

---

## 社内サービスを MCP 化する

社内API / 社内データベースを MCP にすると、Claude Code がそれを **直接叩ける** ようになる。

### 最小構成の自作 MCP サーバー（Node.js）

```js
// mcp-server.js
import { Server } from "@modelcontextprotocol/sdk/server/index.js";
import { StdioServerTransport } from "@modelcontextprotocol/sdk/server/stdio.js";

const server = new Server({ name: "internal-api", version: "0.1.0" });

server.setRequestHandler("tools/list", async () => ({
  tools: [{
    name: "get_user_info",
    description: "社内APIからユーザー情報を取得",
    inputSchema: {
      type: "object",
      properties: { userId: { type: "string" } },
      required: ["userId"]
    }
  }]
}));

server.setRequestHandler("tools/call", async (req) => {
  if (req.params.name === "get_user_info") {
    const res = await fetch(`https://internal-api/users/${req.params.arguments.userId}`);
    return { content: [{ type: "text", text: await res.text() }] };
  }
});

await server.connect(new StdioServerTransport());
```

→ これを `.mcp.json` で呼べば Claude Code が使える。

---

## よく使う MCP 一覧

| 名前 | 用途 | 配布元 |
|---|---|---|
| `filesystem` | ファイルシステム操作 | https://github.com/modelcontextprotocol/servers |
| `sequential-thinking` | 多段階思考支援 | https://github.com/modelcontextprotocol/servers |
| `memory` | 長期記憶（会話跨ぎ） | https://github.com/modelcontextprotocol/servers |
| `supabase` | Supabase 連携 | https://github.com/supabase-community/supabase-mcp |
| `vercel` | Vercel 連携 | https://github.com/vercel-labs/mcp-for-next.js |
| `context7` | ライブラリドキュメント検索 | https://github.com/upstash/context7 |
| `cloudflare-docs` | Cloudflare docs 検索 | https://github.com/cloudflare/mcp-server-cloudflare |

---

## 登録確認

Claude Code 起動時に MCP が正しく読み込まれているか確認：

```
claude /mcp
```

（VS Code 拡張ではコマンドパレット → `Claude Code: List MCP Servers`）

---

## セキュリティ注意

- MCP サーバーは **ローカルマシンで起動する子プロセス** → 悪意あるMCPを入れると端末が侵される可能性
- 信頼できないソースからの MCP は入れない
- `env` 経由でトークンを渡す時は、`.env.local` から参照させる（コードに直書きしない）
- 社内 MCP を作る場合は、認可 / ログ / レート制限を必ず入れる
