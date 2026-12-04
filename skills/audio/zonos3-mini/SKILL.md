---
name: zonos3-mini-prompts
description: Write text, steering controls and request payloads for Zyphra ZONOS3-Mini — the open-weight (Apache 2.0) real-time text-to-speech and zero-shot voice-cloning model released Nov 9, 2026 (800M total, ~100M active, 43 languages, 44.1 kHz, up to ~10 minutes per generation). Use whenever a user mentions ZONOS3, ZONOS3-Mini, Zonos 3, Zyphra TTS, zyphra/zonos3-mini, or wants local TTS on Apple Silicon (MLX), browser (WebGPU) or CUDA, voice cloning from a short clip, numeric emotion and delivery steering, word-span whispers or emphasis, accents, IPA pronunciation fixes, pause markers, speech editing of single words, or character dialogue lines for a film. Also use when migrating from ZONOS2 or Zonos v0.1, since tags and old sampling defaults no longer apply. Do not guess ZONOS3 syntax from other TTS models — bracket tags like laugh or whisper are read aloud, and performance lives in controls, not the text.
---

# ZONOS3-Mini — Speech Generation Skill

ZONOS3-Mini is Zyphra's open-weight **text-to-speech + voice-cloning** model: 800M parameters (~100M active, latent MoE), ZAC-1 codec at 15 Hz, **44.1 kHz mono**, **43 languages**, up to ~10 minutes per generation. Weights Apache 2.0 (commercial use allowed); you still need consent for any voice you clone.

**Performance is not written in the text.** You send plain, speakable text plus:
- a **voice** (release preset, raw clip, or saved embedding),
- **steering `controls`** — numeric doses like `{"emotions.scared": 5}`,
- optional **`control_spans`** — controls on a character range,
- **accent**, **acoustic buckets** (loudness, bandwidth, speaking rate), **seed**.

The only inline syntax is Unicode private-use characters: a start marker, four pause lengths, and IPA pronunciation groups.

## The Rules That Override Everything

1. **No tags in the text.** `<laugh/>`, `[whisper]`, `(angrily)`, stage directions — all read aloud as words. Tag CFG is removed (`tag_cfg_scale` → 422).
2. **Performance goes in `controls`, one or two at a time, near published doses.** Usable windows are narrow; controls don't guarantee a specific emotion and can shift pitch, pace and loudness together.
3. **Scope emotion to words with `control_spans`** instead of steering a whole paragraph.
4. **Pick the voice mode by the controls you need:** raw clip (`reference`) = most natural likeness; `embedding` = required for texture, pitch, gender and channel (raw) controls. A raw control in reference mode → 400.
5. **Fix a seed per line and store it** with the approved take — re-renders are then identical.
6. **One bad word → edit, don't re-render** (`/v2/edit`).

## Where It Runs

| Route | Controls available |
|---|---|
| Native servers from `github.com/Zyphra/ZONOS3-Mini`: **MLX (Apple Silicon)**, CUDA (Mini-SGLang), C++/ggml (CPU/CUDA/Metal/Vulkan), in-browser WebGPU | Everything: `/v2/generate`, steering, spans, accents, cloning, phonemes, pauses, streaming, editing, Studio UI (`/studio`) |
| SGLang-Omni `/v1/audio/speech` | Basic TTS, `references` cloning, streaming |
| Transformers `Zyphra/ZONOS3-Mini-hf` | Voices, seed, sampling, acoustic buckets, embedding cloning — **no** steering, accents, phonemes, streaming |
| Zyphra Cloud (`zyphra/zonos3-mini`) | Official hosted route; features and price unconfirmed (community: OpenAI-style `/v1/audio/speech`, ~$10 per 1M UTF-8 bytes, 1 concurrent, 100/day) |
| fal / Replicate / HF Inference Providers | **Not hosted** (fal has ZONOS2 and v0.1 only) |

On a Mac: `servers/mlx/scripts/serve.sh` → `http://127.0.0.1:1919` (`/`, `/studio`, `/lite`).

## Writing the Text

- Clean, speakable sentences in the target language. Punctuation shapes phrasing.
- `language` defaults to `en_us` (`en_gb`, `fr_fr`, `pt_br`, `cmn` …). `text_normalization` (default on) verbalizes numbers/dates/currency only for EN, ZH, JA, KO, DE, ES, FR, IT, PT — **spell numbers out** in other languages.
- **Pauses:** after a word and its punctuation, insert `U+E003` (~0.25 s), `U+E004` (~0.5 s), `U+E005` (~1 s) or `U+E006` (~2 s).
- **Start immediately:** `U+E002` as the first character, or `start_immediately: true`.
- **Pronunciation:** `U+E000` + IPA + `U+E001` around a name or invented word (Studio: X-SAMPA in parentheses, e.g. `(S@vQn)`). `POST /v2/phonemize` returns per-word pronunciations.
- Pause, start and IPA characters need the release LM (`rate30_20k_r2grpo`); an unsupported marker → 400. Not allowed in edit `target_text`.

## Steering Controls

