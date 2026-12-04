# Ideogram 4.6 — Best Practices

Evidence labels: **(doc)** Ideogram documentation · **(host)** Runware / ComfyUI docs · **(vendor claim)** Ideogram's own evaluation · **(creator)** small creator tests · **(workflow)** recommended practice.

## 1. Lead with the format, then describe what can be seen

- Name the use first — "a website hero", "a vertical story graphic", "a paperback cover", "a product listing shot" — it sets up the composition decisions that follow (host). This is content, not a setting; the size still goes in the size control.
- Fixed order works well: format → subject → setting → composition → light → camera (host).
- Full sentences, not tag lists; main idea first; describe what can be seen (doc).
- Replace "beautiful / cool / modern / cinematic" with medium, technique, light source, materials, palette (doc).
- Tie emotions to visible things — pose, expression, object, place (doc).
- Pick one direction; contradictions ("clean, empty room cluttered with artifacts") break images (doc).

## 2. Composition and empty space

- **Say where the subject sits and what the empty space looks like** (host): "the left half is a clean, softly lit cream wall" reserves real copy space; "leave room for text" doesn't.
- Name the shot: close-up, head and shoulders, medium, full body, wide establishing (doc).
- Only describe what's in frame — boots or even jeans pulled a portrait to full length in Ideogram's test (doc). For full body, describe what's near the feet (doc).
- Make the setting the subject for wide shots, the person for tight ones (doc).
- Small faces/hands distort — move closer or fix with a targeted edit (doc). At 4K there are more pixels per face, but the rule still holds for crowds and wide shots.
- Ignored detail → move earlier, describe more fully, or mention twice (doc).

**Motion in a still:** one decisive instant, whole body in frame, space ahead in the direction of travel; for camera movement describe the evidence (what's sharp, what streaks, which way). Lens words are a look, not a camera parameter.

## 3. Negation and extras

- "No / without / not" often adds the thing (doc). Describe the replacement: "an empty room with chairs neatly arranged".
- No negative-prompt field on 4.x (doc). Remove leftovers with Precise Edit + mask.
- Crowded or vague prompts get filled in; cut ideas, describe the subject more fully, and turn Magic Prompt off if it keeps adding details (doc).

## 4. Typography

| Do | Why |
|---|---|
| Exact words in quotes, spelling/case as wanted | Literal copy (doc) |
| Mention text early | Renders more reliably (doc) |
| Short strings — titles, taglines, labels | Long strings drop letters; body copy goes in a design tool (doc) |
| Each block: words, placement, relative size, colour, letterform | Multiple blocks in reading order, top to bottom (doc) |
| Describe letterforms ("heavy condensed sans-serif", "formal script") | Font names don't load font files (doc) |
| Magic Prompt off for a finished brief | It mostly adds its own details on long prompts (host) |
| Revise wording and surrounding design in **separate steps** | Ideogram's 4.6 guidance (doc) |
| Check spelling and placement in the final output at full size | English most accurate; non-Latin/accents may fail (doc) |

Fixing text: regenerate → shorter words → Precise Edit on just the text, masking the **whole old block plus a margin** so old strokes don't survive (creator). For text you'll keep editing, use a Studio text layer (doc).

## 5. JSON and exact colour

- Use JSON when text blocks, objects or brand palettes must hold position (doc).
- `bbox` is `[y_min, x_min, y_max, x_max]`, 0–1000; omit where the model can choose; keep boxes sensible and non-overlapping (doc).
- Most important elements first; long JSON can lose its last elements (doc).
- Exact colour is 4.6's biggest reported gain over 4.5 (83% vs 46% usable at High) (vendor claim). Put brand hex values in the global palette and on the elements that must carry them — then still sample the output; palettes guide, they don't lock (doc).
- Use uppercase `#RRGGBB` and the documented key order for portability (workflow).

## 6. Magic Prompt

- Short prompt → it decides the choices you left open. Long prompt → it mostly adds details. "Turn Magic Prompt off for a finished brief." (host)
- Off still converts prose into structured form (doc).
- With references it is hidden in the app and converted in the API; Runware rejects it with references (host).

## 7. Tiers, 4K and cost

- **Each quality tier composes the image anew** (host). Use `very_low`/`low` to check items and wording; judge layout on the tier you'll ship.
- **4K is generated, not upscaled** (doc): "render the final at the size it ships" (host). Don't approve a 2K layout and expect an identical 4K frame.
- Draft at `auto_2k` + low; final at `auto_4k` or an exact size + high.
- Text-only High: $0.10 at 2K, $0.20 at 4K. **With references, or any Precise Edit: High is $0.22 at 2K and $0.60 at 4K** (doc). Precise Edit bills by **source** size — a 24 MP source is a 4K edit even if you change a label.
- `dry_run=true` returns a price quote without billing (doc).
- Resolution, quality tier and download upscaling are separate decisions; 4.6's 4K is native, but app 8K downloads are still upscales of the original (doc: Download page; unverified for 4.6 specifically — confirm on your platform).

## 8. Editing discipline

- Mostly right → **edit, don't reroll** (doc).
- Reference Generate redraws the whole frame — use for a new angle, scene or composition (host: ComfyUI on 4.5; same endpoint shape on 4.6).
- **Precise Edit** keeps untouched pixels and source dimensions; it supports multi-turn editing where each result is the next source (doc). Use for recolours, material swaps, prop swaps, text, touch-ups.
- One change per edit; name what changes and list what stays.
- Masked edits are another reported 4.6 gain (90% vs 82% usable) (vendor claim) — still inspect every pass.
- Large images: always mask + `context_window=auto` (or an explicit region) to keep full resolution (doc).

## 9. Transparency

`background: transparent` (API) or Background → Transparent (app); export PNG/WEBP (doc). Prompt the object only — isolated, outline, padding; no floor, backdrop, drop shadow or "checkerboard".

## 10. Common failures

| Failure | Likely cause | Fix |
|---|---|---|
| Excluded object appears | Negation names it | Describe the empty/replacement state |
| Copy space filled with clutter | Empty space not described | Describe what the empty area *is* |
| Subject cropped | Out-of-frame details or ratio mismatch | Name the shot; remove lower-body details; fix size |
| Final 4K looks different from the approved draft | Tier or resolution changed | Approve at delivery size and tier |
| Brand colour off | Hex only in prose, or palette on wrong element | JSON global + element palettes; sample output |
| Character face changes between scenes | Appearance described in text only | Portrait as image 1 + keep clause by category |
| Glasses/earring vanish | Small features not named | Name them in the keep clause |
| Outfit doubles up | Unclear whether new piece replaces or layers | "over her shirt" vs "instead of her shirt" |
| Two characters blend | No separate jobs | Separate action + keep clause per image |
| Capitalisation changed | Magic Prompt | Off |
| Precise Edit returned smaller | Whole-image edit over 16.7 MP | Mask + `auto` or explicit region |
| Unexpected $0.60 edits | 4K-size source at High | Draft edits at Low/Medium; `dry_run` |
| `auto_4k` rejected | `very_low` tier | Use low+ or `auto_2k` |
| `--ar` rendered as text | Flags aren't commands | Delete; set size |
| JSON acts like prose | Missing required key / invalid / code fences | Validate; three required keys; no fences |
