# Meshy 7.1 — Examples

Untested. **API v2** (`POST https://api.meshy.ai/openapi/v2/<endpoint>`) unless marked.

---

## 1. Simple prop (text, one call)

```json
// /text-to-3d
{ "prompt": "A weathered wooden treasure chest with brass hinges and a rounded lid, stylized game asset, single object, no base",
  "ai_model": "latest",
  "texture_model": "meshy-7",
  "texture_prompt": "worn oak planks, tarnished brass fittings, hand-painted stylized look",
  "enable_pbr": true, "texture_resolution": "2k",
  "target_formats": ["glb"] }
```
30 credits.

---

## 2. Character for rigging (text)

```json
// /text-to-3d
{ "prompt": "A stocky dwarf blacksmith wearing a leather apron and heavy boots, braided beard, stylized fantasy game art, roughly 1.4 meters tall, single character, no props",
  "ai_model": "latest", "pose_mode": "a-pose",
  "texture_model": "meshy-7", "enable_pbr": true, "texture_resolution": "2k",
  "target_formats": ["glb", "fbx"] }
```
```json
// /rigging/check  →  /rigging
{ "input_task_id": "<id>", "height_meters": 1.4,
  "skeleton_template": "mixamo", "include_fingers": true }
```

---

## 3. Game-ready environment piece

```json
// /text-to-3d (Text to 3D still reads model_type)
{ "prompt": "A small stone cottage, medieval European style, thatched roof, single-story scale, game-ready, clean edges, minimal geometry",
  "model_type": "smart-topology", "ai_model": "meshy-t2.5",
  "target_polycount": 8000,
  "texture_model": "meshy-7", "enable_pbr": true }
```

---

## 4. Hero prop from concept art (max detail)

```json
// /image-to-3d
{ "image_url": "<front concept, plain background>",
  "ai_model": "meshy-7.1", "geometry_resolution": "4k",
  "texture_model": "meshy-7", "enable_pbr": true, "texture_resolution": "4k",
  "image_enhancement": false,
  "target_formats": ["glb", "fbx"] }
```
30 + 5 = 35 credits.

---

## 5. Multi-view character

```json
// /multi-image-to-3d
{ "image_urls": ["<front>", "<side>", "<back>", "<three-quarter>"],
  "ai_model": "latest", "geometry_resolution": "2k", "pose_mode": "a-pose",
  "texture_model": "meshy-7",
  "texture_image_urls": ["<front color ref>", "<back color ref>"],
  "enable_pbr": true, "texture_resolution": "4k" }
```

---

## 6. Stylized matched set with N1 (per prop)

```json
// /retexture
{ "input_task_id": "<untextured mesh>",
  "texture_model": "meshy-n1",
  "texture_image_url": "<shared style frame>",
  "uv_mode": "preserve" }
```
10 credits each; 2K base color, no PBR, no text.

---

## 7. Walking quadruped

Image to 3D from a clean side view (no `pose_mode`) → Rigging Check →
```json
// /rigging
{ "input_task_id": "<id>", "animation_type": "quadruped", "height_meters": 0.9 }
```
→ `/animations` with a quadruped `action_id` from `GET /animations/library` (`rig_type: quadruped`).

---

## 8. Mood variant without new geometry

```json
// /retexture
{ "input_task_id": "<approved mesh>",
  "texture_model": "meshy-7",
  "texture_prompt": "rain-soaked neon noir, wet asphalt sheen, chipped teal paint, cinematic grime",
  "enable_pbr": true, "texture_resolution": "4k",
  "uv_mode": "preserve" }
```

---

## 9. Model Edit (shape change, no regeneration)

```json
// /model-edit
{ "input_task_id": "<untextured 7.1 image-to-3d task, standard or 2k>",
  "prompt": "Make the helmet's visor taller and add two short horns on top." }
```
20 credits; returns an untextured GLB — then Retexture.

---

## v1 fallback (until Mar 15, 2027)

Text: `{"mode":"preview", "prompt":"…", "ai_model":"latest"}` then `{"mode":"refine", "preview_task_id":"<id>", "enable_pbr":true, "texture_prompt":"…"}`. Retexture: `ai_model`, `text_style_prompt` / `image_style_url`, `enable_original_uv: true`. Rigging default skeleton `meshyrig`.
