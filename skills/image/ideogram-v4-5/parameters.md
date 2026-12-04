# Ideogram 4.5 — Parameters

*Verified against developer.ideogram.ai v2 API references (Generate, Precise Edit, Remix, Replace Background), docs.ideogram.ai (Models, Image Settings, Reference Images, JSON Prompting, Prompting Basics) and ideogram.ai/models/4.5, December 2026. Items marked "(unverified — confirm on your platform)" were not confirmed in first-party docs.*

All endpoints: base `https://api.ideogram.ai`, header `Api-Key: $IDEOGRAM_API_KEY`, query `?dry_run=true` validates and prices a request without generating, storing, billing or safety-reviewing it (returns a `PriceQuote`). `async: true` returns a `generation_id`; poll `GET /v2/generations/{generation_id}` or set `webhook_url` (HTTPS, ≤2,048 chars, private/loopback/metadata hosts rejected, Ed25519-signed, keys at `https://api.ideogram.ai/v1/.well-known/jwks.json`). Errors: 400, 401, 402, 422 (safety), 429, 500, 503.

## 1. Generate — `POST /v2/image/generate/ideogram-4-5`

`application/json` for text-only; `multipart/form-data` to upload `images`/`mask`.

| Field | Values / range | Default | Notes |
|---|---|---|---|
| `prompt` | string, 1–10,000 chars | required | Natural language or 4.x JSON prompt (sent as a *string*). With images it is the edit instruction. |
| `magic_prompt` | `auto`, `on`, `off` | `auto` | `auto`/`on` rewrite + expand prose. `off` keeps wording, still converts to structured form. Valid JSON skips it unless `on`. With images, every mode converts to a structured edit prompt. |
| `images` | ≤5 files, JPEG/PNG/WEBP, ≤25 MB each | — | Multipart only. **First image is edited; the rest are references.** Each source aspect ratio must be 1:6–6:1. |
| `mask` | file, JPEG/PNG/WEBP, ≤25 MB | — | Black = edit, white = keep; greys round to nearest. Same width/height as image 1; must contain both colours. With a mask: ≤3 other images, and `size` can't be set. |
| `size` | `auto`, `source`, `WIDTHxHEIGHT` | `auto` | See size rules below. |
| `background` | `auto`, `transparent`, `opaque` | `auto` | Set explicitly for predictable pipelines. |
| `quality` | `very_low`, `low`, `medium`, `high` | `high` without images, `medium` with | `very_low` requires source images. |
| `seed` | 0–2,147,483,647 | random | Returned in the response; record it. |
| `num_images` | 1–8 | 1 | |
| `enable_copyright_detection` | bool | off | Adds latency; flagged images return `is_image_safe: false`. |
| `async`, `webhook_url` | | `false` | See top. |

Response: `generation_id`, `generation_kind` (`sampling`/`workflow`), `seed`, and (sync only) `data[]` with `prompt` (the **effective** prompt — save it), `resolution`, `is_image_safe`, `seed`, `url`. Download URLs promptly.

### Size rules

