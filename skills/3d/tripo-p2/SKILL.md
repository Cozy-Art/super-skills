---
name: tripo-p2-prompts
description: Generate optimized prompts and API payloads for Tripo Smart Mesh P2.0 (API model P2-20260801), Tripo AI's native quad-topology 3D generation model launched Sep 21, 2026 — rig-ready, quad-dominant meshes (up to 25,000 quads or 50,000 triangles) from text, a single image, or 2–4 views, with PBR textures up to 8K. Use whenever a user mentions Tripo P2, Tripo P2.0, Smart Mesh P2, P2-20260801, tripo-p2, tripo3d/p2, or wants quad meshes, game-ready characters for rigging and animation, real-time props, modular kits, or a Tripo pipeline (rig-check, auto-rig, retarget, convert, segment, Smart UV) — via the Tripo API v3, Fal, WaveSpeed, ComfyUI, Magnific or 3D AI Studio. Also use when migrating from Tripo P1, H3.1 or v2 task payloads, or choosing between P2 (topology) and H-series (detail). Do not guess Tripo P2 field names, limits or defaults from general knowledge or older Tripo versions.
---

# Tripo Smart Mesh P2.0 — Prompt Generation Skill

Tripo P2.0 (API model **`P2-20260801`**) generates a **static 3D mesh with native quad topology** — edge flow intended for editing, rigging and animation — from **text**, **one image**, or **2–4 views**. Up to **25,000 quads** (`quad: true`, delivered as FBX) or **50,000 triangles** (GLB), with PBR textures from 2K to 8K. It is a 3D asset model: no aspect ratio, duration, camera or motion. Rigging, animation and format conversion are separate Tripo endpoints.

## The Rules That Override Everything

1. **Pick the model before the words.** P2 when the mesh will be rigged, animated, edited by an artist or shipped real-time. H3.1 (or H3.5 when public) when surface detail, print or close-ups matter. P1 for fast low-poly only (no quads).
2. **One object per generation**, described as a 3D object: silhouette first, then proportions, then 2–4 structural parts, materials last. Scenes fuse or collapse.
3. **Images beat text.** A clean single image or a 2–4 view turnaround controls shape far better than words; text-to-model generates an intermediate image anyway.
4. **Set `face_limit` on purpose** — it's part of the brief on P2 (48–25,000 quads; 48–50,000 tris).
5. **Send `delight` explicitly.** Its default flips depending on whether `texture_version` is set (see below).
6. **The route decides the knobs.** Fal has no P2 multiview; Magnific has no P2 text input and no `quad` toggle.

## Decide the Operation First

| User wants | Endpoint (Tripo API v3) | Notes |
|---|---|---|
| Asset from a description | `POST /v3/generation/text-to-model` | `prompt` ≤1,024 chars, `negative_prompt` ≤255 |
| Asset from concept art / photo | `POST /v3/generation/image-to-model` | `input` = file_token, URL, or a text/image task_id |
| Character or prop with a correct back | `POST /v3/generation/multiview-to-model` | 2–4 views, front required |
| 2D concept → 4 views → mesh, no uploads | text-to-image → `image-to-multiview` → multiview-to-model with `[{"task_id": …}]` | Approve the 2D before paying P2 prices |
| Approve shape cheaply | any, with `texture: false, pbr: false` | 100 credits; texture later |
| Animate | `rig-check` (free) → `rig` → `retarget` | See continuity reference |
| USDZ / OBJ / STL / 3MF | `POST /v3/models/convert` | |
| Dense hero detail, print | H3.1 / H3.5 | P2 tops out at 25k quads |

## Text Prompt Formula

**Subject + Form + Key details + Material + Style** (Tripo tutorial), as one object:

