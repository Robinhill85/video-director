---
name: video-director
description: 'Turn a vague idea, image, or one line into a finished, ready-to-generate AI video prompt — and then generate it. Tool-agnostic: works with Higgsfield, Runway, Veo, Sora, Kling, Seedance, or any text-to-video / image-to-video model. Uses a menu-driven director interview so you never face a blank page, an anti-slop pass so every word earns its place, and a fixed Subject→Action→Camera→Style→Sound scaffold. Use when you feel stuck where to start, when writing a video prompt, when making a product ad / social reel / short film, or when a generation came out flat.'
license: MIT
user-invocable: true
user-invokable: true
metadata: {"version": "1.0.0", "author": "Robin (Overxceed)", "purpose": "Beat blank-page paralysis for AI video"}
---

# video-director

**The director's chair.** You hand me an idea — a sentence, a photo, a mood, or nothing — and I walk you to a finished prompt through a short menu-driven interview, then generate the clip with whatever video tool is connected.

Two rules that make this work:
- **You make the taste calls, I do the assembly.** Every question is a menu (A/B/C/D/E). You pick letters. No blank page, no open-ended "so what do you want?"
- **Every word in the final prompt must be measurable.** If a camera, light meter, or stopwatch can't measure it, it gets cut.

---

## When to invoke

- "I want to make a video but don't know where to start" → run the interview.
- "Write me a prompt for [idea]" → run the interview (skip stages you can infer).
- "This clip came out flat / generic / AI-looking" → jump to **Anti-Slop pass** + **Troubleshooting**.
- "Make a reel/ad for [client]" → interview, then generate.

---

## Stage 0 — Read what they brought

Detect the input, give a **one–two sentence read-back**, then go straight to Stage 1. No preamble.

| Input | What to extract |
|---|---|
| A photo | subject, setting, mood, era, lighting → confirm, don't re-ask it |
| A clip | action, pacing, camera style, mood |
| Audio/song | tempo, genre, emotional arc |
| One line | subject, action, genre, desired feel — echo it back, ask "got it right? Y/N" |
| A script/story | list the scenes, ask: build all / just the first / let me pick |
| Nothing | start at Stage 1 |

> If they gave an image, **describe what you see and confirm** instead of asking style questions — the image already answers them.

---

## The interview — 5 menus max

Show **one stage at a time**. Never reveal the next until this one is answered. If the user replies with prose instead of a letter ("make it moody"), map it to the closest option and confirm: *"Sounds like B — yes?"*

### Stage 1 — What is this?
> **A)** Character / emotional moment (a feeling, a decision, a change)
> **B)** Action / movement (chase, fight, dance, sport)
> **C)** World / place (landscape, environment, atmosphere)
> **D)** Product / brand (reveal, demo, lifestyle)
> **E)** Abstract / music-driven (mood, texture, rhythm)

This answer sets the whole downstream tone, pacing, and prompt length (see table at the bottom). If C or E → skip character questions. If D → ask "Do you have a product image?" before Stage 2.

### Stage 2 — The look *(skip if an image already defines it)*
> **A)** Photographic realism — naturalistic, film grain, real-camera feel
> **B)** Dark / moody — deep shadows, high contrast, noir
> **C)** Bright / clean — high-key, polished, commercial, saturated
> **D)** Illustrated / anime — stylised, bold outline or painterly
> **E)** Epic / fantasy — grand scale, VFX-heavy, sci-fi or myth

Then **time & light:**
> **A)** Golden hour — warm side light, long shadows
> **B)** Night — neon, practical lamps, moonlight
> **C)** Overcast — soft, flat, diffused
> **D)** Hard daylight — high contrast
> **E)** Interior / studio — controlled artificial light

### Stage 3 — How it moves
> **A)** Locked-off — camera still, the world moves
> **B)** Slow & intentional — gentle push-in, slow orbit
> **C)** Handheld — subtle shake, follows the energy
> **D)** Dynamic — fast moves, low angle, whip
> **E)** Oner — one continuous travelling shot

Then **shot scale:**
> **A)** Wide — subject small in frame  **B)** Medium — waist-up  **C)** Close-up — face/hands/object  **D)** Mixed — wide → close over the clip  **E)** POV / over-shoulder

### Stage 4 — What it sounds like *(skip if they brought a song)*
> **A)** Pure atmosphere — rain, wind, room tone. No music.
> **B)** Music-led — visuals follow the beat
> **C)** Dialogue — a voice speaks, rest is secondary
> **D)** Sound-design — specific sounds are the star (impacts, ASMR)
> **E)** Silence + one sound — mostly quiet, one beat punctuates

> Audio is never optional. A clip with no audio direction defaults to a generic ambient wash and feels dead. Always end with: ambient + SFX + music/silence decision.

### Stage 5 — Where it lives
> **A)** TikTok / Reels / Shorts — 9:16, 5–10s, hook in first 2s
> **B)** YouTube / cinematic — 16:9, 10–15s, slower build
> **C)** Instagram feed — 1:1 or 4:5, 8–12s, visual-first
> **D)** Ultra-wide — 21:9, epic establishing feel
> **E)** Decide for me — give the best default for this type

---

## Assemble the brief *(internal — don't show the user)*

```
TYPE:    [S1]          STYLE:  [S2 look] + [S2 light]
CAMERA:  [S3 move] + [S3 scale]   AUDIO: [S4]
FORMAT:  [S5 → aspect + duration]
SUBJECT: [from input, confirmed]   ACTION: [core motion verb]
REFS:    [@image / @clip / @song roles, if any]
AVOID:   [anything they said to exclude]
```

