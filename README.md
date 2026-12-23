# Anime Fight Director

Turn a fight idea into a shot list with precise impact timing, camera moves,
sound cues and a ready prompt for every cut. An open-source skill for
Google Antigravity.

![Demo](demo.gif)

> **Demo ke baare me saaf baat:** Ye demo video Antigravity me Blender ka
> istemal karke aur bahut saari skills ka use karke banaya gaya hai. Wo skills
> pehle se maujood open-source repositories se aati hain — un sab ko aapko
> apne Antigravity me download/install karna padega, tabhi aisa video banega.
> Skills ki ginti 3,900 se zyada hai, lagbhag 3,913 ke aas-paas. Sirf ye ek
> skill install karne se video apne aap nahi banega; rendering ke liye Blender
> ya koi aur video tool bhi lagega.

## Ye skill kya karti hai

Teen kaam:
1. **Difference analysis** — bana hua clip reference se kitna milta hai, kahan alag hai
2. **Nayi fight ki planning** — fight ko chhote clips/shots me todna, har shot ka prompt
3. **Continuation** — pichhle clip ke aakhiri frame se agla shot shuru karna, continuity lock ke saath

Sach: ye skill khud video nahi banati. Rendering ke liye alag tool lagega
(Muse Video, Colab Wan 2.2, ya koi aur video model). Skill us tool ko sahi
plan aur prompt deti hai.

## Install

1. ZIP download karke kholo
2. `anime-fight-director` folder ko apne project ke `.agents/skills/` me copy karo
   (sab projects ke liye `~/.gemini/config/skills/`)
3. Check karo ki `SKILL.md` seedha skill folder ke andar hai

## Pehla scene try karo

Antigravity me nayi conversation kholo aur ye paste karo:

```
/anime-fight-director Plan a 10-second duel on a salt pier. A courier with a
hooked staff must get past a guard. Show the fighters swapping sides. Use
sound effects only. Save the shot sheet.
```

## Hinglish angle (alag baat)

Baaki fight skills English me hain aur aksar paid credits maangti hain.
Ye wali Hinglish me samjhati hai, free tools (Muse Video / Colab Wan) par
chalti hai, aur dialogue-free brutal anime fight ke liye bani hai —
continuity lock (kapde, baal, form, chot) aur quality checklist ke saath.

## License

MIT — free use karo, badlo, baanto. Bas license note rehne do.

---

## Repo description (GitHub par ye likhna hai)

Open-source Antigravity skill that turns an anime fight idea into a shot list
with impact timing, camera moves, sound cues and ready prompts. Hinglish-friendly,
works with free video tools.

## Topics / tags

antigravity, ai-agents, agent-skills, anime, ai-video, prompt-engineering,
fight-choreography, open-source, hinglish, video-generation

## Roadmap

- v1: shot list, prompts, continuity lock, quality checklist (ye launch hai)
- v2: video engine jodna (abhi nahi, pehle v1 launch)

- v2 idea (Znshami): Muse video generation tool ko skill me jodna, taaki shot sheet se seedha clip bane.
