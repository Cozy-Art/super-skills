# Rodin Gen-2.5 — Best Practices

Evidence labels: **(doc)** Hyper3D docs/changelog · **(host)** Fal, Scenario, WaveSpeed docs · **(community)** reviews and guides · **(workflow)** recommended practice.

Hyper3D publishes little prompt advice; most craft comes from hosts and testers.

## 1. Reference views

- One object, front-facing, centered, whole object in frame, neutral background, even light (host + community).
- Multi-view beats single-view. Use 3–5 views (host), labeled with `image_label` so the model knows which is the back (doc).
- Same pose, light and scale in every view (workflow).
- Thin parts (springs, a second arm) go missing when references don't show them clearly. Add views, raise the tier (community).
- Generated references can lose material qualities (matte came back glossy in one test). Name the material, or use real photos (community).
- Leave `prompt` empty for image-to-3D unless orientation is wrong (doc).
- If Rodin's cutout eats edges, supply your own alpha and set `use_original_alpha: true` (doc).

## 2. Text prompts

- Pattern: **object + use + main parts + colors/materials** (host).
- Name the use ("for a mobile game", "village prop") so scale and style land (host).
- One object. Write it like a single product shot, since it becomes an image first. Keep it clear of image-filter triggers (doc).
- No negative prompt exists. Put exclusions in as words (doc).
- `soft: true` for rounded, toy-like forms (doc).

## 3. Settings choices

| Need | Setting |
|---|---|
| Iterate cheaply | Extreme-Low / Low, or Fal fast; same seed for the promotion (host) |
| Exact face count | `quality_override`; Rodin hits targets closely (community) |
| Anything to be rigged | `TAPose: true`, `mesh_mode: Quad` (doc + workflow) |
| Relighting in a scene | `texture_delight: true` (doc) |
| Hero texture | HighPack + `uhd_texture` (8K) or `texture_mode: extreme-high` + HighPack (12K) — save for heroes |
| Proportions | `bbox_condition` ratio, e.g. [50,180,30] for a person; units are unstated (doc) |
| Faithful vs creative | keep the default `creative`; `faithful` is experimental (doc) |

## 4. Recommended combinations (untested)

- **Hero prop / film asset:** High, 3–5 labeled views, PBR, Raw `quality: high` (1M), HighPack + `uhd_texture` (8K), `texture_delight`. Add `quad_normal` or a PolyGen pass if it needs editing.
- **Maximum close-up:** Extreme-High, `texture_mode: extreme-high` + HighPack (12K). `is_micro` only if you'll actually use the 10M mesh. Cost 0.5 + 0.5 + 2.0 credits.
- **Clean quad asset to animate/edit:** `mesh_mode: Quad`, `quality_override` 50,000–200,000, `TAPose` for characters, then rigging.
- **Background / real-time:** PolyGen `face_count` 2,000–8,000 Quad, or Fal fast at 20K triangles.
- **Creature with extra anatomy:** rigging `bone_template: custom` + `skeleton_description`.

## 5. Failure modes

| Symptom | Fix |
|---|---|
| Old-looking, weak result | `tier` missing (ran Gen-1/1.5) |
| Triangles instead of quads | `mesh_mode: Quad` |
| Mushy or wrong back | add a `B` view |
| Missing thin parts | more views, higher tier, clearer reference |
| Gloss/matte wrong | name the material; real photo |
| `IMAGE_CONTENT_VIOLATION` (text) | reword; it's the intermediate image |
| `API_OBJECT_NOT_FOUND_ON_IMAGE` | crop tight, plain background |
| 201 but nothing arrives | read the `error` field |
| `NO_SUCH_TASK` | status uses `subscription_key`, download uses `uuid` |
| Rig twisted / sideways | re-orient to +Y up, +Z forward before rigging |
| Rig has no materials | asset had no confirmed textures |
| Custom FBX clips fail | one clip per file, ≤25 MiB, skeleton must match the rig |
| Files gone | 7-day retention; download immediately |
