# Rodin Gen-2.5 — Parameters

*Checked against Hyper3D's API docs (Gen-2.5, Rigging) and host docs (Fal, WaveSpeed, Krea, Scenario, ComfyUI) in December 2026. Items marked "(unverified — confirm on your platform)" were not confirmed against Hyper3D's own docs.*

Official API: `https://api.hyper3d.com/api/v2/…`. Requests are multipart form with a Bearer key, and arrays are sent as repeated fields. The **Basic API** (Creator plan) covers only `Gen-2.5-Extreme-Low` and `-Low`, plus rigging. The **Full API** (Business and Unlimited plans) covers everything.

## `POST /api/v2/rodin`

| Field | Values | Default |
|---|---|---|
| `tier` | `Gen-2.5-Extreme-Low`, `-Low`, `-Medium`, `-High`, `-Extreme-High` | **`Regular` = Gen-1/1.5**. Always send it |
| `images` | 1–5 files, order kept, same object in each | — (omit for text-to-3D) |
| `prompt` | ≤1,024 chars; required for text-to-3D, optional for image-to-3D (Hyper3D recommends omitting it there) | — |
| `image_label` | one per image: `F FL FR B BL BR L R U D ?` | `?` |
| `use_original_alpha` | bool, keep your own cutout | false |
| `seed` | 0–65535 | random |
| `mesh_mode` | `Raw` (triangles), `Quad` | **`Raw` on Gen-2.5 tiers** |
| `quality` | `high`, `medium`, `low`, `extra-low` | `medium` |
| `quality_override` | 500–2,000,000. Up to 2M on High/Extreme-High, 1M on other tiers, 200K in Quad | — |
| `geometry_file_format` | `glb`, `usdz`, `fbx`, `obj`, `stl` | `glb` |
| `material` | `PBR`, `Shaded`, `All`, `Hybrid`, `None` | `PBR` |
| `texture_mode` | `legacy`, `extreme-low`, `low`, `medium`, `high`, `extreme-high` | follows the tier (Extreme-High → `high`) |
| `addons` | `["HighPack"]` | `[]` |
| `uhd_texture` | bool; sharpens base color only | false |
| `hd_texture` | bool; super-resolution pass | false |
| `texture_delight` | bool; strips baked light | false |
| `geometry_instruct_mode` | `creative`, `faithful` (experimental, not for production) | `creative` |
| `TAPose` | bool; T/A rest pose | false |
| `bbox_condition` | 3 ints [width, height, length]; units not stated, so treat as proportions | — |
| `is_symmetric` | `symmetric`, `balanced`, `asymmetric`, `unknown` | `unknown` |
| `soft` | bool; smooth edges | false |
| `detail_level` | 1–3 | unset |
| `quad_normal` | bool; bake detail into a normal map on a lighter quad mesh | false |
| `is_micro` | bool; extra mesh of up to 10M faces. **Extreme-High only**, otherwise `INVALID_REQUEST`. Docs advise leaving it unset | false |
| `preview_render` | bool; adds a render to downloads (ignored in fast mode) | false |

### Face budgets (`quality`)

| `quality` | Quad | Raw |
|---|---|---|
| `high` | 50,000 | 1,000,000 |
| `medium` | 18,000 | 500,000 |
| `low` | 8,000 | 60,000 |
| `extra-low` | 4,000 | 20,000 |

### Texture resolution (base color)

| `texture_mode` | none | `uhd_texture` | HighPack | HighPack + `uhd_texture` |
|---|---|---|---|---|
| extreme-low … high | 2K | 4K | 4K | 8K |
| extreme-high | 6K | 6K | 12K | 12K |

On Gen-2.5, **HighPack is texture-only** (2K→4K). It doesn't change geometry or add a high-poly model, and it needs high-resolution export access. The Gen-2.5 doc lists no separate charge for it, while Hyper3D's API marketing page says "from +1" and older Fal pages promise high-poly too. That conflict is unresolved.

### Fast mode

Fast mode runs automatically when all four hold: the tier isn't Extreme-High, the format is glb/fbx/usdz, `mesh_mode` is `Raw`, and `quality_override` is ≤20,000.

## `POST /api/v2/rigging`

