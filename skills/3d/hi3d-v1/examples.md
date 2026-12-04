# Hi3D v1.0 — Examples

No text prompts — these are input recipes. Untested.

---

## 1. Character: Meshy 7.1 coarse → 1024

```bash
# coarse: Meshy 7.1 image-to-3D, should_texture false, same front image
python demo/refine_mesh.py --model hi3d-official/Hi3Dv1.0 \
  --image hero_knight_rgba.png --coarse-mesh knight_meshy71.glb \
  --output knight_hi3d_1024.glb --resolution 1024 --num-inference-steps 25 --seed 0
```
Then restore scale → Meshy Remesh (quad, ~30k) → Retexture with the same image → rig.

## 2. Relief prop: Hy3D 3.6 coarse → 1536 (48 GB+ GPU)

```bash
python demo/refine_mesh.py --model hi3d-official/Hi3Dv1.0 \
  --image carved_door_rgba.png --coarse-mesh door_hy3d36_geometry.glb \
  --output door_hi3d_1536.glb --resolution 1536 --seed 7
```
Moldings, grooves and ornament are the strongest category in the vendor's report.

## 3. Low-VRAM test: Tripo coarse → 512 with offload (24 GB)

```bash
python demo/refine_mesh.py --model hi3d-official/Hi3Dv1.0 \
  --image robot_rgba.png --coarse-mesh robot_tripo.glb \
  --output robot_512.glb --resolution 512 --sequential-cpu-offload --seed 0
```

## 4. Photo input with background removal

```bash
python demo/refine_mesh.py --model hi3d-official/Hi3Dv1.0 \
  --image sneaker_photo.jpg --remove-background \
  --coarse-mesh sneaker_coarse.glb --output sneaker_1024.glb --resolution 1024
```
Needs the `[demo]` extra (rembg).

## 5. End-to-end with the official coarse stage

```bash
python demo/image_to_mesh.py --model hi3d-official/Hi3Dv1.0 \
  --image creature_rgba.png --coarse-output creature_coarse.glb \
  --output creature_1024.glb --resolution 1024 --num-inference-steps 25 --seed 0
```
Hunyuan3D-2 mini licence applies to the coarse stage.

## 6. Seed sweep, then hero pass, with progress events

```python
from PIL import Image; import trimesh
from sparc3d import Sparc3DPipeline
def report(e): print(f"pass {e.pass_index+1}/{e.num_passes} step {e.step}/{e.num_inference_steps}")
pipe = Sparc3DPipeline.from_pretrained("hi3d-official/Hi3Dv1.0", progress_callback=report).to("cuda")
img = Image.open("dragon_rgba.png")
coarse = trimesh.load("dragon_coarse.glb", force="mesh", process=False)
for s in range(4):
    pipe(img, coarse, resolution=512, seed=s).mesh.export(f"dragon_512_s{s}.glb")
best = 2  # chosen by eye
pipe(img, coarse, resolution=1536, seed=best).mesh.export("dragon_1536.glb")
```

## 7. Restore scale and position

```python
import trimesh
c = trimesh.load("coarse.glb", force="mesh"); r = trimesh.load("refined.glb", force="mesh")
cmin, cmax = c.bounds; rmin, rmax = r.bounds
s = (cmax - cmin).max() / (rmax - rmin).max()
r.apply_translation(-(rmin + rmax) / 2); r.apply_scale(s); r.apply_translation((cmin + cmax) / 2)
r.export("refined_scaled.glb")
```

## 8. ComfyUI (T8 pack)

`Hi3DModelLoader` → `Hi3DLoadMesh` (coarse GLB) + `Load Image` (RGBA) → `Hi3DRefine` (resolution 1024, steps 25, seed 0, mask from alpha) → Save GLB. Read `report_json` for achieved resolution, faces and peak memory.
