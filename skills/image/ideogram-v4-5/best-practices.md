# Ideogram 4.5 — Best Practices

Evidence labels: **(doc)** = Ideogram documentation; **(host)** = ComfyUI / Runware / other integrator docs; **(creator)** = creator tests, useful but small-sample; **(workflow)** = recommended practice, not vendor-mandated.

## 1. Write sentences that describe what can be seen

- Full sentences, not tag piles — sentences show how things relate (doc).
- Main idea first; earlier words carry more weight (doc).
- Swap abstract adjectives for visible evidence (doc): not "beautiful, cinematic, cool, modern" but medium, technique, light source, materials, palette.
- Tie emotions to something visible — pose, expression, object, place (doc).
- Contradictions break images: "a clean, empty room cluttered with artifacts" → pick one (doc).

```text
Prefer:  A brass key rests on the notebook. The notebook sits in the lower-left
         foreground. A desk lamp lights the key from the right.
Avoid:   key, notebook, lamp, cinematic, beautiful, detailed
```

## 2. Negation and unwanted extras

- Models often ignore "no / without / not" and draw the excluded thing (doc). Describe the replacement state: "an empty room with chairs neatly arranged", not "no people in the room".
- 4.x has **no negative-prompt field** (doc). Rephrase, or remove leftovers with Precise Edit + mask.
- Unwanted extras come from vague or crowded prompts: cut ideas, describe the main subject more fully, and turn Magic Prompt off if it keeps adding details (doc).
- "No other text" can still help on typography-only layouts (creator), but treat it as a nudge, not a guarantee.

## 3. Typography

| Do | Why |
|---|---|
| Put exact words in quotes and keep spelling/case as wanted | Literal copy (doc) |
| Mention text early | Text near the start renders more reliably (doc) |
| Keep strings short — titles, taglines, labels | Long strings drop letters; add body copy later in a design tool (doc) |
| Give every block its own words, placement, relative size, colour and lettering | Multiple blocks in reading order, top to bottom (doc) |
| Describe letterforms ("heavy condensed sans-serif", "formal script", "Bauhaus-style") | Font names don't load font files (doc) |
| Magic Prompt **off** for exact copy | Expansion can change capitalisation and add scene detail (creator; consistent with doc) |
| Inspect at full size | English is most accurate; non-Latin scripts and accents may fail — keep them to a word or two (doc) |

Fixing text: regenerate → shorten unusual words → Precise Edit (or Studio Select area) on just the text, masking the **whole old block plus a margin** so old strokes don't survive (creator). For text you'll keep editing, use a Studio text layer or Layerize text (doc).

JSON for typography: each `type: "text"` element separates literal `text` from visual `desc`; give each its own `bbox` and `color_palette` (doc).

## 4. Composition, framing and the frame

- **Name the shot**: close-up, head and shoulders, medium shot, full body, wide establishing view (doc).
- **Only describe what's in frame.** Mentioning boots — even jeans alone — forced a full-length shot in Ideogram's own portrait test (doc). For full body, describe what's near the feet (doc).
- Make the setting the subject for a wider shot; the person for a tighter one (doc).
- Match aspect ratio to the subject; mismatches crop (doc).
- Faces/hands distort when the person is small in frame: move closer, or fix the area with a targeted edit (doc).
- Checklist (workflow): one focal subject · foreground/mid/background when depth matters · screen position + gaze direction · one dominant light source · reserved negative space for headlines/UI · JSON boxes only where words fail.
- Ignored detail → move it earlier, describe it more fully, or mention it twice (doc).

### Camera and motion language for a still

Lens and camera words are *visual requests*, not calibrated parameters. For motion, describe the evidence in one frozen instant:
- Panning look: sharp subject, rotational wheel blur, horizontal streaks in the background, direction of travel stated.
- Action: one decisive instant ("both feet airborne over the stream"), the whole body in frame, space ahead in the direction of travel.
- Never write a sequence ("runs, jumps, lands") into one image.

