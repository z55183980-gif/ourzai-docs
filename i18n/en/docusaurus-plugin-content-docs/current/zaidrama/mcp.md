---
id: mcp
title: MCP for Claude Code & Codex
description: Connect Claude Code, Codex, and compatible AI coding agents to ZaiDrama over Streamable HTTP MCP for pay-as-you-go AI image generation, video generation, and film production.
sidebar_position: 6
update_docs: engine-b
---

# MCP for Claude Code & Codex {#mcp}

ZaiDrama ([zaidrama.com](https://zaidrama.com/)) provides a native **Streamable HTTP MCP** endpoint (`https://zaidrama.com/mcp/`) so **Claude Code**, **Codex**, and other MCP clients can directly run pay-as-you-go AI image generation, AI video generation, reference uploads, and structured short drama or commercial production workflows. See [skill.md](https://zaidrama.com/skill.md) for the live tool schema and [llms.txt](https://zaidrama.com/llms.txt) for product overview and live pay-as-you-go model pricing.

## 1. What You Can Do {#overview}

Using ZaiDrama MCP on a single USD balance with no monthly subscription, your AI assistant can:

- **Generate standalone images and videos**: Estimate costs (`zai_media_quote`), generate images or video clips across leading models (`zai_media_generate`), wait for completion, and retrieve preview and download links;
- **Use reference images**: Upload local reference assets for image-to-image, image-to-video, or multi-reference video generation;
- **Run structured short drama & commercial pipelines (ClipOrder)**: Create projects, write novel/screenplay/brief source text, manage shared `ClipAsset`s (`zai_clip_asset_upsert`) and `ClipOrder`s (`zai_clip_edit`), request a real upfront quote and start production after confirmation (`zai_clip_start`), then assemble and export `Cut`s (`zai_cut_edit` / `zai_cut_export`).

## 2. Personal Access Tokens and Scopes {#access-tokens}

Create a personal access token in ZaiDrama under **Settings -> Access Tokens** (format: `zdr-...`; the full plaintext is shown once on creation or rotation) and send it in the `Authorization` header:

```http
Authorization: Bearer zdr-xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

Token scopes are locked to least privilege when created (rotating or renaming never expands scopes):

| Scope | Description | Billable |
| --- | --- | --- |
| `account:read` | Verify connectivity and schema digest (`zai_connection`), read USD balance and available models (`zai_account`) | No |
| `projects:read` | List projects, read source text, creative brief, shared ClipAssets, ClipOrders, Cuts, and run status (`zai_clip_read`) | No |
| `projects:write` | Create projects, write source text, update briefs, upsert shared ClipAssets (`zai_clip_asset_upsert`), edit ClipOrders (`zai_clip_edit`), and edit or export Cut playlists (`zai_cut_edit`, `zai_cut_export`) | No |
| `media:read` | Estimate standalone image/video prices (`zai_media_quote`), wait for jobs, and fetch preview URLs | No |
| `media:upload` | Upload local reference images to `POST https://zaidrama.com/api/v1/creative-canvases/media` | No |
| `media:generate` | Generate standalone images or videos (`zai_media_generate`) and cancel queued tasks | Yes |
| `projects:produce` | Quote, start, retake, pause, resume, or cancel ClipOrder runs (`zai_clip_start`) after user confirms a quote | Yes |

## 3. Connect from Claude Code {#claude-code}

Run the following command to register ZaiDrama as a user-scoped HTTP MCP server in Claude Code:

```bash
claude mcp add --transport http --scope user zaidrama "https://zaidrama.com/mcp/" \
  --header "Authorization: Bearer <YOUR_TOKEN>"
```

## 4. Connect from Codex {#codex}

Set `ZAIDRAMA_MCP_API_KEY` to your `zdr-...` token, then add ZaiDrama to `~/.codex/config.toml` (`%USERPROFILE%\.codex\config.toml` on Windows):

```toml
[mcp_servers.zaidrama]
url = "https://zaidrama.com/mcp/"
bearer_token_env_var = "ZAIDRAMA_MCP_API_KEY"
tool_timeout_sec = 600
```

Alternatively, download the pre-configured plugin bundle from **Settings -> Access Tokens**, or configure `.mcp.json` manually:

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

## 5. Core MCP Tools and Workflows {#tools}

All write and billable tool calls require a caller-generated idempotency key (`client_request_id`); reuse the same key on retries to prevent duplicate billing:

1. **Verify account & models**: Call `zai_connection` and `zai_account` to confirm scopes, USD balance, and open image/video models.
2. **Standalone image or video generation**: Call `zai_media_quote` to estimate cost, then `zai_media_generate`, followed by `zai_media_wait` and `zai_media_preview` for the finished asset.
3. **Full short drama or commercial production (ClipOrder)**: Run `zai_project_create` → `zai_source_write` → `zai_clip_asset_upsert` / `zai_clip_edit` → `zai_clip_start` (`quote_only=true` for a real USD quote and `quote_id`); after explicit user approval, call `zai_clip_start` again with `quote_id` and a new `client_request_id`, track progress via `zai_clip_read`, and assemble/export with `zai_cut_edit` and `zai_cut_export`.

## 6. Billing, Team Collaboration, and Model Boundaries {#billing-and-models}

- **Pay-as-you-go billing**: All MCP image generation, video generation, and ClipOrder production runs draw from your USD balance per use with no mandatory subscription. See [Models and Capabilities](./models.md).
- **Optional uncensored models**: Standard models are used by default. Eligible adult (18+) accounts can contact online support to activate uncensored image and video models, and once enabled, choose a per-project or per-canvas policy (`off`, `on_demand`, or `prefer_uncensored`), with upfront cost quotes and confirmation prompts.
- **Team collaboration & studio workspace**: On the web and desktop apps, ZaiDrama also provides multiplayer [Creative Canvases](./canvas.md) (role-based team invite links, shared team wallets, and member allowances) alongside the full [Creative Workflows](./workflows.md).
