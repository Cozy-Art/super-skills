# Meshy 7.1 — Parameters

*Verified against Meshy's API changelog and the v2 migration guide, December 2026; field details from the Meshy API docs as gathered in earlier drafts (and verified in skill v1.0, Oct 2026). Items marked "(unverified — confirm on your platform)" were not confirmed first-party.*

## Model ids

| Role | Values |
|---|---|
| Geometry (`ai_model`) | `latest` (= `meshy-7.1`), `meshy-7.1`, `meshy-standard-latest` (v2), `meshy-6`, `meshy-6-lite`; Smart Topology `meshy-t2.5` (default), `meshy-t2`, `meshy-smart-topology-latest` (v2). `meshy-7` geometry → **400 after Dec 31, 2026**. Retired: meshy-5, `lowpoly`, `meshy-t1` |
| Texture (`texture_model`) | `meshy-7`, `meshy-n1`, `meshy-6-lite` (Image to 3D); `meshy-7`, `meshy-n1` (Multi-Image). v2 has no `meshy-6` texture |

v1→v2 texture mapping: 7.1 / latest / T2.5 / T2 / meshy-6 geometry → `meshy-7`; 6-lite → `meshy-6-lite`.

## API v2 basics

- Base `https://api.meshy.ai/openapi/v2/<endpoint>`; Bearer key.
- Create returns the full task object — read `id`.
- Tasks: `GET /openapi/v2/tasks/{id}`, `GET /openapi/v2/tasks?type=image-to-3d`, `GET /openapi/v2/tasks/{id}/stream`, `DELETE /openapi/v2/tasks/{id}`.
- Results in `output` (e.g. `output.model_urls.glb`, `output.texture_urls[]` with `base_color`, `metallic`, `roughness`, `normal`, `emission`); your request echoed in `input`; also `consumed_credits`, `expires_at`, `task_error`.
- Errors `{type, code, message, doc_url}`; branch on `code`: `parameter_missing`, `parameter_unknown`, `parameters_conflict`, `parameter_out_of_range`, `parameter_invalid_value`, `input_task_not_ready`, `input_task_expired`, `input_task_unsupported`, `input_file_invalid`, `rate_limit_exceeded`, `task_not_found`, `route_not_found`.
- `target_formats` default is **GLB only** in v2 (v1 returned GLB, OBJ, FBX, STL, USDZ).

## Text to 3D (`/text-to-3d`, v2 one call)

| Field | Values | Default |
|---|---|---|
| `prompt` | ≤800 chars (over → 400) | required |
| `ai_model` | see ids | `latest` |
| `texture_model` | `meshy-7`, `meshy-n1`, `meshy-6-lite` | required unless `should_texture: false` |
| `should_texture` | bool | true |
| `texture_prompt` / `texture_image_url` | one only | — |
| `enable_pbr`, `texture_resolution` | bool; `2k`/`4k`/`8k` | false; 2k |
| `geometry_resolution` | `standard`, `2k`, `4k` (7.1) | standard |
| `model_type` | `standard`, `smart-topology` (Text to 3D still reads it in v2) | standard |
| `pose_mode` | `a-pose`, `t-pose`, `""` | `""` |
| `moderation` | bool | false |

One-call tasks can't be refined (texture later via Retexture) and can't be Model-Edited. `count` > 1 → 400. Sending `mode` uses the deprecated v1-style preview/refine flow (stops Mar 15, 2027).

## Image to 3D (`/image-to-3d`)

| Field | Values | Default |
|---|---|---|
| `image_url` or `input_task_id` | JPG/JPEG/PNG/WebP, ≤20 MB, URL or data URI; or a succeeded Text/Image-to-Image task with one image | required |
| `ai_model` | geometry ids incl. Smart Topology (**no `model_type` in v2** → 400) | `latest` |
| `geometry_resolution` | `standard`, `2k` (2048³), `4k` (4096³, 7.1 only) | standard; Ultra +5 credits |
| `texture_model` | `meshy-7`, `meshy-n1`, `meshy-6-lite` | required if textured |
| `should_texture` | bool | true |
| `enable_pbr` | bool (not N1) | false |
| `texture_resolution` | `2k`, `4k`, `8k` (N1 / 6-lite 2k only) | 2k |
| `texture_prompt` ≤800 / `texture_image_url` | one only; not N1 prompt | — |
| `image_enhancement` | bool; redraws input (7.1, 6 only) | true |
| `should_remesh` | bool | **false on 7.1** (true on 6-lite) |
| `topology` | `triangle`, `quad` (not with T2/T2.5) | triangle |
| `target_polycount` | remesh 100–300,000 (30,000); T2.5 100–30,000 (15,000); T2 100–15,000 (4,000) | — |
| `auto_polycount` | bool, T2.5 only; not with `target_polycount` | false |
| `decimation_mode` | 1–4 (overrides polycount) | — |
| `save_pre_remeshed_model` | bool | false |
| `pose_mode` | `a-pose`, `t-pose`, `""` | `""` |
| `remove_lighting` | acts only on meshy-6; ignored on 7.1 | — |
| `auto_size`, `origin_at` | bool; `bottom`/`center` | false; bottom |
| `multi_view_thumbnails` | bool (only with `auto_size: true`) | false |
| `thumbnail_resolution` | `512`, `1024` | 512 |
| `target_formats` | glb, obj, fbx, stl, usdz, 3mf | v2: glb |

