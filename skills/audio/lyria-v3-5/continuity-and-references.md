# Lyria 3.5 — Continuity and References

## References

| Type | Support |
|---|---|
| Images (mood, theme, story) | up to 10 on Google/Replicate/Picsart; 1 on fal/Cloudflare |
| Audio (song, hum, vocals), video, voice, melody | not accepted |
| Seed | Replicate only (not guaranteed) |

Pass images as `{"type":"image","mime_type":"image/jpeg","data":…}` (Interactions) or `inline_data` parts (generateContent). Tell the model how to use them: "Match the mood and arc of these frames from first to last."

## Consistency across cues

1. **Sound bible**: one block per project — genre/era, instrument palette, vocal descriptor, BPM range, key, mix notes. Paste verbatim into every prompt; vary only the scene line and timestamps.
2. Same reference images per cue family (e.g. the episode's key frames).
3. Draft the palette with `lyria-3-clip-preview`, then commit full cues.
4. Keep approved files — reruns differ.

## Multi-scene strategy

One call per cue, each written to its scene length with timestamp lines; stitch and cross-fade in the edit. For a recurring motif, describe it the same way in each cue ("a four-note muted-trumpet motif, falling") and expect variation.

## Editing

API: none (single-turn). Flow Music reportedly supports section editing ("Selective Section Painting"), stems and remixing — app only, not verified against Google's docs.

## Migration from Lyria 3 Pro

1. `lyria-3-pro-preview` → `lyria-3.5` (same request shape).
2. Convert `[MM:SS]` point lines to `[m:ss - m:ss] Section: …` ranges.
3. Request WAV via `responseFormat.audio.mimeType: "AUDIO_WAV"` if you need it (new in 3.5).
4. Move to the Interactions API (generateContent is legacy).
5. Check host defaults (Picsart compat still defaults to 3 Pro).