| Field | Values | Default |
|---|---|---|
| `asset_id` / `model` | exactly one. `asset_id` = a confirmed Rodin task you own (Generate Texture assets aren't supported). `model` = obj, glb, stl, fbx, usd, usda, usdz, usdc | — |
| `image` | optional JPG/PNG/WebP. Overrides the reference used for `auto` template choice and for `skeleton_description`. With no image, a clay preview is rendered | — |
| `bone_template` | `auto`, `human`, `quadruped`, `bird`, `dragon`, `kaiju`, `custom` (case-sensitive). `auto` picks the closest of the five presets from the image | `auto` |
| `hierarchy` | `custom` only. JSON array of 1–256 nodes: unique `name`, `parent` index (−1 = root), optional positive `length`, no cycles. Can't be combined with `skeleton_description` | — |
| `skeleton_description` | `custom` only. Plain text, no stated length limit. Can't be combined with `hierarchy` | — |
| `skinning_method` | `shell`, `core` | `shell` |
| `animation_preset` | up to 10 distinct stock IDs (e.g. `human/Walking`) | — |
| `animation_files` | up to 10 FBX, ≤25 MiB each, one clip each, matching the rig. Can't be combined with presets or `in_place` | — |
| `in_place` | bool; looping presets exported in place | false |
| `geometry_file_format` | `glb`, `fbx`, `usdz` | `glb` |

- Orientation: right-handed, **+Y up, +Z forward**, +X to the character's left. The model is centered and scaled but **not rotated**.
- Rigging never generates or replaces textures. Assets without confirmed textures rig without materials.
- The docs include an FBX skeleton table for custom clips, e.g. Unity Humanoid (59 bones) and ActorCore/CC (101 bones, Y-up, cm).
- Cost: 0.5 credits per submission, repeats included. The charge is reserved on submit and released on failure.

## Other follow-up APIs

These weren't re-checked this pass: from secondary sources; unverified.

- **`/bang`** (BANG to Parts, 0.5 cr): `asset_id`, or `model` + `image`. `strength` 1–12 (default 5; higher = more pieces), `instruction` (text-guided split), `prompt`, `mesh_mode` (Raw), `quality_override` as a total budget across parts (defaults 18K Quad / 150K Raw; Quad ≤50K), `escore` (3.5), `reference_scale` (0.5), `seed`, `material`, `resolution` Basic/High, `geometry_file_format`.
- **`/polygen`** (low-poly, 0.5 cr, Full API, labelled Legacy): one of `asset_id` | `model` | `images` (1–5 + `image_label`) | `prompt`. Also `face_count` 200–10,000, `mesh_mode` Quad (default) / Raw / NGon, `transfer_texture` (true), `material` (None), `resolution`, `texture_mode` (medium), `uhd_texture`, `geometry_file_format` (obj). About 20 s.
- **`/rodin_texture_only`** (0.5 cr): one `image` + one `model` (OBJ/STL/glTF/GLB/FBX/USDZ), `prompt` ≤1,024, `reference_scale` 0.5–1 (1), `escore` 0–10 (3.5), `material`, `resolution`, `texture_delight`, `seed`.
- **`/rodin_agentic`** (beta; 0.5 / 1.0 / 2.0 cr for basic / standard / pro): `images` 1–5 (≤25 MiB each), optional `prompt`. The service picks the mode itself.
- **`/status`** (poll ≥5 s, back off to 30 s, honor `Retry-After`) and **`/download`** (returns a list of `{url, name}`) are free.

## Routes

| Route | Gen-2.5 id | Reach |
|---|---|---|
| Hyper3D web app | Thinking Effort levels | everything, including web-only edits; pay-by-result previews |
| Official API | `tier` field | Full API: all fields above; Basic: Extreme-Low/Low + rigging |
| Hyper3D MCP | `https://api.hyper3d.com/api/mcp` | OAuth, no published tool list |
| Fal | `fal-ai/hyper3d/rodin/v2.5` (5 tiers + `Gen-2.5-Minimum`, default High), `…/v2.5/fast`, `…/v2.5/text-to-3d/fast`; rigging `hyper3d/rigging` | `image_urls`, `quality_mesh_option` presets, `texture_mode` up to high, `enable_creative_mode`, `addons`, `bbox_condition`, `seed`; no `image_label`. No non-fast v2.5 text endpoint |
| WaveSpeed | `hyper3d/rodin-v2.5/image-to-3d`, `/text-to-3d` | no tier; `quality_and_mesh` presets, `ta_pose`, `hd_texture`, `addons` |
| Scenario | `model_rodin-hyper3d-v2-5` (+ text, fast, PolyGen) | Gen-1/Gen-2 ids shut down Dec 15, 2026 |
| Krea | `/generate/3d/hyper3d/rodin-2.5` | prompt, seed, images, texture on/off |
| ComfyUI | `Rodin3D_Gen25_Image` / `_Text` | Fast / Regular / Extreme-High modes only |
| Leonardo | `rodin-v2` (Gen-2 only) | — |
| **Magnific** | **none** | — |

## Prices

| | Price |
|---|---|
| Hyper3D credits | see above (generation 0.5; +0.5 for Extreme-High; +2.0 for extreme-high textures; rigging, BANG, PolyGen and texture 0.5 each) |
| Plans (Dec 4) | Free (previews; $1.50 per direct credit) · Creator $30/mo, Basic API · Business $120/mo, Full API, 120–240 RPM, 5 concurrent · Enterprise custom (unverified — confirm on your platform) |
| Fal | v2.5 $0.40 (+$0.80 HighPack) · fast $0.10 · text fast $0.10 · rigging $0.20 · animation list free |
| WaveSpeed | $0.48 (+$0.96 HighPack) |
| Krea | $0.40 |

## Errors

| Error | Meaning |
|---|---|
| `IMAGE_CONTENT_VIOLATION` | the text→image stage tripped a filter |
| `API_OBJECT_NOT_FOUND_ON_IMAGE` | subject too small or cluttered |
| `IMAGE_LABEL_LENGTH_TOO_LONG` | more labels than images |
| `INVALID_REQUEST` | e.g. `is_micro` below Extreme-High |
| `API_SUBSCRIPTION_PLAN_TOO_LOW` | Basic API asked for Medium+ or another Full-only call |
| `API_PARALLELISM_LIMIT_REACHED` | more than 5 concurrent tasks |
| `NO_SUCH_TASK` | wrong ID: status uses `jobs.subscription_key`, download uses `uuid` |
| 429 + `Retry-After` | throttled |
