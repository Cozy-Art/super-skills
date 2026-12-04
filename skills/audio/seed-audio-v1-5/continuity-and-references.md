# Seed Audio 1.5 — Continuity and References

## Reference types

| Reference | How | Notes |
|---|---|---|
| Voice (timbre, accent, performance) | fal `audio_urls`, Segmind `reference_audios`, BytePlus `reference_audio_1..6` | ≤6 clips; map speakers by input order (BytePlus: `@audio1`…) |
| Scene / style | `image_url` / `reference_image` | one image; not with voice refs; describe the scene first |
| Picture | video endpoints only (dubbing, translation); video-to-audio on BytePlus node and apps | no in-prompt video token |
| Voice presets | removed in 1.5 | prose voice description instead |
| Seed | none sent to any API | non-deterministic; keep approved files |

## A recurring cast

1. Record or generate one clean 10–30 s line per character; store the URLs.
2. Fix a cast order (e.g. 1 = Detective, 2 = Client, 3 = Narrator) and pass it identically in every scene, even when a character is silent in that scene. Skipping a slot shifts "the second reference voice".
3. Keep a character sheet of prose tags (age, accent, pace, emotional range) and paste it verbatim.
4. Up to 6 voices per call; for bigger casts, split scenes so each call holds ≤6.

## Long-form and episodes

- ≤6 minutes per call; one call per scene is the safer unit.
- No continue/extend parameter in 1.5 (1.0's `@Audio1 Continue this exact speech…` trick is untested on 1.5).
- No edit endpoint: regenerate, or separate stems and remix.

## Dubbing and lip-sync

- `video-dubbing` re-performs your supplied script against the clip's speaking intervals, keeping breaths and emotion; audio only.
- Community test: dubs look like classic foreign-film dubbing — no lip resync.
- For generated video: make the dialogue track here first, then feed it to the video model as its audio reference (gave cleaner lines than generating both together).
- `video-translation`: zh/en source to 30 targets; add `glossaries` for names (e.g. series titles), or supply a target-language SRT for exact wording.

## Stems

Ask in plain words: "Separate each character's dialogue as its own track, plus one sound effects track and one music track." Output lists `stems` with `type` and `description`. Expect some leakage; ask for broader groupings if it's bad.

## Migration from Seed Audio 1.0

| 1.0 | 1.5 |
|---|---|
| 2 min max | 6 min |
| 3 reference clips (wav/mp3/pcm/ogg_opus) | 6 clips, WAV/MP3, 2–30 s, ≤180 s total |
| timestamps for dialogue only | dialogue, SFX, ambience, music |
| `voice` presets (e.g. `stokie_en`), `multilingual` flag | removed — references or prose; language per speaker in text |
| `@Audio1` tokens | order-based wording (fal/Segmind), `@audio1` (BytePlus) |
| fal `bytedance/seed-audio-1.0`, $0.1875/min, 24 kHz default | `bytedance/seed-audio-1.5/text-to-audio` + 3 siblings, $0.15/min, 44.1 kHz |

1.0 is still listed on hosts; no retirement date announced.
