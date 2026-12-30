---
id: mcp
title: Claude Code 与 Codex 接入（MCP）
description: 通过 Streamable HTTP MCP 端点在 Claude Code、Codex 及其他 AI 编程助手中调用 ZaiDrama 生图、生视频与短剧制作。
sidebar_position: 6
update_docs: engine-b
---

# Claude Code 与 Codex 接入（MCP） {#mcp}

ZaiDrama（[zaidrama.com](https://zaidrama.com/)）提供原生 **Streamable HTTP MCP** 端点（`https://zaidrama.com/mcp/`），让 **Claude Code**、**Codex** 等外部 AI 助手直接调用按量付费的 AI 图片生成、AI 视频生成、参考图上传以及结构化短剧/广告片生产流程。完整实时工具规范见 [skill.md](https://zaidrama.com/skill.md)，产品概览与实时按量报价见 [llms.txt](https://zaidrama.com/llms.txt)。

## 1. 支持的能力 {#overview}

通过 ZaiDrama MCP，AI 助手可以在同一美元余额下完成以下任务，无需月度订阅：

- **独立生图与生视频**：按需估价（`zai_media_quote`）、调用主流模型生成图片或视频（`zai_media_generate`）、等待完成并获取预览与下载链接；
- **参考图驱动生成**：上传本地参考图片后用于图生图、图生视频或多参考图生视频；
- **结构化短剧与商业片工作流（ClipOrder）**：创建项目、写入小说/剧本源文、维护共用素材（`zai_clip_asset_upsert`）与片段单（`zai_clip_edit`）、获取真实开拍报价并在确认后启动生产（`zai_clip_start`），最终按合成清单导出成片（`zai_cut_edit` / `zai_cut_export`）。

## 2. 创建个人访问令牌与权限范围 {#access-tokens}

在 ZaiDrama 网页端打开 **设置 → 访问令牌（Settings -> Access Tokens）** 创建个人访问令牌（格式为 `zdr-...`，明文仅在创建或轮换时展示一次），并在请求头中传递：

```http
Authorization: Bearer zdr-xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

令牌在创建时按最小权限锁定（轮换或重命名不会扩大权限）：

| Scope | 说明 | 是否计费 |
| --- | --- | --- |
| `account:read` | 检查连接状态与工具摘要（`zai_connection`）、查询余额与可用模型（`zai_account`） | 否 |
| `projects:read` | 列出项目、读取源文、创作简报、共用素材（ClipAsset）、片段单（ClipOrder）、合成清单（Cut）与开拍进度（`zai_clip_read`） | 否 |
| `projects:write` | 创建项目、写入源文、更新简报、维护共用素材（`zai_clip_asset_upsert`）、编辑片段单（`zai_clip_edit`）以及编辑/导出合成清单（`zai_cut_edit`、`zai_cut_export`） | 否 |
| `media:read` | 查询独立生图/生视频报价（`zai_media_quote`）、等待结果与获取预览链接 | 否 |
| `media:upload` | 上传本地参考图片至 `POST https://zaidrama.com/api/v1/creative-canvases/media` | 否 |
| `media:generate` | 生成独立图片或视频（`zai_media_generate`）并取消排队任务 | 是 |
| `projects:produce` | 对片段单询价，并在用户确认报价后启动、重拍、暂停、恢复或取消开拍批次（`zai_clip_start`） | 是 |

## 3. 在 Claude Code 中接入 {#claude-code}

在终端执行以下命令即可将 ZaiDrama 注册为用户级 HTTP MCP 服务：

```bash
claude mcp add --transport http --scope user zaidrama "https://zaidrama.com/mcp/" \
  --header "Authorization: Bearer <YOUR_TOKEN>"
```

## 4. 在 Codex 中接入 {#codex}

将环境变量 `ZAIDRAMA_MCP_API_KEY` 设为你的 `zdr-...` 令牌后，可在 `~/.codex/config.toml`（Windows 为 `%USERPROFILE%\.codex\config.toml`）中添加全局 MCP 配置：

```toml
[mcp_servers.zaidrama]
url = "https://zaidrama.com/mcp/"
bearer_token_env_var = "ZAIDRAMA_MCP_API_KEY"
tool_timeout_sec = 600
```

也可以在 **设置 → 访问令牌** 下载内置插件包，或在项目 `.mcp.json` 中手动配置：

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

## 5. 常用 MCP 工具与工作流 {#tools}

所有写操作和计费调用都需要传入调用方生成的幂等键 `client_request_id`，超时重试时复用同一键以避免重复扣费：

1. **连通性与账户自检**：先调用 `zai_connection` 与 `zai_account` 检查令牌权限、美元余额与当前可用模型。
2. **独立媒体生成**：先调用 `zai_media_quote` 确认费用，再调用 `zai_media_generate` 生成图片或视频，通过 `zai_media_wait` 与 `zai_media_preview` 获取结果。
3. **整片/短剧生产（ClipOrder）**：依次调用 `zai_project_create` → `zai_source_write` → `zai_clip_asset_upsert` / `zai_clip_edit` → `zai_clip_start`（`quote_only=true` 获取真实报价与 `quote_id`）；经用户明确确认报价后，携带 `quote_id` 与新的 `client_request_id` 调用 `zai_clip_start` 开拍，通过 `zai_clip_read` 跟踪状态，最后调用 `zai_cut_edit` 与 `zai_cut_export` 编排并导出成片。

## 6. 计费、团队协作与模型边界 {#billing-and-models}

- **按量计费**：所有 MCP 生图、生视频与开拍生产均从账户美元余额按实际用量扣费，无需月度订阅，详见[模型与能力](./models.md)。
- **可选无限制模型**：默认使用标准模型；符合条件的 18+ 成年账号可联系在线客服申请开通无限制（Uncensored）图片与视频模型资格，开通后可在项目或画布中选择策略（`off` / `on_demand` / `prefer_uncensored`），调用前均会查看明确报价与确认提示。
- **团队协作与创作工作台**：网页端与桌面端同时提供多人实时协作[创意画布](./canvas.md)（支持团队邀请链接、共享钱包与成员消费额度）以及完整[创作流程](./workflows.md)。
