# seed-tts-v3 — build notes

Human-facing build notes. Not loaded as part of the skill.

**Built:** 2026-12-04 · **Skill version:** 1.0 · **Model:** Seed-TTS 3.0 / Seed Speech TTS 3.0 (ByteDance)

---

## Verification

- **Model:** Seed-TTS 3.0 — API-only TTS directed by 82 inline Audio Tags; BytePlus `dola-seed-tts-3.0`, fal `bytedance/seed-tts/v3`, OpenRouter `bytedance-seed/seed-tts-3-0`, Picsart, Poyo, Segmind. Released late Nov 2026.

## Confirmed against first-party docs
All 82 tags in three groups (31 emotion / 23 delivery / 28 vocal) · the 36-tag WebSocket subset · persistence rule · English-only tags · exact placement · unlisted tags may not work · at most one direction per segment · `seedtts30-pe` agent skill · HTTP endpoint, `X-Api-Key`, `model_id` default · 10,000-char text, text XOR ssml · `language_code` auto default with explicit recommended and dialect codes · speed/volume 0.5–2.0, pitch −12…+12 · instructions array · similarity_boost (clones) · enable_subtitle · session_id semantics · text_normalization · enable_markdown_filter · silence_duration 0–30,000 ms after final sentence · JSONL ready/audio/alignment/final events · cloning 10–60 s, ≤10 MB, cross-lingual, slot fee · host field names and prices.

## Corrections / additions
- **Output formats on BytePlus direct are `mp3`, `pcm`, `ogg_opus` — no `wav`** (earlier drafts' examples used wav; wav exists only on some hosts, e.g. OpenRouter). Sample-rate enum and bit_rate rules (64000/160000; mp3 @ 8 kHz → 64000) confirmed. — https://docs.byteplus.com/docs/en/byteplusvoice/seed-tts-3-0-http-streaming.md
- **`pronunciation_dictionary.tone` format resolved:** `term/(pinyin)(pinyin)` (e.g. `北京/(bei3)(jing1)`) or `term/replacement` (e.g. `omg/oh my god`). — same
- `alignment` words carry `word`, `startTime`, `endTime` (seconds), `phonemes`; `final.reason` `TTS_STREAM_FINAL_REASON_CLOSED`; error body fields `type`, `code`, `message`, `param`, `request_id`; `X-Request-Id` header. — same
- Speed/volume ranges (earlier drafts had them from hosts only) confirmed first-party. — same
- Earlier draft example 2 stacked two directions (`[soft][slow]`); rewritten to one direction per segment per the official rule. — https://docs.byteplus.com/docs/en/byteplusvoice/audiotags.md

## Unverified
- BytePlus direct price and voice-slot fee; commercial license terms; rate limits.
- Whether tags work on fal; WebSocket parameters beyond the tag subset.
- Voice/language coverage conflict (overview vs voice list).
- `session_id` turn limit/timeout and multi-speaker use.
- Integer language IDs for cloning.

---

Built & Maintained by Jason Cozy @ Visual Horizon Studio • MIT License • Please use responsibly