## Multi-Image to 3D (`/multi-image-to-3d`)
`image_urls` 1–4 of one object (front first on 7.1), ≤20 MB each; `texture_model` `meshy-7` or `meshy-n1`; `texture_image_urls` 1–4 (separate texture views, not with `texture_prompt`); `geometry_resolution` standard/2k (**no 4k**); no Smart Topology; no `prompt`.

## Retexture (`/retexture`)

| v1 | v2 |
|---|---|
| `ai_model` | `texture_model` (required) |
| `text_style_prompt` (≤800) | `texture_prompt` |
| `image_style_url` | `texture_image_url` |
| `multiview_image_urls` (1–4, front first; needs explicit meshy-7/N1) | same concept (unverified name in v2 — confirm on your platform) |
| `enable_original_uv: true` | `uv_mode: "preserve"` (`regenerate` = v1 default behaviour; `preserve` fails with `model_insufficient_uv` on thin UVs) |

Input: `input_task_id` (Text/Image/Remesh/Retexture tasks) or `model_url` (GLB/glTF/OBJ/FBX/STL, ≤400 MB by URL / 100 MB data URI). N1 handles up to 7,999,999 faces.

## Model Edit (`/model-edit`, Dec 3, 2026; v1 and v2)
`prompt` (one sentence, 1–600 chars, shape only), `input_task_id` or `model_url` (watertight GLB, no Draco), optional `selection_face_indices` (1–500,000), optional `reference_image_urls` (≤5). Output untextured GLB, expires 3 days. Accepts untextured 7.x / meshy-6 previews and image tasks, Remesh, Repair Printability, other edits; rejects 6-Lite, Smart Topology, 4K geometry, one-call Text to 3D, Retexture tasks. ≤4M faces/vertices; local edits reach ~1/16 of the longest side. 20 credits, refunded on failure. (Field limits from secondary sources — unverified this pass beyond the changelog.)

## Rigging and animation

- `POST /rigging/check` (Nov 25): 1 credit; says whether it can rig and which `animation_type`.
- `POST /rigging`: `input_task_id` (textured humanoid ≤300k faces) or GLB `model_url` facing +Z; `height_meters` (v1 default 1.7; **send it** in v2); `skeleton_template` (e.g. `mixamo`, `ue5_mannequin`; also reported `unity_humanoid`, `maya_human_ik`, `blender_rigify_basic_human`, `max_biped`, `cc5_hd_neutral_base`, `daz_genesis9`, `meshyrig` — full list unverified) — **v1 default `meshyrig`, v2 default `mixamo`**; v2 files without fingers have 28 bones in meters (v1: 24 bones, cm, root scale 0.01); `include_fingers: true`; `animation_type: "quadruped"` for four-legged animals (walking/running included). 5 credits. Returns walking + running clips. 422 = not riggable.
- `POST /animations`: `rig_task_id` + one of `action_id`, `action_ids` (1–10, merged in order), `motion_task_id` (Text to Motion, biped only); `post_process` `change_fps` (24/25/30/60), `fbx2usdz`, `extract_armature`. 3 credits per action.
- `GET /animations/library` (free): `search`, `category` (`WalkAndRun`, `BodyMovements`, `DailyActions`, `Fighting`, `Dancing`), `rig_type` biped/quadruped.
- Text to Motion: `prime` (10 cr, FBX) / `swift` (3 cr, BVH); prompt ≤400; 2–10 s.

## Credits (Meshy API)

| Job | Credits |
|---|---|
| 7.1 / latest / meshy-6 mesh only | 20 |
| …textured 2K/4K · 8K | 30 · 35 |
| Ultra geometry (2k/4k) | +5 |
| 6-lite mesh / textured | 5 / 15 |
| Smart Topology T2 / T2.5 | 15 web (changelog once said 5 for T2 — check `consumed_credits`) |
| Retexture 2K/4K · 8K · N1 | 10 · 15 · 10 |
| Model Edit | 20 |
| Rigging · Rigging Check | 5 · 1 |
| Animation | 3 per action |
| Remesh · UV unwrap · Convert · Resize | 5 · 5 · 1 · 1 |
| Auto Split · Relief | 10 · 20 |

Free accounts get 402 on the API. Rate limits: 20 req/s (Pro–Studio), 100 (Enterprise); concurrent tasks Pro 10, Premium 30, Studio 60, Ultra/Enterprise 100+; 429 with `Retry-After`.

## Routes

| Route | 7.1 | Texture models | Smart Topology | Notes |
|---|---|---|---|---|
| Meshy API v2 | yes | all three | T2.5, T2 | target here |
| Meshy API v1 | yes | via `texture_model` | `model_type` + id | frozen Jan 15, stops Mar 15, 2027 |
| Meshy CLI (`meshy-cli` 0.8.9) | yes | `--texture-model` | default T2.5 | rigging flags limited (use `--data`) |
| Meshy MCP (local / `https://mcp.meshy.ai/mcp`) | yes | v0.6.0 predates N1 | T2 | |
| Fal | `fal-ai/meshy/v7.1/image-to-3d`, `/multi-image-to-3d` | `texture_model` on single only | separate endpoints | no 7.1 text, no Retexture; inline rig/animate ($0.80 base, +$0.20 tex, +$0.20 rig, +$0.12 anim) |
| Magnific (`models3d_generate`) | `meshy-7.1` | not exposed (no N1) | T2 only | own rig/remesh/retexture tools |
| Web app | High Detail 7.1 | toggle | T2.5 | Ultra 2K default on paid; text-to-3D page may be stale |
