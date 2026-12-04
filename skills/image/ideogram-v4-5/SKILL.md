---
name: ideogram-4-5-prompts
description: Generate optimized prompts, structured JSON prompts and API payloads for Ideogram 4.5 — Ideogram's 2K image generation and reference-guided editing model (v2 endpoints generate/ideogram-4-5, precise-edit/ideogram-4-5, remix/ideogram-4-5, replace-background/ideogram-4-5). Use whenever a user mentions Ideogram 4.5, ideogram-4-5, ideogram:4.5, Ideogram Precise Edit, or wants accurate typography, posters, layouts with JSON bounding boxes and hex palettes, transparent assets, up-to-5-image reference edits and composites, character continuity, masked local edits that keep untouched pixels, or storyboard keyframes from Ideogram — in the Ideogram app, the API, ComfyUI, Runware or other hosts. Also use when migrating from Ideogram 3.0 or 4.0, since 4.5 drops negative prompts, style presets and rendering_speed and uses size + quality instead. Do not guess Ideogram 4.5 syntax from general knowledge, from Midjourney-style flags, or from Ideogram 4.6 (native 4K, different defaults).
---

# Ideogram 4.5 — Prompt Generation Skill

Ideogram 4.5 is a **still-image** model at native 1K/2K that both generates and edits. One Generate endpoint does text-to-image *and* reference-guided editing (up to 5 images, first one is edited); a separate **Precise Edit** endpoint copies every pixel the edit doesn't touch. Prompts are plain sentences or Ideogram's structured **JSON** format. No duration, FPS, motion or camera-path controls exist — camera language only describes the look of one frame.

Newer sibling: **Ideogram 4.6** (native 4K, Medium default everywhere). Same JSON format, different size/quality rules — don't mix the two.

## The Four Rules That Override Everything

1. **Settings never go in the prompt.** `--ar`, `--style`, `::1`, `(word:1.4)` are read as *words* and may be rendered. Aspect ratio, size, quality, seed, count and background are app controls or API fields.
2. **Say what you want, not what you don't.** 4.x has no negative-prompt field. "an empty street at dawn" beats "a street, no people". Negations name the thing and invite it in.
3. **Main idea and exact text first.** Earlier words weigh more. Quote every string that must appear: `the headline "MAKE ROOM"`.
4. **Pick the operation before writing.** Generate, Generate-with-references (redraws the whole frame), Precise Edit (keeps untouched pixels), Remix, or Replace Background each want a different prompt shape.

## Decide the Operation First

| User wants | Use | Prompt shape |
|---|---|---|
| New image from text | Generate, no images | Descriptive sentences (layers below) or JSON |
| Exact layout: several text blocks, placed objects, brand hex colours | Generate + JSON prompt, Magic Prompt off | JSON schema (below) |
| Transparent sticker/logo/product cut-out | Generate, `background: transparent`, save PNG/WEBP | Describe the object only; "isolated" subject, no scenery |
| New composition from references (new angle, new scene, same character/product) | Generate with `images` (first = edited/base, rest = references) | Edit instruction: what to make + what each image contributes |
| Change one thing, keep the rest pixel-identical (recolour, swap material, fix text, replace prop) | **Precise Edit** (+ mask for tight areas) | `Change X to Y. Keep [list] exactly the same.` |
| Re-imagine an image, controlling how closely it follows the source | Remix (`image_weight` 1–100) | Edit instruction; no Magic Prompt option |
| New location behind the same people | Replace Background (source + `background_reference`) | No prompt field — the reference photo is the instruction |
| Duration / motion / pan | Not this model | Make a keyframe here, animate in a video model |

## Plain-Language Prompt Order

| # | Layer | Example |
|---|---|---|
| 1 | Image type + main subject | "A head-and-shoulders cinematic photograph of a field cartographer" |
| 2 | Exact text (if any), quoted, early | `with the words "THE LAST SIGNAL" across the top in cream condensed capitals` |
| 3 | Action / placement | "She looks just past the camera" / "a brass key rests on the notebook" |
| 4 | Setting + spatial relationships | foreground / midground / background; left third, lower-right |
| 5 | Framing + viewpoint | close-up, full body, wide establishing; eye level, low angle, lens look |
| 6 | Lighting | source, direction, colour temperature |
| 7 | Medium, palette, mood | "screen-printed poster, muted sage and rust, quiet and uneasy" |

Sentences, not tag lists — sentences carry relationships. Replace "beautiful / cinematic / detailed" with what you'd actually see.

**Length:** no optimal word count is published. One sentence for exploration; 60–150 words for a directed frame; move to JSON instead of writing ever-longer prose. Hard limit 10,000 characters (long JSON can lose its *last* elements — put important ones first).

## Edit Prompt Shape (Generate-with-references and Precise Edit)

```
Change [specific existing element] to [desired result].
Keep [identity / shape / position / lighting / framing — named] unchanged.
Keep everything else exactly the same.
```
With references attached the prompt *becomes an edit instruction* (Magic Prompt hides; the API converts it to a structured edit prompt in every mode). Keep it short and name each reference's job. App: insert real `@` pills (labels like `@img_1`); ComfyUI: `@Image1`; Runware: "image 1". Never type a label that isn't bound.

