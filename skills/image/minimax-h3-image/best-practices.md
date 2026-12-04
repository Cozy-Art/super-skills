# MiniMax H3-Image — Best Practices

Evidence labels: **(doc)** MiniMax README / model card / API docs / official edit-writing guide · **(host)** provider tutorials · **(review)** third-party hands-on tests · **(workflow)** recommended practice.

## 1. Task before style, layout before details (doc)

Order every brief: deliverable → subjects and relationships → composition (framing, count, placement, empty space) → appearance and materials → light, palette, style → exact text or "No text, letters or numbers in the image."

Describe style through **visible colour, material and light**, not words like "premium" (doc).

```text
Avoid:  A premium cinematic beautiful futuristic room, masterpiece, amazing quality.
Use:    A wide interior photograph of a compact research station. A brushed-aluminum
        worktable occupies the lower-right foreground. A single circular window is
        centered on the rear wall. Cool skylight falls across matte white panels and
        worn black rubber flooring.
```

## 2. What to emphasise

1. Deliverable and purpose (poster, product photo, character sheet, environment concept).
2. Subject **count** and identity — "one person only", "three cups".
3. Spatial relationships — left/right, foreground/background, relative size.
4. Viewpoint and crop.
5. Concrete surfaces, materials, light.
6. Exact text and data.
7. In edits: what changes vs what stays (doc).

## 3. Typography, charts and data (doc)

- Quote **every** word to show, with its position and line breaks:
  ```text
  At the upper center, show the headline "NIGHT MARKET".
  Directly below it, show "OPEN UNTIL MIDNIGHT" in smaller lettering.
  Keep both lines fully inside the poster margins.
  ```
- No text wanted → say "No text, letters or numbers in the image."
- Charts and educational images: exact data with units and time ranges; label example data as example data.
- Grids: "2 rows and 3 columns", not "2×3"; list panels in reading order.
- A review found large headlines rendered more reliably than small secondary text (review) — give important copy size and space; simplify around it.

## 4. Composition language for a still

Camera words describe the frame's geometry; there are no camera parameters.

| Intent | Wording |
|---|---|
| Establishing | "Wide view; the figure occupies a small area near the lower-right corner" |
| Intimate portrait | "Head-and-shoulders crop, eye-level viewpoint, soft background separation" |
| Dramatic action | "Low viewpoint, diagonal pose, clear separation between limbs and background" |
| Product hero | "Three-quarter view, full silhouette visible, contact shadow, uncluttered margins" |
| Graphic layout | "Subject on right third; left third is uninterrupted negative space" |
| Multi-panel | "2 rows and 3 columns, panel contents in reading order" |

Action: one decisive instant, not a sequence. Panning look: sharp subject, streaked background, wheel blur, space ahead. A review found complex motion details and split above/below-water scenes failed more often (review) — simplify those.

## 5. Controlling prompt enhancement

| Surface | Behaviour | Do |
|---|---|---|
| Hosted text-to-image | Enhancement **on** by default | Short briefs → leave on; exact wording/tests → `disable_prompt_enhanced: true` + fixed ratio/size |
| Hosted edits | **Always** on | Write precise roles and preservation; read `revised_prompt` |
| Context-IR | Enhancement only (standard model) | Preview the rewrite, then lock it for text-to-image |
| Local SGLang | **Off** — your text goes straight in | Write the full detailed English description the enhancer would have (or run the PE model) |

The same short prompt behaves very differently hosted vs local because hosted rewrites it (doc). Save `revised_prompt` every time — it's the only record of what was actually rendered on a seedless hosted API.

## 6. Prompt length

No published optimum (doc). Starting points (workflow): object/portrait 40–100 words · composed scene 100–220 · multi-reference as long as roles need. Completeness beats length — stop once the result is specified; no filler, no re-captioning preserved subjects (doc).

## 7. Reference discipline

- One role per reference: identity, costume, location, style, pose/composition (doc).
- Use the fewest references that remove real ambiguity — 16 is a capacity, not a target (host).
- Tell a style image what it supplies ("only palette, brushwork and texture") so its objects don't leak in.
- Exact product or face identity → supply a reference; text alone won't reproduce it reliably (host).
- See `continuity-and-references.md` for preservation scopes.

## 8. What to avoid

- Conflicting crops ("full-body close-up"); several unrelated styles without saying which controls what.
- References that contradict each other with no priority rule.
- Quality incantations ("masterpiece", "8K", "4K resolution") — size is `area`/`size`.
- A temporal sequence in one still.
- Calling a relit, moved or rotated object "fully preserved" — that's a change (doc).
- `--` flags, weights, negative prompts, settings in prose.

## 9. Common mistakes and fixes

| Mistake | Fix |
|---|---|
| "Use these references" | Assign identity / composition / palette / material per image |
| Face changes with new clothing | Preserve facial identity explicitly; scope change to clothing (+ permitted lighting) |
| Style image adds objects | "supplies only palette/texture/rendering" |
| New props appear | Exact counts + concrete exclusions ("one person only", "no other objects on the table") |
| Text misspelled | Quote it, enlarge it, simplify surroundings |
| Same short prompt drifts every run | Save `revised_prompt`; disable enhancement for controlled tests |
| Local differs from hosted | Compare expanded prompt, actual size, reference order |
| More steps fail locally | Restore 6 steps, guidance 1 |
| 400 on a sized request | Don't send `aspect_ratio`/`area` with explicit `size` |
| 400 with enhancement off | Add a fixed `aspect_ratio` or explicit `size` |
| Double charges | No auto-retry; 600 s timeout |
| Missing images in a 200 response | Check `data[].error` per item |
| Expected transparency / mask edit | Not supported — another model, or composite later |
