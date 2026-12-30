---
id: mcp
title: Claude Code 與 Codex 接入（MCP）
description: 透過 Streamable HTTP MCP 端點在 Claude Code、Codex 及其他 AI 編程助手中調用 ZaiDrama 生成圖片、影片與短劇製作。
sidebar_position: 6
update_docs: engine-b
---

# Claude Code 與 Codex 接入（MCP） {#mcp}

ZaiDrama（[zaidrama.com](https://zaidrama.com/)）提供原生 **Streamable HTTP MCP** 端點（`https://zaidrama.com/mcp/`），讓 **Claude Code**、**Codex** 等外部 AI 助手直接調用按量付費的 AI 圖片生成、AI 影片生成、參考圖上載以及結構化短劇／廣告片製作流程。完整即時工具規範見 [skill.md](https://zaidrama.com/skill.md)，產品概覽與即時按量報價見 [llms.txt](https://zaidrama.com/llms.txt)。

## 1. 支援的能力 {#overview}

透過 ZaiDrama MCP，AI 助手可以在同一美元餘額下完成以下任務，毋須月費訂閱：

- **獨立生成圖片與影片**：按需估價（`zai_media_quote`）、調用主流模型生成圖片或影片（`zai_media_generate`）、等待完成並取得預覽與下載連結；
- **參考圖驅動生成**：上載本機參考圖片後用於圖生圖、圖生影片或多參考圖生影片；
- **結構化短劇與商業片工作流（ClipOrder）**：建立項目、寫入小說／劇本源文、維護共用素材（`zai_clip_asset_upsert`）與片段單（`zai_clip_edit`）、取得真實開拍報價並在確認後啟動生產（`zai_clip_start`），最後按合成清單匯出成片（`zai_cut_edit` / `zai_cut_export`）。

## 2. 建立個人訪問令牌與權限範圍 {#access-tokens}

在 ZaiDrama 網頁端打開 **設定 → 訪問令牌（Settings -> Access Tokens）** 建立個人訪問令牌（格式為 `zdr-...`，明文僅在建立或輪換時顯示一次），並在請求標頭中傳遞：

```http
Authorization: Bearer zdr-xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

令牌在建立時按最小權限鎖定（輪換或重新命名不會擴大權限）：

| Scope | 說明 | 是否計費 |
| --- | --- | --- |
| `account:read` | 檢查連線狀態與工具摘要（`zai_connection`）、查詢餘額與可用模型（`zai_account`） | 否 |
| `projects:read` | 列出項目、讀取源文、創作簡報、共用素材（ClipAsset）、片段單（ClipOrder）、合成清單（Cut）與開拍進度（`zai_clip_read`） | 否 |
| `projects:write` | 建立項目、寫入源文、更新簡報、維護共用素材（`zai_clip_asset_upsert`）、編輯片段單（`zai_clip_edit`）以及編輯／匯出合成清單（`zai_cut_edit`、`zai_cut_export`） | 否 |
| `media:read` | 查詢獨立生成圖片／影片報價（`zai_media_quote`）、等待結果與取得預覽連結 | 否 |
| `media:upload` | 上載本機參考圖片至 `POST https://zaidrama.com/api/v1/creative-canvases/media` | 否 |
| `media:generate` | 生成獨立圖片或影片（`zai_media_generate`）並取消排隊任務 | 是 |
| `projects:produce` | 對片段單詢價，並在用戶確認報價後啟動、重拍、暫停、恢復或取消開拍批次（`zai_clip_start`） | 是 |

## 3. 在 Claude Code 中接入 {#claude-code}

在終端機執行以下命令即可將 ZaiDrama 註冊為用戶級 HTTP MCP 服務：

```bash
claude mcp add --transport http --scope user zaidrama "https://zaidrama.com/mcp/" \
  --header "Authorization: Bearer <YOUR_TOKEN>"
```

## 4. 在 Codex 中接入 {#codex}

將環境變數 `ZAIDRAMA_MCP_API_KEY` 設為你的 `zdr-...` 令牌後，可在 `~/.codex/config.toml`（Windows 為 `%USERPROFILE%\.codex\config.toml`）中加入全域 MCP 設定：

```toml
[mcp_servers.zaidrama]
url = "https://zaidrama.com/mcp/"
bearer_token_env_var = "ZAIDRAMA_MCP_API_KEY"
tool_timeout_sec = 600
```

亦可在 **設定 → 訪問令牌** 下載內置插件包，或在項目 `.mcp.json` 中手動設定：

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

## 5. 常用 MCP 工具與工作流 {#tools}

所有寫入操作與計費調用都需要傳入調用方產生的冪等鍵 `client_request_id`，逾時重試時重複使用同一鍵以避免重複扣費：

1. **連通性與賬戶自檢**：先調用 `zai_connection` 與 `zai_account` 檢查令牌權限、美元餘額與目前可用模型。
2. **獨立媒體生成**：先調用 `zai_media_quote` 確認費用，再調用 `zai_media_generate` 生成圖片或影片，透過 `zai_media_wait` 與 `zai_media_preview` 取得結果。
3. **整片／短劇生產（ClipOrder）**：依序調用 `zai_project_create` → `zai_source_write` → `zai_clip_asset_upsert` / `zai_clip_edit` → `zai_clip_start`（`quote_only=true` 取得真實報價與 `quote_id`）；經用戶明確確認報價後，攜帶 `quote_id` 與新的 `client_request_id` 調用 `zai_clip_start` 開拍，透過 `zai_clip_read` 追蹤狀態，最後調用 `zai_cut_edit` 與 `zai_cut_export` 編排並匯出成片。

## 6. 計費、團隊協作與模型邊界 {#billing-and-models}

- **按量計費**：所有 MCP 生成圖片、影片與開拍生產均從賬戶美元餘額按實際用量扣費，毋須月費訂閱，詳見[模型與能力](./models.md)。
- **可選無限制模型**：預設使用標準模型；符合條件的 18+ 成年賬戶可聯絡線上客服申請開通無限制（Uncensored）圖片與影片模型資格，開通後可在項目或畫布中選擇策略（`off` / `on_demand` / `prefer_uncensored`），調用前均會查看明確報價與確認提示。
- **團隊協作與創作工作台**：網頁端與桌面端同時提供多人即時協作[創意畫布](./canvas.md)（支援團隊邀請連結、共享錢包與成員消費額度）以及完整[創作流程](./workflows.md)。
