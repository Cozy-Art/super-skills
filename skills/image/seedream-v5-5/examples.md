# Seedream 5.5 — Examples

Original prompts built from the documented patterns; not benchmark results. Reference numbering = array order.

---

## 1. Product image

```text
A square studio product photograph for a homeware listing.

One matte forest-green ceramic mug with a thick rounded handle, centered
on a warm grey seamless surface. Soft window light from the left, a subtle
contact shadow, eye-level three-quarter view, 85mm lens look.

Show the ceramic texture clearly. No text, no logo, no extra objects.
```
**Settings:** 2048x2048 · background opaque · PNG (ModelArk: watermark false)

---

## 2. Character portrait (identity master)

```text
A vertical medium-close cinematic portrait for a science-fiction character
bible. A woman in her early thirties with short black hair, a small scar
above her right eyebrow, and an olive woven flight jacket. She stands
inside a worn spacecraft maintenance bay, looking just past the camera
with a guarded expression.

Soft cool light enters from a hatch on camera left; a dim amber work lamp
separates her shoulder from the background. Eye-level camera, 50mm lens
look, restrained depth of field, visible skin texture and fabric weave.

Keep the scar, haircut, jacket color and jacket construction clearly
readable. No text or insignia.
```
**Settings:** 1536x2048 — then use this image as image 1 for later shots.

---

## 3. Environment establishing frame

```text
A wide establishing frame for a quiet science-fiction film. A remote
observatory stands on a basalt headland above a cold sea. A narrow path
enters from the lower left and leads toward the dome on the right third.
Wet grass and dark rock fill the foreground; layered sea cliffs fade into
low fog behind the observatory.

Blue-hour skylight, one warm doorway light, subdued slate-blue and amber
palette. Slightly elevated viewpoint, wide 28mm lens look, readable
foreground-to-background depth.

Leave the upper left mostly open sky. No people, vehicles or text.
```
**Settings:** 3840x2160 (max 16:9) for final; 2560x1440 to explore.

---

## 4. Action frozen in one instant

**Inputs:** image 1 = the courier's approved portrait.
```text
A cinematic action still of the courier from image 1. She is captured at
the apex of a jump between two low concrete rooftops, moving from left to
right. Her front knee is raised, rear leg extended, coat tails trailing
behind her. Her face and torso remain sharp; only the coat edge and
distant city lights show slight directional motion blur.

Low three-quarter viewpoint from the destination roof, 35mm lens look.
Rain-dark concrete, cool night skylight, warm light spilling from a
stairwell.

Preserve the face, short black hair, eyebrow scar and olive woven jacket
from image 1. One person only. No text.
```
**Settings:** 2560x1440

---

## 5. Tracking-shot look

**Inputs:** image 1 = rider reference.
```text
A tracking-shot-style still of the rider from image 1 cycling through a
city at dusk. Side-on medium-wide framing, camera aligned with the rider
at waist height. The rider's face, jacket and bicycle frame are sharp;
shopfronts and road markings stretch into horizontal panning blur behind
her. Wheel spokes show rotational blur.

50mm lens look, cool ambient light, warm practical lights, natural
contrast. Keep the rider's identity and clothing from image 1. Leave clear
space ahead of the bicycle on the right.

No text, no duplicated wheels, no extra riders.
```
**Why:** motion is shown by blur direction and sharp regions — there is no pan-speed field.

---

## 6. Transparent asset

```text
A small red fox archivist carrying an oversized stack of books.
Three-quarter view, full body, rounded silhouette, hand-painted gouache
illustration, warm ochre highlights, muted brick-red fur, visible brush
texture.

Center the complete character with generous padding around the ears,
tail and books. No floor, no backdrop, no drop shadow, no checkerboard,
no text, no sticker border.
```
**Settings:** 2048x2048 · `background: transparent` · PNG

---

## 7. Multi-reference film poster

**Inputs:** image 1 = lead character · image 2 = observatory and coastline · image 3 = style reference.
```text
A finished vertical science-fiction film poster.

Image 1 provides the lead character's identity, face, hair, eyebrow scar
and olive flight jacket. Image 2 provides the observatory architecture and
coastline. Image 3 provides only the restrained screen-printed
illustration style and limited navy, cream and amber palette.

Place the character from image 1 in the lower-right foreground, waist-up,
looking toward the observatory from image 2 in the middle distance. The
coastal path forms a diagonal from the lower left toward the observatory.
Leave the upper quarter as uncluttered night sky.

At the top, print "THE LAST SIGNAL" on one line in large cream condensed
capitals. Directly beneath, print "A FILM BY MAYA REED" in small, widely
spaced capitals. At the bottom left, print "COMING SOON" in medium cream
capitals.

Keep the character identity from image 1 and the observatory's dome shape
from image 2. Borrow no text or people from image 3. Clear typographic
hierarchy. No other text, logos or billing block.
```
**Settings:** 1536x2048 (refs differ in shape → send a size).

---

## 8. Multi-turn edit

**Turn 1** (image 1 = approved observatory frame):
```text
Using image 1, change only the observatory doorway light from amber to
red. Keep the building, coastline, fog, path, camera angle, crop and all
other lighting unchanged.
```
**Turn 2** (image 1 = approved turn-1 output):
```text
Using image 1, add a single small figure in a dark coat standing in the
red doorway, facing outward. Keep everything else unchanged, including
the red doorway light and the fog.
```
**Settings:** same exact size as the source · `background: opaque` · RGB PNG inputs.
**Why:** one change per turn from the last approved frame; opaque RGB inputs steady the chain.

---

## 9. Layer decomposition

**Input:** one finished poster (PNG, ≥512×512).
```text
Separate the headline, the tagline, the character and the observatory
into their own layers, with the night sky as the base.
```
**Settings (ModelArk):** `layer_decomposition: true` · `layer_decomposition_options: {max_images: 8, text_recognition: true}` · `size: auto` · no `background`
**Why:** a small `max_images` with a stated split keeps layers meaningful; OCR returns editable text for the two regular-type lines (not for artistic lettering).
