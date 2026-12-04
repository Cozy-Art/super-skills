# GPT-Image 2.6 — Examples

Original prompts built from OpenAI's documented practices; not benchmarked outputs. Settings are starting points.

---

## 1. Character portrait

**Settings:** Flare · `1024x1536` · quality medium

```text
Create a photorealistic character portrait of Mara, a coastal radio technician
in her early thirties, with short dark curly hair, brown eyes, and a small notch
in her left eyebrow.

Chest-up framing at eye level. She wears a faded orange canvas work jacket over
a charcoal shirt and looks slightly camera-right.

Soft overcast daylight, visible skin texture, muted slate-blue background,
restrained color. No text, logos, or heavy retouching.
```

---

## 2. Establishing frame

**Settings:** Sunburst · `1536x864` · quality high

```text
Create a photorealistic establishing frame for a quiet science-fiction film.

SCENE:
An isolated coastal communications station on a rocky headland at dawn. A small
concrete building and one weathered dish antenna stand on the right third.

COMPOSITION:
Wide view from a nearby ridge. Dark wet grasses in the foreground, station in the
middle ground, pale ocean and low fog behind. Leave the left half visually open.
No people.

LOOK:
Soft blue-gray dawn light, one amber window, salt-stained concrete, restrained
contrast, fine film grain.

CONSTRAINTS:
No skyline, spacecraft, readable signs, or oversized structures.
```

---

## 3. Action still

**Settings:** Sunburst · `1536x1024` · quality high

```text
Create a single photorealistic action photograph of Mara jumping across a narrow
gap between two rain-soaked rooftop platforms.

Capture only the instant when both feet are airborne. Full body visible,
including hands and boots. She travels left-to-right; her face turns toward the
landing platform.

Low camera position from the side, clear silhouette against a pale overcast sky.
Jacket hem and a loose cable trail behind her. Keep her face and torso sharp;
subtle directional blur on rain and distant background only.

One person, two platforms, believable body mechanics. No duplicated limbs, text,
or poster graphics.
```

---

## 4. Reference-based continuity edit

**Inputs:** image 1 = approved Mara identity · image 2 = approved station interior.
**Settings:** Sunburst · edits · `1536x864` · quality high

```text
Create the next film keyframe using these references.

REFERENCE ROLES:
Image 1 controls Mara's identity, hairstyle, facial proportions, and faded orange
work jacket. Image 2 controls the station interior, console arrangement,
materials, and lighting.

SHOT:
Medium shot of Mara seated at the console, seen from her front-left. She holds
the black radio handset in her right hand and looks toward the window on
screen-right.

PRESERVE:
Her identity and jacket design from image 1. The window position, console
geometry, and blue-gray palette from image 2.

Do not copy image 1's background. No extra people or text.
```

---

## 5. GIF with a camera move

**Settings:** Sunburst · `output_format gif` · `512x512` · frame_count 9 · frame_duration_ms 200 · quality high

```text
A small amber signal beacon stands on a dark control-room desk. A blurred
circular window is visible behind it.

Make a short looping GIF. The camera slides very slightly to the right, then
returns along the same path to its starting position. Keep the beacon centered
and its shape unchanged. The beacon and all room objects remain still.

Use a tiny movement, subtle parallax, no zoom, no cuts, and no newly appearing
objects. End in the same composition as the start.
```
**Why:** one motion, a return path and a matching end frame make a clean 1.8 s loop. For maximum stability, replace the move with "Keep the camera completely still."

---

## 6. Controlled style variations

**Settings:** Sunburst · `1536x864` · quality high — run each separately.

Base (keep fixed):
```text
A solitary courier waits beneath a tram shelter at night. Wide shot at eye
level. Courier on the right third, empty wet street on the left, one tram track
leading into the distance. No other people and no readable signs.
```
A — `LOOK: Photorealistic contemporary drama. Cool rain, soft gray streetlight, one warm shelter lamp, natural skin texture, restrained saturation.`
B — `LOOK: Hand-painted gouache background art. Simplified shapes, visible paper texture, deep indigo shadows, muted coral highlights.`
C — `LOOK: Two-color screen print. Black ink and pale ochre paper, large flat shadow shapes, coarse halftone texture, no gradients.`

**Why:** composition fixed, only the medium changes — one variable at a time.

---

## 7. Storyboard sheet

**Inputs:** character, location and style references.
**Settings:** Sunburst · edits · `1536x1024` · quality high · complexity high

```text
Create one storyboard sheet containing three equal-width panels in one
horizontal row, with thin white gutters. No captions.

REFERENCE ROLES:
Image 1: Mara's identity and orange jacket.
Image 2: station architecture and console design.
Image 3: visual style and color palette only.

PANEL 1: Wide interior view. Mara enters through the doorway on the left and
looks toward the console on the right.
PANEL 2: Medium profile view. Mara stands beside the same console, facing
screen-right, reaching for the black radio handset.
PANEL 3: Close-up of her right hand lifting the handset from its cradle. The
sleeve is the same faded orange canvas.

CONTINUITY:
Same character, wardrobe, handset, console, time of day and lighting in all
panels. Cold window light from the same side. Preserve left-to-right action.

No extra characters, speech bubbles, labels, or panel numbers.
```

---

## 8. SVG logo mark

**Settings:** Flare or Sunburst · generations · `output_format svg` · `n 1` · `1024x1024` · background transparent

```text
A minimal logo mark for a coastal radio station: a simple lighthouse silhouette
whose light beam forms three concentric radio arcs to the right. Flat shapes
only, two colors (deep navy and warm amber), even stroke weights, no gradients,
no texture, no text. Centered with generous padding.
```
**Why:** SVG suits flat geometry; decode `data[0].b64_json` to XML and save as `.svg`. Generation only — not on the edits endpoint.

---

## 9. Markup-guided edit

**Inputs:** image 1 = approved shelf photo · `markup` = transparent PNG (same size) with a red circle around the second jar from the left.
**Settings:** Sunburst · edits · quality high · complexity low · no `mask`

```text
Replace the circled jar with a clear glass jar of the same size and position,
filled with dried orange peel. Keep every other jar, the shelf, the labels, the
lighting and the camera angle exactly the same. Do not reproduce the red
annotation circle.
```
**Why:** markup points at the area without hand-drawing a mask; low complexity keeps a targeted edit targeted. If any untouched area must be pixel-identical, composite the result into the original.
