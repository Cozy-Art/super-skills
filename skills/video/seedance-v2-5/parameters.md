# Seedance 2.5 — Parameters

All values below are from ByteDance's own ModelArk documentation — the Dreamina Seedance 2.5 prompt
guide, the capabilities overview table, and the published API examples.

> **Two audiences for this file.** A director generating in a UI needs the *ceilings and behaviours* —
> duration range, resolution, asset budgets, what locks and why. The exact parameter names, roles and
> endpoint below matter to **the integration layer**, which does drive the API and will hit every one of these
> constraints. Both are kept here rather than split, because the constraints are the same either way;
> only the vocabulary differs.

**Model IDs:** `dreamina-seedance-2-5-260628` (Seedance 2.5) · `dreamina-seedance-2-5-flash-261115` (Seedance 2.5 Flash)
**Endpoint:** `POST https://ark.ap-southeast.bytepluses.com/api/v3/contents/generations/tasks`
**Auth:** `Authorization: Bearer $ARK_API_KEY`

---

## Capabilities across the family

*Updated December 2026 from the current ModelArk Seedance 2.5 tutorial and Create-video-generation-task
API reference.*

| | **Seedance 2.5** | **2.5 Flash** | Seedance 2.0 | 2.0 fast | 2.0 mini |
|---|---|---|---|---|---|
| Model ID | `dreamina-seedance-2-5-260628` | `dreamina-seedance-2-5-flash-261115` | `dreamina-seedance-2-0-260128` | `dreamina-seedance-2-0-fast-260128` | `dreamina-seedance-2-0-mini-260615` |
| References img / video / audio (max) | **30 / 10 / 10 (50)** | **10 / 5 / 5 (20)** | 9 / 3 / 3 (15) | 9 / 3 / 3 | 9 / 3 / 3 |
| Audio-only reference | ✓ | ✓ | ✗ needs image/video | ✗ | ✗ |
| Output duration | 4–30 s, or `-1` | 4–30 s, or `-1` | 4–15 s, or `-1` | 4–15 s | 4–15 s |
| Output resolution | 480p, 720p, **1080p, 4K** (10-bit) | **480p, 720p** | up to 1080p/4K (see `seedance-v2`) | — | — |
| Output format | mp4, mov | mp4, mov | mp4 | mp4 | mp4 |
| Draft mode | **✓** | ✗ | ✗ | ✗ | ✗ |
| Timestamps | ✓ integer-second | ✓ | ✗ shot numbers only | ✗ | ✗ |
| Edit · extend · first/last frame · return last frame | ✓ | ✓ | ✓ | ✓ | ✓ |
| Prompt languages | EN + ES, ID, PT, JA, MS, TH, AR, VI, KO (and Chinese) | same | — | — | — |

### Resolution history (why v1.1 said 720p)

When this skill was first verified (August 2026), the API offered Seedance 2.5 at **480p and 720p only**
— v1.1 was right at the time. ByteDance has since added **1080p and 4K (10-bit, H.265/HEVC)** to the full
model and a Draft workflow, and released Flash (480p/720p). Flash vendors report about twice the speed of
the full model — a vendor claim, not a latency guarantee.

---

## Core parameters

Body fields are validated strictly (recommended). Legacy `--rs 720p --rt 16:9 --dur 5` suffixes on the
prompt still exist but are weakly validated — don't use them.

| Parameter | Values | Default | Notes |
|---|---|---|---|
| `model` | either ID above | required | |
| `content[]` | `text`, `image_url`, `video_url`, `audio_url`, `draft_task` items | required | Text optional for most combinations; audio-only input allowed on 2.5/Flash |
| `resolution` | `480p`, `720p`; 2.5 also `1080p`, `4k` (lowercase) | `720p` | 1080p/4K = 10-bit H.265 |
| `ratio` | `21:9`, `16:9`, `4:3`, `1:1`, `3:4`, `9:16`, `adaptive` | `adaptive` | Locked tasks require `adaptive` |
| `duration` | 4–30 or `-1` | **`-1`** (model chooses) | Editing requires `-1`. Returned duration = floor(frames ÷ 24) |
| `generate_audio` | bool | `true` | Stereo |
| `output_format` | `mp4`, `mov` | `mp4` | `mov` = H.264, YUV 4:4:4, PCM audio — recommended for editing/extension |
| `return_last_frame` | bool | `false` | Returns a JPEG of the last frame (no watermark) for chaining shots |
| `watermark` | bool | `false` | `true` adds "AI Generated" lower right |
| `omni_reference_task_type` | `auto`, `reference`, `edit`, `extend` | `auto` | Must agree with the prompt's trigger words, or `InvalidParameter.TaskTypeMismatch` |
| `draft` | bool | `false` | 2.5 only; requires `resolution: 480p` |
| `service_tier` | `default` | `default` | `flex` not supported on 2.5 |
| `priority` | 0–9 | 0 | |
| `execution_expires_after` | 3600–259200 s | 172800 | |
| `callback_url`, `safety_identifier` (≤64 chars) | | | |
| `seed`, `camera_fixed`, `frames` | — | — | **Seedance 1.0 only — not 2.5.** Write "locked-off camera" in the prompt instead |

