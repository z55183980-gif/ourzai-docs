---
id: workflows
title: Creative Workflow
description: "How ZaiDrama goes from a request to a final cut: creative brief, shared assets and unified ClipOrders, transactional production runs, automatic checks, and confirmation points."
sidebar_position: 2
update_docs: engine-b
---

# Creative Workflow {#workflows}

Describe the result you want as the director. Zai helps turn it into a creative brief, shared assets, and `ClipOrder`s, then generates, checks, and selectively retakes clips after you approve the quote, delivering the finished video from a `Cut` assembly playlist. This page explains the process, the decisions that need your approval, and ways to keep the result consistent.

## 1. Overview {#overview}

```mermaid
flowchart TD
    A["Idea / novel / screenplay / product brief"] --> B["Creative brief (CreativeBrief)"]
    B --> C["Shared assets (characters & looks, locations, props, audio)"]
    C --> D["ProductionNotes (long-form as needed) & ClipOrders"]
    D --> E["Real USD quote & production confirmation"]
    E --> F["Transactional ClipRun: asset sheets → start/end frames (as needed) → clip videos"]
    F --> G["Automatic checks & review alerts"]
    G -->|Adjustments needed| H["Targeted retakes & version switching"]
    H --> G
    G --> I["Cut assembly export & delivery"]
```

- A project has a single Zai conversation that runs from discussing the plan all the way to the final cut. There are no separate "creation stage" and "production stage" assistants.
- Standalone videos, canvas videos, commercial spots, and multi-episode short dramas all run on the same unified `ClipOrder` pipeline; artifacts that are already usable are not generated again.
- The whole process is visible to you: what each step did, what it cost, and what it produced are all recorded in the conversation and the workspace.

## 2. From conversation to project {#conversation-to-project}

When you send your first message on the home page (optionally with images and novel / screenplay files), the platform creates the project and opens the project page. Creating a project has no separate fee; chatting with Zai to plan and generating images, video, and audio all draw from the same USD balance based on actual usage, while analyzing source text and discussing plans run directly without media confirmation cards.

If you provide a novel or screenplay, Zai extracts characters, locations, props, and episode pacing, and flags obvious gaps or contradictions that would confuse viewers so you can decide whether to adjust or film as written; minor polish does not block progress.

After a novel or screenplay is imported, Zai also recommends a project style based on the story — Photorealistic, 3D drama, or 2D drama. Photorealistic is the default; you can change it in project settings.

## 3. Content sources {#content-sources}

### 3.1 Novel {#source-novel}

Suited to novel adaptations, web-novel recap videos, and projects that need AI-assisted episode splitting. Long source texts first produce structured `ProductionNotes` — identifying characters and aliases, wardrobe looks, key locations and props, foreshadowing, and episode boundaries — cached by source SHA-256 with chunked resume support.

Recommendations:

- Do not launch production on an entire long novel the first time; validate the style with a single episode or a few clips first;
- Expand the production scope only after the character asset sheets are confirmed.

### 3.2 Finished screenplay {#source-screenplay}

Suited to projects that already have dialogue, narration, and scene descriptions and want to keep the original manuscript as intact as possible. The principles are:

- Keep dialogue and voiceover as close to verbatim as possible (with optional `must_exact` line verification);
- Base the characters on the author's cast list and screenplay;
- Supporting characters and extras with lines (for example "Guest A"), as well as unnamed people who appear repeatedly across clips, are registered as character assets; crowds that appear only once without lines are written only into the visual prompt and are not inflated into character assets;
- The focus is turning the script into executable `ClipOrder`s, not rewriting the story.

### 3.3 Product material {#source-product-material}

Suited to product-promotion shorts, product demos, and short brand videos. Prepare:

- Front, side, detail, and in-use images of the product;
- Core selling points, target audience, and claims that must not appear;
- Brand visual requirements, target duration, and publishing platform.

Product reference images are saved as shared `prop` assets in the project. Establish stable product reference images first, then generate scenario-based clips through `ClipOrder`s.

## 4. Creative brief and unified ClipOrders {#creative-plan}

Zai organizes your request into a creative brief, shared assets, `ClipOrder`s, and `Cut` playlists, and you can ask for changes at any time:

| Layer | Contents |
| --- | --- |
| Creative brief (`CreativeBrief`) | Intent, goals, audience, platform, duration, tone, source material, brand requirements, call to action, and hard constraints. Multiple intents can coexist rather than being mutually exclusive modes |
| Shared assets (`ClipAsset`) | Four fixed types: `character`, `location`, `prop` (including products), and `audio`, paired with optional project-wide visual style notes |
| Clip orders (`ClipOrder`) | The single source of truth for video generation: one timeline `prompt` referencing shared assets via `@[key]` placeholders, an execution `route`, optional `lines`, and `source_spans` |
| Assembly playlists (`Cut`) | Clip ordering, trims, and optional audio tracks; MP4, subtitle, and editable bundle exports always target a `cut_id` |

