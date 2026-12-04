# MiniMax Music 3.0 — Best Practices

Evidence labels: **(official)** MiniMax docs/blog/HF card or a host's own docs · **(community)** reports · **(workflow)** recommended, untested.

## 1. Caption craft

- Three labeled sections: Global Metadata, Vocal Details, Arrangement (official).
- Lead with genre/subgenre, BPM, key and scale; then the emotional arc; then concrete instruments and production terms — "side-chained synths, club bass, hall reverb" (official phrasing).
- Describe instruments by when they enter and leave per section (official "instrument lifecycle").
- "Keep tags as the only structural instructions" — no form commands in prose (official, Comfy docs).
- A short sentence also works; MiniMax's `music-caption-rewriter` skill (`npx skills add MiniMax-AI/MiniMax-Music3 --skill music-caption-rewriter`) expands it (official).
- MiniMax warns tempo, key and structure may be missed (official caveat).

## 2. Lyrics

- Tags on their own lines; text on a tag line is dropped on fal (official).
- Use the route's tag dialect (Family A: `[Pre Chorus]`, `[Inst]`, `[Build Up]`, `[Break]`, `[Hook]`; Family B: `[pre-chorus]`, `[instrumental]`, `[solo]`). Lowercase is fine on open-weights routes.
- Blank line = pause on MiniMax-family hosts (official, host).
- Keep lines singable — short, regular syllable counts (workflow).

## 3. Instrumentals and film cues

- Family A: `is_instrumental: true`, caption only.
- Family B: tag-only lyrics, e.g. `[intro]\n\n[instrumental]\n\n[outro]`; say "no vocals" in the caption.
- Map shot rhythm to sections: intro for establishing, build for tension, break for a hard cut (workflow).
- Put the scene in an "Application Scenarios & Imagery" line (workflow).
- Set `duration` a few seconds over the cue and trim — it's a ceiling (official).

## 4. Genre notes

- Electronic and pop praised; dense rock/metal and older acoustic styles reported "muddy" (community). Name fewer simultaneous layers and space ("wide stereo guitars, tight kick").
- Languages: demos in English, Mandarin, Cantonese, some French; no official list (official demo; others community).

## 5. Failure modes

| Problem | Fix |
|---|---|
| Tempo/key/structure drift | state BPM/key once in Global Metadata; simpler section plan; re-roll seed |
| Muddy dense mix | fewer layers; name separation and space |
| Ends before `duration` | expected; add sections or lyrics |
| Empirio returned instrumental | `instrumental` defaults true — set false |
| Lines missing | move text off the tag line |
| fal 422 without lyrics | `lyrics` is required — send tag-only lyrics |
| Local VRAM errors | INT8 model, `tiled_decode`, Diffusers offload/streaming |
