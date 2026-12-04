# minimax-h3-image — build notes

Human-facing build notes. Not loaded as part of the skill.

**Built:** 2026-12-03 · **Skill version:** 1.0 · **Model:** MiniMax H3-Image (MiniMax)

---

## Verification

- **Model:** MiniMax H3-Image — open-weight 33.1B still-image generation + editing model, released 2026-11-10. Hosted `MiniMax-H3-Image` / `MiniMax-H3-Image-Highspeed` on `/v1/images/generations` and `/v1/images/edits`; `H3-Image-Context-IR` enhancement endpoint; local SGLang server. Distinct from the `minimax-h3` video skill.

## Confirmed against first-party docs
Still-image only, not the H3 video model · 32,000-char prompt, ~4,096 tokens read with enhancement off · `disable_prompt_enhanced` default false and its required-canvas rule · `n` 1–10 · explicit size 655,360–20,000,000 px, 1:3–3:1, never rounded, can't combine with aspect_ratio/area · aspect X:Y integers 1–300 · area 1K/2K/4K default 4K, 2K 16:9 = 2720×1536 · output_format default jpeg (API spec), compression 95, response_format url/b64_json, stream url-only · b64 caps 20 MP PNG / 80 MP JPEG-WebP · edits 1–16 refs, JPG/PNG/WEBP/HEIC/HEIF, 64 MiB, 128–8,192 px, 4:1, 64 MiB body, URL/base64/mm_file:// · upload order → Picture N · edits always enhanced · 600 s timeout, no auto-retry, per-image errors · local: 4,096-token truncation, size required, seed, generator_device cpu, steps 6 / guidance 1 else 400, negative rejected, b64_json, min_generation_area · no hosted seed · 33.1B DiT, 6 steps no CFG, ~16 MP best, 68.65 GB / ~66.7 GB encoder / 17.9 GB PE / ~135 GB / ~204 GB · official edit-writing guide (three stages, one paragraph, Subject tags, full-preservation sentence, relighting = change) · prompting tips (task before style, quote every word, "2 rows and 3 columns") · release Nov 10 · image-01 migration fields · H3 video first_frame shape.

## Corrections / additions
- The pre-verification draft omitted **H3-Image-Context-IR** (`POST /v1/h3_image_context_ir`): enhancement only, standard model only (Highspeed → 400); `revised_prompt` reusable for text-to-image with enhancement off without re-billing, but not for edits. — https://platform.minimax.io/docs/api-reference/image-generation-h3-context-ir.md
- The pre-verification draft had no pricing → token prices: Standard $2.30 text in / $1.50 image in / $3.80 image out per M; Highspeed $2.30 / $3.00 / $7.60; example T2I 1K ≈ $0.022, 2K ≈ $0.023, 4K ≈ $0.069 (limited-time 50% off); enhancement tokens billed as text input. — https://platform.minimax.io/docs/guides/pricing-paygo.md
- Edits: **`mask` returns 400**; multipart uses `image` / `image[]`, one file per field; data-URI format must be lowercase; `mm_file://` uploads use `purpose: image_generation_input`. — https://platform.minimax.io/docs/api-reference/image-generation-h3-edits
- Added streaming event names, 15 s keepalive, 402/429 sub-codes (1008, 2053, 2067, 2068, 1002, 2056), only successful images billed. — generations + edits refs
- Added edit-guide rules beyond the pre-verification draft: `@Picture 1` alias, cite each image of one identity separately, property-only donors, no Subject for added-only text, don't invent hex for colour transfer, full text line per text edit, explicit canvas wins. — https://github.com/MiniMax-AI/MiniMax-H3-Image/blob/main/skills/h3-image-prompt-writing/references/edit-en.txt
- Model card specifics added: 50 layers, hidden 5376, 56 heads, 24-ch VAE, 32×32 px per token, effective range ~4–20 MP, 21:9 16 MP = 6272×2688. — https://huggingface.co/MiniMaxAI/MiniMax-H3-Image
- Highspeed is API-only (weights published for standard only) — third-party (llmreference) consistent with first-party Context-IR restriction.

## Conflicts kept visible
- Default output format: README says PNG; current API references say JPEG. Skill tells users to always set `output_format`.

## Unverified
- 2K/4K size table rows other than 1:1, 2K 16:9 and the README/model-card 16 MP sizes — the H3 image guide URL currently serves older image-01 content. Marked † in parameters.md.
- Latency: "4096×4096 in under ten seconds" (MiniMax blog, from secondary sources; unverified — blog fetch failed) and 10.3 s / 16.0 s P50 (third-party citing MiniMax's chart).
- Third-party review observations (large vs small text, motion and split-scene failures) and "48 GB VRAM" — not universal.

---

Built & Maintained by Jason Cozy @ Visual Horizon Studio • MIT License • Please use responsibly
