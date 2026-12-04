# Model prompting skills

Agent Skills that teach a model how to write prompts for a specific image, video, audio, 3D
or world generation model — the syntax it actually parses, the parameters it actually exposes, and the
traps that look like features.

Each skill is researched against **first-party vendor documentation**. Where research turned up a
widely repeated claim that was wrong, or a question still open, the skill ships a `README.md`
recording it with the source. Those files are the receipts, not filler: several of these models are
surrounded by confident third-party guidance that is simply invented. Skills where no correction
was needed don't have one.

## Video (19)

| Skill | Model | Vendor |
|---|---|---|
| [`veo-v3`](video/veo-v3) | Veo 3.1 | Google DeepMind |
| [`sora-v2`](video/sora-v2) | Sora 2 (Standard + Pro) | OpenAI |
| [`kling-v4`](video/kling-v4) | Kling 4 | Kuaishou |
| [`kling-v3`](video/kling-v3) | Kling 3.0 | Kuaishou |
| [`seedance-v2`](video/seedance-v2) | Seedance 2.0 | ByteDance |
| [`seedance-v2-5`](video/seedance-v2-5) | Seedance 2.5 + 2.5 Flash | ByteDance |
| [`ltx-v2-3`](video/ltx-v2-3) | LTX-2.3 Fast & Pro | Lightricks |
| [`ltx-v2`](video/ltx-v2) | LTX-2 Fast & Pro | Lightricks |
| [`minimax-h3`](video/minimax-h3) | MiniMax H3 | MiniMax |
| [`hailuo-v2`](video/hailuo-v2) | Hailuo 2.3 | MiniMax |
| [`flux-v3-video`](video/flux-v3-video) | FLUX 3 Video | Black Forest Labs |
| [`gemini-omni-flash`](video/gemini-omni-flash) | Gemini Omni Flash | Google |
| [`grok-imagine-video-v1-5`](video/grok-imagine-video-v1-5) | Grok Imagine Video 1.5 | xAI |
| [`grok-imagine-video-v1-5-lite`](video/grok-imagine-video-v1-5-lite) | Grok Imagine Video 1.5 Lite | xAI |
| [`luma-ray-v3`](video/luma-ray-v3) | Ray 3 (Dream Machine) | Luma AI |
| [`pixverse-v5`](video/pixverse-v5) | PixVerse V5.5 | PixVerse |
| [`pixverse-v6`](video/pixverse-v6) | PixVerse V6 | PixVerse |
| [`wan-v2`](video/wan-v2) | WAN 2.5 | Alibaba |
| [`happyhorse-v1`](video/happyhorse-v1) | HappyHorse 1.0 | HappyHorse |

## Image (26)

| Skill | Model | Vendor |
|---|---|---|
| [`midjourney-v8`](image/midjourney-v8) | Midjourney V8 (8.1 / 8.2) | Midjourney |
| [`midjourney-v7`](image/midjourney-v7) | Midjourney v7 | Midjourney |
| [`gpt-image-v2-6`](image/gpt-image-v2-6) | GPT-Image 2.6 (Flare + Sunburst) | OpenAI |
| [`gpt-image-v2`](image/gpt-image-v2) | GPT Image 2 | OpenAI |
| [`nano-banana-v2-1`](image/nano-banana-v2-1) | Nano Banana 2.1 | Google |
| [`gemini-v3-pro`](image/gemini-v3-pro) | Gemini 3 Pro Image (Nano Banana Pro) | Google |
| [`flux-v3`](image/flux-v3) | FLUX 3 Image | Black Forest Labs |
| [`flux-v2`](image/flux-v2) | FLUX.2 (Pro, Max, Flex, Klein, Kontext) | Black Forest Labs |
| [`ideogram-v4-6`](image/ideogram-v4-6) | Ideogram 4.6 | Ideogram |
| [`ideogram-v4-5`](image/ideogram-v4-5) | Ideogram 4.5 | Ideogram |
| [`ideogram-v3`](image/ideogram-v3) | Ideogram 3.0 | Ideogram |
| [`seedream-v5-5`](image/seedream-v5-5) | Seedream 5.5 | ByteDance |
| [`seedream-v5`](image/seedream-v5) | Seedream 5.0 Lite | ByteDance |
| [`seedream-v4`](image/seedream-v4) | Seedream 4.5 | ByteDance |
| [`minimax-h3-image`](image/minimax-h3-image) | MiniMax H3-Image | MiniMax |
| [`qwen-image-v3`](image/qwen-image-v3) | Qwen-Image 3.0 | Alibaba |
| [`qwen-image-v2-1`](image/qwen-image-v2-1) | Qwen-Image 2.1 | Alibaba |
| [`qwen-image-v2`](image/qwen-image-v2) | Qwen-Image 2.0 | Alibaba |
| [`stable-diffusion-v3-5`](image/stable-diffusion-v3-5) | Stable Diffusion 3.5 | Stability AI |
| [`luma-uni-v1`](image/luma-uni-v1) | Uni-1.1 | Luma AI |
| [`krea-v2`](image/krea-v2) | Krea 2 | Krea AI |
| [`grok-aurora-v1`](image/grok-aurora-v1) | Grok Image (Aurora) | xAI |
| [`mystic-v2`](image/mystic-v2) | Mystic 2.5 | Freepik |
| [`phota-v1`](image/phota-v1) | Phota | PhotaLabs |
| [`recraft-v4`](image/recraft-v4) | Recraft V4 / V4.1 | Recraft |
| [`magnific-one-v1`](image/magnific-one-v1) | Magnific One | Magnific |

