# Tripo P2.0 — Continuity and References

## Reference types

| Reference | How | Notes |
|---|---|---|
| Single shape reference | image-to-model `input` | The main lever |
| Multiview | multiview `inputs` view keys | Fixes backs and holes |
| Generated views | `/v3/generation/image-to-multiview` (or `edit-multiview`) → `[{"task_id": …}]` | 2D concept → 4 views → mesh, no re-upload |
| Generated concept | `/v3/generation/text-to-image` (e.g. `seedream_v5`, `banana_pro`, `chat_image_2.5_flare`) → image-to-model `input` = that task_id | Approve the picture before paying P2 prices |
| Texture fidelity | `texture_alignment: "original_image"` | vs `"geometry"` |
| Lighting cleanup | `delight: true` (v3.5) | |
| Seeds | `model_seed`, `texture_seed`, `image_seed` (text only) | Same seed + same input = same output |

## Series consistency (characters, props, kits)

1. Lock a 2D turnaround (front, left, back, right) first; reuse those exact images for every rerun.
2. Pin everything: `model: "P2-20260801"`, `texture_version: "v3.5-20260815"`, explicit `delight`, fixed `model_seed` (Tripo recommends pinning versions for production).
3. Shape first, skin second: approve geometry with `texture: false, pbr: false` (100 credits), then texture (via `/v3/models/texture` — its fields weren't verified here; or rerun with the same `model_seed`).
4. Hold `face_limit`, `quad`, `texture_quality` and `texture_alignment` constant across a set.
5. Colourways: keep `model_seed`, vary `texture_seed`.
6. Regional fixes: Mesh Edit (select a region, regenerate) exists in the Tripo Studio web app; no API endpoint found.
7. Store every output yourself — assets expire after 7 days.

Per-asset record: model · input images (view keys) or prompt + negative · seeds · face_limit · quad · texture settings · task_id · credits · stored file.

## Rigging and animation

P2 has no timeline; motion comes from Tripo's animation endpoints:

| Step | Endpoint | Key fields |
|---|---|---|
| Check | `POST /v3/animations/rig-check` (free) | returns `riggable` + recommended `rig_type`; accepts GLB, FBX, OBJ, STL |
| Rig (¥1.75, ~30 s) | `POST /v3/animations/rig` | `model` `v3.0-20260909` (humanoid, recommended) / `v2.5-20260210` (non-humanoid) / `v1.0-20240301` (biped); `rig_type` biped (default), quadruped, hexapod, octopod, avian, serpentine, aquatic, others (v3.0); `spec` tripo (default), mixamo, + actorcore, unity, unreal, vrm (v3.0 biped); `out_format` glb/fbx |
| Retarget (¥0.70 each) | `POST /v3/animations/retarget` | `animation` or `animations` (≤5), e.g. `preset:walk`, `preset:quadruped:walk` (v3.0/v2.5 rigs), `preset:biped:walk` (v1.0); `out_format`; `export_with_geometry` (true); `animate_in_place` (false) |

Quick chain for a game character: image-to-model → rig-check → rig (`v3.0-20260909`) → retarget (~165 credits total, Tripo quick-start). The docs list v1.0 as the rig default but say an omitted model on a biped rigs as v3.0 — send it explicitly. Preset names beyond `walk` weren't verified.

## Post-processing and export

- Segment into parts: `/v3/mesh/segment` (v2.0 default) or `/v3/mesh/smartsegment` (P2 has no `generate_parts`).
- Retopology v3.0 (quad 40 credits) and Smart UV (20 credits) endpoints.
- `POST /v3/models/convert`: GLTF, USDZ, FBX, OBJ, STL, 3MF; `texture_format` (PNG, JPEG, WEBP, TIFF, OPEN_EXR, HDR …); `fbx_preset` blender (default), 3dsmax, mixamo; `texture_packaging: "zip"` for FBX.
- Orientation: leave `export_orientation` unset during post-processing; convert orientation last.

## Not applicable

Camera, shot framing and duration don't exist for 3D generation. The nearest controls are `orientation` / `export_orientation` and the preview render (`rendered_image_url`).
