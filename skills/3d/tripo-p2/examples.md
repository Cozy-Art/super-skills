# Tripo P2.0 — Examples

Untested request bodies for Tripo API v3 (`POST https://openapi.tripo3d.com/v3/generation/…`) unless noted. `//` lines are comments, not part of the body.

---

## 1. Simple prop (text)

```json
{ "model": "P2-20260801",
  "prompt": "Wooden treasure chest, rectangular body with curved lid, iron corner brackets, large front lock, one solid piece, worn oak and dark iron, stylized game asset",
  "negative_prompt": "no base, no text, no floating parts",
  "face_limit": 4000, "quad": true,
  "texture_quality": "standard", "pbr": true,
  "texture_version": "v3.5-20260815", "delight": false,
  "model_seed": 1201 }
```

---

## 2. Hard-surface hero prop (text)

```json
{ "model": "P2-20260801",
  "prompt": "Sci-fi plasma rifle, long rectangular barrel over a compact receiver, angled grip, top-mounted scope, beveled edges and sharp creases, panel lines, symmetrical side profile, gunmetal with orange accents",
  "negative_prompt": "no hands, no strap, no text, no stand",
  "face_limit": 10000, "quad": true,
  "texture_quality": "detailed", "pbr": true,
  "texture_version": "v3.5-20260815", "delight": false,
  "auto_size": true }
```

---

## 3. Rig-ready character from one concept image

```json
// POST /v3/generation/image-to-model
{ "model": "P2-20260801",
  "input": "<file_token from /v3/files, or a public PNG URL>",
  "face_limit": 15000, "quad": true,
  "texture_quality": "detailed", "pbr": true,
  "texture_version": "v3.5-20260815", "delight": true,
  "texture_alignment": "original_image",
  "enable_image_autofix": true,
  "model_seed": 42 }
```
Concept requirements: full body, A-pose, arms away from torso, white background. Then rig-check → rig `{"model": "v3.0-20260909", "rig_type": "biped", "spec": "mixamo"}` → retarget `{"animations": ["preset:walk"]}`.

---

## 4. Multiview character (best consistency)

```json
// POST /v3/generation/multiview-to-model
{ "model": "P2-20260801",
  "inputs": [ {"front": "<file_token>"}, {"left": "<file_token>"},
              {"back": "<file_token>"}, {"right": "<file_token>"} ],
  "face_limit": 20000, "quad": true,
  "texture_quality": "detailed", "pbr": true,
  "texture_version": "v3.5-20260815", "delight": true,
  "texture_alignment": "original_image", "orientation": "align_image",
  "model_seed": 7, "texture_seed": 7 }
```

---

## 5. Concept → views → mesh (chained, no uploads)

1. `POST /v3/generation/text-to-image` (e.g. model `seedream_v5`): "Stylized fox courier character, full body, A-pose, satchel on hip, 3D render style, studio lighting, plain white background".
2. `POST /v3/generation/image-to-multiview` with that task.
3. `POST /v3/generation/multiview-to-model`:
```json
{ "model": "P2-20260801",
  "inputs": [ {"task_id": "<image_to_multiview task id>"} ],
  "face_limit": 14000, "quad": true,
  "texture_quality": "detailed", "texture_version": "v3.5-20260815", "delight": true }
```
All within 7 days of each step.

---

## 6. Modular environment piece

```json
{ "model": "P2-20260801",
  "prompt": "Modular medieval stone wall segment, straight section 4 meters wide and 3 meters tall, rough cut stone blocks, wooden beam along the top, flat sides for tiling",
  "negative_prompt": "no ground, no plants, no doors",
  "face_limit": 3000, "quad": true,
  "texture_quality": "standard", "texture_version": "v3.5-20260815", "delight": false,
  "auto_size": true }
```

---

## 7. Stylized creature, then a colourway

```json
{ "model": "P2-20260801",
  "prompt": "Chunky toy-like dragon, round belly, short stubby legs, small folded wings, big head with rounded horns, soft vinyl collectible style, pastel teal",
  "negative_prompt": "no base, no fire, no scenery",
  "face_limit": 8000, "quad": true,
  "texture_quality": "standard", "texture_version": "v3.5-20260815", "delight": false,
  "image_seed": 300, "model_seed": 300, "texture_seed": 300 }
```
Colourway: same body with `"pastel coral"` in the prompt, same `image_seed` and `model_seed`, new `texture_seed` — then check the shape didn't move.

---

## 8. Fal fallback (single image)

```json
// fal: tripo3d/p2/image-to-3d
{ "image_url": "https://…/front.png",
  "face_limit": 12000, "quad": true,
  "texture": true, "pbr": true, "texture_quality": "detailed",
  "texture_version": "v3.5-20260815", "delight": true, "export_uv": true }
```
Fal has no P2 multiview. Price $1.20 at detailed.
