---
id: faq
title: ZaiDrama FAQ
description: "Frequently asked questions about accounts, ClipOrder production, retakes, Creative Canvas, audio, and exports in ZaiDrama."
sidebar_position: 5
update_docs: engine-b
---

# ZaiDrama FAQ {#faq}

Answers to the most common questions about accounts, production, Creative Canvas, audio, and exports in ZaiDrama. If you are new, start with [Getting Started](./getting-started.md). For unified account and balance details, see [Account, Balance & Support](../platform/account.md).

## What boundaries should I know before using ZaiDrama? {#capability-boundaries}

- Media generation is routed through platform-managed models; speed, availability, and content policies depend on live model status.
- Zai automates most analysis and drafting, while leaving creative calls, asset approval, and spending confirmations to you.
- Video models differ in reference-image limits, end-frame support, durations, audio tracks, and resolutions.
- Sign in on the web or native apps — no third-party API keys needed.

## Accounts, sign-in, and apps {#install-deploy-update}

### How do I get started? {#how-to-install}

Click **Start Creating** on the landing page, sign in with your unified account, and type your goal or attach a novel, screenplay, or reference images on the home page. Your first message creates the project and opens the workspace. Creating a project is free; chat and media generation share one pay-as-you-go USD balance.

Native apps are available for **macOS (Universal DMG)**, **Windows (64-bit / Microsoft Store)**, **iOS (App Store)**, and **Android (APK)** alongside the web app.

### How do I sign in or reset my password? {#default-login}

- Sign in with email/username and password, or third-party OAuth.
- Use **Forgot password?** in the sign-in dialog to reset via email verification code.
- Change your password while signed in from **Profile** in the account menu.
- Entering from ourzai.com's **Creative Studio** reuses your active session automatically.

Never share passwords or verification codes in chat.

### How do I view active devices or delete my account? {#account-security}

Open **Profile → Devices** to inspect and sign out individual devices; account deletion is also under **Profile**.

### What if a page won't load or a request fails? {#page-request-failure}

Check your connection and refresh. For a single failed job, inspect the error receipt in chat or on the clip timeline. For persistent issues, contact support via **Help & Feedback** with timestamps and screenshots.

### How does the platform update? Will I lose work? {#platform-updates}

Web and desktop web bundles update automatically. Submitted video jobs recover automatically across restarts, and completed outputs are never silently overwritten.

### Where are projects stored and how can I back them up? {#where-is-data}

Projects, assets, and outputs are stored in the cloud. Download anything you want to keep long term: export a full project archive ZIP from **Project Settings**, or export MP4s, subtitles, and editable Jianying project bundles from any `Cut`.

### What if my storage is full? {#storage-full}

Open **Storage** in the account menu to inspect usage per project and use **Clean History** to remove older unused versions while keeping currently selected versions intact.

## Working with Zai {#setup-and-assistant}

### Do I need to configure credentials before starting? {#required-credentials}

No. A unified platform account is all you need — chat, image, video, and audio capabilities are hosted by the platform.

### How do I ask Zai to start or continue production? {#start-or-resume-assistant}

Tell Zai directly in the project chat (e.g., "start production" or "continue with the remaining clips"). Zai checks current project state and resumes from what is missing, showing question or confirmation cards when needed.

### Will Zai spend money without asking? {#assistant-spending}

Not beyond your approved scope:

- Production runs and targeted retakes show a live USD quote first and only reserve spend after you approve;
- Actions exceeding an approved grant or triggering large/batch generation prompt again;
- Source analysis, asset organization, and initial ClipOrder drafting run directly without media confirmation cards;
- Overwriting manually edited work always asks first.

### Can I shoot only part of a project first? {#partial-production}

Yes. Ask Zai to "generate character sheets only", "shoot episode 1 first", or "shoot only the first two clips". Quotes and execution stay strictly within that scope.

### Does Zai know when I edit things in the workbench? {#workbench-edits}

Yes. Asset edits, ClipOrder changes, and take version switches are recorded in project state so Zai works from your latest edits and asks before overwriting manually modified fields.