```text
Sci-fi plasma rifle, long rectangular barrel over a compact receiver, angled grip,
top-mounted scope, beveled edges and sharp creases, panel lines, gunmetal and orange
accents, stylized game asset
```
- Silhouette in 2–3 words first; then proportions; then layered parts.
- Real object names ("wingback chair") and explicit scale ("about 2 meters tall") beat "large/small".
- Structural words help: "one solid piece", "symmetrical", "beveled edges", "sharp creases", "flat sides for tiling".
- Materials and style help PBR (Tripo's API docs say include them) — put them **last**; if shapes come back lumpy or "painted", drop surface words and retexture separately.
- No scenes, environments or lighting words.
- Topology words ("clean edge loops around the joints", "quad-dominant edge flow") are on-message for P2 but untested.
- 5–60 words is plenty; cap 1,024 characters.
- Exclusions go in `negative_prompt` (≤255): "no base, no text, no accessories, no floating parts".
- Avoid contradictions ("realistic cartoon", "simple with extreme detail").

## Image and Multiview Input

- One subject, centered, fully in frame, solid or removed background, high contrast. PNG/JPEG/WebP ≤20 MB; ≥256 px minimum, ≥2,048 px preferred.
- Even, neutral light; `delight: true` for photos with strong shadows.
- Characters for rigging: full body, readable limbs, arms away from the torso (A/T pose — standard rigging practice).
- Concept art: render it as "3D render style, studio lighting, white background, single object".
- Multiview: same object and session, consistent light, 30–60% overlap; front mandatory; the **back view** is the biggest win.

## Output Format (always two parts)

1. **Prompt** — in a code block (text-to-model), or the image/view plan (which image is front/left/back/right).
2. **Request** — the JSON body for the chosen endpoint and route, e.g.
   `{"model": "P2-20260801", "prompt": "…", "face_limit": 12000, "quad": true, "texture_quality": "detailed", "pbr": true, "texture_version": "v3.5-20260815", "delight": false}`
   Plus one line of next steps (rig-check, convert). Never include an API key.

## `delight` and Texture Defaults (send them explicitly)

| You send | `delight` default |
|---|---|
| No `texture_version`, or `v3.0-20250812` (both run as v3.5) | `false` |
| `texture_version: "v3.5-20260815"` and no `delight` | **`true`** |
| Fal / WaveSpeed | documented default `true` |

`texture_quality`: `fast` (v3.5 only, same price as standard) · `standard` 2K (default) · `detailed` 4K · `extreme` 8K. `v2.5-20250123` is retired (400, code 2015).

## Things That Will Break the Request

- `quad: true` on P1 → 400. `face_limit` above 25,000 with quad, or above 50,000 without.
- `smart_low_poly`, `generate_parts`, `geometry_quality` on P2 (H-series only).
- Base64 images on Tripo's API (rejected) — upload to `/v3/files`, pass the `file_token` as `input`.
- Chaining a `task_id` older than 7 days → 400 / 2006. Any `v2.5-20250123` string → 400 / 2015.
- Old v2 payloads (`POST /v2/openapi/task` with `type`, `image_token`, `consumed_credit`).
- Expecting a GLB with quads (quad output is FBX), Fal P2 multiview, or Magnific text/quad.
- Exceeding P-series concurrency (5 parallel tasks; code 2000).

## Iteration Workflow

1. Approve the 2D concept or turnaround first (cheap image models on the same API).
2. Shape pass: P2, `texture: false, pbr: false`, fixed `model_seed`.
3. Texture pass: keep `model_seed`, set texture options; vary only `texture_seed` for colourways.
4. For a set, hold `face_limit`, `quad`, `texture_quality`, `texture_alignment` and versions constant.
5. Rig-check → rig → retarget; test joints before promising rig-ready output.
6. Download and store outputs (7-day retention); read `credits_consumed` per task.

## Reference Files

- **[parameters.md](parameters.md)** — every P2 field per endpoint with defaults and ranges; routes (Tripo, Fal, WaveSpeed, ComfyUI, Magnific, 3D AI Studio) and what each exposes; pricing; limits, retention, errors; migration from v2/P1.
- **[best-practices.md](best-practices.md)** — model choice, prompt craft, image and multiview prep, face budgets, texture options, failure-mode table.
- **[continuity-and-references.md](continuity-and-references.md)** — reference types, seeds and version pinning, series consistency, concept-to-mesh chains, rigging and retargeting, exports.
- **[examples.md](examples.md)** — 8 requests: simple prop, hard-surface hero, rig-ready character from one image, multiview character, chained concept→views→mesh, modular wall, stylized creature, Fal fallback.
