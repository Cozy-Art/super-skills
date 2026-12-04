---
name: gpt-image-2-6-prompts
description: Generate optimized prompts and API requests for OpenAI GPT-Image 2.6 — gpt-image-2.6-flare (fast) and gpt-image-2.6-sunburst (detail and precise edits) on the Images API (/v1/images/generations, /v1/images/edits) and the Responses image tool. Use whenever a user mentions GPT-Image 2.6, GPT Image 2.6, Flare, Sunburst, gpt-image-2.6, or wants OpenAI stills up to 8.3 MP, exact text and layouts, the complexity planning control, transparent PNG/WebP, SVG vector output, short animated GIF loops, reference edits with up to 16 images, markup-guided edits, character continuity, or storyboard keyframes. Also use when migrating from GPT Image 2.5, 2 or 1.5, since 2.6 adds complexity, SVG and GIF and drops input_fidelity and reasoning summaries. Not a video model — no duration or camera-path fields. Do not guess GPT-Image 2.6 syntax from general knowledge, from DALL·E, or from Midjourney-style flags.
---

# GPT-Image 2.6 — Prompt Generation Skill

GPT-Image 2.6 is OpenAI's image generation and editing family:

- **`gpt-image-2.6-flare`** — faster; iteration and interactive work.
- **`gpt-image-2.6-sunburst`** — more detail, dense layouts, precise edits.

Both generate and edit stills, support transparent backgrounds, **SVG** output (generation only) and short **animated GIFs**. Not a video model: no audio, no MP4, no duration or camera-path parameters — camera motion in a GIF is a prompt instruction.

Two independent dials matter most: **`quality`** (rendering detail — texture, small lettering) and **`complexity`** (planning before rendering — layout, object relationships). Both models default to `complexity: high`.

## The Rules That Override Everything

1. **Settings are request fields, never prompt text.** No `--ar`, `--stylize`, `--seed`, CFG or `negative_prompt` — none exist. Size, quality, complexity, background and format are fields. (Naming the *use* — "a website hero", "a vertical story graphic" — is content.)
2. **Describe the visible result.** Deliverable, subject, composition, light, materials, exact text, constraints — not "masterpiece, 8K, award-winning".
3. **Quote every required word**, give its position, and ask for "no extra text". Check spelling afterwards.
4. **Edits: what changes, then what must stay.** One change per edit; a short explicit preservation list.
5. **Number every input image and give it a role** — "Image 1: identity; Image 2: wardrobe; Image 3: location".
6. **Continuity comes from reference images, not names or seeds.** There is no seed field.

## Decide the Operation First

| User wants | Endpoint · format | Prompt shape |
|---|---|---|
| New still | generations · png/jpeg/webp | Labeled brief (below) |
| Exact layout, diagram, dense text | generations · Sunburst · `quality: high`, `complexity: high` | Brief with TEXT and COMPOSITION blocks |
| Transparent asset | generations · png/webp · `background: transparent` | Object only; inspect alpha |
| Logo / icon / flat illustration as vector | generations · `output_format: svg` · `n: 1` | Simple shapes, few colours |
| Small looping animation | generations or edits · `output_format: gif` | One small motion, fixed or stated camera, return pose |
| Change one thing in an image | edits · `complexity: low` | Change sentence + preservation list |
| Same character / place in a new shot | edits · references 1–16 | REFERENCES roles + SHOT + PRESERVE |
| Circle/annotate the area to change | edits · `markup` PNG (first image only; not with `mask`) | What the marked change is + what stays |
| Pixel-identical regions | edit, then composite the approved area into the original | — |
| Video / audio | Not this model | Keyframe here → video model |

## Prompt Structure (labeled sections optional)

```text
DELIVERABLE:  what the image is for and what kind of artifact it is.
SUBJECT:      visible identity, clothing, pose, expression, interaction.
SCENE:        location, time, weather; foreground, middle ground, background.
COMPOSITION:  shot size, viewpoint, placement, scale, gaze, negative space.
LOOK:         medium, light direction, materials, palette, texture.
TEXT:         exact quoted copy, position, hierarchy, number of occurrences.
REFERENCES:   which input image controls identity, wardrobe, location, style.
CONSTRAINTS:  what must remain unchanged and what must not appear.
```
No headings are required — plain paragraphs and JSON-like descriptions work too; clarity matters more than format. Omit sections that don't apply.

