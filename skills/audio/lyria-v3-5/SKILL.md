---
name: lyria-3-5-prompts
description: Write prompts and requests for Google DeepMind Lyria 3.5 (Gemini API model lyria-3.5, stable; plus lyria-3-clip-preview for 30-second drafts), Google's music model in Flow Music, the Gemini app, AI Studio, Vids, fal, Replicate, Cloudflare and Picsart — full songs of a couple of minutes with sung vocals or instrumentals, 44.1 kHz stereo, steered entirely by the prompt (genre, BPM, key, instruments, vocal description, section tags, [m:ss - m:ss] timestamp lines) plus up to 10 reference images. Use whenever a user mentions Lyria, Lyria 3.5, Lyria 3 Pro, lyria-3.5, Flow Music, Gemini music generation, or wants a film score cue timed to a cut, a song with their own lyrics, a duet, music from storyboard frames, or a cheap Lyria draft. Also use when migrating lyria-3-pro-preview prompts. Do not invent parameters — Google's API has no seed, duration, lyrics, negative-prompt or instrumental field.
---

# Lyria 3.5 — Music Generation Skill

Lyria 3.5 (`lyria-3.5`, Stable; API Sept 3, 2026) makes complete songs — verses, choruses, bridges, sung vocals or instrumentals — from **one prompt** (plus up to 10 images). There is no seed, duration, lyrics or instrumental field on Google's API: **length, structure, tempo, key, lyrics and "no vocals" all go in the text.** Generation is single-turn: no edit, no extend — regenerate.

## The Rules That Override Everything

1. **Everything is in the prompt.** Use Google's formula: **Genre/style + Mood + Instrumentation + Tempo/rhythm (BPM, key) + Vocal style & language + Lyrics.**
2. **Instrumental = the literal phrase "Instrumental only, no vocals."** There's no flag and no negative prompt.
3. **Timing = timestamp lines** in range form: `[0:00 - 0:15] Intro: …`. Length = "a 90-second cue" plus a final timestamp.
4. **Lyrics stay separate** from directions — under `[Verse]`, `[Chorus]`, `[Bridge]` tags (or after `Lyrics:`).
5. **Prompt in the lyric language.** French prompt → French lyrics.
6. **No artist names, no "in the style of [artist]", no known lyrics** — blocked. Describe the sound.
7. **Draft on `lyria-3-clip-preview`** (30 s, $0.04) before spending on full songs.

## Decide the Route

| Need | Route |
|---|---|
| Full control, WAV, lyrics back as text | Gemini API `lyria-3.5` (Interactions API; generateContent is "legacy") |
| Seed for closer repeats, WAV | Replicate `google/lyria-3.5` (`seed`, `output_format: wav`) |
| Simple MP3 + lyrics, one image | fal `google/lyria-3.5` ($0.10) |
| Zero data retention | Cloudflare `google/lyria-3.5` |
| Section editing, tempo/duration UI, stems | Flow Music app (not API) |

## Prompt Shapes

**Short cue:**
```text
A 60-second character theme for a weary neo-noir detective. Smoky late-night jazz, slow 68 BPM, D minor. Muted trumpet carries the melody over brushed drums, upright bass and soft Rhodes. Melancholy but stubborn. Instrumental only, no vocals.
```

**Timed to a cut:**
```text
Score for a 75-second slow push-in on an empty theatre stage, cutting to a wide reveal of a packed audience at 0:50. Cinematic, 72 BPM, A major. Instrumental only, no vocals.
[0:00 - 0:20] Intro: Solo felt piano, sparse notes with long reverb.
[0:20 - 0:50] Swell: Cello and viola join, slowly rising, soft timpani rolls.
[0:50 - 1:05] Reveal: Full strings and choir pad bloom on the cut, warm and triumphant.
[1:05 - 1:15] Outro: Strings settle on a held major chord; piano echoes the first motif.
```

**Song with lyrics:** direction paragraph (genre, era, BPM, instruments, vocalist: gender, range, timbre, delivery, where backing vocals go, language) → blank line → tagged lyrics.

Emphasize: genre + era, named instruments (else genre defaults), concrete production words ("muffled drum break", "warm electric piano"), vocal descriptors and how they change over time, the arc (intro → build → peak → strip-back → final chorus).

## Output Format

1. **Prompt** in a code block (direction, timestamps, tagged lyrics).
2. **Request** JSON for the chosen route (model, images, output format).
3. **Notes**: cost (Google ~$0.08/song, clip $0.04, fal $0.10), whether a clip draft comes first, SynthID note if delivering publicly.

## Things That Will Break the Request

- Artist names, "sounds like [band]", famous song titles, quoted known lyrics → blocked.
- Sending `seed`, `duration`, `negative_prompt`, `lyrics` or `instrumental` fields to Google's API (they don't exist).
- Asking the API to edit, extend or fix one section (single-turn).
- More than 10 images; audio or video references (not accepted).
- Expecting exact length or identical reruns — "results may vary between calls, even with the same prompt."
- Assuming lyrics come first in the response — iterate all parts.
- Picsart's compatibility route defaults to `lyria-3-pro-preview` — pass `lyria-3.5`.
- Batch, Flex, Priority inference or caching on `lyria-3.5` — unsupported.

## Iteration Workflow

1. Write a project "sound bible" (genre/era, palette, vocal descriptor, BPM, key, mix notes); paste it verbatim into every cue.
2. Audition the palette on `lyria-3-clip-preview` (30 s).
3. Full cue on `lyria-3.5` with timestamps matched to the cut; WAV for the edit.
4. Change one line at a time; regenerate (no edit). Use Replicate's `seed` when you need closer variants.
5. Save the returned lyrics text for captions.

## Reference Files

- **[parameters.md](parameters.md)** — Gemini API request shapes (Interactions and generateContent), WAV, host fields (fal, Replicate, Cloudflare, Picsart), prices, limits, languages, model lineup.
- **[best-practices.md](best-practices.md)** — the formula, timestamps, vocals and lyrics, instrumentals, scoring to picture, failure modes.
- **[continuity-and-references.md](continuity-and-references.md)** — image references, sound bible, multi-cue strategy, migration from Lyria 3 Pro.
- **[examples.md](examples.md)** — 8 requests: noir theme, ambience bed (WAV), chase cue, cut-synced score, synth-pop with lyrics, bilingual duet, storyboard frames, seeded Replicate loop.
