# GPT-Image 2.6 — Best Practices

Evidence labels: **(doc)** OpenAI guides and API reference · **(creator)** OpenArt and similar tutorials · **(workflow)** recommended practice.

## 1. Define the result first

Deliverable → subject → composition → style → constraints (doc). Name the artifact: "cinematic storyboard frame", "product photograph", "mobile interface preview", "classroom diagram". For complex requests, labeled sections (SCENE, SUBJECT, DETAILS, CONSTRAINTS) keep requirements maintainable (doc). JSON-like text is just text — not a control interface.

## 2. What to emphasise

1. The deliverable.
2. Visible relationships — who holds what, who looks where, what sits in front.
3. Framing — full body vs close-up, feet included, subject scale, negative space.
4. Light with a source and direction — "soft daylight through the left window".
5. Materials and texture — frosted glass, worn canvas, brushed aluminium, visible skin texture.
6. Exact text and placement.
7. For edits: what changes vs what stays (doc + creator).

Translate mood into scale, atmosphere, colour, framing and visible detail (doc):

```text
Replace: Epic cinematic mysterious sci-fi woman, masterpiece, ultra detailed.
With:    A lone engineer stands waist-deep in shadow inside an abandoned orbital greenhouse.
         Medium-wide frame at eye level; she occupies the right third and looks toward a small
         amber warning light on the left. Condensation on glass, cracked white polymer panels,
         cool diffuse skylight, restrained green and amber palette. Photorealistic film still. No text.
```

## 3. Typography

- Required wording in quotes, with position, size, style and **number of occurrences**; add "no extra text" (doc).
- `quality: medium` or higher for small lettering (doc).
- Check spelling in the output; regenerate or edit the text area if wrong.
- Dense diagrams and infographics: Sunburst, `quality: high`, `complexity: high`, a TEXT block listing every label.

## 4. Composition and shots

Order: shot size → camera height/angle → subject position → gaze/screen direction → foreground/background → focus → light → continuity constraints.

```text
Medium close-up, camera at eye level. Mara occupies the left third, looking screen-right toward the
unseen doorway. Her left hand rests on the radio in the lower foreground. The doorway remains visible
but softly out of focus behind her. Cold window light from camera left; warm practical light behind her.
```
Camera jargon supports these decisions; it isn't an optical simulation. Lens names are appearance cues.

Action in a still: one decisive moment ("only the instant when both feet are airborne"), full body visible, direction of travel stated. A sequence of events in one image fails — use separate frames or an explicit storyboard sheet.

## 5. Quality vs complexity

- `quality` = rendering detail; `complexity` = planning (doc).
- Both default to high complexity; quality defaults to `auto`.
- Lower complexity for targeted edits and check the surroundings stayed intact (doc).
- When the prompt already fixes layout, text and style, higher complexity may add little (doc) — and can add latency and unwanted changes.
- Don't assume `max` quality + high complexity is always best. Change one dial at a time.

## 6. Editing discipline

- One change per edit, then inspect (doc + creator).
- Say what changes and list what stays: "Do not change her face, facial features, skin tone, body shape, pose, or identity in any way." (doc clothing example)
- Compositing: scene = image 1, element = image 2; say where it goes and "Do not change anything else." (doc)
- **Markup** to point at the region: a transparent PNG with a circle or arrow over the first image, plus a prompt describing the change and what stays (doc).
- Pass the previous output back in to iterate; restate critical constraints if it drifts (doc).
- Wording alone doesn't guarantee identical pixels — composite the approved edit into the original where it must not change (doc).

## 7. GIF craft

- One clear, small motion; say whether the camera moves; give a start pose to return to (doc).
- For maximum stability: "Keep the camera completely still."
- Avoid narrative sequences, cuts, zooms, appearing objects.
- Loop ≈ frames × delay. More delay holds frames longer; it doesn't add motion samples.

## 8. SVG craft

- Logos, icons, flat illustrations: simple geometric shapes, limited colours, clear silhouettes, no photographic texture.
- `n: 1`, generations only, decode base64 to XML. Check the file opens and scales cleanly.

## 9. Transparency

`background: transparent` + PNG or WebP (doc). Describe the object only; inspect the alpha channel — a painted checkerboard is "fake transparency" (creator).

## 10. Common mistakes

| Mistake | Better approach |
|---|---|
| "masterpiece, 8K, award-winning" | Visible light, material, framing, texture |
| Several sequential events in a still | One decisive moment, or a labeled storyboard sheet |
| Contradictory framing | Pick full body or close-up |
| Unassigned references | "Image 1: identity; Image 2: wardrobe; Image 3: location" |
| Many changes in one edit | One change, inspect, continue |
| "Same character" with no image | Attach the approved reference and restate defining traits |
| Fake transparency | Transparent background field + inspect alpha |
| Expecting exact preservation from wording | Compare outputs; composite into the original |
| A narrative in a GIF | One small repeating movement with a return state |
| `--ar 16:9` in the prompt | Delete; use `size` |
| Tuning quality and complexity together | Change one, compare |
| SVG requested on edits | Generate SVG from a fresh prompt (or trace an approved raster elsewhere) |
