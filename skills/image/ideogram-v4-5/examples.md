# Ideogram 4.5 — Examples

Original templates built from the documented patterns. They have not been generation-tested; settings are starting points, not vendor defaults.

---

## 1. Simple style exploration

```text
A watercolor illustration of a red fox curled beneath a wind-bent
coastal pine, pale morning fog, muted sage and rust colors.
```
**Settings:** 1:1 · 1K · quality low · magic_prompt auto · num_images 4
**Why:** one subject, one setting, one medium, one palette — start short and add one detail per run.

---

## 2. Character portrait (no references)

```text
A head-and-shoulders cinematic photograph of a 34-year-old field
cartographer with short black curls, warm brown skin, a narrow scar
through the left eyebrow, and a weathered ochre raincoat. She looks
just past the camera with alert, tired eyes. A rain-streaked station
window fills the softly blurred background. Eye-level viewpoint,
85mm portrait-lens look, cool window light from frame left, a small
warm reflection on her cheek, restrained film grain.
```
**Settings:** 2:3 · 2K · quality medium · magic_prompt off
**Why:** only upper-body details are named — no boots or trousers to drag the framing to full length. Lens wording is a look, not a camera parameter.

---

## 3. Environment establishing frame

```text
A wide cinematic establishing photograph of an abandoned tidal
observatory on a California sea cliff. The observatory occupies the
right third of the frame; a narrow footpath leads from the lower-left
foreground toward its entrance. Dark wet grasses in the foreground,
the concrete building in the midground, layered sea fog behind it.
The horizon sits low in the image. Overcast dawn, cold blue-gray
light, a single amber window, realistic weathered materials,
quiet and uneasy atmosphere.
```
**Settings:** 16:9 · 2K · quality medium (high for final) · magic_prompt off
**Why:** the environment is the subject; explicit depth layers and placement; no people mentioned rather than "no people".

---

## 4. Frozen action

```text
A sports photograph of one female runner at the instant she clears
a shallow stream, moving from frame left to frame right. Her leading
knee is raised, trailing foot just above the water, arms naturally
counterbalanced. Her entire body fits inside the frame with space
ahead of her. Low bank-level viewpoint, sharp face and clothing,
individual water droplets suspended beneath her shoes, forest
background softly out of focus, bright overcast daylight.
```
**Settings:** 3:2 · 2K · quality medium for pose tests, high after anatomy review
**Why:** one visible instant, whole body in frame (feet described on purpose), direction of travel stated.

---

## 5. Camera-motion look (panning)

