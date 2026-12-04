# lyria-v3-5 — build notes

Human-facing build notes. Not loaded as part of the skill.

**Built:** 2026-12-04 · **Skill version:** 1.0 · **Model:** Lyria 3.5 (`lyria-3.5`, Google DeepMind)

---

## Verification

- **Model:** Lyria 3.5 — stable Gemini API model (Sept 3, 2026), Flow Music (Jul 29, 2026), Gemini app, AI Studio, Vids; hosts fal, Replicate, Cloudflare, Picsart.

## Confirmed against first-party docs
Model id and Stable status · inputs text + image, outputs MP3 + lyrics text · 131,072-token input limit · Batch/Flex/Priority/caching unsupported · model ids `lyria-3-clip-preview` (30 s) and `lyria-3.5` ("a couple of minutes, controllable via prompt") · timestamp range syntax `[0:00 - 0:10] Intro: …` · tags `[Verse] [Chorus] [Bridge]` · "Instrumental only, no vocals." · `generationConfig.responseFormat.audio.mimeType: "AUDIO_WAV"` · `responseModalities ["AUDIO","TEXT"]` · blocked artist voices and copyrighted lyrics · SynthID on all audio · up to 10 images · tips (Clip first, be specific, match language, section tags, separate lyrics) · single-turn. fal: `prompt`, `image_url`, safety checker, MP3 + `lyrics`, $0.10, 8 languages, duration via hints or timestamps.

## Corrections / additions
- The generateContent music doc now redirects to AI Studio's docs (`aistudio.google.com/docs/music-generation?generate-content=true`); content as stated. — https://ai.google.dev/gemini-api/docs/generate-content/music-generation
- Google's model page lists no price; the $0.08 figure stays third-party-sourced. — https://ai.google.dev/gemini-api/docs/models/lyria-3.5

## Conflicts kept visible
- Max length: "a couple of minutes" (Google) vs ~3 min (Replicate) vs 30 s–3 min (press).
- Flow Music section editing reported by one press source only.

## Unverified
- Official per-song price; WAV value on the Interactions API; Vertex availability; rate limits; licence terms; C2PA on 3.5; Replicate/Cloudflare/Picsart field details beyond earlier drafts.

---

Built & Maintained by Jason Cozy @ Visual Horizon Studio • MIT License • Please use responsibly
