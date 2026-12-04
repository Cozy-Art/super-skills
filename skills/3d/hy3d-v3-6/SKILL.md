---
name: hy3d-3-6-prompts
description: Build inputs and API requests for Tencent Hunyuan Hy3D 3.6 (model hy-3d-3.6 on Tencent Cloud TokenHub; also PoYo, Scenario, fal, 3D AI Studio), released Nov 27, 2026 — image-, multi-view- or text-to-3D with up to 2,000,000 faces and 2K/4K/8K PBR textures, five text style presets, geometry-only mode, baked-lighting and seamless-texture options. Use whenever a user mentions Hy3D, Hy3D 3.6, Hunyuan3D 3.6, Hunyuan 3D, hy-3d-3.6, TokenHub 3D, or wants high-poly film or hero assets, characters from a turnaround, props from concept art, 3D-print geometry, or a Tencent pipeline into smart topology, parts, UV, rigging and motion. Also use when migrating Hunyuan 3D 3.0/3.1 PascalCase requests. Do not guess fields — 3.6 has no LowPoly, Sketch or quad option, text and image can't be combined, and the default 2M faces makes huge files.
---

# Hy3D 3.6 — 3D Asset Skill

Hy3D 3.6 (`hy-3d-3.6`, Tencent Hunyuan, Nov 27, 2026) makes **static, triangulated, high-poly meshes** (1K–2M faces) with optional PBR (2K/4K/8K) from **one image**, **a front image plus up to 7 views**, or **text**. Closed weights; hosted on Tencent Cloud **TokenHub** (async submit/query). Retopology, parts, UVs, rigging and motion are **separate Tencent tools**.

## The Rules That Override Everything

1. **Image-first.** Text can't be combined with an image and gets only five style presets. For any specific look, make a concept image or turnaround first and use image / multi-view input.
2. **Exactly one source:** `prompt` **or** `image_url` **or** `image_base64`. Multi-view = `image_url` (front) + `multi_view_images` (≥1 more view).
3. **Set `face_count` on purpose.** Default is 2,000,000 (≈65–96 MB GLB with 8K PBR). Iterate at ~100K / 2K.
4. **Set `enable_pbr` and `tex_res` explicitly.** API defaults: PBR off, 4K, JPEG (apps default PBR on, 8K).
5. **`style` is text-only; `ao_strength` is multi-view-only** — either one on the wrong input is rejected.
6. **No quads, LowPoly or Sketch in 3.6.** Triangles out; run Tencent smart topology (PolyGen) afterwards for quads.
7. **Download within 24 h** — job ids and URLs expire. After a timeout, query the id; don't resubmit (you pay twice).

## Decide the Input

| You have | Request |
|---|---|
| One clean concept image | `image_url` (or `image_base64`) |
| A turnaround (front + back/left/right/¾/top/bottom) | `image_url` = front, `multi_view_images` = the rest; jpg/png only |
| Only an idea | `prompt` (≤1,024 chars) + optional `style`; better: make an image first |
| Need print or a sculpt base | `generate_type: "Geometry"`, `result_format: "stl"` |

## Image Prep

One object, plain neutral background, whole silhouette visible and centered, filling more than half the frame, soft even light, no text or logos. Multi-view: same object, scale, light and background in every view; "left" means the object's own left. URLs must stay reachable until the job pulls them.

## Text Prompts

One object; shape, parts and materials in plain nouns; short and concrete; no scene, background or camera words.
```text
A weathered brass ship's lantern with a glass chimney, riveted metal cage and a curved carry handle
```
Styles: `qinghuaci` (blue-and-white porcelain), `china_style`, `sculpture`, `cartoon`, `cyberpunk`. Tencent's EN guide calls the prompt a positive prompt "in Chinese"; hosts report English works — A/B if results look weak.

## Output Format

1. **Input plan** — image(s) with view types, or the prompt + style.
2. **Request** — TokenHub submit JSON (or the host's renamed fields).
3. **Follow-ups** — post chain if needed (smart topology → UV → rig → motion), plus a size/time note (4–9 min; file size).

## Things That Will Break the Request

- `prompt` with an image; `image_url` with `image_base64`; no source at all.
- `style` with image input; `ao_strength` without multi-view.
- Multi-view with only the front, a repeated view type, webp views, or sides outside 128–5000 px.
- `image_base64` over 6 MB; `image_url` file ≥10 MB.
- `generate_type` other than `Normal` / `Geometry` (case-sensitive).
- `result_format` with more than one value, or uppercase on TokenHub (`stl`, `usdz`, `fbx`).
- Intl key on the China host (or the reverse) → 401.
- Expecting `LowPoly`, `Sketch`, `PolygonType`, a seed, a negative prompt, or 3.6 on the legacy `ai3d` API or Magnific (3.1 Pro only).

## Iteration Workflow

1. Make the concept image / turnaround in your image model.
2. Draft: `face_count: 100000`, `tex_res: "2k"`, PBR off (or Geometry).
3. Final: raise faces and texture to the deliverable; multi-view for characters; `bake_lighting: false` for relightable sets.
4. Post: smart topology (quads) → UV → rig → motion via Tencent's separate tools.
5. Poll ~every 15 s for up to ~10 min; respect 3 concurrent jobs; download immediately.

## Reference Files

- **[parameters.md](parameters.md)** — TokenHub endpoints and every field, routes (PoYo, Scenario, fal, 3D AI Studio, Flixly, ComfyUI, Magnific), prices, follow-on tools.
- **[best-practices.md](best-practices.md)** — polycount by use, texture settings, image prep, failure modes.
- **[continuity-and-references.md](continuity-and-references.md)** — turnaround-driven consistency, relightable sets, post chain, migration from 3.1.
- **[examples.md](examples.md)** — 8 requests: lantern, cartoon mascot, noodle stall, multi-view hero detective, painted cottage, game draft, print figurine, porcelain vase.
