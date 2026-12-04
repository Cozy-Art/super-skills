# Ideogram 4.6 — Continuity and References

## Reference slots and addressing

| Surface | Slots | How to point at an image |
|---|---|---|
| Image app | up to 5 | `@` pills (e.g. `@img_1`) — select the real pill; typed labels aren't bindings. |
| API Generate | `images[]` ≤5 | **First image is edited**; the rest are references. Refer by order: "image 1", "the second image". |
| API Precise Edit | `image` + `reference_images` ≤4 (3 with mask) | References guide only. |
| API Remix | `image` + `reference_images` ≤4 | References (product, logo, style) guide only. |
| ComfyUI | `@Image1`, `@Image2` … | Host syntax. |
| Runware | `inputs.referenceImages` | "image 1", "image 2" in array order; `magicPrompt` rejected with references. |

App: models with fewer slots mark extras **Not used**; models without references turn mentions into plain text, and a prompt that still mentions an inactive image is blocked (doc).

## Character consistency (the 4.6 headline gain)

Ideogram reports 85% usable character-consistent results at High on 4.6 vs 69% on 4.5 (vendor claim).

**Ideogram's recipe (doc):** choose 4.6 → add one to five clear images of the character ("Shots of the face from a few angles work best") → describe the new scene, referring to the character → reuse the same references for every later image.

**Runware's prompt pattern (host):**
1. **Start from a clean portrait** — head and shoulders, even light, plain backdrop, so it brings no scene of its own. Put it first.
2. **Spend the prompt on the new scene** — location, action, outfit changes, lighting, lens.
3. **Don't restate appearance.** Text-only description gives a different face and glasses every scene; the portrait carries it.
4. **Close with a keep clause by category:** "Keep her face, her hair, her glasses and her earring identical to image 1."
5. **Name small features** (glasses, earrings, a single feather) so the model looks for them.
6. **State what happens to the outfit:** a new jacket "over her shirt" or "instead of her shirt".
7. **Two characters:** second portrait as image 2; each gets a separate action and keep clause ("and his face, his beard and his hair identical to image 2"), and each keeps the clothes from their own image.
8. **Mascots:** one forward-facing character sheet on white; end with "in the exact flat style and palette of image 1".

Ideogram's saved **Characters** feature belongs to Ideogram 3.0 Character, not 4.x (doc).

## Product consistency

Product detail is another reported gain (86% vs 61%; product shots 88% vs 66%) (vendor claim). Use a clean product shot as image 1, describe the new scene, and keep-clause the specifics: "Keep the bottle's shape, label artwork, cap colour and logo identical to image 1." For label text that must be exact, fix it afterwards with Precise Edit + mask.

## Style consistency

No style presets, style references or palette control on 4.x (3.0 only) (doc). Hold a series with: a verbatim style sentence or JSON `style_description`; the same global hex palette; the same tier and size; a style reference image whose job is stated ("image 3 supplies only the palette and paper texture").

## Reproducibility

- Seed is not an identity lock; it never survives a model switch (doc).
- Save the **effective prompt** (`data[].prompt` / ComfyUI `final_prompt`) and resend it with Magic Prompt off + same seed, size and quality (host).
- Changing quality tier or 2K↔4K re-composes the frame (host) — record both.
- App **Recreate** restores a result's settings; **Reuse prompt** restores text and references only (doc).

## Multi-turn editing

Precise Edit is built for chains: each result becomes the source of the next (doc). Discipline (workflow):
- One change per turn; mask it; keep `context_window=auto` on large images.
- Compare each turn against the **original** approved image, not only the previous turn.
- If drift appears, branch from the last good turn rather than patching forward.
- Large sources bill at the 4K edit rate every turn — draft at Low/Medium, finish at High.

## Storyboard workflow (workflow — not native temporal continuity)

1. Approve character portraits, costume, props and location first.
2. One shot per run; never describe several events in one image.
3. Same portrait references every shot; same keep clauses.
4. Same style/palette block.
5. Explicit framing, pose and gaze per shot; track screen direction and eyelines in a shot list.
6. Precise Edit for local fixes; reference Generate when the angle or scene changes.
7. Generate each new pose from the original references, not from the previous result (re-renders stack).
8. Archive per frame: endpoint · effective prompt · seed · size · quality · references in order · mask · output.

## Video handoff

| Requested | Status on 4.6 |
|---|---|
| Duration, FPS, motion intensity, timed camera moves | Not applicable — still images |
| Lens / viewpoint | Prompt description only |
| Image-to-video | Separate video model |

Approve a keyframe here (4K if the video model accepts it), export PNG, and use it as the first frame of a video model. Keep the Ideogram prompt about **appearance**; put **what changes over time** in the video prompt.
