# pixverse-v5 — build notes

Human-facing build notes.

---

## Version History

### v1.0 (2026-03-03)
- Initial production version
- Covers text-to-video, image-to-video, and effects modes
- Sequential parsing formula (subject-first priority)
- Multi-shot cinematic mode integration
- Native audio with dialogue lip sync
- Thinking type prompt optimization strategy
- Resolution-duration constraint validation
- 6 example scenarios across mixed project types
- Full JSON schema with validation
- Designed for structured pipeline integration
- Compatible with both V5.5 and V5.6

---

## Verified claims

### Native audio (`generate_audio_switch`), checked 2026-12-04
A test run came back silent, which raised the question of whether V5.5 can generate audio at all.
It can. `generate_audio_switch` (boolean, default `false`) is a documented V5.5 parameter that
generates BGM, SFX and dialogue with the video in one request. It works for text-to-video,
image-to-video and transition, but not for extend, and it can't be combined with `template_id`.
- PixVerse Platform Docs, V5.5: https://docs.platform.pixverse.ai/our-latest-version-v5-5-1810189m0
- Magnific API reference, PixVerse V5.5 text-to-video: https://docs.magnific.com/api-reference/text-to-video/pixverse-v5-5/overview

The silent renders came from audio being switched off in the test setup, not from a missing
capability. Some host catalogues don't show the switch, so if a platform doesn't expose it,
add audio in a separate step.

## Metadata
- **Model:** PixVerse V5.5
- **SKILL Version:** 1.0
- **Model Version:** V5.5 (also compatible with V5.6)
- **Last Updated:** 2026-03-03
- **Status:** production
- **Category:** video-generation
- **Modes:** text-to-video, image-to-video, effects

---

Built & Maintained by Jason Cozy @ Visual Horizon Studio • MIT License • Please use responsibly
