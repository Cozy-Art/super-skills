# ZONOS3-Mini — Continuity and References

## Voice inputs (one voice per request)

| Voice | Field | Notes |
|---|---|---|
| Release preset | `speaker_embedding_id` (native) / `voice` (`/v1/audio/speech`, HF port) | 27 voices; list with `GET /v2/speakers` |
| Raw clip | `speaker_audio_base64` (≤60 s); SGLang-Omni `references: [{"audio_path": …}]` | Encoded as a codec-token prefix; most natural likeness; default for uploaded clips |
| Embedding | `speaker_embedding_base64` or saved id; HF `speaker_embedding=` | 192-d MECT-B2; reusable, cheap; required for raw controls |
| Codec codes | `speaker_reference_codes` | Native and `-transformers` |
| Blend | `speaker_blend_embedding_id_a`, `_b`, `speaker_blend_t` (0–1) | slerp between two saved voices — useful for designing a new character |
| Mode | `speaker_mode`: `reference` / `embedding` | Picks the path on checkpoints with both |

No voice → unconditioned generation (random voice). No style-reference clip input — style lives in `controls`.

## Keeping a character consistent

1. **Clone once, save it:** `POST /v2/speakers`; reuse the id on every line. Cached clones run as fast as stock voices (community).
2. **Character preset** stored beside the voice id: `speaker_mode`, decoder, accent + strength, acoustic buckets, base controls. Zyphra's own persona example: "BBC newsreader" = `british 1.5, authoritative 3, clean 2` (doc).
3. **Fixed seed per line**, stored with the approved take — re-renders are identical (doc).
4. **Same `speaker_mode` and decoder for the whole project**; mixing changes timbre (workflow).
5. Per-line emotion changes go in `controls`/`control_spans`; the character preset stays fixed.
6. `steer_hold` on long lines so the character doesn't drift upward.

## Scene assembly

- One request per character turn; each with its own voice and preset (doc: Studio "Scene" tab works this way).
- Leading silence: `silence_prefill_frames` (default 3) or `start_immediately` for tight cuts.
- Use pause markers for beats inside a line; leave gaps between lines to the edit.
- Dubbing workflows: Zyphra's separate `ZONOS3-dub` plugin repo (doc).

## Editing an approved take

`POST /v2/edit` with the take (`audio_base64`), `target_text`, and up to 3 `spans` in seconds; `num_takes` 1–4 and `verify` to pick the best. Fixes one mispronounced or changed word without re-rendering the line (doc). Needs the edit checkpoint and FuseAlign.

There's no documented "continue from this audio" for generation; a prior take can serve as the raw reference clip, but that copies voice, not the sentence context (workflow).

## Timing and lip-sync

- No duration field; length follows text and speaking rate (`speaking_rate` bucket or `delivery.tempo`).
- No native lip-sync. `POST /v2/edit/align` (FuseAlign) returns word timings you can feed to a lip-sync or animation tool (doc).
- Speech only — no music, SFX or beat sync.

## Per-line record

```text
character · voice id · speaker_mode · decoder · accent/strength · buckets
line text (exact, with markers) · controls · control_spans · steer_* · seed · approved file
```
