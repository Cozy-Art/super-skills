---
name: rodin-gen-2-5-prompts
description: Build prompts, view sets and API requests for Hyper3D Rodin Gen-2.5 (Deemos) — image- or text-to-3D in five tiers from Gen-2.5-Extreme-Low to Gen-2.5-Extreme-High, quad or triangle meshes up to 2M faces, PBR textures up to 12K — plus the follow-up Hyper3D APIs for rigging with stock or FBX animations, BANG to Parts, PolyGen low-poly with artist topology, and Generate Texture. Use whenever a user mentions Rodin, Rodin Gen-2.5, Hyper3D, hyper3d.ai, Deemos, fal-ai/hyper3d/rodin/v2.5, Rodin rigging, BANG, PolyGen, or wants hero props, film assets, rig-ready characters, creatures with custom skeletons, parts split for animation, low-poly background copies or style-matched retextures. Also use when migrating Rodin Gen-2 or Gen-1.5 requests. Do not guess Rodin parameters from memory — a missing tier silently runs the old Gen-1/1.5 model.
---

# Rodin Gen-2.5 — 3D Generation Skill

Rodin Gen-2.5 (Hyper3D by Deemos; released May 24, 2026, updated Jul 2 and Sep 13) makes **static textured meshes** from 1–5 images or from text. Quality, time and cost are set by the **tier**. Rigging, parts, low-poly and retexturing are **separate calls on a finished `asset_id`**, so a Rodin job is a pipeline, not one prompt.

## The Rules That Override Everything

1. **Always send `tier`.** If it's left out, the official API falls back to `Regular`, which is a **Gen-1/1.5** model.
2. **Always send `mesh_mode`.** Gen-2.5 defaults to `Raw` (triangles); send `Quad` for editable or animatable topology.
3. **Rodin is image-led.** For image-to-3D, leave the prompt out (Hyper3D's advice) and spend the effort on 1–5 clean, consistent views labeled with `image_label` (`F`, `B`, `L`, …).
4. **Text is rendered to an image first.** Write text prompts like a single product shot. Wording that trips an image filter fails with `IMAGE_CONTENT_VIOLATION`.
5. **The route decides the knobs.** The official Full API (Business plan) has everything. The Basic API (Creator plan) has only Extreme-Low, Low and rigging. Fal has the tiers plus rigging. Krea has almost no settings. **Magnific has no Rodin.**
6. **Download right away.** Inputs and outputs are kept 7 days.

## Decide the Operation First

| Goal | Call | Key settings |
|---|---|---|
| Asset from concept views | `POST /api/v2/rodin` with `images` | 1–5 views + `image_label`, no prompt |
| Asset from words | `/rodin` with `prompt` only | ≤1,024 chars, single object |
| Cheap draft | Extreme-Low / Low tier, or Fal fast ($0.10) | then rerun the same images and seed at High |
| Hero / close-up | High or Extreme-High | HighPack, `uhd_texture`, `texture_mode: extreme-high` (12K) |
| Animatable character | `/rodin` `TAPose: true, mesh_mode: Quad` → `/rigging` | bone template + animation presets |
| Moving parts (doors, wheels) | `/bang` on the asset | `strength`, `instruction` |
| Background / real-time copy | `/polygen` | `face_count` 200–10,000, Quad |
| One style across many meshes | `/rodin_texture_only` | same style `image` each call |

## Tiers

| Tier | Use | Notes |
|---|---|---|
| `Gen-2.5-Extreme-Low` | fast, simple shapes | Basic API |
| `Gen-2.5-Low` | clean small hard-surface props | Basic API |
| `Gen-2.5-Medium` | balanced | |
| `Gen-2.5-High` | richer structure, smoother surfaces | Raw up to 2M faces |
| `Gen-2.5-Extreme-High` | high-frequency detail | +0.5 credits; `is_micro` (extra 10M-face mesh) allowed only here |

Base cost is 0.5 credits. Extreme-High adds 0.5, and `texture_mode: extreme-high` adds 2.0. The charges stack.

## Writing Inputs

**Views (main lever):**
- One object per image, centered, fully in frame, on a plain background, with even light.
- Keep the same pose, lighting and scale in every view.
- Use 3–5 views, labeled. The back view (`B`) fixes mushy backs.
- Use your own cutout with `use_original_alpha: true` when thin parts get eaten.

**Text pattern:** object + what it's for + main parts + colors/materials. For example:
```text
A stylized fantasy potion bottle for a mobile game, round glass body with glowing teal liquid, ornate cork wrapped in twine, single object
```
- There's no negative prompt or weighting. Exclusions go in as words ("single object, no base").
- Name the material when it matters, e.g. matte vs gloss; generated references can lose it.
- Use `soft: true` rather than writing "smooth edges".

## Output Format

1. **Inputs**: the view plan (which file is which label) or the text prompt in a code block.
2. **Request(s)**: JSON (form fields; arrays are repeated fields) for each call in the pipeline, in order, with route named.
3. **Cost line**: credits or host price, and the plan/API level it needs.

## Things That Will Break the Request

- Omitting `tier`, which gives you Gen-1/1.5. Assuming quads without `mesh_mode: Quad`.
- `is_micro` on any tier but Extreme-High (`INVALID_REQUEST`).
- More `image_label` entries than images (`IMAGE_LABEL_LENGTH_TOO_LONG`).
- `quality_override` above 1M below High, or above 200K in Quad.
- Swapping IDs: status takes `jobs.subscription_key` and download takes the top-level `uuid` (otherwise `NO_SUCH_TASK`).
- Reading HTTP 201 as success. Rodin can return 201 with an `error` field.
- Above 5 concurrent tasks you get `API_PARALLELISM_LIMIT_REACHED`. A plan that's too low gives `API_SUBSCRIPTION_PLAN_TOO_LOW`.
- Rigging a mesh that isn't +Y up and +Z forward. Rigging doesn't rotate it.
- Asking the API for web-app-only features: Voxel/Point Cloud ControlNet, batch of 10, Partial Redo, Part Refine, Edit, Emissive/Bloom, Smart UV.

## Iteration Workflow

1. Lock the source images first, in one style, with an image model.
2. Draft on Low or Fal fast with a fixed `seed` (0–65535). Approve the shape.
3. Promote to High (or Extreme-High) with the same images and seed. Add the texture tier you need.
4. Then run the follow-ups: BANG for parts → rigging with presets → PolyGen for a light copy.
5. Keep tier, material, texture_mode, mesh_mode, face budget and bbox the same across a set.
6. Poll status at 5 s, back off to 30 s, and honor `Retry-After`. Download immediately.

## Reference Files

- **[parameters.md](parameters.md)**: every `/rodin` field with defaults and limits, face and texture tables, rigging, BANG, PolyGen and texture-only fields, routes and what each exposes, credits, plans and host prices, errors.
- **[best-practices.md](best-practices.md)**: view prep, text prompts, settings choices, recommended combinations, failure-mode table.
- **[continuity-and-references.md](continuity-and-references.md)**: reference types, seeds and set consistency, the multi-asset pipeline for scenes, rigging and animation, exports.
- **[examples.md](examples.md)**: 8 untested requests from a text prop and a hero from views to a rig-ready character, custom creature skeleton, fixed-proportion environment piece, fast draft, set retexture, and low-poly plus parts.
