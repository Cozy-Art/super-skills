# ZONOS3-Mini — Examples

Untested request bodies built from Zyphra's documented fields. Native examples target a local MLX server at `http://127.0.0.1:1919`. Keys marked † are named in the docs as directions but their set name isn't published — confirm with `GET /v2/controls`.

---

## 1. Release voice (OpenAI-compatible route)

```bash
VOICE=$(curl -s http://127.0.0.1:1919/v2/speakers | python3 -c 'import json,sys;print(json.load(sys.stdin)["speakers"][0]["id"])')
curl -X POST http://127.0.0.1:1919/v1/audio/speech -H 'Content-Type: application/json' \
  -d "{\"model\":\"zonos3\",\"input\":\"The city never sleeps. Neither do I.\",\"voice\":\"$VOICE\",\"response_format\":\"wav\"}" \
  --output line01.wav
```

---

## 2. Cloned character, fixed seed

```json
{
  "text": "Detective, you're three hours late and I've already found the body.",
  "language": "en_us",
  "speaker_audio_base64": "<base64 of a 10 s clean clip>",
  "seed": 1207,
  "stream": false,
  "format": "wav"
}
```
Raw-reference mode (default for uploaded clips) for the most natural likeness.

---

## 3. Calm British narrator

```json
{
  "text": "Rain on the tin roof. The harbor lights flicker, one by one.",
  "speaker_embedding_id": "<saved narrator id>",
  "speaker_mode": "embedding",
  "accent": "british",
  "accent_strength": 1.5,
  "controls": {"emotions.serene": 4, "delivery.tempo": -1},
  "seed": 44, "stream": false, "format": "wav"
}
```

---

## 4. Excited action line, no lead-in

```json
{
  "text": "Go, go, go! The door's open, move!",
  "speaker_embedding_id": "<hero id>",
  "controls": {"mood.valence": 3.2, "mood.arousal": 3.2},
  "start_immediately": true,
  "seed": 9, "stream": false, "format": "wav"
}
```
The valence/arousal pair is Zyphra's own "excited" example. Add a faster `speaking_rate` bucket via `condition_values` only after hearing the base take.

---

## 5. Whispered aside on specific words

Text: `I told them everything. Well... almost everything.` — characters 24–50 are `Well... almost everything.`
```json
{
  "text": "I told them everything. Well... almost everything.",
  "speaker_embedding_id": "<lead id>",
  "control_spans": [
    {"start": 24, "end": 50, "controls": {"delivery.whisper": 2}}
  ],
  "seed": 3, "stream": false, "format": "wav"
}
```
Spans are `[start, end)` character offsets; whisper ×2 is strong, ×4 breaks speech.

---

## 6. Scared line with a pause and an IPA name

Text (escaped): a ~0.5 s pause after "moved" and an IPA group around the invented name.
```json
{
  "text": "Something moved behind kwɪlijən's door.",
  "speaker_audio_base64": "<base64 clip>",
  "controls": {"emotions.scared": 4},
  "steer_hold": 0.35, "steer_onset_seconds": 1, "steer_ramp_seconds": 1,
  "seed": 77, "stream": false, "format": "wav"
}
```
Base-model guidance for scared goes to ×8; start around half. Pause/IPA characters need the release LM.

---

## 7. Voice design from an embedding

```json
{
  "text": "Bring me the map. And bring it quietly.",
  "speaker_embedding_id": "<base villain id>",
  "speaker_mode": "embedding",
  "controls": {"texture.raspy": 3, "texture.deep": 2, "texture.authoritative": 1},
  "speaker_cfg_scale": 1.5,
  "seed": 501, "stream": false, "format": "wav"
}
```
Texture controls are raw-space — embedding mode is mandatory. Save the result as the character's voice once approved.

---

## 8. Fix one word in an approved take

```json
{
  "audio_base64": "<base64 of approved line07.wav>",
  "target_text": "Bring me the chart. And bring it quietly.",
  "spans": [[0.6, 1.3]],
  "num_takes": 3,
  "verify": true
}
```
`POST /v2/edit` — changes "map" to "chart" inside the existing performance (needs the edit checkpoint + FuseAlign).

---

## Python on the HF port (no steering)

```python
import torch, soundfile as sf
from transformers import AutoModel
model = AutoModel.from_pretrained("Zyphra/ZONOS3-Mini-hf", trust_remote_code=True)
model = model.to("cuda" if torch.cuda.is_available() else "cpu")
out = model.generate("Welcome back to the archives.", voice="Savannah", seed=0)
sf.write("hello.wav", out.waveform.numpy(), out.sampling_rate)
```
