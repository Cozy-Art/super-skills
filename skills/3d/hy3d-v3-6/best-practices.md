# Hy3D 3.6 — Best Practices

Evidence labels: **(official)** Tencent docs/product page · **(community)** host tests and guides · **(workflow)** recommended, untested.

## 1. Image-first

- Text can't take a reference and has five styles; image input is the stronger path (official limits).
- Concept image: one object, neutral background, whole silhouette, centered, >50% of frame, soft even light, no text (community).
- Multi-view for characters and anything with a hidden back; identical scale, light and background; object-relative left/right (community). Multi-view also unlocks `ao_strength` (official).

## 2. Polycount by use (community recommendations)

| Use | Faces | Texture |
|---|---|---|
| Preview / iteration | 40K–100K | 2K |
| Web / AR | 100K–300K | 2K, WebP |
| Real-time character | 200K–500K → retopo | 4K |
| Mobile / VR / Roblox | <50K, strict on | 2K |
| Hero close-up / film | 1M–2M | 8K, PNG |
| 3D print | 2M, Geometry, `stl` | — |

Face count doesn't change price on TokenHub. `face_count` is a target; `face_strict_mode: true` forces it (official).

## 3. Texture settings

- PBR on for anything you'll relight; set `tex_res` explicitly (official defaults: off, 4K).
- `bake_lighting: false` (default) keeps albedo unlit — a set stays relightable together. `true` keeps a painted concept's light (official).
- `seam_less: true` for tiling/close-up surfaces; `false` when detail matters more (official).
- `ao_strength` 0.3–0.6 with multi-view for contact shading (workflow).

## 4. Known weak spots

Small printed text and logos come out garbled — add decals in your DCC. Slow and large files (community).

## 5. Operations

Poll ~every 15 s, budget 10+ min; queue jobs (3 concurrent); download server-side within 24 h; after a timeout, query — don't resubmit (community + official).

## 6. Failure modes

| Symptom | Fix |
|---|---|
| 401 | key and host region mismatch |
| Rejected | `style` + image; `ao_strength` without multi-view; prompt + image |
| `failed` | image URL expired/private; multi-view not jpg/png; size out of range |
| Wrong back | add `back` (and side) views |
| Face count off | `face_strict_mode: true` |
| Black/flat shading in three.js (Geometry GLB) | no vertex normals — `computeVertexNormals()` |
| Lighting baked into albedo | `bake_lighting: false`, softer input light |
| Quads gone | GLB triangulates — export OBJ/FBX after retopo |
