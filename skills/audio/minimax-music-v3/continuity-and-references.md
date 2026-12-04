# MiniMax Music 3.0 — Continuity and References

## References

| Type | Support |
|---|---|
| Song cover / restyle | MiniMax `music-cover` only (existing paying users): source audio 6 s–6 min, ≤50 MB |
| Voice, style, melody, image, video, MIDI, stems | none |

Everything else is text.

## Consistent sound across cues

1. Write a caption "bible": Global Metadata (genre, key, BPM range, production profile) + Arrangement palette. Reuse it verbatim; change only the emotional arc and section plan per cue.
2. Recurring singer: identical Vocal Details wording every time. There's no voice lock, so the voice will vary between seeds.
3. Fix `seed` on open-weights routes (fal, Empirio, ComfyUI, SGLang, Diffusers, MLX) to compare variations; same seed + same params reproduces (Empirio). The MiniMax-API family has no seed.
4. Hold steps/guidance constant (30 / 1.7).

## Multi-scene strategy

- One cue per scene from the shared bible, cross-faded in the edit; or
- One long song (≤~5 min) whose sections map to scenes, cut to picture.
- No extend, inpaint or section regenerate on any route.

## Migration from Music 2.x (MiniMax API) to open-weights hosts

| 2.x / Family A | Family B |
|---|---|
| `[Pre Chorus]`, `[Post Chorus]` | `[pre-chorus]`, `[post-chorus]` |
| `[Inst]` | `[instrumental]` |
| `[Build Up]`, `[Break]`, `[Hook]`, `[Interlude]`, `[Transition]` | not in fal's list — use `[instrumental]`/`[bridge]` or test |
| `is_instrumental` | tag-only lyrics |
| no duration/seed | add `duration` and `seed` |
| short prompt | expand into the three-section caption |

2.6 prompts carry over unchanged on Family A routes (same API shape).
