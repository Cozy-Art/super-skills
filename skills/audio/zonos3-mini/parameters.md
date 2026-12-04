# ZONOS3-Mini — Parameters

*Verified against Zyphra's GitHub repo (README, docs/guide.md, docs/api.md, servers/api/openapi.yaml, servers/mlx/README.md) and Hugging Face model cards, December 2026. Items marked "(unverified — confirm on your platform)" were not confirmed first-party.*

Released **November 9, 2026** (Zyphra site; HF blog Nov 11/12). Paper arXiv 2611.16525. Weights **Apache 2.0**; runtimes and reference code **MIT**.

## Model facts

| Item | Value |
|---|---|
| Size | 800M total, ~100M active (latent MoE, 64 experts, top-2); 11-layer hybrid (9 Gated DeltaNet + 2 attention) |
| Codec | ZAC-1, 15 frames/s |
| Speaker encoder | MECT-B2, 192-d embeddings |
| Output | 44.1 kHz mono; `pcm` float32 LE (default) or `wav` 16-bit |
| Languages | 43 (EN, FR, ES, DE, IT, PT, NL, EL, SV, DA, NO, FI, PL, CS, SK, HU, RO, BG, RU, UK, TR, AR, HE, KA, ZH-Mandarin, JA, KO, VI, ID, MS, TH, TL, HI, BN, TA, TE, MR, GU, KN, ML, PA, OR, UR) |
| Max length | 32,768-position context (~10 min of audio, shared with any reference prefix) |
| Release voices | 27 (e.g. Savannah, Willow, Thaddeus, Haoran, Sakura, Morgana) |
| Checkpoints | release LM `rate30_20k_r2grpo` (`backbone-ptq.gguf`, default) · `mect_60k` (`backbone-qat.gguf`) · `backbone-f16.gguf` · decoders `zac-keep2.gguf` (default) / `zac.gguf` (`full_mr`) · edit `zonos3-ptq-edit.gguf` |
| Latency (vendor) | 80 ms median TTFA on one H100 at concurrency 8; browser <570 ms Pixel 9, <150 ms M3 MacBook Air |

## `POST /v2/generate` (native servers)

Only `text` is required. `422` = schema violation (including unknown fields); `400` = semantic error; `404` = feature not loaded; `403` = token check.

| Field | Values | Default |
|---|---|---|
| `text` | string; no schema maxLength (context-bound) | required |
| `language` | `en_us`, `en_gb`, `fr_fr`, `pt_br`, `cmn` … (case-insensitive, `-` ok) | `en_us` |
| `text_normalization` | bool | `true` |
| `stream` | bool | `true` |
| `format` | `pcm`, `wav` (wav needs `stream: false`) | `pcm` |
| `seed` | 0–4,294,967,295 | random, echoed in `X-Seed` |
| `temperature` / `topk` / `top_p` / `min_p` | float / int / float / float | 0.75 / 80 / 0.69 / 0.0 |
| `repetition_penalty` / `_window` / `_codebooks` | | 2.4 / 96 / 6 |
| `max_tokens` | int (15 frames/s) | `null` = server limit, shrunk to context left |
| `speaker_audio_base64` | raw clip ≤60 s | — |
| `speaker_embedding_base64` / `speaker_embedding_id` | 192-d / saved id | — |
| `speaker_reference_codes` | codec codes | — |
| `speaker_mode` | `embedding`, `reference`, `null` | `null` (per voice type) |
| `speaker_blend_embedding_id_a` / `_b`, `speaker_blend_t` | ids, 0–1 | — |
| `speaker_cfg_scale` | ≥1.0 (1 = off; >1 adds a second pass) | 1.0 |
| `condition_values` / `condition_buckets` | `loudness` (LUFS, 10 buckets), `fmax` (Hz, 10), `speaking_rate` (UTF-8 bytes/s, 30) | — |
| `silence_prefill_frames` | 0–30 (>30 → 400) | 3 |
| `start_immediately` | bool (sets prefill to 0) | `false` |
| `accent` | string from `GET /v2/capabilities` `accents` | `null` |
| `accent_strength` | number | 1.0 |
| `controls` | `{"<set>.<direction>": number}` — names from `GET /v2/controls` | `null` |
| `control_spans` | `[{start: int≥0, end: int≥0, controls: {name: number}}]` — characters `[start, end)` of `text`; hidden-space controls only | `null` |
| `control_span_follow` / `_lead` / `_lag` | `"reading"` / int / int | — / 1 / 0 |
| `controls_cfg_scale` | number; ≠1 only in embedding mode, not with speaker CFG or LACI | 1.0 |
| `steer_hold` | 0–1 (1 = constant push; <1 needs a `steer_release` block in the bundle) | 0.35 (bundle) |
| `steer_onset_seconds`, `steer_ramp_seconds` | 0–600 | 4, 1 (bundle) |
| `laci` | bool | `false` |
| `short_text` | `auto`, `off` | `auto` |
| `decoder` | `keep2_plain` (≈3× faster), `full_mr` | `keep2_plain` |
| `headroom_db`, `fade_out_ms` | float | 3.0, 0 |
| `decode_context`, `decode_context_frames` | bool, int | `false`, 30 |

