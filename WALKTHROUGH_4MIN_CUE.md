# Tight 4-Minute Walkthrough Cue Sheet (`~4:15` Total — Strictly `<= 5:00`)

> **Why this structure:** The Assignment 2 grader confirmed you already explained the 6 stages well, and specifically wants **(1) deeper explanation of ONE hard technical/creative decision**, and **(2) live editing ONE shot in `storyboard.json`, rerunning, and showing that ONLY that shot regenerates.**  
> **Before pressing Record:**  
> 1. Open VS Code in `D:\TRP\AI-Content Generation\heritage-short\` with PowerShell terminal active (`.\.venv\Scripts\Activate.ps1` -> see `(.venv)`).  
> 2. Have these **5 tabs** ready: `ARCHITECTURE.png`, `FAILURES.md`, `storyboard.json` (already scrolled near line `112`), `runs.jsonl`, and `outputs/final/film_9x16.mp4`.

---

## Part 1: Fast Architecture Recap (`0:00 – 0:45`)

`[SHOW ON SCREEN: ARCHITECTURE.png]`

> "Hi, I'm **Yoseph**, and this is my pipeline for **'Keeper of the Hyenas: A Night in Harar'** — a 75-second Amharic heritage short film exported in both **`9:16`** and **`16:9`** at **`$0.00` API spend**."
>
> "Everything runs from one command — **`python -m pipeline.run`** — driven by a single validated contract, **`storyboard.json`**, across six stages: **`validate`**, **`narration`** (Gemini TTS), **`keyframes`** (curated stills + FLUX.2), **`music`** (`MusicGen-small`), **`shots`** (`4x` FFmpeg motion / Wan 2.2), and **`assemble`** (sidechain ducking, `-14 LUFS`, subtitles, and an AI disclosure end card)."

---

## Part 2: ONE Hard Decision in Depth (`0:45 – 2:15`)

`[SHOW ON SCREEN: Open FAILURES.md around FAIL-05 and FAIL-06, then scroll briefly to COSTS.md or DESIGN.md EXP-12]`

> "The hardest engineering decision was **how to handle multi-stage free-tier limits and visual consistency without stalling before deadline or dropping quality**."
>
> "First, on visuals (`FAIL-05`): when I passed my two-person golden reference image (`input_image_0`) to every `FLUX.2 klein 4B` prompt, the model forced every close-up and insert shot into the exact same wide camera framing. My trade-off was splitting shots cleanly via `SHOT_EDIT_REFS`: locking 6 curated Harar stills and gating image-to-image conditioning strictly to matching compositions (`shot_04` and `shot_06`), paired with ungraded 35mm prompts so lighting and Elder Umar's face stayed consistent."
>
> "Second, on submission-day compute (`FAIL-06`): Kaggle `T4` queues stalled past `90` minutes, Colab had no free GPU backend, Hugging Face `ACE-Step` had generation disabled, and my laptop only has a `2 GB MX450`. Instead of rewriting the pipeline, our `storyboard.json` stage boundaries let me keep the Wan 2.2 Kaggle script intact while switching execution cleanly to **`facebook/musicgen-small` on CPU** (generating 3 candidates and auditioning `candidate_03` quietly under narration) and **`4x`-supersampled shot-matched FFmpeg camera motion** in `shots.py` — giving deterministic `24 fps` delivery with zero paid compute."

---

## Part 3: Live Single-Shot Edit & Regeneration Proof (`2:15 – 4:15`)

`[SHOW ON SCREEN: Click PowerShell terminal with (.venv) active]`

> "Now let's prove our deterministic **SHA-256 caching** live. Every stage writes `.sha256` sidecars hashing each shot's inputs. First, with nothing changed, I'll run `pipeline.shots`:"

`[TYPE & RUN IN TERMINAL:]`
```powershell
python -m pipeline.shots
```

> "Look at the output: `shot_01` through `shot_08` all print **`cache hit (skipping)`** in under a second."

`[SHOW ON SCREEN: Click storyboard.json tab at line 112 (shot_06 -> "camera_motion")]`

> "Now I'll edit **just one shot** in **`storyboard.json`**. Here at line `112` on **`shot_06`**, I'll change `camera_motion` from `'subtle nod'` to `'gentle nod'` — and press **`Ctrl + S`** to save."

`[EDIT LINE 112 -> SAVE Ctrl+S -> SWITCH BACK TO TERMINAL -> RUN:]`
```powershell
python -m pipeline.shots --fallback-ken-burns
```
*(Wait ~5 seconds while ONLY `shot_06` renders on screen! Do NOT pause or cut the video here — showing the 5-second render live is huge proof!)*

> "Look right here in the terminal: **`shot_01` through `shot_05`, `shot_07`, and `shot_08` all skipped on cache**, and **ONLY `shot_06` regenerated**, because only its SHA-256 input hash changed."

`[TYPE & RUN IN TERMINAL:]`
```powershell
Get-Content runs.jsonl -Tail 2
```

> "And checking **`runs.jsonl`** confirms the single new logged execution for **`shot_06`** with model, parameters, seed, and latency."

`[SHOW ON SCREEN: Play the last ~4 seconds of outputs/final/film_9x16.mp4 showing subtitles + the Made with AI closing end card]`

> "And here is our final export with the bilingual opening title, Amharic narration, English subtitles, and the **Made with AI** disclosure end card. Thanks for watching!"

---

## Right After Recording (`DO NOT READ ON CAMERA`)
Reset your live test edit so the local folder matches GitHub cleanly:
```powershell
git checkout storyboard.json runs.jsonl outputs/shots/shot_06.mp4 outputs/shots/shot_06.sha256
```
