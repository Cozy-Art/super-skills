# Ideogram 4.6 — Parameters

*Verified against developer.ideogram.ai (Generate, Precise Edit and Remix for 4.6; v2 llms.txt index), docs.ideogram.ai (Image Settings, Reference Images, JSON Prompting, Prompting Basics), ideogram.ai/models/4.6 and Runware's Ideogram 4.6 guides, December 2026. Items marked "(unverified — confirm on your platform)" were not confirmed first-party.*

Released **November 19, 2026**. All endpoints: base `https://api.ideogram.ai`, header `Api-Key: $IDEOGRAM_API_KEY`, `?dry_run=true` validates and prices without generating, storing or billing (returns a `PriceQuote`). `async: true` returns a `generation_id` to poll at `GET /v2/generations/{generation_id}`; `webhook_url` (HTTPS, ≤2,048 chars, private/loopback/metadata hosts rejected) gets an Ed25519-signed POST (keys at `https://api.ideogram.ai/v1/.well-known/jwks.json`). Errors: 400, 401, 402, 422 (safety), 429, 500, 503.

4.6 has **three** endpoints: Generate, Precise Edit, Remix. There is **no 4.6 Replace Background** (it exists for 4.5, 3.0 and GPT Image 2).

## 1. Generate — `POST /v2/image/generate/ideogram-4-6`

`application/json`, or `multipart/form-data` to send `images`/`mask`.

| Field | Values / range | Default | Notes |
|---|---|---|---|
| `prompt` | string, 1–10,000 chars | required | Natural language or 4.x JSON (as a string). With images it is the edit instruction. |
| `magic_prompt` | `auto`, `on`, `off` | `auto` | `auto`/`on` rewrite + expand. `off` keeps wording, converts to structured form. Valid JSON skips it unless `on`. With images, every mode converts to a structured edit prompt. |
| `images` | ≤5 files, JPEG/PNG/WEBP, ≤25 MB | — | Multipart only. **First is edited; rest are references.** Each 1:6–6:1. |
| `mask` | JPEG/PNG/WEBP, ≤25 MB | — | Black = edit, white = keep; greys round. Same dims as image 1, both colours required; ≤3 other images; `size` can't be set (output = image 1's size). |
| `size` | `auto`, `auto_2k`, `auto_4k`, `source`, `WIDTHxHEIGHT` | `auto` | See size rules. |
| `background` | `auto`, `transparent`, `opaque` | `auto` | |
| `quality` | `very_low`, `low`, `medium`, `high` | **`medium`** | Higher = slower and more expensive. `very_low` works with or without images but renders ≤2048×2048. |
| `seed` | 0–2,147,483,647 | random | Record the returned seed. |
| `num_images` | 1–8 | 1 | |
| `enable_copyright_detection` | bool | off | Adds latency; flagged → `is_image_safe: false`. |
| `async`, `webhook_url` | | `false` | |

Response: `generation_id`, `generation_kind`, `seed`, and (sync only) `data[]` with `prompt` (**effective prompt — save it**), `resolution`, `is_image_safe`, `seed`, `url`.

### Size rules

