# meshy-v7 — build notes

Human-facing build notes. Not loaded as part of the skill.

**Built:** 2026-10-18 · **Updated:** 2026-12-04 · **Skill version:** 1.1 · **Model:** Meshy 7.1 (Meshy) + Meshy 7 / N1 / 6 Lite texture models, API v2

---

## v1.1 changes (Dec 4, 2026)

- **API v2 first.** Examples and parameters rewritten for `/openapi/v2/` (GA Dec 2, 2026): required `texture_model`, one-call Text to 3D, Retexture renames (`texture_prompt`, `texture_image_url`, `uv_mode`), Smart Topology by `ai_model` on Image to 3D, GLB-only default formats, `output`/`input` response shape, unified `/tasks` endpoints, 400 on unknown params. v1 kept as a short fallback. — https://docs.meshy.ai/en/api/migrate-to-v2
- **Meshy 7 geometry retirement:** `ai_model: meshy-7` on Text preview / Image / Multi-Image returns 400 after Dec 31, 2026; stays valid as a texture model. — https://docs.meshy.ai/en/api/changelog
- **Texture models:** `texture_model` (Nov 3) — Image to 3D: meshy-7, meshy-n1, meshy-6-lite; Multi-Image: meshy-7, meshy-n1. **Meshy N1:** 2K base color from 1–4 images, no text, no PBR, no 4K/8K, up to 7,999,999 faces, 10 credits. — changelog
- **Rigging:** `skeleton_template` (v1 default `meshyrig`, v2 default `mixamo`), `include_fingers`, quadruped `animation_type`, Rigging Check (1 credit); v2 bone count/units change. — changelog, migrate-to-v2
- **New:** `auto_polycount` (T2.5, not with `target_polycount`), `thumbnail_resolution` 512/1024, Model Edit (20 credits). — changelog
- Description updated with N1, Smart Topology, v2, Model Edit, quadrupeds and both retirement dates.

### Kept from v1.0 verification (Oct 18, 2026)
T2.5 default Smart Topology (100–30,000, def 15,000); WebP inputs, 20 MB; `multi_view_thumbnails` only with `auto_size`; `remove_lighting` only acts on meshy-6; Multi-Image has no Smart Topology; asset retention ~3 days for non-Enterprise; rigging limits (textured humanoid, ≤300k faces, +Z, 5 credits, 422); pricing table.

## Conflicts kept visible
- `uv_mode` default in v2 (earlier drafts: `auto`; migration guide maps `regenerate` to v1 default behaviour and `preserve` to `enable_original_uv: true`).
- Smart Topology price 15 (web) vs 5 (older changelog for T2).
- Web app text-to-3D page says 7.1 is image-only; API accepts 7.1 for text.
- Full `skeleton_template` list: changelog names only `mixamo` and `ue5_mannequin`; the rest come from Fal's docs.

## Unverified
- v2 Rigging/Animation request field names (`animation_type` in v2), Retexture multiview field name in v2, Model Edit field limits beyond the changelog, N1 speed claims, CLI rigging flags, Fal Smart Topology endpoints.

---

Built & Maintained by Jason Cozy @ Visual Horizon Studio • MIT License • Please use responsibly
