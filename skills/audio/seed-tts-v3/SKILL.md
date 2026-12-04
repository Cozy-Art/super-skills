---
name: seed-tts-3-prompts
description: Write tagged scripts and API requests for ByteDance Seed-TTS 3.0 (Seed Speech TTS 3.0, Doubao speech synthesis; BytePlus model dola-seed-tts-3.0, fal bytedance/seed-tts/v3, OpenRouter bytedance-seed/seed-tts-3-0), released Nov 2026 — text-to-speech in 100+ languages directed by 82 inline English Audio Tags such as [whispering], [sarcastic] and [sighs], with cross-lingual voice cloning, word-level timestamps and session context. Use whenever a user mentions Seed-TTS 3.0, Seed TTS 3, Seed Speech, Doubao TTS, dola-seed-tts, uranus_bigtts voices, or wants performed dialogue lines, narration, audiobook chapters, multilingual voice-over, emotional delivery and non-verbal sounds, cloned voices or subtitle timings from ByteDance. Also use when migrating Seed Speech TTS 2.0 scripts, which have no tags. Not Seed Audio (dialogue+SFX+music). Do not guess tags or parameters — only the 82 listed tags are valid, the WebSocket API accepts only 36, and hosts rename fields.
---

# Seed-TTS 3.0 — Speech Generation Skill

Seed-TTS 3.0 is ByteDance's third-generation **text-to-speech** model (API-only, no weights). **The script is the prompt**: you direct emotion, delivery and non-verbal sounds with **82 fixed English Audio Tags** in square brackets, placed inline. It speaks 100+ languages (plus Chinese dialect codes), clones voices cross-lingually from 10–60 s of audio, and can return word timestamps. Speech only — no music, ambience or SFX beyond vocal sounds (use Seed Audio for those).

## The Rules That Override Everything

1. **Only the 82 listed tags, spelled exactly, in English** — even inside Spanish, Chinese or Japanese text. Invented tags (`[over the moon]`, `[sobbing]`, `[nervously]`) "may not work" and can be read aloud.
2. **Tags persist** until the next tag: "Audio tags remain in effect for the following text until a new tag appears." Change the tag where the mood turns.
3. **Place each tag exactly where its effect should begin.** Directions go right before the words they direct; vocal tags go where the sound happens.
4. **At most one direction per spoken segment.** Add a new one only when the delivery actually changes.
5. **Tags add to the text; they don't replace it.** Don't write "haha" next to `[laughs]`; don't tag camera, gestures, environment, music, object sounds, speaker age/gender/accent.
6. **Route decides the tag set:** HTTP = all 82; **WebSocket = 36 only**; fal documents no tags (use `voice_instruction`).
7. **Native voice + explicit `language_code`.** Voices may fail outside their trained languages.

## The 82 Audio Tags

**Emotion (31)** — colour the words that follow:
`[happy] [excited] [bored] [sad] [distressed] [angry] [nervous] [fearful] [panicked] [surprised] [disgusted] [curious] [puzzled] [confident] [serious] [commanding] [pleading] [reassuring] [sarcastic] [laughing] [crying] [disappointed] [hopeless] [desperate] [frustrated] [worried] [embarrassed] [guilty] [thoughtful] [sympathetic] [indifferent]`

**Delivery (23)** — pitch, volume, rate, rhythm of the words that follow:
`[very low pitch] [low pitch] [high pitch] [very high pitch] [very slow] [slow] [fast] [very fast] [very quiet] [quiet] [loud] [very loud] [hurried] [stammering] [whispering] [soft] [shouting] [muttering] [weak] [tired] [in pain] [panting] [trembling]`

**Vocal (28)** — a non-verbal sound inserted at that spot:
`[laughs] [chuckles] [giggles] [whimpers] [cries] [sobs] [wails] [screams] [scoffs] [inhales] [inhales deeply] [gasps] [exhales] [exhales sharply] [sighs] [pants] [wheezing] [clears throat] [coughs] [grunts] [groans] [sniffs] [sneezes] [smacks lips] [clicks tongue] [yawns] [laughing hysterically] [swallows]`

**Pairs that differ:** `[laughing]` = words spoken while laughing; `[laughs]` = a laugh at that spot. Likewise `[crying]` vs `[cries]`/`[sobs]`, `[panting]` (delivery) vs `[pants]` (event).

