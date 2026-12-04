# ideogram-v4-5 — build notes

Human-facing build notes. Not loaded as part of the skill.

**Built:** 2026-12-03 · **Skill version:** 1.0 · **Model:** Ideogram 4.5 (Ideogram)

---

## Verification

- **Model:** Ideogram 4.5 — hosted image generation + reference editing, native 1K/2K. v2 endpoints `generate/ideogram-4-5`, `precise-edit/ideogram-4-5`, `remix/ideogram-4-5`, `replace-background/ideogram-4-5`. Superseded as newest by Ideogram 4.6 (separate skill).

## Confirmed against first-party docs
10,000-char prompt limit (app + all API endpoints) · `magic_prompt` auto/on/off with `off` still converting to structured form, valid JSON skipping it unless `on` · Generate: ≤5 images (first edited), 25 MB, JPEG/PNG/WEBP; mask black = edit / white = keep, same dims, both colours, ≤3 other images, no `size` · size `auto`/`source`/exact; `source` rejected text-only; custom = multiples of 32, ≥256, ≤4,194,304 px, ≤6:1; `auto` with sources bills as 2K · quality very_low/low/medium/high, `high` default text-only, `medium` with sources, `very_low` needs sources · seed 0–2,147,483,647 · num_images 1–8 · background auto/transparent/opaque · dry_run / async / webhook · JSON schema (required keys, `[y_min,x_min,y_max,x_max]` 0–1000, palettes 16/5, photo XOR art_style, paste without fences, truncation of last elements) · no Midjourney flags or weights · no 4.x negative-prompt field · 3.0-only style presets/style refs/palette/negative · app ratio Auto, 1K/2K after fixed ratio, 3:1 and 1:3 2K-only, Size menu with references, Auto = 4 images · Precise Edit field list, mask = one reference slot, pixel-based context_window, ≥256/≤4.19 MP/1:6–6:1 · regular Edit redraws the frame vs Precise Edit preserves (ComfyUI) · `final_prompt` reproduction recipe · 1–5 references, face from a few angles · Characters = 3.0 Character · close-up vs full-body detail pull (boots/jeans example).

## Corrections / additions
- Precise Edit `context_window` default is **`auto`**, not `none`. — https://developer.ideogram.ai/v2/api-reference/images/precise-edit/ideogram-4-5
- The pre-verification draft flagged an unresolved output-size caveat → resolved: whole-image edits (`none`, or `auto` without mask, or mask >4.19 MP) are capped at 4,194,304 px and "a larger image comes back scaled down" (8192² → 2048²); with a region the output keeps full width/height. Source limit 50 MB and 67,108,864 px. — same page
- Precise Edit price depends only on `quality`; size and context_window don't change it. — same page
- The pre-verification draft omitted two 4.5 endpoints → added **Remix** (`image_weight` 1–100, server-chosen when omitted, invalid with a different-aspect `size`; `size` default `source`; ≤4 refs; prompt always an edit instruction, no magic_prompt) and **Replace Background** (image + background_reference, async only, keeps source people and aspect ratio, drops people from the reference, no prompt). — https://developer.ideogram.ai/v2/api-reference/images/remix/ideogram-4-5.md, .../replace-background/ideogram-4-5.md
- App quality default "Low on free plans" → **Low on pay-as-you-go / weekly credits**, High on paid plans. — https://docs.ideogram.ai/create/image-settings
- The pre-verification draft had no prices → added official 4.5 prices: Low $0.03, Medium $0.06, High $0.10 text-only / $0.22 with references and Precise Edit, Very low $0.008 (references only). — https://ideogram.ai/models/4.5/
- With source images, every `magic_prompt` mode converts the instruction into a structured edit prompt (the pre-verification draft only noted the app hides the toggle). — Generate API ref
- Magic Prompt "hides on 4.6 and disappears on 4.5" with references; app reference files ≤25 MB; Library `@` search ≤50 results; blocking error when a mentioned image isn't used by the model. — https://docs.ideogram.ai/create/reference-images
- ComfyUI specifics added: T2I quality default `medium` (no very_low), Edit custom width/height 256–4608 step 32, inputs above ~4 MP downscaled before upload, `@Image1` syntax. — https://docs.comfy.org/tutorials/partner-nodes/ideogram/ideogram-4-5
- Vendor claims recorded as claims: 4.5 "keeps artifacts from building up as you edit" and returns edited crops that stitch back into large originals (24.2 MP example). — ideogram.ai/models/4.5
- Webhooks are Ed25519-signed (JWKS URL); poll `GET /v2/generations/{id}`. — Generate API ref

## Conflicts kept visible
- **Billing by resolution:** API page says ≤1024² bills as 1K, larger as 2K, `auto` as 2K; the model page says price "does not change with … the output resolution". Skill tells users to `dry_run`.
- **Transparency:** an older indexed transparency page said 4.5 has no transparency setting; current settings page and API expose `background`. Followed current docs.

## Unverified
- Launch date 2026-09-30 (from Ideogram's X post via secondary sources; model page gives no date).
- Full text-only preset size list (API page shows only examples 1024x1024, 2048x2048, 1440x2880) and the panoramic ratio list 2:1, 12:5, 22:9, 23:9, 8:3 — marked in parameters.md.
- Remix `quality` enum and `num_images` max; Replace Background `num_images` default/max — not documented.
- Runware pose-control via OpenPose skeleton — host pattern; native support not stated.
- Fuser creator tests (31/31 text lines, ~96% identical pixels, quality-tier composition change, residual letter strokes) — small provider-run tests, labelled (creator).

---

Built & Maintained by Jason Cozy @ Visual Horizon Studio • MIT License • Please use responsibly
