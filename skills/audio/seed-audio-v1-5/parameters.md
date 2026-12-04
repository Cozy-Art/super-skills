# Seed Audio 1.5 — Parameters

*Verified against fal's Seed Audio 1.5 text-to-audio docs and Segmind's API page, December 2026; other host fields from their docs as gathered in earlier drafts. Items marked "(unverified — confirm on your platform)" were not confirmed first-party.*

Released Nov 30, 2026 (ByteDance Seed). No open weights. As of early December there was no public Volcengine/BytePlus model ID or list price; the only ID seen is `dola-seed-audio-1-5-261128` on the BytePlus ComfyUI node (unverified — confirm on your platform).

## Text-to-audio

| Field | fal | Segmind / BytePlus node | WaveSpeed | Values | Default |
|---|---|---|---|---|---|
| Prompt | `prompt` (req.) | `prompt` / `text_prompt` | `prompt` | script with quoted lines; max length not published (1.0 was 2,048 chars) | — |
| Reference voices | `audio_urls` | `reference_audios` / `reference_audio_1..6` | — | ≤6, WAV/MP3, 2–30 s, ≤15 MB each, ≤180 s total; fill slots in order | — |
| Reference image | `image_url` | `reference_image` | — | 1 image, jpeg/png/webp/bmp/tiff/gif/heic/heif, 300–6000 px/side, aspect 0.4–2.5, ≤10 MB; **not with audio refs** | — |
| Format | `output_format` | `output_format` | `output_format` | `mp3`, `wav`, `pcm`, `ogg_opus` (WaveSpeed no pcm) | `mp3` (BytePlus node `wav`) |
| Sample rate | `sample_rate` | `sample_rate` | `sample_rate` | 8000, 16000, 24000, 32000, 44100, 48000; ogg_opus 48000 only | 44100 |
| Speed | `speed` 0.5–2.0 | `speech_rate` −50…100 (100 = 2×, −50 = 0.5×) | `speed` | | 1 / 0 |
| Volume | `volume` 0.5–2.0 | `loudness_rate` −50…100 | `volume` | | 1 / 0 |
| Pitch | `pitch` −12…12 | `pitch_rate` −12…12 | `pitch` | semitones | 0 |
| Duration | — | — | `duration` 1–360 s (billed on requested) | | 30 |
| Safety | `enable_safety_checker` | — | — | bool | true |
| Seed | — | BytePlus `seed` (local ComfyUI only, not sent) | — | | 42 |

Voice mapping (fal): with several references, the prompt must say which reference each speaker uses, **in input order**. BytePlus node: `@audio1`…`@audio6`.

## Video dubbing (fal `…/video-dubbing`)
`video_url` (req.), `prompt` (req.: the full spoken text plus voice/emotion/pacing and reference mapping), `audio_urls`, `output_format`, `sample_rate`, `speed`, `volume`, `pitch`, `enable_safety_checker` → `audio`.

## Video translation (fal `…/video-translation`)
`video_url` (req.), `target_language` (req.), `subtitle_url` (UTF-8 SRT in target language, segments ≤15 s; skips MT) **or** `glossaries` `[{source, target}]`, `dialogue_enhancement` `off` (default) / `low` / `medium` / `high`, `output_format`, `sample_rate` → `video`, `audio`, `subtitles`, `source_subtitles`. No prompt. BytePlus adds `target_language: auto` and include toggles.

Source: **Chinese or English only**. Targets: `zh en ja ko de fr pt-BR th id vi ms fil it ru nl pl tr sv es-ES es-MX ar pt-PT fi da no cs hu el ro hi`.

## Stem separation (fal `…/stem-separation`)
`audio_url` (req.; WAV/MP3, 2–360 s, ≤90 MB), optional `prompt` (which tracks and labels; default vocals, SFX, background music), `output_format`, `sample_rate` → `stems[]` of `{audio, type, description}`. Some leakage between tracks is expected.

## Video inputs (dubbing, translation, BytePlus video-to-audio)
MP4/MOV, 4–360 s, 12–60 fps, 300–6000 px/side, aspect 0.4–2.5 (fal translation: 172,800–2,086,876 total pixels), ≤200 MB public URL.

## Access and price

| Route | Reach | Price |
|---|---|---|
| fal | T2A (+voices or image), dubbing, translation, stems | $0.15 / $0.60 / $0.90 / $0.05 per generated minute; commercial use per fal ToS |
| Segmind | same four | T2A $0.0026455/s; dubbing $0.016/s; translation $0.011/s; stems $0.0009/s (pricing tab — unverified this pass) |
| WaveSpeed | T2A only, no refs | $0.006/s on requested `duration`, 10 s minimum |
| SandBase | T2A, stems, dubbing, translation | fal-equivalent (unverified) |
| BytePlus ComfyUI node `BytePlusSeedAudio15` | all six modes incl. **video-to-audio** | restricted early test; ModelArk key, `ap-southeast-1` |
| Dreamina / CapCut / Jianying | T2A, TA2A, TV2A, TAV2A, tracks | subscription |
| Volcengine / BytePlus raw API | not published yet | — |
| Local weights, Replicate, Magnific | none | — |

Rate limits, queues and concurrency are not published anywhere. ByteDance hasn't published license terms beyond hosts' ToS. Use only voices you have permission to use.

## Errors

| Error | Cause |
|---|---|
| Segmind HTTP 422 (FAILED, detail in body); secondary sources quote "The speech content to be synthesized is not fully specified in your prompt." | no quoted speech; refused calls not billed |
| Validation error on refs | image + audio together; clip length/size/total out of range |
