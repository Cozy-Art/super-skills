# Lyria 3.5 — Examples

Untested. Lyrics are original.

---

## 1. Character theme (Gemini Interactions)

```json
{ "model": "lyria-3.5",
  "input": "A 60-second character theme for a weary neo-noir detective. Smoky late-night jazz, slow 68 BPM, D minor. Muted trumpet carries the melody over brushed drums, upright bass and soft Rhodes. Melancholy but stubborn. Instrumental only, no vocals.",
  "response_format": {"type": "audio"} }
```

---

## 2. Ambience bed, WAV (generateContent)

```json
{ "contents": [{"parts": [{"text": "A 90-second ambient score for a flooded neon city at 3 a.m. Slow evolving synth pads, distant sub-bass swells, rain-like granular textures, a sparse music-box motif that appears at 0:40. 60 BPM, no drums. Lonely and dreamlike. Instrumental only, no vocals."}]}],
  "generationConfig": { "responseModalities": ["AUDIO", "TEXT"],
                        "responseFormat": {"audio": {"mimeType": "AUDIO_WAV"}} } }
```

---

## 3. Chase cue with timestamps

```text
A 2-minute high-tension chase cue. Hybrid orchestral and electronic, 140 BPM, E minor. Instrumental only, no vocals.
[0:00 - 0:15] Intro: Ticking hi-hat and low pulsing synth, tense and quiet.
[0:15 - 0:45] Build: Staccato strings enter, taiko drums every bar, rising brass stabs.
[0:45 - 1:20] Peak: Full orchestra, distorted bass, fast snare rolls, heroic horn melody.
[1:20 - 1:40] Break: Everything drops out except a heartbeat kick and high violin tremolo.
[1:40 - 2:00] Finale: Full hit returns, ends on a single sustained low brass note.
```

---

## 4. Score timed to a cut

```text
Score for a 75-second slow push-in on an empty theatre stage, cutting to a wide reveal of a packed audience at 0:50. Cinematic, 72 BPM, A major. Instrumental only, no vocals.
[0:00 - 0:20] Intro: Solo felt piano, sparse notes with long reverb.
[0:20 - 0:50] Swell: Cello and viola join, slowly rising, soft timpani rolls.
[0:50 - 1:05] Reveal: Full strings and choir pad bloom on the cut, warm and triumphant.
[1:05 - 1:15] Outro: Strings settle on a held major chord; piano echoes the first motif.
```

---

## 5. Synth-pop with your lyrics

```text
An upbeat early-80s synth-pop song, 118 BPM, bright analog synths, gated reverb drums, punchy bassline. Female lead, clear and airy mezzo-soprano, confident delivery, layered backing vocals on the chorus. English.

[Verse 1]
Streetlights blinking out of time
Your name is written on the line
[Chorus]
Run with me, run with me
Through the static and the gold
[Verse 2]
Every signal fading slow
Still I find the way you go
[Bridge]
Hold the frame, hold the frame
[Chorus]
Run with me, run with me
Through the static and the gold
```
Use `responseModalities: ["AUDIO","TEXT"]` to get lyrics back for captions.

---

## 6. Bilingual duet

```text
A romantic fusion of bossa nova and modern R&B, intimate and warm. Nylon-string guitar, electric piano, laid-back hip-hop drums, slow swaying tempo around 80 BPM. A male vocalist sings in English and a female vocalist answers in French, harmonizing on the chorus. Lyrics about two strangers meeting on a night train.
```

---

## 7. Storyboard frames as reference (Interactions)

```json
{ "model": "lyria-3.5",
  "input": [
    {"type": "text", "text": "Opening title music for the story in these storyboard frames. Match the mood and arc from first frame to last. About 2 minutes, cinematic, starts intimate and grows to a hopeful climax. Instrumental only, no vocals."},
    {"type": "image", "mime_type": "image/jpeg", "data": "<frame 1>"},
    {"type": "image", "mime_type": "image/jpeg", "data": "<frame 2>"},
    {"type": "image", "mime_type": "image/jpeg", "data": "<frame 3>"} ],
  "response_format": {"type": "audio"} }
```

---

## 8. Seeded loop on Replicate

```json
// replicate: google/lyria-3.5
{ "prompt": "A 30-second warm lo-fi hip-hop loop for an end-credits card. Muffled drum break, dusty jazz piano samples, vinyl crackle, 82 BPM. Instrumental only, no vocals.",
  "seed": 4242, "output_format": "wav" }
```

Draft any of these on `lyria-3-clip-preview` first (30 s, $0.04).
