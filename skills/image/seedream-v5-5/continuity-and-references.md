# Seedream 5.5 — Continuity and References

## Supplying previous generations

The API is stateless: "use my previous image" means nothing unless the image is in the request (workflow). Pass approved outputs as references:

- **ModelArk:** `"image": ["<url-or-data-uri>", ...]` — ≤10, in role order.
- **Runware:** `"inputs": {"referenceImages": ["<UUID/URL/data URI/base64>", ...]}` — ≤10; "the array order is the numbering" (host).

Prompts refer to them as **image 1, image 2 …** in that order. Pair each number with a noun ("the speaker from image 1") so roles survive edits to the prompt (host).

## Character consistency

Identity block, reused verbatim:
```text
Identity reference: image 1.
Preserve the same face shape, short black haircut, scar above the right
eyebrow, and olive woven flight jacket.
```
Then a separate shot clause:
```text
New shot: waist-up profile at the observatory doorway, cool blue-hour light.
```
- Anchor three things: a distinctive feature, the clothing/material, and the lighting (creator: Lumina, Luma). It is guidance, not an identity lock — extreme angles and big expression changes can alter facial structure.
- Name what survives by category; don't restate what the reference already shows (host).

## Style consistency

```text
Image 1 supplies the character identity.
Image 2 supplies only the palette, brush texture and edge treatment.
Do not copy the subject or layout from image 2.
```
Assign style separately from identity (doc 4.x guide + host).

## Product ranges and sets

- Keep the casting/model photo as image 1 and swap only the garment or product reference; copy the rest of the prompt word for word so only that item and pose change (host).
- Large sets: tie layout to array order — "images 1 to 5 across the top row" — so moving a product means moving its reference (host).
- "At a natural size relative to the others", "each product exactly once" (host).

## Multi-turn edit chains

1. Approve a frame.
2. Next turn: that frame as image 1; one change; explicit keep list (doc).
3. RGB inputs and `background: opaque` for consistency (doc).
4. Compare every turn against the **original approved frame**, not just the previous turn.
5. On drift, return to the last good version.

A local edit (recolour one jacket) preserves far more than a new camera angle, which is effectively a new shot and a reconstruction (workflow).

## Multi-shot workflow (workflow — not an automated feature)

1. Approve a character portrait and full-body reference.
2. Approve a location reference and a style reference.
3. Reuse those canonical images for every shot (stable array order).
4. Change only the shot clause (framing, pose, action, light).
5. Edit accepted shots for local fixes instead of regenerating.
6. Inspect identity, wardrobe, orientation, props and lighting each shot.

Record per shot: host + model ID · prompt · references in order · size · background · output format · approved output. A returned seed is informational — there's no request seed to replay it.

## Video handoff

Seedream 5.5 makes stills; Seedance and other video models animate them. Keep instructions separate:

```text
Seedream:     a clean, readable starting frame with the required subject and composition.
Video model:  the action, camera movement, timing and motion constraints.
```
Use a 16:9 or 9:16 exact size matching the video target (e.g. 3840×2160 or 2160×3840 is within 5.5's 8.29 MP limit).
