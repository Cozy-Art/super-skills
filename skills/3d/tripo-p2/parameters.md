# Tripo P2.0 — Parameters

*Verified against Tripo's developer docs (P2 model page, P-series text-to-model and image-to-model pages, models-and-versions, changelog) and host docs (Fal, WaveSpeed, ComfyUI, 3D AI Studio, Magnific's live catalog), December 2026. Items marked "(unverified — confirm on your platform)" were not confirmed first-party.*

Model **`P2-20260801`** (alias `model_version` accepted). Added to the API Aug 2026; official launch **Sep 21, 2026**. Previous: `P1-20260311` (low-poly, no quads).

## Tripo API v3

Base `https://openapi.tripo3d.com/v3` (the docs pages; the v2→v3 migration guide calls `.ai` international and `.com` China — test `GET /v3/account/balance` on your key) · `Authorization: Bearer tsk_…` · asynchronous: create returns `data.task_id`; poll `GET /v3/tasks/{task_id}` ~every 2 s (≤1 req/s) or use webhooks (`task.completed`, `task.failed`, verify `Tripo-Webhook-Signature`). Typical 10–120 s.

### Shared generation fields (text, image, multiview)

| Field | Values | Default |
|---|---|---|
| `model` | `P2-20260801` · `P1-20260311` | required |
| `face_limit` | P2: 48–50,000 tris · 48–25,000 with `quad` · (P1: 50–20,000) | adaptive; start ≥150 simple / ≥250 complex |
| `quad` | bool (P2 only; 400 on P1) | `false` |
| `texture` | bool | `true` |
| `pbr` | bool (base color, metallic, roughness, normal; forces texture on) | `true` |
| `texture_quality` | `fast` (v3.5 only, priced as standard) · `standard` 2K · `detailed` 4K · `extreme` 8K | `standard` |
| `texture_version` | `v3.5-20260815` · `v3.0-20250812` (runs as v3.5) · `v2.5-20250123` retired (400/2015) | v3.5 |
| `delight` | bool — removes baked light; read only by v3.5 | `false` if version omitted or v3.0; **`true` if v3.5 set explicitly and delight omitted** |
| `model_seed`, `texture_seed` | int | random |
| `auto_size` | bool (real-world meters) | `false` |
| `export_uv` | bool (false = faster, smaller) | `true` |
| `export_orientation` | `+x`, `-x`, `-y`, `+y` | `+x` — leave unset if you'll post-process; convert at the end |
| `smart_low_poly`, `generate_parts`, `geometry_quality` | **not supported on P2** | — |

### Text-to-model — `POST /v3/generation/text-to-model`

| Field | Limit |
|---|---|
| `prompt` | required, ≤1,024 chars |
| `negative_prompt` | ≤255 chars |
| `image_seed` | seeds the internal text-to-image stage |

### Image-to-model — `POST /v3/generation/image-to-model`

| Field | Values | Default |
|---|---|---|
| `input` | **string**: a `file_token` (from `/v3/files`), a public image URL, or a `task_id` from a prior `text_to_image` / `image_to_image` task (≤7 days) | required |
| `texture_alignment` | `original_image`, `geometry` | `original_image` |
| `orientation` | `default`, `align_image` (texture must be on) | `default` |
| `enable_image_autofix` | bool (enhance low-quality input) | `false` |

Images: PNG, JPEG, WebP; ≤20 MB; ≥256×256 recommended (Tripo tutorial: ≥2,048 px). Base64 is rejected — upload first. Uploads: body ≤20 MB, multipart ≤200 MB, ~10 uploads/min.

### Multiview-to-model — `POST /v3/generation/multiview-to-model`

`inputs` in exactly one form (never mixed):
1. View-key objects: `[{"front": "<url|file_token>"}, {"left": …}, {"back": …}, {"right": …}]` — order free, canonicalized to front, left, back, right.
2. Legacy positional array of exactly 4 strings, `""` to skip.
3. `[{"task_id": "<image_to_multiview or edit_multiview task>"}]` (≤7 days).

