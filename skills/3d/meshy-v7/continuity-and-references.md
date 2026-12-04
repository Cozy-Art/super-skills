# Meshy 7.1 — Continuity and References

## Reference types

| Reference | How | Notes |
|---|---|---|
| Single shape | `image_url` / `input_task_id` (Image to 3D) | main lever |
| Multi-view shape | `image_urls` 1–4, front first | fixes backs |
| Generated concept | `input_task_id` from Meshy Text to Image (e.g. with `generate_multi_view`, `pose_mode`) | 2D → views → 3D without re-uploading |
| Texture (single) | `texture_image_url` | may not fit if shapes differ |
| Texture (views) | `texture_image_urls` 1–4 (Multi-Image) | independent of geometry images |
| Texture (words) | `texture_prompt` ≤800 | not N1 |
| Shape edit | Model Edit `prompt` + `selection_face_indices` + `reference_image_urls` ≤5 | |
| Seed | none on Meshy's API (Fal returns one) | consistency comes from reusing references |

## Matched sets and series

1. Lock a 2D turnaround first (front/side/back, A-pose for characters); reuse those exact images for every rerun.
2. Geometry untextured first; approve shape.
3. Fix shape with **Model Edit** rather than rerolling (untextured standard/2k sources only).
4. Texture all pieces with Retexture using one style image (or one `texture_prompt`) and `uv_mode: "preserve"`.
5. Remesh / Convert / Resize from `input_task_id` for LODs and formats — never regenerate.
6. Hold `ai_model`, `texture_model`, `texture_resolution`, `enable_pbr`, polycount and `skeleton_template` constant across the set.

Per-asset record: references (order), prompt, ids, geometry/texture settings, task ids for each step, credits, stored files.

## Rigging and animation

- Rigging Check (1 credit) → tells you if it can rig and which `animation_type`.
- Bipeds: `skeleton_template` matched to your engine (`mixamo`, `ue5_mannequin`, …), `include_fingers` if hands matter. v2 default `mixamo` (28 bones, meters); v1 default `meshyrig` (24 bones, cm).
- Quadrupeds: `animation_type: "quadruped"`; any quadruped clip fits any quadruped rig; library lists `rig_type`.
- Animations: up to 10 `action_ids` per request merged in order; Text to Motion clips (biped) via `motion_task_id`; `post_process` for fps, USDZ, armature.
- Model must face +Z; textured humanoid ≤300k faces; send `height_meters` (no v2 default).
- No camera, timecode or beat sync — timing lives in your editor.

## Exports

GLB, FBX, OBJ (+MTL), USDZ (meters since Oct 12, 2026 — drop old ×3.28 fixes), STL, 3MF; `blend` via Remesh/Convert. v2 returns GLB only unless `target_formats` lists more.

## Migration checklists

### Meshy 7 → 7.1 (before Dec 31, 2026)
1. `ai_model: meshy-7` → `meshy-7.1` / `latest` on Text preview, Image, Multi-Image (same params, cost).
2. Keep `meshy-7` where it means texture.
3. `ultra_mode` → `geometry_resolution: "2k"`; new `"4k"` (single image/text).
4. `hd_texture` → `texture_resolution`; add a `texture_model` choice.
5. Drop `symmetry_mode`, `art_style`, `is_a_t_pose` (→ `pose_mode`), `surface_mode`, `lowpoly`, `meshy-t1`.
6. Remember `should_remesh` is false on 7.1; `remove_lighting` does nothing on 7.1.

### API v1 → v2 (before Mar 15, 2027)
1. Base URL `/openapi/v2/`; read `id` from create; poll `/openapi/v2/tasks/{id}`; results in `output`.
2. Add `texture_model` to every textured job and every Retexture.
3. Text to 3D: drop `mode` / `preview_task_id`; one call.
4. Image to 3D Smart Topology: `ai_model: meshy-t2.5` (no `model_type`).
5. Retexture renames: `text_style_prompt` → `texture_prompt`, `image_style_url` → `texture_image_url`, `ai_model` → `texture_model`, `enable_original_uv` → `uv_mode`.
6. Set `target_formats` if you need more than GLB.
7. Rigging: send `height_meters` and an explicit `skeleton_template`; check bone count/units.
8. Remove every deprecated field — v2 rejects unknown params.
