# hi3d-v1 — build notes

Human-facing build notes. Not loaded as part of the skill.

**Built:** 2026-12-04 · **Skill version:** 1.0 · **Model:** Hi3D v1.0 (open-weights Sparc3D geometry refiner; `hi3d-official/Hi3Dv1.0`)

---

## Verification

- **Model:** Hi3D v1.0 — image + coarse mesh → refined geometry; open weights and inference code, Oct 23, 2026.

## Confirmed against first-party docs
Purpose (reference image + coarse mesh → refined geometry-only mesh; built on Sparc3D) · `Sparc3DPipeline.from_pretrained`, `.to("cuda")` or `enable_sequential_cpu_offload` · `resolution` 512/1024/1536 = 1/2/3 passes · 25 steps per pass · `seed` or CPU generator, not both · `result.mesh`, `result.resolution`, `progress_callback`, `refine_voxels()` · CLI flags (`--model`, `--image`, `--coarse-mesh`, `--output`, `--resolution`, `--num-inference-steps`, `--seed`, `--sequential-cpu-offload`, `--remove-background`, `--local-files-only`) and `image_to_mesh.py` with Hunyuan3D-2 mini · Linux, Py 3.10, compute ≥8.0, CUDA 12.0–12.5, no CPU, 1536 validated only on 96 GB H20 · recentered, unit max radius · license (commercial OK; 200k MAU / USD 1M monthly revenue threshold, 60 days; "Powered by Hi3D 1.0") · no inference provider · linked Spaces · pipeline docs: alpha-crop prep and 1/1.2 padding, pass table and voxel budgets, Heun default / Euler option, CFG σ ≥ 0.7, 0.5% component filter, ~1M / ~2M face targets, 12M feature cap raises, progress event fields.

## Corrections / additions
- The GitHub README fetched on the main branch still reads as a pre-release page ("Planned open-source release… Source code will follow"), while the HF card says inference code is on GitHub and pipeline docs are present — likely a stale README; noted, no skill change. — https://raw.githubusercontent.com/hi3d-official/Hi3Dv1.0/main/README.md , https://huggingface.co/hi3d-official/Hi3Dv1.0
- Face-count targets come from `docs/pipeline.md`, not the HF card (which gives no counts). — https://raw.githubusercontent.com/hi3d-official/Hi3Dv1.0/main/docs/pipeline.md

## Conflicts kept visible
- Aero-Ex's 6 GB / 5–9 min claim vs official 96 GB validation and T8's 24 GB / 40 min at 1536.
- Fal v3.0 prices vs Hi3D's own price sheet (closed generators, context only).

## Unverified
- Data-center GPU timings; orientation sensitivity; gain over Meshy 7.1 4K / Hy3D 3.6; output-obligation reading of license §9; voxel-shrink warning details; Spaces' versions and limits; int8 quality.

---

Built & Maintained by Jason Cozy @ Visual Horizon Studio • MIT License • Please use responsibly