## 5. JSON layout craft

- Use JSON when separate text blocks, objects or brand palettes must be reusable or keep drifting in prose (doc + workflow).
- Keep boxes sensible and non-overlapping; remember `[y_min, x_min, y_max, x_max]`, 0–1000 (doc).
- Omit `bbox` where the model can choose (doc).
- Put the most important elements first — long JSON can lose its last elements (doc).
- Use the documented key order and uppercase `#RRGGBB` even though the hosted service normalises order and case — that keeps prompts portable to self-hosted 4.0, whose repo guide is stricter (workflow).
- JSON never fixes the layout; for exact positions and editable text use Studio layers (doc).

## 6. Magic Prompt discipline

- On/auto for one-line exploration; off for exact copy, hand-authored JSON and controlled A/B tests (doc).
- Off still converts prose to structured form (doc).
- Save the effective prompt the service returns; reuse that with Magic Prompt off to reproduce (host).

## 7. Editing discipline

- Once an image is mostly right, **edit instead of rerolling** (doc).
- Regular reference edit **redraws the whole frame** and can shift framing and untouched areas (host: ComfyUI). Use it for new angles, new compositions, new scenes.
- **Precise Edit** keeps untouched pixels identical and the output size of image 1 (doc + host). Use it for recolours, material swaps, prop swaps, text replacement, touch-ups.
- One change per edit; name what changes and list what must stay (face, pose, hand position, framing, lighting). "Keep everything else exactly the same" closes the prompt but doesn't replace a list.
- Mask tight areas; preservation wording alone may leave residue (creator).
- Ideogram claims 4.5 keeps artefacts from building up over repeated edits and can return an edited crop that stitches back into a large original (vendor claim). Still verify every pass.

## 8. Transparency

- Set `background: transparent` (API) or Background → Transparent (app); export PNG or WEBP (doc).
- Prompt the object only — "isolated", silhouette, edge detail, generous padding. Don't describe a floor, backdrop or drop shadow you don't want. Don't write "checkerboard".
- PNG output is still raster; it doesn't become SVG (doc).

## 9. Quality, size and cost

- Resolution, quality tier and download upscaling are three separate decisions (doc). A 4K/8K *download* is an upscale of a 2K original.
- Lock quality before final layout review: a same-seed tier change produced a different composition (creator).
- Draft at Low/Medium; High only after composition and anatomy are approved. High with references costs ~2× High text-only (doc pricing).
- `size: auto` with references bills as 2K — choose size deliberately for drafts (doc).

## 10. Common failures

| Failure | Likely cause | Fix |
|---|---|---|
| Excluded object appears | Negation names it | Describe the empty/replacement state |
| Subject cropped | Prompt details and ratio imply different framing | Name the shot; remove out-of-frame details; fix ratio |
| Key detail missing | Buried late or conflicting | Move it earlier; describe its visible relationship |
| Layout drifts | Prose too ambiguous | JSON elements with sensible boxes |
| Capitalisation changed | Magic Prompt rewrote it | Magic Prompt off; check text |
| Hands/faces distorted | Too few pixels | Move closer, or Precise Edit the area |
| Texture changes during edit | Regular edit redraws frame | Precise Edit + mask |
| Old letters survive a text swap | Mask too small | Mask the whole old block with margin |
| JSON acts like prose | Missing required key / invalid JSON / code fences in app | Validate; include all three required keys; paste without fences |
| `--ar 16:9` shows up as text | Flags aren't commands | Delete; set ratio in app/API |
| Edit output came back small | Whole-image Precise Edit on >4 MP source | Mask + `context_window=auto` or explicit region |
| Style keeps wandering across a series | 3.0 style controls don't exist on 4.5 | Fixed style block / JSON `style_description` + same references |
| Nothing works | Too many ideas | Strip to the core, add one detail per run |
