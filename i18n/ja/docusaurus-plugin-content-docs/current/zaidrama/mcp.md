---
id: mcp
title: Claude Code・Codex向けMCP
description: Streamable HTTP MCP経由でClaude Code、Codex、および互換AIコーディングエージェントをZaiDramaに接続し、従量課金のAI画像生成・動画生成・映像制作ワークフローを実行する方法。
sidebar_position: 6
update_docs: engine-b
---

# Claude Code・Codex向けMCP {#mcp}

ZaiDrama（[zaidrama.com](https://zaidrama.com/)）はネイティブの **Streamable HTTP MCP** エンドポイント（`https://zaidrama.com/mcp/`）を提供しており、**Claude Code**、**Codex**、その他のMCPクライアントから従量課金のAI画像生成、AI動画生成、参考画像のアップロード、構造化されたショートドラマ・コマーシャル制作ワークフローを直接実行できます。最新のツールスキーマは [skill.md](https://zaidrama.com/skill.md) を、製品概要とリアルタイムの従量課金モデル価格は [llms.txt](https://zaidrama.com/llms.txt) をご覧ください。

## 1. できること {#overview}

月額サブスクリプション不要の共通USD残高を使って、ZaiDrama MCP経由でAIアシスタントは次の操作を行えます。

- **単体の画像・動画生成**：コスト見積もり（`zai_media_quote`）、主要モデルを使った画像や動画クリップの生成（`zai_media_generate`）、完了待機、プレビューおよびダウンロードリンクの取得
- **参考画像の活用**：ローカルの参考アセットをアップロードし、画像から画像（image-to-image）、画像から動画（image-to-video）、またはマルチリファレンス動画生成に使用
- **構造化されたショートドラマ・コマーシャル制作パイプライン（ClipOrder）**：プロジェクトの作成、小説／脚本／ブリーフのソーステキスト書き込み、共有 `ClipAsset`（`zai_clip_asset_upsert`）および `ClipOrder`（`zai_clip_edit`）の管理、リアルタイム事前見積もりの取得と承認後の制作開始（`zai_clip_start`）、さらに `Cut` の組み立てとエクスポート（`zai_cut_edit` / `zai_cut_export`）

## 2. パーソナルアクセストークンとスコープ {#access-tokens}

ZaiDramaの **設定 → アクセストークン（Settings -> Access Tokens）** でパーソナルアクセストークン（形式：`zdr-...`。平文の全文は作成時またはローテーション時に1度だけ表示されます）を作成し、`Authorization` ヘッダーで送信します。

```http
Authorization: Bearer zdr-xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

トークンのスコープは作成時に最小権限で固定されます（ローテーションや名称変更でスコープが拡張されることはありません）。

| スコープ | 説明 | 課金対象 |
| --- | --- | --- |
| `account:read` | 接続性とスキーマダイジェストの確認（`zai_connection`）、USD残高と利用可能モデルの取得（`zai_account`） | なし |
| `projects:read` | プロジェクト一覧、ソーステキスト、クリエイティブブリーフ、共有ClipAsset、ClipOrder、Cut、実行ステータスの読み取り（`zai_clip_read`） | なし |
| `projects:write` | プロジェクトの作成、ソーステキストの書き込み、ブリーフ更新、共有ClipAssetの登録・更新（`zai_clip_asset_upsert`）、ClipOrderの編集（`zai_clip_edit`）、Cutプレイリストの編集・エクスポート（`zai_cut_edit`、`zai_cut_export`） | なし |
| `media:read` | 単体画像・動画の価格見積もり（`zai_media_quote`）、ジョブの完了待機、プレビューURLの取得 | なし |
| `media:upload` | `POST https://zaidrama.com/api/v1/creative-canvases/media` へのローカル参考画像のアップロード | なし |
| `media:generate` | 単体の画像または動画の生成（`zai_media_generate`）および待機中タスクのキャンセル | あり |
| `projects:produce` | ユーザーが見積もりを承認した後のClipOrder実行の見積もり・開始・撮り直し・一時停止・再開・キャンセル（`zai_clip_start`） | あり |

## 3. Claude Codeから接続する {#claude-code}

次のコマンドを実行し、Claude Codeにユーザー単位のHTTP MCPサーバーとしてZaiDramaを登録します。

```bash
claude mcp add --transport http --scope user zaidrama "https://zaidrama.com/mcp/" \
  --header "Authorization: Bearer <YOUR_TOKEN>"
```

## 4. Codexから接続する {#codex}

環境変数 `ZAIDRAMA_MCP_API_KEY` に `zdr-...` トークンを設定し、`~/.codex/config.toml`（Windowsでは `%USERPROFILE%\.codex\config.toml`）にZaiDramaを追加します。

```toml
[mcp_servers.zaidrama]
url = "https://zaidrama.com/mcp/"
bearer_token_env_var = "ZAIDRAMA_MCP_API_KEY"
tool_timeout_sec = 600
```

あるいは、**設定 → アクセストークン（Settings -> Access Tokens）** から事前設定済みのプラグインバンドルをダウンロードするか、`.mcp.json` を手動で設定することもできます。

```json
{
  "mcpServers": {
    "zaidrama": {
      "url": "https://zaidrama.com/mcp/",
      "bearer_token_env_var": "ZAIDRAMA_MCP_API_KEY",
      "tool_timeout_sec": 600
    }
  }
}
```

## 5. 主要なMCPツールとワークフロー {#tools}

すべての書き込みおよび課金対象のツール呼び出しには、呼び出し側で生成するべき等性キー（`client_request_id`）が必要です。リトライ時は重複課金を防ぐため、同じキーを再利用してください。

1. **アカウントとモデルの確認**：`zai_connection` と `zai_account` を呼び出し、スコープ、USD残高、公開中の画像・動画モデルを確認します。
2. **単体の画像・動画生成**：`zai_media_quote` でコストを見積もり、`zai_media_generate` で生成を実行した後、`zai_media_wait` と `zai_media_preview` で完成アセットを取得します。
3. **本格的なショートドラマ・コマーシャル制作（ClipOrder）**：`zai_project_create` → `zai_source_write` → `zai_clip_asset_upsert` / `zai_clip_edit` → `zai_clip_start`（`quote_only=true` でリアルタイムのUSD見積もりと `quote_id` を取得）の順に実行します。ユーザーの明示的な承認後、`quote_id` と新しい `client_request_id` を指定して再度 `zai_clip_start` を呼び出し、`zai_clip_read` で進捗を追跡し、`zai_cut_edit` と `zai_cut_export` で組み立てとエクスポートを行います。

## 6. 請求・チーム共同編集・モデルの境界 {#billing-and-models}

- **従量課金**：MCP経由の画像生成、動画生成、ClipOrder制作の実行はすべて必須サブスクリプションなしで、利用分のみUSD残高から差し引かれます。詳しくは[モデルと機能](./models.md)をご覧ください。
- **任意の無制限（uncensored）モデル**：デフォルトでは標準モデルが使用されます。対象となる18歳以上の成人アカウントはオンラインサポートに連絡して無制限の画像・動画モデルを有効化でき、有効化後はプロジェクトまたはキャンバス単位でポリシー（`off`、`on_demand`、`prefer_uncensored`）を選択できます（いずれも事前コスト見積もりと確認プロンプトが表示されます）。
- **チーム共同編集とスタジオワークスペース**：Web版およびデスクトップ版アプリでは、マルチプレイヤー対応の[クリエイティブキャンバス](./canvas.md)（ロール別チーム招待リンク、チーム共有ウォレット、メンバーごとの利用上限）と、本格的な[クリエイティブワークフロー](./workflows.md)の両方を利用できます。