**WebSocket subset (36):** `[happy] [excited] [sad] [angry] [nervous] [fearful] [panicked] [surprised] [disgusted] [desperate] [frustrated] [sarcastic] [stammering] [whispering] [shouting] [muttering] [tired] [crying] [trembling] [laughs] [chuckles] [giggles] [sobs] [scoffs] [inhales deeply] [gasps] [exhales sharply] [sighs] [pants] [wheezing] [clears throat] [coughs] [groans] [sniffs] [sneezes] [yawns]` — no pitch/speed/volume tags, no `[soft]`, `[serious]`, `[thoughtful]`, `[curious]`, `[reassuring]`.

## Writing the Script

```text
[whispering]Don't make a sound. They're right outside the door.
I guess you're right. [sighs]It's just... [soft]difficult.
[laughs][excited]We made it! I knew we could do it.
[sad]I thought we had no chance this time. [happy]We just got the news—we made the cut.
```
- Write the **performance**, not the scene. Ambience and SFX belong to a separate sound pass.
- Punctuation does breath and rhythm: ellipses, em-dashes, commas, question marks.
- Pair a direction with a matching vocal event at turning points: `[in pain]… [groans] … [panting]…`.
- Leave segments untagged when nothing calls for a delivery choice; vary emotion across a passage.
- Free-text `voice_settings.instructions` (e.g. `["Hushed late-night radio narrator"]`) sets whole-clip colour; its effect can be subtle — use tags for sharp turns.
- ByteDance publishes a text-enhancement prompt and agent skill (**`seedtts30-pe`**) on its "Using Audio Tags Effectively" page that turns plain scripts into tagged ones — a good cross-check.

## Output Format (for each line or chunk)

1. **Script** — in a code block, the exact tagged text.
2. **Request** — JSON for the chosen route (BytePlus HTTP by default): voice, `language_code`, `voice_settings`, `session_id`, `enable_subtitle`, output format.
3. **Notes** — one line: route-specific caveats (WebSocket subset, fal tags untested, clone slot fee).

## Things That Will Break the Request

- More than 10,000 characters (tags and spaces count; Han characters bill ×2 on hosts) → split by paragraph and chain with `session_id`.
- Both `text` and `ssml`.
- `format: "wav"` on BytePlus direct (enum is `mp3`, `pcm`, `ogg_opus`; wav exists only on some hosts).
- `bit_rate` other than 64000/160000; mp3 at 8000 Hz only takes 64000.
- `speed`/`volume` outside 0.5–2.0; `pitch` outside −12…+12.
- A v2 voice ID with `dola-seed-tts-3.0`, or a voice not enabled for the account.
- Tags outside the 36 on WebSocket; misspelled or non-English tags anywhere.
- Expecting a seed (none), a duration field (length follows text and speed), timecodes in text, or multi-speaker input in one request.
- Running a voice clone without approval — the **first synthesis with a clone incurs a voice-slot fee**.

## Iteration Workflow

1. Cast: pick a native-language preset voice per character (or clone 10–60 s of clean audio; preview `demo_audio` first).
2. Write plain lines, then tag: one direction per segment, vocal events where they happen.
3. Render one line per request with an explicit `language_code`; listen; change one tag at a time.
4. For dialogue and long narration, reuse a `session_id` UUID across sequential requests.
5. `enable_subtitle: true` for word timings (lip-sync, captions); check the language is supported.
6. Store per line: voice id, script, settings, session id, audio, alignment JSON. There's no seed — keep the approved file.

## Reference Files

- **[parameters.md](parameters.md)** — BytePlus HTTP schema and response events, cloning endpoint, every host's field names and price, voice ID format and examples, languages, limits.
- **[best-practices.md](best-practices.md)** — ByteDance's tagging rules, structure patterns, instructions vs tags, film-writing technique, failure-mode table.
- **[continuity-and-references.md](continuity-and-references.md)** — voices and cloning, session_id, multi-speaker scenes, long-form chunking, timestamps for lip-sync, migration from TTS 2.0.
- **[examples.md](examples.md)** — 8 requests: hero intro, narrator, chase, intimate whisper, noir on fal, two-character scene, cross-lingual clone, emotional-arc monologue.
