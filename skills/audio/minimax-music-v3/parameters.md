# MiniMax Music 3.0 — Parameters

*Verified against MiniMax's music-generation API reference and fal's MiniMax Music 3 docs, December 2026; other hosts from their docs as gathered in earlier drafts. Items marked "(unverified — confirm on your platform)" were not confirmed first-party.*

API launch Jul 16, 2026 (`music-3.0`); blog + open weights Aug 13, 2026 (`MiniMaxAI/MiniMax-Music3`, 57.4 GB). Architecture: 8B global LLM + 0.6B local LLM over RVQ codebooks, 2.4B flow-matching decoder + Flow-VAE; native 32 kHz stereo.

## Family A — MiniMax API (also WaveSpeed, Atlas Cloud, GMI)

**Access:** from Aug 20, 2026 the paid Music and Lyrics Generation APIs are no longer available to new users; existing paying users continue; free variants are discontinued.

| Field | Values | Default |
|---|---|---|
| `model` | `music-3.0`, `music-2.6`, `music-cover`, `music-3.0-free`, `music-2.6-free`, `music-cover-free` | required |
| `prompt` | 0–2,000 chars (1–2,000 if instrumental); cover 10–300, required | — |
| `lyrics` | 1–3,500 chars for vocal music-3.0/2.6; not required if instrumental; cover 10–1,000 optional (ASR if omitted) | — |
| `is_instrumental` | bool (music-3.0/2.6 only) | false |
| `lyrics_optimizer` | bool; writes lyrics from prompt when lyrics empty (music-3.0/2.6 only) | false |
| `audio_setting.sample_rate` | 16000, 24000, 32000, 44100 | — (hosts 44100) |
| `audio_setting.bitrate` | 32000, 64000, 128000, 256000 | — (hosts 256000) |
| `audio_setting.format` | mp3, wav, pcm | — |
| `output_format` | `url` (expires 24 h), `hex` | `hex` |
| `stream` | bool; hex only | false |

Structure tags: `[Intro] [Verse] [Pre Chorus] [Chorus] [Interlude] [Bridge] [Outro] [Post Chorus] [Transition] [Break] [Hook] [Build Up] [Inst] [Solo]`.
Rate limit: 120 RPM (music-3.0, music-2.6, music-cover); 3 RPM for free variants. Price $0.15/song (≤5 min), lyrics $0.01 (unverified — confirm on your platform).
Host notes: WaveSpeed lyrics 10–3,000, `##` at start and end adds accompaniment, blank line = pause; GMI lists no instrumental flag (unverified — confirm on your platform).

### Cover (`music-cover`, existing paying users only)
1. `POST /v1/music_cover_preprocess` with `audio_url` or `audio_base64` (6 s–6 min, ≤50 MB) → `cover_feature_id` (valid 24 h), `formatted_lyrics`, `structure_result`, `audio_duration`.
2. `POST /v1/music_generation` with `model: music-cover`, `cover_feature_id`, `prompt` (10–300), `lyrics`.

## Family B — open weights (fal, Empirio, ComfyUI, SGLang-Omni, Diffusers, MLX)

### fal `minimax/music-3`

| Field | Values | Default |
|---|---|---|
| `prompt` | style, mood, vocals, instrumentation, arrangement (structured caption suggested) | required |
| `lyrics` | lyrics with structure tags | **required** |
| `duration` | 1–300 s, upper bound (may stop earlier) | 60 |
| `seed` | int | random |
| `num_inference_steps` | 1–100 (Euler steps per 8-s chunk) | 30 |
| `guidance_scale` | 0–20 | 1.7 |
| `enable_safety_checker` | bool | true |

No instrumental flag — use `[instrumental]` / `[solo]` sections. Tags (own line each; text on a tag's line is dropped): `[intro] [verse] [pre-chorus] [chorus] [post-chorus] [bridge] [instrumental] [solo] [outro]`. Output: 44.1 kHz 16-bit stereo WAV + `seed` + actual `duration`. **$0.002 per generated second** (60 s ≈ $0.12).

### Other open-weights routes (from secondary sources)

| Route | Fields | Notes |
|---|---|---|
| Empirio `minimax-music-3` | `prompt`, `lyrics`, `instrumental` (**default true**), `audio_duration` 10–300 (default 10), `format` wav/flac/mp3, `seed`, `response_format` | INT8; steps/guidance pinned 30/1.7; $0.0018/s, 10 s min |
| ComfyUI template "MiniMax Music 3 Text to Music" | caption, lyrics, `max_duration` (60, ≤~300), seed, `tiled_decode` | ComfyUI 0.33.0+; MP3 out; INT8 model available |
| SGLang-Omni (official reference) | `instructions`/`prompt`, `input`/`lyrics`, `max_new_tokens` (25 frames/s, ≤9,000; 750 ≈ 30 s) | CUDA, reference path uses 2 GPUs; 32 kHz WAV |
| Diffusers `ModularPipeline` | `prompt`, `lyrics`, `audio_duration` (60), `generator` | <24 GB VRAM; ~22 GB offload; layer streaming for 8 GB |
| MLX (`appautomaton/MiniMax-Music3-MLX`, alpha) | `audio_duration`, `instrumental_lyrics(...)` helper | community: 3-min song in 18 min 16 s on M5 Max 128 GB, ~20 GB peak |
| GGUF / audio.cpp | — | community: Q4 9.8 GiB VRAM, 1.35× realtime on RTX 5090 |

Open-weights text cap: 5,000 tokens (caption + lyrics). Output ~32 kHz native.

## License (open weights — MiniMax-Music3 Community License)

- Free to use, modify, redistribute.
- §3.1 Commercial products using it must **prominently display "MiniMax-Music3" in the UI**.
- §3.2 Organizations over USD 20M yearly revenue need written authorization.
- §3.4 Hosted services must run safeguards against misuse.
- AUP: publicly shared machine-generated content must be disclosed; no impersonation without consent.
- Silent on output ownership and training on outputs. A blog's CC BY-NC claim contradicts the LICENSE file.
- Whether §3.1 applies when calling via a host like fal is unresolved — get a legal read.
