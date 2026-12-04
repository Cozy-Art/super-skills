# GPT-Image 2.6 — Parameters

*Verified against OpenAI's model pages (gpt-image-2.6-flare, gpt-image-2.6-sunburst), the Image prompting guide, the Image generation guide and the Images API reference (generate, edit), December 2026. The API reference still names some features only for 2.5 (custom sizes, `xhigh`/`max`, markup); the 2.6-specific guides confirm them for 2.6. Items marked "(unverified — confirm on your platform)" were not confirmed first-party.*

## Models and pricing

| | `gpt-image-2.6-flare` | `gpt-image-2.6-sunburst` |
|---|---|---|
| Positioning | Fast image generation; interactive workflows | Detailed compositions and image-editing workflows |
| Text input / cached | $5.00 / $1.25 per M tokens | $5.00 / $1.25 |
| Image input / cached | $8.00 / $2.00 per M tokens | $8.00 / $2.00 |
| Image output | $30.00 per M tokens | $30.00 |
| Modalities | text in; image in/out; no audio, no video | same |

Token rates are identical on both pages — per-image cost differs by the tokens each produces, which depends on size, quality and model. The guide's calculator example: 824 output tokens ≈ $0.02472 per image (input tokens excluded). Each streamed partial image adds 100 output tokens. Complexity has no separate fee. Complex prompts can take up to ~2 minutes. GPT Image models may require API Organization Verification.

## 1. Generations — `POST https://api.openai.com/v1/images/generations`

| Field | Values | Default | Notes |
|---|---|---|---|
| `model` | `gpt-image-2.6-flare`, `gpt-image-2.6-sunburst` | specify | |
| `prompt` | ≤32,000 chars | required | No separate token limit published — don't equate characters with tokens. |
| `size` | `auto`, `1024x1024`, `1536x1024`, `1024x1536`, or custom `WxH` | `auto` | Custom: multiples of 16, 1:3–3:1, no edge >3,840, total 655,360–8,294,400 px. |
| `quality` | `auto`, `low`, `medium`, `high`, `xhigh`, `max` | `auto` | Rendering detail. |
| `complexity` | `low`, `medium`, `high` | `high` on both 2.6 models | Planning before rendering; independent of quality. |
| `background` | `auto`, `opaque`, `transparent` | `auto` | Transparent → png or webp (SVG also supports transparency). Inspect the alpha channel. |
| `output_format` | `png`, `jpeg`, `webp`, `svg`, `gif` | `png` | |
| `output_compression` | 0–100 | 100 | JPEG/WebP only. |
| `n` | 1–10 | 1 | SVG requires 1. |
| `stream` | bool | `false` | Not for SVG or GIF. |
| `partial_images` | 0–3 | 0 | Streaming previews; +100 output tokens each. |
| `moderation` | `auto`, `low` | `auto` | |
| `safety_identifier` | ≤128 chars | — | Replaces deprecated `user`. |
| `frame_count` | 2–16 | 9 | GIF only. |
| `frame_duration_ms` | 20–2,000 ms (guide), rounded to 10 ms | 200 | GIF only. The API reference's 655,350 ms is the file-encoding cap, not a useful setting. |

No `seed`, CFG, steps, `negative_prompt`, `aspect_ratio`, `style` or reference-strength fields.

Response: `created`, `data[]` with **`b64_json`** (default for GPT Image; `url` unsupported) and `revised_prompt`, plus `background`, `output_format`, `quality`, `size`, `usage` (input/output tokens with text/image detail), `svg_usage`. Decode base64 and save with the right extension — SVG decodes to XML.

## 2. Edits — `POST https://api.openai.com/v1/images/edits`

| Field | Values | Notes |
|---|---|---|
| `prompt` | 1–32,000 chars | The change + what stays. |
| `images` | **1–16** | JSON: `[{"image_url": "https://… or data:…"}]` (≤20,971,520 chars) or `[{"file_id": "…"}]`. Multipart: `image[]` file parts. |
| `mask` | `{image_url}` or `{file_id}` (exactly one) | Not with `markup`; not with GIF. |
| `markup` | transparent PNG overlay | Circles/annotates the area to change. Same dimensions as the **first** image (after orientation), must contain transparent pixels; applies only to the first image; additional images are references; ≤16,777,216 px and ≤50 MB. **Not with `mask`.** |
| `input_fidelity` | — | **Omit on 2.6.** |
| `size`, `quality`, `complexity`, `background`, `n`, `stream`, `partial_images` | as generations | |
| `output_format` | `png`, `jpeg`, `webp`, `gif` | **SVG: generation only** per the 2.6 generation guide (the API reference lists SVG on edits — treat as unsupported until tested). |
| `frame_count`, `frame_duration_ms` | as generations | GIF edits = image-to-animation. |