```text
A side-on panning photograph of a vintage red rally car traveling
from left to right on a wet coastal road. The car's cabin and front
fender are crisp; the wheels show rotational blur and the distant
guardrail stretches into horizontal motion streaks. The car sits
slightly left of center with open road ahead. Low roadside viewpoint,
long-lens compression, silver overcast reflections, restrained
documentary color.
```
**Settings:** 16:9 · 2K · magic_prompt off
**Mood swaps (replace the last sentence):** "warm late-afternoon light, golden road reflections, nostalgic film color" · "cold blue dusk, hard white headlight reflections, tense desaturated color".
**Why:** describes the evidence of a pan (what's sharp, what streaks, which way), not a timed move.

---

## 6. Structured poster (JSON)

**Settings:** Ideogram 4.5 · 2:3 · 2K · quality medium → high · magic_prompt off · paste without code fences in the app

```json
{
  "high_level_description": "A minimal science-fiction film poster titled THE LAST SIGNAL, with a lone observatory beneath a vast night sky.",
  "style_description": {
    "aesthetics": "restrained, mysterious, editorial, generous negative space",
    "lighting": "cold moonlight with one small amber window",
    "medium": "graphic design",
    "art_style": "screen-printed cinematic poster with subtle paper texture",
    "color_palette": ["#101B2D", "#38516B", "#E8DCC5", "#D99B45"]
  },
  "compositional_deconstruction": {
    "background": "A deep navy night sky above a dark coastal cliff, with a thin pale horizon near the lower third.",
    "elements": [
      {
        "type": "text",
        "bbox": [80, 80, 220, 920],
        "text": "THE LAST SIGNAL",
        "desc": "Large cream uppercase condensed sans-serif headline, centered.",
        "color_palette": ["#E8DCC5"]
      },
      {
        "type": "obj",
        "bbox": [420, 400, 790, 880],
        "desc": "A small angular concrete observatory on the cliff, with one amber rectangular window.",
        "color_palette": ["#38516B", "#D99B45"]
      },
      {
        "type": "text",
        "bbox": [850, 140, 910, 860],
        "text": "SOMEONE IS STILL LISTENING",
        "desc": "Small cream uppercase sans-serif tagline with wide letter spacing, centered.",
        "color_palette": ["#E8DCC5"]
      }
    ]
  }
}
```
**Why:** literal copy, visual treatment and placement are separated; boxes are `[y_min, x_min, y_max, x_max]`; headline listed first so truncation never drops it. Check spelling and placement — boxes guide, they don't lock.

---

## 7. Transparent asset

```text
A die-cut sticker illustration of a small brass radio with a
stubby antenna and a cream dial, seen in three-quarter view.
Bold clean outline, flat gouache shading, warm brass and cream
colors. The whole radio is isolated and centered with generous
padding around the antenna.
```
**Settings:** 1:1 · 2K · background transparent · export PNG
**Why:** transparency is a setting, not a prompt phrase; the prompt describes only the object and its padding (no floor, no shadow, no backdrop).

---

## 8. Reference-guided continuity edit (new composition)

**Inputs:** image 1 = approved cartographer scene (edited) · image 2 = brass radio prop reference. App: insert the two real `@` pills.

```text
In @img_1, replace the notebook in the cartographer's hand with the
brass radio from @img_2. Keep the cartographer's face, hair, scar,
raincoat, pose, hand position, camera framing, and lighting unchanged.
Match the radio's scale and perspective to her existing grip.
Keep everything else exactly the same.
```
**Settings:** Generate with references · size source · quality medium
**Then:** if the background or framing shifted, rerun as **Precise Edit** with a mask over the notebook and hand — regular edits redraw the frame; Precise Edit keeps untouched pixels. Check fingers and contact points.
**API wording:** "…with the brass radio from the second image…" (labels like `@img_2` are app pills; ComfyUI uses `@Image2`).

---

## 9. Precise Edit: text replacement on a large canvas

**Inputs:** `image` = approved 4000×6000 poster · `mask` = black rectangle covering the *whole* old headline plus ~20 px margin, white elsewhere.

```text
Replace the headline with "THE LAST SIGNAL" in the same cream
condensed capitals, size, color and position. Keep everything
else exactly the same.
```
**Settings:** Precise Edit · context_window auto · quality medium · seed 4521
**Why:** with a mask + `auto`, the edit runs on a region around the mask and the 24 MP poster keeps its full size. Without the mask it would be a whole-image edit capped at ~4.2 MP and come back scaled down.

---

## 10. Remix and Replace Background

**Remix** — same scene, new season, staying close to the source:
```text
Turn this summer harbor scene into a snowy winter morning. Keep the
boats, the pier layout and the camera position the same.
```
**Settings:** `POST /v2/image/remix/ideogram-4-5` · `image_weight` 80 · `size` source
**Why:** Remix always treats the prompt as an edit instruction; `image_weight` sets how tightly it follows the source and only works when the output keeps the source's aspect ratio.

**Replace Background** — no prompt:
```bash
curl -X POST 'https://api.ideogram.ai/v2/image/replace-background/ideogram-4-5' \
  -H "Api-Key: $IDEOGRAM_API_KEY" \
  -F 'image=@cast-on-greenscreen.jpg' \
  -F 'background_reference=@station-platform.jpg'
# → returns generation_id; poll GET /v2/generations/{generation_id}
```
**Why:** the background photo is the instruction; people in the source are kept and people in the reference are dropped. Async only.
