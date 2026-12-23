---
name: anime-fight-director
description: Direct anime-style fight scenes for AI video generation. Breaks a fight into short clips, writes a ready video prompt per clip, locks character continuity, and checks quality against a reference. Use when the user wants an anime fight video, fight choreography, or fight clip prompts.
---

# Anime Fight Director

## Sach pehle (honest limit)

Ye skill khud video nahi banati. Video banane ke liye generation tool lagega
(Muse Video, Colab Wan 2.2, ya koi aur video model). Ye skill us tool ko
sahi plan aur ready prompt degi, taaki fight waisa bane jaisa socha tha.

## Kab use karein

- User anime fight video banana chahta hai
- Fight ka scene/clip prompt chahiye
- Bana hua clip reference se kitna milta hai, ye check karna hai

## Tareeka

### 1. Character lock (sabse pehle)
Har fighter ke liye ek fixed sheet likho aur har clip me wahi dohrao:
- Baal (rang, style), kapde (rang, design), form/power-up state
- Chot/khoon/mitti ki haalat — clip dar clip aage badhe, reset na ho
- Hathiyaar/aura ka rang

### 2. Fight ko chhote clips me todo
- Ek clip = ek action beat (hamla, bachaav, takkar, girna, uthna)
- Clip 5–10 second ka rakho; lamba clip = chehra/haath bigadta hai
- Har clip ka pehla frame pichhle clip ke aakhiri frame se mile

### 3. Har clip ka ready prompt
Har prompt me ye sab ho:
- Shot size (wide / medium / close-up) aur camera move (ek hi move)
- Action ek line me, saaf: kaun, kya, kis par
- Speed lines, impact frame (takkar par ek safed/kala flash frame), hawa/dhool
- Background lock (wahi jagah, wahi roshni)
- Negative: no extra limbs, no face change, no costume change, no text

### 4. Camera ke niyam
- Badi takkar = wide shot, phir close-up reaction
- Tez hamla = side tracking ya low angle
- Har 2–3 clip ke baad ek saans wala pal (reaction, khamoshi) — warna fight thak jati hai
- Dialogue-free fight ho to awaaz sirf takkar, hawa, saans, music

### 5. Quality checklist (clip banne ke baad)
- Chehra aur kapde pichhle clip jaise hain?
- Haath-pair sahi hain, extra to nahi?
- Takkar ka asar dikha (dhool, hilna, reaction)?
- Background wahi hai?
- Reference se pacing milti hai?
Jo fail ho, sirf wahi clip dobara banao, poori fight nahi.

## Pehle se maujood skills (prior art) aur is skill ka alag angle

GitHub par aisi skills pehle se hain, isliye kisi ki skill copy mat karo:
- pixelab-ch/higgsfield-skills — anime-action aur fight-scenes (Higgsfield credits lagte hain)
- AndyWolfZwei/awesome-kling-4.5-prompts — Kling prompt director, Antigravity me install hoti hai
- zysilm/ai-video-producer-skill — Wan 2.2 + ComfyUI local
- itsmesujan/universal-ai-filmmaker — anime mode + action choreography references
- lazyboy1234/anime-edit — footage edit, generation nahi

Is skill ka alag angle: Hinglish me samjhane wali, free tools (Muse Video /
Colab Wan) par chalne wali, dialogue-free brutal anime fight ke liye
continuity-lock aur quality checklist wali.

## Output format

1. Character lock sheet
2. Clip list (number, beat, samay)
3. Har clip ka ready prompt (copy-paste wala)
4. Quality checklist
