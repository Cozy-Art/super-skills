---
name: seedream-5-5-prompts
description: Generate optimized prompts and API payloads for ByteDance Seedream 5.5 (Dola Seedream 5.5) — the still-image generation and editing model released Nov 9, 2026, on BytePlus ModelArk (dola-seedream-5-5-261028), Runware (bytedance:seedream@5.5) and other hosts. Use whenever a user mentions Seedream 5.5, Dola Seedream 5.5, dola-seedream-5-5, bytedance:seedream@5.5, or wants Seedream stills up to 8.3 MP (3840x2160), small and multilingual text, native transparent RGBA assets, multi-reference composites with up to 10 images, long multi-turn edit chains, layer decomposition into transparent PNG layers with text OCR, character continuity, or storyboard keyframes. Also use when migrating from Seedream 5.0 Pro, 5.0 Lite or 4.5, since 5.5 changes defaults (PNG, auto background), drops sequential and streaming output, and caps references at 10. Not the Seedance video model. Do not guess Seedream 5.5 syntax from older Seedream versions or general knowledge.
---

# Seedream 5.5 — Prompt Generation Skill

Seedream 5.5 is ByteDance's **still-image** generation and editing model (not Seedance video). One endpoint does text-to-image, single-image editing, multi-reference composition (≤10 images), native **RGBA** transparency, and — as a separate mode — **layer decomposition** of an image into a base plus up to 99 transparent PNG layers. Output tops out at 8,294,400 px (e.g. 3840×2160). No duration, FPS, motion, seed, CFG, steps or negative-prompt fields exist.

Where to run it:
- **BytePlus ModelArk** — `POST https://ark.ap-southeast.bytepluses.com/api/v3/images/generations`, `model: "dola-seedream-5-5-261028"` (first-party).
- **Runware** — `model: "bytedance:seedream@5.5"`, different field names (`positivePrompt`, `inputs.referenceImages`, `settings.*`).
- **Apps** (BytePlus Lumina, Luma, others) — their own controls; check each.

## The Rules That Override Everything

1. **Write a brief, in plain sentences:** deliverable → subject → setting and light → framing and lens → exact text → (for edits) what changes and what stays → short exclusions.
2. **Concrete, visible properties.** Materials and parts, light source and direction, placement — not "premium", "cinematic", "masterpiece".
3. **Quote every printed line** with its position, type style and colour; end with "no other text".
4. **References are numbered by array order** — "the speaker from image 1", "use image 2 as the setting". Pair each number with a noun and give each image one job.
5. **Settings are fields, with one Seedream-specific exception:** when you size by **tier** (`1K`/`1.5K`/`2K`), the model takes the aspect ratio **from the prompt** — so name the orientation in words ("a wide 16:9 banner", "a vertical portrait poster"). When you send exact `widthxheight`, the size field decides and orientation words are optional.
6. **Transparency is a setting, not a phrase:** `background: transparent` + PNG (or WEBP on Runware). JPEG can't be transparent.

## Decide the Operation First

| User wants | Inputs | Prompt shape |
|---|---|---|
| New image from text | none; tier or exact size | Brief (layers below) |
| Exact pixel slot (web, story, print) | exact `widthxheight` | Brief; size field controls shape |
| Transparent asset | `background: transparent`, PNG | Object only, padding, "no floor, no backdrop, no drop shadow" |
| Edit one image | that image | "Using image 1, change only X to Y. Keep A, B, C unchanged." |
| Composite / character / product in a scene | ≤10 references | One clause per image's job + placement + keep-by-category |
| Long edit chain | previous accepted output as input | One change per turn; RGB input + `background: opaque` |
| Split an image into editable layers | **layer decomposition**, 1 image | Optional: how to split; else the model plans it |
| Several related images in one call | Not on 5.5 (`sequential_image_generation` unsupported) | Separate requests |
| Motion / video | Not this model | Keyframe here → video model |

## Prompt Order

| # | Clause | Example |
|---|---|---|
| 1 | Deliverable + use (+ orientation if sizing by tier) | "A wide studio product photograph for a homeware listing" |
| 2 | Subject: materials, parts, one action | "one matte forest-green ceramic mug with a thick rounded handle" |
| 3 | Setting, placement, light source + direction | "centered on a warm grey seamless surface, soft window light from the left" |
| 4 | Framing, viewpoint, lens look, depth of field | "eye-level three-quarter view, 85mm look, subtle contact shadow" |
| 5 | Exact printed text (quoted, positioned) | `At the top, "THE LAST SIGNAL" in large cream condensed capitals` |
| 6 | Edits: change + keep list | "Change only the jacket to red wool. Keep the face, pose, crop and lighting unchanged." |
| 7 | Short exclusions | "No text, no logo, no extra objects." |

