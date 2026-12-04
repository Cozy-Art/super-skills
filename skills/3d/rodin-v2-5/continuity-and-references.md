# Rodin Gen-2.5 — Continuity and References

## Reference types

| Reference | Call | How |
|---|---|---|
| Object views (main) | `/rodin` | `images` 1–5 + `image_label` |
| Size / proportion | `/rodin` | `bbox_condition` [W, H, L] |
| Rest pose | `/rodin` | `TAPose: true` |
| Style for an existing mesh | `/rodin_texture_only` | `image` + `reference_scale` + `escore` |
| Parts reference | `/bang` | `image`, `reference_scale`, `escore` |
| Rig template choice / skeleton description | `/rigging` | optional `image` (else source image, else clay preview) |
| Motion | `/rigging` | `animation_preset` (stock) or `animation_files` (your FBX) |
| Character / voice / camera refs | — | not supported |

## Consistency across a set

- Same `seed` + same images + same settings = reproducible result. There's no other memory between calls.
- For a family of props, keep the tier, `material`, `texture_mode`, `mesh_mode`, face budget and `bbox_condition` ratio the same. Generate every source image in one style first.
- To restyle many meshes as one set, run `/rodin_texture_only` with the same style image on each.
- Edit, Partial Redo and Part Refine are web-app only. There's no edit-in-place for Gen-2.5 over the API, so rerun instead.

Keep a per-asset record: source images and labels, prompt, tier, seed, mesh settings, texture settings, bbox, `asset_id`, follow-up task IDs, and the stored files.

## Multi-asset pipeline for a scene

1. Make clean views of each asset in the scene's style with an image model: front at minimum, plus back and side if you can.
2. Rodin image-to-3D with labels. Set `TAPose` for characters and `bbox_condition` for real proportions.
3. BANG anything with separately moving parts (doors, wheels, held props), using `instruction` to say which.
4. Rig characters and creatures, pulling the clips you need in the same call.
5. PolyGen a light copy for background or real-time use.

## Rigging and animation

Rodin meshes are static, and time only enters through rigging.

- **Templates:** `auto` (the default; picks among human, quadruped, bird, dragon and kaiju from the image) or a named one, or `custom`.
- **Custom skeletons:** either describe them in words (`skeleton_description`, e.g. "add a 10-bone tail and two ear bones") or give an exact `hierarchy` of up to 256 bones.
- **Skinning:** `shell` (default) or `core`.
- **Clips:** up to 10 stock presets per call (e.g. `human/Walking`, `canine/Default_Canine_Run_Anim`). Fal's free `hyper3d/rigging/animations` endpoint lists the library by category (human, canine, bird, fish, hooved, lizard, rodentia, seaturtle). Or send up to 10 of your own FBX clips (one clip each, ≤25 MiB, matching skeleton; the docs table Unity Humanoid at 59 bones and ActorCore/CC at 101). `in_place: true` exports looping presets in place.
- **Orientation:** +Y up, +Z forward, right-handed. Fix it before rigging, because the rig step won't rotate the model.
- **Output:** GLB (default), FBX or USDZ. Fal also returns one GLB per clip.
- **Web-app only:** interactive animation tweaks, plus the prompt-editing UI ("Add tail bones").

There's no timecode, keyframes, camera or audio.

## Exports

- `/rodin`: GLB (default), USDZ, FBX, OBJ, STL. The web app also exports GLTF and 3MF.
- `/rigging`: GLB, FBX, USDZ.
- `/polygen`: OBJ by default (GLB/USDZ/FBX embed textures).
- Download returns `{url, name}` pairs. URLs can expire, and files are kept 7 days.

## Migration from Gen-2

1. `tier: Gen-2` becomes a `Gen-2.5-*` level.
2. The `mesh_mode` default flips Quad → **Raw**. Set it explicitly.
3. Raw budgets roughly double (medium 150K → 500K, high 500K → 1M). The `quality_override` cap rises 1M → 2M on High+.
4. New fields: `texture_mode`, `uhd_texture`, `image_label`, `is_micro`, `is_symmetric`, `soft`, `detail_level`, `quad_normal`. The `geometry_instruct_mode` default is now `creative`.
5. Fal renames `input_image_urls` → `image_urls`.
6. Scenario retires its Gen-1/Gen-2 models on Dec 15, 2026. Hyper3D marks them Legacy with no date.
