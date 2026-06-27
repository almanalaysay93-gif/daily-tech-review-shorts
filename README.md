# Daily Tech Review — Shorts Prompt-Pack System

A prompt-generation system for producing 30-second vertical tech-review Shorts (TikTok / Reels / YouTube Shorts), built from three 10-second multi-angle Gemini Omni clips with a single locked **female** AI presenter.

It writes **text prompts only** — a title, a description, three image (hero still) prompts, and three image-to-video (I2V) prompts. A human renders the stills, then feeds each still into its paired I2V prompt. The system never renders media itself.

## What's inside

| Path | What it is |
|------|------------|
| `.claude/agents/daily-tech-review.md` | **Claude Code subagent.** Self-contained generator: female presenter lock, 28-words/clip wall-to-wall dialogue, scriptwriting layer (DR/PAS + Triple Hook + copywriting craft), Gemini-Omni-native prose video prompts, and Obsidian-vault memory. |
| `.claude/commands/DTR.md` | **`/DTR` slash command.** Thin wrapper that launches the subagent. |
| `gem/Daily-Tech-Review-Gemini-Omni-v12.md` | **Gemini Gem system prompt (v12).** Standalone version of the same spec for pasting into a Gemini Gem. |
| `reference/Gemini Omni Prompt Patterns.md` | **Omni prompt reference.** What Gemini Omni actually wants (prose not PTCEF, short negatives, cut-lists, durations, voices). Distilled from the Awesome-Gemini-Omni-API-Prompts repo (CC BY 4.0). |
| `reference/Triple Hook Method.md` | **Retention reference.** Context → Lean → Contrarian Snapback hook architecture + Hook/Hold Rate benchmarks + pattern interrupts. Drives Clip 1. |

## Core rules (the locks)

- **Presenter is FEMALE** — a single locked woman + locked female voice (`aoede`) across every clip and episode.
- **Reference-image only for appearance** — image prompts anchor face / body / clothes / hair / expression to the uploaded reference image and never invent outfit, hairstyle, or expression details.
- **Dialogue = 28 words per 10s clip**, split into three ~9/10/9-word per-shot beats, spoken **once** (no loop/repeat), filling the clip with **no dead air** (continuous speech + motion; final frame lands mid-word/mid-gesture). `~40` words is Omni's hard ceiling.
- **Clip 1 = Triple Hook** — Context (question hook) → Lean (curiosity gap) → Contrarian Snapback. Close on the **"yellow basket"** TikTok-Shop CTA.
- **Multi-angle** — each 10s clip = 3 frontal internal angles, hard cuts at ~3.3s; nine angles across the Short.
- **Photoreal, zero baked effects** — all effects go to post; voice-led, **no music**.
- **I2V prompts are Gemini-Omni-native prose** — one tight descriptive paragraph each (NOT PTCEF), every prompt opening with the reference-image line and closing with a single short negative.

## Skills used

- **copywriting** (`coreyhaines31/marketingskills`) — conversion-copy craft applied to the dialogue. Install: `npx -y skills add coreyhaines31/marketingskills --skill copywriting --agent claude-code`. Not redistributed here (third-party, CC BY).

## Usage (Claude Code)

1. Copy `.claude/agents/` and `.claude/commands/` into your project (or `~/.claude/`).
2. Restart Claude Code so the agent and command load.
3. Run:

   ```
   /DTR <gadget name> — <description / specs>
   ```

The subagent reads channel memory in Obsidian (`Daily Tech Review/_channel-memory.md`), generates the four-section `.md` pack, saves it to `Daily Tech Review/Episodes/`, opens it in Obsidian, and logs the episode back to memory.

## Usage (Gemini Gem)

Paste the JSON block from `gem/Daily-Tech-Review-Gemini-Omni-v12.md` as the Gem's system instructions, then trigger with a gadget name + description.

## Memory

The agent keeps channel continuity in an Obsidian note: locked `voice_id`, presenter, studio, used hooks, and an episode log. Edit that note to change locked assets; the agent reuses them verbatim on every run.
