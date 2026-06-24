---
description: Daily Tech Review — generate a Shorts prompt-pack (title, description, 3 image + 3 PTCEF video prompts) for a gadget via the daily-tech-review subagent
argument-hint: [gadget name] — [description / specs]
---

Launch the **daily-tech-review** subagent (Agent tool, `subagent_type: daily-tech-review`) to produce the full Daily Tech Review Shorts prompt-pack.

Gadget input (pass through verbatim):

$ARGUMENTS

Rules:
- If `$ARGUMENTS` has only a gadget name and no description, ask once for the description, then launch.
- Let the subagent run its own flow: read Obsidian channel memory → generate the four-section `.md` (Title · Description · Image Prompts 1–3 · I2V Prompts 4–6 in PTCEF form) → append to memory.
- Relay the subagent's returned `.md` file to me exactly as produced — no extra commentary.
