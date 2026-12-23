# Anime Fight Director

Turn a fight idea into a shot list with precise impact timing, camera moves,
sound cues and a ready prompt for every cut. An open-source skill for
Google Antigravity.

![Demo](demo.gif)

> **About the demo, stated clearly:** This demo video was made in Antigravity
> using Blender together with a large number of skills. Those skills come from
> existing open-source repositories — you will need to download and install
> them in your own Antigravity setup before a video like this can be made.
> The skill count is more than 3,900, around 3,913. Installing this one skill
> alone will not render a video by itself; you also need Blender or another
> video/rendering tool.

## What this skill does

Three things:
1. **Difference analysis** — how closely a finished clip matches the reference, and where it differs
2. **New fight planning** — breaking a fight into short clips/shots, with a prompt for every shot
3. **Continuation** — starting the next shot from the last frame of the previous clip, with a continuity lock

Honest note: this skill does not make video by itself. Rendering needs a
separate tool (Muse Video, Colab Wan 2.2, Blender, or another video model).
The skill gives that tool the right plan and prompts.

## Install

1. Download and unzip the ZIP
2. Copy the `anime-fight-director` folder into your project's `.agents/skills/`
   (for all projects, use `~/.gemini/config/skills/`)
3. Make sure `SKILL.md` sits directly inside the skill folder

## Try your first scene

Open a new conversation in Antigravity and paste:

```
/anime-fight-director Plan a 10-second duel on a salt pier. A courier with a
hooked staff must get past a guard. Show the fighters swapping sides. Use
sound effects only. Save the shot sheet.
```

## Why it is different

Most fight skills are English-only and often need paid credits. This one
explains in Hinglish, works with free tools (Muse Video / Colab Wan /
Blender), and is built for dialogue-free brutal anime fights — with a
continuity lock (clothes, hair, form, injuries) and a quality checklist.

## License

MIT — use it, change it, share it freely. Just keep the license note.

## Roadmap

- v1: shot list, prompts, continuity lock, quality checklist (this launch)
- v2: connect a video engine (not yet — v1 first)
- v2 idea: connect a video generation tool to the skill so a shot sheet can
  become a clip directly.