### 4.1 Characters and looks {#characters-and-looks}

A character can have one or more **looks**. Multiple outfits for the same character are registered as separate `character` assets linked by the same `group`:

- The primary look's asset sheet serves as the character's identity anchor; variant looks share the same `group` to preserve face and build consistency;
- Each `ClipOrder` explicitly references the exact look asset via `@[key]` in its prompt so wardrobe never drifts;
- Updating the primary look's asset sheet marks dependent variant sheets and referencing clips stale by content hash, and shows the affected scope first.

### 4.2 Source-to-prompt and long-form drafting {#segment-grammar}

Projects have no up-front "storytelling mode", "drama mode", or "ad mode". A single episode or video can freely combine dialogue performance, narration, product showcase, and montage clips:

- **Single timeline `prompt`**: Each `ClipOrder` holds one prompt body. Once all reference assets are ready, the compiler deterministically maps `@[key]` placeholders into the target model's native slot syntax — with **no default LLM rewrite** and **no silent truncation** (oversized prompts fail upfront during compilation/quoting). The prompt frozen on your confirmation card is the exact prompt sent to the video model;
- **`lines` and `source_spans`**: `lines` are used strictly for subtitle export, speech-duration estimation, and review verification — never concatenated into the video model prompt. `source_spans` record source-text character offsets so script edits only update affected clips while preserving your manually edited fields;
- **Per-episode drafting**: Long-form scripts are drafted episode by episode directly from the full episode source text, passing through bounded deterministic validation and a single independent semantic check before saving.

## 5. Clip execution routes {#video-production-routes}

Each `ClipOrder` derives its execution `route` automatically (`auto`) from its input slots or sets one explicitly. It is never a project-level switch, can be changed at any time, and different routes can be mixed within the same episode.

### 5.1 Start/end frame-guided (`frames`) {#storyboard-image-route}

Generates or uses an opening frame (and optional closing frame) first, then guides the video model from those frames.

- Composition and opening-frame continuity are the most controllable, and reviewing the start frame surfaces issues early;
- Suited to dialogue scenes, hero product framing, opening-frame control for long takes, and clips needing precise blocking.

### 5.2 Multi-reference guided (`references`) {#reference-video-route}

Passes shared `ClipAsset` images (character sheets, location images, prop or product photos) directly to a multi-reference video model without requiring a storyboard start frame.

- Fewer steps and a more direct anchor on character or product identity;
- Composition is less controllable than frame-guided generation;
- Relies on the model's multi-reference support; the allowed image count and types vary by model.

Suited to product showcases and clips where identity consistency comes first and composition requirements are modest.

### 5.3 Text-to-video (`t2v`) {#text-to-video-route}

Generates video directly from the clip's `prompt` without image slots — suited to atmospheric establishing shots, transitions, or scenes without fixed character/product appearances.

## 6. Audio and Cut polish {#voice-and-audio}

- **Dialogue**: Voices are generated directly by audio-capable video models.
- **Narration**: Choose post-production dubbing (default) or built-in TTS voiceover (with model, voice, and speed settings) in **Project Settings**.
- **BGM / SFX / Foley / Songs**: Generate background music, ambient SFX, action foley, and songs with lyrics directly in chat or on the canvas.
- **Cut polish**: `Cut` playlists support trims, transitions, multi-track audio mixing (with voice auto-ducking), and ASR-based subtitle alignment, carried through to both MP4 and Jianying bundle exports.

## 7. Starting and running production {#production-stages}

### 7.1 Real USD quote and production confirmation {#production-start}

Once the plan and `ClipOrder`s are ready, Zai requests live pricing and presents a real USD quote covering the clip count, video duration, asset sheets/frames, exact USD total, and current balance. After you approve it, a single database transaction records your grant, creates a `ClipRun`, enqueues tasks with DAG dependencies, and reserves per-task spend before production proceeds automatically.

You can start with only part of the work — for example "shoot episode 1 first", "only shoot the first two clips", or "generate asset sheets only first". The quote covers only that scope, and once it finishes you can ask Zai to continue with the rest.

### 7.2 Production runs, clips, and Cuts {#batches-and-episodes}

- A **production run (`ClipRun`)** is the unit of execution and control: each approved start creates a `ClipRun` whose prerequisite sheets and frames are orchestrated by a queue DAG. You can pause, resume, or cancel at any time — resuming continues remaining tasks without double-charging, and cancelling stops only unsubmitted tasks while releasing their spend reservations.
- A **clip order (`ClipOrder`)** is the smallest unit of production and retakes.
- A **Cut (`Cut`)** is the unit of assembly and delivery: episodes or complete videos are ordered in a `Cut`. Exporting MP4s, subtitles, and editable bundles always targets a `cut_id`; if any clip is missing, the platform lists the missing clips explicitly and asks for confirmation instead of silently dropping segments.