`controls: {"<set>.<direction>": dose}`. Call **`GET /v2/controls`** on your server for the live list and calibrated doses — the server doesn't apply calibration for you.

| Control (confirmed keys) | Useful doses |
|---|---|
| `emotions.serene` (calm) | ~4 |
| `emotions.sad` | 4–6 |
| `emotions.scared` | up to 8 (start ~half) |
| angry / happy / confused (keys via `/v2/controls`) | 2–3 / 2–3 / 2 |
| `mood.valence`, `mood.arousal` | 3.2 + 3.2 = excited (guide example); arousal ±1 for subtle |
| `mood.dominance`, `mood.loudness`, `mood.tempo`, `mood.clarity`, `mood.articulation` (+ = slow, deliberate) | small doses |
| `delivery.conversational` | +4 spontaneous · −4 careful reading |
| `delivery.whisper` | ×2 strong · ×4 breaks speech |
| `delivery.tempo` | −2..+2 usable (−4 collapses) |
| `delivery.loud`, `delivery.pitch` | small doses |
| `expressive.expressive` | to ±16 |
| disfluent (set via `/v2/controls`) | ≤ +8 (words drop beyond) |
| `emphasis_nv_nodur.emphasis` | ×4 (+ `mood.arousal` ×1 = Studio emphasis 4.5) |
| `texture.deep` / `.shrill` / `.husky` / `.raspy` / `.soft` / `.authoritative` | up to ~×4 — **raw: needs `speaker_mode: "embedding"`** |
| pitch, pitch_range, gender (±2 holds), channel clean (−2..+4) | raw; exact set names via `/v2/controls` |
| Accents: `accents_en` british, american, scottish, irish, australian, indian, welsh · `accents_l1` hin, spa, fra, por, deu, vie, pol · `mandarin` | or `accent` + `accent_strength` (default 1.0); demos use 1.5 |

Negative doses remove an emotion. A negative prompt, weights or JSON prompting don't exist — doses are the weights.

**Spans:** `control_spans: [{"start": 24, "end": 50, "controls": {"delivery.whisper": 2}}]` — character offsets `[start, end)` into `text`; **hidden-space controls only** (not texture/raw). `control_span_follow: "reading"` uses reading-position heads (server needs `--laci-heads`).

**Long lines:** `steer_hold` (default 0.35, onset 4 s, ramp 1 s) releases mood/emotion controls after onset so stacked doses don't climb in pitch. `delivery.tempo`, `delivery.whisper`, raw controls and spans stay constant under it.

## Output Format (for each line)

1. **Text** — in a code block, exactly what will be spoken (with any pause/IPA characters noted).
2. **Request** — the JSON body for `/v2/generate` (or `/v1/audio/speech`), with voice, controls, spans, seed, `stream: false, format: "wav"` for finals.
3. **Notes** — one line: which route supports it, and any key to confirm via `GET /v2/controls`.

## Things That Will Break the Request

- Bracket/angle tags in text (read aloud), `tag_cfg_scale` (422), OpenAI `speed` (422).
- Raw controls (texture, pitch, gender, clean) without `speaker_mode: "embedding"` → 400.
- `format: "wav"` with `stream: true` → 400. `silence_prefill_frames` > 30 → 400.
- `voice` combined with any `speaker_*` field on `/v1/audio/speech`.
- Pause/IPA markers on a checkpoint without those tokens → 400.
- Steering on the Transformers `-hf` port (not supported) or without a steer bundle (`/v2/controls` → 404).
- `controls_cfg_scale` ≠ 1 outside embedding mode, or together with speaker CFG / LACI.
- Expecting music, SFX, lip-sync or a duration field — speech only; length follows text and rate.

## Iteration Workflow

1. Cast: pick a release voice, or clone from 5–15 s of clean single-speaker speech in the target language; save it (`POST /v2/speakers`).
2. Write each line as plain text; add pauses and IPA for names.
3. Add **one** control near its dose; listen; add a second only if needed. Use spans for single words.
4. Fix the seed; render final with `stream: false, format: "wav"`; A/B `decoder: "full_mr"` vs default `keep2_plain` (≈3× faster).
5. Fix individual words with `/v2/edit`; get word timings for lip-sync from `/v2/edit/align`.
6. Store per character: voice id, `speaker_mode`, decoder, control preset, accent, buckets; per line: text, seed, approved file.

## Reference Files

- **[parameters.md](parameters.md)** — every `/v2/generate`, `/v1/audio/speech`, `/v2/edit` and HF-port field with defaults and limits; checkpoints; latency; errors; setup commands.
- **[best-practices.md](best-practices.md)** — text writing, control dosing, spans, cloning, accents, languages, failure-mode table.
- **[continuity-and-references.md](continuity-and-references.md)** — voice modes, saved voices, blends, character presets, seeds, speech editing, scene assembly, lip-sync timings.
- **[examples.md](examples.md)** — 8 requests: release voice, clone, accented narrator, excited action line, whispered span, scared line with pause and IPA, embedding voice design, word edit.