### What if Zai stops responding or times out? {#assistant-startup-failure}

Refresh the page; the connection resumes automatically without losing the active turn. If it persists, note the time and contact **Help & Feedback**.

## Models and providers {#providers-models-api}

### Which models does ZaiDrama support, and can I pick them? {#supported-providers}

The platform schedules models by usage (text-to-image, image-to-image, frame-guided and multi-reference video, narration, BGM, SFX/foley, etc.). You can pick from active candidates in **Project Settings** and the canvas node panel; Zai's chat model is managed by the platform. See [Models & Capabilities](./models.md).

### Can I plug in my own model providers? {#custom-provider-setup}

No. ZaiDrama hosts model routing centrally and does not support custom providers.

- To call platform models from your own code, create an API key in the developer console (`https://api.ourzai.com/v1`) — see the [API Quickstart](../api/quickstart.md).
- Personal access tokens (`zdr-...`) created under **Settings → Access Tokens** are for external tools or MCP clients connecting to ZaiDrama itself.

### What should I do if a generation fails? {#auth-rate-limit-timeout}

Check the failure reason in the chat receipt or clip timeline. Transient upstream errors retry automatically; if a clip still fails, run a targeted retake on that clip instead of resubmitting the whole batch.

## Workflow and production {#project-workflow-and-tasks}

### Do I need to pick a storytelling, drama, or ad mode first? {#choose-mode-and-route}

No. All video and series work uses unified `ClipOrder`s, where each clip derives or declares its execution route (`frames`, `references`, or `t2v`) and can be mixed freely within one episode. See [Creative Workflow](./workflows.md).

### Which source file formats are supported? {#supported-source-formats}

- Documents: `.txt`, `.md`, `.docx`, `.epub`, `.pdf` (≤ 50 MB each, max 5 per message);
- Images: PNG, JPG, WebP (≤ 5 MB each, max 5 per message);
- Long pasted text collapses into a source card and is saved as a project source file.

Scanned PDFs need OCR first; legacy `.doc` files should be converted to `.docx`.

### Where can I track production progress? {#production-progress}

Track queued, running, ready, and failed clips in real time from the chat receipts and the clip timeline in the workbench.

### Why did production stop? {#stage-blocked}

Common causes:

- A quote confirmation or question card is waiting above the chat input;
- A clip failed a `Blocker` check or spec validation and needs adjustment;
- The approved run scope finished and Zai is waiting for you to start the next set of clips.

### How do I pause, resume, or cancel a run? {#task-states}

Tell Zai in chat to pause, resume, or cancel. Resuming continues unfinished tasks without double-charging; cancelling stops only unsubmitted tasks and releases reservations while keeping finished outputs.

### How do I retake just one clip? {#reshoot-segment}

Tell Zai which clip to change and how, or click **Retake** on that clip. After confirming the quote, only that clip is regenerated as a new take version.

### How do I keep a version I like from being replaced? {#pin-version}

Select the preferred take in the version switcher. Selected versions are protected by a monotonic sequence number so older in-flight jobs never overwrite your choice, and earlier takes remain available.

## Visuals, video, and audio {#visuals-video-audio}

### How do I improve character consistency? {#character-consistency}

Confirm the primary character sheet before launching video clips, and reuse assets across projects via the global asset library. Updating a sheet marks affected clips stale by content hash without silently overwriting them.

### How do I handle character outfit changes? {#character-looks}

Register each outfit as a separate character asset under the same `group` as the primary look, and reference its `@[key]` explicitly in the `ClipOrder` prompt to keep facial identity consistent across outfits.

### How do I keep adjacent clips visually continuous? {#shot-continuity}

Reuse shared character, location, and prop assets with consistent lighting and wardrobe; for seamless transitions, pass the previous clip's tail frame as the next clip's start frame.

### How do start and end frames work? {#first-and-last-frame}

Both `ClipOrder`s (`frames` route) and Creative Canvas video nodes support start frames and optional end frames whenever the selected model supports end-frame input.

### Why did people appear in a location sheet? {#people-in-scene-images}

