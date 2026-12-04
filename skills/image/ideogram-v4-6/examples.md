# Ideogram 4.6 — Examples

Original templates built from the documented patterns; not generation-tested. Settings are starting points.

---

## 1. Quick exploration

```text
A watercolor illustration of a red fox curled beneath a wind-bent
coastal pine, pale morning fog, muted sage and rust colors.
```
**Settings:** size auto_2k · quality very_low · magic_prompt auto · num_images 4
**Why:** very_low checks the idea and items cheaply ($0.008); it is a drafting tier, not a delivery one.

---

## 2. Website hero with copy space

```text
A website hero photograph of a matte sage ceramic pour-over kettle
on a pale oak counter. The kettle sits on the right third, spout
facing left, with a thin curl of steam. The left half of the frame
is a clean, softly lit cream plaster wall with nothing on it. Eye-level
three-quarter view, 85mm look, shallow depth of field, soft morning
window light from the right, calm editorial product photography.
```
**Settings:** exact size 5440x3072 (or auto_4k) · quality high · magic_prompt off
**Why:** format first; the empty space is described as a thing, not "leave room for text". Final rendered at the size it ships.

---

## 3. Character portrait (identity master)

```text
A head-and-shoulders portrait photograph of a woman in her early
thirties with short black curls, round tortoiseshell glasses and a
small gold hoop earring in her left ear. She faces the camera with a
calm, direct expression. Plain warm-gray studio backdrop, soft even
light from the front, natural skin texture.
```
**Settings:** 4:5-ish exact size 3264x4096 · quality high · magic_prompt off
**Why:** this is the clean reference portrait for every later scene — even light, plain backdrop, small features visible. No lower-body details.

---

## 4. 4K environment establishing frame

```text
A wide cinematic establishing photograph of an abandoned tidal
observatory on a California sea cliff. The observatory occupies the
right third; a narrow footpath leads from the lower-left foreground
toward its entrance. Dark wet grasses in the foreground, the concrete
building in the midground, layered sea fog behind it. The horizon
sits low. Overcast dawn, cold blue-gray light, a single amber window,
weathered concrete and rusted rail detail, quiet and uneasy.
```
**Settings:** auto_4k · quality high (drafts: auto_2k · low)
**Why:** depth layers and placement explicit; material detail ("rusted rail") is worth naming at 4K because it's generated, not upscaled.

---

## 5. Frozen action

```text
A sports photograph of one female runner at the instant she clears a
shallow stream, moving from frame left to frame right. Her leading
knee is raised, trailing foot just above the water, arms naturally
counterbalanced. Her whole body fits inside the frame with space
ahead of her. Low bank-level viewpoint, sharp face and clothing,
individual droplets suspended beneath her shoes, forest background
softly out of focus, bright overcast daylight.
```
**Settings:** auto_2k for pose tests · auto_4k high for the keeper
**Why:** one instant, feet described on purpose (full body), direction of travel stated.

---

## 6. JSON poster with exact brand colours

**Settings:** Ideogram 4.6 · exact 3072x4096 · quality high · magic_prompt off · paste without code fences

```json
{
  "high_level_description": "A minimal coffee-brand launch poster titled SLOW MORNINGS, with one sage ceramic kettle on a cream background.",
  "style_description": {
    "aesthetics": "calm, editorial, generous negative space",
    "lighting": "soft morning window light from the right",
    "medium": "photograph",
    "photo": "eye-level product photography, 85mm look, shallow depth of field",
    "color_palette": ["#1F3A2E", "#8FA88A", "#F2E8D5", "#C2703D"]
  },
  "compositional_deconstruction": {
    "background": "A seamless warm cream backdrop with a faint shadow gradient toward the bottom.",
    "elements": [
      {
        "type": "text",
        "bbox": [70, 80, 200, 920],
        "text": "SLOW MORNINGS",
        "desc": "Large deep green serif capitals, centered.",
        "color_palette": ["#1F3A2E"]
      },
      {
        "type": "obj",
        "bbox": [330, 260, 800, 740],
        "desc": "A matte sage ceramic pour-over kettle with a burnt-orange wooden handle, centered, with a soft contact shadow.",
        "color_palette": ["#8FA88A", "#C2703D"]
      },
      {
        "type": "text",
        "bbox": [870, 200, 920, 800],
        "text": "NOW BREWING",
        "desc": "Small deep green sans-serif capitals with wide letter spacing, centered.",
        "color_palette": ["#1F3A2E"]
      }
    ]
  }
}
```
**Why:** brand hex values sit both globally and on the elements that must carry them; headline first so it survives truncation. Sample the output colours — palettes guide, they don't lock.

---

## 7. Transparent asset

```text
A die-cut sticker illustration of a small brass radio with a stubby
antenna and a cream dial, in three-quarter view. Bold clean outline,
flat gouache shading, warm brass and cream colors. The whole radio is
isolated and centered with generous padding around the antenna.
```
**Settings:** exact 2048x2048 · background transparent · quality medium · export PNG

---

## 8. Same character, new scene

**Inputs:** image 1 = portrait from example 3.
```text
She reads a folded paper map beside a rain-streaked train window at
dusk, seated, one hand on the window ledge. She wears a mustard wool
coat over her shirt. Warm carriage light on her face, cool blue
twilight outside, 50mm look, shallow depth of field. Keep her face,
her hair, her glasses and her earring identical to image 1.
```
**Settings:** Generate with references · auto_2k · quality medium ($0.06; High = $0.22 at 2K, $0.60 at 4K)
**Why:** no appearance restated; the prompt is the new scene; the keep clause names small features; the coat says "over her shirt".

---

## 9. Two characters

**Inputs:** image 1 = her portrait · image 2 = his portrait.
```text
In a small bookshop, the woman from image 1 hands a wrapped parcel
across the counter while the man from image 2 leans on the counter
and laughs. Warm tungsten shop light, shelves softly out of focus,
eye-level medium shot. Keep her face, her hair, her glasses and her
earring identical to image 1, and his face, his beard and his hair
identical to image 2. Each keeps the clothes from their own image.
```
**Why:** two jobs, two keep clauses, clothes assigned — prevents the two faces blending.

---

## 10. Precise Edit on an 8K product shot

**Inputs:** `image` = 8192x5440 hero shot · `mask` = black rectangle over the whole label plus ~30 px margin.
```text
Change the label text to "BATCH 07" in the same lettering, size,
color and position. Keep everything else exactly the same.
```
**Settings:** Precise Edit · context_window auto · quality medium ($0.20 — source is over 2048², so it bills at 4K; a small region doesn't lower it)
**Why:** mask + auto keeps the full 44 MP frame; without the mask it would be a whole-image edit capped at 16.7 MP and come back scaled down.

---

## 11. Remix

```text
Turn this summer harbor scene into a snowy winter morning. Keep the
boats, the pier layout and the camera position the same.
```
**Settings:** `POST /v2/image/remix/ideogram-4-6` · image_weight 80 · size source_4k
**Why:** Remix always treats the prompt as an edit; `image_weight` sets closeness and only works if the output keeps the source shape. For a background swap with the same people, use the 4.5 Replace Background endpoint — 4.6 has none.
