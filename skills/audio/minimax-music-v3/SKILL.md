---
name: minimax-music-3-prompts
description: Write structured captions, tagged lyrics and requests for MiniMax Music 3.0 (API music-3.0; open weights MiniMaxAI/MiniMax-Music3; fal minimax/music-3), released Jul–Aug 2026 — full songs up to about 5 minutes with vocals or instrumentals from a three-part caption (Global Metadata, Vocal Details, Arrangement) plus section-tagged lyrics. Use whenever a user mentions MiniMax Music 3, Music 3.0, music-3.0, MiniMax-Music3, minimax/music-3, or wants songs, jingles, film score cues, instrumentals, lyric writing for a song model, ComfyUI or local MiniMax music, or a cover/restyle via music-cover. Also use when migrating MiniMax Music 2.x prompts to open-weights hosts. Do not guess the field set — MiniMax-API routes and open-weights routes take different parameters and tag spellings, and MiniMax's own paid API is closed to new users.
---

# MiniMax Music 3.0 — Music Generation Skill

MiniMax Music 3.0 makes a complete song (≤ ~5 min) from two texts: a **caption** that carries the *sound* and **lyrics with section tags** that carry the *structure*. Weights are open (MiniMax-Music3 Community License), so it runs on MiniMax's API, resellers, fal, and locally (ComfyUI, SGLang-Omni, Diffusers; Mac via community MLX alpha).

## The Rules That Override Everything

1. **Pick the route family first — the fields differ.**
   - *MiniMax-API family* (MiniMax, WaveSpeed, Atlas, GMI): `prompt`, `lyrics`, `is_instrumental`, `lyrics_optimizer`, audio settings — **no duration, no seed**. Tags `[Pre Chorus]`, `[Inst]`, `[Build Up]`…
   - *Open-weights family* (fal, Empirio, ComfyUI, SGLang, Diffusers, MLX): `prompt`, `lyrics`, **`duration`, `seed`**, steps/guidance. Tags `[intro] [verse] [pre-chorus] [chorus] [post-chorus] [bridge] [instrumental] [solo] [outro]`.
2. **New accounts can't use MiniMax's own paid music API** (closed to new users from Aug 20, 2026; free endpoints discontinued). Default to fal ($0.002/s) or local.
3. **Structure lives only in lyric tags**, each tag on its own line. On fal, text on the same line as a leading tag is dropped. Don't write form instructions in the caption.
4. **The caption is the main lever:** Global Metadata → Vocal Details → Arrangement, in plain labeled prose.
5. **Instrumentals:** `is_instrumental: true` on the MiniMax family; on fal there's no flag — send tag-only lyrics (`[intro]`, `[instrumental]`, `[outro]`). Empirio's `instrumental` **defaults to true**.
6. **`duration` is an upper bound** (fal 1–300 s, default 60); songs can end early. Set it a few seconds above the cue and trim.

## The Caption (three sections)

```text
Global Metadata: dark synthwave / neo-noir score, 92 BPM, D minor, tense and brooding, slowly rising. Application Scenarios & Imagery: rain-slick neon alley at 2 a.m., a lone detective walking.
Vocal Details: none — instrumental.
Arrangement: solo analog pad and distant toms in the intro; pulsing arpeggiated bass and gated snare enter in the build; everything drops to the pad and one sustained synth lead at the end. Wide stereo, long plate reverb.
```
- **Global Metadata:** genre/subgenre, BPM, key and scale, emotional arc, scenario/imagery, production profile.
- **Vocal Details:** gender, timbre, delivery (breathy, falsetto, raspy, close-mic), harmony/backing, vocal FX (delay, Auto-Tune).
- **Arrangement:** instruments entering and leaving per section ("instrument lifecycle"), groove, bass, percussion, textures, space.
- MiniMax's fuller demo order adds Global Emotional Progression, Sonics & Production Profile, Groove & Foundation, and Embellishments/Textures/Spatial FX.
- Aim ~600–1,500 characters; MiniMax family caps the prompt at 2,000.
- BPM/key are requests, not guarantees.

## Lyrics

```text
[verse]
I kept the porch light on for years
The moths came home, but you did not
[chorus]
So I'll leave the gate unlatched tonight
In case the long road turns around
```
- One tag per line, lines under it; blank line = pause (MiniMax-family hosts).
- Don't mix tag dialects in one request.
- MiniMax family lyrics 1–3,500 chars; `lyrics_optimizer: true` with empty lyrics writes them from the prompt.

## Output Format

1. **Caption** in a code block (three sections).
2. **Lyrics** in a code block (route's tag dialect).
3. **Request** JSON for the named route, plus cost (fal: seconds × $0.002).
4. If the work ships publicly from a commercial product, a one-line license reminder (UI credit "MiniMax-Music3", AI-generated disclosure).

## Things That Will Break the Request

- MiniMax-family fields on fal (`is_instrumental`) or open-weights fields on MiniMax (`duration`, `seed`).
- fal without `lyrics` (required) — use tag-only lyrics for instrumentals.
- Lyric text on a tag's line (dropped on fal).
- MiniMax: prompt over 2,000 chars, lyrics over 3,500; `stream` with `url` output; expecting URLs to last beyond 24 h.
- New accounts calling `music-3.0` / `music-cover` on MiniMax directly.
- Expecting voice cloning, stems, image/video input, extend or inpaint — none exist.

## Iteration Workflow

1. Write the caption "bible" for the project (genre, key, palette) once; reuse it verbatim across cues.
2. Draft at 30–60 s with a fixed `seed` (open-weights routes).
3. Change one caption line at a time; keep the seed.
4. Final: set `duration` slightly above the cue, keep steps 30 / guidance 1.7 unless testing.
5. Trim and fade to picture in the edit.

## Reference Files

- **[parameters.md](parameters.md)** — both route families' fields, limits, tag sets, cover flow, prices, local hardware, license.
- **[best-practices.md](best-practices.md)** — caption craft, lyrics, instrumentals, film cues, failure modes.
- **[continuity-and-references.md](continuity-and-references.md)** — consistent sound across cues, seeds, covers, multi-scene strategy, migration from 2.x.
- **[examples.md](examples.md)** — 8 requests: lo-fi instrumental, neo-noir cue, folk vocal, trailer build, pacing-mapped ambient, power pop, lyrics-from-sentence, cover.
