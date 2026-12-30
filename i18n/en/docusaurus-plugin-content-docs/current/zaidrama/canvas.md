---
id: canvas
title: Creative Canvas
description: "ZaiDrama's built-in project Creative Canvas: node-based image, video, audio, and text generation, unified Project Zai, version history, real-time collaboration, and read-only sharing."
sidebar_position: 3
update_docs: engine-b
---

# Creative Canvas {#canvas}

The Creative Canvas is an infinite node-based canvas built into every ZaiDrama project. Arrange references, generate images, videos, audio, and text directly on nodes, chain outputs into downstream nodes, or collaborate with Zai right on the canvas — whether you are exploring visual styles, crafting standalone shots, or building assets for a full production.

## 1. Canvas and projects {#canvas-and-projects}

- **Built into every project**: Every project opens with a **Canvas** tab in the workbench, sharing the same source files, assets, and project context — no separate standalone canvas silo to juggle.
- **Unified Zai thread**: The Zai panel on the canvas is the same Project Zai conversation and runtime, preserving full context as you switch between chat, canvas, and timeline.
- **Unified video & asset pipeline**: Canvas video nodes run through the same `ClipOrder` production pipeline as series clips, and any canvas visual or audio can be saved to the global asset library for cross-project reuse.

## 2. Managing, importing, and exporting {#manage-canvases}

Search, switch, and organize all canvases from your project list. From the canvas top bar you can:

- Import or export canvas ZIP packages (unrecognized ZIPs still import their media files);
- Monitor auto-save status ("Saved / Saving… / Unsaved") with conflict detection across concurrent windows;
- Open **Version History** to preview, name, restore, or fork snapshots.

## 3. Nodes and connections {#nodes}

The toolbar includes:

- **Select / Hand**: Select nodes or pan the canvas;
- **Add nodes**: Text, image, video, and audio nodes, with grouping support;
- **Upload files**: PNG, JPG, WEBP, MP4, WEBM, MP3, WAV (images ≤ 20 MB, videos ≤ 200 MB, audio ≤ 30 MB);
- **Use existing media**: Pick from project media or the global asset library;
- **Presets**: One-click node setups such as script generator or character turnaround sheets;
- **Canvas settings**: Default aspect ratio, resolution, background style, and Clear Canvas.

Edges define upstream-to-downstream inputs: connecting an image node to a video node feeds it as a start frame or reference asset. The left sidebar provides **Canvas**, **Asset Library**, and **Prompts** tabs.

## 4. Generating on nodes {#generate}

Select any node to open its generation panel:

| Type | Controls & Capabilities |
| --- | --- |
| Image | Model, resolution, count, aspect ratio ("Auto" matches the first reference image), and style |
| Video | Text-to-video, start frame, start/end frames, and multi-reference (multiple reference images, plus reference video/audio on supported models); use `@` to assign asset roles; tune resolution, duration, and audio toggle per model capabilities |
| Audio | Unified generation for voiceover (TTS), BGM, SFX, foley, and songs with lyrics — with inline playback and fullscreen Audio Lightbox lyrics view |
| Text | Writing instructions referencing connected text or image nodes |

Once generated, floating node actions let you continue with **Generate Video**, **Generate Image**, **Voiceover**, or **Continue Next Shot**.

Image and video nodes also include prompt reverse-engineering, crop, split, upscale, inpainting (mask edit), multi-angle generation, video frame capture (first / current / last frame), and save-to-library tools. Crop, split, and upscale run locally at no cost.

Available models depend on the platform's active catalog — see [Models & Capabilities](./models.md).

## 5. Zai on the canvas {#canvas-zai}

The floating Zai panel on the canvas stays synced with your project thread:

- **Scope**: Operates on selected nodes when a selection is active, or the entire canvas otherwise;
- **Multimodal awareness**: Inspects image, video, and audio nodes as well as project documents;
- **Web search**: Searches live information when needed and cites references;
- **Memo**: A persistent top memo read on every turn, editable by both you and Zai;
- **Undo turn**: Revert all canvas structure changes Zai made in a turn with one click.

### 5.1 Generation confirmation {#approval}

Whenever Zai triggers billable generation requiring approval, a confirmation card displays the estimated USD cost and parameters before charging (with a direct **Top Up** button if balance is low). Manage thresholds under **Settings → Execution Permissions**:

- **Always ask**: Require confirmation before every billable or sensitive action.
- **Auto (default)**: When balance is sufficient, small image/audio calls up to $0.50 and single videos up to $0.10 within a rolling 24-hour window run automatically; larger jobs, batches, retries, locked-model overrides, and unapproved uncensored models still ask first.
- **Full speed**: Auto-run image, video, and audio generation within your custom rolling 24-hour budget cap; actions above the cap or sensitive actions still confirm.
- Irreversible actions (deleting nodes, clearing the canvas) always ask for confirmation. Manual clicks on node generate buttons are not gated by agent permission tiers.

## 6. Version history {#history}

Open **Version History** in the top bar to preview, name, or restore snapshots:

- Snapshots are saved automatically during editing and before deletions, restores, or Zai edits;
- Named snapshots are kept permanently;
- Restore in place or save as a new canvas copy.

## 7. Collaboration, team workspaces, and sharing {#share}

Creative Canvas supports both **real-time multiplayer collaboration** and **public read-only sharing** with separate permissions:

- **Live collaboration & frame comments**: Multiple collaborators edit nodes and edges together in real time and leave pinned or frame-accurate comments; each collaborator keeps an isolated personal Zai conversation context.
- **Team workspaces & shared wallets**: Organize team canvases in a Team Workspace with an optional **Team Shared Wallet** and per-member spending allowances (or pay from individual wallets).
- **Role-based & one-time invites**: Generate editor/viewer invite links or single-use invite links.
- **Public read-only links**: Create a view-only link under **Share** requiring no sign-in, revocable at any time.
