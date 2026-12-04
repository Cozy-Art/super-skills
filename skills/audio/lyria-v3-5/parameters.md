# Lyria 3.5 — Parameters

*Verified against Google's Lyria 3.5 model page and music-generation docs, and fal's Lyria 3.5 docs, December 2026; other hosts from their docs as gathered in earlier drafts. Items marked "(unverified — confirm on your platform)" were not confirmed first-party.*

## Models

| Model | ID | Length | Status | Price |
|---|---|---|---|---|
| Lyria 3.5 | `lyria-3.5` | "a couple of minutes (controllable via prompt)" (hosts: up to ~3 min) | Stable; API Sept 3, 2026; Flow Music Jul 29, 2026 | ~$0.08/song (unverified — Google's pricing anchor unreadable; matches Cloudflare/Picsart) |
| Lyria 3 Clip | `lyria-3-clip-preview` | 30 s | preview | $0.04/clip |
| Lyria 3 Pro | `lyria-3-pro-preview` | up to 184 s (Vertex) | preview; replacement `lyria-3.5`; no shutdown date | $0.08/song |
| Lyria RealTime | `lyria-realtime-exp` | streaming | separate model | — |

`lyria-3.5`: inputs text + image; outputs audio (MP3) + text (lyrics); input token limit 131,072. Not supported: caching, function calling, grounding, Live API, structured outputs, thinking, Batch API, Flex and Priority inference. Vertex AI availability for 3.5 not found.

## Gemini API

### Interactions API (current)
`POST https://generativelanguage.googleapis.com/v1beta/interactions`
```json
{ "model": "lyria-3.5",
  "input": [ {"type": "text", "text": "…"},
             {"type": "image", "mime_type": "image/jpeg", "data": "<base64>"} ],
  "response_format": {"type": "audio"} }
```
Output: `output_audio.data` (base64 MP3), `output_text` (lyrics/structure). The WAV value for Interactions isn't shown verbatim in docs (unverified — confirm on your platform).

### generateContent ("legacy")
`POST …/v1beta/models/lyria-3.5:generateContent`
```json
{ "contents": [{"parts": [{"text": "…"}, {"inline_data": {"mime_type": "image/jpeg", "data": "<base64>"}}]}],
  "generationConfig": {
    "responseModalities": ["AUDIO", "TEXT"],
    "responseFormat": {"audio": {"mimeType": "AUDIO_WAV"}} } }
```
- `AUDIO_WAV` only on `lyria-3.5` (REST for now); default MP3.
- Iterate every part for `text` and `inline_data` — don't assume order.

### Not available on Google's API
seed · duration · negative prompt · lyrics field · instrumental flag · number of outputs · edit/extend (single-turn).

### Input limits
Up to **10 images**. No documented character limit beyond the 131,072-token request limit. No audio or video input.

### Safety and provenance
Safety filters block prompts requesting specific artist voices or copyrighted lyrics. All audio carries a **SynthID** watermark. Rate limits: general Gemini API tiers (no Lyria-specific figures published).

## Hosts

| Host | Id | Fields | Output | Price |
|---|---|---|---|---|
| fal | `google/lyria-3.5` | `prompt` (req.), `image_url` (1), `enable_safety_checker` (true) | `audio` MP3, `lyrics` | $0.10 |
| Replicate | `google/lyria-3.5` | `prompt`, `images` (≤10), `seed` (not a guarantee), `output_format` mp3/wav (16-bit 48 kHz) | audio | not shown; ~35–50 s per song |
| Cloudflare Workers AI | `google/lyria-3.5` | `prompt` 1–5,000 chars, `image` (base64, 1) | MP3 | $0.08/track; zero data retention |
| Picsart | `lyria-3.5` (compat `lyria/v2/music`) | `prompt`, `imageUrls` (≤10) / compat `image`; compat `model` defaults **`lyria-3-pro-preview`**; `service_tier` auto/priority; safety toggle | MP3, `lyrics`, `usage.credits` | $0.08 |

## Languages
Vocals in English, German, Spanish, French, Hindi, Japanese, Korean, Portuguese (fal; Google's Lyria 3 guide says more coming). Lyrics follow the prompt's language.

## Apps
Flow Music (tempo/duration controls; section editing and stems reported), Gemini app (templates, vocal-or-instrumental, short or long), AI Studio, Google Vids. Licence terms for outputs weren't found — check Gemini API Additional Terms / host terms before commercial release.
