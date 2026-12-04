# MiniMax Music 3.0 — Examples

Untested. Lyrics are original. Each names its route family.

---

## 1. Lo-fi instrumental (Family A — Atlas/WaveSpeed)

```json
{ "model": "minimax/music-3.0",
  "prompt": "Lo-fi hip hop, 78 BPM, F major. Dusty vinyl crackle, mellow Rhodes chords, soft boom-bap drums, warm upright bass, late-night study mood.",
  "is_instrumental": true,
  "format": "mp3", "sample_rate": 44100, "bitrate": 256000 }
```

---

## 2. Neo-noir film cue (fal)

```json
{ "prompt": "Global Metadata: dark synthwave / neo-noir score, 92 BPM, D minor, tense and brooding, slowly rising. Application Scenarios & Imagery: rain-slick neon alley at 2 a.m., a lone detective walking. Arrangement: solo analog pad and distant toms in the intro; pulsing arpeggiated bass and gated snare enter in the instrumental section; everything drops to the pad and one sustained synth lead in the outro. Wide stereo, long plate reverb, no vocals.",
  "lyrics": "[intro]\n\n[instrumental]\n\n[outro]",
  "duration": 50, "seed": 4210,
  "num_inference_steps": 30, "guidance_scale": 1.7 }
```
≈ $0.10. Trim to 45 s.

---

## 3. Indie folk vocal (fal)

```json
{ "prompt": "Global Metadata: indie folk, 84 BPM, G major, intimate and hopeful. Vocal Details: weathered male baritone, close-mic, slightly raspy, sparse harmony on the chorus only. Arrangement: fingerpicked acoustic guitar throughout; soft brushed snare enters at the first chorus; warm cello joins the bridge.",
  "lyrics": "[verse]\nI kept the porch light on for years\nThe moths came home, but you did not\n[chorus]\nSo I'll leave the gate unlatched tonight\nIn case the long road turns around\n[bridge]\nEvery map I folded wrong\nStill had your name along the edge\n[outro]\nLeave the gate unlatched tonight",
  "duration": 150, "seed": 77 }
```

---

## 4. Trailer build (Empirio)

```json
{ "model": "minimax-music-3",
  "prompt": "Global Metadata: cinematic hybrid trailer music, 140 BPM, C minor, relentless build to a massive climax. Arrangement: ticking clock percussion and low string ostinato at the start; braams and taiko drums from the build; full brass and choir pads at the peak; abrupt silence then one final hit. No vocals.",
  "lyrics": "[intro]\n\n[instrumental]\n\n[solo]\n\n[outro]",
  "instrumental": true,
  "audio_duration": 75, "format": "wav", "seed": 9001 }
```
Test `instrumental: true` vs false with tag-only lyrics.

---

## 5. Pacing mapped to sections (fal)

```json
{ "prompt": "Global Metadata: ambient electronic, 100 BPM, A minor, starts distant and opens up wide. Global Emotional Progression: wide establishing feeling in the intro, closer and more personal in the verse, pulling back out at the end. Arrangement: granular pads alone in the intro; soft four-on-the-floor kick and plucked synth enter in the verse; pads swell and kick drops out in the outro. Tape delay throws, very wide stereo field. No vocals.",
  "lyrics": "[intro]\n\n[verse]\n\n[instrumental]\n\n[outro]",
  "duration": 90, "seed": 1203 }
```

---

## 6. Power pop with full caption (Family A tags)

```json
{ "model": "music-3.0",
  "prompt": "Global Metadata: bright power pop / pop rock, 112 BPM, E-flat major. Global Emotional Progression: restless verses lifting into a euphoric, shout-along chorus. Vocal Details: female alto lead, bright and slightly gritty, doubled in the chorus with stacked high harmonies. Arrangement: crunchy rhythm guitars, punchy live drums, driving eighth-note bass; a glockenspiel doubles the hook in the final chorus.",
  "lyrics": "[Verse]\nSummer's on the radio again\nWe're spelling out our names in the sand\n[Pre Chorus]\nAnd the tide won't wait for us\n[Chorus]\nTurn it up, turn it up\nWe were never made to stay small\n[Bridge]\nIf the lights go out we'll sing it louder\n[Chorus]\nTurn it up, turn it up\nWe were never made to stay small\n[Outro]\nNever made to stay small",
  "audio_setting": { "sample_rate": 44100, "bitrate": 256000, "format": "mp3" },
  "output_format": "url" }
```
On fal, convert tags to lowercase `[pre-chorus]` etc. and add `duration`.

---

## 7. Lyrics from a sentence (Family A — WaveSpeed)

```json
{ "prompt": "Upbeat country song about a road trip with an old dog, 120 BPM, warm male vocal, banjo and pedal steel",
  "lyrics_optimizer": true, "is_instrumental": false,
  "sample_rate": 44100, "bitrate": 256000 }
```

---

## 8. Cover / restyle (MiniMax `music-cover`, existing paying users only)

```json
// POST /v1/music_cover_preprocess
{ "model": "music-cover", "audio_url": "https://example.com/temp-track.mp3" }
```
```json
// POST /v1/music_generation
{ "model": "music-cover", "cover_feature_id": "<from step 1>",
  "prompt": "Jazz, smooth, late night lounge, saxophone",
  "lyrics": "<formatted_lyrics from step 1, edited>",
  "audio_setting": { "sample_rate": 44100, "bitrate": 256000, "format": "mp3" },
  "output_format": "url" }
```