## JSON Prompt (shared 4.0 / 4.5 / 4.6 format)

```json
{
  "high_level_description": "One or two sentences summing up the whole image.",
  "style_description": {
    "aesthetics": "...", "lighting": "...", "medium": "graphic design",
    "art_style": "...",
    "color_palette": ["#101B2D", "#E8DCC5"]
  },
  "compositional_deconstruction": {
    "background": "...",
    "elements": [
      {"type": "text", "bbox": [80, 80, 220, 920], "text": "THE LAST SIGNAL",
       "desc": "Large cream uppercase condensed sans-serif headline, centered.",
       "color_palette": ["#E8DCC5"]},
      {"type": "obj", "bbox": [420, 400, 790, 880], "desc": "..."}
    ]
  }
}
```
- Required: `high_level_description`, `compositional_deconstruction.background`, `compositional_deconstruction.elements`. Missing one → treated as plain text.
- `bbox` = **`[y_min, x_min, y_max, x_max]`**, 0–1000, origin top-left — **vertical first**, not pixels. Optional.
- `photo` (camera/lens) **or** `art_style` — never both.
- Palettes: global ≤16, per element ≤5, full `#RRGGBB` (write uppercase for portability).
- In the app: paste without code fences, pick 4.5 explicitly, Magic Prompt off. Valid JSON skips Magic Prompt unless it is forced `on` (then it rewrites your JSON).
- Boxes and hex values *guide*; they do not guarantee placement or exact brand colour.

## Magic Prompt

| Situation | Setting |
|---|---|
| Short exploratory idea | `auto` / on |
| Exact wording, capitalisation, hand-written JSON, A/B tests | `off` |
| References attached | n/a — always converted to a structured edit prompt |

`off` keeps your words but still converts prose into structured form. Seed alone can't reproduce a text-to-image run because the prompt is rewritten each time: save the *effective* prompt (ComfyUI `final_prompt`, API `data[].prompt`) and resend it with Magic Prompt off + same seed.

## Output Format (always two parts)

1. **Prompt** — in a code block; prompt text (or JSON) only.
2. **Suggested settings** — one line, e.g.
   `Ideogram 4.5 · Generate · 2:3 · 2K · quality medium · magic_prompt off · background opaque · seed 4521 · num_images 4`
   For edits add the endpoint, image order and mask: `Precise Edit · image: approved.png · mask: headline-mask.png · context_window auto · quality medium`.
   For API users give the curl/JSON body from [parameters.md](parameters.md). Never include an API key.

## Things That Will Break the Request

- `size: "source"` with no images (rejected); arbitrary custom sizes for text-only (presets only); any `size` with a mask (output follows image 1).
- `quality: "very_low"` on text-only Generate (needs source images on 4.5).
- 4.0 fields on 4.5: `rendering_speed` (`turbo`) and `resolution` — 4.5 uses `quality` and `size`.
- Mask not matching image 1's exact dimensions, or all-black / all-white. Black = edit, white = keep.
- More than 5 images on Generate (4 with a mask: 1 edited + 3); more than 4 references on Precise Edit (3 with a mask).
- Precise Edit on a large image with `context_window` none/auto-without-mask → whole-image edit capped at 4,194,304 px; an 8192² source returns at 2048². Use a mask + `auto`, or an explicit region, to keep full size.
- `image_weight` on Remix with a `size` of a different aspect ratio → 400.
- Expecting a JPEG to keep transparency (export PNG/WEBP).
- Expecting animation, duration or a timed camera move.

## Iteration Workflow

1. Explore: one sentence, 1K or Auto, low/medium quality, Magic Prompt on, 4 images.
2. Direct: add framing, placement, light — one detail per run, model + settings + seed fixed.
3. Lay out: switch to JSON when text blocks or objects keep drifting.
4. Lock: quality tier and size before judging the final layout (changing quality can change composition even at the same seed).
5. Correct: once it's mostly right, **edit, don't reroll** — Precise Edit with a mask for small fixes; regular reference edit only when framing or angle must change.
6. Chain edits from the last *approved* image; compare against the original references, not just the previous output.
7. Archive: effective prompt, seed, size, quality, references in order, mask, accepted output.

## Reference Files

- **[parameters.md](parameters.md)** — all four 4.5 endpoints with every field, default and limit; size rules; Precise Edit context windows; app settings; pricing; 4.0/3.0 → 4.5 migration; curl examples.
- **[best-practices.md](best-practices.md)** — typography, composition and framing, negation fixes, Magic Prompt control, JSON layout craft, editing discipline, transparency, common-failures table.
- **[continuity-and-references.md](continuity-and-references.md)** — reference roles, character packs, style consistency without 3.0 style refs, multi-shot storyboard workflow, reproducibility, keyframe handoff to video models.
- **[examples.md](examples.md)** — 10 annotated prompts from simple to complex, including JSON poster, Precise Edit, Remix and Replace Background.
