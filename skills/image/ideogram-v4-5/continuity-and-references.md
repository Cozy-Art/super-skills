# Ideogram 4.5 — Continuity and References

## How references work on 4.5

| Surface | Slots | How to point at an image |
|---|---|---|
| Image app | up to 5 | Insert `@` pills (e.g. `@img_1`). Select the real pill — typed labels are not bindings. You don't have to mention every attached image. |
| API Generate | `images[]` ≤5 | **First image is edited**, the rest are references. Refer by role/order in words ("the radio from the second image"). |
| API Precise Edit | `image` + `reference_images` ≤4 (3 with mask) | References guide only; never edited. |
| API Remix | `image` + `reference_images` ≤4 | References guide only. |
| ComfyUI | `image_1` + 2–5 | `@Image1`, `@Image2` … |
| Runware | `inputs.referenceImages` | "image 1", "image 2" in array order. |

App notes: switching to a model with fewer slots marks extras **Not used**; switching to a model with none (4.0, 3.0) turns `@` mentions into plain text, and a prompt that still mentions an inactive image is blocked (doc).

**Give every reference a job.** Ideogram's own example: "Place the bottle from @img_1 on the table in @img_2. Keep the bottle label visible." (doc)

## Reusing previous generations

- **Use as reference** from an image's menu, or `@`-search the Library (doc).
- **Recreate** restores a result's settings; **Reuse prompt** brings back text and references but not the full configuration (doc).
- A seed is not a saved image or identity lock (doc). Same seed + same everything reduces variation; it never survives a model switch.
- To reproduce text-to-image: resend the **effective prompt** (`data[].prompt` / ComfyUI `final_prompt`) with Magic Prompt off and the same seed, size and quality (host). For edits: same images in the same order, same prompt, settings and seed (host).

## Character consistency

Ideogram's documented recipe (doc): choose the model → add **one to five clear images** of the character ("Shots of the face from a few angles work best") → describe the new scene and refer to the character by its tag → reuse the same references for every later image.

Continuity pack (workflow) — attach only what a given shot needs:

| Reference | Controls | Exclude |
|---|---|---|
| Neutral face view + three-quarter view | identity | source background |
| Full-body costume | wardrobe silhouette, details | donor pose |
| Prop sheet | prop design, scale | hands holding it |
| Location still | architecture, palette, light direction | people in it |

Plus a short written identity line (distinguishing features: "short black curls, narrow scar through the left eyebrow, ochre raincoat") repeated in every prompt.

With references attached, keep the prompt focused on **what changes** (doc). Don't re-caption a face the reference already shows.

Ideogram's saved **Characters** feature belongs to Ideogram 3.0 Character — not a 4.5 slot system (doc).

## Style consistency

4.5 has no style presets, style-reference images or palette control (those are 3.0) (doc). Hold style with:
- a fixed style sentence or JSON `style_description` block reused verbatim,
- the same global `color_palette` hex list,
- the same quality tier and size,
- the same location/style reference image attached each time (state it supplies "only palette, light and texture").

## Multi-shot storyboard workflow (workflow — not native temporal continuity)

1. Approve character, costume, props and environment before generating coverage.
2. One shot per run; never describe several events in one image.
3. Reuse the same approved identity references every shot.
4. Keep the style/palette block identical.
5. Change framing, pose and gaze explicitly per shot.
6. Track screen direction and eyelines in a separate shot list (e.g. "travels left→right; looks screen-right").
7. **Precise Edit** for local fixes; **regular reference generation** when the camera angle or whole scene changes.
8. Check each accepted shot against the original reference pack, not only the previous shot — drift compounds.
9. Generate variants (new poses) from the original, not from the previous result; chained regular edits stack re-renders (host: Runware).

Shot manifest to archive per frame: model + endpoint · effective prompt · seed · size · quality · magic_prompt · references in order · mask file · accepted output · date.

## Pose changes from a skeleton (host-specific)

Runware documents a pattern: image 1 = the original photo, image 2 = an OpenPose skeleton on a canvas the same size, positioned at the body; pass the original's width/height; prompt "Change only her arm pose to match the pose skeleton in image 2: … Keep the same model, face, hair, outfit, lighting, camera framing and background." Name sides from the subject's point of view and use words for palm direction. Whether pose conditioning is native to Ideogram or just a reference image that happens to work is not stated (unverified — confirm on your platform).

## Video and animation

| Requested | Status on 4.5 |
|---|---|
| Duration, FPS, motion intensity | Not applicable — still images |
| Timed pan / dolly / orbit | No parameter; describe the visual evidence of motion in one frame |
| Lens / viewpoint | Prompt description only |
| Image-to-video, multi-shot video continuity | Separate video model |

Handoff (workflow): approve a keyframe in Ideogram → export PNG → feed it as the first frame of a separately documented video model. Keep the Ideogram prompt about **appearance**; put **what changes over time** in the video prompt. Don't copy video-model fields into an Ideogram request.
