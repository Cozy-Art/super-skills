# ideogram-v4-6 — build notes

Human-facing build notes. Not loaded as part of the skill.

**Built:** 2026-12-03 · **Skill version:** 1.0 · **Model:** Ideogram 4.6 (Ideogram)

---

## Verification

- **Model:** Ideogram 4.6 — hosted image generation + reference editing, **native 2K/4K**, released 2026-11-19. v2 endpoints `generate/ideogram-4-6`, `precise-edit/ideogram-4-6`, `remix/ideogram-4-6`. See the ideogram-v4-5 skill for 4.5. Most of this skill was researched directly from first-party docs.

## Confirmed against first-party docs
Native 4K; 16,777,216-pixel generation limit with sides up to 8,192 px (not a 4,096 edge cap) · Medium is the new default quality · Very low works text-only and edits, capped at 2K · an 8K source keeps its canvas through a local edit context while whole-image editing downscales it · High 4K text-only generation $0.20 vs $0.60 for editing · reducing the edit context doesn't reduce the source-size-based Precise Edit price · launch date Nov 19 · shared JSON prompt format with 4.0/4.5.

## Corrections / additions
- The pre-verification draft gave no request schema → added full Generate fields: `size` gains **`auto_2k` / `auto_4k`**; `auto` = default resolution (currently 2K); `auto_4k` unavailable at `very_low`; exact sizes ×32, ≥256, sides ≤8,192, ≤16,777,216 px, ≤6:1; very_low ≤4,194,304 px and ≤4,608 px a side; billing tiers 1K/2K/4K by resolved pixels. — https://developer.ideogram.ai/api-reference/images/generate/ideogram-4-6
- Unlike 4.5, the 4.6 Generate page lists exact `WIDTHxHEIGHT` without a presets-only rule for text-only requests, and Runware documents free width/height — skill treats text-only custom sizes as allowed. — same page; https://runware.ai/docs/models/ideogram-4-6/guides/prompting
- Precise Edit: context_window default `auto`; whole-image cap **16,777,216 px** (8192² → 4096²); very_low limits 4,194,304 px / 4,608 px; source ≤67,108,864 px, 50 MB; `high` "renders several candidates"; price follows source size (>2048² → 4K, except very_low). — https://developer.ideogram.ai/api-reference/images/precise-edit/ideogram-4-6
- The pre-verification draft omitted Remix → 4.6 Remix exists (`size` `source` = 2K, `source_4k`, exact ≤4096²; `image_weight` 1–100; no magic_prompt). — https://developer.ideogram.ai/v2/api-reference/images-remix/post-remix-image-v-2-ideogram-46.md
- **No 4.6 Replace Background** — the API index lists it only for 4.5, 3.0 and GPT Image 2. — https://developer.ideogram.ai/v2/llms.txt
- Full price table added (Generate 2K/4K, Edit 2K/4K × four tiers); Edit pricing covers Precise Edit **and Generate with references**; ≤2K bills at 2K. — https://ideogram.ai/models/4.6/
- App: Auto at 2K default, 2K/4K + Custom, Medium default for every account, Very low up to 2K, Source image size with references, Magic Prompt hidden with references. — https://docs.ideogram.ai/create/image-settings, https://docs.ideogram.ai/create/reference-images
- Host guidance added: lead with the format; describe the empty space; "Each tier composes the image anew"; "Render the final at the size it ships"; Magic Prompt off for a finished brief; Runware rejects magicPrompt with references; character keep-clause pattern by category, outfit over/instead-of, two-character and mascot patterns. — Runware 4.6 prompting + character-consistency guides
- Vendor claims recorded as claims (usable results at High, 4.6 vs 4.5): character consistency 85/69, exact colour 83/46, product detail 86/61, product shots 88/66, masked edits 90/82; Rapidata multi-step edit 1892 vs 1866. — ideogram.ai/models/4.6

## Conflicts kept visible
- Runware width/height "any multiple of 32 from 32 to 4096" vs Ideogram's ≥256 px and sides to 8,192 px — skill says use the host's limits on that host.

## Unverified
- Remix 4.6 `quality` enum, `num_images` limits and pricing — not documented.
- Whether app 8K downloads on 4.6 are still upscales (true for earlier models per the Download page) — marked.
- Full app preset ratio list for 4.6.

---

Built & Maintained by Jason Cozy @ Visual Horizon Studio • MIT License • Please use responsibly
