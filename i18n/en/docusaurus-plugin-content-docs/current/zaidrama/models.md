---
id: models
title: Models and Capabilities in ZaiDrama
description: "How ZaiDrama routes models by usage across image, video, audio, and text, plus capability boundaries, optional uncensored models, and troubleshooting."
sidebar_position: 4
update_docs: engine-b
---

# Models and Capabilities in ZaiDrama {#providers}

This page explains how ZaiDrama selects models by usage, how capability boundaries work, and how to handle generation issues. To call platform models directly from your own code, see the [API Quickstart](../api/quickstart.md).

You do not need third-party API keys to create in ZaiDrama. The platform routes every call by **usage** and lets you choose from active candidates in project settings and the canvas generation panel.

## 1. Model usages {#model-usages}

Every model call belongs to a defined usage:

| Category | Usage | Typical tasks |
| --- | --- | --- |
| Text | Simple / Complex (`text.simple` / `text.complex`) | Source analysis, production notes, per-episode drafting, canvas writing |
| Text | Project & Canvas Assistant (`text.project_agent`) | Unified Zai conversation and tool orchestration across project and canvas |
| Text | Multimodal Inspection & Review (`text.canvas_view` / `text.vision_review`) | Inspecting image, video, and audio nodes or reviewing outputs |
| Text | Web & Image Search (`text.web_search` / `text.image_search`) | Gathering live reference material |
| Image | Text-to-Image (`image.t2i`) | Character sheets, locations, props, start frames from text |
| Image | Image-to-Image (`image.i2i`) | Reference-guided generation, outfit variants, multi-angle, inpainting |
| Video | Frame-Guided Video (`video.i2v`) | Video driven by a start frame (or start/end frames) |
| Video | Multi-Reference Video (`video.r2v`) | Video driven by character, location, and prop/product references |
| Audio | Narration (`audio.narration`) | TTS voiceover synthesis and character voice samples |
| Audio | Music / SFX / Foley (`audio.bgm` / `audio.sfx` / `audio.foley`) | Background music, songs with lyrics, ambient SFX, and action foley |

With defaults enabled, the platform automatically chooses an available model that satisfies the request's constraints.

## 2. Where you can choose models {#user-model-selection}

| Location | Configurable options |
| --- | --- |
| Project Settings → Models & Parameters | Default image, video, and narration models, resolution, aspect ratio, voice, and speed |
| Creative Canvas → Node Generation Panel | Specific model and parameters for the current image, video, or audio generation |
| Account Generation Preferences | Default media models and execution permissions for new projects and canvases |

- Dropdowns show only models currently available for that usage.
- If a chosen model is temporarily unavailable, the UI notifies you clearly so you can switch back to the default route or pick another candidate.
- Zai's chat and internal analysis models are managed by the platform.

## 3. Capability boundaries {#capability-boundaries}

Capabilities are declared per model rather than guessed by provider. Controls shown in the generation panel reflect each model's exact capabilities:

- **Image**: Text-to-image, image-to-image (references & inpainting), supported resolutions, aspect ratios, and transparent backgrounds;
- **Video**: Text-to-video, start frame, end frame, multi-reference images (limits vary by model), reference video/audio, supported durations, resolutions, and aspect ratios;
- **Video audio track**: Some models toggle audio on/off, some always generate audio, and some are silent;
- **Audio**: TTS narration (voice and speed), BGM, SFX, foley, and songs with lyrics.

Requests that exceed a model's declared capabilities (such as passing an end frame to a model without end-frame support, or exceeding prompt limits) fail upfront before billing — never silently downgrading or truncating.

## 4. Optional uncensored models and content policy {#uncensored-models}

Standard models are used by default. Eligible verified 18+ adult accounts can contact online support to activate **Uncensored image and video models**, then pick a per-project or per-canvas policy:

| Policy | UI Label | Behavior |
| --- | --- | --- |
| `off` | Standard | Standard models only (default) |
| `on_demand` | On demand | Standard models first; switches to uncensored models only when needed |
| `prefer_uncensored` | Always | Prefers uncensored image and video models |

Billable generations under any policy still display an upfront quote and confirmation prompt before executing.

## 5. Credits and billing {#credits-and-usage}

Your available balance and itemized ledger live under **Billing & Balance** in the account menu. Every generation is billed in USD at `rate × usage` down to $0.0001 (minimum $0.0001).

For low-balance or billing questions, note the project name and timestamp and contact support via **Help & Feedback** rather than retrying repeatedly.

## 6. Troubleshooting {#troubleshooting}

### User side {#user-troubleshooting}

- **Model missing from dropdown**: Not offered for that usage or temporarily unavailable;
- **Selected model unavailable**: Switch back to the platform default route or select another available model;
- **Generation failed**: Inspect the failure reason in the chat receipt or clip timeline and retake only the affected clip;
- **Long queue wait**: Jobs are scheduled asynchronously — avoid duplicate submissions;
- **Insufficient balance**: Top up under **Billing & Balance** or directly from the confirmation card.
