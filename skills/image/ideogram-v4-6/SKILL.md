---
name: ideogram-4-6-prompts
description: Generate optimized prompts, structured JSON prompts and API payloads for Ideogram 4.6 — Ideogram's native-4K image generation and editing model (released Nov 19, 2026; v2 endpoints generate/ideogram-4-6, precise-edit/ideogram-4-6, remix/ideogram-4-6). Use whenever a user mentions Ideogram 4.6, ideogram-4-6, ideogram:4.6, Ideogram 4K, or wants native 4K stills, accurate typography and posters, JSON layouts with bounding boxes and exact hex colours, product shots, transparent assets, up-to-5-image reference edits, character consistency across scenes, masked Precise Edits on large images, or storyboard keyframes from Ideogram — in the Ideogram app, the API, ComfyUI, Runware or other hosts. Also use when migrating from Ideogram 4.5, 4.0 or 3.0, since 4.6 adds auto_2k/auto_4k sizes, 4K pricing, a Medium default and source-size edit billing. Do not guess Ideogram 4.6 syntax from general knowledge, from Midjourney-style flags, or from Ideogram 4.5 limits.
---

# Ideogram 4.6 — Prompt Generation Skill

Ideogram 4.6 is a **still-image** model that generates **natively at 2K or 4K** (no upscaling) and edits. One Generate endpoint does text-to-image *and* reference-guided editing (up to 5 images; the first is edited); **Precise Edit** copies every pixel the edit doesn't touch and keeps the source size; **Remix** follows a source image by weight. Prompts are plain sentences or Ideogram's structured **JSON** format (same as 4.0/4.5). No duration, FPS, motion or camera-path controls exist.

Ideogram reports 4.6 beats 4.5 most on character consistency, exact colour and product detail (vendor-run evaluation).

## The Four Rules That Override Everything

1. **Settings never go in the prompt.** `--ar`, `--style`, `::1`, `(word:1.4)` are read as words and may be rendered. Size, quality, seed, count, background and Magic Prompt are app controls or API fields. (Naming the *format* — "a website hero banner", "a vertical story graphic" — is content and helps composition.)
2. **Say what you want, not what you don't.** No negative-prompt field. "an empty platform at dawn" beats "a platform, no people".
3. **Main idea and exact text first.** Earlier words weigh more. Quote every string that must appear.
4. **Judge at the tier and size you'll ship.** Each quality tier composes the image anew, and 4K detail is generated, not upscaled — a Low 2K draft is a preview of the idea, not of the final layout.

## Decide the Operation First

| User wants | Use | Prompt shape |
|---|---|---|
| New image from text | Generate, no images | Descriptive sentences (layers below) or JSON |
| Final delivery at print / large-screen size | Generate `size: auto_4k` or exact ≤16.7 MP | Same prompt; render the final at the size it ships |
| Exact layout, several text blocks, brand hex colours | Generate + JSON, Magic Prompt off | JSON schema (below) |
| Transparent sticker / logo / product cut-out | Generate, `background: transparent`, save PNG/WEBP | Describe the object only |
| Same character or product in a new scene | Generate with references (portrait/product first) | New scene + **keep clause by category** |
| New composition from references (angle, scene) | Generate with `images` (first = edited) | Edit instruction; each reference's job named |
| Change one thing, keep the rest pixel-identical | **Precise Edit** (+ mask for tight areas) | `Change X to Y. Keep [list] exactly the same.` |
| Re-imagine an image, controlling closeness | Remix (`image_weight` 1–100, `size` source / source_4k) | Edit instruction; no Magic Prompt |
| New location behind the same people | Not on 4.6 — use Ideogram 4.5 Replace Background | — |
| Duration / motion / pan | Not this model | Make a keyframe; animate in a video model |

## Plain-Language Prompt Order

| # | Layer | Example |
|---|---|---|
| 1 | Format / image type + main subject | "A website hero photograph of a ceramic pour-over kettle" |
| 2 | Exact text (if any), quoted, early | `with the headline "SLOW MORNINGS" in the upper-left in cream serif capitals` |
| 3 | Action / placement | "The kettle sits on the right third, spout facing left" |
| 4 | Setting + spatial relationships + empty space | "a pale oak counter; the left half is clean, softly lit wall for copy" |
| 5 | Framing + viewpoint + lens look | "eye-level three-quarter view, 85mm look, shallow depth of field" |
| 6 | Lighting | source, direction, colour temperature |
| 7 | Medium, palette, mood | "editorial product photography, muted sage and cream, calm" |

Sentences, not tag piles. Say where the subject sits **and what the empty space looks like**. Only describe what's in frame (lower-body details pull a portrait to full length). 4.6 follows long, specific prompts closely — but every added word must resolve a real decision.

**Length:** 1–10,000 characters. 30–80 words for exploration, 80–200 for a finished brief; past that, use JSON. Long JSON can lose its *last* elements — important ones first.

## Reference Prompts

**Character / product consistency** (Ideogram + Runware guidance):
```
[New scene: location, action, outfit change, lighting, lens].
Keep her face, her hair, her glasses and her earring identical to image 1.
```
- Put the clean portrait (head and shoulders, even light, plain backdrop) or product shot **first**.
- **Don't re-describe the person** — the reference carries it. Spend the words on the new scene.
- Name small features in the keep clause (glasses, earrings, a logo patch) so the model looks for them.
- Outfits carry over unless changed: say whether a new piece goes **over** ("over her shirt") or **instead of** the original.
- Two characters: portrait 2 as image 2, separate action and separate keep clause each.
- Illustrated mascot: one forward-facing sheet on white; end with "in the exact flat style and palette of image 1".

