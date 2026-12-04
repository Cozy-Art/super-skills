# Seedream 5.5 — Best Practices

Evidence labels: **(doc)** BytePlus ModelArk docs · **(host)** Runware guides · **(creator)** Lumina / Luma walkthroughs and early demos · **(workflow)** recommended practice.

## 1. Write a brief

Deliverable → subject → setting and light → lens and framing → exact text → edit keep-list → short exclusions (host). Each in its own clause, plain sentences. Anything left out falls back to the model's defaults (host). The fundamentals carry over from Seedream 4.x: coherent natural language, subject + action + environment, purpose and image type, quoted text, clear edit targets (doc, 4.0–4.5 guide).

## 2. Concrete, visible descriptors

Describe products by **materials and parts**, not just colour (host): not "a sage green kettle" but its base, handle, dial and finish.

| Vague | Actionable |
|---|---|
| Premium | Brushed metal, dark stone, restrained palette, controlled side light |
| Dreamy | Low mist, pale sunrise, soft-edged shadows |
| Moody | Wet pavement, one street lamp, deep blue shadows |
| Realistic skin | Visible pores, restrained highlights, natural shadow |
| Cinematic | Defined viewpoint, lens look, motivated light, deliberate blocking |

(creator: Luma)

## 3. Composition and reserved space

1. Shot size (close-up, medium, full body, establishing).
2. Camera height and direction (eye level, ground level, overhead, three-quarter).
3. Placement (left third, centered, foreground right).
4. Depth (foreground object, mid subject, distant background).
5. **Reserved space in words** — "open sky on the left", "an empty top third for a headline" (host).
6. Focus — lens and aperture wording controls background blur (host).

**Orientation:** sizing by tier → the model picks the aspect ratio from the prompt, so name it ("a wide 16:9 banner", "a vertical poster") and read the final dimensions from the file (doc + host). Exact `widthxheight` → returned exactly as sent; best for fixed layout slots (host).

**Action in a still:** one readable instant ("at the apex of a jump, knees tucked, coat trailing"); camera movement as visible evidence (sharp subject, directional background blur). No pan-speed or path fields exist.

## 4. Typography and multilingual text

- Each line in double quotes with a position, type style and colour; order lines by hierarchy; end with "no other text" (host).
- 5.5 is promoted for small and multilingual text (doc: OCR-supported fonts page; creator: launch claims) — still proof at full size.
- Prompts can be written in 16 languages on 5.5 (doc); keep in-image copy in the script you want rendered.
- Long miniature paragraphs exceed practical reliability — shorten copy; finish critical type in a design tool (creator).
- Reported small-text score 4.53 vs 3.34 for 5.0 Pro across 15 languages (creator via Lumina; methodology not published — a claim, not a rate).

## 5. Editing discipline

- One controlled change per edit: "Using image 1, change only [target] to [new appearance]. Keep [specific elements] unchanged. Preserve the crop, lighting and perspective." (host + creator)
- "Keep everything else" alone is underspecified — name face, hands, text, background, shadows, crop.
- Multi-turn: feed the previous accepted output back, state what to change and preserve each turn (doc). Use **RGB input + `background: opaque`** for steadier chains (doc).
- Branch from the last approved image when drift appears; don't patch a drifted result forward (creator).
- Long edit chains are a 5.5 headline (launch demo of 100 edits — creator/vendor claim). Faces, logos, small labels, straight lines and fingers can still drift (creator: Luma) — inspect each step.
- App prompt enhancers (e.g. Luma's "Enhance") can rewrite a precise edit — turn them off for exact changes (creator).

## 6. Transparency

- `background: transparent` + PNG (WEBP on Runware) (doc + host). Saying "transparent" in prose alone may return a solid background.
- Prompt the object only — centered, generous padding around extremities, "no floor, no backdrop, no drop shadow, no checkerboard, no sticker border".
- Text-to-RGBA and image-to-RGBA from up to 10 references are native on 5.5; inputs don't need alpha (doc).

## 7. Layer decomposition craft

- One input image; optional prompt saying how to split ("separate the headline, the product and the background") — otherwise the model plans by `max_images` and complexity (doc).
- Higher `max_images` → finer split; the model may return fewer (doc). Each layer is billed (host).
- Turn on text recognition for editable copy — regular text only; artistic and handwritten lettering return no OCR (doc).
- `background` must be omitted; layers always come back PNG (doc).

## 8. Quality and cost

- Resolution = pixel budget; `outputQuality` (Runware) = file compression; prompt and reference fidelity are separate concerns (host).
- Explore at 1K/1.5K, final at 2K or exact size; >4.63 MP costs ~2.3× the 2K price on Runware (host).
- Each reference adds input cost (host). Use only the references that resolve ambiguity.

## 9. Common mistakes

| Mistake | Fix |
|---|---|
| Adjective stacks | Surfaces, light sources, framing, placement |
| Several unrelated edits at once | One change per turn; approve between |
| "Keep everything else" only | List face, hands, text, background, shadows, crop |
| Unassigned references | One job per image, number + noun |
| References reordered | Roles silently swap — keep array order fixed |
| Products all the same size | "at a natural size relative to the others" |
| Products repeated or missing | "each product exactly once" |
| Wrong aspect with a tier | Name orientation in the prompt, or send exact size |
| Transparent asked in prose only | Set background + PNG |
| JPEG with transparent | Error — use PNG |
| Watermark on deliverables (ModelArk) | `watermark: false` |
| Expecting seed reproducibility | No request seed — save approved outputs and reuse as references |
| `sequential_image_generation` / `stream` | Not on 5.5 — separate calls |
| Too many references or >8.29 MP | ≤10 refs; ≤8,294,400 px |
