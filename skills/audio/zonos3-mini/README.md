# zonos3-mini — build notes

Human-facing build notes. Not loaded as part of the skill.

**Built:** 2026-12-04 · **Skill version:** 1.0 · **Model:** ZONOS3-Mini (Zyphra)

---

## Verification

- **Model:** ZONOS3-Mini — open-weight (Apache 2.0) TTS + zero-shot voice cloning, released 2026-11-09. Native MLX / CUDA / ggml / WebGPU servers; Transformers ports; Zyphra Cloud.
- Verification focused on open questions left by earlier drafts.

## Confirmed against first-party docs
Architecture and specs (800M/~100M active, ZAC-1 15 Hz, MECT-B2 192-d, 44.1 kHz mono, 43 languages, ~10 min context) · license · release date · routes and feature matrix · no inline tags; tag CFG removed (422) · private-use pause/start/IPA characters · `/v2/generate` field list and defaults · `speaker_mode` behaviour (raw controls need embedding, else 400) · `steer_hold` 0.35 / onset 4 / ramp 1 · recommended doses (angry/happy 2–3, sad 4–6, serene 4, scared 8, confused 2, whisper ×2/×4, tempo −2..+2, conversational ±4, expressive ±16, disfluent ≤8, texture ~×4, clean −2..+4, gender ±2, emphasis 4.5) · `/v1/audio/speech` rejects `speed` and `voice`+`speaker_*` · errors 422/400/404/403 · `/v2/controls` 404 without steer bundle · edit endpoints · HF port limitations · fal hosts only ZONOS2/v0.1.

## Corrections / additions
- **`control_spans` item shape resolved:** `{start: int≥0, end: int≥0, controls: {name: number}}`, characters `[start, end)` of `text`, `additionalProperties: false`. — https://raw.githubusercontent.com/Zyphra/ZONOS3-Mini/main/servers/api/openapi.yaml
- **Control keys resolved** (earlier drafts marked most with †): `delivery.conversational`, `delivery.whisper`, `delivery.loud`, `delivery.tempo`, `delivery.pitch`, `expressive.expressive`, `texture.deep/shrill/husky/raspy/soft/authoritative`, `emotions.sad`, `emotions.serene`, `emotions.scared`, `emphasis_nv_nodur.emphasis`, `mood.*` (7). Still unpublished: set names for pitch_range, gender, channel clean, disfluent, and the angry/happy/confused emotion keys. — https://raw.githubusercontent.com/Zyphra/ZONOS3-Mini/main/docs/guide.md
- An earlier draft example used `mood.tempo` for slowing a narrator; `delivery.tempo` is the documented −2..+2 control — examples use it.
- `steer_hold` detail added: `delivery.tempo`, `delivery.whisper`, raw directions and `control_spans` stay constant under the release; <1 needs a `steer_release` block (else 400); `controls_cfg_scale` ≠1 only in embedding mode. — guide.md
- `speaker_mode` enum confirmed `embedding | reference | null` (default null); `accent` has no enum — valid values from `GET /v2/capabilities`. — openapi.yaml
- No text maxLength on generate/speech/edit; `PhonemizeRequest.text` ≤5,000. `silence_prefill_frames` >30 → 400. — openapi.yaml, api.md
- Zyphra Cloud confirmed as an official hosted route by the HF model card; Free.ai found as a third-party host. — https://huggingface.co/Zyphra/ZONOS3-Mini

## Unverified
- Zyphra Cloud endpoint, fields, price ($10 / 1M UTF-8 bytes) and limits (1 concurrent, 100/day) — single community source.
- Mac hardware minimums; MPS support on the HF port.
- Recommended `speaker_cfg_scale` range.
- Studio label → API key mapping (`pace`, `projection`, `lively`, `age`, `bright`).

---

Built & Maintained by Jason Cozy @ Visual Horizon Studio • MIT License • Please use responsibly
