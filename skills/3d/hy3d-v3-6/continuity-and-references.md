# Hy3D 3.6 — Continuity and References

## References

Only images: one concept image, or a front + up to 7 views of the same object. No style-reference slot, character slot or seed. Identity and style continuity come from the inputs.

## Keeping characters and sets consistent

1. Make a character turnaround in your image model: front, back, left, right, ideally `left_front` / `right_front`. Reuse those exact files for every rerun.
2. Keep `face_count`, `tex_res`, `enable_pbr`, `bake_lighting: false`, `seam_less` the same across a set.
3. One object per job; split scenes into props and characters.
4. Record per asset: inputs and view types, settings, job id, download time, stored files.

## Editing and post chain

No edit/extend call in 3.6 — rerun with changed inputs or post-process:
1. **Smart topology** (PolyGen; mostly quads) → export OBJ/FBX to keep quads.
2. **Parts** (PartGen / Part API) when one model needs separable pieces.
3. **UV unwrap** (AutoUV is also listed as built-in).
4. **Rig + skin**, then **text-to-motion** or the web creator's motion templates.
5. **Retexture** an existing mesh (texture transfer from references).
These are separate, separately billed tools; their acceptance of 3.6 meshes is undocumented.

## Time

Static meshes only — no duration, frames or keyframes. Animation lives in the rig/motion tools and your editor.

## Migration from 3.0 / 3.1 (legacy ai3d → TokenHub)

| 3.1 (PascalCase) | 3.6 (snake_case) |
|---|---|
| `FaceCount` | `face_count` (default now 2M — set it) |
| `EnablePBR` | `enable_pbr` |
| `GenerateType` (`Normal`, `Geometry`, `LowPoly`, `Sketch`) | `generate_type` (`Normal`, `Geometry` only) |
| `PolygonType` (quads) | removed — smart topology step |
| `MultiViewImages` | `multi_view_images` |
| `ResultFormat` (uppercase) | `result_format` (lowercase) |
| — | new: `face_strict_mode`, `style`, `seam_less`, `tex_res`, `tex_fmt`, `bake_lighting`, `ao_strength` |

3.1: max 1.5M faces, default 500K, up to 4K textures, 3–5 min. 3.6: max 2M, default 2M, up to 8K, 4–9 min.
