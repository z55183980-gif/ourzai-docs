---
id: mcp
title: Claude Code・Codex 連携（MCP）
description: Streamable HTTP MCP 経由で Claude Code や Codex から ZaiDrama に接続し、従量課金で AI 画像生成・動画生成・ショートドラマ制作を行う手順。
sidebar_position: 6
update_docs: engine-b
---

# Claude Code・Codex 連携（MCP） {#mcp}

ZaiDrama（[zaidrama.com](https://zaidrama.com/)）はネイティブの **Streamable HTTP MCP** エンドポイント（`https://zaidrama.com/mcp/`）を提供しており、**Claude Code** や **Codex** などの MCP クライアントから、従量課金の AI 画像生成・動画生成、参照画像アップロード、構造化されたショートドラマ・広告動画制作ワークフローを直接実行できます。最新のツール仕様は [skill.md](https://zaidrama.com/skill.md)、製品概要と従量課金レートは [llms.txt](https://zaidrama.com/llms.txt) を参照してください。

## 1. できること {#overview}

月額サブスクリプション不要の共通 USD 残高を使い、ZaiDrama MCP 経由で AI アシスタントは次の処理を行えます。

- **単体の画像・動画生成**：事前見積もり（`zai_media_quote`）、主要モデルでの画像・動画生成（`zai_media_generate`）、完了待機、プレビューおよびダウンロード URL の取得；
- **参照画像を使った生成**：ローカル参照画像をアップロードし、画像から画像・画像から動画・複数参照画像からの動画生成に活用；
- **ショートドラマ・広告制作パイプライン（ClipOrder）**：プロジェクト作成、原作・脚本・ブリーフの書き込み、共有アセット `ClipAsset`（`zai_clip_asset_upsert`）と `ClipOrder`（`zai_clip_edit`）の編集、実見積もり確認後の本制作開始（`zai_clip_start`）、および `Cut` の編成・書き出し（`zai_cut_edit` / `zai_cut_export`）。

## 2. 個人アクセストークンと権限スコープ {#access-tokens}

ZaiDrama の **Settings -> Access Tokens** から個人アクセストークン（形式：`zdr-...`、全文は作成またはローテーション時に 1 回のみ表示）を発行し、`Authorization` ヘッダーで送信します。

```http
Authorization: Bearer zdr-xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

権限スコープは作成時に最小権限で固定されます（ローテーションや名称変更で権限が拡大することはありません）。

| Scope | 説明 | 課金対象 |
| --- | --- | --- |
| `account:read` | 接続とスキーマダイジェスト確認（`zai_connection`）、USD 残高と利用可能モデルの取得（`zai_account`） | いいえ |
| `projects:read` | プロジェクト一覧、原文、クリエイティブブリーフ、共有 ClipAsset、ClipOrder、Cut、実行状況の参照（`zai_clip_read`） | いいえ |
| `projects:write` | プロジェクト作成、原文書き込み、ブリーフ更新、共有 ClipAsset 登録（`zai_clip_asset_upsert`）、ClipOrder 編集（`zai_clip_edit`）、Cut の編集・書き出し（`zai_cut_edit`、`zai_cut_export`） | いいえ |
| `media:read` | 単体画像・動画の見積もり（`zai_media_quote`）、ジョブ待機、プレビュー URL 取得 | いいえ |
| `media:upload` | `POST https://zaidrama.com/api/v1/creative-canvases/media` へのローカル参照画像アップロード | いいえ |
| `media:generate` | 単体の画像・動画生成（`zai_media_generate`）および待機中タスクのキャンセル | はい |
| `projects:produce` | ClipOrder 制作の見積もり、承認後の開始・撮り直し・一時停止・再開・キャンセル（`zai_clip_start`） | はい |

## 3. Claude Code からの接続 {#claude-code}

次のコマンドを実行して、Claude Code にユーザー単位の HTTP MCP サーバーとして ZaiDrama を登録します。

```bash
claude mcp add --transport http --scope user zaidrama "https://zaidrama.com/mcp/" \
  --header "Authorization: Bearer <YOUR_TOKEN>"
```

## 4. Codex からの接続 {#codex}

環境変数 `ZAIDRAMA_MCP_API_KEY` に `zdr-...` トークンを設定し、`~/.codex/config.toml`（Windows では `%USERPROFILE%\.codex\config.toml`）へ次を追加してください。

```toml
[mcp_servers.zaidrama]
url = "https://zaidrama.com/mcp/"
bearer_token_env_var = "ZAIDRAMA_MCP_API_KEY"
tool_timeout_sec = 600
```

または **Settings -> Access Tokens** から設定済みプラグインパッケージをダウンロードするか、`.mcp.json` を手動で記述します。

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

## 5. 主な MCP ツールと推奨ワークフロー {#tools}

書き込みおよび課金が発生するツール呼び出しでは、呼び出し側が生成する冪等キー `client_request_id` が必須です。タイムアウト再試行時に同じキーを再利用することで二重課金を防げます。

1. **アカウントとモデルの確認**：`zai_connection` と `zai_account` を呼び出し、スコープ・USD 残高・利用可能な画像/動画モデルを確認します。
2. **単体の画像・動画生成**：`zai_media_quote` で費用を見積もり、`zai_media_generate` で生成したあと、`zai_media_wait` と `zai_media_preview` で成果物を取得します。
3. **本編・ショートドラマ制作（ClipOrder）**：`zai_project_create` → `zai_source_write` → `zai_clip_asset_upsert` / `zai_clip_edit` → `zai_clip_start`（`quote_only=true` で実見積もりと `quote_id` を取得）の順に実行し、ユーザーが見積もりを承認した後に `quote_id` と新しい `client_request_id` を付けて `zai_clip_start` を呼び出します。進捗は `zai_clip_read` で確認し、最後に `zai_cut_edit` と `zai_cut_export` で本編を編成・書き出します。

## 6. 課金・チーム共同編集・モデルの境界 {#billing-and-models}

- **従量課金**：MCP 経由の画像生成・動画生成・ClipOrder 制作実行はすべて USD 残高から利用分のみ課金され、月額契約は不要です。詳しくは[モデルと機能](./models.md)を参照してください。
- **オプションの制限緩和（Uncensored）モデル**：デフォルトでは標準モデルを使用します。対象となる 18 歳以上のアカウントは、オンラインサポートに連絡して Uncensored 画像・動画モデルを有効化でき、有効化後はプロジェクトまたはキャンバス単位でポリシー（`off` / `on_demand` / `prefer_uncensored`）を設定できます（利用前には事前見積もりと確認プロンプトが表示されます）。
- **チーム共同編集と制作ワークスペース**：Web およびデスクトップアプリでは、リアルタイム共同編集対応の[クリエイティブキャンバス](./canvas.md)（ロール別チーム招待リンク・チーム共有ウォレット・メンバー利用上限）と完全な[制作ワークフロー](./workflows.md)を利用できます。
