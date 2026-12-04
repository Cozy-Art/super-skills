# Meshy 7.1 — Best Practices

Evidence labels: **(doc)** Meshy docs/changelog/prompting guide · **(host)** Fal, Runware · **(community)** reviews · **(workflow)** recommended practice.

## 1. Text prompts

- **[Subject] + [Material] + [Style] + [Constraints]**; first words weigh most; 1–2 sentences (doc).
- One subject — several cause floating fragments (doc).
- Scale in words; real materials, layered; no contradictions or material soup (doc).
- Skip camera angles and lighting words (host).
- Exclusions as phrases: "no background elements", "no text or labels", "without floating particles" (doc).
- Game: "game-ready, clean edges, minimal geometry" + Smart Topology. Print: "solid, watertight, single piece, flat base, no thin overhangs" (doc).
- Vague praise does nothing (doc).

## 2. Reference images (the main lever on 7.1)

- One object, centered, whole, sharp, evenly lit, plain background, cropped tight, ≥512 px (doc).
- Telephoto/near-orthographic views; wide-angle distortion becomes wrong proportions (host).
- Add a back view (Multi-Image) when the back matters; same object and light in all views; front first (doc).
- `image_enhancement: false` for exact fidelity to finished art; leave it on for rough sketches (doc).
- 7.1 follows the reference more literally than 7 — loose images that relied on invention need cleaner or multi-view refs (workflow).

## 3. Texture choice

- PBR engines and film: `texture_model: meshy-7`, `enable_pbr: true`, 4k.
- Stylized / low poly / fast: `meshy-n1` — images only, base color only, 2k (doc).
- Keep UVs stable across restyles: `uv_mode: "preserve"` (v2).
- Matched set: one shared style image for every Retexture.
- Mesh-level emission only on meshy-6 text/image; on 7.1 multi-image only with a texture prompt or image (doc).

## 4. Recommended combinations (untested)

| Need | Settings |
|---|---|
| Hero prop / film asset | 7.1, `geometry_resolution: 4k` (single image) or 2k (multi), `texture_model: meshy-7`, PBR, 4k; Remesh to quad 50–100k if it'll be edited |
| Game-ready prop | `ai_model: meshy-t2.5`, `target_polycount` 5,000–15,000 or `auto_polycount`, meshy-7 PBR 2k |
| Stylized set | T2.5 or 7.1 untextured → Retexture `meshy-n1`, same style image |
| Character to animate | A-pose turnaround → Multi-Image (`pose_mode: a-pose`, textured) → Rigging Check → Rigging (`skeleton_template` per engine, `include_fingers`) → `action_ids` |
| Editable hero | untextured standard/2k (not 4k, not one-call) → Model Edit → texture last |
| Cheap loop | `should_texture: false` (20) → Retexture (10) |

## 5. Failure modes

| Symptom | Fix |
|---|---|
| Wrong/mushy back | Multi-Image with a back view |
| Distorted proportions | telephoto/orthographic reference |
| Small details ignored | image enhancement on, or Ultra 2K/4K |
| Black patches in texture | even lighting in the reference |
| Floating fragments | one subject; "single object" |
| Too many triangles | Smart Topology or Remesh |
| Polycount/topology ignored on 7.1 | `should_remesh: true` (default false), or Remesh |
| Seams | Retexture |
| 400 `parameter_missing` (v2) | add `texture_model` or `should_texture: false` |
| 400 `parameter_unknown` | remove v1 leftovers |
| 400 on `meshy-7` geometry | `meshy-7.1` |
| Retexture multiview 400 | name `meshy-7` or `meshy-n1` explicitly, not `latest` |
| Rigging 422 | Rigging Check; clear humanoid in A/T pose; ≤300k faces; +Z forward |
| Rig scale wrong after v2 move | v2 mixamo is meters (v1 meshyrig cm, root 0.01) |
| Files gone | assets expire (3 days non-Enterprise) |