Output is 24 fps per the model list; there is no selectable frame-rate field.

### `content.role` values

`first_frame` · `last_frame` · `reference_image` · `reference_video` · `reference_audio` · plus a content item of type `draft_task` carrying the Draft ID (`"id": "<DRAFT_TASK_ID>"`) to finalize a Draft — confirm the exact item shape in the API reference.

First-frame, first-and-last-frame and omni-reference modes **cannot be mixed** in one request.

The role determines whether a task is locked — see below.

### Aspect ratio, precisely

The `ratio` **enum is the same seven values on 2.5 and 2.0.** The often-repeated claim that "2.5
supports any ratio between 0.4 and 2.5" is true but needs its qualifier: under `adaptive`, 2.5 can
land on any ratio in **[0.4, 2.5]** *by inheriting it from the input assets*. Seedance 2.0 is confined
to its six fixed ratios regardless.

So: flexible ratios come from the assets, not from the parameter.

---

## Locked vs unlocked tasks

Seedance 2.5 classifies tasks by whether input assets lock output properties. **Seedance 2.0 makes no
such distinction.**

**Locked** — the input asset is placed as a real segment on the output timeline, so the output adapts
to it.

| Task | `ratio` | `duration` | Roles | Prompt trigger required |
|---|---|---|---|---|
| **Editing** | must be `adaptive` — inherits the edited video's ratio | must be `-1` — inherits the edited video's length | `reference_image` / `reference_video` / `reference_audio` | `edit video`, `add`, `insert`, `remove`, `delete`, `modify`, `replace`, `change to` |
| **First / first-and-last frame** | must be `adaptive` — inherits the first frame's ratio | director's choice | `first_frame`, `last_frame` | — |
| **Extension** | must be `adaptive` — inherits the extended video's ratio | director's choice | `reference_image` / `reference_video` / `reference_audio` | `extend forward`, `extend backward`, `continue`, `continue from`, `extend the story` |

**Unlocked** — the input is a semantic reference only; ratio and duration are the director's choice.
Covers reference tasks, storyboards and keyframes.

### Editing duration tolerance

Output duration may differ from input by **up to about 0.3 seconds**. This compresses transition
frames only; content stays aligned and complete. **When the input was itself generated by Seedance
2.5, there is no difference at all.**

### Last-frame aspect ratio

If the last frame's ratio differs from the first frame's, **it will be stretched.** Use matching
ratios.

---

## Reference assets

| Category | 2.5 | Flash | Limits |
|---|---|---|---|
| Images | **30** | **10** | jpeg, png, webp, bmp, tiff, gif, heic, heif · each side 300–6000 px · aspect 0.4–2.5 · <30 MB |
| Videos | **10** | **5** | mp4, mov · 480p–4K · each 2–30 s (editing source 4–30 s) · **combined ≤30 s** · ≤200 MB · 24–60 fps · 407,696–8,847,360 px · H.264/H.265, AAC/MP3/PCM |
| Audio | **10** | **5** | wav, mp3 · each 2–30 s · **combined ≤30 s** · ≤15 MB |

Request body ≤64 MB — host large files at URLs rather than Base64. Count and duration limits apply
together: five Flash reference videos cannot each be 30 s.

**Real human faces** in uploaded reference images or videos aren't accepted directly; ByteDance documents
separate routes (authorized portrait assets, preset digital characters, trusted model outputs). No prompt
wording changes this.

### ByteDance's own stability recommendations

These are guidance for *reliable* results, not hard caps — exceeding them works but may need retries.

| Question | Recommendation |
|---|---|
| Subjects via **audio/video** reference | **1–5** works well; 6–10 possible, less stable |
| Duration of subject audio/video references | **5–10 s** works better; longer reduces stability |
| Subjects via **image** reference | **1–8** works well; 9–12 possible, less stable |
| Multi-viewpoint images | For 1–5 subjects, single- and multi-view both fine. **Above 5 subjects, single-view is more stable** — split viewpoints into separate images rather than one image containing several |
| Storyboard panels | **≤15 panels.** Stick-figure or line-art preferred. Avoid text on the board |
| 3D clay-model detail | **Coarse-grained is better.** Simple geometric primitives for people, objects and animals |
| Video length for editing | **≤20 s** produces better results |
| Reference images when editing | **1–5** works well; 6–8 possible, less stable |
| Format for extension | **`mov` for both input and output**, for best audio-visual continuity |

