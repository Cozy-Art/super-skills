# GPT-Image 2.6 — Continuity and References

## Referencing a previous generation

Two documented patterns (doc):

1. **Images API** — save the output; submit it as an input image on `/v1/images/edits` next time. Lineage is explicit and reproducible in your own records.
2. **Responses API** — keep image-generation context, or follow up with `previous_response_id`; the image tool takes `action: "auto" | "generate" | "edit"` (forcing `edit` needs an image in context).

For a production pipeline, the Images API keeps references and lineage under your control.

App conveniences (saved named references in ChatGPT, etc.) are not a persistent named-character API. The API mechanism is images or conversation context. There is no seed.

## Reference roles

Up to 16 input images on edits. Number them and give each a job (doc):

| Reference | Controls | Exclude |
|---|---|---|
| Identity | face, hair, proportions | its background |
| Wardrobe / state | costume, damage, wetness, props | the donor's face |
| Location | architecture, spatial arrangement | people in it |
| Style | palette, medium, texture | its subject and layout |
| Shot specification (text) | framing, pose, gaze, action | — |

This split is an application-design recommendation built on the documented reference-role pattern, not native API slots (workflow).

```text
REFERENCE ROLES:
Image 1 controls Mara's identity, hairstyle, facial proportions and faded orange work jacket.
Image 2 controls the station interior, console arrangement, materials and lighting.
Image 3 controls the visual style and colour palette only.
```

## Character and style consistency

- Create one canonical character reference, reuse it in every scene, and repeat the defining appearance constraints in each prompt (doc).
- A reference can be assigned only palette, texture or medium (doc).
- "Do not copy image 1's background" stops identity references leaking their setting.

## Multi-shot pipeline (workflow)

1. Approve canonical character and location images.
2. Write stable identity, costume, prop and lighting descriptions.
3. Attach the relevant approved references to **every** shot.
4. Change only the shot-specific composition and action.
5. Inspect identity, wardrobe, geometry and props before approving.
6. For long sequences, compare periodically against the canonical references, not just the latest derivative — details drift through sequences (doc).
7. Where pixels must stay identical, composite the approved edit into the original (doc).

Storyboard sheets (one image, several panels, one concrete beat per panel) are planning artifacts. Generate individual frames for production after approving the board.

## Continuity record (workflow)

```text
VISUAL SPECIFICATION   identity + state + location + composition + light + constraints
API CONFIGURATION      model + size + quality + complexity + format
CONTINUITY RECORD      reference assets + source generation + approved output + QA results
```
Prompts describe the frame; request fields control generation; your application keeps the production's visual canon.

## Image-to-GIF vs image-to-video

Still references can drive a GIF through the edits endpoint — a documented image-to-animation path. It isn't image-to-video: no MP4/WebM, audio or long shots. For real video, approve a keyframe here and hand it to a video model, keeping appearance in this prompt and motion in the video prompt.