## Audio (12)

| Skill | Model | Vendor |
|---|---|---|
| [`elevenlabs-v4`](audio/elevenlabs-v4) | Eleven v4 / v4 Turbo (speech + dialogue) | ElevenLabs |
| [`fish-audio-v2`](audio/fish-audio-v2) | Fish Audio S2.1-Pro + Drama 3 | Fish Audio |
| [`drama-v3`](audio/drama-v3) | Fish Audio Drama 3 (dedicated: scenes, revision, open checkpoint) | Fish Audio |
| [`zonos3-mini`](audio/zonos3-mini) | ZONOS3-Mini (open-weight TTS + voice cloning) | Zyphra |
| [`seed-tts-v3`](audio/seed-tts-v3) | Seed-TTS 3.0 (tagged TTS + cross-lingual cloning) | ByteDance |
| [`seed-audio-v1-5`](audio/seed-audio-v1-5) | Seed Audio 1.5 (scene audio, dubbing, translation, stems) | ByteDance |
| [`grok-voice-v3`](audio/grok-voice-v3) | Grok Voice 3.0 (real-time voice agents) | xAI |
| [`suno-v6`](audio/suno-v6) | Suno v6 (v6 / wild / mini) | Suno |
| [`minimax-music-v3`](audio/minimax-music-v3) | MiniMax Music 3.0 (songs + instrumentals, open weights) | MiniMax |
| [`lyria-v3-5`](audio/lyria-v3-5) | Lyria 3.5 (songs + score cues) | Google DeepMind |
| [`sonilo-v1-1`](audio/sonilo-v1-1) | Sonilo v1.1 + Sound Effects 1.0 | Sonilo |
| [`yue-v2`](audio/yue-v2) | YuE2 (lyrics-to-song, open weights) | M-A-P |

## 3D (6)

| Skill | Model | Vendor |
|---|---|---|
| [`meshy-v7`](3d/meshy-v7) | Meshy 7.1 + N1 texture, API v2 | Meshy |
| [`tripo-p2`](3d/tripo-p2) | Tripo Smart Mesh P2.0 (native quads) | Tripo |
| [`tripo-p1`](3d/tripo-p1) | Tripo Smart Mesh P1.0 | Tripo |
| [`rodin-v2-5`](3d/rodin-v2-5) | Rodin Gen-2.5 + Rigging, BANG, PolyGen | Hyper3D (Deemos) |
| [`hy3d-v3-6`](3d/hy3d-v3-6) | Hy3D 3.6 (2M faces, 8K PBR) | Tencent Hunyuan |
| [`hi3d-v1`](3d/hi3d-v1) | Hi3D v1.0 (open-weights geometry refiner) | Hi3D |

## World (1)

| Skill | Model | Vendor |
|---|---|---|
| [`world-labs-atlas`](world/world-labs-atlas) | Atlas + Marble 2 beta tasks | World Labs |

## Installing

A skill is a **folder** containing `SKILL.md` — there is no `.skill` file format. Claude Code,
Cursor and Codex all read that folder from disk; Claude's web and desktop apps take it as a zip.

From the repo root:

```bash
./scripts/install.sh veo-v3              # Claude Code, every project
./scripts/install.sh veo-v3 --cursor     # Cursor
./scripts/install.sh veo-v3 --codex      # Codex
./scripts/package.sh veo-v3              # → dist/veo-v3.zip, for claude.ai / ChatGPT
```

Or copy it yourself — `cp -r skills/video/veo-v3 ~/.claude/skills/`. Note that Claude Code and
Codex only look **one level deep**, so the skill folder goes in directly; the category dirs (`image/`,
`video/`, `audio/`, `3d/`, `world/`) do not come along. That is all `install.sh` is doing.

The skill triggers on its own `description` — mention the model by name and it loads. Nothing
else to wire up. Full per-tool instructions are in the [root README](../README.md#installing).

## What's in a skill

| File | Role |
|---|---|
| `SKILL.md` | The prompt-craft itself. Frontmatter + body; the body is the instruction set. |
| `best-practices.md` | Longer-form craft guidance, loaded on demand. |
| `examples.md` / `examples.json` / `examples/` | Worked prompts with annotations, sometimes split by mode. |
| `parameters.md` / `parameters.json` | The model's real API surface — enums, ceilings, defaults. |
| `continuity-and-*.md` | How the model holds a character or a look across shots. |
| `schema.json` | Structured-output shape, where the vendor documents one. |
| `README.md` | Build notes: what was researched, what was corrected, what is still open. Present where there was something to record. |

Not every skill has every file — the shape follows what the vendor actually documents.

## A note on scope

These skills deliberately **do not** write output settings into prompt prose — no aspect ratio,
resolution, duration or `--parameters`. Those belong in whatever tool is making the call, not in
the descriptive text. Where a model has meaningful settings, they appear in a separate suggested-
settings section.

---

Built & Maintained by Jason Cozy @ Visual Horizon Studio • MIT License • Please use responsibly