**Length:** under ~600 English words (≈300 Chinese characters) is ByteDance's guidance; Runware's hard cap is 10,000 characters. Simple asset 1–3 sentences · controlled scene 1–2 short paragraphs · complex composite: one paragraph each for roles, placement, light, preservation. Add detail to resolve a decision, not to sound impressive.

Prompts may be written in Chinese, English and (5.5 only) Russian, Arabic, Filipino, Thai, Turkish, Korean, Malay, Spanish, Portuguese, Indonesian, French, German, Vietnamese or Japanese.

## Reference Prompts

```text
Image 1 provides the lead character's identity, face, hair and olive flight jacket.
Image 2 provides the observatory architecture and coastline.
Image 3 provides only the screen-printed illustration style and palette.
Place the character from image 1 in the lower-right foreground, waist-up,
looking toward the observatory from image 2 in the middle distance.
Relight her with the cold blue-hour light of image 2 and add a soft contact shadow.
Keep her face, hair and jacket from image 1. Borrow no people or text from image 3.
```
- Name what survives by **category** ("the cut, colour and buttons of the coat from image 2") instead of re-describing it.
- Hand lighting to the setting image, and add a contact shadow so subjects sit in the scene.
- Products have no scale in a packshot — say "at a natural size relative to the others"; for sets, "each product exactly once".
- Mixed reference shapes leave the aspect open — send an explicit size.
- Reorder references → roles silently swap. Keep the array order fixed and nouns attached to numbers.

## Output Format (always two parts)

1. **Prompt** — in a code block; prompt text only.
2. **Suggested settings** — one line, e.g.
   `ModelArk · dola-seedream-5-5-261028 · size 2560x1440 · output_format png · watermark false · background opaque`
   `Runware · bytedance:seedream@5.5 · width 2048 · height 2048 · settings.background transparent · outputFormat PNG`
   Give the full request from [parameters.md](parameters.md) for coders. Never include an API key.

## Things That Will Break the Request

- Tier **and** exact size together (either platform) → error.
- Exact size outside 921,600–8,294,400 px or 1:16–16:1 (e.g. 4096×2304 is 9.4 MP — too big; 3840×2160 is the 16:9 ceiling).
- `background: transparent` with JPEG; any `background` with layer decomposition.
- More than 10 references (5.0 Lite/4.5 allowed 14).
- `sequential_image_generation` or `stream` on 5.5 (unsupported); `optimize_prompt_options.mode: "fast"` (5.5 is standard-only).
- Expecting a request seed, CFG, steps or a `negativePrompt` field — none exist; write exclusions in the prompt.
- Forgetting **ModelArk's default `watermark: true`** — a visible "AI generated" mark on every image.
- Runware `resolution: "3K"` without a reference image, or with width/height.
- Leaving ModelArk `url` results undownloaded (valid 24 hours).

## Iteration Workflow

1. Explore at `1K`/`1.5K`, one result, opaque.
2. Lock the brief; final at `2K` or an exact size up to 8.3 MP.
3. Edits: one change per turn, from the **last approved** image; RGB input + `background: opaque` for steadier chains. If drift appears, branch back — don't patch forward.
4. Character series: reuse canonical references every shot; keep identity block, change only the shot clause.
5. Text: proof at full size; finish critical typography in a design tool if needed.
6. Archive: model + host, prompt, references in order, size, background, output format, returned seed (informational only).

## Reference Files

- **[parameters.md](parameters.md)** — ModelArk and Runware fields side by side with defaults and limits; size tiers and exact-size examples; RGBA rules; layer decomposition; pricing; migration from 5.0 Pro / 5.0 Lite / 4.5; request examples.
- **[best-practices.md](best-practices.md)** — brief structure, concrete descriptors, composition and reserved space, typography and multilingual text, editing discipline, transparency, layer decomposition craft, common-mistakes table.
- **[continuity-and-references.md](continuity-and-references.md)** — reference roles and numbering, identity and style blocks, product ranges, multi-turn edit chains, multi-shot workflow, keyframe handoff to video models.
- **[examples.md](examples.md)** — 9 annotated prompts: product, character portrait, environment, action, tracking-shot look, transparent asset, multi-reference poster, multi-turn edit, layer decomposition.