**Length** (starting budgets, not limits): exploration 30–80 words · production keyframe 100–250 · multi-reference or layout-critical 200–400 · narrow edit: one change sentence + a short preservation list. Hard limit 32,000 characters.

**Shot description order:** shot size → camera height/angle → subject position → gaze/screen direction → foreground/background → focus → light → continuity constraints.

## Quality vs Complexity

| Task | Start with |
|---|---|
| Fast exploration | Flare · `quality: low`/`medium` |
| Final cinematic keyframe | Sunburst · `quality: high` · default complexity |
| Dense diagram, infographic, exact layout | Sunburst · `quality: high` · `complexity: high` |
| Single-object recolour / targeted edit | `complexity: low` — check surroundings stayed intact |
| Small lettering | `quality: medium` or higher |
| Maximum texture detail | `quality: xhigh` / `max` — only when it shows |

Tune one dial at a time. Higher complexity can add latency and unwanted changes; when the prompt already fixes layout, text and style it may make little visible difference. Complexity has no separate fee.

## GIF Prompts

```text
A small amber signal beacon on a dark control-room desk, blurred round window behind.
Make a short looping GIF. The camera slides very slightly to the right, then returns
along the same path to its starting position. The beacon stays centered and unchanged;
all room objects remain still. Tiny movement, subtle parallax, no zoom, no cuts, no new
objects. End in the same composition as the start.
```
One clear motion, say whether the camera moves, give a **return pose** for the loop. Loop length ≈ `frame_count × frame_duration_ms` (defaults 9 × 200 ms = 1.8 s). Longer delays hold frames; they don't add motion.

## Output Format (always two parts)

1. **Prompt** — in a code block; prompt text only.
2. **Suggested settings** — one line, e.g.
   `gpt-image-2.6-sunburst · generations · size 1536x864 · quality high · complexity high · output_format png`
   `gpt-image-2.6-flare · edits · images [identity, location] · size 1536x864 · quality medium · complexity low`
   `gpt-image-2.6-sunburst · gif · size 512x512 · frame_count 9 · frame_duration_ms 200 · quality high`
   Give the full request from [parameters.md](parameters.md) for coders. Never include an API key.

## Things That Will Break the Request

- Custom size not divisible by 16, outside 1:3–3:1, an edge over 3,840 px, or outside 655,360–8,294,400 total pixels.
- `background: transparent` with JPEG.
- SVG with `n` > 1, streaming, partial images or `output_compression`; **SVG on the edits endpoint** (generation only per the 2.6 guide).
- GIF with streaming, partial images, masks or `output_compression`; `frame_count` outside 2–16; frame duration under 20 ms (guide max 2,000 ms); frames × size × `n` over the pixel budget.
- `markup` together with `mask`; markup not matching the first image's dimensions.
- Sending `input_fidelity` (omit on 2.6), `reasoning.summary` (unsupported), `response_format: "url"` (GPT Image returns base64), `style: vivid/natural` (DALL·E only), or `user` (use `safety_identifier`, ≤128 chars).
- Expecting a seed, CFG, steps, aspect-ratio field or reference-strength slider.
- Responses API `action: "edit"` with no image in context.

## Iteration Workflow

1. Draft on Flare at low/medium quality; fix composition and wording.
2. Final on Sunburst at high quality; keep size and references fixed.
3. Edit, don't regenerate: pass the approved output back as image 1; one change per pass; `complexity: low` for targeted edits.
4. Inspect every intermediate and the final for drift; restate critical constraints if it drifts.
5. Must-not-change pixels → composite the approved edit into the original.
6. Track cost and latency **per accepted image**, not per request.

## Reference Files

- **[parameters.md](parameters.md)** — models and pricing, every generations/edits field with defaults and limits, sizes, quality/complexity, transparency, SVG, GIF, markup, Responses image tool, legacy fields to drop, migration from 2.5, request examples.
- **[best-practices.md](best-practices.md)** — brief grammar, what to emphasise, typography, composition and shot language, edits, GIF craft, SVG craft, common-mistakes table.
- **[continuity-and-references.md](continuity-and-references.md)** — reference roles, previous-generation reuse (Images vs Responses), character and style consistency, multi-shot pipeline, compositing, image-to-GIF vs video.
- **[examples.md](examples.md)** — 9 annotated prompts: portrait, establishing frame, action still, continuity edit, GIF camera move, style variations, storyboard sheet, SVG logo, markup edit.
