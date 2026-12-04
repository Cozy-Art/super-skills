# Seed-TTS 3.0 — Parameters

*Verified against BytePlus Seed Speech docs (TTS 3.0 HTTP streaming API, Using Audio Tags Effectively, voice registration, voice list) and host docs (fal, OpenRouter, Picsart, Poyo, Segmind), December 2026. Items marked "(unverified — confirm on your platform)" were not confirmed first-party.*

Released late November 2026 (OpenRouter Nov 25; BytePlus docs Nov 19–26; Volcano Engine China announcement Dec 1). API-only.

## BytePlus HTTP (official) — unidirectional streaming

`POST https://voice.ap-southeast-1.bytepluses.com/api/v3/text-to-speech/{voice_id}/streaming` — URL-encode `voice_id` as one path segment.
Headers: `X-Api-Key` (required), `Content-Type: application/json`, optional `X-Request-Id`.

| Field | Values | Default |
|---|---|---|
| `text` | ≤10,000 characters, inline tags allowed | — (one of text/ssml) |
| `ssml` | full SSML; mutually exclusive with `text` | — |
| `model_id` | `dola-seed-tts-3.0` (must suit the voice and be enabled) | `dola-seed-tts-3.0` |
| `language_code` | `auto` or a code (`en`, `es-MX`, `pt-BR`, `zh-CN-x-sichuan` …); dialect codes also pick the accent | `auto` — set explicitly |
| `output_format.format` | `mp3`, `pcm`, `ogg_opus` | `mp3` |
| `output_format.sample_rate` | mp3/pcm: 8000, 16000, 22050, 24000, 32000, 44100, 48000; ogg_opus fixed 48000 | 24000 |
| `output_format.bit_rate` | mp3/ogg_opus: 64000 or 160000 (mp3 @ 8000 Hz: 64000 only); omit for pcm | 64000 |
| `voice_settings.speed` | 0.5–2.0 | 1.0 |
| `voice_settings.volume` | 0.5–2.0 | 1.0 |
| `voice_settings.pitch` | integer −12…+12 | 0 |
| `voice_settings.instructions` | string array, e.g. `["Warm and natural"]` | `[]` |
| `voice_settings.similarity_boost` | bool, cloned voices only | `false` |
| `enable_subtitle` | bool — word-level `alignment` events (supported languages) | `false` |
| `pronunciation_dictionary.tone` | string array; each rule `term/(pinyin)(pinyin)` (e.g. `北京/(bei3)(jing1)`) or `term/replacement` (e.g. `omg/oh my god`) | `null` |
| `session_id` | UUID reused across turns of one conversation/paragraph; server keeps history up to a turn limit and timeout | unset |
| `text_normalization` | bool (numbers/dates as words) | `true` |
| `enable_markdown_filter` | bool | `false` |
| `silence_duration` | 0–30,000 ms, appended after the final sentence only | 0 |

No seed, duration, negative prompt or weights.

**Response** — `200`, `text/plain` JSONL, one event per line:
- `ready` (includes `session_id`)
- `audio` — base64 chunk; decode each separately, in order
- `alignment` — `text` + `words[]` (`word`, `startTime`, `endTime` in seconds, `phonemes`)
- `final` — `is_final: true`, `reason`; stop at `TTS_STREAM_FINAL_REASON_CLOSED`
- `error` (HTTP error body) — `type`, `code`, `message`, `param`, `request_id`

**WebSocket (bidirectional)** — page `seed-tts-3-0-websocket`; text goes in `text` events' `content`; **only the 36-tag subset** works. Other parameters weren't verified.

## Voice cloning — `POST /api/v3/tts/voice_clone`

| Field | Notes |
|---|---|
| `speaker_id` | your slot; for a named post-paid voice use the literal `custom_speaker_id` + `custom_speaker_id: "StudioVoice_01"` (names that look official, e.g. ending `_bigtts`, are rejected) |
| `audio` | `{data: <base64>, format: "wav"}` — **10–60 s, ≤10 MB**; PCM must be 24 kHz mono |
| `language` | integer ID of the recording language (default `0` = Chinese; see the Supported Languages page) |
| `extra_params` | `prompt_text`, `prosody_boost`, `demo_text`, `enable_audio_denoise`, `disable_volume_normalization` |

