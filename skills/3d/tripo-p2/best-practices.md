# Tripo P2.0 — Best Practices

Evidence labels: **(doc)** Tripo developer docs / press release · **(host)** Fal, WaveSpeed, ComfyUI, 3D AI Studio docs · **(community)** tutorials and blogs · **(workflow)** recommended practice.

## 1. Choose the model first

| Deliverable | Model |
|---|---|
| Rig-ready character, animated prop, artist-editable mesh, real-time engine asset | **P2** (quads) |
| High surface detail, 3D print, cinematic close-up | H3.1 (up to 1.5M/2M faces) or H3.5 when public |
| Very fast, very low-poly | P1 |
| Dense shape that also needs quads | H3.1 `quad: true` (to 150k) or retopology v3.0 after H3.1 |

P2 is "built for games and real-time pipelines" with meshes "easier to edit, rig, and animate" (doc). Tripo's own product lead called animatable edge-loop placement "active research" — test joints before promising rig-ready output (community).

## 2. Text prompts

- Formula: **Subject + Form + Key details + Material + Style** (Tripo tutorial).
- Silhouette in 2–3 words, then proportions, then parts (community).
- One object only; second objects get dropped or fused (community).
- Real names and explicit scale (doc + community).
- Structural words: "one solid piece", "watertight", "symmetrical", "beveled edges", "sharp creases", "panel lines" (community).
- Materials help PBR — Tripo's API page: "Include material and style hints for better PBR results" (doc). A Tripo blog warns surface words can bake into geometry (community). Rule: materials last; if shapes look lumpy or painted, drop them and retexture.
- Leave out scenes and lighting words (community).
- Exclusions in `negative_prompt` (≤255).
- Good vs bad (doc): "A low-poly medieval wooden treasure chest with iron hinges and a rusty lock" vs "A box".

## 3. Image input

- One subject, centered, entire object visible, clean or removed background, high contrast (doc + community).
- PNG preferred, ≥2,048 px if available (community); ≤20 MB (doc).
- Cut the subject out yourself if auto-segmentation looks soft (community).
- Strong shadows in the photo → `delight: true` (doc).
- `texture_alignment: "original_image"` keeps the texture faithful to the picture; `"geometry"` favours mesh fit (doc).
- `enable_image_autofix` for low-quality inputs (doc).

## 4. Multiview

- 2–4 views of the same object from one session, consistent light, 30–60% overlap (community).
- Front is mandatory; add the back first for characters (doc + community).
- Use view keys (`{"front": …}`) — order then doesn't matter (doc).
- No good photos? Generate them: text-to-image → image-to-multiview → chain the `task_id` (doc).

## 5. Face budget

| Asset | Suggested `face_limit` (untested starting points) |
|---|---|
| Background / mobile prop | 1,500–4,000 (tris or quads) |
| Modular environment piece | 2,000–6,000 quads |
| Hero prop | 6,000–12,000 quads |
| Rig-ready character | 12,000–20,000 quads |
| Cinematic close-up | consider H3.1/H3.5 |

Minimums: ≥150 simple, ≥250 complex (doc). Real-time range 10k–50k faces (community). Quads read cleaner per face, so budgets can sit lower than for tris (workflow).

## 6. Textures

- Always send `texture_version` and `delight` explicitly — defaults changed in Nov 2026 and differ between Tripo and hosts (doc + host).
- `fast` = same size and price as standard, v3.5 only (doc).
- Shape fine, texture wrong → keep `model_seed`, change `texture_seed` (doc).
- Seams/colour shifts across views → consistent lighting; `delight: true` (community + doc).

## 7. Failure modes

| Problem | Fix |
|---|---|
| Floating or disconnected bits | "one solid piece"; remove small accessories; `negative_prompt` "floating parts" |
| Wrong proportions | explicit ratios or a comparison object |
| Holes or mushy back | multiview with a back view |
| Soft machinery | "beveled", "sharp creases", "panel lines" |
| Texture doesn't match photo | `texture_alignment: "original_image"` |
| Baked shadows in texture | `delight: true` |
| GLB empty after a quad run | expected — quad output is FBX |
| 400 / 2015 | a retired v2.5 string somewhere |
| 400 / 2006 | chained task expired (7 days) |
| 400 with `quad` | sent to P1 |
| Fal multiview missing | not offered for P2 — use Tripo or WaveSpeed |
| Magnific asset not quad | Magnific has no quad toggle |
