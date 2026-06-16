# 🎬 video-director

A tool-agnostic AI-video skill that beats blank-page paralysis. Hand it a vague idea, a photo, a song, or nothing — it runs a short menu-driven director interview, writes a measurable prompt, and generates the clip with whatever video tool is connected (Higgsfield, Runway, Veo, Sora, Kling, Seedance, …).

## Why

Most AI-video frustration is *"I don't know where to start."* This skill never asks an open-ended question — every step is an A/B/C/D/E menu. You pick letters; it does the assembly. Then it strips every unmeasurable word ("cinematic," "stunning," "epic") so the prompt actually controls the model.

## What it does

- **Director interview** — 5 menus max (type → look → motion → sound → format), then 2–3 finished prompt options.
- **Anti-slop pass** — *"can a camera, light meter, or stopwatch measure this word?"* If not, it's cut or decomposed into something the model can act on.
- **Five-Layer scaffold** — Subject → Action → Camera → Style → Sound, audio never optional.
- **Generation handoff** — routes to your connected tools for video, stills, voiceover, SFX, and music.
- **Copyright gate** — describe the look, never the name.

## Install

Copy `SKILL.md` into your agent's skills directory:

```bash
# Claude Code
cp -r video-director ~/.claude/skills/

# or symlink to keep it in sync with this repo
ln -s "$(pwd)" ~/.claude/skills/video-director
```

Then invoke it by name (`/video-director`) or just say *"I want to make a video but don't know where to start."*

## Design notes

This is a lean rewrite of the ideas in [Emily2040/seedance-2.0](https://github.com/Emily2040/seedance-2.0) — keeping the three things that transfer to **any** model (the menu interview, the measurability test, the audio-first scaffold) and dropping everything hard-wired to one platform, plus any unverified platform claims. Verify a model's real limits against its live docs before relying on them.

## License

MIT
