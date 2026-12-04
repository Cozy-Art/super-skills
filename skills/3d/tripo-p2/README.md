# tripo-p2 — build notes

Human-facing build notes. Not loaded as part of the skill.

**Built:** 2026-12-04 · **Skill version:** 1.0 · **Model:** Tripo Smart Mesh P2.0, `P2-20260801` (Tripo / VAST)

---

## Verification

- **Model:** Tripo P2.0 — native quad-topology 3D generation; text, image, multiview; API v3. Added to the API Aug 2026, launched Sep 21, 2026. Sits beside the existing `tripo-p1` skill.

## Confirmed against first-party docs
Model id and P1 predecessor · native quads; caps 48–50,000 tris / 48–25,000 quads · adaptive face limit with ≥150/≥250 guidance · unsupported smart_low_poly, generate_parts, geometry_quality · inputs text/image/multiview · prompt ≤1,024, negative ≤255, image_seed · texture fields and tiers (fast v3.5-only, extreme 8K), v3.0 runs as v3.5, v2.5 retired Dec 1 (400/2015) · texture_alignment, orientation, enable_image_autofix · auto_size, export_uv (true), export_orientation (+x; convert last) · seeds · 7-day retention and 400/2006 · pricing ¥7.00 / 7.70 / 8.40 / 9.10 · concurrency 5 · multiview input forms · host routes and feature reach.

## Corrections / additions
- **Image key:** earlier drafts used `"file_token"` as a placeholder; the endpoint field is **`input`** (string): a file_token, a public URL, or a `task_id` from a prior `text_to_image` / `image_to_image` task. — https://developers.tripo3d.com/en/docs/generation-image-to-model/p
- **`delight` default resolved:** false when `texture_version` is omitted or v3.0; **true when v3.5 is set explicitly and delight omitted**. Earlier draft examples pinned v3.5 without delight in places — every example now sends `delight` explicitly. — same page; https://developers.tripo3d.com/en/docs/generation-text-to-model/p
- Image limits on Tripo's own API: PNG/JPEG/WebP, ≤20 MB, ≥256×256 recommended (earlier drafts listed bmp/tiff from the migration guide). — image-to-model page
- Base URL on the docs pages is `https://openapi.tripo3d.com/v3`; migration guide's .ai/.com split kept as a note. — same
- Official prompt advice "Include material and style hints for better PBR results" added; the community/blog advice to keep surface words out of geometry prompts kept as the fallback. — text-to-model page

## Unverified
- `/v3/models/texture` fields; Mesh Edit API; H3.5 public API; retarget preset list beyond `walk`; rig default model conflict (v1.0 listed vs v3.0 behaviour); whether quad FBX carries full PBR and UVs; Magnific P2 view order and output topology; whether topology words in prompts change output.

---

Built & Maintained by Jason Cozy @ Visual Horizon Studio • MIT License • Please use responsibly
