# seed-audio-v1-5 — build notes

Human-facing build notes. Not loaded as part of the skill.

**Built:** 2026-12-04 · **Skill version:** 1.0 · **Model:** Seed Audio 1.5 / Dola Seed Audio 1.5 (ByteDance Seed)

---

## Verification

- **Model:** Seed Audio 1.5 — joint dialogue + SFX + ambience + music, up to 6 min; fal text-to-audio, video-dubbing, video-translation, stem-separation; Segmind, WaveSpeed, BytePlus ComfyUI node, Dreamina/CapCut. Released Nov 30, 2026.

## Confirmed against first-party docs
fal text-to-audio fields and ranges (prompt, `audio_urls` ≤6 WAV/MP3 2–30 s ≤15 MB ≤180 s total, `image_url` limits and no-combining rule, formats, sample rates and ogg_opus 48 kHz, speed/volume 0.5–2, pitch −12…12, safety checker) · $0.15/min · map speakers to references in input order · Segmind's quoted-speech rule ("a prompt without them is refused") · `[2.0s:5.0s]` timestamp form · Segmind `speech_rate`/`loudness_rate` −50…100 (100 = 2×, −50 = 0.5×), `pitch_rate`, `reference_audios`, `reference_image`.

## Corrections / additions
- **Segmind refusal status:** a FAILED result returns **HTTP 422** with the error in the body (earlier drafts said 400); the page gives no exact message text. — https://www.segmind.com/models/seed-audio-1.5/api
- fal's page does not state the quoted-speech rule; its examples put lines in quotes. Kept as "treat as required until tested". — https://fal.ai/models/bytedance/seed-audio-1.5/text-to-audio/llms.txt
- Prompt max length is not stated on fal for 1.5. — same

## Conflicts kept visible
- Timestamp syntax: `[2.0s:5.0s]` (Segmind, BytePlus) vs `[0:00–0:03]` (Morphic) vs unbracketed (MindStudio test).
- Voice references: order-based wording (fal, Segmind) vs `@audio1` (BytePlus) vs `(reference 1; …)` (Morphic).
- Dubbing lip match: an HF deep dive claims lip-matched pacing; the only hands-on test found no lip resync.
- 13 priority languages (ByteDance) vs ~30 (apps).

## Unverified
- Whether fal also refuses prompts with no quoted speech; official Volcengine/BytePlus model ID and price; video-to-audio via a public API; dubbing/translation/stem field lists beyond fal llms.txt as summarized in earlier drafts; Segmind per-second prices; rate limits; license beyond fal ToS; whether 1.0 continuation/inpainting tricks still work.

---

Built & Maintained by Jason Cozy @ Visual Horizon Studio • MIT License • Please use responsibly
