# Hy3D 3.6 — Parameters

*Verified against Tencent Cloud's Hy3D 3.6 API guide (TokenHub), December 2026; host details from their docs as gathered in earlier drafts. Items marked "(unverified — confirm on your platform)" were not confirmed first-party.*

## TokenHub (official)

- Submit: `POST https://tokenhub-intl.tencentcloudmaas.com/v1/api/3d/submit`
- Query: `POST https://tokenhub-intl.tencentcloudmaas.com/v1/api/3d/query` with `{model, id}`
- China host: `https://tokenhub.tencentmaas.com/v1/api/3d/...` — keys are region-bound (unverified — confirm on your platform)
- Header: `Authorization: Bearer <API key>`; JSON body
- Concurrency: 3 tasks by default. Job `id` valid 24 h.

| Field | Type | Values | Default | Notes |
|---|---|---|---|---|
| `model` | string | `hy-3d-3.6` | `hy-3d-3.6` | |
| `prompt` | string | ≤1,024 UTF-8 chars ("positive prompt in Chinese" per EN guide) | — | not with any image |
| `image_url` | string | jpg/jpeg/png/webp; sides 128–5000 px; <10 MB | — | front view in multi-view |
| `image_base64` | string | same formats/sides; ≤6 MB | — | not with `image_url` |
| `multi_view_images` | array | `{view_type, view_image_url}`; `back`, `left`, `right`, `top`, `bottom`, `left_front`, `right_front`; one per view; jpg/png only; sides 128–5000 | — | front + ≥1 view (≤8 images) |
| `generate_type` | string | `Normal` (textured), `Geometry` (white model) | `Normal` | case-sensitive |
| `face_count` | int | 1,000–2,000,000 | 2,000,000 | a target unless strict |
| `face_strict_mode` | bool | | not stated | forces the target |
| `style` | string | `qinghuaci`, `china_style`, `sculpture`, `cartoon`, `cyberpunk` | `""` | text input only (both modes) |
| `enable_pbr` | bool | | false | Normal only; metallic/roughness/normal |
| `seam_less` | bool | true = fewer seams, false = more detail | false | Normal only |
| `tex_res` | string | `2k`, `4k`, `8k` | `4k` | Normal only |
| `tex_fmt` | string | `png`, `jpeg`, `jpg`, `webp` | `jpeg` | Normal only |
| `bake_lighting` | bool | bake input-image lighting into texture | false | Normal only |
| `ao_strength` | float | 0–1 | 0 | Normal + multi-view only |
| `result_format` | string | one of `stl`, `usdz`, `fbx` | Normal: OBJ + GLB; Geometry: GLB | one extra format |

Submit response: `id`, `request_id`, `object: "3d_job"`, `created_at`, `status`. Query response adds `completed_at` and `data[]` of `{type, url, preview_image_url}`; status `queued` / `in_progress` / `completed` / `failed`.

No seed, negative prompt, weights, LowPoly, Sketch or polygon type. `enable_fbx_url` appears in one note but isn't defined (unverified — confirm on your platform).

## Price and speed

- TokenHub: 25–75 credits per job ≈ $0.50–$1.50, 20% off at launch (unverified — confirm on your platform).
- Typical: textured PBR at ~2M faces 6.5–7.5 min; geometry ~3 min; 4–9 min overall (community).
- Sizes: 2M + 8K PBR ≈ 65–96 MB GLB; 500K/4K ≈ 20–30 MB; geometry 2M ≈ 36 MB.

## Routes

| Route | Id | Inputs | Notes | Price |
|---|---|---|---|---|
| TokenHub | `hy-3d-3.6` | text, image, multi-view | full field set | above |
| PoYo | `hunyuan-3d/v3.6/text-to-3d`, `/image-to-3d` | all | renames: `image_urls` (front), `back_image_url` … `right_front_image_url`, `texture_resolution`, `texture_format`, `seamless_texture`; some errors HTTP 200 with `code: 400` | text $2.00 / $0.80 geo; image $1.40 / $0.60; multi $2.00 / $0.80 |
| Scenario | Hunyuan 3D 3.6 Pro (+ Multiview) | image only | faces 40K–2M (default 500K), Exact Face Count | 100–200 CU |
| fal | listed `hunyuan-3d/v3.6/image-to-3d` | image | schema not verified | not shown |
| 3D AI Studio (app + MCP) | Hunyuan 3.6 | all, up to 8 views | app defaults 8K, PBR on | 70 / 30–40 credits |
| Flixly | `hunyuan-3d-v3-6` | front + 3 | GLB only; presets 100K–2M | — |
| Tencent web creator | — | all | 5 free/day; PartGen 2.0, PolyGen 2.0, rigging, motion | — |
| Magnific, Runware, Krea | 3.1 Pro only | — | no 3.6 | — |
| Legacy `ai3d` API (`SubmitHunyuanTo3DProJob`) | 3.0 / 3.1 only | — | hosts follow-on tools | — |
| Open weights | Hunyuan3D 2.1 | image | far below 3.6; community licence (reported EU/UK/KR exclusions) | free |

## Follow-on tools (legacy ai3d API; whether they accept 3.6 meshes isn't documented)

| Tool | Action |
|---|---|
| `SubmitReduceFaceJob` | smart topology (mostly quads) |
| `SubmitHunyuan3DPartJob` | part splitting |
| `SubmitHunyuanTo3DUVJob` | UV unwrap |
| `SubmitAutoRiggingJob` | rig + skin |
| `SubmitHunyuanTo3DMotionJob` | text-to-motion |
| `SubmitTextureTo3DJob` | retexture a mesh |
| `Convert3DFormat` | format conversion |

Billed separately; one textured asset through all steps ≈ 155 credits ≈ $3.10 (unverified — confirm on your platform). Note GLB export triangulates quads — take OBJ/FBX after retopo.