Streaming events: `image_edit.partial_image`, `image_edit.completed`.

## 3. SVG

`POST /v1/images/generations` with `output_format: "svg"`, `n: 1`; omit `stream`, `partial_images`, `output_compression`. Decode `data[0].b64_json` and save as `.svg`. Advanced `svg: {model, reasoning: {effort}}` (effort `none`–`max`) exists where your project has SVG model selection; when model selection is enabled, `svg.model` is required. Don't invent an author-model ID your project doesn't expose. Best for logos, icons and flat graphics — simple shapes, limited colours.

## 4. GIF

`output_format: "gif"` on generations or edits. `size` (`auto` or ×16 dims) describes each frame. Frame count × frame size × `n` must fit the model's size limits and the total request pixel budget (no exact number published — reduce frames, size or `n` if rejected). No streaming, partial images, masks or `output_compression`. The official example: `size 512x512`, `quality high`, `frame_count 9`, `frame_duration_ms 200` → 1.8 s loop.

Loop length ≈ frame_count × frame_duration_ms ÷ 1000.

## 5. Responses API image tool

Use the `image_generation` tool with `action: "auto"`, `"generate"` or `"edit"`; forcing `"edit"` with no image in context errors. Multi-turn: `previous_response_id`. `reasoning.summary` is not supported for GPT-Image 2.6.

## Size reference

| Use | Size |
|---|---|
| Square | `1024x1024`, `2048x2048` |
| Landscape 3:2 / portrait 2:3 | `1536x1024` / `1024x1536` |
| 16:9 keyframe | `1536x864` (guide example), `2560x1440`, `3840x2160` (max) |
| Vertical story | `1088x1920` (1920 ÷ 16 ✓; 1080 isn't divisible by 16) |
| Wide banner 3:1 | `3072x1024` |
| GIF frame | `512x512` |

Invalid: `1080x1920` (1080 not ×16), `4096x2304` (edge >3,840), `640x640` (409,600 px < 655,360).

## Migration from 2.5 (and older)

1. Save representative prompts, references, outputs and timings.
2. Map 2.5 Flare → 2.6 Flare, 2.5 Sunburst → 2.6 Sunburst.
3. Keep prompt, references, size, quality and format unchanged; leave complexity at its default for the first comparison.
4. Check exact text, identity, layout, geometry and multi-edit drift.
5. Tune quality **or** complexity, not both at once.
6. Compare acceptance rate, latency, retries and cost per accepted image; roll out by workflow.

Remove: `input_fidelity` · `style` (DALL·E) · `response_format` · `user` → `safety_identifier` · old size assumptions · any `--ar`, CFG, sampler or negative-prompt syntax. OpenAI's announcement claims 2.6 generates ~50% faster and Sunburst holds detail better across edits (vendor claim).

## Request examples

Generation:
```json
{
  "model": "gpt-image-2.6-sunburst",
  "prompt": "A photorealistic coastal observatory at dawn. Wide composition, building on the right third, empty sky on the left for a headline. No text.",
  "size": "1536x864",
  "quality": "high",
  "complexity": "high",
  "output_format": "png"
}
```

Multipart edit with two references:
```bash
curl https://api.openai.com/v1/images/edits \
  -H "Authorization: Bearer $OPENAI_API_KEY" \
  -F "model=gpt-image-2.6-sunburst" \
  -F "image[]=@approved-character.png" \
  -F "image[]=@approved-location.png" \
  -F 'prompt=Image 1 defines character identity and wardrobe. Image 2 defines the location. Place the same character beside the window in image 2, looking outside. Preserve facial proportions, hairstyle, jacket design and location geometry. No extra people or text.' \
  -F "size=1536x864" -F "quality=high" -F "output_format=png"
```

GIF:
```json
{
  "model": "gpt-image-2.6-sunburst",
  "prompt": "...looping camera move prompt...",
  "output_format": "gif",
  "size": "512x512",
  "quality": "high",
  "frame_count": 9,
  "frame_duration_ms": 200
}
```
