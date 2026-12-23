---
name: anime-fight-director
description: Direct anime-style fight scenes for AI video generation. Breaks a fight into short clips, writes a ready video prompt per clip, locks character continuity, and checks quality against a reference. Use when the user wants an anime fight video, fight choreography, or fight clip prompts.
---

# Anime Fight Director

## The honest limit first

This skill does not make video by itself. Rendering needs a generation or
rendering tool (Muse Video, Colab Wan 2.2, Blender, or another video model).
The skill gives that tool the right plan and ready prompts, so the fight
comes out the way it was imagined.

## When to use it

- The user wants to make an anime fight video
- A fight scene/clip prompt is needed
- A finished clip needs checking against a reference

## Method

### 1. Character lock (first of all)
Write one fixed sheet per fighter and repeat it in every clip:
- Hair (colour, style), clothes (colour, design), form/power-up state
- Injuries/blood/dirt state — it advances clip by clip, never resets
- Weapon/aura colour

### 2. Break the fight into short clips
- One clip = one action beat (attack, defence, clash, fall, rise)
- Keep clips 5–10 seconds; longer clips distort faces and hands
- Each clip's first frame should match the previous clip's last frame

### 3. A ready prompt for every clip
Every prompt must include:
- Shot size (wide / medium / close-up) and camera move (only one move)
- The action in one clear line: who does what, to whom
- Speed lines, an impact frame (one white/black flash frame on clash), wind/dust
- Background lock (same place, same light)
- Negative: no extra limbs, no face change, no costume change, no text

### 4. Camera rules
- Big clash = wide shot, then a close-up reaction
- Fast attack = side tracking or low angle
- After every 2–3 clips, one breathing moment (reaction, silence) — otherwise the fight gets tiring
- For a dialogue-free fight, sound is only impacts, wind, breath, music

### 5. Quality checklist (after the clip is made)
- Are the face and clothes the same as the previous clip?
- Are hands and feet correct, with nothing extra?
- Is the impact visible (dust, shake, reaction)?
- Is the background the same?
- Does the pacing match the reference?
Remake only the clip that fails, not the whole fight.

## Existing skills (prior art) and this skill's different angle

Similar skills already exist on GitHub, so never copy anyone's skill:
- pixelab-ch/higgsfield-skills — anime-action and fight-scenes (needs Higgsfield credits)
- AndyWolfZwei/awesome-kling-4.5-prompts — Kling prompt director, installs in Antigravity
- zysilm/ai-video-producer-skill — Wan 2.2 + ComfyUI local
- itsmesujan/universal-ai-filmmaker — anime mode + action choreography references
- lazyboy1234/anime-edit — footage editing, not generation

This skill's different angle: it explains in Hinglish, works with free tools
(Muse Video / Colab Wan / Blender), and is built for dialogue-free brutal
anime fights with a continuity lock and quality checklist.

## Output format

1. Character lock sheet
2. Clip list (number, beat, duration)
3. A ready prompt for every clip (copy-paste ready)
4. Quality checklist
