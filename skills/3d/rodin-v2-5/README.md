# rodin-v2-5 — build notes

Human-facing build notes. Not loaded as part of the skill.

**Built:** 2026-12-04 · **Skill version:** 1.0 · **Model:** Rodin Gen-2.5 (Hyper3D / Deemos), with the Rigging, BANG, PolyGen and Generate Texture APIs

---

## Verification

- **Model:** Rodin Gen-2.5, five API tiers. Released May 24, 2026; 0702 update; Agent-Ready update Sep 13; rigging Oct 23 (prompt-editable Nov 3); low-poly Nov 23.

## Confirmed against first-party docs
- Tier values; a missing tier falls back to `Regular` (Gen-1/1.5).
- `mesh_mode` defaults to Raw on Gen-2.5.
- Quad and Raw face tables.
- `quality_override` limits: 500–2M, with a 1M cap below High and a 200K cap in Quad.
- `texture_mode` values and the defaults per tier, plus the 2K/4K/8K/6K/12K resolution table.
- `geometry_instruct_mode` defaults to creative; `faithful` is experimental.
- `image_label` codes and the too-long error.
- Prompt limit of 1,024 characters.
- Credits: 0.5 base, +0.5 for Extreme-High, +2.0 for extreme-high texture, stacking.
- `is_micro` works only on Extreme-High.
- The fast-mode conditions.
- The five `material` values and the 0–65535 seed range.
- `bbox_condition` takes 3 integers.
- Rigging: 0.5 credits, `hierarchy` rules, `skinning_method`, 10 presets or 10 FBX files, output formats, +Y up / +Z forward with no auto-rotate.

## Corrections / additions
- **HighPack resolved for Gen-2.5:** it is texture-only (2K→4K). It doesn't change geometry or add a high-poly mesh, it needs high-res export access, and the Gen-2.5 doc lists no separate charge. Earlier drafts' "unclear" is now answered from the doc; the marketing-page "+1" is kept as a conflict. — https://docs.hyper3d.ai/en/api-specification/rodin-gen2-5
- **The rigging API as documented today differs from earlier drafts:**
  - `bone_template` is `auto` (the default), `human`, `quadruped`, `bird`, `dragon`, `kaiju` or `custom`.
  - There is **no `human_UE` / `human_Unity` / `human_ActorCore`** template. Unity Humanoid and ActorCore/CC appear only in the FBX skeleton table for custom clips.
  - **No `rigging_mode` / `modify`** is documented.
  - **`in_place` is official** (default false; it can't be combined with `animation_files`).
  - `image` is optional, not required with `model`. Without one, a clay preview is rendered.
  - Assets without confirmed textures rig without materials.
  - Generate Texture assets aren't supported as `asset_id`.
  - `skeleton_description` has no stated length limit.
  - Examples were rewritten to match. — https://docs.hyper3d.ai/en/api-specification/rigging (and `.md`)

## Conflicts kept visible
- HighPack price (doc: none listed; API page: "from +1") and whether it adds a high-poly mesh on Gen-2 routes.
- `bbox_condition` units are unstated.
- Basic vs Full API by plan (Quick Start vs pricing FAQ).
- Gen-1/Gen-2 end of life: Scenario says Dec 15, 2026; Hyper3D gives no date.

## Unverified
- BANG, PolyGen, Generate Texture and Agentic fields weren't re-fetched; they're carried over from secondary sources.
- Plan prices, the MCP tool list, the animation library contents, and whether the web-app prompt edit ("modify") exists in the API under another name.

---

Built & Maintained by Jason Cozy @ Visual Horizon Studio • MIT License • Please use responsibly
