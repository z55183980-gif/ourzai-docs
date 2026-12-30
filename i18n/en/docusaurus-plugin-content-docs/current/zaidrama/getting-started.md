---
id: getting-started
title: Getting Started with ZaiDrama
description: "Go from a prompt or script to exported video in ZaiDrama: creative brief, shared assets, ClipOrders, upfront quotes, targeted retakes, and Cut export."
sidebar_position: 1
update_docs: engine-a
---

# Getting Started with ZaiDrama {#getting-started}

This guide walks you through creating your first video in ZaiDrama (<https://zaidrama.com>): starting from a prompt, reference images, or a novel/screenplay, shaping the plan with Zai, approving a real USD quote, and exporting a finished MP4 or editable Jianying project bundle. Sign in on the web or native apps — no third-party API keys required.

## What you will build {#what-you-will-build}

1. Sign in with your unified platform account;
2. Start a project from a prompt, reference images, or a novel/screenplay file;
3. Organize a creative brief, shared assets, and `ClipOrder`s with Zai — or create directly on the built-in project canvas;
4. Review a live USD quote and start production;
5. Track progress, compare take versions, and run targeted retakes;
6. Export MP4s, subtitles, or editable Jianying bundles from a `Cut` playlist.

## Time and cost {#time-and-cost}

- Chatting with Zai and generating images, videos, and audio all draw from the same pay-as-you-go USD balance (creating a project is free). Planning and source analysis run directly; billable media generation presents an upfront quote before charging.
- Generation time depends on clip count, chosen models, and queue load.
- Check available balance, reserved spend, and itemized charges under **Billing & Balance** in the account menu.
- For your first run, start small (e.g., "shoot the first two clips" or "generate character sheets first") before scaling up.

## 1. Sign up and sign in {#create-account}

### 1.1 Sign in or create an account {#sign-in}

Click **Start Creating** or **Sign in / Sign up** on the landing page:

- **Sign in**: Use email/username and password, or third-party OAuth.
- **Sign up**: Verify your email on the account creation page (password must be at least 6 characters with letters and numbers).
- **Forgot password**: Reset with an email verification code from the sign-in dialog.
- **From ourzai.com**: Click **Creative Studio** to enter directly when already signed in.

ZaiDrama shares a single account with the ZAI platform. See [Account, Balance & Support](../platform/account.md).

### 1.2 Account menu {#account-services}

The account menu in the bottom-left sidebar gives you:

| Entry | Purpose |
| --- | --- |
| Billing & Balance | View available USD balance, reserved spend, transaction history, and top up |
| Rewards | Daily check-in and referral rewards |
| Light / Dark theme | Switch appearance |
| Language | Switch UI language (8 built-in languages) |
| Settings | Profile, storage management, general preferences & desktop updates, execution permissions, personal access tokens (for MCP), and onboarding |

You can top up from the account menu on any page, or directly from a low-balance confirmation card. For help, use **Help & Feedback** to contact support.

## 2. Start from the home page {#start-conversation}

### 2.1 Describe what you want {#creative-intent}

Type your goal directly in the home input box, or pick a quick starter:

- A story idea or commercial brief;
- A novel excerpt, screenplay, outline, or product details;
- Style, duration, aspect ratio, audience, or audio preferences.

### 2.2 Attach source material {#source-intake}

Attach files via the attachment button, drag-and-drop, or paste:

- **Images**: PNG, JPG, WebP (up to 5 MB each, max 5 per message) for character, location, or product references.
- **Novel / screenplay files**: `.txt`, `.md`, `.docx`, `.epub`, `.pdf` (up to 50 MB each, max 5 per message), saved as project source files.
- **Long pastes**: Pasting long text (~800+ characters or 16+ lines) collapses into a source-text card; click **Edit inline** if you prefer plain message editing.

Single messages support up to 20,000 characters; attach longer manuscripts as files. Scanned PDFs require OCR first, and legacy `.doc` files should be converted to `.docx`.

### 2.3 First message creates the project {#create-project}

Sending your first message immediately creates the project and opens the project workspace. One continuous Zai conversation stays with the project from planning through export, and Zai names the project automatically once it reads your inputs.

## 3. Inside the project workspace {#project-workspace}

The project page has two coordinated panes:

- **Left: Zai conversation** — give direction, answer question cards, approve quotes, and request retakes. Every action and receipt stays in this thread.
- **Right: Workbench** — resizable and collapsible, giving direct access to the built-in project canvas, source files, shared assets, clip timeline, project settings, plus documents and interactive designs produced by Zai.

## 4. Shape the plan with Zai {#confirm-project}

### 4.1 Source review and question cards {#script-review}

When you attach a novel or screenplay, Zai maps out characters, outfits, locations, props, and episode pacing, flagging obvious continuity gaps or contradictions. Whenever a creative call needs your input, a question card appears above the chat box — click an option, press a number key, or type your own answer.

### 4.2 Creative brief, shared assets, and ClipOrders {#choose-content-mode}

Zai structures your project into four editable layers:

- **Creative brief (`CreativeBrief`)**: Intent, audience, platform, duration, tone, and constraints;
- **Shared assets (`ClipAsset`)**: Characters (with multi-outfit looks linked by `group`), locations, props, and reference audio;
- **Clip orders (`ClipOrder`)**: One timeline prompt per clip referencing assets via `@[key]`, an execution route (`frames`, `references`, or `t2v`), optional dialogue/narration lines, and source-text spans;
- **Assembly playlists (`Cut`)**: Clip order, trims, audio tracks, and export targets.

Choose visual style (e.g., Photorealistic, 3D drama, 2D drama) and aspect ratio in **Project Settings**. Analyzing source text, organizing assets, and drafting initial ClipOrders run directly; billable generation or overwriting manually edited work always prompts for confirmation. See [Creative Workflow](./workflows.md).

### 4.3 Live quote and production confirmation {#proposal-gate}

Once ClipOrders are ready, a confirmation card displays the live USD quote — clip count, video seconds, asset sheets/frames, exact total, and remaining balance. Approving it launches a transactional `ClipRun` on the dependency queue.

You can scope any run selectively ("generate character sheets only", "shoot episode 1 first", or "only the first two clips"). Sending a new message while a confirmation card is open voids the old card and recalculates.

## 5. Review source, assets, and ClipOrders {#review-script-assets}

### 5.1 Source comparison {#script-documents}

Inspect uploaded manuscripts alongside drafted ClipOrders (showing source coverage and unadapted lines), upload additional source files, or edit clip specs directly. Your manually edited fields are protected from silent overwrites.

### 5.2 Shared assets and looks {#asset-review}

Assets are organized into characters, locations, props, and audio and can be reused across projects via the global asset library:

- **Characters & looks**: The primary look sheet anchors identity while variant outfits share the same `group` for face consistency;
- **Content-hash staleness**: Updating a sheet or prompt marks only affected clips as stale — never silently overwriting or auto-charging for retakes.

## 6. Track production and targeted retakes {#run-production}

### 6.1 Timeline progress {#production-gates}

The clip timeline and chat receipts show real-time queued, running, ready, and failed states per clip.

### 6.2 Pause, resume, and cancel {#task-status}

Tell Zai in chat to pause, resume, or cancel an active `ClipRun`. Resuming continues unfinished tasks without double-charging; cancelling stops only unsubmitted tasks and releases their reservations. Submitted video jobs recover automatically across platform updates.

### 6.3 Targeted retakes and take versions {#rerun-and-versions}

Ask Zai to adjust any clip or click **Retake**. After quote confirmation, only that clip is regenerated as a new take version, and you can compare or switch versions anytime on the timeline.

Every written media artifact runs automatic objective checks (container integrity, black frames, silence, opening-frame anchor); blocking defects are flagged clearly rather than treated as usable output.

## 7. Polish and export {#preview-and-export}

In the `Cut` view, you can:

- Preview the full episode or video with multi-track audio (dialogue, narration, BGM, SFX/foley), transitions, and subtitles;
- Fine-tune trims, transitions, audio mix (with auto-ducking), and subtitle styling/alignment;
- **Export MP4**: Render the `Cut` to MP4; missing clips are listed explicitly for confirmation rather than silently skipped;
- **Export Jianying bundle**: Download an editable project bundle with video, multi-track audio, and subtitles;
- **Export project archive**: Download a full project ZIP (assets, canvas, and source files) from **Project Settings** for backup.

## 8. Models and settings {#provider-boundary}

Select from the platform's available image, video, and audio models in **Project Settings** and the canvas generation panel, along with resolution, aspect ratio, narration voice, and subtitle styling. Zai's chat model is managed by the platform. See [Models & Capabilities](./models.md).

If a job fails or you have a billing question, inspect the failure receipt in chat or contact support via **Help & Feedback**.

## 9. Next steps {#next-steps}

- Read [Creative Workflow](./workflows.md) for `ClipOrder` routes, checks, and confirmation gates;
- Read [Creative Canvas](./canvas.md) for node-based multimodal creation and real-time collaboration;
- Read [Models & Capabilities](./models.md) for usage scopes and uncensored model policies;
- Read [MCP for Claude Code & Codex](./mcp.md) to drive ZaiDrama from AI coding agents;
- Check the [FAQ](./faq.md) for troubleshooting and quick answers.