Front required; ≥2 images; PNG/JPEG/WebP; ≥256×256 recommended. Plus `texture_alignment`, `orientation`.

### Outputs

`output.model_url` (GLB for triangles; **FBX for quad**), `output.rendered_image_url`, `credits_consumed` (decimal), `created_at`, `completed_at`, `files_expired` / `files_expire_at`. **Retention 7 days** (from Dec 1, 2026) — re-query for fresh links, store your own copies.

### Limits and errors

| | |
|---|---|
| Concurrency | P-series 5 parallel tasks (code 2000 when exceeded); ~200 generations/min (code 1007) |
| 400 / 2015 | retired `v2.5-20250123` string |
| 400 / 2006 | chained task's files expired |
| 400 | `quad` sent to P1 |

## Pricing (Tripo, pay-as-you-go)

| P2 task (text, image or multiview — same price) | Credits | ¥ |
|---|---|---|
| No texture | 100 | 7.00 |
| Standard (or `fast`) | 110 | 7.70 |
| Detailed (4K) | 120 | 8.40 |
| Extreme (8K) | 130 | 9.10 |

1 credit = ¥0.07 from Dec 1, 2026. Quad has no separate price. Roughly 5–10× an H3.1 call (H3.1 text untextured ¥0.70). Post-processing: rig-check free; auto-rig ¥1.75; retarget ¥0.70 per animation; retopology v3.0 35 credits (tri) / 40 (quad); Smart UV 20 credits (≤80,000 tris input).

## Routes

| Route | P2 ids | Inputs | Notable differences | Price |
|---|---|---|---|---|
| Tripo API v3 | `P2-20260801` | text, image, multiview | Full surface | above |
| Fal | `tripo3d/p2/text-to-3d`, `tripo3d/p2/image-to-3d` | text, image | **no P2 multiview**; `image_url`; `delight` default true; returns `task_id` for Fal rig | $1.00 / 1.10 / 1.20 / 1.30 by texture tier |
| WaveSpeed | `tripo3d/p2/{text,image,multiview}-to-3d` | all | `image`, `images[]` (F, L, B, R order); also H3.5, rig, animate, convert | $1.20 / 1.32 / 1.44 / 1.56 |
| ComfyUI partner nodes | `TripoPSeriesTextToModelNode` ("P2") + image/multiview nodes | all | `texture` combo none/standard/detailed/extreme (no `fast`); seeds default 42; `compress_geometry` (no effect on quad) | Comfy credits |
| Magnific (`tripo-p2`, `models3d_generate`) | image only (1–4) | **no text, no quad toggle, no 8K**; `faceLimit` 100–50,000 default 10,000; `textureQuality` none/standard/detailed; `rig` | Magnific credits |
| 3D AI Studio | `/v1/3d-models/tripo/{text,image,multiview}-to-3d/p2/` | all | `texture_model` "3.0"/"3.5", `lighting_removal`; says `export_uv`/`compress` not accepted; results 24 h | 200 credits + 20/40/60 |
| Replicate / Runware | — | — | no P2 | — |

## Migration

| From | Change |
|---|---|
| API v2 `POST /v2/openapi/task` + `type` | `/v3/generation/{text,image,multiview}-to-model` + `model` |
| `image_token`, base64 | upload to `/v3/files`; image-to-model `input` = file_token or URL |
| `consumed_credit`, `create_time` | `credits_consumed` (decimal), `created_at` |
| P1 | add `quad`, PBR tiers incl. 8K, texture v3.5 + `delight`; face cap 20k → 50k tris; price rises to 100+ credits |
| H3.1 | drop `smart_low_poly`, `generate_parts`, `geometry_quality`; expect far fewer faces, cleaner topology |
| Texture defaults (changed Nov 2026) | send `texture_version` and `delight` explicitly |
| 24 h URLs | 7-day retention; store outputs |
