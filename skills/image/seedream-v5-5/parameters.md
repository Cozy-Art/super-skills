# Seedream 5.5 — Parameters

*Verified against BytePlus ModelArk docs (Dola Seedream 5.5 tutorial, image-generation API reference), Runware's Seedream 5.5 model page, schema.json and guides, December 2026. Items marked "(unverified — confirm on your platform)" were not confirmed first-party.*

Released **November 9, 2026**. Model IDs: ModelArk **`dola-seedream-5-5-261028`** (or your `ep-…` inference endpoint ID) · Runware **`bytedance:seedream@5.5`** (status live). Other hosts (Vercel AI Gateway `bytedance/seedream-5.5`, WaveSpeed, APIMart, Evolink …) use their own names and fields.

## 1. BytePlus ModelArk

`POST https://ark.ap-southeast.bytepluses.com/api/v3/images/generations` · `Authorization: Bearer $ARK_API_KEY`

| Field | Values / limits | Default | Notes |
|---|---|---|---|
| `model` | `dola-seedream-5-5-261028` or `ep-…` | required | |
| `prompt` | string | required | Guidance: ≤300 Chinese characters or ≤600 English words. 5.5 also accepts RU, AR, FIL, TH, TR, KO, MS, ES, PT, ID, FR, DE, VI, JA. |
| `image` | URL or `data:image/<fmt>;base64,…`; string or array | — | Generation: ≤10 references. Layer decomposition: exactly one. |
| `size` (tier) | `1K`, `1.5K`, `2K` | `2K` | Recommended method — aspect ratio is **described in the prompt**. |
| `size` (pixels) | `"widthxheight"`, total 921,600 (1280×720) – 8,294,400 (2880×2880), aspect 1/16–16 | — | 16:9 max 3840×2160. Never combine with a tier. |
| `background` | `auto`, `transparent`, `opaque` | `auto` | Generation only; error in layer decomposition. `transparent` requires `png`. |
| `output_format` | `png`, `jpeg` | **`png`** | (5.0 Pro/Flash default jpeg.) Decomposition: base image only; layers always PNG. |
| `response_format` | `url`, `b64_json` | `url` | URLs valid **24 hours**. |
| `watermark` | bool | **`true`** | Adds an "AI generated" mark lower-right — set `false` for clean output. |
| `optimize_prompt_options.mode` | `standard` | `standard` | `fast` not supported on 5.5. |
| `layer_decomposition` | bool | — | See §3. |
| `layer_decomposition_options.max_images` | 2–100 incl. base | 30 | |
| `layer_decomposition_options.text_recognition` | bool | — | Rich-text OCR on regular text layers only. |
| `sequential_image_generation`, `stream` | — | — | **Not supported on 5.5.** |
| seed | — | — | Not documented. |

Input images (generation): jpeg, png, webp, bmp, tiff, gif, heic, heif · 196–36,000,000 px total · each side >14 px · aspect 1/16–16 · ≤30 MB.

Rate limits: per-account images-per-minute (IPM) per model version (see ModelArk model list); over-limit requests fail. Decomposition pre-deducts IPM by `max_images` and refunds unused.

## 2. Runware

`taskType: "imageInference"`, `taskUUID` (fresh UUID v4), `model: "bytedance:seedream@5.5"`.

| Field | Values / limits | Default |
|---|---|---|
| `positivePrompt` | 1–10,000 chars; required unless `layerDecomposition` | — |
| `width` + `height` | each 256–16,383, together; area 921,600–8,294,400; aspect 1:16–16:1 | — |
| `resolution` | `1K` (~1 MP), `1.5K` (~2.4 MP), `2K` (~4.2 MP), `3K` (~8.3 MP — **requires a reference image**, takes its shape) | — |
| `inputs.referenceImages` | 1–10 (URL, UUID, data URI, base64); each ≥15 px short side, ≤36 MP, ≤30 MB, 1:16–16:1 | — |
| `numberResults` | 1–20 | 1 |
| `settings.background` | `auto`, `transparent`, `opaque` | `auto` |
| `settings.layerDecomposition` | bool | — |
| `settings.layerDecompositionMaxImages` | 2–100 incl. base | 30 |
| `settings.layerDecompositionTextRecognition` | bool | — |
| `settings.safetyIdentifier` | 1–64 chars | — |
| `outputFormat` | `JPG`, `PNG`, `WEBP` | `JPG` (PNG when transparent) |
| `outputQuality` | 20–99 (compression, not inference effort) | 95 |
| `outputType` | `URL`, `base64Data`, `dataURI` | `URL` |
| `deliveryMethod` | `sync`, `async` | `sync` (HTTP sync still running at 120 s continues async; fetch with `getResponse`) |
| `includeCost`, `ttl` (≥60 s, URL only), `safety.checkContent`, `safety.blockContent` | | |

Rules: send **either** `inputs.referenceImages`, `width`/`height`, or `resolution` (never resolution with width/height). With references and no size → 2K in the reference's aspect ratio; explicit width/height override. No request `seed` (the response returns one, informational) and no `negativePrompt`.

## 3. Layer decomposition