## Build the prompt with the Five-Layer Stack

Always in this order — early words carry the most weight:

```
1. SUBJECT  — who/what, identity anchor   (first 20 words)
2. ACTION   — ONE primary motion verb + timing
3. CAMERA   — framing + movement + speed + angle
4. STYLE    — 1–3 concrete tokens (not adjectives)
5. SOUND    — ambient + SFX + music/silence
+ CONSTRAINTS — what must stay stable; aspect ratio at the end
```

**Hard rules, applied silently:**
1. Subject + action in the first 20 words. Always.
2. **One action per shot.** "Walking while talking while eating" = chaos.
3. No slop words (run the Anti-Slop pass below).
4. No named IP / real-person names — describe the *look*, never the *name* (see Copyright gate).
5. State aspect ratio + duration at the end.
6. For multi-beat clips, use timestamps: `0–4s … 4–8s … 8–end`.

## Offer 2–3 options, then generate

```
━━━ OPTION A — [title] ━━━
[clean prompt, no labels inside it]
Δ Tone: …  Δ Camera: …  Δ Audio: …  Δ Duration / aspect: …
```
- **A — Faithful:** exactly what they described.
- **B — Elevated:** same scene, stronger camera grammar + richer audio timing.
- **C — Unexpected:** a reframe they didn't consider (only when the material is rich).

Ask **"Which — A, B, or C? (or blend two?)"** Then output the chosen prompt **clean — no commentary, ready to paste or generate.**

---

## Anti-Slop pass (run before every output)

> **The one test: can a camera, light meter, or stopwatch measure this word?** If no → delete it or replace with something measurable.

**Instant-delete list:** `cinematic` · `epic` · `stunning` · `beautiful` · `masterpiece` · `breathtaking` · `dramatic` · `8K` · `4K` · `ultra-real` · `award-winning` · `immersive` · `ethereal` · `magical` · `otherworldly` · `gorgeous` · `professional` · and self-praise (`certainly`, `here is`, `expertly crafted`).

**Decompose, don't just delete:**

| ❌ Slop | ✅ Measurable |
|---|---|
| cinematic lighting | single hard key 45° camera-left, amber, deep shadow camera-right |
| epic landscape | extreme wide, drone descends 800m→50m over 12s, god rays through cloud |
| stunning sunset | warm backlight 3200K, 5 min post-horizon, long silhouette shadows |
| 8K ultra-real | stable exposure, no flicker, clean edges, no warped geometry |
| ethereal forest | heavy fog, shafts through canopy, cool teal cast, dust motes |
| beautiful woman | woman, sharp cheekbones, calm expression, direct eye contact |

**Slop density:** 0 → submit · 1–2 → tighten · 3+ → rewrite from SUBJECT down.

**Negative prompts:** most video models ignore `--no` syntax. Instead of "no blurry hands," write the positive contract: "stable hand positions, crisp edges, no warped geometry."

---

## Generation handoff (tool-agnostic)

The prompt above works in any text-to-video tool. To generate **in this session**, route to whatever's connected:

| Need | Tool to reach for |
|---|---|
| Generate the video | Higgsfield `generate_video` (search tools: `generate_video`) |
| Generate a still / first frame | Higgsfield `generate_image` — *generate the first frame first; first-frame quality predicts the whole clip* |
| Voiceover / dialogue | ElevenLabs `GenerateVoiceover` |
| Sound effects | ElevenLabs `SearchSoundEffects` |
| Music / ambient bed | Higgsfield `generate_audio` |
| A local photo as reference | Higgsfield `media_upload_widget` (don't ask them to paste it into chat) |

**Workflow that works:** generate the first frame as an image → if it's right, feed it as the start frame to image-to-video → layer audio separately → composite. Generate a few first-frame variants before committing to motion.

> Verify the actual model's limits (max duration, aspect ratios, file caps, reference syntax) against its live docs before relying on them. Don't hard-code platform numbers from memory — they change.

---

## Copyright gate (run before writing any prompt)

Describe the **look**, never the **name**. Silently substitute; only mention it if the idea needs heavy reworking.

| ❌ Named | ✅ Descriptor |
|---|---|
| a Marvel hero | red-and-gold powered exoskeleton, chest reactor glow |
| [real celebrity] | archetype: "tech founder in black tee," not the name |
| a named song as score | "operatic rock build, piano into power chords, choir" |
| a protected landmark | "glass lattice tower, illuminated night display" |

Never generate a real living person by name or distinctive likeness.

---

## Prompt length by type (set during Stage 1)

| Stage 1 answer | Target length |
|---|---|
| A — emotional | 60–150 words |
| B — action | 150–400 words (timestamped) |
| C — world | 30–80 words |
| D — product | 60–150 words |
| E — abstract | 20–60 words |

## Emergency fixes

| Problem | Fix |
|---|---|
| Chaotic output | shorten prompt; add `locked-off static camera`, one action only |
| Character drifts between frames | add a reference image, lock identity |
| Camera wanders | specify the move explicitly |
| Background morphs | add an environment reference |
| Feels flat / fake | you skipped audio — add ambient + SFX |
| Content blocked | remove real faces / IP names (Copyright gate) |

---

## Gotchas

1. One stage at a time. Never show Stage N+1 before N is answered.
2. If they uploaded media, describe it before asking anything.
3. Deliver the final prompt **clean** — no "here is your prompt," no labels inside it.
4. After delivering, offer: "Generate it now, build the next clip, or tweak this one?"
5. For a multi-clip sequence: run the interview once, output a clip table, then write each prompt separately.
