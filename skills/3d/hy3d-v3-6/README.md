# hy3d-v3-6 — build notes

Human-facing build notes. Not loaded as part of the skill.

**Built:** 2026-12-04 · **Skill version:** 1.0 · **Model:** Hy3D 3.6 (`hy-3d-3.6`, Tencent Hunyuan)

---

## Verification

- **Model:** Hy3D 3.6 — released Nov 27, 2026; Tencent Cloud TokenHub async API; hosts PoYo, Scenario, fal (listing), 3D AI Studio, Flixly.

## Confirmed against first-party docs
TokenHub submit/query endpoints (intl) and Bearer auth · model id · prompt ≤1,024 UTF-8 ("positive prompt in Chinese") · image_url (128–5000 px, <10 MB, jpg/jpeg/png/webp; front in multi-view) · image_base64 ≤6 MB · multi_view_images view types, one per view, front + ≥1, jpg/png only · generate_type Normal/Geometry case-sensitive · face_count default 2,000,000, range 1,000–2,000,000 · face_strict_mode · five style values, text only · enable_pbr / seam_less / bake_lighting default false · tex_res default 4k · tex_fmt default jpeg · ao_strength 0–1 multi-view only · result_format one of stl/usdz/fbx (default OBJ+GLB, Geometry GLB) · exclusivity rules · 24 h job ids · 3 concurrent tasks · response fields.

## Corrections / additions
- `face_strict_mode` default is not stated by Tencent (earlier drafts hedged the same; PoYo's false kept as a host note). — https://www.tencentcloud.com/document/product/1300/86390
- `enable_fbx_url` isn't on the current EN guide at all; left as undefined. — same
- The guide also says a new task can't be submitted until the previous completes, which conflicts with "3 concurrent"; kept as 3 with a note. — same

## Conflicts kept visible
- Chinese-only prompt wording vs hosts running English.
- Release date Nov 27 (Tencent/press) vs Nov 30 (Flixly).
- Free web tier 5/day vs 20/day.

## Unverified
- TokenHub price list; fal 3.6 schema and price; follow-on tools accepting 3.6 meshes and their prices; licence and retention; China host key behaviour.

---

Built & Maintained by Jason Cozy @ Visual Horizon Studio • MIT License • Please use responsibly