Splits one image into an opaque base + transparent PNG layers (up to 99 layers; `max_images` 2–100 counts the base). The model may return fewer. Larger `max_images` → finer split (a documented run asked for 40 and got 33).

| | ModelArk | Runware |
|---|---|---|
| Input | one PNG/JPEG, 512×512–6000×6000 (262,144–36,000,000 px) | one reference, ≥262,144 px |
| Size | tiers `1K`/`1.5K`/`2K`/`auto` (default `auto`) | `resolution` 1K/1.5K/2K; no width/height |
| Background | not allowed | not allowed |
| Prompt | optional — say how to split, or let the model plan | optional |
| OCR | `text_recognition` — regular text only (not artistic/handwritten) | `layerDecompositionTextRecognition` |
| Billing | each base/layer is an output | each base/layer billed |

## Size tiers and safe exact sizes

| Tier | Pixel budget |
|---|---|
| 1K | ~1 MP |
| 1.5K | ~2.4 MP (Runware price break at 2.61 MP) |
| 2K | ~4.2 MP (default on ModelArk) |
| 3K | ~8.3 MP (Runware, reference-shaped only) |

Valid exact sizes: `1536x1536` · `2048x2048` · `2880x2880` (max square) · `1536x2048` · `2560x1440` · `3840x2160` (max 16:9) · `1080x1920` · `2160x3840`. Also valid: `1024x1024` (1,048,576 px). Invalid: `4096x4096` (16.8 MP — too large), `4096x2304` (9.4 MP — too large), `1024x768` (786,432 px — too small).

## RGBA transparency

- 5.5 is the only listed Seedream that generates **RGBA directly from text**, and from up to 10 references without needing alpha in the inputs (5.0 Pro/Flash need one alpha PNG).
- ModelArk: `background: transparent` + `output_format: png`. Runware: `settings.background: transparent` + PNG or WEBP.
- Multi-turn editing is steadier with RGB inputs and `background: opaque`.

## Pricing

| Host | Price |
|---|---|
| Runware | $0.02 per output up to 1.5K (≤2.61 MP) · $0.035 for 2K (2.61–4.63 MP) · $0.079 above 2K (4.63–8.29 MP) · +$0.008 per reference image · decomposition bills every base/layer · ~39 s per request measured end to end |
| Vercel AI Gateway | $0.035/image (third-party listing) |
| ModelArk | not published in the 5.5 docs (unverified — check the ModelArk pricing page) |

## Migration

| From | Change for 5.5 |
|---|---|
| 5.0 Pro / Flash | `output_format` default jpeg → **png**; `background` default opaque → **auto**; text-to-RGBA now possible; decomposition layers 16 → 99 with `max_images`; rich-text OCR; prompt optimization `fast` gone (Pro). |
| 5.0 Lite / 4.5 | references 14 → **10**; `sequential_image_generation` and `stream` **not supported**; sizes 2K/3K/4K presets → 1K/1.5K/2K tiers + exact pixels ≤8.29 MP; negative_prompt (4.5) → in-prompt exclusions. |
| All | Keep well-written natural-language prompts, quoted text and explicit keep lists; revalidate on your own images; set `watermark: false` on ModelArk if needed. |

## Examples

ModelArk text-to-image:
```bash
curl -X POST https://ark.ap-southeast.bytepluses.com/api/v3/images/generations \
  -H "Content-Type: application/json" -H "Authorization: Bearer $ARK_API_KEY" \
  -d '{
    "model": "dola-seedream-5-5-261028",
    "prompt": "A wide cinematic establishing frame of a remote observatory on a basalt headland above a cold sea. The observatory sits on the right third; a narrow path enters from the lower left. Blue-hour skylight and one warm doorway light. Slightly elevated viewpoint, wide 28mm look, layered fog. Leave the upper left as open sky. No people, no text.",
    "size": "2560x1440",
    "output_format": "png",
    "response_format": "url",
    "watermark": false
  }'
```

ModelArk edit (references as an array, in role order):
```json
{
  "model": "dola-seedream-5-5-261028",
  "prompt": "Using image 1, change only the observatory doorway light from amber to red. Keep the building, coastline, fog, path, camera angle, crop and all other lighting unchanged.",
  "image": ["https://your-host.example/approved-frame.png"],
  "size": "2560x1440",
  "background": "opaque",
  "watermark": false
}
```

ModelArk layer decomposition:
```json
{
  "model": "dola-seedream-5-5-261028",
  "image": "https://your-host.example/poster.png",
  "layer_decomposition": true,
  "layer_decomposition_options": { "max_images": 30, "text_recognition": true },
  "size": "auto",
  "output_format": "png"
}
```

Runware text-to-image:
```json
[{
  "taskType": "imageInference",
  "taskUUID": "83c17d3e-2b9d-4dc9-84c7-b35e72689a10",
  "model": "bytedance:seedream@5.5",
  "positivePrompt": "A studio product photograph of one matte forest-green ceramic mug ... No text, no logo, no extra objects.",
  "width": 2048, "height": 2048,
  "outputFormat": "PNG",
  "settings": { "background": "opaque" }
}]
```
