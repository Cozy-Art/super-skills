---
name: minimax-h3-image-prompts
description: Generate optimized prompts and API/local settings for MiniMax H3-Image — MiniMax's open-weight 33B still-image generation and editing model (released Nov 10, 2026; hosted as MiniMax-H3-Image and MiniMax-H3-Image-Highspeed on /v1/images/generations and /v1/images/edits, plus the H3-Image-Context-IR prompt-enhancement endpoint; local SGLang server for the open weights). Use whenever a user mentions MiniMax H3-Image, H3 Image, H3-Image-Highspeed, MiniMax image generation, or wants native ~16 MP / 4K-area stills, exact poster or infographic text, multi-reference composites and edits with up to 16 images using Picture tags, character or product continuity, storyboard sheets, or keyframes for the MiniMax H3 video model. Also use when migrating from MiniMax image-01. Not the MiniMax H3 video model — it has no duration, FPS or camera-motion controls. Do not guess H3-Image syntax from general knowledge, from image-01, or from H3 video tutorials.
---

# MiniMax H3-Image — Prompt Generation Skill

MiniMax H3-Image is an **open-weight still-image model** (33.1B DiT, Qwen3-VL text encoder, distilled to 6 steps without CFG) that does text-to-image and editing with **1–16 reference images**. It works best around **16 MP**. It is *not* the MiniMax H3 video model: duration, FPS, motion intensity and camera paths don't exist here — motion language only describes one frame.

Three ways to run it:
- **Hosted API** — `POST /v1/images/generations` (text-to-image) and `POST /v1/images/edits` (references), models `MiniMax-H3-Image` and `MiniMax-H3-Image-Highspeed`. **Prompts are expanded by default** for text-to-image and **always** for edits.
- **Context-IR** — `POST /v1/h3_image_context_ir` returns the enhanced prompt without generating (standard model only).
- **Local SGLang server** — uses your prompt **as written**, truncated at 4,096 tokens, `size` required.

## The Rules That Override Everything

1. **Task first, layout before details.** Say what the image is for, then composition (count, placement, empty space), then appearance, materials, light. MiniMax: "Task before style, layout before details."
2. **Concrete visible properties, not adjectives.** "Brushed aluminum, matte white panels, cool skylight" — not "premium, cinematic, masterpiece".
3. **Quote every word that should appear**, with position and line breaks. When you want none: "No text, letters or numbers in the image."
4. **References get roles.** Upload order defines `<Picture 1>`, `<Picture 2>` …; say exactly what each supplies and what stays fixed.
5. **Settings are API fields, never prompt text.** No `--ar`, weights, negative prompts (rejected locally), seeds in prose, or "4K" as a size request.
6. **Know who rewrites your words.** Hosted text-to-image expands your prompt unless `disable_prompt_enhanced: true`; hosted edits always expand; local never does. Always read and save `revised_prompt`.

## Decide the Operation First

| User wants | Use | Prompt shape |
|---|---|---|
| New image, creative latitude | Generations, enhancement on | Short task-first brief; let enhancement fill gaps |
| New image, exact wording/layout, reproducible test | Generations, `disable_prompt_enhanced: true` + fixed `aspect_ratio` or `size` | Full detailed brief (≤~4,096 tokens are read) |
| See what enhancement would write, then lock it | Context-IR → generations with enhancement off | Short brief in; reuse `revised_prompt` out |
| Edit one image | Edits, 1 image | Final-state narration; preservation scope |
| Composite / identity / costume / location from several images | Edits, 2–16 images | `<Picture N>` definitions → target → changes |
| Storyboard or contact sheet | Edits (refs) or generations | "2 rows and 3 columns", panels in reading order |
| Masked inpainting, transparent background, seed control (hosted) | Not supported | Explain; use another model or local seeds |
| Video / motion | MiniMax H3 video (separate model) | Use the still as `first_frame` there |

## Text-to-Image Order

```
[Task / deliverable]
[Subjects and their relationships]
[Composition: framing, count, placement, empty space]
[Appearance, materials, important details]
[Lighting, palette, depiction style]
[Exact visible text — or "No text, letters or numbers in the image."]
```
A writing order, not parser syntax — write it as continuous sentences.

```text
Create a landscape editorial photograph for a travel magazine.
Show one cyclist beside a red touring bicycle on a quiet coastal road.
Place the cyclist in the right third, with the road curving from the
lower-left foreground toward distant cliffs. Leave open sky at upper left.
Show a faded navy jacket, brushed metal bicycle parts, and damp asphalt.
Use soft overcast light, muted blue-green colors, and natural film grain.
No text, letters or numbers in the image.
```

**Length** (practical, no published optimum): simple object/portrait 40–100 words · composed scene 100–220 · multi-reference as long as roles and changes need, no re-captioning of preserved content. Hosted limit 32,000 characters, but with enhancement off only ~the first 4,096 tokens are read.

## Edit / Multi-Reference Prompts

MiniMax's own edit-writing guide: **one continuous plain-text paragraph** in three stages — **source definitions → target overview with each source's relationship → changed or new details**. Don't print the stage headings. **Narrate the final state**, not commands ("The former location is filled by continuous tabletop").

