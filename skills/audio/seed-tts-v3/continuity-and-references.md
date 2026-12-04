# Seed-TTS 3.0 — Continuity and References

## Voices

| Voice | How | Notes |
|---|---|---|
| Preset | `voice_id` path param (BytePlus); `voice` on hosts (fal/Poyo use short aliases) | Keep a per-route voice map |
| Clone | `POST /api/v3/tts/voice_clone` → synthesize with the clone's speaker id; `similarity_boost: true` | 10–60 s, ≤10 MB, cross-lingual; voice-slot fee on first synthesis |
| Style reference audio | not supported | style = tags + instructions |

No seed on any route — output is non-deterministic. Same voice id = same voice; keep the approved file.

## Keeping a character consistent

1. One voice id per character for the whole production.
2. Same `language_code`, `speed`, `pitch` and instructions per character; change only what you mean to.
3. A small, consistent tag vocabulary per character (e.g. the detective lives in `[sarcastic]`, `[tired]`, `[sighs]`).
4. Clones: 30–60 s of clean speech, `enable_audio_denoise` if the room is noisy, preview `demo_audio`, then synthesize with `similarity_boost`.

## `session_id` (BytePlus HTTP)

"Identifies a paragraph or multi-turn conversation and links sequential synthesis requests that share the same context." Generate one UUID per conversation and reuse it in each request; the server keeps history up to an unpublished turn limit and timeout (doc). Uses:
- **Long narration:** split at paragraph breaks into ≤10K-char chunks; one session per chapter; `silence_duration` 500–1,000 ms on each chunk for clean joins.
- **Dialogue:** one request per line per speaker. Whether one session should span several speakers isn't documented — start with one session per character per scene and compare.

## Multi-speaker scenes

No multi-speaker input in one request on the routes verified. Pattern:
```text
line 1 → Kayla voice, session scene-07-kayla, tags, enable_subtitle
line 2 → Ryan voice,  session scene-07-ryan,  tags, enable_subtitle
… assemble in the edit
```

## Timing, subtitles, lip-sync

- No duration field and no timecodes in text. Length = text × `speed` × tags.
- Pauses: punctuation, SSML (HTTP), `silence_duration` (end only).
- `enable_subtitle: true` → `alignment` events with each word's `startTime`/`endTime` (seconds) and phonemes — the hook for lip-sync, captions and edit timing. Language-dependent; reportedly can drift after SSML breaks.
- No native lip-sync (audio only).

## Editing and extending

No edit/inpaint/continue-from-audio. To extend: next chunk, same voice, same `session_id`. To fix a line: re-render that line only.

## Migration from Seed Speech TTS 2.0

| 2.0 | 3.0 |
|---|---|
| No tags; emotion via notes/instructions | 82 inline tags — convert free-text emotion notes into listed tags |
| ~40 voices with language-coded names (fal: `vivi_mixed_en_zh_ja_es_id`) | hundreds of `*_v3_uranus_bigtts` voices — remap IDs (v2 IDs don't work with v3) |
| 10 languages, forced single-language reading | 100+ languages, auto-detects mixed text — set `language_code` explicitly |
| fal $0.03 / 1K | fal $0.02 / 1K |
| — | cross-lingual cloning, word timestamps, session context |

Not to confuse: **Seed Audio 1.0/1.5** (dialogue + SFX + music in one pass, timing syntax, image/audio references) is a different model; its voices are rejected by the TTS 3.0 endpoint.
