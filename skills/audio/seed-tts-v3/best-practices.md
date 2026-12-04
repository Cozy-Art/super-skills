# Seed-TTS 3.0 — Best Practices

Evidence labels: **(doc)** BytePlus docs · **(host)** fal / OpenRouter / Picsart / Poyo / Segmind docs · **(community)** write-ups · **(workflow)** recommended practice.

## 1. ByteDance's tagging rules (doc)

1. Use only listed tags — `[excited]` ✓, `[over the moon]` ✗.
2. Combine emotion and vocal tags to match the content: `[happy] That's a great idea! [laughs] Let's try it tonight.`
3. Tags persist until the next tag — change the tag when the meaning changes.
4. English tags in every language, spelled exactly.
5. Place each tag exactly where its effect should begin.
6. At most one direction per spoken segment; add a new one only when delivery actually changes.
7. Prefer short, atomic tags; vary emotional expression across a passage.
8. No tags for visuals, gestures, camera, environment, object sounds, music, ambience, speaker identity, age, gender, accent or cloning.
9. Don't spell out the sound next to a vocal tag (no "haha" with `[laughs]`).
10. Don't turn existing stage directions into tags or replace words with tags.
11. Leave a segment untagged when nothing supports a delivery choice.
12. Respect the route's tag whitelist (WebSocket: 36).

**Official examples to avoid copying:** ByteDance's own showcase uses `[sobbing]`, `[nervously]`, `[stammers]` — none are in the 82. Use `[sobs]`, `[nervous]`, `[stammering]`.

**Stacking two directions** (`[soft][slow]`) conflicts with rule 6 — test against a single tag. Stacking a vocal event with a direction (`[laughs][excited]`) is an official pattern.

## 2. Patterns that work (doc examples)

| Pattern | Example |
|---|---|
| Short directed line | `[whispering]Don't make a sound. They're right outside the door.` |
| Mid-sentence turn | `I guess you're right. [sighs]It's just... [soft]difficult.` |
| Event + direction | `[laughs][excited]We made it! I knew we could do it.` |
| Mood change | `[sad]I thought we had no chance. [happy]We made the cut.` |
| Dense audiobook direction | tags on most clauses: `[serious]… [thoughtful]… [soft]… [scoffs][angry]… [loud]…` |

## 3. Tags vs instructions

- `voice_settings.instructions` (fal `voice_instruction`, Poyo `style_instructions`) = overall colour for the clip: "Warm and natural", "Slow, hushed storytelling, like reading a ghost story by candlelight." (doc + host)
- Its effect may be subtle (community). Use tags for sharp changes, instructions for the whole take.
- On fal, `voice_instruction` is the only documented control — test whether tags pass through before relying on them (host).

## 4. Writing for film

- Write the performance, not the scene (doc rules ban environment/camera tags). Ambience and SFX go to a separate sound pass (e.g. Seed Audio).
- Punctuation for breath: ellipses, em-dashes, commas, question marks.
- "Camera" closeness = delivery: `[very quiet]`, `[whispering]`, `[soft]`, plus an instruction like "Close-mic, intimate".
- Action: `[panting]`, `[hurried]`, `[gasps]`, `[shouting]`, `[inhales deeply]`.
- Dialects and accents come from `language_code` (e.g. `es-MX`, `zh-CN-x-sichuan`), never from tags.

## 5. Voices and languages

- Pick a voice native to the script language; set `language_code` explicitly (doc: "Specifying a code explicitly is recommended").
- Auto-detect handles mixed-language text, but explicit codes are safer for single-language lines.
- Names and brand terms: `pronunciation_dictionary.tone` replacements (`Quillion/kwill-ee-on` style replacement text), or pinyin corrections for Chinese.

## 6. Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| Tag read aloud or ignored | unlisted/misspelled/non-English tag | exact listed tag |
| Works on HTTP, not live | WebSocket 36-tag subset | swap tag or use HTTP |
| Whole paragraph stays sad | persistence | new direction where mood turns |
| Synthesis fails / wrong accent | voice not trained for language; auto language | native voice + explicit code |
| Clone accent drifts | `prosody_boost` with mismatched `language` | set recording language |
| Subtitles missing/drifting | unsupported language; SSML breaks | check language list; avoid SSML breaks when timing matters |
| Bill higher than expected | tags and CJK (×2) billed | budget per character incl. tags |
| 10K limit | long script | chunk + `session_id` |
| 400 on format | `wav` sent to BytePlus | `pcm` (wrap yourself) or `mp3` |
