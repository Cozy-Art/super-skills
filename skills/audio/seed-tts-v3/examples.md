# Seed-TTS 3.0 — Examples

Untested requests. BytePlus HTTP field names unless marked; all tags are from the official 82.
Endpoint: `POST https://voice.ap-southeast-1.bytepluses.com/api/v3/text-to-speech/{voice_id}/streaming`.

---

## 1. Hero intro — voice Owen (`multi_male_mpho_v3_uranus_bigtts`)

```json
{ "model_id": "dola-seed-tts-3.0",
  "language_code": "en",
  "text": "[confident]Name's Quill. I fix things nobody else can. [chuckles]Usually." }
```

---

## 2. Narrator — voice Marcus (`multi_male_marcus_v3_uranus_bigtts`)

```json
{ "language_code": "en",
  "text": "[slow]The station hummed in the dark. Somewhere below, a door that should have been sealed was breathing. [whispering]Nobody had been down there in eleven years.",
  "voice_settings": { "instructions": ["Hushed late-night radio narrator"], "speed": 0.95 },
  "output_format": { "format": "mp3", "sample_rate": 44100, "bit_rate": 160000 } }
```
One direction per segment (`[slow]`, then `[whispering]`). For a lossless master use `"format": "pcm"` and wrap it yourself — BytePlus direct has no wav.

---

## 3. Chase — voice Simba (`multi_male_simba_p1_v3_uranus_bigtts`)

```json
{ "language_code": "en",
  "text": "[panting]Left—go left! [hurried]They're right behind us, move! [gasps]The bridge is out. [desperate]We jump, or we're done. [inhales deeply][shouting]Now!" }
```

---

## 4. Intimate whisper ("camera" via delivery) — voice Sharron

```json
{ "language_code": "en",
  "text": "[very quiet]Closer. I don't want them to hear. [whispering]The key is under the third step. [soft]Promise me you won't go alone.",
  "voice_settings": { "instructions": ["Close-mic, intimate"] } }
```

---

## 5. Noir monologue on fal

```json
// fal: bytedance/seed-tts/v3
{ "text": "[thoughtful]Rain on the window like it owed me money. [sarcastic]Another client, another lie. [sighs]I took the case anyway.",
  "voice": "owen_en",
  "language": "en",
  "voice_instruction": "Weary 1940s noir detective, low and dry",
  "speed": 0.9, "pitch": -2,
  "output_format": "mp3" }
```
Tags aren't documented on fal — run a short test first; if they're read aloud, remove them and rely on `voice_instruction`.

---

## 6. Two-character scene with continuity and timings

Line A — Kayla (`multi_female_xinwenjieshuonv_v3_uranus_bigtts`):
```json
{ "session_id": "6f1c…-scene07-kayla", "language_code": "en", "enable_subtitle": true,
  "text": "[curious]You heard that too, right? [nervous]Tell me you heard that." }
```
Line B — Ryan (`multi_male_ryan_v3_uranus_bigtts`):
```json
{ "session_id": "6f1c…-scene07-ryan", "language_code": "en", "enable_subtitle": true,
  "text": "[serious]Stay behind me. [very quiet]And don't touch anything." }
```
Save each `alignment` event for lip-sync. One session per character is an assumption to test.

---

## 7. Cross-lingual clone (needs approval — voice-slot fee)

Register:
```json
// POST /api/v3/tts/voice_clone
{ "speaker_id": "custom_speaker_id",
  "custom_speaker_id": "DS_Narrator_01",
  "audio": { "data": "<base64 wav, 30–60 s>", "format": "wav" },
  "language": <integer for English from the Supported Languages page>,
  "extra_params": { "enable_audio_denoise": true } }
```
Synthesize in Spanish:
```json
// POST /api/v3/text-to-speech/DS_Narrator_01/streaming
{ "language_code": "es-MX",
  "text": "[reassuring]Tranquilo. Ya pasó lo peor. [chuckles]Ahora viene lo divertido.",
  "voice_settings": { "similarity_boost": true } }
```

---

## 8. Emotional arc in one take

```json
{ "language_code": "en",
  "text": "[clears throat]Quiet, please. I'll read this quarter's numbers. [surprised]Net profit is up forty percent—nobody saw that coming. [happy]Your work paid off, and the bonus won't disappoint. [chuckles]Don't celebrate yet, though. [serious]Next year's target just went up.",
  "silence_duration": 800 }
```

---

## Pronunciation fixes

```json
"pronunciation_dictionary": { "tone": ["Quillion/kwill-ee-on", "北京/(bei3)(jing1)"] }
```
Text replacement (`term/replacement`) for invented names; pinyin correction for Chinese.
