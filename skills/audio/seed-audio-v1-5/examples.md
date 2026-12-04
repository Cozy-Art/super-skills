# Seed Audio 1.5 — Examples

Untested. fal `bytedance/seed-audio-1.5/text-to-audio` unless noted. Every one has quoted speech. A/B the `[2.0s:5.0s]` timestamps against `[0:02–0:05]` on your route.

---

## 1. Simple dialogue

```json
{ "prompt": "[Small kitchen at dawn, a kettle starting to hiss.] Mara (woman, 40s, Scottish accent, tired but warm, slow): \"You're up early. Couldn't sleep either?\" [a mug set down on wood] No background music.",
  "output_format": "wav", "sample_rate": 48000 }
```

---

## 2. Ambience-led scene

```json
{ "prompt": "[Storm over desert salt flats at night. Wind gusting, distant rolling thunder, sand hissing across a car's metal roof.] [0.0s:4.0s] wind builds. [4.5s:7.0s] Ray (man, 60s, gravelly, calm, quiet): \"Here it comes.\" [7.5s] a sharp close thunder crack. [8.0s:14.0s] heavy rain starts on the roof and keeps going." }
```

---

## 3. Action with timed effects

```json
{ "prompt": "[Abandoned warehouse, echoing concrete, a single fluorescent light buzzing.] [0.0s:2.0s] fast footsteps on concrete, getting closer. [2.0s] a metal door slams. [2.5s:4.5s] Jin (young man, 20s, out of breath, urgent): \"They're right behind me. Kill the light.\" [5.0s] a switch clicks and the buzzing stops. [5.5s:9.0s] silence except slow dripping water." }
```

---

## 4. Sound perspective (POV inside a car)

```json
{ "prompt": "[Heard from inside a parked car, windows up. Outside, a busy city street, muffled traffic.] [0.0s:3.0s] muffled traffic, a horn far away. [3.0s] the passenger door opens and street noise becomes loud and clear. [3.5s:6.0s] Dana (woman, 30s, New York accent, brisk, close-mic): \"Drive. Don't ask.\" [6.5s] door slams and the street goes muffled again. [7.0s] engine starts." }
```

---

## 5. Radio jingle — music plus a sung tag (lyrics quoted)

```json
{ "prompt": "[1970s AM radio jingle, warm tape saturation, slight crackle.] [0.0s:3.0s] upbeat brass and organ intro. [3.0s:6.0s] Announcer (man, 50s, smooth radio baritone, smiling): \"Coming up next on K-Nite, the hits that never sleep!\" [6.0s:10.0s] backing singers, bright harmony, sung: \"K-Nite, all night!\" [10.0s] a final brass sting." }
```

---

## 6. Two-voice cast scene

```json
{ "prompt": "Nell uses the first reference voice. Ferris uses the second reference voice. [1950s railway signal box at night, ticking clock, wind against the windows, a distant train approaching.] [0.0s:2.5s] clock ticking, wind. [2.5s:6.5s] Nell (nervous, quick, hushed): \"The 11:40 isn't on the board. It shouldn't be here.\" [7.0s:10.0s] Ferris (older, steady, low): \"Then pull the lever and keep your voice down.\" [10.5s] a heavy lever clunks into place. [11.0s:16.0s] the train passes close and loud, then fades.",
  "audio_urls": ["<nell_reference.wav>", "<ferris_reference.wav>"],
  "output_format": "wav", "sample_rate": 48000, "pitch": 0 }
```

---

## 7. Image-driven scene (no voice refs)

```json
{ "prompt": "Use the image as the scene; match the room and weather shown. Old Man (70s, soft, nostalgic, slow): \"This is where your grandmother taught me to dance.\" [a faint music box melody starts quietly under the line and continues]",
  "image_url": "<scene_still.jpg>" }
```

---

## 8. Video dubbing with a cast voice

```json
// fal: bytedance/seed-audio-1.5/video-dubbing
{ "video_url": "<shot_012.mp4>",
  "prompt": "The speaker uses the first reference voice, tense and low, pausing where the actor pauses: \"I told you not to come back here. Not tonight.\"",
  "audio_urls": ["<detective_reference.wav>"],
  "output_format": "wav", "sample_rate": 48000 }
```

---

## Translation and stems

```json
// fal: …/video-translation
{ "video_url": "<ep1.mp4>", "target_language": "es-MX",
  "glossaries": [{ "source": "Dream Detectives", "target": "Dream Detectives" }] }
```
```json
// fal: …/stem-separation
{ "audio_url": "<mix.wav>",
  "prompt": "Separate each character's dialogue as its own track, plus one sound effects track and one music track." }
```
