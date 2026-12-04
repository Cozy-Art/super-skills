# Hi3D v1.0 — Continuity and References

## The only reference: one image

Single-image conditioning — no text, negative prompt, multi-image, style or material input. For multi-view coarse generators (Meshy multi-image, Tripo 4-view), pass the **front** view.

## Seeds and determinism

`seed` fixes the starting noise (CPU generator), but sparse conv and flash attention aren't bitwise deterministic: same inputs + seed ≈ same shape, not same file. Compare geometrically.

## Sets and characters

- Keep the same reference art and coarse-generator settings across a set; Hi3D can't enforce identity ("refinement does not invent identity").
- Hold resolution, steps and seed policy constant across a set.
- Split scenes and multi-object meshes before refining (Hi3D split API, Meshy segmentation, Magnific `models3d_segment`).

## Editing

No edit mode. Change the coarse mesh or image and refine again. Feeding a refined mesh back in as coarse input is undocumented.

## Order with animation and printing

- Refine **before** rigging: topology and scale change completely, so skins/skeletons made on the coarse mesh are lost.
- Print path: refine → restore scale (mm) → repair → wall check → slice.

## Provenance log (per asset)

image + preprocessing, coarse mesh and its generator/settings, model revision, encoder versions, resolution, scheduler, steps, seed, software stack, GPU, output file, scale factor applied. If the refiner runs inside a commercial product, show "Powered by Hi3D 1.0".

## Version context

- Hi3D v1.0 = the open release (Oct 23, 2026) of the Sparc3D refiner scaled to ~2M training assets; package still `sparc3d`.
- The vendor's production line is the closed Hitem3D v1.5–v2.1 → Hi3D v3.0 (2048³) generators — different product, no refine-your-mesh endpoint.
- Not related: the 2024 "Hi3D" video-diffusion paper, Hi3DGen, Tencent Hy3D.
- Vendor-reported results (unreplicated): best on its own detail metrics, 90% slicing success, 85.9% user preference.
