# seedream-v5-5 — build notes

Human-facing build notes. Not loaded as part of the skill.

**Built:** 2026-12-03 · **Skill version:** 1.0 · **Model:** Seedream 5.5 / Dola Seedream 5.5 (ByteDance)

---

## Verification

- **Model:** Seedream 5.5 — still-image generation + editing, released 2026-11-09. ModelArk `dola-seedream-5-5-261028`; Runware `bytedance:seedream@5.5`. Not Seedance.

## Confirmed against first-party docs
Still image only, no duration/FPS/motion/camera fields · brief-style prompt structure · ~600 English words guidance (now confirmed first-party: "no more than 300 Chinese characters or 600 English words") · quoted text, "image N" numbering by array order, change-only + keep-list edits, in-prompt exclusions · no negativePrompt field · no request seed (response seed only) · Runware: positivePrompt min 1, width/height 256–16,383 together, 1:16–16:1, referenceImages 1–10, numberResults 1–20, background auto/transparent/opaque, outputFormat JPG/PNG/WEBP (PNG default when transparent), outputQuality 20–99 default 95, outputType, sync/async with 120 s async switch · layer decomposition 2–100 default 30, one reference, rejects width/height and background, layers PNG, may return fewer, each billed · no CFG/steps/reference strength · video handoff pattern.

## Corrections / additions
- The pre-verification draft said Runware was "coming-soon" → **live**, release 2026-11-09. — https://runware.ai/docs/models/bytedance-seedream-5-5.md, schema.json (`x-status: live`)
- The pre-verification draft treated 10,000 chars as unconfirmed → schema `maxLength 10000`. — schema.json
- The pre-verification draft said max ~4.62 MP / "tops out at 2K" → explicit sizes now **921,600–8,294,400 px** (3840×2160 at 16:9, 2880×2880 square); Runware adds a **3K** tier (~8.3 MP, reference-shaped only). — Runware page; https://docs.byteplus.com/docs/en/modelark/seedream-5-5.md
- The pre-verification draft had no first-party API → **BytePlus ModelArk** `POST /api/v3/images/generations`, `dola-seedream-5-5-261028`: `size` tiers 1K/1.5K/2K (default 2K) or pixels; `background` default auto; `output_format` png (default)/jpeg; `watermark` default **true**; `response_format` url (24 h)/b64_json; `optimize_prompt_options.mode` standard only; **`sequential_image_generation` and `stream` not supported**; layer_decomposition + `layer_decomposition_options.max_images` / `text_recognition`. — https://ai.byteplus.com/ark/region:ap-southeast-1/docs/seedream-5-5, https://docs.byteplus.com/docs/en/modelark/image-generation-api.md
- With tier sizing the aspect ratio is **described in the prompt** (BytePlus "recommended method"; Runware "name the orientation in words") — skill rule 5 makes this explicit. — same
- Prompts accepted in 14 extra languages on 5.5. — image-generation-api.md
- References: 5.5 = 10 (5.0 Lite/4.5 = 14); input formats incl. bmp/tiff/gif/heic/heif, 196–36,000,000 px, >14 px sides, ≤30 MB. — same
- Native text-to-RGBA and image-to-RGBA (≤10 refs, no input alpha needed) — 5.5-only. Multi-turn tip: RGB input + `background: opaque`. Decomposition: up to 99 layers; input 512–6000 px PNG/JPEG on ModelArk; OCR regular text only; IPM pre-deduction. — seedream-5-5.md
- Runware pricing updated: $0.02 ≤1.5K (≤2.61 MP), $0.035 2K (2.61–4.63 MP), $0.079 above 2K (≤8.29 MP), $0.008 per reference; ~39 s end to end. (Earlier draft: $0.02 / $0.027.) — Runware page
- Runware multi-reference guidance added: pair numbers with nouns, hand lighting to the setting image, natural relative size, exact-once, array-ordered layouts, mixed shapes → send size. — https://runware.ai/docs/models/bytedance-seedream-5-5/guides/multi-reference-composition

## Unverified
- ModelArk pricing for 5.5 (not in the 5.5 docs); Vercel's $0.035/image is a third-party listing.
- Interactive editing details (5.5 doc defers to the 5.0 Pro guide).
- Lumina launch claims (100-edit demo, 4.53 vs 3.34 small-text score) and Luma practitioner observations — creator/vendor claims.

---

Built & Maintained by Jason Cozy @ Visual Horizon Studio • MIT License • Please use responsibly
