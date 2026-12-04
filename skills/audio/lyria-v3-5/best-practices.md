# Lyria 3.5 — Best Practices

Evidence labels: **(official)** Google docs/blogs · **(host)** fal, Replicate, Cloudflare, Picsart · **(workflow)** recommended, untested.

## 1. Google's formula and tips

- **[Genre and style] + [Mood] + [Instrumentation] + [Tempo and rhythm] + [Vocal style & language] + [Lyrics]** (official, Lyria 3 Pro guide).
- 3.5 docs: name instruments, BPM, key, mood and structure; use section tags; separate lyrics from directions; match the prompt language to the lyrics; iterate with Clip first; be specific (official).
- Simple tracks: 1–3 sentences. Timestamped cues: 6–10 lines (official examples).
- Lyria rewrites prompts internally and fills gaps — leave fewer gaps for more control (official).

## 2. Timing

- Range form from the 3.5 docs: `[0:00 - 0:10] Intro: …` (official). Lyria 3 Pro's single-point `[00:00]` lines likely still work; prefer ranges.
- Length: "a 2-minute track" plus a final timestamp line (host).
- Describe when instruments enter and leave (official).
- Scoring video: cut first, then write timestamps against scene changes — Google's own Veo → Lyria workflow (official). Not frame-accurate; trim in the edit.

## 3. Vocals and lyrics

- Describe gender, range, timbre and delivery: "commanding baritone", "clear high soprano", "gravelly", "breathy", "rapping"; how vocals change over time; where backing vocals go (official).
- Duets work, including two languages (official).
- Either give a theme ("lyrics about strangers on a night train") or your own lyrics under tags (official).
- No voice selection or cloning; named-artist voices and known lyrics are blocked (official).

## 4. Instrumentals

- Literal phrase: "Instrumental only, no vocals." (official). State what you want — there's no negative prompt.

## 5. Failure modes

| Failure | Fix |
|---|---|
| Vocals on an instrumental | the exact phrase "Instrumental only, no vocals." |
| Blocked though harmless | remove names, famous titles, quoted lyrics |
| Wrong length | explicit length + final timestamp |
| Different song each run | expected; lock a sound bible; Replicate `seed` for closer repeats |
| Lyrics in wrong language | write the whole prompt in that language |
| One section wrong | regenerate (API is single-turn) or use Flow Music |
| Lyrics part missing when parsing | iterate all response parts |
| Picsart gives Lyria 3 Pro | pass `model: lyria-3.5` |