| Mode | Allowed |
|---|---|
| Text-only | `auto` (model picks; bills as 2K) or an exact supported 1K/2K **preset**. `source` → rejected. Custom dimensions → rejected unless they match a preset. |
| With images | `auto` (a supported 2K size), `source` (image 1's size, scaled down proportionally if too large), or exact custom `WxH`. |
| Exact custom size | Both sides multiples of 32, each ≥256 px, area ≤4,194,304 px (2048×2048), aspect ≤6:1. The source is reshaped to it. |
| With a mask | Omit `size`; output = image 1's size. |

Documented preset examples: `1024x1024`, `2048x2048`, `1440x2880`. The full preset list is not published on the API page — use the app's ratio list (below) or `dry_run` to validate. Valid custom example with images: `3072x1024` (3:1, 3.1 MP).

## 2. Precise Edit — `POST /v2/image/precise-edit/ideogram-4-5`

Multipart. Copies source pixels the edit doesn't meaningfully change; output **always matches the input's width and height** (subject to the whole-image cap below). References guide but are never edited.

| Field | Values / range | Default | Notes |
|---|---|---|---|
| `prompt` | 1–10,000 chars | required | Natural language or valid JSON. |
| `image` | JPEG/PNG/WEBP, ≤50 MB, ≤67,108,864 px (8192²) | required | The image being edited. |
| `reference_images` | ≤4 files, ≤50 MB each | — | ≤3 when a mask is sent. |
| `mask` | same dims as `image`, ≤50 MB | — | Black edit / white keep; both colours required. |
| `context_window` | `none`, `auto`, `y_min,x_min,y_max,x_max` | **`auto`** | See below. |
| `quality` | `very_low`, `low`, `medium`, `high` | `medium` | The **only** field that affects price. |
| `seed`, `num_images` (1–8), `enable_copyright_detection`, `async`, `webhook_url` | | | As Generate. |

`context_window`:
- `none` — edits the whole image, bounded to 4,194,304 px. **A larger image comes back scaled down** (8192×8192 → 2048×2048).
- `auto` — with a mask, fits a region around the masked area and keeps full resolution; without a mask, behaves like `none`; if the mask covers >4,194,304 px it falls back to whole-image.
- `y_min,x_min,y_max,x_max` — **pixel** coordinates of the source (not the JSON 0–1000 grid), rows first, origin top-left, max edges exclusive. Must lie inside the image, ≥256 px per side, 1:6–6:1, ≤4,194,304 px. A mask may only select pixels inside it. With a region set, the output keeps the image's own size and the rest returns unchanged.
  - `512,1024,2048,3072` → starts 512 px down, 1024 px across; 2048 wide × 1536 tall.

**Large canvases (>4 MP):** always send a mask with `auto` or an explicit region, then verify returned dimensions.

## 3. Remix — `POST /v2/image/remix/ideogram-4-5`

"Transform an existing image … guided by a text prompt." Multipart.

| Field | Values | Default | Notes |
|---|---|---|---|
| `prompt` | string | required | Always an edit instruction; **no `magic_prompt`**. |
| `image` *or* `image_asset_identifier` | file / existing asset | — | Mutually exclusive. |
| `reference_images` *or* `reference_image_asset_identifiers` | ≤4 files | — | Guide only, not transformed. |
| `image_weight` | 1–100 | server-chosen from prompt | How closely to follow the source. Only valid if output keeps the source aspect ratio (else 400). |
| `size` | `source` or supported exact size (e.g. `2048x2048`, `1440x2560`) | `source` | `source` = closest supported size in the source shape. |
| `quality`, `num_images` | | not stated | Enum and max not documented on the Remix page (unverified — confirm on your platform; assume the Generate values). |
| `enable_copyright_detection`, `async`, `webhook_url` | | | As Generate. |

## 4. Replace Background — `POST /v2/image/replace-background/ideogram-4-5`

Rebuilds the background of a source image to match the setting in a second photo, at 4.5's highest quality. **Asynchronous only** — poll or webhook.

| Field | Notes |
|---|---|
| `image` | required; JPEG, PNG, WEBP, HEIF, AVIF, GIF, BMP, TIFF, MPO; ≤50 MB; aspect within the model maximum. |
| `background_reference` | required; photo of the target setting; same aspect limit. **People in it are not copied.** |
| `num_images` | optional; default/max not documented. |
| `private` | optional; private when omitted. |
| `webhook_url` | optional. |

No prompt field. Keeps the source's people and aspect ratio. 403 = account not authorised for this endpoint.

## Image app settings (Ideogram 4.5)

| Control | Behaviour |
|---|---|
| Aspect ratio | Defaults to **Auto**; Square / Landscape / Portrait groups. Panoramic ratios reported as 2:1, 12:5, 22:9, 23:9, 8:3, 3:1 and portrait mirrors (list from secondary sources; unverified — confirm on your platform). **3:1 and 1:3 are 2K-only** (verified). |
| Resolution | 1K or 2K, shown only after a fixed ratio is chosen. |
| References attached | Aspect ratio + Resolution are replaced by **Size**: Auto · Source image size · Custom (multiples of 32, ≥256, ≤4,194,304 px, ≤6:1). |
| Quality | Very low (references only) · Low · Medium · High. Default **High** on paid plans; **Low** on pay-as-you-go / weekly credits. |
| Number of images | Auto (= 4 on Ideogram models) or 1–8. |
| Magic Prompt | On by default; disappears when references are attached. |
| Background | Advanced: Auto (default) · Transparent · Opaque; with or without references. Download PNG/WEBP to keep alpha. |
| Seed | Advanced: empty = "Random". Same seed doesn't guarantee identical output; switching model always changes it. |
| References | Up to **5**; JPEG/PNG/WebP ≤25 MB; added via the field, drag/paste, "Use as reference", or `@` Library search (≤50 results). |
| Negative prompt, style presets, style references, colour palette | **Ideogram 3.0 only.** Not available on 4.5. |
| Masks | Precise Edit in the Image app; Select area / AI edit in Studio (paid). |

## Pricing (ideogram.ai/models/4.5, Dec 2026)

| Quality | Generate (text only) | Generate (with references) | Precise Edit |
|---|---|---|---|
| Very low | — | $0.008 | $0.008 |
| Low | $0.03 | $0.03 | $0.03 |
| Medium | $0.06 | $0.06 | $0.06 |
| High | $0.10 | $0.22 | $0.22 |

The model page says the per-image price "does not change with prompt length, the number of reference images, or the output resolution". The Generate API page separately says outputs ≤1024×1024 bill as 1K, larger as 2K, and `auto` bills as 2K. These conflict — **run `dry_run=true` with the exact request** before batch jobs. Remix / Replace Background prices are not published; use `dry_run`.

## Limits recap

| Item | Limit |
|---|---|
| Prompt | 1–10,000 characters (no separate token limit published; self-hosted 4.0's 2,048-token cap does not apply to hosted 4.5) |
| Generate images | 5 (first edited) · 4 with mask |
| Precise Edit references | 4 · 3 with mask |
| Max output area | 4,194,304 px (2048²) native; whole-image Precise Edit capped there too |
| Aspect ratio | 1:6 to 6:1 for sources/custom sizes |
| Batch | 1–8 |
| Seed | 0–2,147,483,647 |
| Formats | JPEG/PNG/WEBP in; outputs raster only (PNG ≠ SVG). No `output_format` field on Generate. |

## Migration to 4.5

| From | Old | 4.5 |
|---|---|---|
| 4.0 | `resolution: "2048x2048"` | `size: "2048x2048"` (or `auto`) |
| 4.0 | `rendering_speed: turbo/default/quality` | `quality: low/medium/high` (+ `very_low` with images). Never send `turbo`. |
| 4.0 | no references in app | up to 5 references; give each a role |
| 4.0 | separate *4.0 Transparent* model | `background: transparent` on 4.5 itself |
| 4.0 / 4.5 | JSON prompt | same schema; revalidate composition, pixels will differ |
| 3.0 | negative prompt field | rewrite exclusions positively; use Precise Edit to remove leftovers |
| 3.0 | style presets / style refs / colour palette control | describe style in prose or JSON `style_description` + `color_palette`; keep 3.0 if those controls are essential |
| 3.0 | Characters workflow | 3.0 Character feature; on 4.5 use 1–5 identity references |
| v1 | legacy edit-with-prompt | v2 Precise Edit (different field names) |
| 4.5 → 4.6 | 1K/2K, Low default on credit plans | 4.6 adds 4K and Medium default for every account — see the Ideogram 4.6 skill |

## curl examples

Text-to-image:
```bash
curl -X POST 'https://api.ideogram.ai/v2/image/generate/ideogram-4-5' \
  -H "Api-Key: $IDEOGRAM_API_KEY" -H 'Content-Type: application/json' \
  -d '{
    "prompt": "A minimal square poster. The words \"STAY CURIOUS\" appear in large cream uppercase sans-serif lettering above a small orange observatory, on a deep navy background.",
    "magic_prompt": "off", "size": "1024x1024", "quality": "medium",
    "background": "opaque", "seed": 4521, "num_images": 1
  }'
```

JSON prompt from a file (the content schema goes *inside* the string `prompt` field):
```bash
jq -n --rawfile prompt poster-prompt.json \
  '{prompt: $prompt, magic_prompt: "off", size: "2048x2048", quality: "medium", seed: 4521}' |
curl -X POST 'https://api.ideogram.ai/v2/image/generate/ideogram-4-5' \
  -H "Api-Key: $IDEOGRAM_API_KEY" -H 'Content-Type: application/json' --data-binary @-
```

Reference edit (image 1 edited, image 2 reference):
```bash
curl -X POST 'https://api.ideogram.ai/v2/image/generate/ideogram-4-5' \
  -H "Api-Key: $IDEOGRAM_API_KEY" \
  -F 'images=@scene.png' -F 'images=@radio.png' \
  -F 'prompt=Replace the notebook in her hand with the brass radio from the second image. Keep her face, pose, framing and lighting unchanged.' \
  -F 'size=source' -F 'quality=medium' -F 'seed=4521'
```

Precise masked edit:
```bash
curl -X POST 'https://api.ideogram.ai/v2/image/precise-edit/ideogram-4-5' \
  -H "Api-Key: $IDEOGRAM_API_KEY" \
  -F 'image=@approved-poster.png' -F 'mask=@headline-mask.png' \
  -F 'prompt=Replace the headline with "THE LAST SIGNAL" in the same lettering style, color, and position. Keep everything else exactly the same.' \
  -F 'context_window=auto' -F 'quality=medium' -F 'seed=4521' -F 'num_images=1'
```

Price check first: append `?dry_run=true` to any of the URLs above.
