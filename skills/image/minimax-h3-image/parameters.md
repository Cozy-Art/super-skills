# MiniMax H3-Image — Parameters

*Verified against platform.minimax.io API references (H3 generations, edits, Context-IR), MiniMax pay-as-you-go pricing and release notes, the Hugging Face model card and the MiniMax-AI/MiniMax-H3-Image GitHub repo, December 2026. Items marked "(unverified — confirm on your platform)" were not confirmed first-party.*

Released **November 10, 2026** (API release notes). Open weights under the **MiniMax-H3-Image Community License Agreement** (Section IV written authorization requested through MiniMax's platform form — review before commercial use). Highspeed is API-only; weights are published only for the standard model.

Auth: `Authorization: Bearer $MINIMAX_API_KEY`. Both image endpoints can wait up to **600 s** — set client timeout ≥600 s. Endpoints are **not idempotent**: a disconnect still completes and bills successful images, and a retry bills again (OpenAI SDK: `max_retries=0`).

## 1. Text-to-image — `POST https://api.minimax.io/v1/images/generations`

JSON body.

| Field | Values / range | Default | Notes |
|---|---|---|---|
| `model` | `MiniMax-H3-Image`, `MiniMax-H3-Image-Highspeed` | required | Same parameters and limits. |
| `prompt` | ≤32,000 Unicode chars (trimmed) | required | Empty/whitespace → 400. With enhancement off, only ~the first 4,096 tokens are read. |
| `disable_prompt_enhanced` | bool | `false` | `true` uses your prompt as written; then you **must** give `size: "WxH"` or `aspect_ratio: "X:Y"` (with size auto/omitted) → else 400. |
| `n` | 1–10 | 1 | Each image counts toward the images-per-minute limit. |
| `size` | `auto` or `"WIDTHxHEIGHT"` | `auto` | Explicit: area 655,360–20,000,000 px, ratio 1:3–3:1; **never scaled or rounded**. Can't be combined with `aspect_ratio` or `area` (even `auto`). |
| `aspect_ratio` | `auto` or `"X:Y"` (integers 1–300, 1:3–3:1) | `auto` | Only with size auto/omitted. `auto` lets enhancement decide. |
| `area` | `1K`, `2K`, `4K` | `4K` | Targets 1024², 2048², 4096² areas; only with size auto. |
| `output_format` | `png`, `jpeg`, `jpg`, `webp` | `jpeg` | `jpg` reported as `jpeg`. README says PNG default — always set it. |
| `output_compression` | 0–100 | 95 | JPEG/WebP only; out of range → 400. |
| `response_format` | `url`, `b64_json` | `url` | URLs aren't durable — download and store. `b64_json` not with streaming. |
| `stream` | bool | `false` | SSE; `url` only. |
| `seed` | — | — | **Not supported on the hosted API.** |

`b64_json` total-area caps (`n` × w × h; `auto` counts at its tier area): PNG 20,000,000 px (one image of any size) · JPEG/WebP 80,000,000 px (4 at 4K or 10 at 2K). Over → 400.

Response: `created`, `data[]` (always `n` items in order; success = `url`/`b64_json` + `size` + `revised_prompt`; failure = only `error {code, message}`), `output_format`, `usage` (tokens incl. text/image detail), `request_id`. HTTP 200 if any image succeeds — **check each `data[].error`**. All fail → 402/422/500. Only successful images bill. `revised_prompt` = the enhanced prompt, or your original when enhancement is off.

Streaming events: `image_generation.partial_succeeded` (url, size, output_format, revised_prompt), `image_generation.partial_failed`, `image_generation.completed` (usage, request_id), `error`; arrive in completion order — match by `image_index`. `: keepalive` every 15 s. Pre-header errors are normal HTTP errors.

Errors: 400 params · 401 auth · 402 (`1008` balance, `2053` credit, `2067` usage limit with auto-credit off, `2068` plan tier lacks model) · 422 safety / all withheld · 429 (`1002` images-per-minute, `2056` M Plan limit) · 500.

## 2. Edits — `POST https://api.minimax.io/v1/images/edits`

Same models, `n`, `size`/`aspect_ratio`/`area`, `output_format`, `output_compression`, `response_format`, `stream`, caps and errors as generations. **Prompt enhancement always runs** (no disable field) — read `revised_prompt`. Streaming events are `image_edit.*`.

| Item | Limit |
|---|---|
| Images | **1–16** |
| Formats | JPG, JPEG, PNG, WEBP, HEIC, HEIF |
| Per file | ≤64 MiB |
| Each side | 128–8,192 px |
| Reference aspect | long/short ≤4:1 (output is limited to 1:3–3:1) |
| Request body | ≤64 MiB total (base64 ≈ 4/3 file size) |
| `mask` | **not supported → 400** |

Reference forms — JSON `images: [{"image_url": "..."}]` with a public URL, `mm_file://{file_id}` (File Upload, `purpose: image_generation_input`), or `data:image/<lowercase-format>;base64,...`; or multipart (OpenAI-SDK compatible) with `model`, `prompt`, `image` / `image[]` one file per field. **Upload order sets the Picture number.**

## 3. Prompt enhancement only — `POST https://api.minimax.io/v1/h3_image_context_ir`

Returns the enhanced prompt; generates nothing.

| Field | Notes |
|---|---|
| `model` | **Only `MiniMax-H3-Image`** — Highspeed → 400 |
| `prompt` | ≤32,000 chars |
| `images` | optional 1–16 `image_url` items → enhanced as an edit; none → as text-to-image |
| `size` / `aspect_ratio` / `area` | same forms; `size` only affects edit enhancement; `area` doesn't change the result |

Response: `revised_prompt`, `aspect_ratio` (only when enhancement chose it), `created`, `usage`, `request_id`.

Reuse: **text-to-image yes** — send `revised_prompt` with `disable_prompt_enhanced: true` plus the returned `aspect_ratio` (or your size); not billed for enhancement again. **Edits no** — edits always re-enhance and re-bill.

## Area tiers and sizes

`area` is a pixel-area target, not a long edge.

| Ratio | 2K | 4K (~16 MP) |
|---|---:|---:|
| 1:1 | 2048×2048 | 4096×4096 ✓ |
| 4:3 | 2368×1760 † | 4736×3552 ✓ |
| 3:4 | 1760×2368 † | 3552×4736 † |
| 16:9 | 2720×1536 ✓ | 5472×3072 ✓ |
| 9:16 | 1536×2720 † | 3072×5472 † |
| 21:9 | — | 6272×2688 ✓ |
| 3:1 | 3552×1184 † | 7104×2368 † |

✓ confirmed in the API reference or model card/README · † from secondary sources; unverified (the H3 image guide currently serves older image-01 content) — always read `data[].size`.

Model card: best around **16 MP**, effective range about **4–20 MP**; for other ratios keep ~16 MP with both sides multiples of 32 (local guidance — the hosted API accepts any valid size without rounding).

## 4. Local SGLang server

Endpoints `/v1/images/generations` and `/v1/images/edits` on your server (not the hosted schema).

| Field | Behaviour |
|---|---|
| `prompt` | required; **used directly**, truncated to 4,096 tokens |
| `size` | **required**, `"WIDTHxHEIGHT"` |
| `image` | edits; upload order → `<Picture 1>`, `<Picture 2>` … (≤16) |
| `seed` | integer; recommended |
| `generator_device` | `"cpu"` recommended for matching noise across machines |
| `num_inference_steps` | omit or `6`; else 400 |
| `guidance_scale` | omit or `1`; else 400 |
| `negative_prompt` | rejected |
| `response_format` | `b64_json` |
| `min_generation_area` | 1,024–16,777,216, default 4,194,304; small sizes are generated larger then LANCZOS-resized — `1024` disables that |

Optional **MiniMax-H3-Image-PE** prompt expander (17.9 GB, NVFP4) to write the detailed prompts local generation expects.

## Specs and footprint

| Item | Value |
|---|---|
| DiT | 33.1B params, 50 layers, hidden 5376, 56 heads, FFN 14336, primarily BF16 |
| Text encoder | full Qwen3-VL encoder from MiniMax-H3 (~66.7 GB, downloaded separately) |
| VAE | 16× spatial downsampling, 24 latent channels; 2×2 patch → each token 32×32 px |
| Sampling | 6 steps (6 NFEs), no CFG |
| Downloads | model 68.65 GB · SGLang/vLLM-Omni setup ≈135 GB · full HF repo incl. Diffusers ≈204 GB |
| VRAM | implementation-dependent (offloading, quantization, canvas) — disk size ≠ VRAM |
| Not supported | mask inpainting, transparent backgrounds, hosted seeds, preview images, negative prompts, duration/FPS/motion |

## Pricing (MiniMax pay-as-you-go, Dec 2026)

| Model | Input text / M tokens | Input image / M tokens | Output image / M tokens |
|---|---|---|---|
| MiniMax-H3-Image | $2.30 | $1.50 | $3.80 |
| MiniMax-H3-Image-Highspeed | $2.30 | $3.00 | $7.60 |

MiniMax's example text-to-image costs: Standard 1K ≈ $0.022 · 2K ≈ $0.023 · 4K ≈ $0.069 (limited-time 50% off → ≈ $0.034). Highspeed 1K ≈ $0.035 · 2K ≈ $0.036 · 4K ≈ $0.130 (→ ≈ $0.065). Enhancement tokens are billed as text input. Context-IR input $2.30/M; failed requests aren't billed. References add image-input tokens (estimates for 1 and 3 references are on the pricing page).

Speed: MiniMax advertises 4096×4096 in under ten seconds; a third-party write-up cites MiniMax's chart at ~10.3 s P50 Highspeed vs ~16.0 s Standard (vendor/deployment claim — not a guarantee).

## Migrating from image-01

| | image-01 | H3-Image |
|---|---|---|
| Endpoint | `/v1/image_generation` | `/v1/images/generations` + `/v1/images/edits` |
| Prompt | 1,500 chars | 32,000 chars (~4,096 tokens read with enhancement off) |
| Canvas | `width`/`height` or enumerated ratio | `size: "WxH"` **or** `aspect_ratio` + `area` |
| Optimizer | `prompt_optimizer`, default **false** | `disable_prompt_enhanced`, default **false** → enhancement **on** (inverted name) |
| Batch | 1–9 | 1–10 |
| Base64 | `"base64"` → `data.image_base64` | `"b64_json"` → `data[]` items |
| References | one `subject_reference` (character) | 1–16 images on edits, roles in prompt |
| Seed | documented | not on hosted H3 |
| Pricing | $0.0035 per image | token-metered |

## Examples

Hosted text-to-image, controlled:
```bash
curl --request POST --url https://api.minimax.io/v1/images/generations \
  --header "Authorization: Bearer $MINIMAX_API_KEY" \
  --header "Content-Type: application/json" --max-time 610 \
  --data '{
    "model": "MiniMax-H3-Image",
    "prompt": "Create a landscape editorial photograph of one ivory ceramic mug on a warm linen surface. Place the mug in the right third with its handle fully visible. Leave uncluttered negative space on the left. Use soft daylight from camera left, a matte glaze, and a believable contact shadow. No text, letters or numbers in the image.",
    "aspect_ratio": "16:9", "area": "4K",
    "disable_prompt_enhanced": true, "n": 1,
    "output_format": "png", "response_format": "url"
  }'
```

Hosted edit (JSON references; send to `/v1/images/edits`):
```json
{
  "model": "MiniMax-H3-Image",
  "prompt": "The woman in <Picture 1> is <Subject 1>. The target image is a new waist-up editorial portrait of <Subject 1> wearing a dark green raincoat against a softly blurred coastal background. Her facial identity, hairstyle and apparent age remain unchanged. Overcast daylight. No visible text.",
  "images": [{ "image_url": "https://your-public-host.example/character-reference.png" }],
  "aspect_ratio": "3:4", "area": "4K", "n": 1,
  "output_format": "png", "response_format": "url"
}
```

Enhance once, then lock (Context-IR → generations):
```bash
curl -s https://api.minimax.io/v1/h3_image_context_ir \
  -H "Authorization: Bearer $MINIMAX_API_KEY" -H "Content-Type: application/json" \
  -d '{"model":"MiniMax-H3-Image","prompt":"A night market poster titled NIGHT MARKET"}'
# → reuse revised_prompt + aspect_ratio with "disable_prompt_enhanced": true
```

Local SGLang:
```json
{
  "prompt": "An eye-level editorial portrait of one ceramic artist in an indigo work shirt, chest-up framing, soft window light from camera left, natural skin texture, pottery workshop softly out of focus, no text.",
  "size": "3552x4736", "seed": 12345, "generator_device": "cpu",
  "num_inference_steps": 6, "guidance_scale": 1, "response_format": "b64_json"
}
```
A fixed seed controls initial noise; it doesn't promise identical pixels across implementations or hardware.
