# Rodin Gen-2.5 — Examples

These requests are untested. Official API calls are multipart form; they're shown here as JSON, and arrays mean repeated fields.

---

## 1. Simple prop from text (Basic API OK)

```json
// POST /api/v2/rodin
{ "tier": "Gen-2.5-Low",
  "prompt": "A weathered wooden treasure chest for a fantasy game, rounded lid, brass hinges and lock, single object",
  "mesh_mode": "Quad", "quality": "medium",
  "material": "PBR", "geometry_file_format": "glb", "seed": 4242 }
```

---

## 2. Hero prop from labeled views (Full API)

```json
{ "tier": "Gen-2.5-High",
  "images": ["front.png", "back.png", "left.png"],
  "image_label": ["F", "B", "L"],
  "mesh_mode": "Raw", "quality": "high",
  "material": "PBR", "addons": ["HighPack"], "uhd_texture": true,
  "texture_delight": true, "preview_render": true,
  "geometry_file_format": "glb" }
```
Expect roughly 1M triangles and an 8K base color.

---

## 3. Character ready to rig, then rig it

```json
// POST /api/v2/rodin
{ "tier": "Gen-2.5-Medium",
  "images": ["detective_front.png", "detective_back.png"],
  "image_label": ["F", "B"],
  "TAPose": true, "mesh_mode": "Quad", "quality_override": 50000,
  "material": "PBR", "is_symmetric": "balanced",
  "bbox_condition": [50, 180, 30] }
```
```json
// POST /api/v2/rigging
{ "asset_id": "<uuid from step 1>",
  "bone_template": "human", "skinning_method": "core",
  "animation_preset": ["human/Walking"], "in_place": true,
  "geometry_file_format": "fbx" }
```
Confirm the mesh faces +Z with +Y up before rigging.

---

## 4. Creature with a described skeleton

```json
// POST /api/v2/rigging
{ "asset_id": "<uuid>",
  "bone_template": "custom",
  "skeleton_description": "Four-legged lizard: spine of 6 bones from hips to neck, head with a jaw bone, four legs each with upper, lower, foot and 3 toe bones, a tail chain of 10 bones, two ear bones.",
  "image": "lizard_front.png",
  "skinning_method": "shell", "geometry_file_format": "glb" }
```
For exact control, swap `skeleton_description` for a `hierarchy` JSON array (≤256 nodes).

---

## 5. Environment piece with fixed proportions (Fal)

```json
// fal-ai/hyper3d/rodin/v2.5
{ "image_urls": ["https://…/stone_well.png"],
  "tier": "Gen-2.5-High",
  "quality_mesh_option": "150K Triangle",
  "material": "PBR", "texture_mode": "high",
  "bbox_condition": [120, 160, 120],
  "geometry_file_format": "glb", "seed": 7 }
```

---

## 6. Fast text draft (Fal, $0.10)

```json
// fal-ai/hyper3d/rodin/v2.5/text-to-3d/fast
{ "prompt": "A modular sci-fi cargo crate with hex panels and orange status lights, single object",
  "tier": "Gen-2.5-Low",
  "quality_mesh_option": "8K Quad",
  "material": "Shaded" }
```
Once the shape is approved, rerun with the same seed at High.

---

## 7. Style-matched retexture of a set (once per mesh)

```json
// POST /api/v2/rodin_texture_only
{ "model": "lamp_post.glb",
  "image": "noir_style_ref.png",
  "prompt": "rain-slicked cast iron, flaking black paint",
  "material": "PBR", "resolution": "High",
  "texture_delight": true, "reference_scale": 0.8, "seed": 11 }
```

---

## 8. Low-poly background copy + parts split

```json
// POST /api/v2/polygen
{ "asset_id": "<uuid>", "face_count": 3000, "mesh_mode": "Quad",
  "material": "PBR", "resolution": "Basic", "geometry_file_format": "glb" }
```
```json
// POST /api/v2/bang
{ "asset_id": "<uuid>", "strength": 4,
  "instruction": "separate the doors, the four wheels and the hood",
  "mesh_mode": "Quad", "quality_override": 40000 }
```
