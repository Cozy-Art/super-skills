# Hi3D v1.0 — Parameters

*Verified against the Hi3D v1.0 Hugging Face model card and the repo's pipeline docs, December 2026; community routes from their own pages as gathered in earlier drafts. Items marked "(unverified — confirm on your platform)" were not confirmed first-party.*

Weights: `hi3d-official/Hi3Dv1.0` (8 runtime files: `model_index.json`, scheduler, `vae/`, `transformer_512/`, `transformer_1024/`). Encoders `facebook/dinov2-large` and `openai/clip-vit-large-patch14` download on first run. Inference code on GitHub (`hi3d-official/Hi3Dv1.0`, package `sparc3d`); no training code or eval harness. Not served by any Inference Provider.

## Python

```python
from sparc3d import Sparc3DPipeline
pipe = Sparc3DPipeline.from_pretrained("hi3d-official/Hi3Dv1.0", progress_callback=fn).to("cuda")
# or: pipe.enable_sequential_cpu_offload("cuda")   (not with .to("cuda"))
result = pipe(image, coarse_mesh, resolution=1024, num_inference_steps=25, seed=0)
result.mesh            # trimesh.Trimesh
result.resolution      # achieved
```

| Argument | Values | Default | Notes |
|---|---|---|---|
| `image` | PIL image | required | RGBA cut-out recommended |
| coarse mesh | trimesh (`trimesh.load(path, force="mesh", process=False)`) | required | GLB/OBJ/PLY/STL…; textures ignored (unverified — confirm on your platform) |
| `resolution` | 512, 1024, 1536 | CLI 1024 | 1 / 2 / 3 passes |
| `num_inference_steps` | int | 25 per pass | |
| `seed` | int | CLI 0 | or a CPU `torch.Generator`, not both |
| `progress_callback` | fn(event) | — | per scheduler update: `pass_index`, `num_passes`, `structure_resolution`, `step` (1-based), `num_inference_steps`; nothing during decode/extraction |
| `refine_voxels(image, voxel_coords, structure_resolution=64, resolution=1536, seed=0)` | — | — | bypass mesh voxelization |

## CLI

`demo/refine_mesh.py --model hi3d-official/Hi3Dv1.0 --image … --coarse-mesh … --output … --resolution … --num-inference-steps … --seed …`
Optional: `--sequential-cpu-offload`, `--remove-background` (needs `[demo]` extra / rembg), `--local-files-only`, `--device`, `--revision`, `--cache-dir`, `--dino-model`, `--clip-model`.
`demo/image_to_mesh.py` adds a Hunyuan3D-2 mini coarse stage (`--coarse-output`); Hunyuan's licence applies to that stage.

## Pipeline internals

**Image prep:** alpha bounding box → square crop, composited on white, padded so the subject fills 1/1.2 of the side. No alpha = fully opaque, background included. Encoded by DINOv2-L (756×756) + CLIP ViT-L/14 (224×224).

| Pass | Structure grid | Voxel budget | Transformer | Extraction |
|---|---|---|---|---|
| 1 | 64³ | 80,000 | `transformer_512` | 512³ |
| 2 | 128³ | 90,000 | `transformer_1024` | 1024³ |
| 3 | 192³ | 110,000 | `transformer_1024` | 1536³ |

- Sampler: `FlowMatchHeunScheduler`, 25 updates/pass; `FlowMatchEulerScheduler` selectable in `scheduler/scheduler_config.json`.
- CFG: the zero-condition branch runs only when σ ≥ 0.7. Guidance scale isn't exposed.
- Over-budget surfaces shrink the grid 5% at a time with a warning (secondary sources; unverified this pass).
- Raises if decoded features exceed 12,000,000 before a pass — never returns lower than requested.

**Postprocessing (always):**
1. Remove disconnected components under 0.5% of faces (largest always kept).
2. `pyfqmr` simplify toward ~1,000,000 faces (512/1024) or ~2,000,000 (1536) — targets.
3. Subtract mean vertex; scale to max radius 1 — world position and scale lost.

Output: dense triangles; no UVs, materials, vertex colors, rig or parts; watertightness not guaranteed.

## Hardware and time

| Setup | Evidence | Notes |
|---|---|---|
| Linux, Py 3.10, CUDA 12.0–12.5, compute ≥8.0, flash-attn; no CPU | official | Docker image provided |
| 96 GB H20 at 1536 | official (only validated config) | |
| 24 GB RTX 5090 laptop (T8 ComfyUI) | community | 512 ≈ 3–4 min · 1024 ≈ 16 min · 1536 ≈ 40 min; 1536 peak ≈ 15.5 GB tensors; "512 on 12 GB" |
| 6 GB RTX 4050 (Aero-Ex, int8) | community, unverified | full 512→1536 chain ~5–9 min |
| Runpod serverless | workflow | 48–80 GB card for 1536 at sane speed; 24 GB with offload is slow |

## Routes

| Route | Inputs | Notes |
|---|---|---|
| Official repo | image + mesh | CLI, Python, Docker |
| Diffusers repack `OzzyGT/hi3d_v1` | RGBA + mesh | fp16, encoders bundled; `diffusers>=0.41.0`, `pyfqmr`, `trust_remote_code` |
| ComfyUI "Hi3D T8" (`hi3d-t8`) | image, mesh, optional mask | `Hi3DModelLoader`, `Hi3DLoadMesh`, `Hi3DRefine` (resolution, steps 1–100, seed, mask 1 = transparent) → `refined_mesh`, `report_json`; weights `t8star/Hi3d-Comfy`; one run at a time |
| ComfyUI Aero-Ex "Hi3D" | image + mesh | checkpoint loader, CLIP vision ×2, crop-to-mask, refine stage 512/1024/1536, sampler, VAE decode, Save GLB; fp16 or int8 (~4.3 GB) |
| HF Spaces `hugging-apps/hi3dv1`, `townbox/hi3d10-zerogpu`; "Live Demo" `ilcve21/Sparc3D` | image (+ mesh) | testing only; versions/limits unknown |
| fal `hitem3d/hi3d/*`, Hi3D API, Magnific `hi3d-v3.0`/`v2.1` | — | **closed generators, no refine** |

## License (Hi3D Open License Agreement v1.0)

- Commercial use permitted; hosting for third parties allowed.
- Products over **200,000 MAU or USD 1,000,000 monthly revenue**: notify and get a separate licence within 60 days.
- Commercial integrations must show **"Powered by Hi3D 1.0"** (linked to hi3d.ai) in the UI/About/acknowledgements or API docs.
- Outputs that don't contain the weights/code carry no obligations (secondary-source reading of §9 — unverified this pass).
- Third-party parts keep their terms (DINOv2 Apache-2.0, CLIP MIT, Hunyuan3D-2 mini Tencent community licence; coarse meshes keep their generator's terms).