Response includes status (2 Success / 4 Active = usable), `demo_audio` preview, `available_training_times`. Clones work cross-lingually; with `prosody_boost`, set `language` to the recording's language or the accent may shift. **First synthesis activates the voice and incurs a voice-slot fee** (amount not published).

## Voices

ID format `multi_{male|female}_{name}_v3_uranus_bigtts` (some `_p1`, `_cmb`). English examples:

| Name | ID | Character |
|---|---|---|
| Owen | `multi_male_mpho_v3_uranus_bigtts` | expressive male lead, action stories |
| Mason | `multi_male_livesteve_v3_uranus_bigtts` | bright, projecting, promo |
| Dylan | `multi_male_yangguangjieshuonan_v3_uranus_bigtts` | witty mature storyteller |
| Ryan | `multi_male_ryan_v3_uranus_bigtts` | deep, resonant, composed |
| Marcus | `multi_male_marcus_v3_uranus_bigtts` | rich, deep, mature storyteller |
| Simba | `multi_male_simba_p1_v3_uranus_bigtts` | husky young male, dramatic |
| Clark | `multi_male_valentino_corey_v3_uranus_bigtts` | steady, powerful narration |
| Elliot | `multi_male_assistantrobertclinton_v3_uranus_bigtts` | brisk assistant |
| Kayla | `multi_female_xinwenjieshuonv_v3_uranus_bigtts` | enthusiastic student |
| Megan | `multi_female_wenrouzhishijieshuonv_v3_uranus_bigtts` | gentle, engaging |
| Sharron | `multi_female_sharron_v3_uranus_bigtts` | soft, husky, leisurely |
| Stokie | `multi_female_stokie_v3_uranus_bigtts` | British, sweet (fal/Segmind default) |
| Nora | `multi_female_wens_v3_uranus_bigtts` | polished brand advertising |

Counts reported: Segmind lists 495; marketing says 600+ / 1,000+. **Language coverage conflict:** the overview says every preset voice speaks every language; the voice list says each voice supports specific languages and others may fail. Use a voice native to the script language.

## Languages

100+ codes (e.g. `en`, `zh`, `ja`, `ko`, `es-ES`, `es-MX`, `pt-BR`, `pt-PT`, `fr`, `de`, `it`, `ru`, `ar`, `hi`, `id`, `vi`, `th`, `tr`, `uk`, many African and Asian languages) plus Chinese dialects (`zh-CN-x-sichuan` …). `auto` detects mixed-language text.

## Hosts

| Route | Model / endpoint | Field differences | Price |
|---|---|---|---|
| fal | `bytedance/seed-tts/v3` | `text`, `voice` (aliases `stokie_en`, `owen_en` …, default `stokie_en`), `language`, `voice_instruction` (string), `speed`, `volume`, `pitch`, `output_format` mp3/opus, `sample_rate`. **Tags, cloning, timestamps, session not documented.** | $0.02 / 1K chars |
| OpenRouter | `bytedance-seed/seed-tts-3-0` | `POST /api/v1/audio/speech` OpenAI-style: `model`, `input`, `voice`, `response_format` mp3/pcm/wav; raw bytes | $20 / 1M chars (Han ×2) |
| Picsart compat. | `bytedance/seed-tts/v3.0` | passes BytePlus params (incl. `enable_subtitle`, `silence_duration`); `service_tier` auto/priority | $0.02 / 1K (Chinese ×2) |
| Picsart unified | `seed-tts-3.0` | `prompt`, `voiceId`, `instructions` (≤500) | same |
| Poyo | `seed-tts-3.0` | `voice` (fal-style aliases), `style_instructions` (≤1,000), mp3 24 kHz / ogg_opus 48 kHz | 4 credits ($0.020) / 1K |
| Segmind | `POST https://api.segmind.com/v1/seed-tts-3.0` | `voice_id` (495), `speed`, `volume` (no pitch), mp3/pcm/ogg_opus | not shown |
| Volcano Engine (China) | Doubao speech synthesis Seed TTS 3.0 | China console | ~¥1.5 / 10K billable chars (unverified) |
| ComfyUI, local weights | none | — | — |

Tag characters count toward limits and billing. BytePlus direct price not published on readable pages (news: ~$20 / 1M chars). Latency P50 ~0.5 s (OpenRouter). Commercial license terms not read — check the BytePlus Terms and the Seed Speech Commitment Statement.
