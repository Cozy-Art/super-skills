# MiniMax H3-Image — Examples

Original templates built from MiniMax's documented patterns; not benchmark prompts or tested outputs. Settings are separate from prompt text.

---

## 1. Simple character portrait

**Settings:** generations · aspect_ratio 3:4 · area 4K · output_format png

```text
Create a natural-light editorial portrait of one elderly ceramic artist.
Frame her from the chest upward at eye level, positioned slightly right
of center. She wears a faded indigo work shirt and looks directly toward
the camera with a relaxed expression. Show natural skin texture and a
small trace of pale clay on her sleeve. A pottery workshop is softly
out of focus behind her. Use gentle window light from camera left and
muted warm colors. No text, letters or numbers in the image.
```

---

## 2. Environment / landscape

**Settings:** aspect_ratio 21:9 · area 4K · disable_prompt_enhanced true

```text
Create a panoramic environment concept of an abandoned hydroelectric
station inside a steep mountain canyon. A wet stone path enters from
the lower-left foreground and leads toward the turbine hall in the
middle distance. The station occupies the right half of the image;
the left half opens onto a reservoir beneath low fog. Show weathered
concrete, rusted steel railings, moss in drainage channels, and small
maintenance lights. Use cool dawn light with a restrained amber glow
inside the building. Keep the architecture readable through layered
atmospheric depth. No visible lettering.
```
**Why:** layout first (path, halves, depth), then materials, then light.

---

## 3. Action in one instant

**Settings:** aspect_ratio 16:9 · area 4K

```text
Create a sports editorial photograph capturing one mountain biker at
the highest point of a jump over a narrow dirt trail. Show the entire
rider and bicycle in side view, traveling from left to right, with
clear air beneath both wheels. The rider's knees and elbows are bent
naturally. Keep the rider, frame and wheels sharply resolved; show a
small trail of airborne dust behind the rear wheel. Place the landing
slope in the lower-right corner and pine-covered hills in the
background. Use late-afternoon side light and realistic proportions.
```

---

## 4. Panning look in a still

**Settings:** aspect_ratio 16:9 · area 4K

```text
Create a panning-style motorsport photograph of one red rally car
traveling from left to right on a forest road. Show a low three-quarter
side view, with the car occupying the lower-middle of the frame. Keep
the body and driver compartment relatively sharp while the background
trees form horizontal motion streaks. Show rotational blur in the wheels
and a short plume of road dust. Leave clear space ahead of the car on
the right. Use overcast daylight, subdued forest greens, and believable
tire contact with the road. No readable branding.
```
**Why:** describes the visible evidence of a pan, not a moving camera.

---

## 5. Illustrated cover, no lettering

**Settings:** aspect_ratio 3:4 · area 4K

```text
Create an illustrated book cover without lettering. Show a solitary
lighthouse keeper standing at the base of a narrow lighthouse on a
rocky island. Place the lighthouse along the right third and leave the
upper-left area as open sky. Use layered cut-paper shapes, visible
fibrous paper edges, and a limited palette of midnight blue, weathered
cream, and muted orange. The lighthouse window casts a small warm glow
into mist. Keep the sea dark and simplified, with three broad bands of
waves. The mood is quiet and watchful.
```

---

## 6. Product poster with exact text

**Settings:** aspect_ratio 2:3 · area 4K · disable_prompt_enhanced true · output_format png

```text
Create a vertical product launch poster for a coffee brand. Show one
matte sage ceramic pour-over kettle standing on a pale oak block in the
lower half, centered, with a soft contact shadow. The background is a
seamless warm cream wall. At the upper center, show the headline
"SLOW MORNINGS" in large deep green serif capitals on one line.
Directly below it, show "NOW BREWING" in small deep green sans-serif
capitals with wide letter spacing. Keep both lines fully inside the
poster margins. Use soft morning light from the right. No other text,
letters or numbers in the image.
```
**Why:** every word quoted with position, line and hierarchy; enhancement off so wording and case aren't rewritten.

---

## 7. Multi-reference character continuity

**Inputs (upload order):** `<Picture 1>` approved portrait · `<Picture 2>` approved coat · `<Picture 3>` station interior.
**Settings:** edits · aspect_ratio 16:9 · area 4K

```text
The woman in <Picture 1> is <Subject 1>. The coat in <Picture 2> is
<Subject 2>. The station interior in <Picture 3> is <Subject 3>. The
target image is one cinematic still of <Subject 1> standing beside the
ticket counter inside the station of <Subject 3>. Her facial identity,
hairstyle and apparent age match <Picture 1>. She wears the coat from
<Subject 2>, retaining its silhouette, fastenings and fabric color,
adapted naturally to her standing pose. The station supplies the
architecture and spatial layout, but the new viewpoint is an eye-level
medium-wide shot. A cool skylight illuminates her face, with a dim
amber lamp behind the counter. Show one person only. No visible lettering.
```
**Why:** sources defined → target with relationships → changes; the location is partially used (layout yes, viewpoint new), so it's not called "fully preserved".

---

## 8. Storyboard sheet

**Inputs:** `<Picture 1>` identity · `<Picture 2>` outfit · `<Picture 3>` room layout and palette.
**Settings:** edits · aspect_ratio 3:2 · area 4K

```text
The person in <Picture 1> is <Subject 1>. The outfit in <Picture 2> is
<Subject 2>. The room layout and palette in <Picture 3> are <Subject 3>.
The target image is a storyboard sheet with 2 rows and 3 columns,
separated by narrow white gutters. Every panel shows the same person
with the facial identity and hairstyle of <Subject 1>, wearing
<Subject 2>, inside the room defined by <Subject 3>. Read the panels
from left to right across the top row, then left to right across the
bottom row. Top-left: a wide view of the person entering through the
doorway. Top-middle: a medium view of the person noticing a closed
wooden box on the desk. Top-right: a close view of the person's hand
resting on the lid. Bottom-left: a medium view with the lid open.
Bottom-middle: a close portrait showing a restrained expression of
surprise. Bottom-right: a wide view of the person seated beside the
open box. Keep the doorway, desk, window, outfit and daylight direction
consistent. Use restrained cinematic realism with muted blue-gray
shadows and warm wood surfaces. No captions, panel numbers, letters or
other text.
```
**Why:** "2 rows and 3 columns" and reading order are the documented grid conventions. Still one image, not a sequence with guaranteed continuity.

---

## 9. Partial-preservation edit

**Inputs:** `<Picture 1>` a still life with a red cup and a lemon on a table.
**Settings:** edits · size = the source's exact WxH (keeps the canvas; omit aspect_ratio/area)

```text
The red cup on the left of <Picture 1> is <Subject 1>. The lemon in
<Picture 1> is <Subject 2>. The target image is <Picture 1> with
<Subject 1> now glazed in a deep cobalt blue, keeping its shape,
material, position and size. <Subject 2> is fully preserved. The table,
background and lighting are unchanged.
```
**Why:** mirrors MiniMax's own local colour-edit example — partial preservation names what stays and what changes; the lemon uses the exact "fully preserved" sentence. Edits always enhance; check `revised_prompt` and the result.
