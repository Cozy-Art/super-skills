# Hi3D v1.0 — Best Practices

Evidence labels: **(official)** repo docs / HF card / technical report · **(community)** ComfyUI packs, repacks, blogs · **(workflow)** recommended, untested.

## 1. The reference image (the real "prompt")

- Always an alpha cut-out; without alpha the background conditions the model (official).
- Same image and view as the coarse mesh; front or three-quarter-front, evenly lit, whole object in frame (workflow).
- Detail must be visible to be refined; hidden sides get plausible, less detailed geometry (official report).
- For heroes: make one sharp, high-detail concept view and use it for both the coarse generator and Hi3D (workflow).
- Avoid heavy stylized shading, hard cast shadows, text overlays, multiple objects (workflow — image encoders read shading as shape).

## 2. The coarse mesh

- Silhouette and part structure right first — "severe structural errors in the coarse mesh can persist" (official).
- Geometry-only coarse runs are enough — textures are discarded (workflow). Any face count works; it's voxelized to 64³ first.
- Keep the generator's orientation; don't pre-rotate or rescale (workflow; orientation sensitivity is untested).
- Merge into one object; small detached pieces get deleted (official).
- Watch logs for the voxel-budget warning on very complex meshes (official).

## 3. Choosing a coarse source (untested pairings)

| Source | Note |
|---|---|
| Hunyuan3D-2 mini | official demo pairing (`image_to_mesh.py`) |
| Meshy 7.1 (geometry only, standard) | cheap shape pass; 4K Ultra may already be detailed enough |
| Tripo P2 / H3.1 (no texture) | P2 is low-poly quads — refining then retopo again; prefer H-series for detail |
| Rodin Gen-2.5 (Low/Medium, Raw) | cheap tier as coarse, refine instead of Extreme-High |
| Hy3D 3.6 (Geometry, 100K–300K) | already up to 2M; test before paying GPU |

## 4. After refining

1. Restore scale/position from the coarse bounding box (align by bbox, not vertex mean).
2. Retopo (Meshy Remesh up to 300k / quads; Tripo retopo via Magnific `models3d_remesh`), UV unwrap, texture with the original image (Meshy Retexture, Hi3D texturing API, Magnific retexture) (workflow).
3. Print: rescale to mm, repair (manifold, holes, components), check wall thickness, then slice — not watertight by default (official + community).
4. Compare runs with geometric distance, not hashes (official).

## 5. Resolution choice

| Job | Resolution | Note |
|---|---|---|
| Quick look / 12 GB | 512 | one pass |
| Default production | 1024 | CLI default; ~1M faces |
| Hero / print | 1536 | ~2M faces; 48 GB+ or 24 GB offload and patience |
| Seed sweep | 512 × seeds 0–3 | then the winner at 1536 |

## 6. Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| Wrong anatomy survives | coarse mesh wrong | fix/regenerate coarse |
| Floor/background in mesh | no alpha | cut out / `--remove-background` |
| Small parts missing | <0.5% component filter | merge parts or re-add after |
| Coarser than expected + warning | voxel budget | simplify or split |
| RuntimeError at 1536 | >12M features or OOM | 1024, offload, bigger GPU |
| Bland back side | single-image conditioning | expected; sculpt or texture to hide |
| Reruns differ slightly | GPU nondeterminism | normal |
| Not printable | not watertight | repair before slicing |
| Install fails | flash-attn / spconv / CUDA | Docker image or pinned stack |
