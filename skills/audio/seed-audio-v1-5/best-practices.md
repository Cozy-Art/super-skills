# Seed Audio 1.5 — Best Practices

Evidence labels: **(official)** ByteDance blog or a host's own docs · **(community)** hands-on reports · **(workflow)** recommended, untested.

## 1. Script conventions (fal examples, Segmind, guides)

- One bracketed **scene line**: place, era, mood, constant bed. `[Late-night radio booth, rain on the window, a low hum of equipment.]`
- **Speakers**: `Name (age, accent, emotion, pace) : "exact words."` Every word in quotes, complete (official).
- **Sound cues** in brackets between lines: `[a chair creaks]`.
- **Music** as a cue with where it starts and stops.
- **Exclusions** in plain words: "No background music." (fal's own example style).
- Sound perspective and space in prose: "close-mic", "from the next room", "over a phone line", "tiled bathroom reverb" (workflow).

## 2. Timing

- 1.5 extends timestamp control to SFX, ambience and music as well as dialogue (official).
- Syntax: Segmind documents `[start s:end s]`, e.g. `[2.0s:5.0s]` (official). Morphic's guide uses `[0:00–0:03]`; one tester used unbracketed `0:00-0:02 footsteps` successfully. A/B on your route.
- Timestamps beat loose descriptions for hits that must sync (community). Leave beds untimed.
- Keep cues in order and spaced; drift appears on crowded timelines (official limitation).
- Drafting the cue sheet with an LLM from the shot list improved alignment (community).

## 3. Voices

- Clone by reference clips, 10–30 s of clean speech per character (workflow; limits 2–30 s).
- State the mapping once, in input order (official).
- Keep `pitch` at 0 on cloned voices (Segmind tip). Adjust pace in the text before touching `speed`.
- Low-resource languages and accents are a known weakness — use a native reference and native review (official limitation).
- No preset voice list in 1.5; without references, the voice comes from the prose description.

## 4. Music and songs under the speech rule

- API routes refuse prompts with no quoted speech (official on Segmind and BytePlus). For a score bed, add at least one short line; for a song, put the lyrics in quotes as sung lines.
- No structure tags or BPM parameter — describe sections with timestamps: `[0.0s:8.0s] solo piano intro… [8.0s:20.0s] strings enter`.

## 5. Settings

| Need | Settings |
|---|---|
| Edit-ready finals | `wav`, 48,000 Hz (Segmind tip) |
| Cheap drafts | `mp3`, default rate; on WaveSpeed set `duration` tight (billed on requested) |
| Dubbing / translation / stems | leave speed/volume/pitch at defaults |

## 6. Failure modes

| Failure | Fix |
|---|---|
| Refused / 422 "not fully specified" | quote every line; add lyrics or a spoken intro to music |
| Parts of a long job ignored | split into scenes; fewer simultaneous constraints |
| Cues land late/early | space cues, keep order, try the other timestamp syntax |
| Image + voices rejected | choose one: image or audio references |
| Stems leak | ask for fewer, broader tracks; clean in edit |
| Weak accent | native reference clip |
| Dub doesn't match lips | expected (no lip resync); re-time or regenerate video lip-sync from the dub |
| Voice drifts between scenes | same clips, same order, same prose voice tags every call |
