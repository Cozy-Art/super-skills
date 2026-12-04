# minimax-music-v3 — build notes

Human-facing build notes. Not loaded as part of the skill.

**Built:** 2026-12-04 · **Skill version:** 1.0 · **Model:** MiniMax Music 3.0 (`music-3.0`; open weights `MiniMaxAI/MiniMax-Music3`)

---

## Verification

- **Model:** MiniMax Music 3.0 — API Jul 16, 2026; open weights Aug 13, 2026; two route families (MiniMax API schema vs open-weights schema).

## Confirmed against first-party docs
MiniMax API: paid Music/Lyrics APIs closed to new users from Aug 20, 2026, free variants discontinued · model enum · prompt 0–2,000 (1–2,000 instrumental; cover 10–300) · lyrics 1–3,500 (cover 10–1,000) · `is_instrumental`, `lyrics_optimizer` (music-3.0/2.6 only) · 14 structure tags · sample_rate/bitrate/format enums · `url` (24 h) vs `hex`, stream hex-only · 120 RPM / 3 RPM free. fal: prompt and lyrics required, `duration` 1–300 default 60 as upper bound, seed, steps 1–100 default 30, guidance 0–20 default 1.7, safety checker, tags on own line, 44.1 kHz 16-bit WAV, $0.002/s.

## Corrections / additions
- **fal has no instrumental flag** — confirmed; instrumental sections use `[instrumental]` or `[solo]`. And **`lyrics` is required** on fal. — https://fal.ai/models/minimax/music-3/llms.txt
- fal's tag list is exactly nine lowercase tags; Family A tags like `[Build Up]`, `[Break]`, `[Hook]` aren't on it, so earlier drafts' examples 2 and 4 (which used `[Build Up]`/`[Break]` on fal/Empirio) were rewritten with fal's tags. — same
- Free variants are rate-limited at 3 RPM each (per variant). — https://platform.minimax.io/docs/api-reference/music-generation

## Conflicts kept visible
- §3.1 UI-credit obligation when using a host vs self-hosting.
- Base LLM Qwen3.5-8B (blog) vs Qwen3-8B (README/LICENSE).
- CC BY-NC claim (mer.vin) vs the LICENSE file (community license).

## Unverified
- Empirio, ComfyUI, SGLang, Diffusers, MLX, GGUF field details and performance; WaveSpeed/Atlas/GMI specifics; MiniMax per-song price; whether `[Build Up]`-style tags help on open-weights routes; the consumer app's model.

---

Built & Maintained by Jason Cozy @ Visual Horizon Studio • MIT License • Please use responsibly
