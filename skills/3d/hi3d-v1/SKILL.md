---
name: hi3d-v1-prompts
description: Plan inputs, runs and post-processing for Hi3D v1.0 (open-weights Sparc3D geometry refiner; hi3d-official/Hi3Dv1.0, Python package sparc3d), released Oct 23, 2026 — it takes one reference image plus an existing coarse mesh of the same object and returns a dense, detailed, geometry-only mesh at 512, 1024 or 1536 extraction resolution (about 1M–2M faces). Use whenever a user mentions Hi3D v1.0, Hi3Dv1.0, Sparc3D refiner, Sparc3DPipeline, refine_mesh.py, the Hi3D ComfyUI nodes, or wants to add detail to a coarse mesh from Meshy, Tripo, Rodin, Hy3D or Hunyuan3D before retopo, texturing, rigging or 3D printing, or to self-host it on Runpod. Not the closed Hi3D/Hitem3D v2.1–v3.0 generators, the 2024 Hi3D paper, Hi3DGen or Tencent Hy3D. There are no text prompts — the "prompt" is an alpha-cut image and a structurally correct coarse mesh.
---

# Hi3D v1.0 — Geometry Refiner Skill

Hi3D v1.0 (Sparc3D refiner, open weights) is **not a generator**. It takes **one reference image + a coarse mesh of the same object** and returns a **denser, more detailed triangle mesh** — geometry only: no textures, materials, vertex colors, UVs, rig or parts. Output is recentered and scaled to unit radius. No hosted refine API exists (fal / Hi3D API / Magnific host only the closed generators), so it's **self-hosted** (repo, Docker, Diffusers repack, ComfyUI packs, HF Spaces for testing).

## The Rules That Override Everything

1. **Inputs are the prompt.** An **RGBA cut-out** of the object (no alpha = the whole frame, background included, is treated as the subject) and a coarse mesh whose **silhouette and part structure are already right** — refinement can't fix wrong proportions or fused limbs.
2. **Same object, same view.** Use the image that made the coarse mesh (for multi-view generators, the front).
3. **Three knobs only:** `resolution` 512 / 1024 / 1536 (1 / 2 / 3 passes), `num_inference_steps` (25 per pass), `seed`.
4. **Restore scale and position afterwards** from the coarse mesh's bounding box.
5. **Plan the downstream chain:** 1–2M triangles need retopo → UV → texture → rig. Refine **before** rigging.
6. **One object per run.** Detached parts under 0.5% of faces are deleted.
7. **Hardware is the constraint:** Linux, NVIDIA compute capability ≥8.0, CUDA 12.0–12.5, no CPU path; 1536 validated only on a 96 GB H20.

## Decide Whether to Refine

| Refine | Skip |
|---|---|
| Hero props, creatures, armored/mechanical characters, ornament and relief, 3D-print pieces | Low-poly / stylized game assets (retopo would remove the detail) |
| Coarse mesh has the right shape but soft, blobby detail | Smart Topology deliverables (Meshy T2.5, Tripo P-series) |
| Coarse source ran at low resolution | Source already at 1536–2048 (Hi3D v3.0, Meshy 7.1 4K, Hy3D 3.6 2M) unless a test shows a gain |

## Pipeline

```text
reference image ─┬─> coarse generator (geometry-only is enough) ─> coarse mesh
                 └──────────────────────────> Hi3D v1.0 refine (512 → 1024 → 1536)
                                                └─> restore scale/position
                                                    └─> retopo → UV → texture (same image) → rig
```

## Output Format (for each asset)

1. **Input check** — image (RGBA? same view?), coarse mesh (source, silhouette OK? one object?).
2. **Run** — CLI or Python call with resolution, steps, seed (and offload if low VRAM).
3. **Post** — scale-restore snippet, then the retopo/UV/texture/rig route.
4. **Hardware/time note** — GPU class and expected runtime for the chosen resolution.

## Things That Will Break or Spoil the Run

- Image without alpha (background becomes geometry); a different view from the coarse mesh.
- A coarse mesh with wrong anatomy — errors persist.
- Multi-object meshes; tiny detached parts (deleted).
- 1536 on too little VRAM, or decoded features over 12,000,000 → `RuntimeError` (it never silently drops resolution).
- A complex mesh over the voxel budget → coarser grid with a warning.
- Expecting text prompts, textures, UVs, quads, watertightness, world scale, or bit-identical reruns.
- Wrong stack: flash-attn / spconv / CUDA mismatch — use the provided Docker image.
- Shipping it inside a commercial product without "Powered by Hi3D 1.0" (license §7).

## Iteration Workflow

1. Check the coarse mesh from front, back and side before spending GPU.
2. Seed sweep at 512 (seeds 0–3), pick by eye.
3. Rerun the chosen seed at 1024 (default production) or 1536 (hero/print).
4. Restore scale; retopo; UV; texture with the original image; rig.
5. Log image + preprocessing, coarse mesh, model revision, encoders, resolution, scheduler, steps, seed, stack, GPU. Compare runs geometrically, not by file hash.

## Reference Files

- **[parameters.md](parameters.md)** — API and CLI arguments, pass ladder, postprocessing, routes (repo, Diffusers, ComfyUI packs, Spaces), hardware and timings, license.
- **[best-practices.md](best-practices.md)** — image and coarse-mesh prep, choosing a coarse source, post-refine steps, failure modes.
- **[continuity-and-references.md](continuity-and-references.md)** — single-image conditioning, seeds and determinism, sets, rigging order, printing, provenance.
- **[examples.md](examples.md)** — 8 recipes: Meshy→1024 character, Hy3D→1536 relief prop, low-VRAM Tripo test, background removal, end-to-end with Hunyuan3D-2 mini, seed sweep with progress, scale restore, ComfyUI.