In the workspace, you can track progress across the script (including source-text comparison), assets, and clip timeline, switch take versions, and export episode videos.

## 8. Artifact status {#artifact-currency}

The platform determines artifact freshness strictly from **requirement hashes (`spec_hash`)** and **material content hashes (`materials`, including SHA-256 digests of reference images and upstream tail frames — never file modification times)**:

- **Ready (current)**: consistent with the current clip spec, reference materials, and selected take;
- **Stale**: the artifact can still be previewed and exported, but related prompts or reference assets have changed since it was generated;
- **Missing**: there is no usable artifact yet and it needs to be generated;
- **Blocked**: automatic checks failed or an unresolved blocker prevents use; the platform will not treat it as missing and automatically pay to regenerate it.

Starting production fills in only missing items by default; current and stale outputs are kept. After you edit prompts, character sheets, or the script, the interface flags affected stale clips; to refresh a clip, ask Zai to retake it in the conversation — the platform never auto-charges for retakes. Any output with a `Blocker` check failure is never treated as usable.

## 9. Automatic checks and targeted retakes {#checks-and-repair}

Whenever a media artifact is written, the platform runs zero-model objective checks. Each verdict is **passed**, **failed**, or **skipped** (for example, when no anchor image is declared); a skip is never passed off as a pass:

| Check | Level | Description |
| --- | --- | --- |
| Media integrity | Blocker | The container tracks or duration do not match the request |
| Black frames | Blocker | Fully black frames make up too large a share |
| Opening-frame anchor | Blocker | The video's first frame is essentially unrelated to the opening frame handed to the provider |
| Silence | Warning | Most of the audio is silent |

Only a definite failure at the Blocker level makes an artifact unusable. Asynchronous visual review runs separately as non-intrusive alerts without consuming video slots or triggering automatic paid retakes.

To adjust any clip you are not happy with, tell Zai which clip and what to change, or trigger a targeted retake ("Retake"). Every retake shows an explicit quote and summary first and produces a new take version you can compare and switch between on the clip timeline. Your selected version is protected by a monotonic sequence counter so in-flight older tasks never overwrite your choice.

## 10. Confirmation points {#review-gates}

Zai moves forward automatically by default and stops to ask for your confirmation in only two kinds of situations:

| Situation | Examples |
| --- | --- |
| Spending money or irreversibly consuming resources | Production quotes, targeted retake quotes, steps exceeding an approved grant, cancelling production |
| Overwriting work you have already done | Overwriting an existing source file, rewriting a brief or ClipOrder you edited by hand, replacing an existing visual style or asset definition |

Actions such as analyzing source text, organizing shared assets, drafting initial ClipOrders, and updating the title and synopsis run directly, and Zai tells you when they are done. Confirmation happens in place above the chat input, and any confirmation that spends money always shows the exact USD amount; if you send a new message while a confirmation card is showing, the old card is voided and Zai starts over with the new request.

## 11. Consistency practices {#consistency-practices}

### Characters {#consistency-characters}

- Keep age, hairstyle, build, and core clothing descriptions fixed;
- Give different main characters clearly distinguishable features;
- When the story needs a costume change, register a variant look asset under the same `group` and reference its `@[key]` explicitly in the `ClipOrder` prompt rather than describing ad-hoc wardrobe changes.

### Scenes {#consistency-scenes}

- Create shared `location` assets for important scenes, fixing the spatial layout and main furnishings;
- Within the same stretch of story, avoid frequent, unnecessary changes of lighting and time of day.

### Props and products {#consistency-props}

- Create shared `prop` assets for items that are key to the story;
- For products, prefer real photos from multiple angles;
- Do not let the model fill in important text, logos, or structure on its own;
- When you notice details drifting, run a targeted retake on the affected clip instead of trying to cover it up in later clips.

## 12. Keeping rework under control {#cost-control-practices}

- Shoot a few clips first to validate the style, then expand the scope;
- Generate asset sheets first (`images_only`) to confirm character and location looks before launching bulk video production;
- If a single clip has a problem, retake only that clip instead of restarting the whole episode;
- Select your preferred take version promptly on the timeline so there is no ambiguity when exporting.

## 13. Definition of done {#definition-of-done}

An episode or short video counts as done only when it meets at least the following conditions:

- The creative brief, source comparison, and `ClipOrder`s are confirmed;
- The main characters' asset sheets and looks are confirmed;
- No clip has a check failure at the Blocker level;
- Characters and products show no obvious identity drift, and clips flow naturally into one another;
- Narration and subtitles have been proofread;
- The final video exported from the `Cut` plays and downloads normally.
