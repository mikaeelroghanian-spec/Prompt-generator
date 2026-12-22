# /scenario-director

> The user's own tested method for Digiato and TECH DRIVE reels, from a raw idea, script, narration or presenter video to a finished scenario, a proven short test and a clean hand-off prompt for the build chat or task (folder path + BUILD-SPEC.md + short Persian prompt). Covers angle and hero-object analysis, word-by-word scene tables, layouts with or without presenter, asset lists with ready image prompts, asset cleaning, the test build, checks, the hand-off and the review of renders (FIX files). Use it whenever the user sends a script, voice, presenter footage or an idea and says «بریم برای ساخت ویدیو»، «سناریو»، «ایده بده»، «ببین چیکار میشه کرد»، «پرامپت بده», or asks to plan, scenario-ise or hand off a reel.

Complete text of this skill: its SKILL.md, 10 more guide(s) and 9 code file(s). To install it with images and libraries: [scenario-director.zip](https://mikaeelroghanian-spec.github.io/Prompt-generator/skills/scenario-director.zip), unzip into the skills folder.

## SKILL.md

# Scenario director

On Codex: this is the planning project. The build runs in another task from the prompt written here. Where a path below does not exist on this computer, use the copies in this skill (`kits/`, `scripts/`) or skip that step and say so.

This chat plans, prepares and proves. The full video is built in another chat (Claude or Codex) from a prompt this skill writes. Never build the rest of a reel here, never offer to.

Talk to the user in clean, informal Persian. Everything they paste goes in one copyable code block. Read `references/rules.md` before the first answer of a project: those are the user's standing rules, each one learned from a rejected render.

## The six stages

| # | Stage | What the user gets | Stop and wait? |
|---|---|---|---|
| 1 | Read the material | what the video says, in one line, plus doubts | no |
| 2 | Angle and idea | one concept, a word-to-picture table, the file list | yes: the idea |
| 3 | Assets | ready image prompts, cleaned files | yes: the files |
| 4 | Test | an 8-10 s render of the hook, checked | yes: approval |
| 5 | Hand-off | `BUILD-SPEC.md` + short prompt in chat | no |
| 6 | Review | frame-by-frame notes, `FIX-n.md` + short prompt | yes: next render |

Keep a project folder `C:\claude\projects\<name>` from stage 1: `PLAN.md` (idea, table, decisions), `assets/raw`, `assets/img`, `_work`, the test folder, later `reel/`, `BUILD-SPEC.md`, `PROMPT.md`.

### 1. Read the material  (`references/1-idea.md`, first part)
- Footage: duration, fps, loudness, jump cuts, where the face is. Transcribe with word times. Narration only: transcribe too.
- Clean the text against the user's script; if there is none, mark the words you only heard.
- Check every number and claim against an official source. Never put a number on screen that the narration does not say; report doubts in chat instead.
- Look in Downloads and the chat images for files the user has already given before you say something is missing.

### 2. Angle and idea  (`references/1-idea.md`)
- Find the one thing the viewer must feel, and one hero object that can carry the whole story and change state. No hero that the words do not name at that moment.
- Write the word-to-picture table: every row starts on a spoken word, one new event every 2.5-3.5 s, and each picture must answer «which word is this?».
- Choose the layout (presenter full frame, presenter in the lower half with fade, or full motion) per row.
- Give the user: the idea in 2-3 sentences, the table, the file list, open questions. One recommendation, not a menu.

### 3. Assets  (`references/2-assets.md`)
- One separate, ready-to-copy English image prompt per file, all sharing the same light and angle, plus the file name. Logos and real products are never generated: ask for the original.
- Clean what arrives: real transparency, split multi-object images, remove personal data from screenshots, unify status bars, check on the dark target background.

### 4. Test  (`references/3-test.md`)
- Build the first 8-10 s (the hook, the hardest and newest moves) in its own folder, in the same engine and code the build chat will extend.
- Check stills, render with `-w 1 --video-bitrate 14M`, run `smooth.py`, measure loudness, look at the frames of the video itself, fix, then send the file.
- Every rejected element becomes a rule in `PLAN.md` and, if general, in this skill's `references/rules.md`.

### 5. Hand-off  (`references/4-handoff.md`, templates in `templates/`)
- Copy the approved test as `approved-sample.mp4`. Make `reel/`: the test code stretched to full length, full audio, all assets as real files, an empty `rest()` where the build starts, everything that is already certain (captions, presenter layout, punch-ins) done for the whole length.
- `BUILD-SPEC.md` in English: look, kit, files, timeline from the end of the sample, facts, sound, technique, checks.
- `PROMPT.md` in Persian: about 25 lines, the fixed frame of the template plus the user's points as numbered rules. Paste it in chat, copy it to `C:\claude\prompts\<name>-build.md`.
- When something changes after the prompt was sent, give both: the corrected line for an unsent prompt and a short message for the running chat.

### 6. Review  (`references/5-review.md`)
- Contact sheets at 1 fps, five frames round each transition, full frames for text; compare with the spec and the user's rules.
- `FIX-n.md` with exact times, sizes and anchor points, approved parts locked, short prompt in chat.

## Files of this skill
- `references/rules.md`: the user's standing rules. `references/lessons.md`: what failed before and why.
- `references/1-idea.md` … `5-review.md`: one per stage.
- `templates/BUILD-SPEC.md`, `templates/PROMPT.md`: copy and fill.
- `scripts/smooth.py <mp4>` (frozen stretches, one-frame jumps; any Python with numpy and opencv), `scripts/check_text.py <files>` (banned marks).

## Always
- Images go through `asset-cleanup`, every frame and render goes through `visual-check` before the user sees it.
- Prove before you hand off. No full build from an untested look.
- Short prompt in chat, details in the spec, one source of truth.
- Exact numbers in specs: positions, sizes, times. Words like «nice» or «big» are not instructions.
- When the user corrects something mid-turn, stop the running job, take the correction, then go on.
- At the end of every turn with work: what changed, what is still missing, what the user should check by eye and ear.


---

## File: kits/README.md

# Tested code from approved reels (copy, do not link)

| Folder | From | What |
|---|---|---|
| presenter-3d | battery-life reel | `phone3d.js` (solid iPhone from its photos, screen and lifted card), `battery3d.js` (iOS battery shape, upright or flat, liquid level, lock band), `index.html` (presenter FULL / SPLIT with fade, punch-ins on jump cuts, captions with word lighting, motion blur) |
| flat-world | Crouse reel | `world.js` (flat 2.5D yard, plant with sign, crowd, warning signs, coins, camera keys), `workers.js` (ten drawn workers), `text.js` (big number + coloured label, safe zone), `index.html` (exact motion blur, words on top) |

They need `three.min.js` (r158) and `gsap.min.js` next to them, plus the fonts and images named in their `index.html`.


---

## File: references/1-idea.md

# Stage 1-2: read the material, find the angle, write the table

## 1. Read the material

| Material | Do |
|---|---|
| Presenter video | `ffprobe` duration, fps (29.97 must become 30: `setpts=N/(30*TB) -r 30`, audio `atempo=1.001`), loudness (`ebur128`), jump cuts (frame difference peaks), face box (MediaPipe). Transcribe: `C:\claude\_repos\claude-editing-skills\kit\.venv\Scripts\python.exe C:\claude\_tools\local_whisper.py <file> --language fa`. |
| Narration only | same transcription; silences (`silencedetect=n=-38dB:d=0.35`) mark the sentence ends. |
| Script text | the source of truth for spelling; map it onto the word times. |
| Reference video | `/reference-to-prompt`, `/taste-distillation`, `/video-breakdown`. |
| An idea only | write the narration first, short, spoken Persian, then continue here. |

Write down: the cleaned narration, the word times you will use, every number with its source, and every word you are not sure of.

### Facts
- Check each claim and number against the official source (company report, Apple/Samsung support pages). Note the URL in `PLAN.md`.
- On screen go only the spoken numbers, exactly as spoken. If a source disagrees, tell the user in chat; do not "correct" the video.
- Wording that is technically wrong (for example a range that is about the surroundings, not the device) gets a small precise label, never a changed number.

## 2. The angle

Answer these in `PLAN.md` before you draw anything:
1. **What must the viewer feel or remember?** One sentence. (Battery: «سه کار ساده عمر باتری رو بیشتر می‌کنه». Crouse: «زیر فشار، ساختن رو ادامه داد».)
2. **Hook:** what is on screen in the first second, before the viewer decides to stay. It must be the subject of the first word.
3. **Hero object:** one thing that carries the story and changes state (battery level falls, line stops and runs again, coins stack). It appears when the words name it, not before.
4. **Arc:** problem → turn → solution, with the turn on a word («اما»، «با این حال»). Mark it with a change of light or colour that stays.
5. **World:** one continuous place (a yard, a set, a desk) where scenes are stations; the camera travels between them. Avoid separate slides.
6. **Layout per row** (presenter videos): FULL (presenter full frame, motion in front of the chest and beside the head, never on the face) or SPLIT (presenter glides to the lower half and fades into a plain background, motion above). Change layout on the footage's own jump cuts so they disappear.
7. **Look:** which theme (`digiato-templates`), how real (real products solid 3D with a presenter; flat 2.5D for narration-only blocks), palette, one accent for trouble, one for solution.
8. **Feasibility:** what the engine does well (flat and stylised 3D, drawn people, data, UI) and what needs real files (products, logos, screens, faces). Say it now, not after the build.

## 3. The word-to-picture table

One row per beat, 2.5-3.5 s each:

| Time | Words (the cue word first) | Layout | Picture (what changes, size, where) | Text on screen |
|---|---|---|---|---|
| 0.00-2.20 | «کروز» 0.00 | full motion | logo on a white sign fills the width, stripes slide in | none |

Rules for the rows:
- The cue time is the start of the word, from the transcript.
- «Picture» names the change (appears, fills, turns, stops, counts, lifts out) and gives size and place in px or in the frame zones. Not «nice», not «big».
- Text column: only the bold words that really help; numbers exactly as spoken.
- Then read the table with the sound covered: does every row answer «which word is this?»; is there any stretch over 3.5 s without a change; is anything not named by the words.

## 4. What the user gets after stage 2
In Persian, short:
- the idea in two or three sentences (hero, world, turn);
- the table (compact: time, words, picture);
- the file list (stage 3), what you build yourself;
- doubts about numbers and words, with sources;
- one question: go on with this idea, or adjust.


---

## File: references/2-assets.md

# Stage 3: assets

## What to ask for, and what to build
- **Ask for originals:** logos, the user's own screens, real products, footage, voice. Never generate a logo.
- **Generate (the user makes them with an image AI):** generic objects, machines, materials, a car, parts.
- **Build in code:** anything that turns, bends, fills, counts or must stay sharp (coins, belts, gauges, numbers, phones, batteries, buildings in a stylised world, drawn people).

Before asking: look in the user's Downloads folder (newest first) and in the files they attached for what they have already sent.

## How to give the list
A table: file name, what it is, why (which row). Then **one separate code block per image prompt**, ready to copy. The user asked for this explicitly. All prompts share the same tail so light and angle match:

```
<the object in one sentence>. Photorealistic studio product photo, single object, centered, fully visible, three-quarter view from slightly above, soft light from the upper left, neutral colors, sharp details, no text, no logo, no shadow, isolated on a transparent background, PNG, high resolution.
```

Variants of the tail:
- flat front view (panels, screens, a car front): `perfectly straight front view, no perspective`.
- several small things in one image: `in one row with wide empty space between them, none touching` (you split them later).
- an object that must match another photo: state the side that must face the viewer («two large black connectors along the front edge at the lower left»).

Say: transparent PNG, long side 1500 px or more; white background is fine if the tool has no transparency.

## Cleaning (Python with PIL, numpy, OpenCV)
Use the `asset-cleanup` skill: its tested `asset_prep.py` does everything below (inspect, cutout, split, warp, sharpen). Do not write new cleaning code.
- **Transparency:** check the alpha channel first (many files are already transparent). If it is fake or white: flood-fill from the border on near-white, keep inner holes, feather 1 px, remove the white halo (unpremultiply).
- **Split multi-object images:** by empty columns; if parts overlap in x (a cable over its neighbour), by connected components, assigning loose crumbs to the nearest object.
- **Check on the real background:** paste every file on the target colour and look at it (contact sheet with names). Report small files (under about 300 px) as «small use only».
- **Screens:** replace the status bar with the clean one (9:41, full signal, Wi-Fi, 80), remove names, faces, family, network names, MAC addresses, account mail; replace the account with Digiato and its logo when asked. Keep the raw file as `*-PRIVATE.*` and never use it.
- **Missing system screens:** rebuild them in HTML from the official support pages (headless Chrome screenshot at the phone's resolution), say clearly that they are rebuilt, and swap in real screenshots when the user sends them.
- **Logos:** crop to the ink, keep colour and shape, never redraw.

Put clean files in `assets/img` with plain names (`ecu.png`, `part-gear.png`, `screen-charging.png`).


---

## File: references/3-test.md

# Stage 4: the test (8-10 s, the hook)

The test proves the look and the hardest moves before anyone builds 60-90 s. Build it in the same engine and code the build chat will extend, so the hand-off is "continue this", not "imitate this".

## Build
- Folder `C:\claude\projects\<name>\hook-test` (or `hook-v2` for a new direction; keep the old one). `hyperframes.json`, `index.html`, `assets/{img,js,fonts,video,audio}` as real files (the renderer does not follow links).
- One paused GSAP timeline in `window.__timelines["main"]`, one tween that calls `draw(t)`; every picture is a pure function of `t`.
- Presenter: `<video class="clip" data-has-audio="true">` as a DOM layer, moved and masked with CSS. Never draw a video into a canvas.
- 3D: one three.js renderer, built once (`init`), `render(t)` returns its canvas; text and labels drawn on a 2D canvas on top, which keeps them inside the safe zone.
- Motion blur only where things are fast: average 6-14 moments over about 0.015-0.02 s with exact sums (`Uint16Array`), never by stacking faint copies (that turns dark blue into green patches).
- Words in Persian via canvas or DOM with Vazirmatn loaded (a hidden element with the font forces it).

Reusable kits from approved work (copies in this skill's `kits/` folder):
- `C:\claude\projects\battery-life\reel\assets\js\phone3d.js` (iPhone from photos, solid), `battery3d.js` (iOS battery shape), captions with word lighting, presenter SPLIT/FULL layout with punch-ins (`battery-life\reel\index.html`).
- `C:\claude\projects\crouse\reel\assets\js\world.js` (flat 2.5D yard, plant, coins, warnings, camera keys), `workers.js` (ten drawn workers), `text.js` (number + label system).
- `C:\claude\projects\musk-ai-doctor\reel` (presenter + clips, fade layout, captions).
- `digiato-templates` skill (six themes, lockup).

## Check, in this order
1. `node %USERPROFILE%\.codex\skills\hyperframes\scripts\plugin-cli.mjs lint`.
2. `snapshot --at <8-12 times> --no-end -o snap` and look at the contact sheet: one frame per beat plus frames inside each fast move. If npm says "No matching version found", add `--cli-version <last working>` after `plugin-cli.mjs`.
3. Run the `visual-check` skill on the frames and again on the render before the user sees anything: every object at 100 %, mirrored or enlarged pictures, face, frame. Fix what you see; check again. Typical faults: text over a building or a face, label touching the letters above it, objects cut by the frame, wrong sides of a 3D object (culled faces), reflections that wash out a screen, a prop staying in front of the face.
4. Render: `Start-Process node -ArgumentList "<cli> render -w 1 --video-bitrate 14M -o renders\<name>.mp4" -Wait -NoNewWindow` (about 13-20 s of work per second of video).
5. `python scripts/smooth.py <mp4>` (any Python with numpy and opencv): no frozen stretch, no one-frame jump.
6. Loudness: `ffmpeg -i <mp4> -af ebur128=peak=true -f null -` → about -14 LUFS, peak under -1 dB. Correct with `volume` + `alimiter` on a copy, video stream copied.
7. Frames from the video itself (`select='eq(n,…)'` tiles), especially the moves and the end.
8. Give the user the path of the video and tell them what to look at.

## When the user rejects something
Stop the running render, change it, check the changed moments only, render again. Write the reason into `PLAN.md` and, if it is general, into `references/rules.md`, so it reaches the spec and the prompt.


---

## File: references/4-handoff.md

# Stage 5: the hand-off (folder + BUILD-SPEC + short prompt)

After the user approves the test, hand over. Do not build further here.

## 1. The folder the build chat gets
```
C:\claude\projects\<name>\
  approved-sample.mp4      the approved test, the look to match
  BUILD-SPEC.md            the single source of truth (English)
  PROMPT.md                the prompt (Persian), also in C:\claude\prompts\<name>-build.md
  reel\
    index.html             the test code stretched to full length; rest() is where the build starts
    captions.js / words    word times (when there are captions)
    hyperframes.json, smooth.py
    assets\{img,js,fonts,video,audio}   every file as a real copy, nothing missing
```
What is already certain goes in `reel/` for the whole length so the build chat cannot get it wrong: full audio or presenter (30 fps, -14 LUFS), captions with correct spelling, presenter layout and punch-ins on the jump cuts, the sample's last state with a clear starting point. Guard the sample: after its end, `draw()` calls `rest()` and the sample's props stop (otherwise they stay on the presenter's face).

Check before handing off: lint, one snapshot inside and one after the sample, every file the spec names exists, every skill the prompt names exists in `%USERPROFILE%\.codex\skills`, no banned marks in the text files.

## 2. BUILD-SPEC.md (template in `templates/BUILD-SPEC.md`)
Sections, in this order:
1. Approved look, build folder, what is already done, where to start, what to ignore.
2. What the user asked for, in their words (translated).
3. Hard rules for this video (from `rules.md`, only those that apply, plus the video's own).
4. Areas and safe zone with numbers; layouts.
5. Kit: modules, helpers, what each file is for.
6. Files: table of every asset and its use; which ones are small.
7. Timeline from the end of the sample: Time | Words | Picture | Text on screen. Exact cue times, sizes, places.
8. Numbers and facts: only spoken numbers; notes for labels.
9. Sound.
10. Technique: render command, fallback version, `smooth.py`, RAM limits.
11. Check before the final render (numbered).

## 3. PROMPT.md (template in `templates/PROMPT.md`)
- About 25 lines, Persian, one code block in chat.
- Fixed head: what to build (name, length, format), that the first N seconds are approved, project folder, sample, build folder and `rest()`, spec to read first, skills to read.
- One line that all files are ready and the build chat must not ask, but go to the final render.
- Numbered rules: the user's points for this video, each one sentence, plain words.
- Fixed tail: snapshots of every row, render command, `smooth.py`, name the 5 moments to check by eye and ear.
- No file names in the rules except the modules the build chat must use (`text.js`, `workers.js`, `phone3d.js` …).

## 4. After the prompt was sent
When the user changes something later, give two blocks:
- the corrected rule line for a prompt not yet sent, or the whole prompt again when asked;
- a short message for the running build chat: what changed in which file, which section to read again.
Update `BUILD-SPEC.md`, `PROMPT.md` and the copy in `C:\claude\prompts` every time.


---

## File: references/5-review.md

# Stage 6: review a render and write FIX-n

## Look
1. Measure: `ffprobe` (length, fps, size), `smooth.py`, loudness.
2. Contact sheet at 1 fps of the whole video (`fps=1,scale=270:-1,tile=8x…`).
3. Five frames round every transition and camera move (0.1 s apart).
4. Full frames of every text moment: spelling, banned marks, size, inside x 120-960 / y 230-1450, nothing under or over it.
5. Instagram view when the reel goes to Instagram: `C:\claude\Codex\skills\reel-review\scripts\ig_view.py <video> --at t1,t2 --out ig.png`.
6. Read the table against the video: does each picture appear on its word; any stretch over 3.5 s without a change; anything not named by the words; any rule in `rules.md` broken.

## Write
`FIX-n.md` next to the spec:
- what is approved and locked (times, «don't touch»);
- each fault: time, what is wrong, what it must be, with exact numbers (px, s, size, anchor point: «tail of the bubble points to the mouth at x 540 y 880»);
- order: worst first, at most about ten;
- checks after the fix.

Then a short Persian prompt in chat: read FIX-n, change only these points, render to `renders/<name>-v(n+1).mp4`, run the checks, name the moments to look at.

## Tell the user
What is good, what you are fixing, and which moments to check by eye and ear. Do not send long lists of small things; group them.


---

## File: references/lessons.md

# Lessons from past projects (read when a similar case comes up)

| Project | What went wrong first | What worked |
|---|---|---|
| BTC / quantum (failed) | photoreal 3D promised without a test; 150 random events; 300-line prompts | feasibility check first, one hero, 5-10 s test, short prompt + spec |
| Bluetooth name (first «عالی») | white scenes became small cards like slides | real assets, tested scene, composition with sizes and anchor points |
| Musk AI doctor | two boxes; puzzle transition «like PowerPoint»; people cut out of photos; Elon looked paused (repeated frames in a clip) | fade layout with caption on the seam, camera/scan transitions, `smooth.py`, clips rebuilt with true frames |
| Battery life | flat drawn battery («cartoon»), glass cylinder battery, phone turning like paper, presenter in a box, mirrored wall above him, props resting on his face | real 3D iPhone from photos, iOS-shaped 3D battery, presenter dissolving into a plain background, everything word-timed |
| Crouse (narration only) | hero object (ECU) not named by the words; glossy 3D; pawn people; text over the logo and out of frame; a number «corrected» from a report | logo on «کروز», plant, drawn workers, warnings that preview the next words, flat 2.5D, text.js system, only spoken numbers |

General:
- The user judges the first second hardest. Put the subject of the first word on screen in frame 0.
- Ask for the logo once, then look in Downloads before asking again.
- When the user says «not so 3D» or «more real», change the material and lens, not the idea.
- A list of numbers is not a scenario: find the visual metaphor that changes state (a line that stops and runs, a stack that grows, lamps that turn green).
- Warnings or icons can preview the next sentence (dollar, parts, power) and then become its scene.


---

## File: references/rules.md

# The user's standing rules

Each line was learned from a render the user rejected. Apply all of them unless the user says otherwise for one video.

## Picture and story
- Picture follows the narration word by word. Nothing on screen that the words do not name at that moment. A hero object must be introduced by the words (Crouse: an ECU over «کروز» was rejected; the logo belongs on the company name).
- One clear new event every 2.5-3.5 s (Instagram retention). A camera move over unchanged content does not count. One event at a time, never clutter.
- «Motion» means motion graphics: drawn icons, lines, counters, objects that change, tied to words. A slow zoom on a still is not motion.
- Use only files the user gave or approved. Never pull clips or images from elsewhere on your own.
- Do not cut people out of photos. Do not cut out the presenter.

## Presenter
- Never darken the presenter, never cut them out, nothing may stay in front of the face. A quick pass during a move or transition (under 0.3 s) is fine.
- No two boxes. Motion is free, not in a panel. The presenter is full frame or glides to the lower half and dissolves into a plain background (no mirrored or continued wall pattern above).
- Hide the footage's own jump cuts with small punch-ins exactly on those frames, or with a layout change that sits on them.

## Objects and look
- Real things look real: products are solid with thickness and light; a phone that turns must not look like paper; a battery is the iOS battery shape, never a cylinder.
- Narration-only motion reels: flat, clean 2.5D (matte colours, soft shadows, long lens), not glossy 3D. People are drawn workers with proper proportions, not pawns.
- Photo cut-outs never turn round; they rise, drop, slide, scale, tilt a little.
- Logos are never changed, recoloured or redrawn. Use the sharpest original file.
- Screenshots: remove names, accounts, photos, family, Wi-Fi names and addresses; replace the account with Digiato and its logo when asked; status bar 9:41, full signal, battery 80.

## Text
- Vazirmatn, Persian digits, 46 px or more (body), numbers much larger.
- No joined ye after he («گزینه», not «گزینه‌ی» or «گزینهٔ») and no vowel marks (ـِ ـَ ـُ ـّ) in captions or any text on screen.
- Captions (when the video has them): one line, exactly the spoken words, black strip, the whole line dim and each word lighting up when spoken, in empty space, never over the face.
- Words in motion reels: big number + one coloured label; never text over text, people, a logo or a light building; always inside the safe zone.
- Only numbers that are spoken, exactly as spoken. No rounding, no corrections from reports, no invented figures on machines or drawings. For price rises: only the rise, no price before and after.

## Frame
- Instagram-safe zone for everything important: x 120-960, y 230-1450 on 1080x1920. Nothing that should be whole may be cut by the frame edge.
- Digiato lockup (when used) at the very bottom, top 1792 (templates: 1600 band). Blocks that go inside a longer video have no lockup and no outro.

## Transitions
- From the camera or an object in the scene: through a screen or visor, a light scan, a whip with motion blur, one continuous world.
- Never: jigsaw, tiles, page flips, plain shape wipes, anything that feels like PowerPoint.
- No stutter, no frozen frame, no one-frame jump (checked with `smooth.py`).

## Sound
- Voice at about -14 LUFS, true peak under -1 dB.
- Original quiet music about 20 dB under the voice, with a form (one section per story part), never a plain loop. As a separate file when the block goes into a longer video.
- At most 12-15 soft effects on visible actions; no risers, booms, harsh highs; never over a word.

## Process
- Render with `--video-bitrate 14M` and `-w 1` (7.4 GB RAM).
- Hand off with a prompt; never build the rest of the reel in the planning chat.


---

## File: templates/BUILD-SPEC.md

# Build spec: "<title>" (<format>, 30 fps, <length> s)

**Approved look:** `approved-sample.mp4` (0-<N> s). The whole video must look and move like it.
**Build folder:** `reel/`. `reel/index.html` is the code of the sample, stretched to <length> s. From <N> s on it calls `rest(...)`: that is what you build. Do not change 0-<N> s.
Ignore <old folders>.

## Already done for the whole length (keep it)
- <presenter / narration, captions, layout, punch-ins, background, lockup>

## What the user asked for (their words)
- <one line each>

## Hard rules
1. <only the rules that apply to this video, numbered>

## Areas
| | <layout A> | <layout B> |
|---|---|---|
| Motion | x …, y … | x …, y … |
| Text | y … | y … |
Key content x 120-960, y 230-1450.

## Kit (in `reel/assets/js`)
- `<module>`: <what it does, main calls>

## Files
| File | Use |
|---|---|

## Timeline from <N> s
| Time | Words | Picture | Text on screen |
|---|---|---|---|

## Numbers
Only the numbers spoken in the narration, exactly as spoken. <notes>

## Sound
<voice level, music (form, level, separate file?), at most N soft effects, where>

## Technique
- Every picture depends only on `t`. No video in a canvas. Real files in `assets`, no links.
- One renderer; textures built once (7.4 GB RAM).
- Render: `node %USERPROFILE%\.codex\skills\hyperframes\scripts\plugin-cli.mjs render -w 1 --video-bitrate 14M -o renders\<name>-v1.mp4` (if npm cannot find the version, add `--cli-version <x>` after `plugin-cli.mjs`).
- `python smooth.py renders\<name>-v1.mp4`: no frozen stretch, no one-frame jump.

## Check before the final render
1. A snapshot in the middle of every row and three frames round every move.
2. Cover the sound: does every picture answer «which word is this?».
3. Nothing cut by the frame that should be whole; no text over text, faces, logos or light areas.
4. No «ه‌ی», «هٔ», «ۀ» or vowel marks in any text.
5. 0-<N> s still match `approved-sample.mp4`.


---

## File: templates/PROMPT.md

<عنوان ویدیو> رو با HyperFrames کامل بساز (<طول> ثانیه، <عمودی/افقی>). <N> ثانیه اولش ساخته و تایید شده؛ بقیه رو دقیقا با همون سبک و همون کیفیت ادامه بده.

- پوشه پروژه: C:\claude\projects\<name>
- نمونه تاییدشده: approved-sample.mp4. اول ببینش؛ کل ویدیو باید همین شکلی باشه.
- پوشه ساخت: reel. توی reel\index.html <چیزهایی که برای کل ویدیو آماده‌ست> آماده‌ست. کار تو ساختن <موشن‌ها / صحنه‌ها> از ثانیه <N> به بعده، داخل تابع rest. از صفر نساز و <N> ثانیه اول رو تغییر نده.
- مشخصات کامل: BUILD-SPEC.md. اول کامل بخونش و جدول ثانیه به ثانیه رو دقیق اجرا کن.
- قبل از شروع این اسکیل‌ها رو بخون: /hyperframes، <اسکیل‌های لازم>. برای صدا /music-studio و /sound-design.

همه فایل‌ها آماده‌ان و توی reel\assets هستن: <فهرست کوتاه>. چیزی از من نخواه و وسط کار هم نپرس؛ مستقیم شروع کن و تا رندر آخر برو.

نکته‌های مهم:
۱. تصویر باید کلمه به کلمه با <نریشن / حرف مجری> جلو بره. هر چیزی دقیقا همون لحظه‌ای بیاد که اسمش گفته می‌شه و هیچ چیز بی‌ربطی روی صفحه نباشه.
۲. <سبک: از روی نمونه، با کلمات ساده>
۳. <مجری / کپشن / لوگو: چی هست و چی نیست>
۴. <نوشته‌ها: سیستم، جا، کادر امن>
۵. هیچ چیزی که باید کامل دیده بشه از کادر بیرون نزنه.
۶. توی نوشته‌ها ی چسبان و هیچ اعرابی نباشه: نه زیر، نه زبر، نه پیش، نه تشدید.
۷. هیچ عددی از خودت نذار. فقط همون عددهایی بیان که توی <نریشن> گفته می‌شن، دقیقا همون‌طور.
۸. <قانون‌های خاص این ویدیو، هر کدوم یک جمله>
۹. ترنزیشن‌ها نرم و تمیز باشن. پازل، کاشی، ورق خوردن و هر چیزی که حس پاورپوینت بده ممنوعه. هیچ گیر و پرش و فریم یخ‌زده‌ای هم نباشه.
۱۰. هر ۲.۵ تا ۳.۵ ثانیه یه اتفاق تازه بیفته، هر بار فقط یکی.
۱۱. <صدا: سطح موسیقی، تعداد افکت، فایل جدا یا نه>

قبل از رندر کامل، از وسط هر ردیف جدول و ۳ فریم دور هر حرکت snapshot بگیر و خودت نگاهشون کن. بعد با -w 1 --video-bitrate 14M به reel\renders\<name>-v1.mp4 رندر کن، smooth.py رو روش اجرا کن و تا وقتی گیر یا پرش نشون می‌ده اصلاحش کن. آخر سر بگو کدوم ۵ لحظه رو با چشم و گوش چک کنم.


---

## File: kits/flat-world/index.html

```html
<!doctype html>
<html lang="fa">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=1080, height=1920" />
<script src="assets/js/gsap.min.js"></script><script src="assets/js/three.min.js"></script><script src="assets/js/text.js"></script><script src="assets/js/workers.js"></script><script src="assets/js/world.js"></script><script src="assets/js/rest.js"></script>
<style>
  /* CROUSE, 89.1 s. Seconds 0-10.4 are the approved sample: do not change them. From 10.4 s on: assets/js/rest.js, see BUILD-SPEC.md. No captions, no lockup (block inside a longer video). */
  @font-face { font-family: "Vazirmatn"; font-weight: 900; src: url("assets/fonts/Vazirmatn-Black.woff2") format("woff2"); }
  html, body { margin: 0; background: #040823; }
  #root { position: relative; width: 1080px; height: 1920px; overflow: hidden; background: #040823; font-family: "Vazirmatn", sans-serif; direction: rtl; color: #fff; }
  #root > * { position: absolute; left: 0; top: 0; } #c { width: 1080px; height: 1920px; }
  #vig { width: 1080px; height: 1920px; background: radial-gradient(120% 78% at 50% 48%, rgba(2,4,24,0) 55%, rgba(4,14,70,0.42) 100%); }
  #lab { width: 1080px; top: 586px !important; text-align: center; font-weight: 900; font-size: 84px; line-height: 120px; opacity: 0; text-shadow: 0 6px 40px rgba(2,6,40,0.9); }
  #fnt { font-weight: 900; opacity: 0; }
  .pre { width: 1px; height: 1px; opacity: 0; }
</style>
</head>
<body>
<div id="root" data-composition-id="main" data-start="0" data-duration="89.1" data-width="1080" data-height="1920">
  <canvas id="c" width="1080" height="1920" data-layout-ignore></canvas>
  <div id="vig" data-layout-ignore></div>
  <div id="fnt" aria-hidden="true">۷</div>
  <audio id="vo" class="clip" src="assets/audio/vo.mp3" data-start="0" data-duration="89.1" data-track-index="1"></audio>
  <audio id="sfx" class="clip" src="assets/audio/sfx.mp3" data-start="0" data-duration="89.1" data-track-index="2"></audio>
  <img class="pre" id="p-logo" src="assets/img/crouse-logo.png" alt="" data-layout-ignore />
  <img class="pre" id="p-tara" src="assets/img/tara.png" alt="" data-layout-ignore />
  <img class="pre" id="p-tara-on" src="assets/img/tara-on.png" alt="" data-layout-ignore />
  <img class="pre" id="p-copper" src="assets/img/copper.png" alt="" data-layout-ignore />
  <img class="pre" id="p-ecu-board" src="assets/img/ecu-board.png" alt="" data-layout-ignore />
  <img class="pre" id="p-ecu" src="assets/img/ecu.png" alt="" data-layout-ignore />
  <img class="pre" id="p-harness" src="assets/img/harness.png" alt="" data-layout-ignore />
  <img class="pre" id="p-machine" src="assets/img/machine.png" alt="" data-layout-ignore />
  <img class="pre" id="p-mold-left" src="assets/img/mold-left.png" alt="" data-layout-ignore />
  <img class="pre" id="p-mold-right" src="assets/img/mold-right.png" alt="" data-layout-ignore />
  <img class="pre" id="p-part-bearing" src="assets/img/part-bearing.png" alt="" data-layout-ignore />
  <img class="pre" id="p-part-bolt" src="assets/img/part-bolt.png" alt="" data-layout-ignore />
  <img class="pre" id="p-part-connector" src="assets/img/part-connector.png" alt="" data-layout-ignore />
  <img class="pre" id="p-part-gear" src="assets/img/part-gear.png" alt="" data-layout-ignore />
  <img class="pre" id="p-part-sensor" src="assets/img/part-sensor.png" alt="" data-layout-ignore />
  <img class="pre" id="p-pvc" src="assets/img/pvc.png" alt="" data-layout-ignore />
  <img class="pre" id="p-rack" src="assets/img/rack.png" alt="" data-layout-ignore />
  <img class="pre" id="p-robot-arm" src="assets/img/robot-arm.png" alt="" data-layout-ignore />
  <img class="pre" id="p-scrap-metal" src="assets/img/scrap-metal.png" alt="" data-layout-ignore />
  <img class="pre" id="p-scrap-paper" src="assets/img/scrap-paper.png" alt="" data-layout-ignore />
  <img class="pre" id="p-scrap-plastic" src="assets/img/scrap-plastic.png" alt="" data-layout-ignore />
  <img class="pre" id="p-solar" src="assets/img/solar.png" alt="" data-layout-ignore />
  <img class="pre" id="p-ecu-board-2" src="assets/img/ecu-board-2.png" alt="" data-layout-ignore />
  <img class="pre" id="p-line-ecu" src="assets/img/line-ecu.png" alt="" data-layout-ignore />
  <img class="pre" id="p-line-ecu-board" src="assets/img/line-ecu-board.png" alt="" data-layout-ignore />
  <img class="pre" id="p-line-ecu-board-2" src="assets/img/line-ecu-board-2.png" alt="" data-layout-ignore />
  <img class="pre" id="p-line-harness" src="assets/img/line-harness.png" alt="" data-layout-ignore />
  <img class="pre" id="p-line-part-gear" src="assets/img/line-part-gear.png" alt="" data-layout-ignore />
  <img class="pre" id="p-line-part-bearing" src="assets/img/line-part-bearing.png" alt="" data-layout-ignore />
  <img class="pre" id="p-line-part-bolt" src="assets/img/line-part-bolt.png" alt="" data-layout-ignore />
  <img class="pre" id="p-line-part-sensor" src="assets/img/line-part-sensor.png" alt="" data-layout-ignore />
  <img class="pre" id="p-line-part-connector" src="assets/img/line-part-connector.png" alt="" data-layout-ignore />
</div>
<script>
  const DUR = 89.1, g = document.getElementById("c").getContext("2d"), cl = (x) => Math.max(0, Math.min(1, x)), eo = (x) => 1 - Math.pow(1 - cl(x), 3), ss = (x) => { x = cl(x); return x * x * (3 - 2 * x); };
  // real motion blur only where something is fast: [from, to, number of moments averaged into one frame]
const FAST = [[0.72, 1.7, 14], [1.72, 2.6, 6], [3.98, 5.0, 12], [6.5, 7.6, 12], [7.64, 9.04, 12]]; let ready = false;
  const P = document.createElement("canvas"); P.width = 1080; P.height = 1920; const pg = P.getContext("2d", { willReadFrequently: true }), sum = new Uint16Array(1080 * 1920 * 4);   // exact sums: adding faint copies rounds the dark blue into green patches
  // from 10.4 s on: the places of rest.js, as many moments per frame as the motion needs, then the words
  function rest(t, g) {
    const N = Rest.moments(t); if (N === 1) g.drawImage(World.render(t), 0, 0);
    else { sum.fill(0); for (let i = 0; i < N; i++) { pg.drawImage(World.render(Math.max(10.4, t + (i / (N - 1) - 0.5) * 0.015), t), 0, 0); const d = pg.getImageData(0, 0, 1080, 1920).data; for (let k = 0; k < sum.length; k++) sum[k] += d[k]; } const o = pg.createImageData(1080, 1920), q = o.data, hf = N >> 1; for (let k = 0; k < sum.length; k++) q[k] = (sum[k] + hf) / N; g.putImageData(o, 0, 0); }
    const f = 1 - eo((t - 10.4) / 0.22); if (f > 0) { Text.number(g, [{ s: "۷", size: 400, w: 240, color: "yellow" }, { s: "برابر", size: 228 }], 1262, 1 - f); Text.label(g, "قیمت دلار", 1398, "alarm", 1, 1 - f, 540, 70); }
    Rest.words(t, g);
  }
  function draw(t) {
    if (!ready) { const im = {}; let ok = true; document.querySelectorAll(".pre").forEach((i) => { im[i.id.slice(2)] = i; ok = ok && i.complete && i.naturalWidth > 0; }); if (!ok) return; World.init(im); Rest.init(); ready = true; }
    if (t >= 10.4) { rest(t, g); return; }
    const f = FAST.find(([a, b]) => t >= a && t < b), N = f ? f[2] : 1;
    if (N === 1) g.drawImage(World.render(t), 0, 0); else { sum.fill(0); for (let i = 0; i < N; i++) { pg.drawImage(World.render(Math.max(0, t + (i / (N - 1) - 0.5) * 0.015), t), 0, 0); const d = pg.getImageData(0, 0, 1080, 1920).data; for (let k = 0; k < sum.length; k++) sum[k] += d[k]; } const o = pg.createImageData(1080, 1920), q = o.data, hf = N >> 1; for (let k = 0; k < sum.length; k++) q[k] = (sum[k] + hf) / N; g.putImageData(o, 0, 0); }
    // words: only the bold ones
    const seg = (a, b) => cl((t - a) / (b - a)), o1 = ss(seg(3.98, 4.2)); if (t > 2.16 && o1 < 1) { Text.number(g, [{ s: "۱۳", size: 270, color: "yellow", k: seg(2.2, 2.56) }, { s: "هزار", size: 270, k: seg(2.56, 2.92) }], 1226, o1, 540, 58); Text.label(g, "نیروی انسانی", 1396, "people", seg(3.16, 3.6), o1); }
    if (t >= World.HIT[1]) { const n = Math.max(2, World.HIT.filter((h) => t >= h).length), a = t - World.HIT[n - 1]; Text.number(g, [{ s: "۱۲۳۴۵۶۷"[n - 1], size: 400, w: 240, color: "yellow", k: seg(8.38, 8.6), pop: n > 2 ? 0.13 * Math.exp(-13 * a) : 0 }, { s: "برابر", size: 228, k: seg(8.8, 9.12) }], 1262); Text.label(g, "قیمت دلار", 1398, "alarm", seg(9.3, 9.72), 0, 540, 70); }
  }
  const tl = gsap.timeline({ paused: true }), ck = { t: 0 }; tl.to(ck, { t: DUR, duration: DUR, ease: "none", onUpdate: () => draw(ck.t) }, 0);
  draw(0); window.addEventListener("load", () => draw(ck.t));
  window.__timelines = window.__timelines || {}; window.__timelines["main"] = tl;
</script>
</body>
</html>
```


---

## File: kits/flat-world/text.js

```js
/* All words on screen: one system, drawn on top of the finished picture, always inside x 120-960, y 230-1450.
   Big number (white or yellow) + one coloured label. Text.number(g, parts, y, k) and Text.label(g, word, y, style, k); k 0-1 = entrance. */
window.Text = (function () {
  const F = '"Vazirmatn", sans-serif', C = { white: "#ffffff", yellow: "#ffd23f", navy: "#0a1f7a", red: "#f23a22" };
  const cl = (x) => Math.max(0, Math.min(1, x)), eo = (x) => 1 - Math.pow(1 - cl(x), 3), back = (x) => { x = cl(x); return 1 + 2.1 * Math.pow(x - 1, 3) + 1.1 * Math.pow(x - 1, 2); };
  const shadow = (g, on) => { g.shadowColor = on ? "rgba(5,18,96,0.5)" : "transparent"; g.shadowBlur = on ? 34 : 0; g.shadowOffsetY = on ? 12 : 0; };
  // parts from right to left: [{ s: "۷", size: 400, color: "yellow", k: 1, pop: 0 }, ...], on one base line, centred on x
  function number(g, parts, y, out = 0, x = 540, gap = 42) {
    g.save(); g.direction = "rtl"; g.textAlign = "right"; g.textBaseline = "alphabetic"; const w = parts.map((p) => { g.font = `900 ${p.size}px ${F}`; return p.w || g.measureText(p.s).width; }), full = w.reduce((a, b) => a + b, 0) + gap * (parts.length - 1); let r = x + full / 2;
    parts.forEach((p, i) => { const k = cl(p.k === undefined ? 1 : p.k); if (k > 0 && out < 1) { const q = back(k) * (1 + (p.pop || 0)) * (1 - 0.06 * out); g.save(); g.globalAlpha = cl(k * 3) * (1 - out); g.translate(r - w[i] / 2, y - p.size * 0.3 + (1 - eo(k)) * 70 - out * 40); g.scale(q, q); g.font = `900 ${p.size}px ${F}`; g.fillStyle = C[p.color || "white"]; g.textAlign = "center"; shadow(g, true); g.fillText(p.s, 0, p.size * 0.3); g.restore(); } r -= w[i] + gap; }); g.restore();
  }
  // a tight rounded label that opens from its middle, the word follows
  function label(g, word, y, style, k, out = 0, x = 540, size = 76) {
    if (k <= 0 || out >= 1) return; const [bg, fg] = { people: [C.yellow, C.navy], alarm: [C.red, C.white], good: [C.white, C.navy] }[style]; g.save(); g.font = `900 ${size}px ${F}`; g.direction = "rtl"; g.textAlign = "center"; g.textBaseline = "alphabetic"; const w = g.measureText(word).width + size * 1.15, h = size * 1.56, e = back(cl(k * 1.15)); g.globalAlpha = 1 - out; g.translate(x, y - out * 30); shadow(g, true); g.fillStyle = bg; g.beginPath(); g.roundRect(-w * e / 2, -h / 2, w * e, h, h * 0.3); g.fill(); shadow(g, false); g.clip(); g.globalAlpha *= eo((k - 0.3) / 0.5); g.fillStyle = fg; g.fillText(word, 0, size * 0.33 + (1 - eo((k - 0.25) / 0.6)) * 46); g.restore();
  }
  // one calendar leaf on its own canvas: month (entrance a), year (entrance b), empty day fields; no other figures
  function page(c, month, a, year, b) {
    const g = c.getContext("2d"), W = c.width, H = c.height; g.save(); g.fillStyle = "#ffffff"; g.fillRect(0, 0, W, H); g.direction = "rtl"; g.textAlign = "center"; g.textBaseline = "alphabetic"; g.fillStyle = "#dfe7fb"; for (let j = 0; j < 4; j++) for (let i = 0; i < 7; i++) { g.beginPath(); g.roundRect(64 + i * 130, 560 + j * 100, 112, 80, 14); g.fill(); }
    const word = (s, y, size, col, k) => { if (k <= 0) return; const q = back(k); g.save(); g.globalAlpha = cl(k * 3); g.translate(W / 2, y - size * 0.3); g.scale(q, q); g.font = `900 ${size}px ${F}`; g.fillStyle = col; g.fillText(s, 0, size * 0.3); g.restore(); }; word(month, 250, 220, C.navy, a); word(year, 480, 200, C.red, b); g.restore();
  }
  return { number, label, page, C };
})();
```


---

## File: kits/flat-world/workers.js

```js
/* Flat illustrated factory workers. Workers.draw(i) returns a 320x640 canvas, feet at the bottom middle. 10 different people. */
window.Workers = (function () {
  const SKIN = ["#f2c19b", "#e2a67c", "#c98a60", "#f0b88e"], P = [
    { skin: 0, shirt: "#2d62d8", vest: "#ff8a1f", hat: "#ffffff", pose: "side", face: "smile" },
    { skin: 1, shirt: "#e8eefb", vest: "#ffd22e", hat: "#ffc41f", pose: "tablet", face: "beard" },
    { skin: 0, shirt: "#25408f", vest: "#ff8a1f", hat: "#ffffff", pose: "hip", face: "smile", scarf: "#1b2a63" },
    { skin: 2, shirt: "#2d62d8", vest: "#ffd22e", hat: "#ff7a1a", pose: "wrench", face: "moustache" },
    { skin: 1, shirt: "#2d62d8", vest: null, hat: "#ffffff", pose: "cross", face: "smile" },
    { skin: 3, shirt: "#f2f5ff", vest: "#ff8a1f", hat: "#2f74ff", pose: "side", face: "beard" },
    { skin: 3, shirt: "#e8eefb", vest: "#ffd22e", hat: "#ffc41f", pose: "tablet", face: "smile", scarf: "#2a3f8f" },
    { skin: 0, shirt: "#25408f", vest: "#ffd22e", hat: "#ffffff", pose: "box", face: "smile" },
    { skin: 2, shirt: "#2d62d8", vest: "#ff8a1f", hat: "#ffc41f", pose: "hip", face: "beard" },
    { skin: 1, shirt: "#f2f5ff", vest: null, hat: "#2f74ff", pose: "wrench", face: "moustache" }];
  const shade = (c, k) => { const n = parseInt(c.slice(1), 16), f = (s) => Math.max(0, Math.min(255, Math.round(((n >> s) & 255) * k))); return `rgb(${f(16)},${f(8)},${f(0)})`; };

  function draw(i) {
    const o = P[i], c = document.createElement("canvas"); c.width = 320; c.height = 640; const g = c.getContext("2d"), skin = SKIN[o.skin], dSkin = shade(skin, 0.86), path = (f, fill) => { g.beginPath(); f(); g.fillStyle = fill; g.fill(); }, limb = (pts, w, col) => { g.strokeStyle = col; g.lineWidth = w; g.lineCap = g.lineJoin = "round"; g.beginPath(); pts.forEach(([x, y], k) => k ? g.lineTo(x, y) : g.moveTo(x, y)); g.stroke(); }, dot = (x, y, r, col) => path(() => g.arc(x, y, r, 0, 6.283), col);
    g.translate(160, 14); const pants = "#1d2c66", dark = "#131d49", sl = shade(o.shirt, 0.9), st = "#eef3ff";
    // legs and boots
    path(() => { g.moveTo(-43, 330); g.lineTo(43, 330); g.lineTo(41, 470); g.lineTo(36, 590); g.lineTo(9, 590); g.lineTo(3, 392); g.lineTo(-3, 392); g.lineTo(-9, 590); g.lineTo(-36, 590); g.lineTo(-41, 470); g.closePath(); }, pants); path(() => { g.moveTo(3, 392); g.lineTo(9, 590); g.lineTo(18, 590); g.lineTo(17, 400); g.lineTo(6, 345); g.closePath(); }, dark);
    for (const s of [-1, 1]) path(() => { g.moveTo(s * 7, 582); g.lineTo(s * 38, 582); g.quadraticCurveTo(s * 52, 598, s * 50, 612); g.lineTo(s * 5, 612); g.closePath(); }, "#0c1233");
    // arms behind the body
    const back = { side: [[[-56, 176], [-69, 250], [-66, 322]], [[56, 176], [69, 250], [66, 322]]], hip: [[[-56, 176], [-92, 244], [-50, 300]], [[56, 176], [69, 250], [66, 322]]], wrench: [[[-56, 176], [-69, 250], [-66, 322]]] }[o.pose] || [];
    back.forEach((a) => { limb(a, 33, sl); const [x, y] = a[2]; dot(x, y + 14, 15.5, skin); });
    // body
    path(() => { g.moveTo(-24, 138); g.quadraticCurveTo(-66, 146, -71, 182); g.lineTo(-52, 250); g.lineTo(-47, 342); g.lineTo(47, 342); g.lineTo(52, 250); g.lineTo(71, 182); g.quadraticCurveTo(66, 146, 24, 138); g.closePath(); }, o.shirt);
    if (o.vest) { for (const s of [-1, 1]) path(() => { g.moveTo(s * 25, 139); g.quadraticCurveTo(s * 50, 144, s * 55, 160); g.lineTo(s * 51, 250); g.lineTo(s * 49, 338); g.lineTo(s * 2, 338); g.lineTo(s * 2, 208); g.closePath(); }, o.vest); g.fillStyle = st; for (const s of [-1, 1]) { path(() => { g.moveTo(s * 34, 142); g.lineTo(s * 45, 146); g.lineTo(s * 41, 338); g.lineTo(s * 29, 338); g.closePath(); }, st); } g.fillRect(-50.5, 262, 101, 15); g.fillRect(-49.5, 300, 99, 15); g.strokeStyle = shade(o.vest, 0.75); g.lineWidth = 3; g.beginPath(); g.moveTo(0, 208); g.lineTo(0, 338); g.stroke(); }
    else { g.strokeStyle = shade(o.shirt, 0.78); g.lineWidth = 4; g.beginPath(); g.moveTo(0, 165); g.lineTo(0, 338); g.stroke(); path(() => g.roundRect(17, 190, 30, 34, 5), shade(o.shirt, 0.86)); path(() => g.roundRect(-47, 330, 94, 13, 3), "#0c1233"); }
    // soft shade on the right half
    g.save(); g.globalCompositeOperation = "source-atop"; g.fillStyle = "rgba(8,16,70,0.12)"; g.fillRect(14, 100, 140, 520); g.restore();
    // neck, collar, head
    path(() => g.roundRect(-15, 106, 30, 44, 10), dSkin); if (!o.scarf) { for (const s of [-1, 1]) path(() => { g.moveTo(s * 16, 132); g.lineTo(s * 30, 142); g.lineTo(s * 13, 166); g.lineTo(0, 150); g.closePath(); }, shade(o.shirt, 1.06)); }
    if (o.scarf) { path(() => { g.moveTo(-41, 58); g.quadraticCurveTo(-48, 128, -33, 146); g.quadraticCurveTo(-52, 160, -46, 178); g.quadraticCurveTo(0, 214, 46, 178); g.quadraticCurveTo(52, 160, 33, 146); g.quadraticCurveTo(48, 128, 41, 58); g.closePath(); }, o.scarf); }
    else { dot(-36, 82, 8, dSkin); dot(36, 82, 8, dSkin); path(() => { g.moveTo(-36, 50); g.lineTo(-36, 78); g.lineTo(-30, 70); g.lineTo(30, 70); g.lineTo(36, 78); g.lineTo(36, 50); g.closePath(); }, "#2a1c18"); }
    path(() => { g.moveTo(-33, 52); g.lineTo(33, 52); g.lineTo(33, 84); g.quadraticCurveTo(31, 124, 0, 126); g.quadraticCurveTo(-31, 124, -33, 84); g.closePath(); }, skin);
    if (o.face === "beard") path(() => { g.moveTo(-33, 78); g.quadraticCurveTo(-27, 96, -15, 96); g.quadraticCurveTo(0, 90, 15, 96); g.quadraticCurveTo(27, 96, 33, 78); g.quadraticCurveTo(33, 127, 0, 129); g.quadraticCurveTo(-33, 127, -33, 78); g.closePath(); }, "#2a1c18");
    g.strokeStyle = "#2a1c18"; g.lineCap = "round"; g.lineWidth = 4; for (const s of [-1, 1]) { dot(s * 13, 79, 3.6, "#1c1412"); g.beginPath(); g.moveTo(s * 7, 69.500); g.quadraticCurveTo(s * 13, 66, s * 20, 69.500); g.stroke(); } g.strokeStyle = dSkin; g.beginPath(); g.moveTo(0, 82); g.lineTo(-3.500, 92); g.lineTo(1.500, 93); g.stroke();
    if (o.face === "moustache") path(() => { g.moveTo(-15, 103); g.quadraticCurveTo(0, 91, 15, 103); g.quadraticCurveTo(0, 106, -15, 103); g.closePath(); }, "#2a1c18"); g.strokeStyle = o.face === "beard" ? "#f0b9a0" : "#a8543f"; g.lineWidth = 3.500; g.beginPath(); g.moveTo(-9, 107); g.quadraticCurveTo(0, 114, 9, 107); g.stroke();
    // helmet
    const hs = shade(o.hat, 0.84); path(() => { g.moveTo(-41, 56); g.bezierCurveTo(-43, -8, 43, -8, 41, 56); g.closePath(); }, o.hat); path(() => { g.moveTo(14, 8); g.bezierCurveTo(34, 14, 42, 30, 41, 56); g.lineTo(21, 56); g.bezierCurveTo(24, 34, 20, 18, 14, 8); g.closePath(); }, hs); path(() => g.roundRect(-8, 2, 16, 54, 7), shade(o.hat, o.hat === "#ffffff" ? 0.93 : 1.12)); path(() => g.roundRect(-50, 50, 100, 12, 6), shade(o.hat, 0.94)); g.fillStyle = "rgba(60,30,20,0.22)"; g.fillRect(-32, 62, 64, 5);
    // arms in front
    if (o.pose === "tablet") { limb([[-56, 178], [-66, 244], [-22, 282]], 32, sl); limb([[56, 178], [66, 244], [24, 290]], 32, sl); path(() => g.roundRect(-39, 226, 78, 62, 7), "#0f1a4a"); path(() => g.roundRect(-33, 232, 66, 50, 4), "#8fd3ff"); g.fillStyle = "#fff"; for (const [x, h] of [[-24, 14], [-10, 24], [4, 18], [18, 34]]) g.fillRect(x, 276 - h, 9, h); dot(-33, 284, 14, skin); dot(33, 286, 14, skin); }
    if (o.pose === "cross") { limb([[-56, 178], [-66, 240], [26, 250]], 32, sl); limb([[56, 178], [66, 246], [-26, 232]], 32, shade(o.shirt, 0.82)); dot(-40, 230, 14, skin); dot(40, 253, 13, skin); }
    if (o.pose === "wrench") { limb([[56, 178], [82, 238], [84, 172]], 32, sl); g.save(); g.translate(86, 150); g.rotate(0.16); path(() => g.roundRect(-6, -78, 12, 92, 5), "#c3cde4"); path(() => { g.arc(0, -84, 18, -1.05, 4.19, false); g.lineTo(-5, -84); g.lineTo(5, -84); g.closePath(); }, "#c3cde4"); g.restore(); dot(85, 153, 15.500, skin); }
    if (o.pose === "box") { limb([[-56, 178], [-70, 240], [-52, 278]], 32, sl); limb([[56, 178], [70, 240], [52, 278]], 32, sl); path(() => g.roundRect(-54, 216, 108, 78, 5), "#d99a5b"); path(() => g.roundRect(-54, 216, 108, 15, 5), "#e8b177"); g.fillStyle = "#f3d3a6"; g.fillRect(-9, 216, 18, 78); dot(-55, 282, 14, skin); dot(55, 282, 14, skin); }
    return c;
  }
  return { draw, count: P.length };
})();
```


---

## File: kits/flat-world/world.js

```js
/* Crouse reel, 0-10.4 s, every picture on its own word (three.js r158, one continuous world, no cuts).
   کروز 0.00 logo | مجموعه صنعتی 0.82 the plant rises under its sign | ۱۳ هزار 2.24 the number, people fill the yard 1.75-3.2 | چالش‌های متعددی 4.28-4.98 three warnings land:
   dollar, parts, power (the three the narration then names) | یکیش قیمت دلار 6.62-7.56 the dollar warning comes forward, spins into a coin | ۷ برابر 8.34-8.98 seven coins.
   World.render(t, ft): t = moment, ft = time of the frame. The camera direction is fixed. Ground places are G(r, f): r to the right, f towards the camera. */
window.World = (function () {
  const T = THREE, W = 1080, H = 1920, AZ = 39.7 * Math.PI / 180, EL = 44 * Math.PI / 180, FOV = 9, FAR = 3.168, K = H / (2 * Math.tan(FOV / 2 * Math.PI / 180));
  const cl = (x) => Math.max(0, Math.min(1, x)), mix = (a, b, k) => a + (b - a) * k, seg = (t, a, b) => cl((t - a) / (b - a)), ss = (x) => { x = cl(x); return x * x * (3 - 2 * x); }, io = (x) => { x = cl(x); return x < 0.5 ? 4 * x * x * x : 1 - Math.pow(-2 * x + 2, 3) / 2; }, eo = (x) => 1 - Math.pow(1 - cl(x), 3), back = (x) => { x = cl(x); return 1 + 2.2 * Math.pow(x - 1, 3) + 1.2 * Math.pow(x - 1, 2); };
  const rnd = (n) => { const s = Math.sin(n * 127.1 + 11.7) * 43758.5453; return s - Math.floor(s); }, ring = (x, f, d) => x <= 0 ? 0 : Math.exp(-d * x) * Math.sin(f * x);
  const DIR = new T.Vector3(Math.cos(EL) * Math.sin(AZ), Math.sin(EL), Math.cos(EL) * Math.cos(AZ)), RIGHT = new T.Vector3(Math.cos(AZ), 0, -Math.sin(AZ)), UP = new T.Vector3().crossVectors(DIR, RIGHT), GF = new T.Vector3(Math.sin(AZ), 0, Math.cos(AZ)), G = (r, f, y = 0) => new T.Vector3().addScaledVector(RIGHT, r).addScaledVector(GF, f).setY(y);
  const HIT = [7.56, 8.38, 8.5, 8.62, 8.74, 8.86, 8.98], WARN = [4.32, 4.66, 4.98], CP = G(-1.35, 4.5), SIGN = G(0.1, -0.7, 4.35);
  let r, scene, cam, img, S = {}, M = {}, coins = [], digits = {}, word, big, parts = [], crowd = [], body, head, hat, legs, N = 0, slabs = [], logoC, logoT;

  const cv = (w, h, f) => { const c = document.createElement("canvas"); c.width = w; c.height = h; f(c.getContext("2d"), w, h); const t = new T.CanvasTexture(c); t.colorSpace = T.SRGBColorSpace; t.anisotropy = 8; return t; };
  const std = (color, rough, metal, x = {}) => new T.MeshLambertMaterial(Object.assign({ color }, x.map ? { map: x.map } : {})), flat = (color) => new T.MeshBasicMaterial({ color });
  const solid = (shapes, depth, bevel, mats) => { const g = new T.ExtrudeGeometry(shapes, { depth, bevelEnabled: true, bevelSize: bevel, bevelThickness: bevel, bevelSegments: 4, curveSegments: 20 }); g.translate(0, 0, -depth / 2); const m = new T.Mesh(g, mats); m.castShadow = true; return m; };
  const dollar = (s) => { const sh = new T.Shape(), o = [], D = Math.PI / 180, arc = (a, b, q, cy) => { for (let i = 0; i <= 26; i++) { const e = mix(a, b, i / 26); o.push([q * Math.cos(e), cy + q * Math.sin(e)]); } }; arc(25 * D, 270 * D, 0.43, 0.32); arc(90 * D, -155 * D, 0.21, -0.32); arc(-155 * D, 90 * D, 0.43, -0.32); arc(270 * D, 25 * D, 0.21, 0.32); o.forEach(([x, y], i) => i ? sh.lineTo(x * s, y * s) : sh.moveTo(x * s, y * s)); return sh; };

  function init(images) {
    img = images; r = new T.WebGLRenderer({ antialias: true, preserveDrawingBuffer: true }); r.setPixelRatio(1); r.setSize(W, H, false); r.toneMapping = T.NoToneMapping; r.shadowMap.enabled = true; r.shadowMap.type = T.PCFSoftShadowMap;
    scene = new T.Scene(); scene.background = new T.Color(0x0c2f9c); cam = new T.PerspectiveCamera(FOV, W / H, 10, 260);
    S.hemi = new T.HemisphereLight(0xffffff, 0x8fa4e8, 1.75); scene.add(S.hemi);
    const sun = S.sun = new T.DirectionalLight(0xffffff, 2); sun.castShadow = true; sun.shadow.mapSize.set(3072, 3072); Object.assign(sun.shadow.camera, { left: -13, right: 13, top: 15, bottom: -15, near: 1, far: 70 }); sun.shadow.bias = -0.0005; sun.shadow.normalBias = 0.025; sun.shadow.radius = 7; scene.add(sun, sun.target); S.red = new T.PointLight(0xff3018, 0, 26, 1.5); scene.add(S.red);

    // ground: a lit yard that falls off into the dark, fine drawing-board grid
    const gt = cv(2048, 2048, (g) => { g.fillStyle = "#1a4fe0"; g.fillRect(0, 0, 2048, 2048); g.strokeStyle = "rgba(255,255,255,0.05)"; g.lineWidth = 2; for (let i = 0; i <= 32; i++) { g.beginPath(); g.moveTo(i * 64, 0); g.lineTo(i * 64, 2048); g.moveTo(0, i * 64); g.lineTo(2048, i * 64); g.stroke(); } const q = g.createRadialGradient(1024, 1024, 120, 1024, 1024, 760); q.addColorStop(0, "rgba(10,38,140,0)"); q.addColorStop(0.5, "rgba(10,38,140,0.45)"); q.addColorStop(1, "rgba(10,38,140,1)"); g.fillStyle = q; g.fillRect(0, 0, 2048, 2048); });
    const gm = S.ground = new T.Mesh(new T.PlaneGeometry(72, 72), std(0xffffff, 0.55, 0.1, { map: gt, envMapIntensity: 0.35 })); gm.rotation.x = -Math.PI / 2; gm.position.copy(G(0, 3)); gm.receiveShadow = true; scene.add(gm);

    // ---- the plant, an architect's model: white bodies, lit glass
    const wall = std(0xf3f6ff, 0.62, 0, { envMapIntensity: 0.55 }), wall2 = std(0xc3d0f2, 0.6, 0, { envMapIntensity: 0.5 }), steel = std(0x9fb0dc), tank = std(0xdfe7fb); M.glass = []; const win = (cols, rows) => { const t = cv(512, 512, (g) => { g.fillStyle = "#16235c"; g.fillRect(0, 0, 512, 512); const cw = 512 / cols, ch = 512 / rows; for (let i = 0; i < cols; i++) for (let j = 0; j < rows; j++) { const l = rnd(i * 7 + j * 13 + cols); g.fillStyle = l > 0.22 ? (l > 0.72 ? "#ffd9a0" : "#bfe6ff") : "#3a4f9c"; g.fillRect(i * cw + cw * 0.14, j * ch + ch * 0.18, cw * 0.72, ch * 0.62); } }); const m = new T.MeshBasicMaterial({ map: t, toneMapped: false }); M.glass.push(m); return m; };
    const part = (t0, d, build) => { const g = new T.Group(); build((geo, mat, x, y, z) => { const m = new T.Mesh(geo, mat); m.position.set(x, y, z); m.castShadow = m.receiveShadow = true; g.add(m); return m; }); scene.add(g); parts.push({ g, t0, d }); return g; }, B = (a, b, c) => new T.BoxGeometry(a, b, c), pane = (w, h, c, rw) => [new T.PlaneGeometry(w, h), win(c, rw)];
    const X0 = -1.9; part(0.8, 0.5, (add) => { add(B(5.2, 1.5, 3.6), wall, 0.6, 0.75, 0); add(B(5.3, 0.1, 3.7), wall2, 0.6, 0.05, 0); const a = add(...pane(4.6, 0.5, 14, 1), 0.6, 0.98, 1.806); a.castShadow = false; for (let i = 0; i < 3; i++) { add(B(0.92, 0.72, 0.06), steel, -0.9 + i * 1.5, 0.36, 1.81); for (let k = 0; k < 5; k++) add(B(0.92, 0.015, 0.02), wall2, -0.9 + i * 1.5, 0.12 + k * 0.14, 1.845); } const b = add(...pane(3.1, 0.5, 9, 1), 3.206, 0.98, 0); b.rotation.y = Math.PI / 2; b.castShadow = false; });
    part(0.98, 0.42, (add) => { for (let i = 0; i < 4; i++) { const s = new T.Shape(); s.moveTo(0, 0); s.lineTo(1.28, 0); s.lineTo(1.28, 0.72); s.closePath(); const g = new T.ExtrudeGeometry(s, { depth: 3.56, bevelEnabled: false }); add(g, wall, X0 - 0.05 + i * 1.3, 1.5, -1.78); const p = add(...pane(3.4, 0.56, 12, 1), X0 + 1.236 + i * 1.3, 1.84, 0); p.rotation.y = Math.PI / 2; p.castShadow = false; } });
    part(0.9, 0.5, (add) => { add(B(1.7, 3.0, 3.2), wall, -3.0, 1.5, -0.2); add(B(1.8, 0.12, 3.3), wall2, -3.0, 3.06, -0.2); const a = add(...pane(1.45, 2.4, 4, 6), -3.0, 1.6, 1.406); a.castShadow = false; });
    part(1.08, 0.42, (add) => { for (const [x, z, h] of [[4.0, -0.7, 2.3], [4.0, 0.45, 1.9]]) { add(new T.CylinderGeometry(0.46, 0.46, h, 40), tank, x, h / 2, z); add(new T.SphereGeometry(0.46, 40, 12, 0, 6.283, 0, 1.57), tank, x, h, z); add(new T.TorusGeometry(0.47, 0.025, 8, 48), wall2, x, h * 0.62, z).rotation.x = 1.57; } });
    part(1.16, 0.4, (add) => { for (const [x, z, h] of [[-1.5, -2.3, 4.0], [-0.6, -2.3, 3.4]]) { add(new T.CylinderGeometry(0.17, 0.26, h, 32), wall, x, h / 2, z); for (const q of [0.8, 0.9]) add(new T.CylinderGeometry(0.195, 0.2, 0.14, 32), std(0xe4502c, 0.5), x, h * q, z); } });
    // ---- the sign with the untouched logo on white
    const im = img.logo; logoC = document.createElement("canvas"); logoC.width = 2048; logoC.height = 1216; logoT = new T.CanvasTexture(logoC); logoT.colorSpace = T.SRGBColorSpace; logoT.anisotropy = 8; logoT.generateMipmaps = true;
    const rr = (w, h, q) => { const s = new T.Shape(), x = w / 2, y = h / 2; s.moveTo(-x + q, -y); s.lineTo(x - q, -y); s.absarc(x - q, -y + q, q, -1.5708, 0); s.lineTo(x, y - q); s.absarc(x - q, y - q, q, 0, 1.5708); s.lineTo(-x + q, y); s.absarc(-x + q, y - q, q, 1.5708, 3.1416); s.lineTo(-x, -y + q); s.absarc(-x + q, -y + q, q, 3.1416, 4.7124); return s; };
    S.sign = new T.Group(); const plate = solid(rr(4.78, 2.86, 0.23), 0.1, 0.001, flat(0xa9b9e8)); S.sign.add(plate); const fg = new T.ShapeGeometry(rr(4.6, 2.68, 0.17), 16), fu = fg.attributes.uv, fp = fg.attributes.position; for (let i = 0; i < fu.count; i++) fu.setXY(i, fp.getX(i) / 4.6 + 0.5, fp.getY(i) / 2.68 + 0.5); const fm = S.face = new T.Mesh(fg, new T.MeshBasicMaterial({ map: logoT, toneMapped: false })); fm.position.z = 0.056; S.sign.add(fm); scene.add(S.sign);
    S.posts = [-1.5, 1.5].map((x) => { const m = new T.Mesh(new T.CylinderGeometry(0.07, 0.07, 1, 16), steel); m.castShadow = true; m.userData.x = x; scene.add(m); return m; });

    // ---- people of the yard: ten drawn workers (workers.js), each card faces the camera
    const cols = 15, rows = 15; for (let j = 0; j < rows; j++) for (let i = 0; i < cols; i++) { const n = j * cols + i, x = (i - (cols - 1) / 2) * 0.72 + (rnd(n) - 0.5) * 0.16 + (j % 2 ? 0.18 : -0.18), f = 4.1 + j * 0.84 + (rnd(n * 3) - 0.5) * 0.16; if (Math.abs(x) < 4.25 && f > 5.45 && f < 12.2) continue; crowd.push({ x, f, n, v: Math.floor(rnd(n * 11 + 2) * Workers.count), t0: 1.72 + Math.hypot(x * 0.55, f - 4) * 0.1 + rnd(n * 5) * 0.12 }); } N = crowd.length;
    const pg = new T.PlaneGeometry(0.64, 1.28); pg.translate(0, 0.62, 0); S.men = []; for (let v = 0; v < Workers.count; v++) { const tx = new T.CanvasTexture(Workers.draw(v)); tx.colorSpace = T.SRGBColorSpace; tx.anisotropy = 4; const list = crowd.filter((c) => c.v === v), m = new T.InstancedMesh(pg, new T.MeshBasicMaterial({ map: tx, side: T.DoubleSide, alphaTest: 0.35, alphaToCoverage: true }), Math.max(1, list.length)); m.count = list.length; m.frustumCulled = false; list.forEach((c, i) => { c.m = m; c.i = i; }); scene.add(m); S.men.push(m); }
    const sg = new T.PlaneGeometry(0.9, 0.5); sg.rotateX(-Math.PI / 2); S.foot = new T.InstancedMesh(sg, new T.MeshBasicMaterial({ map: cv(128, 64, (g) => { const q = g.createRadialGradient(64, 32, 0, 64, 32, 32); q.addColorStop(0, "rgba(4,14,70,0.55)"); q.addColorStop(1, "rgba(4,14,70,0)"); g.setTransform(2, 0, 0, 1, -64, 0); g.fillStyle = q; g.fillRect(0, 0, 128, 64); }), transparent: true, depthWrite: false }), N); S.foot.frustumCulled = false; scene.add(S.foot);

    // ---- three warnings, solid: dollar, gear (parts), bolt (power)
    const tri = (R, q) => { const s = new T.Shape(), P = [90, 210, 330].map((a) => [R * Math.cos(a * Math.PI / 180), R * Math.sin(a * Math.PI / 180)]), n = 3; for (let i = 0; i < n; i++) { const a = P[i], b = P[(i + 1) % n], z = P[(i + 2) % n], u = (p, w) => { const l = Math.hypot(w[0] - p[0], w[1] - p[1]); return [(w[0] - p[0]) / l, (w[1] - p[1]) / l]; }, d1 = u(a, b), d2 = u(b, z), k = q * 1.732; if (!i) s.moveTo(a[0] + d1[0] * k, a[1] + d1[1] * k); s.lineTo(b[0] - d1[0] * k, b[1] - d1[1] * k); s.quadraticCurveTo(b[0], b[1], b[0] + d2[0] * k, b[1] + d2[1] * k); } return s; };
    const redM = M.red = flat(0xf23a22), whiteM = flat(0xffffff); const gear = new T.Shape(); for (let i = 0; i < 36; i++) { const a = i / 36 * 6.2832, q = [0.5, 0.5, 0.39, 0.39][(i + 1) % 4]; i ? gear.lineTo(q * Math.cos(a), q * Math.sin(a)) : gear.moveTo(q * Math.cos(a), q * Math.sin(a)); } gear.holes.push(new T.Path().absarc(0, 0, 0.17, 0, 6.2832, true)); const bolt = new T.Shape(); [[0.1, 0.62], [-0.36, -0.1], [-0.05, -0.1], [-0.14, -0.62], [0.36, 0.14], [0.04, 0.14]].forEach(([x, y], i) => i ? bolt.lineTo(x, y) : bolt.moveTo(x, y));
    [[-2.5, 4.5, 0], [0.08, 5.6, 1], [2.66, 4.5, 2]].forEach(([x, f, k]) => { const g = new T.Group(), q = new T.Group(); q.add(solid(tri(1.52, 0.3), 0.05, 0.012, [redM, flat(0xb3200f)])); const line = tri(1.3, 0.24); line.holes.push(tri(1.16, 0.2)); const l = solid(line, 0.004, 0.001, whiteM); l.position.z = 0.045; q.add(l); if (k === 0) { const a = solid(dollar(0.54), 0.004, 0.001, whiteM), b = solid(rr(0.09, 0.98, 0.03), 0.004, 0.001, whiteM); a.position.set(0, 0, 0.046); b.position.set(0, 0, 0.044); q.add(a, b); } else { const a = solid(k === 1 ? gear : bolt, 0.004, 0.001, whiteM); a.position.set(0, k === 1 ? -0.04 : 0.02, 0.046); a.scale.set(k === 1 ? 0.88 : 0.84, k === 1 ? 0.88 : 0.84, 1); q.add(a); } q.position.y = 0.8; g.add(q); g.visible = false; scene.add(g); slabs.push({ g, q, p: G(x, f), k }); });
    S.rings = []; for (let i = 0; i < 10; i++) { const m = new T.Mesh(new T.RingGeometry(0.955, 1, 96), new T.MeshBasicMaterial({ color: 0xff4020, transparent: true, depthWrite: false, toneMapped: false })); m.rotation.x = -Math.PI / 2; m.visible = false; scene.add(m); S.rings.push(m); }

    // ---- coins
    const prof = [[0, 0.11], [1.2, 0.11], [1.26, 0.13], [1.3, 0.17], [1.41, 0.17], [1.47, 0.15], [1.5, 0.11], [1.5, -0.11], [1.47, -0.15], [1.41, -0.17], [1.3, -0.17], [1.26, -0.13], [1.2, -0.11], [0, -0.11]].reverse().map(([x, y]) => new T.Vector2(x, y)), gold = std(0xffc247), edge = std(0xe89a2c), sign$ = std(0xd98a1f), cg = new T.LatheGeometry(prof, 96), reed = new T.CylinderGeometry(1.5, 1.5, 0.22, 240, 1, true), rp = reed.attributes.position; for (let i = 0; i < rp.count; i++) { const q = i % 241 % 2 ? 1.004 : 1.02; rp.setX(i, rp.getX(i) * q); rp.setZ(i, rp.getZ(i) * q); } reed.computeVertexNormals();
    const eg = new T.ExtrudeGeometry(dollar(1), { depth: 0.05, bevelEnabled: true, bevelSize: 0.02, bevelThickness: 0.025, bevelSegments: 4 }); eg.rotateX(-Math.PI / 2); const bar = new T.BoxGeometry(0.17, 0.12, 1.9); for (let i = 0; i < 7; i++) { const c = new T.Group(), s = new T.Mesh(eg, sign$), v = new T.Mesh(bar, sign$); s.position.y = v.position.y = 0.12; c.add(new T.Mesh(cg, gold), new T.Mesh(reed, edge), s, v); c.children.forEach((m) => { m.castShadow = m.receiveShadow = true; }); c.visible = false; scene.add(c); coins.push(c); }

  }

  // the stripes of the logo slide into their places; from 0.5 s on it is the plain, complete logo
  let logoK = -1, CUT; const cuts = () => { const im = img.logo, c = document.createElement('canvas'); c.width = im.naturalWidth; c.height = im.naturalHeight; const g = c.getContext('2d'); g.drawImage(im, 0, 0); const d = g.getImageData(0, 0, c.width, c.height).data, row = (y) => { for (let x = 0; x < c.width; x++) if (d[(y * c.width + x) * 4] < 190) return true; return false; }, o = [0]; let on = row(3), end = 0; for (let y = 4; y < c.height; y++) { const q = row(y); if (q && !on && o.length < 13) o.push(Math.round((end + y) / 2)); if (!q && on) end = y; on = q; } return o; }; function logo(t) {
    const k = Math.min(1, t / 0.5); if (k === logoK) return; logoK = k; CUT = CUT || cuts(); const g = logoC.getContext("2d"), im = img.logo, LW = 1620, s = LW / im.naturalWidth, x0 = 214, y0 = (1216 - im.naturalHeight * s) / 2; g.globalAlpha = 1; g.fillStyle = "#fff"; g.fillRect(0, 0, 2048, 1216); const last = CUT.length - 1;
    CUT.forEach((y, i) => { const e = (i === last ? im.naturalHeight : CUT[i + 1]) - y, q = eo(seg(t + 0.22, 0.01 * i, 0.01 * i + 0.4)); if (k === 1 || i < last) g.drawImage(im, 0, y, im.naturalWidth, e, x0 + (k === 1 ? 0 : (1 - q) * (i % 2 ? 900 : -900)), y0 + y * s, LW, e * s); else { g.globalAlpha = q; g.drawImage(im, 0, y, im.naturalWidth, e, x0, y0 + y * s + (1 - q) * 60, LW, e * s); g.globalAlpha = 1; } }); logoT.needsUpdate = true;
  }

  function camera(t) {
    const keys = [[0, 0, 0, 0, 17.6], [0.7, 0, 0, 0, 18.4], [1.72, 0, 1.0, 1.5, 33, 1], [2.7, 0, 4.5, 0.8, 34, 1], [3.95, 0, 4.6, 0.8, 33.4, 1], [4.75, 0.08, 3.0, 0.9, 31, 1], [6.35, 0.08, 3.0, 0.9, 30, 1], [7.3, 0.05, 3.1, 1.1, 30, 1], [7.66, 0.05, 3.1, 1.1, 30, 1], [8.5, 0.15, 5.8, 1.7, 33.5, 1], [10.5, 0.15, 5.8, 1.7, 32.4, 1]], at = (k) => k[5] ? G(k[1], k[2], k[3]) : SIGN.clone(); let i = 0; while (i < keys.length - 2 && t > keys[i + 1][0]) i++; const a = keys[i], b = keys[i + 1], u = seg(t, a[0], b[0]), q = i === 1 || i === 4 || i === 8 ? io(u) : ss(u), p = at(a).lerp(at(b), q); let sh = 0; [...WARN, ...HIT].forEach((h, j) => { sh += ring(t - h, 46, 9) * (j < 3 ? 0.09 : j === 3 ? 0.12 : 0.05); }); p.y += sh; return { p, d: mix(a[4], b[4], q) };
  }
  const D0 = 12, hud = (g, px, py, rx, ry, s) => { const u = K / D0; g.position.copy(cam.position).addScaledVector(DIR, -D0).addScaledVector(RIGHT, (px - 540) / u).addScaledVector(UP, (960 - py) / u); g.quaternion.copy(cam.quaternion); g.rotateY(ry); g.rotateX(rx); g.scale.setScalar(Math.max(0.001, s)); };
  const mt = new T.Matrix4(), qt = new T.Quaternion(), eu = new T.Euler(), ps = new T.Vector3(), sc = new T.Vector3(), yaw = new T.Quaternion().setFromAxisAngle(new T.Vector3(0, 1, 0), AZ), X = new T.Vector3(1, 0, 0), Yv = new T.Vector3(0, 1, 0), Zv = new T.Vector3(0, 0, 1);

  function render(t, ft = t) {
    const C = camera(t); cam.position.copy(C.p).addScaledVector(DIR, C.d * FAR); cam.up.set(0, 1, 0); cam.lookAt(C.p); cam.updateMatrixWorld(); logo(t);
    const tc = G(0, 4); S.sun.target.position.copy(tc); S.sun.position.copy(tc).add(new T.Vector3(-14, 24, 4));
    const alarm = ss(seg(t, 4.3, 4.6)) * (1 - 0.45 * ss(seg(t, 6.4, 7.2))), pulse = alarm * (0.72 + 0.28 * Math.sin((t - 4.3) * 9)), calm = 1 - 0.3 * alarm; r.toneMappingExposure = 1.02 * mix(1, 0.8, alarm); S.sun.intensity = 2 * calm; S.hemi.intensity = 1.75 * mix(1, 0.86, alarm); S.red.intensity = 34 * pulse; S.red.position.copy(G(0, 4.6, 2.6));

    // plant and sign
    S.ground.material.color.setRGB(mix(1, 1.25, alarm), mix(1, 0.42, alarm), mix(1, 0.55, alarm));
    parts.forEach(({ g, t0, d }) => { const k = back(seg(t, t0, t0 + d)); g.visible = t > t0; g.scale.set(1, Math.max(0.001, k), 1); }); const lit = ss(seg(t, 1.35, 1.75)), fl = 1 - 0.5 * alarm * (Math.sin(t * 31) > 0.55 && t > 4.9 && t < 6.3 ? 1 : 0); M.glass.forEach((m, i) => { const e = mix(0.25, 1.15, lit) * fl; m.color.setRGB(e, e * mix(1, 0.5, pulse), e * mix(1, 0.4, pulse)); });
    const pull = io(seg(t, 0.72, 1.7)); S.sign.position.copy(SIGN); qt.copy(cam.quaternion); S.sign.quaternion.copy(qt).slerp(yaw, pull * 0.62); S.face.material.color.setScalar(mix(1, 0.8, alarm)); S.posts.forEach((m) => { const h = (SIGN.y - 0.8) * eo(seg(t, 0.7, 1.15)); m.visible = h > 0.05; m.scale.y = Math.max(0.01, h); m.position.copy(SIGN).addScaledVector(RIGHT, m.userData.x).addScaledVector(GF, -0.25).setY(SIGN.y - 0.9 - h / 2); });

    // people: they fill the yard from the gate outwards, then step back from the warnings
    crowd.forEach((c, i) => { const a = t - c.t0, k = back(seg(a, 0, 0.34)), walk = 1 - eo(seg(a, 0, 0.9)), hit = t - 4.3 - (c.f - 4) * 0.03, rec = hit > 0 ? 1 - Math.exp(-6 * hit) : 0, hop = hit > 0 ? Math.abs(Math.sin(hit * 11)) * Math.exp(-4.5 * hit) * 0.28 : 0, s = a > 0 ? Math.max(0.001, k) * 1.1 : 0.0001, away = io(seg(t, 7.64 + rnd(c.n) * 0.12, 8.34 + rnd(c.n) * 0.12)), P = G(c.x * (c.f > 5.45 && c.f < 12.2 ? 1 + rec * 0.4 : 1), c.f + walk * 0.9 + rec * (c.f < 5.45 ? 4.9 : c.f > 12.2 ? -0.8 : 0) + away * 4.9); qt.setFromAxisAngle(Yv, AZ); mt.compose(P.clone().setY(0.02), qt, sc.setScalar(s * (1 - hop))); S.foot.setMatrixAt(i, mt);
      qt.copy(cam.quaternion).multiply(new T.Quaternion().setFromAxisAngle(Zv, 0.07 * walk * Math.sin(a * 15 + c.n) + 0.022 * Math.sin(t * 1.9 + c.n * 1.7) + hop * 0.5 * (c.n % 2 ? 1 : -1))); P.y += hop + 0.03; sc.set(s * (c.n % 3 ? 1 : -1), s * (1 + 0.012 * Math.sin(t * 2.6 + c.n)), s); c.m.setMatrixAt(c.i, mt.compose(P, qt, sc)); }); S.men.forEach((m) => { m.instanceMatrix.needsUpdate = true; m.visible = t > 1.7; m.material.color.setRGB(1, mix(1, 0.82, alarm), mix(1, 0.84, alarm)); }); S.foot.instanceMatrix.needsUpdate = true; S.foot.visible = t > 1.7;

    // warnings; number 0 (dollar) comes forward on «یکیش», spins and is a coin when its edge passes the lens
    const pick = io(seg(t, 6.45, 7.0)), spin = io(seg(t, 6.85, 7.42)) * Math.PI * 2, swapT = spin > Math.PI * 0.5; slabs.forEach(({ g, q, p, k }, i) => { const a = t - WARN[i], f = seg(t, WARN[i] - 0.3, WARN[i]), sink = i ? io(seg(t, 6.5, 7.0)) : 0; g.visible = t > WARN[i] - 0.3 && sink < 1 && !(i === 0 && swapT); g.position.copy(p); if (i === 0) g.position.lerp(CP, pick); g.position.y = (1 - f * f) * 12 + (a > 0 ? Math.abs(ring(a, 19, 8)) * 0.3 : 0) - sink * 3 + (i ? 0 : pick * 0.35); g.quaternion.copy(yaw); g.rotateY((i - 1) * -0.12 * (1 - (i ? 0 : pick)) + (i ? 0 : spin) + (1 - f) * 0.7); g.rotateX(-0.2 + (a > 0 ? 0.08 * ring(a, 24, 7) : 0)); q.scale.setScalar(i ? 1 : 1 + 0.12 * pick); });
    let ri = 0; const wave = (h, p, c, R) => { const k = seg(t, h, h + 0.7), m = S.rings[ri++]; m.visible = t > h && k < 1; if (!m.visible) return; m.position.copy(p).setY(0.03); m.scale.setScalar(0.6 + eo(k) * R); m.material.opacity = (1 - k) * 0.85; m.material.color.setRGB(...c); }; WARN.forEach((h, i) => wave(h, slabs[i].p, [1, 0.5, 0.42], 3)); HIT.forEach((h, i) => wave(h, CP, [1, 0.86, 0.5], i ? 2 : 3));

    // coins
    const vis = HIT.filter((h) => ft >= h).length; coins.forEach((c, i) => { const h = HIT[i], a = t - h, w = Math.exp(-9 * Math.max(0, a)); if (i === 0) { c.visible = swapT; const fall = Math.pow(seg(t, 7.3, 7.56), 2); c.position.copy(CP).setY(mix(1.85, 0.18, fall) + (a > 0 ? Math.abs(Math.sin(a * 18)) * 0.14 * w : 0)); c.quaternion.copy(yaw).multiply(qt.setFromAxisAngle(Yv, spin * (1 - fall) + fall * 0.25)).multiply(new T.Quaternion().setFromAxisAngle(X, mix(1.37, 0, fall) + (a > 0 ? 0.07 * w * Math.sin(a * 30) : 0))); return; }
      const f = seg(t, h - 0.42, h), fall = 1 - f * f; c.visible = t > h - 0.42; if (!c.visible) return; c.position.copy(CP).add(new T.Vector3((rnd(i * 3 + 1) - 0.5) * 0.2, 0.18 + i * 0.365 + fall * 11 + (a > 0 ? Math.abs(Math.sin(a * 18)) * 0.16 * w : 0), (rnd(i * 5 + 2) - 0.5) * 0.2)); c.rotation.set(fall * 0.5 + (a > 0 ? 0.07 * w * Math.sin(a * 30) : 0), 0.7 + i * 0.5 + fall * 1.4, fall * -0.35 + (a > 0 ? 0.06 * w * Math.cos(a * 26) : 0)); });

    if (World.post) World.post(t, ft);   // the places after 10.4 s (rest.js) live in the same scene
    r.render(scene, cam); return r.domElement;
  }
  return { init, render, HIT, post: null, kit: () => ({ r, scene, cam, img, S, M, coins, parts, crowd, slabs, cv, std, flat, solid, AZ, EL, FAR, DIR, RIGHT, UP, GF, G, cl, mix, seg, ss, io, eo, back, rnd, ring }) };
})();
```


---

## File: kits/presenter-3d/battery3d.js

```js
/* The iOS battery icon (the user's PNG: rounded body + separate half-disc tip) as a solid 3D object. three.js r158.
   Polished metal frame, dark inside, a luminous green block that fills it with light pulses running through, glass front with studio reflections.
   Bat3D.render({ t, lvl, hot, flow, text, unit, bolt, rx, ry, rz, flat, ring, ringAt }) returns a canvas with a transparent background:
   upright 700x1200, or with flat:true lying like the icon, 1200x700. Both are 193 px per unit; the battery is about 985 x 455 px. Everything depends only on the options. */
window.Bat3D = (function () {
  const T = THREE, BW = 2.36, BH = 4.5, RAD = 0.42, DEP = 1.02, FR = 0.13, GAP = 0.11, Y = -0.32;   // PNG: 370 x 194, corner 34, gap 18, tip 36 x 86
  const r = new T.WebGLRenderer({ alpha: true, antialias: true, preserveDrawingBuffer: true }); r.setPixelRatio(1); r.setClearColor(0x000000, 0); r.toneMapping = T.LinearToneMapping; r.toneMappingExposure = 0.9; let mode = null;
  const scene = new T.Scene(), cam = new T.PerspectiveCamera(22, 7 / 12, 1, 60); cam.position.set(0, 1.1, 16); cam.lookAt(0, 0, 0);
  const st = new T.Scene(); st.add(new T.Mesh(new T.BoxGeometry(40, 40, 40), new T.MeshBasicMaterial({ color: 0x0b1024, side: T.BackSide })));
  const box = (w, h, x, y, z, c) => { const m = new T.Mesh(new T.PlaneGeometry(w, h), new T.MeshBasicMaterial({ color: new T.Color(...c), side: T.DoubleSide, toneMapped: false })); m.position.set(x, y, z); m.lookAt(0, 0, 0); st.add(m); };
  box(5, 14, -11, 3, 5, [6, 6.2, 6.6]); box(3, 14, 12, 1, 3, [3, 4.4, 8]); box(13, 7, 0, 14, 4, [5, 5.2, 5.6]); box(10, 3, 0, -13, 4, [1, 1.4, 2.4]); box(4, 14, -9, 0, -10, [2, 3, 5]); box(22, 20, 0, 0, 16, [0.85, 0.92, 1.08]); box(4, 14, 9, 0, -10, [2, 3, 5]);
  scene.environment = new T.PMREMGenerator(r).fromScene(st, 0.04).texture; const key = new T.DirectionalLight(0xffffff, 1.4); key.position.set(-3, 6, 7); scene.add(key);

  const g = new T.Group(), b = new T.Group(); scene.add(g); g.add(b);
  const path = (P, w, h, rb, rt, y0) => { const x = w / 2, y1 = y0 + h, Q = Math.PI / 2; P.moveTo(-x + rb, y0); P.lineTo(x - rb, y0); P.absarc(x - rb, y0 + rb, rb, -Q, 0); P.lineTo(x, y1 - rt); P.absarc(x - rt, y1 - rt, rt, 0, Q); P.lineTo(-x + rt, y1); P.absarc(-x + rt, y1 - rt, rt, Q, 2 * Q); P.lineTo(-x, y0 + rb); P.absarc(-x + rb, y0 + rb, rb, 2 * Q, 3 * Q); return P; };
  const ext = (s, d, bv, seg = 6) => { const e = new T.ExtrudeGeometry(s, { depth: d - 2 * bv, bevelEnabled: true, bevelSize: bv, bevelThickness: bv, bevelOffset: -bv, bevelSegments: seg, curveSegments: 32 }); e.translate(0, 0, -(d - 2 * bv) / 2); return e; };
  const metal = new T.MeshStandardMaterial({ color: 0xb4bccb, metalness: 1, roughness: 0.26 }), add = (geo, m, o = 0, p = b) => { const x = new T.Mesh(geo, m); x.renderOrder = o; p.add(x); return x; };

  // frame with a real hole, dark back, separate half-disc tip
  const fs = path(new T.Shape(), BW, BH, RAD, RAD, -BH / 2); fs.holes.push(path(new T.Path(), BW - 2 * FR, BH - 2 * FR, RAD - FR, RAD - FR, -BH / 2 + FR)); add(ext(fs, DEP, 0.045), metal);
  const inner = (z) => { const s = new T.ShapeGeometry(path(new T.Shape(), BW - 2 * FR + 0.04, BH - 2 * FR + 0.04, RAD - FR, RAD - FR, -BH / 2 + FR - 0.02), 32); s.translate(0, 0, z); return s; };
  add(inner(-DEP / 2 + 0.06), new T.MeshStandardMaterial({ color: 0x070c1e, metalness: 0.1, roughness: 0.6, envMapIntensity: 0.15, side: T.DoubleSide }));
  const tip = new T.Shape(), tr = 0.54, ty = BH / 2 + 0.2; tip.moveTo(-tr, ty); tip.absellipse(0, ty, tr, 0.46, Math.PI, 0, true); tip.lineTo(-tr, ty); add(ext(tip, DEP * 0.72, 0.05), metal);

  // the charge: brighter towards its front, light pulses (uFlow) run through it
  const gel = new T.MeshPhysicalMaterial({ color: 0x10c768, roughness: 0.32, metalness: 0, clearcoat: 1, clearcoatRoughness: 0.16, envMapIntensity: 0.12, emissive: 0x0bd069, emissiveIntensity: 0.42 }), U = { uTop: { value: 0 }, uLo: { value: 0 }, uFlow: { value: 0 }, uT: { value: 0 }, uZ: { value: 0 } };
  gel.onBeforeCompile = (s) => { Object.assign(s.uniforms, U); s.vertexShader = s.vertexShader.replace("#include <common>", "#include <common>\nvarying vec3 vP;").replace("#include <begin_vertex>", "#include <begin_vertex>\nvP = position;"); s.fragmentShader = s.fragmentShader.replace("#include <common>", "#include <common>\nvarying vec3 vP; uniform float uTop, uLo, uFlow, uT, uZ;").replace("#include <color_fragment>", "#include <color_fragment>\n float gh = clamp((vP.y - uLo) / max(0.01, uTop - uLo), 0., 1.); float gx = 1. - smoothstep(0.1, 1.05, abs(vP.x)); diffuseColor.rgb *= mix(0.62, 1.25, pow(gh, 0.8)); float zr = uZ * (1. - smoothstep(-1.23, -1.19, vP.y)); diffuseColor.rgb = mix(diffuseColor.rgb, vec3(0.10, 0.008, 0.01), zr);").replace("#include <emissivemap_fragment>", "#include <emissivemap_fragment>\n float pu = pow(0.5 + 0.5 * sin(vP.y * 2.6 - abs(vP.x) * 1.5 - uT * 9.), 5.); totalEmissiveRadiance = totalEmissiveRadiance * (0.18 + 0.95 * gx * gh + 0.9 * pow(gh, 9.)) + (totalEmissiveRadiance * 1.3 + vec3(0.12)) * pu * uFlow * (0.3 + 0.7 * gx); totalEmissiveRadiance = mix(totalEmissiveRadiance, vec3(0.16, 0.012, 0.012), zr);"); };
  const gm = add(new T.BufferGeometry(), gel, 1), glow = new T.PointLight(0x30ff90, 3.5, 4, 2); b.add(glow); let gk = "";

  // glass front: shadow under the frame, then reflections added on top
  const vig = new T.ShaderMaterial({ transparent: true, depthWrite: false, vertexShader: "varying vec2 p; void main(){ p = position.xy; gl_Position = projectionMatrix*modelViewMatrix*vec4(position,1.); }", fragmentShader: `varying vec2 p; void main(){ vec2 h = vec2(${((BW - 2 * FR) / 2).toFixed(3)}, ${((BH - 2 * FR) / 2).toFixed(3)}), q = abs(p) - h + ${(RAD - FR).toFixed(3)}; float d = length(max(q, 0.)) + min(max(q.x, q.y), 0.) - ${(RAD - FR).toFixed(3)}; gl_FragColor = vec4(0.0, 0.015, 0.05, 0.62 * exp(d * 9.)); }` }); add(inner(DEP / 2 - 0.05), vig, 4);
  const ADD = { transparent: true, depthWrite: false, blending: T.CustomBlending, blendEquation: T.AddEquation, blendSrc: T.OneFactor, blendDst: T.OneFactor, blendSrcAlpha: T.ZeroFactor, blendDstAlpha: T.OneFactor };
  add(inner(DEP / 2 - 0.045), new T.MeshPhysicalMaterial(Object.assign({ color: 0, roughness: 0.09, metalness: 0, ior: 1.5, envMapIntensity: 0.22 }, ADD)), 5);
  const swU = { o: { value: 0 }, f: { value: 0 } }; add(inner(DEP / 2 - 0.04), new T.ShaderMaterial(Object.assign({ uniforms: swU, vertexShader: "varying vec2 p; void main(){ p = position.xy; gl_Position = projectionMatrix*modelViewMatrix*vec4(position,1.); }", fragmentShader: "varying vec2 p; uniform float o, f; void main(){ float u = mix(p.x*0.92 + p.y*0.39, p.y*0.88 + p.x*0.47, f) + o; float a = smoothstep(-0.62,-0.58,u)*(1.-smoothstep(0.0,0.04,u)) + 0.7*smoothstep(0.14,0.17,u)*(1.-smoothstep(0.26,0.29,u)); gl_FragColor = vec4(vec3(0.085*a*(0.5+0.22*(mix(p.y, -p.x*1.9, f)+2.2))), 0.); }" }, ADD)), 6);

  const tc = document.createElement("canvas"); tc.width = tc.height = 640; const tx = tc.getContext("2d"), tex = new T.CanvasTexture(tc); tex.colorSpace = T.SRGBColorSpace; tex.anisotropy = 8; const dec = add(new T.PlaneGeometry(2.0, 2.0), new T.MeshBasicMaterial({ map: tex, transparent: true, depthWrite: false, toneMapped: false }), 7); let last = "";

  // the limit: a lit metal band that closes round the body
  const ring = new T.Group(); b.add(ring); const rm = new T.MeshStandardMaterial({ color: 0xeef3fa, metalness: 1, roughness: 0.2 }), rl = new T.MeshBasicMaterial({ color: 0x7dffb4, toneMapped: false }), band = (o, w, h, m) => { const s = path(new T.Shape(), BW + 2 * o, DEP + 2 * o, 0.16, 0.16, -(DEP + 2 * o) / 2); s.holes.push(path(new T.Path(), BW + 2 * o - 2 * w, DEP + 2 * o - 2 * w, 0.1, 0.1, -(DEP + 2 * o) / 2 + w)); const q = add(ext(s, h, 0.015, 3), m, 0, ring); q.rotation.x = Math.PI / 2; return q; }; band(0.1, 0.09, 0.2, rm); band(0.112, 0.1, 0.05, rl); const ring2 = ring.clone(); b.add(ring2); ring2.visible = false;
  // the two ends outside 20-80: a dim red block where the charge must not go
  const endM = new T.MeshStandardMaterial({ color: 0x1c0406, emissive: 0xff1e14, emissiveIntensity: 0, transparent: true, opacity: 0, roughness: 0.4 }), endG = (() => { const h = 4.02 * 0.185, w = BW - 2 * FR - 2 * GAP; return ext(path(new T.Shape(), w, h, 0.05, RAD - FR - GAP * 0.4, 2.01 - h), DEP - 0.3, 0.04, 3); })(), endT = add(endG, endM, 1); endT.visible = false;

  const mix = (a, c, k) => a + (c - a) * k, m3 = (a, c, k) => a.map((x, i) => mix(x, c[i], k));
  function render(o) {
    const fl = !!o.flat, md = o.sq ? 2 : fl ? 1 : 0; if (mode !== md) { mode = md; r.setSize(md ? 1200 : 700, fl ? 700 : 1200, false); cam.aspect = o.sq ? 1 : fl ? 12 / 7 : 7 / 12; cam.fov = fl ? 12.94 : 22; cam.updateProjectionMatrix(); b.rotation.z = fl ? -Math.PI / 2 : 0; b.position.set(fl ? Y : 0, fl ? 0 : Y, 0); dec.rotation.z = fl ? Math.PI / 2 : 0; const s = fl ? 1.75 : 1; dec.scale.set(s, s, 1); dec.position.set(0, fl ? -0.35 : -0.3, DEP / 2 - 0.03); last = ""; }
    const lo = -BH / 2 + FR + GAP, hi = BH / 2 - FR - GAP, lv = Math.max(0.03, Math.min(1, o.lvl)), h = (hi - lo) * lv, gw = BW - 2 * FR - 2 * GAP, gr = RAD - FR - GAP * 0.4, hot = o.hot || 0, k2 = h.toFixed(3);
    if (k2 !== gk) { gk = k2; gm.geometry.dispose(); gm.geometry = ext(path(new T.Shape(), gw, h, Math.min(gr, h / 2.1), Math.min(h / 2.1, mix(0.07, gr, Math.max(0, (lv - 0.95) / 0.05))), lo), DEP - 0.22, 0.05, 5); } U.uTop.value = lo + h; U.uLo.value = lo; U.uFlow.value = o.flow || 0; U.uT.value = o.t;
    gel.color.setRGB(...m3([0.05, 0.74, 0.24], [0.95, 0.42, 0.02], hot)); gel.emissive.setRGB(...m3([0.02, 0.85, 0.34], [1, 0.5, 0.03], hot)); gel.emissiveIntensity = 0.5 + 0.06 * Math.sin(o.t * 3); glow.color.setRGB(...m3([0.2, 1, 0.5], [1, 0.6, 0.15], hot)); glow.position.set(0, Math.min(lo + h + 0.3, hi), 0.1);
    const id = `${o.text || ""}|${o.unit || ""}|${o.bolt ? 1 : 0}`; if (id !== last) { last = id; tx.clearRect(0, 0, 640, 640); tx.textAlign = "center"; tx.direction = "ltr"; tx.fillStyle = "#fff"; tx.shadowColor = "rgba(0,40,20,0.5)"; tx.shadowBlur = 26; tx.shadowOffsetY = 6;
      if (o.bolt) { tx.save(); tx.translate(320, 320); tx.scale(5.4, 5.4); tx.beginPath(); tx.moveTo(8, -46); tx.lineTo(-28, 8); tx.lineTo(-4, 8); tx.lineTo(-10, 46); tx.lineTo(28, -10); tx.lineTo(3, -10); tx.closePath(); tx.fill(); tx.restore(); }
      if (o.text && fl) { tx.font = '900 250px "Vazirmatn"'; tx.fillText(o.text + (o.unit || ""), 320, 405); } else if (o.text) { tx.font = `900 ${o.text.length > 2 ? 290 : 380}px "Vazirmatn"`; tx.fillText(o.text, 320, 360); tx.font = '900 170px "Vazirmatn"'; tx.fillText(o.unit || "", 320, 545); } tex.needsUpdate = true; } dec.visible = !!(o.text || o.bolt) && o.tA !== 0; dec.material.opacity = o.tA === undefined ? 1 : o.tA;
    const rk = o.ring || 0; ring.visible = rk > 0; if (rk > 0) { ring.scale.set(mix(1.6, 1, rk), 1, mix(1.6, 1, rk)); ring.position.y = lo + (hi - lo) * (o.ringAt || 0.8) + (1 - rk) * 1.2; }
    const r2 = o.ring2 || 0; ring2.visible = r2 > 0; if (r2 > 0) { ring2.scale.set(mix(1.6, 1, r2), 1, mix(1.6, 1, r2)); ring2.position.y = lo + (hi - lo) * (o.ring2At || 0.2) - (1 - r2) * 1.2; }
    const z = o.zone || 0; U.uZ.value = z; endT.visible = z > 0; endM.opacity = 0.8 * z; endM.emissiveIntensity = 0.13 * z;
    swU.o.value = (fl ? 0.9 : 0.5) + (o.ry || 0) * 2.4; swU.f.value = fl ? 1 : 0; g.rotation.set(o.rx || 0, o.ry || 0, o.rz || 0, "ZYX"); r.render(scene, cam); return r.domElement;
  }
  // canvas pixel of a point on the body after render(): f = charge fraction (may pass 1 for the tip), s = -1..1 across, in canvas px
  const at = (f, s = 0) => { const v = new T.Vector3(s * BW / 2, -2.01 + 4.02 * f, DEP / 2); b.localToWorld(v); v.project(cam); return [(v.x + 1) / 2 * r.domElement.width, (1 - v.y) / 2 * r.domElement.height]; };
  return { render, at };
})();
```


---

## File: kits/presenter-3d/index.html

```html
<!doctype html>
<html lang="fa">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=1080, height=1920" />
<script src="assets/js/gsap.min.js"></script><script src="assets/js/three.min.js"></script><script src="assets/js/battery3d.js"></script><script src="assets/js/phone3d.js"></script><script src="assets/js/galaxy3d.js"></script><script src="assets/js/props3d.js"></script><script src="captions.js"></script><script src="scenes.js"></script>
<style>
  /* REEL 66.2 s. Seconds 0-9.2 are the approved sample: do not change them.
     Done for the whole length: presenter, his layout (FULL / SPLIT), punch-ins on his jump cuts, background, captions, lockup.
     To build: the motion scenes from 9.2 s on, see BUILD-SPEC.md. */
  @font-face { font-family: "Vazirmatn"; font-weight: 700; src: url("assets/fonts/Vazirmatn-Bold.woff2") format("woff2"); }
  @font-face { font-family: "Vazirmatn"; font-weight: 900; src: url("assets/fonts/Vazirmatn-Black.woff2") format("woff2"); }
  html, body { margin: 0; background: #03071f; }
  #root { position: relative; width: 1080px; height: 1920px; overflow: hidden; background: #03071f; font-family: "Vazirmatn", sans-serif; direction: rtl; color: #fff; }
  #root > * { position: absolute; left: 0; top: 0; }
  #bgIn { width: 1080px; height: 1920px; transform-origin: 0 0; } #bgIn img { position: absolute; left: 0; top: 0; width: 1080px; height: 1920px; }
  #back, #front { width: 1080px; height: 1920px; }
  #pres { width: 1080px; height: 1920px; overflow: hidden; }
  #presIn { position: absolute; left: 0; top: 0; width: 1080px; height: 1920px; transform-origin: 0 0; } #presIn video { width: 1080px; height: 1920px; display: block; }
  #desk { position: absolute; left: 0; top: 1919px; width: 1080px; height: 170px; }
  #caps { width: 1080px; height: 96px; top: 1394px !important; }
  .g { position: absolute; left: 0; right: 0; top: 0; text-align: center; opacity: 0; }
  .g .bx { display: inline-block; background: rgba(0,0,0,0.9); border-radius: 18px; padding: 3px 26px 7px; font-weight: 900; font-size: 62px; line-height: 86px; white-space: nowrap; }
  .g .w { display: inline-block; margin: 0 8px; opacity: 0.3; } .g .k { color: #6dffa8; }
  #low { top: 1640px !important; width: 1080px; height: 280px; background: linear-gradient(0deg, rgba(2,5,24,0.92) 0%, rgba(2,5,24,0.6) 45%, rgba(2,5,24,0) 100%); }
  #lock { top: 1742px !important; width: 1080px; height: 100px; display: flex; align-items: center; justify-content: center; gap: 22px; direction: ltr; }
  #lock img { height: 88px; } #lock div { direction: rtl; font-weight: 900; font-size: 44px; line-height: 1.15; } #lock span { display: block; font-weight: 700; font-size: 28px; opacity: 0.85; }
  .pre { width: 1px; height: 1px; opacity: 0; }
</style>
</head>
<body>
<div id="root" data-composition-id="main" data-start="0" data-duration="66.2" data-width="1080" data-height="1920">
  <div id="bgIn"><img src="assets/img/wall-plain.jpg" alt="" data-layout-ignore /></div>
  <canvas id="back" width="1080" height="1920" data-layout-ignore></canvas>
  <div id="pres"><div id="presIn"><video id="presV" class="clip" src="assets/video/pres.mp4" data-start="0" data-duration="66.2" data-track-index="0" data-has-audio="true" data-volume="0.95" playsinline></video><img id="desk" src="assets/img/desk.jpg" alt="" /></div></div>
  <canvas id="front" width="1080" height="1920" data-layout-ignore></canvas>
  <audio id="music" class="clip" src="assets/audio/music.wav" data-start="0" data-duration="66.2" data-track-index="1" data-volume="1"></audio>
  <audio id="sfx" class="clip" src="assets/audio/sfx.wav" data-start="0" data-duration="66.2" data-track-index="2" data-volume="1"></audio>
  <div id="low"></div>
  <div id="caps"></div>
  <div id="lock"><img src="assets/img/digiato-logo-hd.png" alt="Digiato" /><div>دیجیاتو<span>رسانه نسل فردا</span></div></div>
  <img class="pre" id="iBack" src="assets/img/iphone-back.png" alt="" data-layout-ignore /><img class="pre" id="iFront" src="assets/img/iphone-front.png" alt="" data-layout-ignore /><img class="pre" id="iScr" src="assets/img/screen-charging.png" alt="" data-layout-ignore />
  <img class="pre" id="gBack" src="assets/img/galaxy-back.png" alt="" data-layout-ignore /><img class="pre" id="gFront" src="assets/img/samsung-front.png" alt="" data-layout-ignore /><img class="pre" id="sSet" src="assets/img/screen-settings.png" alt="" data-layout-ignore /><img class="pre" id="sGen" src="assets/img/screen-general.png" alt="" data-layout-ignore /><img class="pre" id="sGen2" src="assets/img/screen-general-2.png" alt="" data-layout-ignore /><img class="pre" id="sBar" src="assets/img/screen-bar-list.png" alt="" data-layout-ignore /><img class="pre" id="sLow" src="assets/img/low-data-mode.png" alt="" data-layout-ignore /><img class="pre" id="sLowOn" src="assets/img/low-data-mode-on.png" alt="" data-layout-ignore /><img class="pre" id="gSet" src="assets/img/sam-settings.png" alt="" data-layout-ignore /><img class="pre" id="gBat" src="assets/img/sam-battery.png" alt="" data-layout-ignore /><img class="pre" id="gLim" src="assets/img/sam-limits.png" alt="" data-layout-ignore /><img class="pre" id="gDeep0" src="assets/img/sam-deep-empty.png" alt="" data-layout-ignore /><img class="pre" id="gDeep" src="assets/img/sam-deep.png" alt="" data-layout-ignore /><img class="pre" id="icIg" src="assets/img/instagram.png" alt="" data-layout-ignore /><img class="pre" id="icTg" src="assets/img/telegram.png" alt="" data-layout-ignore /><img class="pre" id="icWa" src="assets/img/whatsapp.png" alt="" data-layout-ignore /><img class="pre" id="icYt" src="assets/img/youtube.png" alt="" data-layout-ignore /><img class="pre" id="logoI" src="assets/img/digiato-logo-hd.png" alt="" data-layout-ignore /><img class="pre" id="wall" src="assets/img/wall-plain.jpg" alt="" data-layout-ignore />
</div>
<script>
  const DUR = 66.2, $ = (i) => document.getElementById(i), B = $("back").getContext("2d"), F = $("front").getContext("2d"), PB = Phone3D.backCanvas.getContext("2d"), PF = document.createElement("canvas").getContext("2d"), SC = Phone3D.screenCanvas.getContext("2d"), CC = Phone3D.cardCanvas.getContext("2d"); PF.canvas.width = 666; PF.canvas.height = 1440;
  const cl = (x) => Math.max(0, Math.min(1, x)), mix = (a, b, k) => a + (b - a) * k, seg = (t, a, b) => cl((t - a) / (b - a));
  const ss = (x) => { x = cl(x); return x * x * (3 - 2 * x); }, io = (x) => { x = cl(x); return x < 0.5 ? 4 * x * x * x : 1 - Math.pow(-2 * x + 2, 3) / 2; }, eo = (x) => 1 - Math.pow(1 - cl(x), 3);
  const spring = (x) => x <= 0 ? 0 : 1 - Math.exp(-7 * x) * Math.cos(9 * x), rnd = (n) => { const s = Math.sin(n * 127.1 + 11.7) * 43758.5453; return s - Math.floor(s); }, fa = (n) => String(n).replace(/\d/g, (d) => "۰۱۲۳۴۵۶۷۸۹"[d]);
  const lerpC = (a, b, k) => a.map((v, i) => Math.round(mix(v, b[i], k))), rgb = (c, a = 1) => `rgba(${c[0]},${c[1]},${c[2]},${a})`;
  const GREEN = [38, 224, 122], GLOW = [124, 255, 178], AMBER = [255, 176, 32], AMBL = [255, 222, 120];
  const rr = (g, x, y, w, h, r) => { g.beginPath(); g.roundRect(x, y, w, h, r); };

  /* ---------- state over time ---------- */
  const level = (t) => mix(1, 0.8, io(seg(t, 1.5, 2.72))), hot = (t) => ss(seg(t, 1.9, 2.7)) * (1 - ss(seg(t, 4.35, 5.3))), SPLIT = [[5.6, 16.45], [19.8, 41.9], [45.2, 50.5], [56.4, 62.4]], K = (t) => SPLIT.reduce((s, [a, b]) => s + io(seg(t, a, a + 0.6)) - io(seg(t, b, b + 0.6)), 0);   // 0 = presenter full frame, 1 = presenter in the lower half
  const PUNCH = [[6, 1], [13.795, 1.045], [27.662, 1.05], [30.362, 1], [34.862, 1.045], [39.295, 1.05], [42.162, 1], [50.795, 1.04], [55.095, 1], [56.662, 1], [62.695, 1.03]];   // exactly on the first frame after each jump cut of the footage
  const zoom = (t) => { if (t < 6) return mix(1, 1.035, t / 6); let i = 0; while (i + 1 < PUNCH.length && t >= PUNCH[i + 1][0]) i++; const a = PUNCH[i][0]; return PUNCH[i][1] + 0.0063 * Math.min(8, t - a); };
  const chargeLvl = (t) => t < 7.5 ? mix(0.42, 1, io(seg(t, 6.7, 7.5))) : mix(1, 0.8, io(seg(t, 7.62, 8.42)));

  function phoneBack(t, ry) {   // the real back of the iPhone; its glass panel clears and the battery shows
    const g = PB, W = 640, H = 1320, sx = 961 / 640, sy = 1981 / 1320; g.setTransform(1, 0, 0, 1, 0, 0); g.clearRect(0, 0, 961, 1981); g.drawImage($("iBack"), 0, 0, 961, 1981); g.setTransform(sx, 0, 0, sy, 0, 0);
    const px = 36, py = 438, pw = 568, ph = 842, scan = seg(t, 0.4, 1.0), yS = mix(py - 30, py + ph + 40, ss(scan)); if (scan <= 0) return;
    g.save(); rr(g, px, py, pw, ph, 74); g.clip(); g.save(); g.beginPath(); g.rect(0, 0, W, yS); g.clip(); const q = g.createLinearGradient(0, py, 0, py + ph); q.addColorStop(0, "rgba(12,16,40,0.97)"); q.addColorStop(1, "rgba(4,8,26,0.98)"); g.fillStyle = q; g.fillRect(px, py, pw, ph);
    g.strokeStyle = "rgba(130,170,255,0.2)"; g.lineWidth = 3; for (let i = 0; i < 9; i++) { const y = py + 60 + i * 92, s = i % 2 ? 1 : -1; g.beginPath(); g.moveTo(W / 2 + s * 290, y); g.lineTo(W / 2 + s * 236, y); g.lineTo(W / 2 + s * 206, y + 30); g.lineTo(W / 2 + s * 206, y + 64); g.stroke(); g.fillStyle = `rgba(140,190,255,${0.3 + 0.3 * Math.sin(t * 4 + i)})`; g.beginPath(); g.arc(W / 2 + s * 206, y + 68, 6, 0, 6.283); g.fill(); }
    const sh = -Math.sin(ry * Math.PI / 180) * 46; g.shadowColor = `rgba(${hot(t) > 0.5 ? "255,176,32" : "38,224,122"},0.55)`; g.shadowBlur = 70; g.drawImage(Bat3D.render({ t, lvl: level(t), hot: hot(t), bolt: true, ry: 0.15 - ry * 0.012, stir: 0.2 + 0.8 * Math.exp(-Math.pow((t - 2.1) / 0.6, 2)) }), W / 2 - 244 + sh, py + 2, 488, 836); g.shadowColor = "transparent";
    const gl = g.createLinearGradient(px, py, px + pw, py + ph); gl.addColorStop(0, "rgba(255,255,255,0.22)"); gl.addColorStop(0.3, "rgba(255,255,255,0.02)"); gl.addColorStop(0.62, "rgba(255,255,255,0.08)"); gl.addColorStop(0.66, "rgba(255,255,255,0)"); g.fillStyle = gl; g.fillRect(px, py, pw, ph); g.restore();
    if (scan < 1) { g.globalCompositeOperation = "lighter"; const r = g.createLinearGradient(0, yS - 90, 0, yS + 8); r.addColorStop(0, "rgba(120,220,255,0)"); r.addColorStop(1, "rgba(210,250,255,0.95)"); g.fillStyle = r; g.fillRect(px, yS - 90, pw, 98); } g.restore();
    g.strokeStyle = `rgba(190,215,255,${0.55 * scan})`; g.lineWidth = 3; rr(g, px, py, pw, ph, 74); g.stroke();
  }
  function phoneFront(t) {   // the limit is really dragged on the user's own Charging page
    const g = PF, s = 666 / 923, kx = mix(785, 137, io(seg(t, 7.62, 8.4))) * s, y = 545 * s; g.setTransform(1, 0, 0, 1, 0, 0); g.clearRect(0, 0, 666, 1440); g.textAlign = "center"; g.direction = "ltr"; g.font = '700 20px "Vazirmatn"';
    [80, 85, 90, 95, 100].forEach((v, i) => { const X = (137 + i * 162) * s, on = Math.abs(kx - X) < 30; g.fillStyle = on ? "#fff" : "rgba(150,150,156,1)"; g.fillText(v + "%", X, 620 * s); g.fillStyle = "rgba(90,90,94,1)"; g.beginPath(); g.arc(X, 563 * s, 2.4, 0, 6.283); g.fill(); });
    const press = ss(seg(t, 7.42, 7.6)) * (1 - ss(seg(t, 8.5, 8.75))); g.shadowColor = "rgba(0,0,0,0.6)"; g.shadowBlur = 12; g.fillStyle = "#fff"; const w = 58 + 8 * press, h = 38 + 6 * press; rr(g, kx - w / 2, y - h / 2, w, h, h / 2); g.fill(); g.shadowColor = "transparent";
    const c = SC; c.clearRect(0, 0, 778, 1600); c.save(); rr(c, 33, 26, 713, 1547, 108); c.clip(); c.fillStyle = "#000"; c.fillRect(0, 0, 778, 1600); c.drawImage($("iScr"), 35, 28, 709, 1543); c.drawImage(PF.canvas, 35, 28, 709, 1543); c.restore(); c.drawImage($("iFront"), 0, 0, 778, 1600);
  }
  function limitCard(t) {   // the Charge Limit row, large enough to read: the knob is dragged from 100 to 80
    const g = CC, q = io(seg(t, 7.62, 8.4)), x0 = 128, x1 = 952, kx = mix(x1, x0, q), v = Math.round(mix(100, 80, q) / 5) * 5, pr = ss(seg(t, 7.42, 7.6)) * (1 - ss(seg(t, 8.5, 8.75))); g.setTransform(1, 0, 0, 1, 0, 0); const bg = g.createLinearGradient(0, 0, 0, 460); bg.addColorStop(0, "#26272c"); bg.addColorStop(1, "#17181b"); g.fillStyle = bg; g.fillRect(0, 0, 1080, 460);
    g.direction = "ltr"; g.textAlign = "left"; g.fillStyle = "#fff"; g.font = '700 82px "Vazirmatn"'; g.fillText("Charge Limit", 92, 138); g.fillStyle = "#45464c"; rr(g, x0 - 30, 222, x1 - x0 + 60, 26, 13); g.fill(); g.textAlign = "center"; g.font = '700 58px "Vazirmatn"'; [80, 85, 90, 95, 100].forEach((n, i) => { g.fillStyle = v === n ? "#6dffa8" : "#9a9ba1"; g.fillText(n + "%", mix(x0, x1, i / 4), 386); });
    if (pr > 0) { g.fillStyle = `rgba(109,255,168,${0.22 * pr})`; g.beginPath(); g.arc(kx, 235, 112, 0, 6.283); g.fill(); } g.save(); g.shadowColor = "rgba(0,0,0,0.6)"; g.shadowBlur = 30; g.shadowOffsetY = 8; g.fillStyle = "#fff"; rr(g, kx - 74 - 6 * pr, 185 - 4 * pr, 148 + 12 * pr, 100 + 8 * pr, 54); g.fill(); g.restore();
  }
  // one icon disc: dark glass, thin light edge
  function chip(g, x, y, s, k, col, icon, t) { if (k <= 0) return; g.save(); g.translate(x, y + Math.sin(t * 1.8 + x) * 5); g.scale(s * k, s * k); g.shadowColor = "rgba(0,3,20,0.6)"; g.shadowBlur = 34; g.shadowOffsetY = 14; const f = g.createLinearGradient(-70, -70, 70, 70); f.addColorStop(0, "rgba(40,62,140,0.96)"); f.addColorStop(1, "rgba(8,14,46,0.97)"); g.fillStyle = f; g.beginPath(); g.arc(0, 0, 70, 0, 6.283); g.fill(); g.shadowColor = "transparent"; const e = g.createLinearGradient(-60, -70, 60, 70); e.addColorStop(0, "rgba(255,255,255,0.95)"); e.addColorStop(0.5, rgb(col, 0.35)); e.addColorStop(1, rgb(col, 0.95)); g.strokeStyle = e; g.lineWidth = 4; g.stroke(); g.lineCap = g.lineJoin = "round"; icon(g, col, t); g.restore(); }
  const icoLimit = (g, c) => { g.strokeStyle = "#fff"; g.lineWidth = 6; rr(g, -19, -32, 38, 66, 9); g.stroke(); g.fillStyle = "#fff"; rr(g, -8, -43, 16, 8, 3); g.fill(); g.fillStyle = rgb(c); rr(g, -12, -12, 24, 39, 4); g.fill(); g.strokeStyle = rgb(c); g.lineWidth = 5; g.beginPath(); g.moveTo(-36, -14); g.lineTo(36, -14); g.stroke(); };
  const icoApps = (g, c, t) => { const ga = g.globalAlpha; [[-17, -17], [17, -17], [-17, 17], [17, 17]].forEach(([x, y], i) => { g.globalAlpha = ga * (i === 3 ? 0.35 + 0.65 * Math.abs(Math.sin(t * 3)) : 1); g.fillStyle = i === 3 ? rgb(c) : "#fff"; rr(g, x - 13, y - 13, 26, 26, 8); g.fill(); }); g.globalAlpha = ga; };
  const icoTemp = (g, c) => { g.strokeStyle = "#fff"; g.lineWidth = 6; g.beginPath(); g.moveTo(-10, 10); g.lineTo(-10, -30); g.arc(0, -30, 10, Math.PI, 0); g.lineTo(10, 10); g.arc(0, 22, 17, -0.9, Math.PI + 0.9); g.stroke(); g.fillStyle = rgb(c); g.beginPath(); g.arc(0, 22, 9, 0, 6.283); g.fill(); g.fillRect(-3.5, -14, 7, 32); };

  /* ---------- BUILD HERE: the motion from 9.2 s on (BUILD-SPEC.md, timeline) ----------
     t seconds, G = canvas in front of him, B = canvas behind him (both cleared), k = layout (0 FULL, 1 SPLIT).
     Start from the last sample frame: P3(9.2) for the phone, the battery at (748, 572), 528 px wide. */
  function rest(t, G, B, k) { Scenes.draw(t, G, B, k); }   // scenes.js

  function draw(t) {
    const k = K(t), bob = Math.sin(t * 1.5) * 8;
    // presenter: full frame, then he glides down to the lower half. No box: a 60 px dissolve into his own wall, which goes on above him
    const z = zoom(t), y0 = mix(-130, 604, k), tf = `translate(${540 - 540 * z}px, ${y0 + 600 * (1 - z) * (1 - k)}px) scale(${z})`, m0 = y0 + 40 * k, m1 = m0 + 2 + 250 * k;
    $("presIn").style.transform = tf; const mk = k > 0 ? `linear-gradient(180deg, transparent ${m0}px, #000 ${m1}px)` : "none"; $("pres").style.webkitMaskImage = mk; $("pres").style.maskImage = mk;
    $("caps").style.transform = `translateY(${SPLIT.some(([a, b]) => t >= a + 0.45 && t < b + 0.3) ? -572 : 0}px)`;
    // the phone is a solid object: rises between his hands, then turns round with weight while it flies to the left
    const P3 = (u) => { const tn = io(seg(u, 5.62, 6.62)), inn = eo(seg(u, 0, 0.55)), arc = Math.sin(Math.PI * tn), set = ss(seg(u, 6.4, 7.0)); return { x: mix(mix(540, 196, io(seg(u, 5.5, 5.98))), 286, io(seg(u, 6.0, 6.75))), y: mix(1094, 524, io(seg(u, 5.66, 6.45))) + Math.sin(u * 1.5) * 8 + (1 - inn) * 130, h: mix(mix(530, 568, inn), 588, tn) * (1 + 0.14 * arc), rx: mix(4 * Math.cos(u * 1.1), 3 + 3 * Math.cos(u * 1.1), tn) - 12 * arc, ry: mix(-16 + 10 * Math.sin(u * 0.9), 0, tn) + tn * 180 + set * (-17 + 5 * Math.sin(u * 1.1)), rz: -2 + 2 * Math.sin(u * 0.8) + 9 * arc, card: spring(seg(u, 7.0, 8.0) * 1.2) }; };
    const S = t < 9.2, now = P3(t); if (S && now.ry < 100) { phoneBack(t, now.ry); Phone3D.touch("back"); } if (S && now.ry > 80) { phoneFront(t); Phone3D.touch("screen"); } if (S && now.card > 0) { limitCard(t); Phone3D.touch("card"); }
    // behind the phone: in FULL a soft shadow on his shirt and the glow, in BOX the lights of the set and the big battery
    B.clearRect(0, 0, 1080, 1920); if (k > 0) { B.save(); B.globalAlpha = k; B.globalCompositeOperation = "lighter"; for (let i = 0; i < 46; i++) { const s = 0.4 + rnd(i) * 1.4, x = (rnd(i * 3) * 1200 + t * 12 * s) % 1200 - 60, y = (rnd(i * 7) * 900 - t * 18 * s + 1800) % 900; B.fillStyle = `rgba(150,200,255,${0.16 + 0.3 * Math.abs(Math.sin(t + i))})`; B.beginPath(); B.arc(x, y, s * 2.2, 0, 6.283); B.fill(); } B.restore(); }
    const G = F; G.clearRect(0, 0, 1080, 1920);
    if (!S) { rest(t, G, B, k); return; }   // the approved sample ends here
    const fast = t > 5.45 && t < 6.85, N = fast ? 12 : 1; A.clearRect(0, 0, 1080, 1920); for (let i = 0; i < N; i++) { const p = P3(t + (N > 1 ? (i / (N - 1) - 0.5) * 0.017 : 0)); A.globalCompositeOperation = "lighter"; A.globalAlpha = 1 / N; A.drawImage(Phone3D.render(p), p.x - 450, p.y - 550); } A.globalAlpha = 1;
    G.save(); G.globalAlpha = eo(seg(t, 0, 0.3)); G.shadowColor = "rgba(0,3,22,0.62)"; G.shadowBlur = 54; G.shadowOffsetX = 14; G.shadowOffsetY = 34; G.drawImage(A.canvas, 0, 0); G.restore(); const inB = spring(seg(t, 6.42, 7.5) * 1.3);
    if (inB > 0) {   // the iOS battery, solid: charges with light running through it, is pulled back to 80, a metal band locks there
      const v = Math.round(chargeLvl(t) * 100), hit = seg(t, 8.36, 8.8), bump = hit > 0 && hit < 1 ? Math.sin(Math.PI * hit) * (1 - hit) : 0, w = 528 * mix(0.5, 1, inB) * (1 + 0.05 * bump), hh = w * 7 / 12, x = 748, y = 572 + Math.sin(t * 1.3) * 7 + (1 - inB) * 150, flow = ss(seg(t, 6.6, 6.8)) * (1 - ss(seg(t, 7.45, 7.7))) + 0.25 * ss(seg(t, 8.4, 8.7));
      G.save(); G.globalAlpha = cl(inB * 1.6); G.shadowColor = `rgba(40,235,125,${0.5 + 0.4 * bump})`; G.shadowBlur = 80 + 60 * bump; G.drawImage(Bat3D.render({ t, flat: true, lvl: chargeLvl(t), flow, text: fa(v), unit: "٪", rx: 0.1 + 0.05 * Math.sin(t * 1.2), ry: 0.2 * Math.sin(t * 1.1 - 0.6) - (1 - inB) * 1.5, rz: 0.03, ring: spring(seg(t, 8.12, 8.95) * 1.2), ringAt: 0.8 }), x - w / 2, y - hh / 2, w, hh); G.restore(); }
    // the health number and its falling line, on both sides of the phone
    const nI = eo(seg(t, 0.95, 1.3)), nO = ss(seg(t, 2.75, 3.0)); if (nI > 0 && nO < 1) {
      const v = Math.round(level(t) * 100), c = lerpC(GLOW, AMBL, hot(t)); G.save(); G.globalAlpha = nI * (1 - nO); G.textAlign = "center"; G.shadowColor = "rgba(0,8,20,0.9)"; G.shadowBlur = 26; G.direction = "ltr"; G.fillStyle = "#fff"; G.font = '900 116px "Vazirmatn"'; const nx = 842 + (1 - nI) * 60 + nO * 60; G.fillText(fa(v) + "٪", nx, 1112); G.fillStyle = rgb(c); G.font = '900 46px "Vazirmatn"'; G.direction = "rtl"; G.fillText("سلامت باتری", nx, 1178);
      const L = 120, R = 366, y0 = 1010, n = 60, e = seg(t, 1.46, 2.72); G.lineCap = "round"; G.strokeStyle = "rgba(255,255,255,0.28)"; G.lineWidth = 4; G.setLineDash([4, 14]); G.beginPath(); G.moveTo(L, y0); G.lineTo(R, y0); G.stroke(); G.setLineDash([]); const pt = (u) => [mix(L, R, u), y0 + 150 * ss(u) + Math.sin(u * 13) * 5 * u]; G.beginPath(); for (let i = 0; i <= n * e; i++) { const [x, y] = pt(i / n); i ? G.lineTo(x, y) : G.moveTo(x, y); } G.strokeStyle = rgb(c); G.shadowColor = rgb(c); G.shadowBlur = 22; G.lineWidth = 11; G.stroke(); const [dx, dy] = pt(e); G.fillStyle = "#fff"; G.beginPath(); G.arc(dx, dy, 13, 0, 6.283); G.fill(); G.restore();
    }
    // «۳ تا کار»: three discs jump out of the phone, each sends light into the battery, a shield closes on «بیشتری»
    const out = ss(seg(t, 5.3, 5.52)), D = [[208, 1004, GLOW, icoLimit, 3.06], [872, 1004, [120, 190, 255], icoApps, 3.26], [872, 1218, [255, 140, 110], icoTemp, 3.46]]; if (t > 3 && out < 1) {
      G.save(); G.globalAlpha = 1 - out; D.forEach(([x, y, c, ic, at], i) => { const kk = spring(seg(t, at, at + 0.9) * 1.2), X = mix(540, x, eo(seg(t, at, at + 0.4))), Y = mix(1100, y, eo(seg(t, at, at + 0.4))); const fl = seg(t, 4.3 + i * 0.12, 4.9 + i * 0.12); if (fl > 0) { const sx = x < 540 ? 395 : 685; G.save(); G.strokeStyle = rgb(c, 0.5); G.lineWidth = 4; G.setLineDash([3, 16]); G.lineDashOffset = (x < 540 ? -1 : -1) * t * 90; G.lineCap = "round"; G.beginPath(); G.moveTo(x + (x < 540 ? 72 : -72), y); G.quadraticCurveTo(mix(x, sx, 0.5), y, sx, 1120); G.stroke(); G.restore(); } chip(G, X, Y, 0.98, kk, c, ic, t); G.save(); G.globalAlpha *= cl(kk); G.textAlign = "center"; G.fillStyle = "#04331c"; G.font = '900 34px "Vazirmatn"'; G.beginPath(); G.arc(X + 50, Y - 50, 25, 0, 6.283); G.fillStyle = "#fff"; G.fill(); G.fillStyle = "#0b1c5c"; G.fillText("۱۲۳"[i], X + 50, Y - 39); G.restore(); }); G.restore();
      const s = eo(seg(t, 4.62, 5.35)); if (s > 0) { G.save(); G.globalAlpha = (1 - out); G.strokeStyle = "#6dffa8"; G.shadowColor = "#6dffa8"; G.shadowBlur = 30; G.lineWidth = 7; G.lineCap = "round"; const w = 336, h = 622, per = 2 * (w + h) - 8 * 74 + 6.283 * 74; G.setLineDash([per * s, per]); G.translate(540, 1094 + bob); G.rotate(-0.035); rr(G, -w / 2, -h / 2, w, h, 74); G.stroke(); G.restore(); }
    }
    // title of the first tip
    const ti = eo(seg(t, 6.5, 6.9)); if (ti > 0) { /* the caption carries the words; only a number marks the step */ G.save(); const q = spring(seg(t, 6.5, 7.4) * 1.2); G.translate(748, 336); G.scale(q, q); G.fillStyle = "#fff"; G.shadowColor = "rgba(0,4,30,0.6)"; G.shadowBlur = 24; G.beginPath(); G.arc(0, 0, 46, 0, 6.283); G.fill(); G.shadowColor = "transparent"; G.fillStyle = "#0b1c5c"; G.textAlign = "center"; G.font = '900 62px "Vazirmatn"'; G.fillText("۱", 0, 21); G.restore(); }
  }
  const A = document.createElement("canvas").getContext("2d"); A.canvas.width = 1080; A.canvas.height = 1920; Phone3D.init({ back: $("iBack"), front: $("iFront") });
  const tl = gsap.timeline({ paused: true }), ck = { t: 0 };
  tl.to(ck, { t: DUR, duration: DUR, ease: "none", onUpdate: () => draw(ck.t) }, 0);
  const CAP = window.CAPTIONS;
  CAP.forEach((g, i) => { const d = document.createElement("div"), b = document.createElement("span"); d.className = "g"; d.id = "cap" + i; b.className = "bx"; d.appendChild(b); const end = i + 1 < CAP.length ? CAP[i + 1][0][0] : DUR + 1, ws = []; g.forEach(([, w, k]) => { const s = document.createElement("span"); s.className = k ? "w k" : "w"; s.textContent = w; b.appendChild(s); ws.push(s); }); $("caps").appendChild(d); if (g[0][1] && g[0][0] < 65.39 /* the last line is on the button */) tl.set(d, { opacity: 1 }, g[0][0]); g.forEach(([t], j) => tl.fromTo(ws[j], { opacity: 0.3 }, { opacity: 1, duration: Math.min(0.12, end - t - 0.04), ease: "power3.out" }, t)); if (end < DUR) tl.set(d, { opacity: 0 }, end); });
  draw(0); window.addEventListener("load", () => draw(ck.t));
  window.__timelines = window.__timelines || {}; window.__timelines["main"] = tl;
</script>
</body>
</html>
```


---

## File: kits/presenter-3d/phone3d.js

```js
/* A solid 3D iPhone (three.js r158) built round the real photos: metal body with thickness and bevels, raised camera plateau, lenses, side buttons, glass reflections.
   Phone3D.init({ back, front }) once, with the loaded <img> elements (iphone-back.png 961x1981, iphone-front.png 778x1600).
   Phone3D.backCanvas / .screenCanvas / .cardCanvas: draw into them, then call Phone3D.touch("back" | "screen" | "card").
   Phone3D.render({ rx, ry, rz (degrees), h (height of the phone in px), card (0..1) }) returns a 900x1100 canvas, the phone in its centre. ry 0 = back, 180 = screen. */
window.Phone3D = (function () {
  const T = THREE, W = 900, H = 1100, BH = 6.6, D = 0.4, HW = 1.577, HH = 3.3, BV = 0.055, RAD = 0.6, S = BH / 1981, FOV = 30, DIST = 16, PPU = H / (2 * Math.tan(FOV / 2 * Math.PI / 180) * DIST);
  const mk = (w, h) => { const c = document.createElement("canvas"); c.width = w; c.height = h; return c; }, backCanvas = mk(961, 1981), screenCanvas = mk(778, 1600), cardCanvas = mk(1080, 460), rowCanvas = mk(1080, 240), listCanvas = mk(1080, 900);
  let r, scene, cam, g, card, row, list, FG, edge, body1, body2, tx = {};
  const rrect = (x0, y0, x1, y1, q) => { const s = new T.Shape(); s.moveTo(x0 + q, y0); s.lineTo(x1 - q, y0); s.absarc(x1 - q, y0 + q, q, -Math.PI / 2, 0); s.lineTo(x1, y1 - q); s.absarc(x1 - q, y1 - q, q, 0, Math.PI / 2); s.lineTo(x0 + q, y1); s.absarc(x0 + q, y1 - q, q, Math.PI / 2, Math.PI); s.lineTo(x0, y0 + q); s.absarc(x0 + q, y0 + q, q, Math.PI, Math.PI * 1.5); return s; };
  const uv = (geo, f) => { const p = geo.attributes.position, u = geo.attributes.uv; for (let i = 0; i < p.count; i++) { const [a, b] = f(p.getX(i), p.getY(i)); u.setXY(i, a, b); } u.needsUpdate = true; return geo; };
  const uvBack = (x, y) => [(x / S + 480) / 961, (y / S + 990.5) / 1981], ix = (px) => (px - 480) * S, iy = (py) => (990.5 - py) * S;

  function init({ back, front }) {
    r = new T.WebGLRenderer({ alpha: true, antialias: true, preserveDrawingBuffer: true }); r.setPixelRatio(1); r.setSize(W, H, false); r.setClearColor(0, 0); r.toneMapping = T.ACESFilmicToneMapping; r.toneMappingExposure = 1.1;
    scene = new T.Scene(); cam = new T.PerspectiveCamera(FOV, W / H, 1, 60); cam.position.set(0, 0, DIST);
    const st = new T.Scene(); st.add(new T.Mesh(new T.BoxGeometry(40, 40, 40), new T.MeshBasicMaterial({ color: 0x10121c, side: T.BackSide })));
    const box = (w, h, x, y, z, c) => { const m = new T.Mesh(new T.PlaneGeometry(w, h), new T.MeshBasicMaterial({ color: new T.Color(...c), side: T.DoubleSide, toneMapped: false })); m.position.set(x, y, z); m.lookAt(0, 0, 0); st.add(m); };
    box(5, 14, -11, 3, 6, [9, 9, 9.4]); box(3, 14, 12, 0, 5, [4, 4.2, 5]); box(12, 6, 0, 14, 3, [6, 6, 6.4]); box(10, 3, 0, -13, 5, [1.4, 1.6, 2.4]); box(4, 14, -9, 0, -9, [3, 3, 4]); box(4, 14, 9, 0, -9, [3, 3, 4]);
    scene.environment = new T.PMREMGenerator(r).fromScene(st, 0.03).texture;
    g = new T.Group(); scene.add(g);
    const metal = new T.MeshStandardMaterial({ color: 0x8a4250, metalness: 0.92, roughness: 0.34 }), metalD = new T.MeshStandardMaterial({ color: 0x6b3743, metalness: 0.8, roughness: 0.45 }), add = (geo, m, p = g) => { const o = new T.Mesh(geo, m); p.add(o); return o; };
    const tex0 = (c) => { const t = new T.CanvasTexture(c); t.colorSpace = T.SRGBColorSpace; t.anisotropy = 16; return t; };
    // body
    const body = new T.ExtrudeGeometry(rrect(-HW + BV, -HH + BV, HW - BV, HH - BV, RAD - BV), { depth: D - 2 * BV, bevelEnabled: true, bevelSize: BV, bevelThickness: BV, bevelSegments: 8, curveSegments: 40 }); body.translate(0, 0, -(D - 2 * BV) / 2); body1 = add(body, metal);
    // the same body without the doubled corner point that left a small step on the lower edge; used with { edge: true }
    const bp = rrect(-HW + BV, -HH + BV, HW - BV, HH - BV, RAD - BV).getPoints(40).filter((p, i, a) => p.distanceTo(a[(i + 1) % a.length]) > 1e-5), bg = new T.ExtrudeGeometry(new T.Shape(bp), { depth: D - 2 * BV, bevelEnabled: true, bevelSize: BV, bevelThickness: BV, bevelSegments: 8, curveSegments: 1 }); bg.translate(0, 0, -(D - 2 * BV) / 2); body2 = add(bg, metal); body2.visible = false;
    for (const y of [iy(213), iy(1768)]) add(new T.BoxGeometry(2 * HW + 0.004, 0.034, D - 2 * BV), metalD);
    g.children.slice(-2).forEach((o, i) => { o.position.y = [iy(213), iy(1768)][i]; });
    const btn = (side, a, b) => { const h = (b - a) * S, q = new T.ExtrudeGeometry(rrect(-0.065, -h / 2, 0.065, h / 2, 0.064), { depth: 0.03, bevelEnabled: true, bevelSize: 0.008, bevelThickness: 0.01, bevelSegments: 3, curveSegments: 10 }); const o = add(q, metal); o.rotation.y = side * Math.PI / 2; o.position.set(side * (HW - 0.012), iy((a + b) / 2), 0); };
    btn(1, 409, 497); btn(1, 567, 712); btn(1, 754, 900); btn(-1, 618, 849);
    // lower edge: USB-C port, two screws, speaker and microphone holes. Shown only with { edge: true }, so the approved first seconds stay as they are
    edge = new T.Group(); g.add(edge); (() => {
      const K = 620, EW = 2 * (HW - RAD), EH = D - 2 * BV, c = mk(Math.round(EW * K), Math.round(EH * K)), x = c.getContext("2d"), cy = c.height / 2, cx = c.width / 2, U = 0.0439 * K;   // U = one millimetre
      const hole = (X, r) => { const q = x.createRadialGradient(X, cy - r * 0.25, r * 0.1, X, cy, r); q.addColorStop(0, "#020203"); q.addColorStop(0.72, "#08060a"); q.addColorStop(1, "#2a1218"); x.fillStyle = q; x.beginPath(); x.arc(X, cy, r, 0, 6.283); x.fill(); x.strokeStyle = "rgba(255,205,212,0.55)"; x.lineWidth = r * 0.16; x.beginPath(); x.arc(X, cy, r * 1.04, 0.35, 2.8); x.stroke(); x.strokeStyle = "rgba(20,4,8,0.6)"; x.beginPath(); x.arc(X, cy, r * 1.04, 3.5, 5.95); x.stroke(); };
      for (const d of [-1, 1]) { for (let i = 0; i < 5; i++) hole(cx + d * (11.3 + i * 2.25) * U, 0.8 * U); const X = cx + d * 7.6 * U, r = 0.95 * U, q = x.createLinearGradient(X - r, cy - r, X + r, cy + r); q.addColorStop(0, "#d79aa6"); q.addColorStop(0.5, "#8a4250"); q.addColorStop(1, "#4a1d27"); x.fillStyle = "#1a080d"; x.beginPath(); x.arc(X, cy, r * 1.18, 0, 6.283); x.fill(); x.fillStyle = q; x.beginPath(); x.arc(X, cy, r, 0, 6.283); x.fill(); x.fillStyle = "#16070b"; x.beginPath(); for (let i = 0; i < 10; i++) { const a = i * Math.PI / 5, p = r * (i % 2 ? 0.24 : 0.5); x.lineTo(X + p * Math.cos(a), cy + p * Math.sin(a)); } x.fill(); }
      const w = 9.0 * U, h = 3.1 * U, pill = (a, b) => { x.beginPath(); x.roundRect(cx - a / 2, cy - b / 2, a, b, b / 2); }; const q = x.createLinearGradient(0, cy - h / 2, 0, cy + h / 2); q.addColorStop(0, "#010102"); q.addColorStop(0.7, "#07070a"); q.addColorStop(1, "#1d1d22"); x.fillStyle = q; pill(w, h); x.fill(); x.fillStyle = "#26262c"; pill(w * 0.72, h * 0.24); x.fill(); x.fillStyle = "rgba(205,170,95,0.75)"; for (let i = 0; i < 9; i++) x.fillRect(cx - w * 0.28 + i * w * 0.07 - U * 0.09, cy - h * 0.06, U * 0.18, h * 0.12);
      tx.edge = tex0(c); const p = add(new T.PlaneGeometry(EW, EH), new T.MeshBasicMaterial({ map: tx.edge, transparent: true, depthWrite: false, toneMapped: false }), edge); p.rotation.x = Math.PI / 2; p.position.y = -HH - 0.002;
      const lip = rrect(-0.213, -0.084, 0.213, 0.084, 0.083), ho = rrect(-0.197, -0.068, 0.197, 0.068, 0.067); lip.holes.push(new T.Path(ho.getPoints(24))); const l = add(new T.ExtrudeGeometry(lip, { depth: 0.006, bevelEnabled: true, bevelSize: 0.004, bevelThickness: 0.005, bevelSegments: 3, curveSegments: 24 }), new T.MeshStandardMaterial({ color: 0xb06a78, metalness: 0.95, roughness: 0.22 }), edge); l.rotation.x = Math.PI / 2; l.position.y = -HH + 0.004;
    })(); edge.visible = false;
    // faces
    const tex = (c) => { const t = new T.CanvasTexture(c); t.colorSpace = T.SRGBColorSpace; t.anisotropy = 8; return t; }; tx.back = tex(backCanvas); tx.screen = tex(screenCanvas); tx.card = tex(cardCanvas);
    const face = () => new T.ShapeGeometry(rrect(-HW + BV, -HH + BV, HW - BV, HH - BV, RAD - BV), 40), flat = (map) => new T.MeshBasicMaterial({ map, toneMapped: false });
    const shine = (rough, k) => new T.MeshPhysicalMaterial({ color: 0, roughness: rough, metalness: 0, ior: 1.6, envMapIntensity: k, transparent: true, depthWrite: false, blending: T.CustomBlending, blendEquation: T.AddEquation, blendSrc: T.OneFactor, blendDst: T.OneFactor, blendSrcAlpha: T.ZeroFactor, blendDstAlpha: T.OneFactor });
    const bk = add(uv(face(), uvBack), flat(tx.back)); bk.position.z = D / 2 + 0.002; const bs = add(face(), shine(0.4, 0.18)); bs.position.z = D / 2 + 0.006;
    const F = new T.Group(); F.rotation.y = Math.PI; g.add(F); const fs = BH / 1600; const fr = add(uv(face(), (x, y) => [(x / fs + 388.5) / 778, (y / fs + 800) / 1600]), flat(tx.screen), F); fr.position.z = D / 2 + 0.002; const ff = add(face(), shine(0.3, 0.1), F); ff.position.z = D / 2 + 0.006;
    // camera plateau and lenses, cut from the same photo so they line up with it
    const pg = new T.ExtrudeGeometry(rrect(ix(72), iy(566), ix(890), iy(66), 118 * S), { depth: 0.05, bevelEnabled: true, bevelSize: 0.03, bevelThickness: 0.03, bevelSegments: 6, curveSegments: 30 }); add(pg, metal).position.z = D / 2 - 0.01;
    const zt = D / 2 + 0.072, pf = add(uv(new T.ShapeGeometry(rrect(ix(72), iy(566), ix(890), iy(66), 118 * S), 30), uvBack), flat(tx.back)); pf.position.z = zt; const ps = add(new T.ShapeGeometry(rrect(ix(72), iy(566), ix(890), iy(66), 118 * S), 30), shine(0.4, 0.18)); ps.position.z = zt + 0.003;
    for (const [px, py, pr, h] of [[196, 189, 105, 0.13], [196, 443, 105, 0.13], [435, 316, 105, 0.13], [773, 183, 45, 0.02], [773, 450, 45, 0.02]]) {
      const R = pr * S, x = ix(px), y = iy(py); const side = add(new T.LatheGeometry([[R, 0], [R, h - 0.025], [R - 0.008, h - 0.008], [R - 0.025, h]].map(([a, b]) => new T.Vector2(a, b)), 72), metal); side.rotation.x = Math.PI / 2; side.position.set(x, y, zt);
      const c = new T.CircleGeometry(R - 0.02, 72); uv(c, (a, b) => uvBack(a + x, b + y)); const o = add(c, flat(tx.back)); o.position.set(x, y, zt + h + 0.001); if (pr > 60) { const gl = add(new T.CircleGeometry(93 * S, 72), shine(0.2, 0.12)); gl.position.set(x, y, zt + h + 0.004); }
    }
    // the row that lifts out of the screen: a real slab in front of the glass
    card = new T.Group(); F.add(card); const cw = 4.7, ch = cw * 460 / 1080, cs = rrect(-cw / 2, -ch / 2, cw / 2, ch / 2, 0.52), cg = new T.ExtrudeGeometry(cs, { depth: 0.12, bevelEnabled: true, bevelSize: 0.03, bevelThickness: 0.03, bevelSegments: 5, curveSegments: 24 }); cg.translate(0, 0, -0.15);
    add(cg, new T.MeshStandardMaterial({ color: 0x55575f, metalness: 0.85, roughness: 0.3 }), card); const cf = add(uv(new T.ShapeGeometry(cs, 24), (x, y) => [x / cw + 0.5, y / ch + 0.5]), flat(tx.card), card); cf.position.z = 0.003;
    // extra slabs: one list row (1080x240) and the list of apps (1080x900)
    const slab = (c, n) => { const o = new T.Group(); F.add(o); const w = 4.7, h = w * c.height / c.width, s = rrect(-w / 2, -h / 2, w / 2, h / 2, 0.46), e = new T.ExtrudeGeometry(s, { depth: 0.12, bevelEnabled: true, bevelSize: 0.03, bevelThickness: 0.03, bevelSegments: 5, curveSegments: 24 }); e.translate(0, 0, -0.15); add(e, new T.MeshStandardMaterial({ color: 0x55575f, metalness: 0.85, roughness: 0.3 }), o); tx[n] = tex(c); const f = add(uv(new T.ShapeGeometry(s, 24), (x, y) => [x / w + 0.5, y / h + 0.5]), flat(tx[n]), o); f.position.z = 0.003; o.visible = false; return o; }; row = slab(rowCanvas, "row"); list = slab(listCanvas, "list"); FG = F;
    backCanvas.getContext("2d").drawImage(back, 0, 0, 961, 1981); api.front = front; api.back = back;
  }
  const pageY = (f) => HH - (28 + f * 1543) / 1600 * BH, pageX = (f) => ((35 + f * 709) - 388.5) * BH / 1600;
  // canvas pixel of a point: page (fractions of the page) or a slab (pixels of its canvas). Call after render().
  const pr = (m, x, y, z) => { const v = new T.Vector3(x, y, z); m.localToWorld(v); v.project(cam); return [(v.x + 1) / 2 * W, (1 - v.y) / 2 * H]; };
  const pagePt = (fx, fy) => pr(FG, pageX(fx), pageY(fy), D / 2), slabPt = (n, px, py) => { const m = { card, row, list }[n], c = { card: cardCanvas, row: rowCanvas, list: listCanvas }[n]; return pr(m, (px / 1080 - 0.5) * 4.7, (0.5 - py / c.height) * 4.7 * c.height / 1080, 0); };
  function render(o) {
    const q = Math.PI / 180, s = o.h / (BH * PPU); g.scale.setScalar(s); g.rotation.set((o.rx || 0) * q, (o.ry || 0) * q, (o.rz || 0) * q, "ZXY");
    edge.visible = body2.visible = !!o.edge; body1.visible = !o.edge; const k = o.card || 0; card.visible = k > 0.001; if (card.visible) { const c = (0.5 + 0.5 * k) * (o.cardS || 1); card.scale.setScalar(c); card.position.set((o.cardX === undefined ? 0.22 : o.cardX) * k, (o.cardY === undefined ? 1.15 : o.cardY) - 0.12 * k, D / 2 + 0.12 + 1.15 * k); }
    for (const [m, n] of [[row, "row"], [list, "list"]]) { const q = o[n] || 0; m.visible = q > 0.001; if (m.visible) { const y0 = pageY(o[n + "Y"] || 0.5); m.scale.setScalar(0.6 + ((o[n + "S"] || 1.35) - 0.6) * q); m.position.set((o[n + "X"] || 0) * q, y0 + ((o[n + "To"] === undefined ? y0 : o[n + "To"]) - y0) * q, D / 2 + 0.03 + 1.2 * q); } }
    r.render(scene, cam); return r.domElement;
  }
  const api = { init, render, backCanvas, screenCanvas, cardCanvas, rowCanvas, listCanvas, pagePt, slabPt, touch: (n) => { tx[n].needsUpdate = true; }, W, H }; return api;
})();
```


---

## File: scripts/check_text.py

```python
"""Finds the marks the user never wants on screen: a joined ye or hamza after a final he, and Arabic vowel marks.
Usage: python check_text.py <file> [<file> ...]   (prints file:line and the line; exit code 1 when something is found)"""
import re, sys
BAD = re.compile("[\u064B-\u0652\u0654\u0670\u06C0]|\u0647\u200C\u06CC(?![\u0600-\u06FF])")
hit = 0
for f in sys.argv[1:]:
    for n, line in enumerate(open(f, encoding="utf-8", errors="ignore"), 1):
        if BAD.search(line):
            hit += 1; print(f"{f}:{n}: {line.strip()[:120]}")
sys.exit(1 if hit else 0)
```


---

## File: scripts/smooth.py

```python
"""Finds stutter in a render: frozen frames and sudden one-frame jumps, in the motion half and in the presenter half.
  python smooth.py render.mp4
"""
import subprocess, sys
import numpy as np
W, H = 135, 240
raw = subprocess.run(["ffmpeg", "-v", "error", "-i", sys.argv[1], "-vf", f"scale={W}:{H}:flags=area,format=gray", "-f", "rawvideo", "-"], capture_output=True, check=True).stdout
f = np.frombuffer(raw, np.uint8).reshape(-1, H, W).astype(np.float32); fps = 30
for name, a, b in (("motion half", 0, 88), ("presenter half", 120, 205)):
    d = np.abs(np.diff(f[:, a:b], axis=0)).mean((1, 2)); med = np.array([np.median(d[max(0, i - 7):i + 8]) for i in range(len(d))])
    frozen = d < 0.012; runs = []; i = 0
    while i < len(d):
        if frozen[i]:
            j = i
            while j < len(d) and frozen[j]: j += 1
            if j - i >= 3: runs.append(f"{i / fps:.2f}-{j / fps:.2f}s")
            i = j
        else: i += 1
    spikes = [f"{(i + 1) / fps:.2f}s ({d[i]:.1f} vs {med[i]:.1f})" for i in range(len(d)) if d[i] > 5 and d[i] > 4 * med[i] and d[i] > 2.2 * max(d[max(0, i - 1)], d[min(len(d) - 1, i + 1)])]
    print(f"{name}: frozen 3+ frames: {runs or 'none'} | one-frame jumps: {spikes or 'none'} | single repeats: {int(frozen.sum())} of {len(d)}")
```
