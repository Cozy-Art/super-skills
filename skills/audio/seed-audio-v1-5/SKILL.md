---
name: seed-audio-1-5-prompts
description: Write scene prompts and requests for ByteDance Seed Audio 1.5 (Dola Seed Audio 1.5; fal bytedance/seed-audio-1.5), released Nov 30, 2026 — one model that generates dialogue, sound effects, ambience and music together on a shared timeline for up to 6 minutes, with up to 6 reference voices, a reference image, timestamped cues, video dubbing, video translation into 30 languages and stem separation. Use whenever a user mentions Seed Audio 1.5, Seed Audio, Dola Seed Audio, seed-audio-1.5, or wants a full sound scene with voices plus foley plus score, an audio drama scene, a radio spot, dubbing a clip with a cast voice, translating a video's speech, splitting a mix into stems, or a dialogue track to drive a lip-synced video model. Also use when migrating Seed Audio 1.0 prompts (voice presets, @Audio tokens). Not Seed-TTS 3.0. Do not assume instrumental or effects-only prompts work — API routes refuse prompts without quoted speech.
---

# Seed Audio 1.5 — Scene Audio Skill

Seed Audio 1.5 (ByteDance Seed, Nov 30, 2026) generates **a whole sound scene in one pass**: characters' lines, sound effects, ambience and music on one timeline, up to **6 minutes**. You write it as a **script**: a scene line, speaker lines with direction, bracketed sound cues, music cues, and timestamps. Hosts also expose **video dubbing**, **video translation** and **stem separation** as separate endpoints.

## The Rules That Override Everything

1. **Every spoken (or sung) word goes in quotes.** Segmind and the BytePlus node refuse prompts without quoted speech. Treat that as true on every API route until tested. There's no instrumental-only and no SFX-only output; a song needs its lyrics in the prompt.
2. **Map voices to speakers in input order.** "Nell uses the first reference voice." The BytePlus node uses `@audio1`…`@audio6` instead. Pass the cast in the same order every time.
3. **An image and reference audio don't mix.** A request can carry either one reference image or up to 6 voice clips, not both.
4. **Timestamp anything that must land.** Use `[2.0s:5.0s]` for a range and `[7.5s]` for a point, in order. Leave background beds untimed.
5. **Keep it one scene per call.** Long, dense 6-minute jobs miss instructions. Split by scene and stitch.
6. **Audio only.** There's no lip resync, and dubs play like classic foreign-film dubbing. For lip-sync, make the dialogue track here first, then drive the video model with it.

## Decide the Operation First

| Goal | fal endpoint | Notes |
|---|---|---|
| Scene from a script | `bytedance/seed-audio-1.5/text-to-audio` | $0.15/min; optional `audio_urls` or `image_url` |
| Re-voice a clip with a cast voice | `…/video-dubbing` | `video_url` + full spoken text; $0.60/min |
| Translate a video's speech | `…/video-translation` | source zh/en → 30 targets; no prompt; $0.90/min |
| Split a mix into tracks | `…/stem-separation` | per character, SFX, ambience, music; $0.05/min |
| Score/foley a silent video | **not on fal** | BytePlus ComfyUI node (restricted early test) or the Dreamina/CapCut apps |

## Script Structure

```text
Nell uses the first reference voice. Ferris uses the second reference voice.
[1950s railway signal box at night, ticking clock, wind against the windows, a distant train approaching.]
[0.0s:2.5s] clock ticking, wind.
[2.5s:6.5s] Nell (nervous, quick, hushed): "The 11:40 isn't on the board. It shouldn't be here."
[7.0s:10.0s] Ferris (older, steady, low): "Then pull the lever and keep your voice down."
[10.5s] a heavy lever clunks into place.
[11.0s:16.0s] the train passes close and loud, then fades.
No background music.
```
1. **Voice mapping** first (if refs).
2. **Scene line** in brackets: place, era, mood, constant bed.
3. **Speaker lines**: `Name (age, accent, emotion, pace, mic distance): "exact words."`
4. **Sound cues** in brackets between lines.
5. **Music** as a cue with start/end ("[0.0s:3.0s] upbeat brass intro").
6. **Exclusions** in plain words ("No background music"). There's no negative-prompt field.

Sound perspective is prose: "close-mic", "from the next room", "over a phone line", "muffled through car windows".

## Output Format

1. **Script**: the full prompt in a code block.
2. **Request**: JSON for the chosen route and endpoint (references in cast order, format/rate).
3. **Notes**: route caveats (quoted-speech rule, timestamp syntax to A/B), cost estimate at the route's rate.

## Things That Will Break the Request

- No quoted lines: Segmind returns 422 ("prompt without them is refused"). WaveSpeed says incomplete dialogue may fail.
- `image_url` together with `audio_urls`.
- Reference clips outside 2–30 s, over 15 MB, over 180 s total, more than 6, or not WAV/MP3.
- Asking fal for video-to-audio (no endpoint), or a 1.0 `voice` preset / `multilingual` flag (both removed).
- Expecting a seed: none is sent to any API, and output isn't deterministic.
- `ogg_opus` at a rate other than 48000.
- Translation sources other than Chinese or English; SRT segments over 15 s; SRT combined with glossaries.

## Iteration Workflow

1. Cast once: a clean 10–30 s reference per recurring character, stored and always passed in the same order.
2. Write the scene as a cue sheet from the shot list (an LLM draft improves timing).
3. Draft in `mp3`, then render finals as `wav` at 48 kHz for the edit.
4. If timing drifts: space cues out, keep them in order, and try the other timestamp syntax (`[0:00–0:03]`).
5. Run stem separation on the approved mix to rebalance or replace a single line.
6. Keep the approved files. Reruns differ.

## Reference Files

- **[parameters.md](parameters.md)**: every endpoint's fields per host (fal, Segmind, WaveSpeed, BytePlus node), limits, language codes, prices, access by route.
- **[best-practices.md](best-practices.md)**: script conventions, timing, voices, music within the speech rule, failure-mode table.
- **[continuity-and-references.md](continuity-and-references.md)**: cast references, series consistency, scene splitting, dubbing/lip-sync workflow, stems, migration from 1.0.
- **[examples.md](examples.md)**: 8 requests (kitchen dialogue, storm ambience, warehouse action, car-door perspective, radio jingle with sung tag, two-voice cast scene, image-driven scene, dubbing) plus translation and stems.
