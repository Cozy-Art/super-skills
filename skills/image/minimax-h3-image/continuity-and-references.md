# MiniMax H3-Image — Continuity and References

## Referencing images

- Supply prior generations as **actual images** to `/v1/images/edits` — the API has no "continue generation" ID or visual memory (doc).
- Forms: public URL, `mm_file://{file_id}`, base64 data URI, or multipart `image` / `image[]` (doc).
- **Upload order defines `<Picture 1>`, `<Picture 2>` …**; `@Picture 1` is equivalent (doc).
- Limits: 1–16 images, 128–8,192 px a side, ≤4:1, ≤64 MiB each and per request (doc).

## Picture and Subject conventions (MiniMax edit-writing guide)

- One continuous paragraph: **source definitions → target overview with each source's relationship → changed/new details**. Don't print stage headings. Narrate the **final state**, not editing commands.
- `<Subject N>` is a stable handle for an identity or object that needs an independent relationship. Don't assign one per image or number every small part.
- A **property-only donor** is defined by its property ("the woven fabric texture in <Picture 2>"), not as a whole object.
- Several images of one identity → cite each image separately; never "all references".
- Text that is only added, or content removed with no other use, gets no Subject number.
- Ground identities, counts, colours and text in what the images actually show; don't guess hidden parts or invent hex values for a colour transfer — use the source property.
- Transcribe readable source text exactly once, in order; don't silently correct it.

## Preservation scopes

| Scope | How to write it |
|---|---|
| Fully preserved | `<Subject N> is fully preserved.` — and then don't re-describe it |
| Partially preserved | Name what stays (shape, material, position, size) and what changes (colour) |
| Attribute transfer | Name the property and the receiving target ("the coat takes the body color of the vase in <Picture 2>") |
| Weak reference | Name the borrowed quality and what may vary |

Changes, even if small: **moving, rotating, duplicating, relighting, occluding**, new shadows or reflections. A fully preserved parent can't contain an edited child (a "fully preserved" table with a recoloured cup on it is a contradiction).

Canvas: an explicit canvas choice wins over orientation words; otherwise keep the base image's canvas when its composition is kept. Describe reframed or newly exposed areas.

## Reference-role table

| Role | Controls | Exclude |
|---|---|---|
| Identity | face, hair, distinctive visible features | the source background |
| Costume | silhouette, details, material | the donor's face/body |
| Location | architecture, spatial layout | unwanted people/props |
| Style | palette, brushwork, texture, contrast | donor composition unless asked |
| Pose / composition | body arrangement, framing | incidental identity |

## Organising a production (workflow)

```text
IMMUTABLE      facial identity, hairstyle, signature costume details, prop design
SHOT-SPECIFIC  pose, expression, camera angle, crop, location, visible action
STYLE          palette, contrast, material rendering, grain, lighting treatment
```
An application-level method, not H3-Image syntax.

## Multi-shot continuity

1. Approve a canonical character image, costume reference and location reference.
2. Reuse those **originals** for every new shot.
3. Add the previous shot only as an extra composition / scene-state reference — never the only identity source.
4. Keep reference upload order fixed so `<Picture N>` means the same thing every shot.
5. Inspect identity, wardrobe, geometry and props against the canonical images, not just the last shot.

Hosted edits always enhance and the hosted API has no seed, so treat continuity as guided, not guaranteed. Record per shot: reference files and upload order · original prompt · `revised_prompt` · actual `data[].size` · model variant · local seed and implementation version.

A storyboard sheet ("2 rows and 3 columns") is **one** image — good for planning; generate individual shots for production.

## Handoff to MiniMax H3 video

H3-Image makes stills only. Its output can become the first frame of the separate MiniMax H3 video model, passed in that API's `content` array:

```json
{
  "type": "image_url",
  "image_url": { "url": "https://your-public-host.example/approved-frame.png" },
  "role": "first_frame"
}
```

H3 video supports first/last-frame and reference-to-video; its duration and camera-motion prompting belong to that model (see a MiniMax H3 video skill). Keep the still prompt about appearance; put what changes over time in the video prompt.