Streaming returns chunked float32 PCM with headers `X-Audio-Sample-Rate: 44100`, `X-Audio-Channels: 1`.

## Other endpoints

| Endpoint | Purpose |
|---|---|
| `POST /v1/audio/speech` | OpenAI-compatible. Required `model`, `input`. `voice` = a `/v2/speakers` id (can't combine with `speaker_*`). `response_format` `pcm`/`wav`. Accepts every generate field except `text`, `stream`, `format`. **`speed` → 422.** |
| `GET/POST /v2/speakers` | List / save voices (`POST` needs `X-TTS-Session-ID`). Each entry has `disabled_controls`. |
| `GET /v2/controls` | Steering bundle document with each set's `calibration` (404 without `--steer-bundle`). |
| `GET /v2/capabilities` | Includes `accents`. |
| `POST /v2/phonemize` | Per-word pronunciations; `text` ≤5,000 chars; needs `PHONEME_LEXICON` (espeak-ng guessing is opt-in, GPL-3.0). |
| `POST /v2/edit/transcribe`, `/v2/edit/align`, `/v2/edit` | Speech editing: `audio_base64`, `target_text`, ≤3 `spans` (`[start, end]` seconds), `num_takes` 1–4, `verify`, `margin_seconds`, `max_span_seconds` 30, `decoder`, `steer_*`. Windowed above 16 s of context (max 20). Needs FuseAlign; Qwen3-ASR optional (else send `original_text`). Text >1,022 UTF-8 bytes or clips >30 s switch to long-form alignment. |

## Transformers port — `Zyphra/ZONOS3-Mini-hf` (remote code)

`model.generate(text, voice=..., seed=..., max_new_frames=..., speaker_embedding=..., ...)` with sampling fields and acoustic buckets. **No** steering, accents, phonemes, tag CFG, streaming decode or codec encoder (so no raw-clip cloning). `language` selects normalization only. `Zyphra/ZONOS3-Mini-transformers` (no remote code): `AutoModelForTextToWaveform`, release voices as reference codes, clip cloning. Mac MPS support isn't confirmed (falls back to CPU).

## Hosted

- **Zyphra Cloud** — official route (`cloud.zyphra.com/models/zyphra/ZONOS3-Mini`). Community-reported: `POST https://api.zyphracloud.com/api/v1/audio/speech`, model `zyphra/zonos3-mini`, Bearer `ZYPHRA_API_KEY`, $10 per 1M UTF-8 bytes (CJK ≈3× per character), 1 concurrent, 100 generations/day (unverified — confirm on your platform). Which steering fields it exposes is undocumented.
- **Free.ai** — third-party hosted `zonos3-mini` (`api.free.ai/v1/tts/`), token-priced.
- **Not hosted:** fal (has `fal-ai/zonos2`, `fal-ai/zonos`), Replicate, HF Inference Providers, OpenRouter (v0.1 only).

## Setup (Mac, official)

```bash
git clone --recurse-submodules https://github.com/Zyphra/ZONOS3-Mini.git
cd ZONOS3-Mini
uv sync --locked --package zonos3-mlx
hf download Zyphra/ZONOS3-Mini --include 'gguf/*' --local-dir servers/ggml
servers/mlx/scripts/serve.sh          # http://127.0.0.1:1919  (/, /studio, /lite)
```
No published Mac chip/RAM minimum; one tester saw ~16 GB peak during a first clone on an M5 Pro. CUDA server tested on H100 with CUDA 12.8.

## Migration from ZONOS2 / Zonos v0.1

| Old | ZONOS3-Mini |
|---|---|
| ZONOS2 sampling (temperature 1.15, top_k 106, min_p 0.18) | 0.75 / topk 80 / top_p 0.69 / min_p 0.0 |
| Nonverbal/bracket tags, tag CFG | removed — use `controls` |
| v0.1 emotion vectors (`make_cond_dict`) | steering `controls` doses |
| DAC 86 Hz codec, old speaker encoder | ZAC-1 15 Hz, MECT-B2 — **re-clone voices** (embeddings aren't compatible) |
| fal `fal-ai/zonos2` fields (`reference_audio_url`, `accurate_mode` …) | native fields above |