---

## Prompt length

**ByteDance publishes no hard character or token limit for Seedance 2.5.** Its recommendation is **≤500 Chinese characters or ≤1,000 English words** — long text can scatter information and cause details to be ignored.

**On working length — an earlier figure in circulation is wrong.** A "60–300 words" community range
circulates and is far too narrow: ByteDance's own published API examples run **400–700 words**, with
full shot lists, per-shot dialogue, timestamps and style blocks. Long, structured prompts are the
documented house style for this model, not an anti-pattern.

What degrades output is *unstructured* length, not length itself. Use the recommended structure.

---

## Negative control

**No `negative_prompt` parameter exists.** In-prompt negation is documented, but **narrowly scoped**:

> *"Use positive descriptions whenever possible. Negative constraints are supported for subtitles and
> audio control, such as 'no subtitles' and 'no BGM.'"*

Documented as supported:

- **Subtitles** — `No subtitles.` / `Do not add subtitles.`
- **Audio, at fine granularity** — sound effects, background music and dialogue separately.
  `No BGM; generate only environmental sounds and action sounds.` / `No audio.`

Broader exclusions appear in ByteDance's own examples (`no text overlays, no dissolve transitions, no
duplicated people, only hard cuts`, and `[Strictly exclude]` style blocks) and work in practice, but
sit outside the documented guarantee.

---

## Official prompt-engineering skill

ByteDance ships a first-party prompt-optimisation skill for this model:

```
npx --yes skills@latest add \
  "https://arkdocs-en.tos-ap-southeast-1.volces.com/skills/" \
  --skill sd25-pe --yes
```

Invoked as `/sd25-pe` + prompt. Worth knowing about — it is the vendor's own tooling for the same job
this skill does, and a useful cross-check on anything ambiguous.

---

## Draft → final workflow (full 2.5 only)

1. **Draft:** normal request with `draft: true` and `resolution: "480p"` (any other resolution errors). Billed as a 480p video. The returned task ID is the **Draft ID**.
2. **Approve** the 480p take.
3. **Final:** same endpoint, same `model`, `content` = a `draft_task` item carrying the Draft ID, `resolution: "1080p"` or `"4k"` (anything else errors). Omit `draft` or set `false`.

| In the final request | Rule |
|---|---|
| prompt, image/video/audio inputs, `duration`, `ratio`, `seed`, `generate_audio`, `omni_reference_task_type` | **Reused automatically — do not resend.** Sending them errors *even if the values match.* |
| `resolution` (required), `return_last_frame`, `output_format`, `watermark`, `service_tier`, `execution_expires_after`, `priority`, `callback_url`, `safety_identifier` | May be set again; omitted ones take **model defaults**, not the draft's values |
| Billing | By target resolution; input-video duration counted from the draft's inputs |
| Validity | 14 days (Draft IDs created from Oct 28, 2026, 10:00 UTC+8; earlier ones 7 days) |

Flash → full is **not** a draft: it's a new generation and may differ.

## Rate limits and delivery

| | Enterprise | Individual |
|---|---|---|
| Non-4K | 600 RPM · concurrency 10 | 180 RPM · concurrency 3 |
| 4K (2.5 only) | 15 RPM · concurrency 1 | 15 RPM · concurrency 1 |

Query API: retrieve 20 QPS, list 1, cancel/delete 20. Over limit → HTTP 429. Generation is asynchronous:
create returns a task ID; poll it. **Video URLs are kept 24 hours and can be downloaded at most 100
times** — store results. Task IDs expire 7 days after creation.

## Request example (Flash text-to-video)

```bash
curl -X POST "https://ark.ap-southeast.bytepluses.com/api/v3/contents/generations/tasks" \
  -H "Content-Type: application/json" -H "Authorization: Bearer $ARK_API_KEY" \
  -d '{
    "model": "dreamina-seedance-2-5-flash-261115",
    "content": [{ "type": "text", "text": "One continuous medium shot of an elderly watchmaker beside a workshop window. He stops polishing a brass pocket watch and looks toward the doorway. Locked-off camera, soft daylight, natural expression. Clock ticking only. No dialogue, no BGM, no subtitles." }],
    "resolution": "720p", "ratio": "16:9", "duration": 6,
    "generate_audio": true, "output_format": "mp4", "return_last_frame": true
  }'
```

Edit request essentials: `"omni_reference_task_type": "edit"`, `"ratio": "adaptive"`, `"duration": -1`,
`"output_format": "mov"`, at least one `reference_video` (4–30 s), and a prompt with an edit trigger word.

## Pricing

Not published in the ModelArk Seedance 2.5 docs (billing rules only). Check the ModelArk pricing page or
your provider; third-party hosts list Flash as the lower-cost tier.