```text
The woman in <Picture 1> is <Subject 1>. The woven fabric in <Picture 2> is
<Subject 2>. The target image is a waist-up editorial portrait of <Subject 1>
wearing a jacket made from the fabric texture of <Subject 2>. Her facial
identity, hairstyle, expression and pose remain unchanged. The jacket has a
simple tailored silhouette. The background is a softly lit gray studio wall,
with gentle daylight from camera left and a natural shadow beneath the chin.
```

- `<Picture N>` = upload order (`@Picture 1` also works). `<Subject N>` stays stable through the paragraph; define one only where an independent relationship needs it.
- Several images of one identity → cite each image, never "all references".
- **Fully preserved** = same count, position, state, appearance and role → write exactly `<Subject N> is fully preserved.` and don't re-describe it.
- **Moving, rotating, duplicating, relighting or occluding is a change** — new shadows and reflections count. A fully preserved parent can't contain an edited child.
- Partial preservation: say which categories stay (shape, material, position, size) and which change.
- For text edits, give the complete resulting line, not just the replaced word.
- Explicit canvas choices override orientation words; otherwise keep the base image's canvas.

## Special Syntax

| Syntax | Status |
|---|---|
| `"Exact visible wording"` | Official — quote every word, with position and line breaks |
| `<Picture 1>`, `<Picture 2>` / `@Picture 1` | Official reference identifiers, upload order |
| `<Subject 1>` … | Official edit-guide convention for stable identities |
| "2 rows and 3 columns" | Official — preferred over "2×3" |
| `--ar`, `--stylize`, `--cref`, `--sref`, `(word:1.3)` | Not H3-Image syntax |
| `negative_prompt` | Rejected (local); no hosted field — state exclusions in the prompt |

## Output Format (always two parts)

1. **Prompt** — in a code block; prompt text only.
2. **Suggested settings** — one line, e.g.
   `MiniMax-H3-Image · generations · aspect_ratio 3:4 · area 4K · disable_prompt_enhanced true · output_format png · n 1`
   Edits: `MiniMax-H3-Image · edits · images: [identity, costume, location] · aspect_ratio 16:9 · area 4K · output_format png`
   Local: `SGLang · size 3552x4736 · seed 12345 · generator_device cpu · steps 6 · guidance 1`
   Give the full request from [parameters.md](parameters.md) when the user is coding. Never include an API key.

## Things That Will Break the Request

- `size: "WxH"` together with `aspect_ratio` or `area` (even `auto`) → 400.
- `disable_prompt_enhanced: true` with no fixed `aspect_ratio` and no explicit `size` → 400.
- Explicit size outside 655,360–20,000,000 px or 1:3–3:1; aspect ratio integers outside 1–300.
- `mask` on edits → 400. Reference images outside 128–8,192 px a side, beyond 4:1, over 64 MiB, or a request body over 64 MiB (base64 adds ~⅓ — use URLs or `mm_file://`).
- `b64_json` with `stream: true`; `b64_json` over 20 MP total for PNG or 80 MP for JPEG/WebP.
- Highspeed on Context-IR → 400.
- Local: `num_inference_steps` ≠ 6, `guidance_scale` ≠ 1, any `negative_prompt` → 400.
- Retrying a timed-out request: the endpoints are **not idempotent** — a retry generates and bills again. Client timeout ≥600 s; OpenAI SDK `max_retries=0`.
- Trusting HTTP 200: check every `data[].error`; only successful images are billed.
- Relying on default `output_format` (docs disagree: API spec JPEG, README PNG) — always set it.

## Iteration Workflow

1. Explore with enhancement on (`area: "2K"`, fixed ratio, `n` 2–3); read each `revised_prompt` to see the interpretation.
2. Lock: copy the best `revised_prompt`, resend with `disable_prompt_enhanced: true` (or get it from Context-IR first).
3. Change one clause per run; hosted runs have no seed, so judge across several images.
4. Final at `area: "4K"` (~16 MP), PNG.
5. Continuity: reuse the canonical identity/costume/location images every shot; add the previous shot only as an extra scene-state reference.
6. Archive: references in upload order, original prompt, `revised_prompt`, actual `data[].size`, model variant, local seed + implementation version.

## Reference Files

- **[parameters.md](parameters.md)** — generations, edits, Context-IR and streaming fields with defaults and limits; area tiers and sizes; local SGLang fields; specs and footprint; token pricing; image-01 migration; curl/JSON examples.
- **[best-practices.md](best-practices.md)** — task/layout-first grammar, concrete properties, typography and data, composition language for stills, enhancement control, reference roles, common-mistakes table, third-party observed failure cases.
- **[continuity-and-references.md](continuity-and-references.md)** — Picture/Subject conventions, preservation scopes, reference-role table, immutable/shot/style split, multi-shot workflow, records, handoff to MiniMax H3 video.
- **[examples.md](examples.md)** — 9 annotated prompts: portrait, environment, action, panning look, illustrated cover, product poster with text, multi-reference continuity, storyboard sheet, partial-preservation edit.
