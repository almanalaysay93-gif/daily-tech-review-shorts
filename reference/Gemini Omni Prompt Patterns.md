---
date: 2026-06-26
type: note
tags:
  - note
  - reference
  - gemini-omni
  - prompting
  - dtr
ai-first: true
source_repo: https://github.com/Anil-matcha/Awesome-Gemini-Omni-API-Prompts
license: CC BY 4.0 (Anil-matcha, community-maintained)
confidence: high
---

> **For future Claude:** Reference patterns for writing Google **Gemini Omni** video prompts (text-to-video, image-to-video, video-edit). Distilled from the Awesome-Gemini-Omni-API-Prompts repo. Use this when generating or fixing I2V/T2V prompts — especially for the **Daily Tech Review** Shorts agent, whose prompts target Omni. Source is CC BY 4.0; keep attribution if reused.

## What Omni actually wants (rules that matter for DTR)

1. **Lead with cinematography vocab** — lens (35mm, anamorphic, macro), camera move (dolly-in, crane, Steadicam, locked-off, slider, orbit), lighting (golden hour, volumetric, hard rim).
2. **Order = Subject → Motion → Camera → Mood.** Keep each layer explicit; Omni follows multi-clause prompts reliably.
3. **Anchor identity with reference images.** Phrase it plainly: *"use the attached image as the subject, preserve face/label/colorway exactly."* For DTR: image 1 = presenter face/body/clothes, image 2 = the gadget.
4. **Timestamp cut-lists DO work in ONE clip.** `0–4s wide shot, 4–8s push-in, 8–12s close-up` gives Omni a cut list it follows — internal cuts are NOT a limitation (corrects earlier assumption). Durations allowed: **4 | 6 | 8 | 10s**.
5. **Repeat the identity descriptor per scene block** ("same woman in the same red coat") instead of relying on coreference.
6. **State aspect ratio in the prompt too** ("9:16 vertical") as backup even when set via API.
7. **Negatives work, keep them short** — `no captions, no watermark, no morphing`. A 400-word negative wall dilutes the signal; trim to the few that matter.
8. **For edits, isolate the change** — *"keep everything identical except…"* beats re-describing the whole scene.
9. **Audio / lip-sync:** pass `audio_ids` (voice names, up to 3). Channel voice **`aoede`** is a valid Omni voice. Mouth shapes sync to provided audio; dialogue should fit the clip length (≈12–15 words / 8s reads cleanly).
10. **Anti-pattern for Omni:** PTCEF / "Act as a director" / "Exemplars" / "Format: deliver the video" scaffolding — that's a *text-LLM* structure. Omni flattens it to a descriptive blob, so the meta-instructions become noise. Write a tight descriptive paragraph, not a labeled spec.

## API quick facts (MuAPI — only Omni API provider, as of 2026-06)

- Endpoints: `gemini-omni-text-to-video`, `-image-to-video`, `-video-edit`, `-audio`, `-character`.
- Params: `duration` 4|6|8|10 (default 8) · `aspect_ratio` 16:9|9:16 · `resolution` 720p|1080p|4k · `audio_ids` (≤3) · `image_urls` (I2V: 1–5, ≤20MB each) · `seed`.
- Submit → poll: `POST .../{endpoint}` returns `{request_id}`; `GET .../predictions/{id}/result` until `status == completed`.
- Voices include: aoede, kore, puck, charon, leda, zephyr, fenrir… (30 total).

## Canonical I2V phrasing patterns (lift verbatim)

- Reanimate a portrait: *"Using the attached image as the first frame, animate the subject with subtle natural motion… do not change facial structure or clothing."*
- Product fidelity: *"Use the attached product image as the subject… match exact product geometry, label, and color… no morphing or warping."*
- Multi-shot from one ref: *"Generate three connected shots, same person in all three, identical face, hair, and wardrobe throughout: 1) 0–4s … 2) 4–8s … 3) 8–12s …"*

Source: https://github.com/Anil-matcha/Awesome-Gemini-Omni-API-Prompts (CC BY 4.0). Linked from [[daily-tech-review]] agent.