| Mode | Allowed |
|---|---|
| Text-only | `auto` (ratio chosen from the prompt at the default resolution, currently 2K) · `auto_2k` · `auto_4k` (not at `very_low`) · exact `WxH`. `source` → rejected. |
| With images | `auto` (from sources + prompt at 2K) · `auto_2k` · `auto_4k` · `source` (image 1's size, scaled down proportionally if too large) · exact `WxH` (reshapes the source). |
| Exact `WxH` | Multiples of 32 · each side ≥256 px · no side >8,192 px · total ≤16,777,216 px (4096×4096) · aspect ≤6:1. At `very_low`: total ≤4,194,304 px and no side >4,608 px. |
| With a mask | Omit `size`. |

Valid exact examples: `4096x4096` · `5440x3072` (16.7 MP, 16:9-ish) · `8192x2048` (4:1, 16.7 MP) · `3072x2048` (Runware's wide-ad example). Invalid: `8192x4096` (33.5 MP), `4096x4100` (not ×32).

Runware documents `width`/`height` as "any multiple of 32 from 32 to 4096" — narrower than Ideogram's own rules (≥256, sides to 8,192 if area allows). Use the host's limits on that host.

### Billing tiers (Generate)

Resolved output ≤1024×1024 → 1K · ≤2048×2048 → 2K · above → 4K. `auto` bills at the default (2K); `auto_2k` always 2K; `auto_4k` always 4K. The model page bills "anything at 2K or below … at the 2K price".

## 2. Precise Edit — `POST /v2/image/precise-edit/ideogram-4-6`

Multipart. Copies untouched pixels; output always matches the input's width and height (subject to the whole-image cap). References guide only. Supports multi-turn editing — each result becomes the next source.

| Field | Values / range | Default | Notes |
|---|---|---|---|
| `prompt` | 1–10,000 chars | required | Natural language or JSON. |
| `image` | JPEG/PNG/WEBP, ≤50 MB, ≤67,108,864 px (8192²) | required | |
| `reference_images` | ≤4, ≤50 MB each | — | ≤3 with a mask. |
| `mask` | same dims, ≤50 MB, black edit / white keep | — | Both colours required. |
| `context_window` | `none`, `auto`, `y_min,x_min,y_max,x_max` | **`auto`** | Below. |
| `quality` | `very_low`, `low`, `medium`, `high` | `medium` | `high` renders several candidates (most expensive). |
| `seed`, `num_images` (1–8), `enable_copyright_detection`, `async`, `webhook_url` | | | |

`context_window`:
- `none` — whole image, capped at **16,777,216 px** (4096²). Larger inputs are scaled down: 8192×8192 returns 4096×4096.
- `auto` — with a mask, fits a region around it at full resolution; without a mask = `none`; a mask over 16,777,216 px falls back to whole-image.
- `y_min,x_min,y_max,x_max` — **source pixels** (not the JSON 0–1000 grid), rows first, origin top-left, max edges exclusive; inside the image, ≥256 px per side, 1:6–6:1, ≤16,777,216 px; the mask must fall inside it. Output keeps full size; the rest returns unchanged.
- At `very_low` every limit drops to 4,194,304 px and 4,608 px per side.

**Billing:** price follows **source size** — a source over 2048×2048 bills at the 4K edit price (except at `very_low`). A smaller `context_window` does **not** lower the price.

## 3. Remix — `POST /v2/image/remix/ideogram-4-6`

Multipart. Docs index lists it under `images-remix/post-remix-image-v-2-ideogram-46`.

| Field | Values | Default | Notes |
|---|---|---|---|
| `prompt` | string | required | Always an edit; **no `magic_prompt`**. |
| `image` *or* `image_asset_identifier` | | — | Mutually exclusive. |
| `reference_images` *or* `reference_image_asset_identifiers` | ≤4 | — | Product, logo, style; guide only. |
| `image_weight` | 1–100 | server-chosen | 400 if combined with a different-aspect `size`. |
| `size` | `source` (2K) · `source_4k` · exact `WxH` (×32, ≥256, ≤4096×4096 total, ≤6:1) | `source` | Keep `source` to preserve the shape. |
| `quality`, `num_images` | | not stated | Enum and limits not documented on the page (unverified — assume Generate's values). |
| `enable_copyright_detection`, `async`, `webhook_url` | | | |

No price on the page — `dry_run` it.

## Image app settings (Ideogram 4.6)

| Control | Behaviour |
|---|---|
| Aspect ratio | Defaults to **Auto at 2K**. Resolution **2K or 4K**; **Custom** takes width and height. |
| References attached | Picker adds **Source image size** (first image's dimensions, scaled down if needed), plus Auto at 2K/4K, a preset ratio, or Custom. |
| Quality | Very low (up to 2K) · Low · **Medium (default for every account)** · High. |
| Number of images | Auto (4 on Ideogram models) or 1–8. |
| Magic Prompt | On by default; **hidden** when references are attached. |
| Background | Advanced: Auto (default) · Transparent · Opaque. Download PNG/WEBP to keep alpha. |
| Seed | Empty = Random. Same seed doesn't guarantee identical output; model switches always change it. |
| References | Up to **5**, JPEG/PNG/WebP ≤25 MB; field, drag/paste, "Use as reference" or `@` Library search. |
| Masks | Paint a mask for local changes (Precise Edit). |
| Not on 4.x | Negative prompt, style presets, style references, colour-palette control — 3.0 only. |

## Pricing (ideogram.ai/models/4.6, USD per image)

| Quality | Generate 2K | Generate 4K | Edit 2K | Edit 4K |
|---|---|---|---|---|
| Very low | $0.008 | — | $0.008 | — |
| Low | $0.03 | $0.06 | $0.03 | $0.06 |
| Medium | $0.06 | $0.12 | $0.06 | $0.20 |
| High | $0.10 | $0.20 | $0.22 | $0.60 |

- **Generate** columns = text-only Generate. **Edit** columns = Precise Edit **and Generate with reference images**.
- 4K = outputs up to 4096×4096; anything ≤2K bills at the 2K price.
- Precise Edit tier follows the **source** size (>2048² → 4K price except at very_low); context windows don't reduce it.
- Remix pricing unpublished → `dry_run`.

## Limits recap

| Item | Limit |
|---|---|
| Prompt | 1–10,000 characters |
| Native output | up to 16,777,216 px (4096²-equivalent), sides ≤8,192, ≤6:1; very_low ≤4,194,304 px / 4,608 a side |
| Generate images | 5 (first edited) · 4 with mask |
| Precise Edit / Remix references | 4 · 3 with mask (Precise Edit) |
| Precise Edit source | ≤67,108,864 px, ≤50 MB |
| Batch | 1–8 |
| Seed | 0–2,147,483,647 |
| Output | raster only (PNG ≠ SVG); no `output_format` field documented on Generate |

## Migration to 4.6

| From | Old | 4.6 |
|---|---|---|
| 4.5 | 1K/2K only; text-only exact sizes must be presets | `auto_2k` / `auto_4k`; exact sizes to 16.7 MP for text-only too |
| 4.5 | `quality` default `high` text-only, `medium` with images; app default High (paid) / Low (credits) | `medium` everywhere |
| 4.5 | `very_low` needs source images | `very_low` works text-only, ≤2K |
| 4.5 | Precise Edit whole-image cap 4.19 MP; price by quality only | cap 16.7 MP; price by quality **and** source size |
| 4.5 | High with references $0.22 flat | $0.22 at 2K, **$0.60 at 4K** |
| 4.5 | Remix `size` source / exact ≤2048² | adds `source_4k`; exact ≤4096² |
| 4.5 | Replace Background | not on 4.6 — call the 4.5 endpoint |
| 4.0 | `resolution`, `rendering_speed` (`turbo`) | `size`, `quality`; never send `turbo` |
| 3.0 | negative prompt, style presets/refs, palette control | positive phrasing; style in prose/JSON |
| All | JSON prompt | identical schema; revalidate layout and colour — pixels differ |

## curl examples

4K text-to-image:
```bash
curl -X POST 'https://api.ideogram.ai/v2/image/generate/ideogram-4-6' \
  -H "Api-Key: $IDEOGRAM_API_KEY" -H 'Content-Type: application/json' \
  -d '{
    "prompt": "A website hero photograph of a matte sage ceramic pour-over kettle on a pale oak counter. The kettle sits on the right third; the left half is a clean, softly lit cream wall. Eye-level three-quarter view, soft morning window light from the right, calm editorial product photography.",
    "magic_prompt": "off", "size": "auto_4k", "quality": "high",
    "background": "opaque", "seed": 4521, "num_images": 1
  }'
```

Character in a new scene (portrait first):
```bash
curl -X POST 'https://api.ideogram.ai/v2/image/generate/ideogram-4-6' \
  -H "Api-Key: $IDEOGRAM_API_KEY" \
  -F 'images=@portrait.png' \
  -F 'prompt=She reads a paper map at a rain-streaked train window at dusk, warm carriage light on her face, 50mm look. Keep her face, her hair, her glasses and her earring identical to image 1.' \
  -F 'size=auto_2k' -F 'quality=medium' -F 'seed=4521'
```

Precise masked edit on a large source:
```bash
curl -X POST 'https://api.ideogram.ai/v2/image/precise-edit/ideogram-4-6' \
  -H "Api-Key: $IDEOGRAM_API_KEY" \
  -F 'image=@hero-8k.png' -F 'mask=@label-mask.png' \
  -F 'prompt=Change the label text to "BATCH 07" in the same lettering, size and position. Keep everything else exactly the same.' \
  -F 'context_window=auto' -F 'quality=medium'
```

Price first: append `?dry_run=true`.
