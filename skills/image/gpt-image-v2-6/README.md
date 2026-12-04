# gpt-image-v2-6 — build notes

Human-facing build notes. Not loaded as part of the skill.

**Built:** 2026-12-03 · **Skill version:** 1.0 · **Model:** GPT-Image 2.6 — Flare and Sunburst (OpenAI)

---

## Verification

- **Models:** `gpt-image-2.6-flare` (fast) and `gpt-image-2.6-sunburst` (detail, precise edits). Images API generations + edits; Responses image tool. Sits beside the existing `gpt-image-v2` skill.

## Confirmed against first-party docs
Two models and their positioning · 32,000-char prompt, no separate token limit · no required template · quality auto/low/medium/high/xhigh/max · complexity low/medium/high, default high on both, no separate fee, lower for targeted edits · background auto/opaque/transparent · output_format png/jpeg/webp/svg/gif, default png · output_compression 0–100 default 100, JPEG/WebP only · n 1–10 · stream, partial_images 0–3 · moderation auto/low · safety_identifier ≤128 replacing `user` · edits up to 16 images, `image_url`/`file_id`, multipart `image[]` · markup transparent PNG, first image only, not with mask · omit input_fidelity · reasoning.summary unsupported · SVG n=1, no stream/partials/compression, base64 → XML, svg model selection access-dependent · GIF frame_count 2–16 default 9, frame_duration_ms min 20 default 200 rounded to 10, 9×200 = 1.8 s, no stream/partials/masks/compression · no seed, CFG, sampler, negative prompt, aspect field · b64_json only (url unsupported) · Responses action auto/generate/edit, previous_response_id · Sunburst token prices $5 / $8 / $30 · 1536x864 example · ×16 and 1:3–3:1 custom sizes · migration steps · drop style/response_format/user/input_fidelity · composite to keep pixels identical.

## Corrections / additions
- The pre-verification draft's size ceiling was a token-calculator inference → the 2.6 generation guide states custom sizes: multiples of 16, 1:3–3:1, **no edge above 3,840 px, total 655,360–8,294,400 px**; "experimental above 2560x1440" applies to 2.5 only. — https://developers.openai.com/api/docs/guides/image-generation?model=gpt-image-2.6
- GIF frame duration: guide gives **20–2,000 ms**; the API reference's 655,350 ms is the encoded-delay cap (the pre-verification draft left this endpoint-dependent). — same; https://developers.openai.com/api/reference/resources/images/methods/generate
- **SVG is generation-only** per the 2.6 guide ("the image edit endpoint doesn't support SVG"); the edit API reference lists SVG. Skill follows the model guide and flags it.
- Markup limits added: first image and annotation layer each ≤16,777,216 px; annotation file ≤50 MB. — generation guide
- Flare pricing added: identical token rates to Sunburst ($5 text in / $1.25 cached, $8 image in / $2 cached, $30 image out). — https://developers.openai.com/api/docs/models/gpt-image-2.6-flare
- Cost and latency notes: partial images add 100 output tokens each; calculator example 824 tokens ≈ $0.02472; complex prompts up to ~2 minutes; organization verification may be required. — generation guide

## Conflicts kept visible
- The Images API reference still names custom sizes, `xhigh`/`max` and markup only for 2.5 models; the 2.6 prompting and generation guides confirm them for 2.6. Skill follows the 2.6 guides.
- SVG on edits: guide says no, API reference says yes.

## Unverified
- Exact GIF total pixel budget and per-frame maximum (not published).
- Whether GIF frames are bound by the 655,360-px minimum (the official example uses 512x512, so frames evidently are not).
- OpenAI's "50% faster" and Sunburst edit-consistency claims (announcement; vendor claim).

---

Built & Maintained by Jason Cozy @ Visual Horizon Studio • MIT License • Please use responsibly