Image models occasionally ignore no-people instructions. Regenerate the location asset or use the canvas mask-edit tool to remove unwanted figures.

### What audio and voiceover features are supported? {#voice-over-support}

- **Dialogue**: Generated directly by audio-capable video models.
- **Narration**: Choose post-production dubbing or built-in TTS voiceover (with voice and speed controls) in **Project Settings**.
- **BGM / SFX / Foley / Songs**: Generate background music, sound effects, foley, and songs with lyrics directly in chat or on the canvas, and mix them with auto-ducking on the `Cut` multi-track timeline.

### Can I customize subtitles and alignment? {#subtitle-style}

Yes. Configure font, size, color, and position under **Project Settings → Subtitle Style**, with ASR-based subtitle timing alignment included in MP4 and Jianying exports.

## Creative Canvas {#creative-canvas}

### How does Creative Canvas relate to projects? {#canvas-vs-project}

Creative Canvas is built directly into every project's **Canvas** tab, sharing the same source files, assets, and unified Zai conversation. Use it for free-form image/video/audio iteration, collaboration, or building directly toward a finished cut. See [Creative Canvas](./canvas.md).

### Does Zai on the canvas spend money automatically? {#canvas-approval}

It always respects your **Settings → Execution Permissions** mode:

- **Always ask**: Confirms before every billable generation or sensitive action;
- **Auto (default)**: When balance is sufficient, auto-runs small image/audio calls up to $0.50 and single videos up to $0.10 in a rolling 24-hour window, while asking for larger or batch jobs;
- **Full speed**: Auto-runs within your custom 24-hour budget cap.

Irreversible actions (deleting nodes, clearing the canvas) always confirm; manual clicks on node generate buttons are not gated by agent permission tiers.

### Can I share or back up a canvas? {#canvas-share-export}

- Supports live multiplayer collaboration, frame comments, Team Shared Wallets, and role-based or single-use invite links;
- **Share** creates a revocable public read-only link requiring no login;
- Export/import canvas ZIPs and restore named snapshots via **Version History**.

## Billing, data, and exports {#cost-data-export}

### Where can I check my balance and spending? {#view-and-control-cost}

Open **Billing & Balance** from the bottom-left account menu on any page to see available balance, reserved spend, itemized charges, and top-up options. Daily and referral rewards live under **Rewards**.

### What can I export? {#project-zip-vs-full-backup}

- **Final MP4**: Export an episode or full video from any `Cut` (with multi-track audio, transitions, and subtitles);
- **Jianying project bundle**: Editable bundle containing video clips, multi-track audio, and aligned subtitles;
- **Project archive (ZIP)**: Export the full project (assets, canvas, and source files) from **Project Settings**;
- **Individual media**: Download original image, video, and audio files directly.

### What if clips are missing when I export a Cut? {#project-export-missing-clips}

`Cut` export never silently drops clips — it lists every missing clip explicitly so you can generate them first or explicitly confirm exporting only the completed clips.

### Are there native desktop and mobile apps? {#mobile-app-support}

Yes. Alongside Web, ZaiDrama offers native apps for **macOS (Universal DMG)**, **Windows (64-bit / Microsoft Store)**, **iOS (App Store)**, and **Android (APK)**.

### Can I use exported works commercially? Is ZaiDrama open source? {#commercial-use}

Usage rights for works you lawfully create and export in ZaiDrama are governed by the platform Terms of Service. The ZaiDrama platform itself is proprietary, closed-source software. For enterprise inquiries, contact support via **Help & Feedback**, or integrate via [MCP](./mcp.md) and the [Developer API](../api/quickstart.md).

## Quality and cost best practices {#quality-and-cost-best-practices}

1. Validate style on a few clips or asset sheets first before bulk video production.
2. Register character wardrobe variants under the same `group` and reference them via `@[key]`.
3. Pass only the assets needed for each clip to avoid diluting visual constraints.
4. Use targeted retakes for single-clip adjustments rather than rerunning an entire episode.
5. Check **Billing & Balance** and upfront quotes to stay within budget.
