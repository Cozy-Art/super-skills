---
name: meshy-v7-prompts
description: Generate optimized prompts and API payloads for Meshy 7.1 (ai_model meshy-7.1 / latest), Meshy's flagship AI 3D asset generator, with the Meshy 7, Meshy N1 and Meshy 6 Lite texture models, Smart Topology T2.5, and Meshy API v2. Use whenever a user mentions Meshy, Meshy 7, Meshy 7.1, Meshy N1, Ultra 2K/4K, Smart Topology, Meshy API v2, or wants text-to-3D, image-to-3D, multi-view image-to-3D, texturing or retexturing, Model Edit, remeshing, auto-rigging (biped skeleton templates or quadrupeds), preset animations or Text to Motion — game props, characters, creatures, environment modules, collectibles, 3D-print parts or matched asset sets. Also use when migrating Meshy 7 geometry (retires Dec 31, 2026) or API v1 payloads (v1 stops Mar 15, 2027). Meshy makes 3D assets, not video. Do not guess Meshy syntax from general knowledge or older versions.
---

# Meshy 7.1 — 3D Asset Skill (v1.1)

Meshy 7.1 makes textured 3D meshes from text, one image, or 1–4 views. **Geometry and texture are separate choices**: `ai_model` picks the mesh model, `texture_model` (`meshy-7`, `meshy-n1`, `meshy-6-lite`) picks the texturer. Follow-up APIs remesh, edit, retexture, rig and animate an existing task — never regenerate for an LOD, format or restyle.

## The Rules That Override Everything

1. **Write for API v2** (`https://api.meshy.ai/openapi/v2/`, GA Dec 2, 2026). v1 gets no new features after Jan 15, 2027 and its endpoints with a v2 version stop on **Mar 15, 2027**.
2. **v2 requires `texture_model`** on textured Image to 3D, Multi-Image to 3D, one-call Text to 3D and every Retexture — or send `should_texture: false`.
3. **Geometry `meshy-7` returns 400 after Dec 31, 2026.** Use `meshy-7.1` / `latest` (same parameters and cost). `meshy-7` stays valid as a texture model.
4. **On 7.1, the reference image is the lever.** One clean, plain-background subject; add views (front first) when the back matters.
5. **Pick the deliverable:** High Detail 7.1 (film/hero) · Smart Topology `meshy-t2.5` (game-ready low poly, triangles) · Meshy N1 texture (fast stylized, base color only).
6. **Unknown or misspelled parameters return 400 in v2** — no dead v1 fields (`ultra_mode`, `hd_texture`, `is_a_t_pose`, `art_style`, `symmetry_mode`, `surface_mode`, `alpha_thumbnail`).
7. **Download outputs.** Assets expire (3 days for non-Enterprise API tasks).

## Decide the Operation First

| Goal | v2 call | Key fields |
|---|---|---|
| Asset from words | `POST /openapi/v2/text-to-3d` (one call, no `mode`) | `prompt` ≤800, `ai_model`, `texture_model` |
| Asset from concept art | `/image-to-3d` | `image_url`, `geometry_resolution`, `texture_model` |
| Correct back / character | `/multi-image-to-3d` | `image_urls` 1–4 (front first), `pose_mode` |
| Game-ready low poly | `/image-to-3d` with `ai_model: meshy-t2.5` | `target_polycount` 100–30,000 or `auto_polycount` |
| Shape tweak, no regen | `/model-edit` | `prompt` (one sentence), optional face selection |
| New look / matched set | `/retexture` | `texture_model`, `texture_prompt` **or** `texture_image_url`, `uv_mode` |
| Topology / LOD / format | `/remesh` | `topology`, `target_polycount`, `target_formats` |
| Animate | Rigging Check → `/rigging` → `/animations` | `skeleton_template`, `animation_type`, `action_ids` |

## Text Prompts (≤800 chars)

**[Subject] + [Material] + [Style] + [Constraints]**, front-loaded, 1–2 sentences, one subject.
```text
A weathered wooden treasure chest with brass hinges and a rounded lid, stylized game asset, single object, no base
```
- Real materials, layered (body → surface → wear); no "material soup".
- Scale in words ("roughly 1.4 meters tall").
- No camera or lighting words. No vague praise.
- Exclusions in the prompt ("no text or labels", "no floating parts") — there's no negative field on Meshy's API.
- Game assets: "game-ready, clean edges, minimal geometry". Printing: "solid, watertight, single piece, flat base".

## Texture Model Choice

| `texture_model` | Max res | PBR | Text prompt | Use |
|---|---|---|---|---|
| `meshy-7` | 2k/4k/8k | yes (`enable_pbr`) | yes | realistic, engine-ready, film |
| `meshy-n1` | 2k | **no** (base color) | **no** — 1–4 images | stylized, low poly, fast; 10 credits on Retexture |
| `meshy-6-lite` | 2k | yes | yes | cheap drafts |

Set `enable_pbr` and `texture_resolution` explicitly (API defaults: false, 2k).

## Output Format

1. **Inputs**: prompt in a code block, or the image/view plan (front first).
2. **Request(s)**: v2 JSON for each call in order (create → edit/retexture/remesh → rig → animate).
3. **Cost line**: credits per call (see parameters), plus plan notes. Mark any v1-only fallback.

## Things That Will Break the Request

- v2 without `texture_model` on a textured job (`parameter_missing`); any unknown field (`parameter_unknown`).
- `texture_prompt` + `texture_image_url` together; `input_task_id` + `model_url` together (`parameters_conflict`).
- `model_type` on v2 Image to 3D (pick Smart Topology by `ai_model`).
- `ai_model: meshy-7` geometry after Dec 31, 2026.
- `geometry_resolution: 4k` on Multi-Image; Ultra with Smart Topology; `topology: quad` with T2/T2.5; `auto_polycount` + `target_polycount`.
- More than 4 images; images over 20 MB.
- `prompt` over 800 chars; N1 with a text prompt or PBR/4K.
- Rigging a non-humanoid as biped, a mesh over 300k faces, not facing +Z, or not in A/T pose — run Rigging Check (1 credit) first.
- Expecting all formats by default — v2 returns GLB only unless `target_formats` is set.

## Iteration Workflow

1. Lock references (2D turnaround in A-pose for characters).
2. Shape pass untextured (`should_texture: false`, 20 credits); approve.
3. Fix shape with Model Edit instead of regenerating.
4. Texture with Retexture (`uv_mode: preserve` to keep UVs); reuse one style image across a set.
5. Remesh / convert / resize from the task — never regenerate for an LOD or format.
6. Rigging Check → Rigging → Animation. Store every output.

## Reference Files

- **[parameters.md](parameters.md)** — v2 fields for every endpoint, credits, Smart Topology, rigging/animation, v1→v2 renames, routes (web, CLI, MCP, Fal, Magnific), rate limits, errors.
- **[best-practices.md](best-practices.md)** — prompts, reference images, texture choice, recommended combinations, failure modes.
- **[continuity-and-references.md](continuity-and-references.md)** — reference types, matched sets, Model Edit loop, rigging and animation, exports, migration checklists.
- **[examples.md](examples.md)** — 8 v2 requests: text prop, character to rig, game-ready environment, 4K hero, multi-view character, N1 matched set, walking quadruped, mood retexture, plus a Model Edit.
