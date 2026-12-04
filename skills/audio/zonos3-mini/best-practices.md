# ZONOS3-Mini — Best Practices

Evidence labels: **(doc)** Zyphra repo/docs/model cards · **(community)** third-party testers · **(workflow)** recommended practice.

## 1. Write speakable text

- No stage directions, brackets or tags — they're spoken (doc).
- Punctuation drives phrasing; commas and full stops are free pacing.
- Spell numbers, dates and units as words outside the 9 normalized languages (EN, ZH, JA, KO, DE, ES, FR, IT, PT) (doc).
- Use pause markers for timed beats (0.25 / 0.5 / 1 / 2 s) rather than "…" alone (doc).
- Names and invented words (common in film scripts): wrap IPA in `U+E000 … U+E001`, or use X-SAMPA in Studio (doc).

## 2. Dose controls carefully

- One or two controls at a time, near the published doses (doc). Zyphra: controls "do not guarantee a specific emotion or fully independent changes in pace and projection" — pace can move loudness and pitch; liveliness can move pitch and duration.
- Start at about half the listed dose for strong emotions (scared ×8 is a lot) and step up (workflow).
- Negative doses remove an emotion (doc).
- The edit checkpoint needs roughly ⅔ of base-model doses (doc).
- Confirm keys with `GET /v2/controls`; Studio labels (`pace`, `projection`, `lively`, `age`, `bright`) are not API keys (doc + workflow).

## 3. Scope with spans

- `control_spans` puts a whisper, emphasis or emotion on specific words: `{start, end, controls}` over characters `[start, end)` (doc).
- Only hidden-space controls (mood, emotions, delivery, emphasis) can be span-scoped — not texture/pitch/raw controls (doc).
- Count characters in the exact `text` string, including punctuation and spaces; pause/IPA characters count too (workflow).

## 4. Long lines

- Use `steer_hold` (default 0.35 after a 4 s onset, 1 s ramp) so stacked mood/emotion controls don't drift up in pitch (doc).
- `delivery.tempo`, `delivery.whisper`, raw controls and spans stay constant under the release (doc).
- Split very long narration into paragraphs per request for easier fixes (workflow).

## 5. Cloning

- Clip: 5–15 s of clean, single-speaker speech, no music or reverb, ideally in the target language (doc: "5-10s"; community used 11–13 s). No transcript needed.
- Raw-reference mode gives the most natural likeness; embedding mode is needed for raw controls (texture, pitch, gender, channel) (doc + community).
- `speaker_cfg_scale` > 1 pushes fidelity with a second pass; no recommended range is published — try 1.5 (workflow).
- Cross-language clones are less reliable than same-language (community).
- Get consent for any voice you clone (doc + community).

## 6. Accents and languages

- `accent` + `accent_strength` (demos use 1.5), or `accents_en.*` / `accents_l1.*` controls (doc).
- Scottish and Irish fade in mixes — use alone and raise strength (doc + community).
- Community quality notes: English strong; FR, IT, KO, HI, ES, PT reasonable; Mandarin can sound synthetic; long-form emotion in tonal/pitch-accent languages unproven — test before committing (community).

## 7. Rendering finals

- `stream: false, format: "wav"` for files; fixed `seed` (doc).
- `decoder: "full_mr"` for finals is worth an A/B against the faster default; one tester heard no clear gain (community).
- Keep `speaker_mode` and decoder constant across a project (workflow).
- `start_immediately: true` (or `silence_prefill_frames: 0`) for tight cuts (doc).

## 8. Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| Voice climbs higher over a long line | stacked hidden controls | `steer_hold` < 1, fewer controls |
| Whisper turns to noise | `delivery.whisper` ×4 | ×2 |
| Words dropped | disfluent > +8 | ≤ +8 |
| Tempo collapses | `delivery.tempo` −4 | stay within −2..+2 |
| 400 on texture/pitch | raw control in reference mode | `speaker_mode: "embedding"` |
| Tags read aloud | tags unsupported | remove; use controls |
| 422 on `/v1/audio/speech` | `speed` sent | use `delivery.tempo` or `speaking_rate` bucket |
| 404 on `/v2/controls` | no steer bundle loaded | start server with `--steer-bundle` |
| Accent fades | Scottish/Irish in a mix | alone, higher strength |
| Garbled Japanese on Windows CLI | CP932 encoding | send UTF-8 |
| Mispronounced name | normalizer/lexicon | IPA group or X-SAMPA |
| One wrong word in a good take | — | `/v2/edit` with a span |
