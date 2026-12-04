# Hy3D 3.6 — Examples

Untested. TokenHub `POST /v1/api/3d/submit` bodies; image URLs are placeholders.

---

## 1. Simple prop (text)

```json
{ "model": "hy-3d-3.6",
  "prompt": "A weathered brass ship's lantern with a glass chimney, riveted metal cage and a curved carry handle",
  "enable_pbr": true, "tex_res": "4k", "face_count": 300000 }
```

## 2. Stylized mascot (text + style)

```json
{ "model": "hy-3d-3.6",
  "prompt": "A small round yeti mascot standing upright, full body, chunky knitted scarf, oversized feet, friendly face",
  "style": "cartoon", "enable_pbr": true, "tex_res": "4k", "face_count": 500000 }
```

## 3. Environment piece (single image)

```json
{ "model": "hy-3d-3.6",
  "image_url": "https://…/neon-noodle-stall-concept.png",
  "enable_pbr": true, "tex_res": "4k", "face_count": 800000, "seam_less": true }
```

## 4. Hero character, film close-up (multi-view)

```json
{ "model": "hy-3d-3.6",
  "image_url": "https://…/detective-front.png",
  "multi_view_images": [
    { "view_type": "back", "view_image_url": "https://…/detective-back.png" },
    { "view_type": "left", "view_image_url": "https://…/detective-left.png" },
    { "view_type": "right", "view_image_url": "https://…/detective-right.png" },
    { "view_type": "left_front", "view_image_url": "https://…/detective-lf.png" },
    { "view_type": "right_front", "view_image_url": "https://…/detective-rf.png" } ],
  "enable_pbr": true, "tex_res": "8k", "tex_fmt": "png",
  "face_count": 2000000, "ao_strength": 0.5, "result_format": "fbx" }
```
Expect ~7 min and a ~90 MB GLB.

## 5. Keep the painted look (baked light)

```json
{ "model": "hy-3d-3.6",
  "image_url": "https://…/storybook-cottage.png",
  "bake_lighting": true, "enable_pbr": false,
  "tex_res": "4k", "face_count": 400000 }
```

## 6. Game-ready draft, retopo later

```json
{ "model": "hy-3d-3.6",
  "image_url": "https://…/sci-fi-crate.png",
  "enable_pbr": true, "tex_res": "2k", "tex_fmt": "webp",
  "face_count": 100000, "face_strict_mode": true }
```
Then smart topology (quads) → UV; export OBJ/FBX.

## 7. Print / sculpt base

```json
{ "model": "hy-3d-3.6",
  "image_url": "https://…/dragon-figurine.png",
  "generate_type": "Geometry", "face_count": 2000000, "result_format": "stl" }
```
Check thin walls before printing.

## 8. Porcelain object (text + style)

```json
{ "model": "hy-3d-3.6",
  "prompt": "A tall ceramic vase with a narrow neck and two dragon-shaped handles, floral pattern around the body",
  "style": "qinghuaci", "enable_pbr": true, "tex_res": "4k", "face_count": 500000 }
```

## Query

```json
// POST /v1/api/3d/query
{ "model": "hy-3d-3.6", "id": "<job id>" }
```