**Edits:**
```
Change [specific element] to [result].
Keep [face / shape / position / lighting / framing — named] unchanged.
Keep everything else exactly the same.
```
With references the prompt becomes an edit instruction — Magic Prompt hides in the app, and the API converts it to a structured edit prompt in every mode (Runware rejects `magicPrompt` with references outright). App: insert real `@` pills; ComfyUI: `@Image1`; API/Runware: "image 1" / "the second image".

## JSON Prompt (shared 4.0 / 4.5 / 4.6 format)

```json
{
  "high_level_description": "One or two sentences summing up the whole image.",
  "style_description": {
    "aesthetics": "...", "lighting": "...", "medium": "photograph",
    "photo": "85mm look, shallow depth of field",
    "color_palette": ["#1F3A2E", "#F2E8D5"]
  },
  "compositional_deconstruction": {
    "background": "...",
    "elements": [
      {"type": "text", "bbox": [60, 60, 200, 520], "text": "SLOW MORNINGS",
       "desc": "Cream serif capitals, upper-left.", "color_palette": ["#F2E8D5"]},
      {"type": "obj", "bbox": [300, 560, 900, 960], "desc": "...", "color_palette": ["#1F3A2E"]}
    ]
  }
}
```
- Required: `high_level_description`, `compositional_deconstruction.background`, `.elements`. Missing one → treated as plain text.
- `bbox` = **`[y_min, x_min, y_max, x_max]`**, 0–1000, origin top-left — vertical first, not pixels. Optional.
- `photo` **or** `art_style`, never both. Palettes: global ≤16, per element ≤5, `#RRGGBB`.
- App: pick 4.6 explicitly, paste without code fences, Magic Prompt off. Valid JSON skips Magic Prompt unless forced `on`.
- Hex palettes are where 4.6's exact-colour gain shows — but they still guide rather than lock; check brand colours in the output.

## Magic Prompt

`auto`/`on` for one-line exploration (it decides what you left open). **Off for a finished brief**, exact copy, hand-written JSON and A/B tests — on a long prompt it mostly adds its own details. Off still converts prose into structured form. Seed alone can't reproduce a text-to-image run when Magic Prompt rewrites it: save the effective prompt (`data[].prompt`, ComfyUI `final_prompt`) and resend it with Magic Prompt off + same seed + same size + same quality.

## Output Format (always two parts)

1. **Prompt** — in a code block; prompt text (or JSON) only.
2. **Suggested settings** — one line, e.g.
   `Ideogram 4.6 · Generate · size auto_4k (final) / auto_2k + quality low (drafts) · quality high · magic_prompt off · background opaque · seed 4521 · num_images 2`
   Edits: `Precise Edit · image: approved.png · mask: label-mask.png · context_window auto · quality medium`.
   API users get the request from [parameters.md](parameters.md). Never include an API key.

## Things That Will Break the Request (or the budget)

- `size: source` with no images (rejected); `auto_4k` with `quality: very_low` (unavailable); any `size` with a mask.
- Exact sizes that aren't multiples of 32, are under 256 px, exceed 8,192 px on a side, exceed 16,777,216 px total or 6:1 — and at `very_low`, over 4,194,304 px or 4,608 px a side.
- 4.5 habits: assuming text-only custom sizes are rejected (4.6 accepts them), Low as the app default (4.6 is Medium everywhere), or 2K-capped Precise Edits.
- More than 5 images on Generate (1 edited + 3 with a mask); more than 4 references on Precise Edit or Remix (3 with a mask on Precise Edit).
- Precise Edit whole-image on a large source (`none`, or `auto` without mask) → capped at 16.7 MP; 8192² returns 4096². Mask + `auto`, or an explicit region, keeps full size.
- **Precise Edit billing follows the source:** any source over 2048×2048 bills at the 4K edit price (except `very_low`), even with a small context window — High on a 4K+ source is $0.60 per image. Draft edits at Low/Medium.
- `image_weight` on Remix with a different-aspect `size` → 400.
- Expecting Replace Background, animation, duration or a timed camera move on 4.6.

## Iteration Workflow

1. Explore: one sentence, `auto_2k`, `very_low` or `low`, Magic Prompt on, a few images — to check items and wording only.
2. Direct: add one detail per run with model, size, quality and seed fixed; move to JSON when layout drifts.
3. Lock size and quality **at delivery values** before judging composition; render the final at the size it ships (4K is re-generated, not enlarged).
4. Correct by editing, not rerolling: Precise Edit + mask for local fixes (multi-turn: each result becomes the next source); reference Generate only when the angle or scene changes.
5. Text: revise wording and surrounding design in separate passes; check spelling and placement in the final.
6. Archive: effective prompt, seed, size, quality, references in order, mask, accepted output.

## Reference Files

- **[parameters.md](parameters.md)** — Generate, Precise Edit and Remix for 4.6 with every field, default and limit; size and auto_2k/auto_4k rules; very_low caps; context windows; app settings; full 2K/4K price table and billing rules; 4.5/4.0/3.0 → 4.6 migration; curl examples.
- **[best-practices.md](best-practices.md)** — format-first prompting, typography, composition and empty space, negation, Magic Prompt, JSON and exact colour, editing discipline, 4K and tier strategy, transparency, common-failures table.
- **[continuity-and-references.md](continuity-and-references.md)** — reference roles per surface, character and product consistency with keep clauses, two-character scenes, mascots, style consistency, multi-turn editing, storyboard workflow, keyframe handoff to video models.
- **[examples.md](examples.md)** — 11 annotated prompts: exploration, hero banner with copy space, character portrait, 4K environment, frozen action, JSON poster with exact hex colours, transparent asset, character in a new scene, two-character scene, Precise Edit on an 8K product shot, and Remix.
