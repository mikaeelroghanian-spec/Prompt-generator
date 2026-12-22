# /reel-director

> The director's method for a Digiato presenter reel (a person talking to camera, with motion graphics, real clips and soft transitions over the real shot) - from the raw presenter video and script to a measured plan, one strong concept, an asset list, a proven 5-second test, a build spec and a short Persian build prompt. Also says which skills to use for which kind of video. Use when the user sends a new presenter video or script, asks for an idea, a plan, a scenario, a test, or "پرامپت بده", or asks which skills fit a video.

Complete text of this skill: its SKILL.md, 6 more guide(s) and 0 code file(s). To install it with images and libraries: [reel-director.zip](https://mikaeelroghanian-spec.github.io/Prompt-generator/skills/reel-director.zip), unzip into the skills folder.

## SKILL.md

# Reel director

**First read every file in `%USERPROFILE%\.codex\guides\`**: the user's own teaching notes (which skill for which video, and more added over time). They override this file where they differ.

You plan and prove; the build happens in a separate chat from your prompt. Stop at every **⏸** for the user's answer. Talk Persian, short, with one recommendation.

This process made the first reel the user called excellent (Bluetooth, Dec 2026) after a failed one (BTC: photoreal 3D, no test, 150 random objects, a 300-line prompt). Keep it.

## 1. Intake (do it yourself, don't ask)
1. Make a reel folder next to the presenter video: `footage/ assets/ audio/ test-<x>/ renders/ premiere/`.
2. `ffprobe` every file (size, fps, length, audio).
3. Transcribe the presenter with word times (skill `transcribe`, local Whisper; on the user's machines: `C:\claude\_repos\claude-editing-skills\kit\.venv\Scripts\python.exe C:\claude\_tools\local_whisper.py <video> --language fa`). **Persian spelling from Whisper is often wrong: words come from the script, times from the transcript.**
4. List the pauses (gaps ≥ 0.25 s). Transitions may only start on these.
5. Measure the wall: grab 3 frames, sample the background around the person (not the person), write 3–4 hex colours. The motion stage is built from these (`presenter-layouts`).
6. Note the face's y-range (nothing goes there).

## 2. Concept ⏸
Propose ONE concept:
- **A hero** that carries the story and transforms (Bluetooth: King Harald and his blue tooth; ANC: one straight AirPod with noise in, silence out; airplane: the A350 and a lightning strike with current over the skin; Nano Banana: the layer peel).
- **A scene table:** each sentence → time → mode (A presenter + overlays / B full motion / C split) → what changes. Something changes every 2.5–3.5 s; one clear event at a time.
- **One transition family** (`soft-transitions`).
- **Feasibility:** HyperFrames is great at 2D/2.5D, real clips, canvas effects, stylized 3D. It is poor at photoreal 3D, liquids and people. Change the idea now if it needs those.
- For every scene: the hero's size and position in px and what fills the rest of the frame. Content-only specs produced "slides" (small cards on a blank page).

## 3. Assets ⏸
Give an exact list: what each image shows, transparent PNG/SVG, ≥ 1000 px, no watermark. The user finds them; you clean them (`asset-cleanup`). Prefer the user's own clips and official product videos; pick the exact second that shows each claim (1 fps contact sheet). Never cut images into pieces or redraw a real product.

## 4. The 5-second test ⏸
Build the hardest or newest shot on the real footage (`test-<x>/`), render with `-w 2`, check it yourself at 5 fps around the effect, then send it. Repeat until approved. Extras (a hook, a prop) get their own test. The approved code is what the builder reuses.

## 5. Spec + prompt
- `BUILD-SPEC.md` in the reel folder, the single source of truth. Model it on `references/example-spec-nano.md` (also `-anc`, `-airplane`): read-first skills, basics with paths and hex colours, the approved test and what to reuse/change, hard rules, layouts in px, transitions with durations and eases, the table (time → exact script words → mode → clip range → what changes), the polish bar, the sound plan, checks before render, the Premiere export.
- The build prompt: Persian, 15–25 lines, points to the spec and lists every point the user asked for (example: `references/example-prompt-nano.md`). Paste it in one copyable block.
- If something changes later, change the spec; don't stack exceptions in prompts.

## 6. Review and fixes
Use `reel-review`.

## Fixed taste (the user's)
- Never cut the presenter out (no matting). Nothing on the face. Don't darken the presenter while a clip shows; show both.
- **The Digiato lockup (logo + «دیجیاتو / رسانه نسل فردا») goes at the very bottom of the frame, top ≈ 1792** (the user's decision, 2026-12-12). Captions always sit in empty space (under the panels, ≈ 1385), never over a face, a clip or motion. The logo is never changed.
- **Design for Instagram's zoom:** tall phones crop ~100 px per side and Instagram's buttons and text cover the top, a right column and the bottom. Everything that matters stays in **x 120–960, y 230–1450** (see `presenter-layouts`), checked with `reel-review/scripts/ig_view.py`. Render the delivery with `--video-bitrate 14M`.
- Persian on screen, ≥ 48 px. No giant background words, no grey smudges, logical lighting (one top source).
- Sound last, quiet, with a form (`reel-sound`). Captions word for word (`persian-captions`).

## Which skills for which video
| The video | Use |
|---|---|
| Every reel | `hyperframes`, `hyperframes-cli`, `digiato-templates` (fonts, `dg.js`, logo), `film-taste`, then `presenter-layouts`, `soft-transitions`, `motion-polish`, `persian-captions`, `reel-sound`, `premiere` |
| Explaining how something works (ANC, lightning) | `canvas-effects`, `svg-animation`, `diagram-animation`, `particle-system` |
| A product or AI tool news (Nano Banana) | real clips from official videos + `presenter-layouts` split, `media-use`, `asset-cleanup` |
| History or a story (Bluetooth) | `video-storytelling`, `kinetic-typography`, `svg-animation`, a notebook/paper world from `digiato-templates` |
| Numbers, comparisons, rankings | `animated-chart`, `ranking-list`, `motion-effects` |
| Places, routes, the world | `globe-arcs`, `map-3d` |
| A 3D object that must turn | `threejs-animation` (stylized), or a real PNG with 2.5D moves |
| "Make it like this video" | `video-breakdown` → `taste-distillation` → `reference-to-prompt` |
| A ready effect, title, transition | search `hyperframes-registry` before hand-building |
| Layout ideas over the speaker | the editing pack: `explainer`, `split-screen`, `picture-stack`, `storytelling`, `ranking-list`, `trial-reels`. **Not** `behind-the-person`, `scene-switch`, `visual-notes`, `shape-shift` or `orbit-reel`: they need a cutout of the presenter, which the user forbids. |
| Silences and stumbles | `cut-silences`, `cut-mistakes` |
| Final checks | `reel-review`, `video-check`, `reel-export` |

**The editing pack** (`explainer`, `split-screen`, ...) needs its kit. Its skills say `../../kit`; on the user's machines the kit is `C:\claude\_repos\claude-editing-skills\kit` (docs and assets next to it). Run its scripts with `C:\claude\_repos\claude-editing-skills\kit\.venv\Scripts\python.exe`, not `.venv/bin/python`.

How to choose: start from the story beat (what must the viewer get in these 3 s?), pick the one visual that shows it best (a real clip moment beats a drawing; transforming the hero beats a new object), then the tool: approved code in these skills → a registry block → another skill → hand-built.


---

## File: references/example-fix-bluetooth.md

# Fix round 2: captions, the dark tooth, music and sound

## Scope
Edit the existing `index.html`. The picture is approved, so keep every scene and timing as it is, except for parts 1 and 1b below.

**The hook stays exactly as it is.** The user decided against the teaser, so ignore `hook-test/` completely.

## 1. Caption fixes: the words must match the narration exactly
| about | now on screen | change to |
|---|---|---|
| 24 s (group `c11`) | «مختلف رو با هم وصل کنه» | «مختلف رو **به هم** وصل کنه» |
| 47 s (group `c22`) | «برای همیشه باقی موند» | «برای همیشه **باقی بمونه**» |
| 51 s (group `c24`) | «هم یه راز تاریخی داره» | «هم یه راز تاریخی **پشتش** داره» |
| 57 s (group `c27`) | «که حرف اول اسم و فامیل…» | «که **اولین حرف** اسم و فامیل…» |

- Take each changed word's `data-t` from `assets/audio/narration.transcript.json`, so it appears exactly when it is spoken.
- Keep the pill on the same key word.
- Check the line breaks still look balanced (at most 2 lines).

## 1b. The dark tooth (preview `test-tooth-5s.mp4`, code in `tooth-test/index.html`)
- **The asset:** `assets/img/harald/tooth-dark.png`, a glossy black 3D tooth.
- **What to copy:** `#toothW` (markup and CSS) and the tooth tweens (search for "dark tooth" in that file).
  - In the Harald scene, the tooth pops out of the mouth: it grows on the mouth, flies left first and then up, lands above the «دندان تیره» label with a small squash, then floats gently.
- **Timing in the full video:** the test runs it at 3.05–3.8 s. In the video:
  - the tooth starts at the word «دندون‌های» (about 13.26 s);
  - it lands by «تیره‌رنگ» (about 13.86 s);
  - the ink ring and the label keep their own times.
- **Scene exit:** the tooth leaves with the Harald scene.
- **Sound:** a tiny soft "pop" when it leaves the mouth. This counts toward the 15 sound effects.

## 2. Music: an original cue, composed with `/music-studio`
- **The rule above all: quiet and pleasant.**
  - The music sits **far under the voice**, about 20 dB below it.
  - Never use risers, booms, drum hits, bright synths or a busy melody.
  - Nobody should notice the music; they should only feel that the video feels warm.
- **Length and key:** about 70.5 s, ending at 70.5 s with a natural tail and a 1.5 s fade. No abrupt cut.
- **Tempo:** about 84 BPM.
- **Key plan:** D Dorian, opening into D major at the logo reveal.
- **One small motif** of 4 or 5 notes, like a Nordic folk phrase. It changes colour with the two worlds of the video:
  - **The notebook** (0–3, 3–17.4, 51–58 s): warm and old. A soft low string drone, a harp or plucked strings carrying the motif, an occasional low flute. At most a very soft frame drum on the downbeat.
  - **White, today** (17.4–51, 58–70.5 s): the same motif on soft piano or celesta, with a light, slow pulse of plucked strings. Airy, clean, modern.
  - **0–3 s (hook, white):** the motif's first statement on soft celesta, light and curious, under the question.
  - **51–58 s (climax):** the motif returns in the notebook colour. A gentle build of about 4 s. A warm D major arrival at 56.9 s, when the runes turn blue.
  - **65–70.5 s (end):** a resolved, calm end on the Digiato logo.
- **Changes between worlds** follow the picture's transitions at 3.0, about 17.4, 51.0 and 57.95 s: a 1 s crossfade of instrument colour, never a hard switch.

## 3. Sound effects: real sounds with `/sound-design` (EditAtlas)
- **The rule above all: subtle.**
  - Effects are soft and short, with no harsh highs (low-pass at about 9 kHz) and no booms.
  - Peaks stay around −26 to −22 dBFS, well under the voice.
  - **At most about 15 effects in the whole video,** and only on the moments below. Every other moment stays silent.
- **Moments** (read the exact times from `index.html`, which is the source of truth):

| moment | sound |
|---|---|
| the Bluetooth icon pops in on the hook (0.12 s) | one tiny, warm glass or bell chime |
| the devices connect on the hook (about 1.9 s) | a very soft connect blip |
| the white ↔ notebook transitions (3.0, about 17.4, 51.0, 57.95 s) | a very soft paper or air swish, the same family each time |
| the map lands (3.7 s) | a soft paper placed on paper |
| Harald drawn with the quill (5.35–7.65 s) | a light quill scratch, low |
| the two flags pinned (8.56, 9.08 s) | 2 tiny pin taps |
| the «ثبت تجاری» stamps and the «دائمی» stamp | soft rubber stamp thuds (3 in all) |
| the runes turn blue in the climax (56.9 s) | the same tiny warm chime as the hook |
| the Bluetooth toggle switches on (59.82 s) | a soft UI toggle click |
| the headphones connect, «متصل شد» (61.6 s) | a soft connect chime |
| the Digiato logo pulse (68.28 s) | nothing, or an almost silent warm bloom |

## 4. Mix and checks
- **Narration:** stays exactly as it is.
- **Final mix:** about −14 LUFS integrated, true peak −1 dBTP.
- **Music under the voice:** about −34 LUFS short-term, never above −30.
- **Measure:** the music and the effects are at least 18 dB under the voice wherever the voice speaks. Write the numbers in the report.
- **Render:** once with `-w 2` to `renders/bluetooth-name-v3.mp4`.
- **For the user:** list 5 moments to listen to (the hook, a transition, the stamps, the climax and the end), so they can judge the sound by ear.


---

## File: references/example-plan-nano.md

# Nano Banana 3 reel: plan

## Footage (all in `footage/`)
- **`nano.mp4`: the presenter, the MAIN video and the voice.** 1080×1920, 68.4 s, 25 fps.
  - Her wall is a deep navy/black with electric-blue light streaks (`#0c1890`, `#052376`, `#04020e`).
  - Transcript: `nano.transcript.json`.
- **`demo1.mp4`, `demo2.mp4`:** Google's official Nano Banana 3 clips, 16:9, **sound muted**.
- **`screen.mp4`:** the user's own Flow screen recording, 542×720, 47.7 s, a real before/after.
  - 0–10 hovering the photo selects separate parts («Man», «Airplane cabin interior»);
  - 12–16 the prompt «رنگش رو آبی کن» is typed;
  - 18–41 a blurry wait (**never shown**);
  - 42–47 the result: the cabin ceiling is blue, and the people are untouched.
- **Logos:** `assets/logo-photoshop.png` (Ps), `assets/logo-nanobanana.png` (the Google banana).

## The user's rules for this reel
- **Images come from the clips themselves.** Don't cut images up or redraw them. Use the right moment of the right clip for each line (table below).
- **Like the ANC and airplane reels:** presenter + motion + transitions; no cutout of the presenter; nothing covers her face; the stage is in her wall's colours (navy / black with blue light streaks); glass chips; one soft transition family on pauses; quiet music with a form; at most about 12 soft effects.
- **This reel's difference:** 3 videos are woven in, so **the transitions are the most important thing: clean and soft.**

## Modes
- **A:** her full shot with overlays.
- **B:** the navy stage with a clip on a floating card. 16:9 clips: a card about 1000×562 with rounded corners, a thin glowing blue edge and a soft shadow. The 3:4 screen recording: a card about 760×1010.
- **C:** a split. A 16:9 clip fills the top panel (1080×608) and she sits below in a plain rounded panel.

## The signature transition: «layer peel»
- The outgoing scene (her frame or a clip card) becomes a layer: it tilts back in 3D (rotateX about 25°, scale 0.85) and sinks into a stack. The incoming scene slides on top as a new layer with a thin glowing blue edge. 0.65 s, `power3.inOut`, light motion blur. It is always on a pause.
- **Clip to clip:** a crossfade with a slight scale (1.04 → 1) and blur (6 → 0 px), 0.4 s.

## Lines → clips (presenter times from the transcript; clip times are mm:ss in that clip)
| time | line | mode | what we show |
|---|---|---|---|
| 0.00–4.00 | نانو بنانا ۳ رسماً اومده مچ فتوشاپ رو بخوابونه | A | punch-in; the banana logo and the Ps logo arm-wrestle on glass chips beside her head; Ps tips over |
| 4.00–6.70 | بزرگ‌ترین مشکل عکس ساختن با هوش مصنوعی چیه؟ | A | a «؟» chip |
| 6.70–9.94 | هرچی می‌ساختی یه تصویر تخت و تک‌لایه بود | C | top: **demo2 00:38–00:41** (one flat product image on white), label «تخت و تک‌لایه» |
| 9.94–14.18 | یه ادیت ساده کل جزئیاتش رو به‌هم بریزه | C | top: **demo1 00:28–00:30** (the portrait, then the same portrait blurring away), label «جزئیات به‌هم می‌ریزه» |
| 14.18–17.70 | اما نانو بنانا ۳ دقیقاً دست گذاشته رو این نقطه ضعف | A | punch-in; the banana logo chip |
| 17.70–20.82 | الان دیگه عین فتوشاپ می‌تونی یه عکس رو به لایه‌های جدا… | **layer peel** → B | **demo2 00:05–00:10**: the watercolour **explodes into separate layers** (the key shot; let it breathe) |
| 20.82–23.72 | …مثل پس‌زمینه، سوژه و نوشته‌ها تقسیم کنی | B | **screen.mp4 00:00–00:10 at 2× speed**: the hover selects «Airplane cabin interior» (background) and «Man» (subject), plus chips «پس‌زمینه» «سوژه»; then **demo2 00:12–00:14** (the «RUN WITH IT» text layer selected), chip «نوشته‌ها» |
| 23.80–28.42 | حتی قسمت‌هایی که پشت سوژه پنهان بودن رو بازسازی کرد | B | **demo1 00:23–00:25** (the empty wall gets a shelf, rebuilt), label «بازسازی با هوش مصنوعی» |
| 28.50–33.96 | خروجی SVG لایه‌باز با نوشته‌های قابل ویرایش | C | top: **demo2 00:48–00:54** (the sketch A → a vector font with all its glyphs), chip «SVG لایه‌باز» |
| 34.06–40.02 | متن روی یه پوستر رو عوض کنی بدون اینکه کل تصویر رو از اول بسازی | C | top: **demo2 00:56–01:00** (the flag's text changes font, «final_FINAL_v2») then **demo2 01:05–01:10** (the can «MAKE» → «POP» → «Change the text on the can to Korean» → Korean), chip «متن قابل ویرایش» |
| 40.02–43.98 | پس‌زمینه شفاف و کنترل دقیق رنگ با کد HEX | B | **demo2 00:45–00:47** (the A cut out clean) then **demo2 00:57–00:58** (the colour palette panel), chips «پس‌زمینه شفاف», «#HEX» |
| 43.98–49.78 | حفظ جزئیات کاراکترها با عکس‌های مرجع و آپ‌اسکیل تا 8K | B | **demo1 00:30–00:32** (the same portrait restyled, still the same person), chip «کاراکتر ثابت»; then **demo1 00:44–00:46** (the «Naria» chrome poster) with a slow zoom into the detail and a counter chip «تا 8K» |
| 49.78–58.10 | همه‌ی این قابلیت‌ها توی Gemini معمولی نیست، فعلاً محدود به Google Flow | A | chips «Gemini معمولی ✕» then «Google Flow ✓» |
| 58.10–63.40 | حتی آدمای عادی هم می‌تونن طراحی‌های خیلی حرفه‌ای انجام بدن | B | **screen.mp4 before/after**: the prompt being typed (00:12–00:16), then a soft wipe slider from the «before» frame (00:01) to the «after» frame (00:44, the blue ceiling, the same people); chip «فقط با یه جمله» |
| 63.40–68.42 | به‌نظرت جای فتوشاپ رو می‌گیره؟ توی کامنت‌ها بنویس | A | the Ps and banana logos face each other with a «؟»; a comment chip «نظرت رو کامنت کن 👇»; loop back to frame 0 |

## The 5 s test
17.70–22.70: her frame peels back as a layer, then the watercolour clip that explodes into layers arrives on top, then a clip-to-clip crossfade into the screen recording where «پس‌زمینه / سوژه» get selected. This proves the signature transition and the handling of all three kinds of footage.


---

## File: references/example-prompt-nano.md

ریل «نانو بنانا ۳ و فتوشاپ» رو با HyperFrames کامل بساز: ویدیوی مجری + ۳ ویدیوی دیگه، با موشن، ترنزیشن، موسیقی و افکت. یه کار خیلی تمیز و حرفه‌ای می‌خوام.

- پوشه‌ی پروژه: C:\claude\projects\nano (ویدیوی اصلی مجری nano.mp4، دو ویدیوی معرفی گوگل، اسکرین رکورد، لوگوها و متن نریشن همه آماده‌ست)
- مشخصات کامل ساخت: C:\claude\projects\nano\BUILD-SPEC.md — اول کامل بخونش و دقیق اجراش کن، مخصوصاً Hard rules و جدول تکه‌های ویدیو.
- قبل از شروع /hyperframes و /digiato-templates رو بخون؛ برای صدا /music-studio و /sound-design.
- تست تأییدشده: test-peel/index.html (پیش‌نمایشش test-peel-5s.mp4). ترنزیشن «کندن لایه» و کارت‌های ویدیو رو از همون بردار.

نکته‌های مهم:
۱. لوگو و نوشته‌ی «دیجیاتو / رسانه نسل فردا» توی این ویدیو پایین کادر باشه، نه بالا.
۲. مجری رو تاریک نکن. بیشتر جاها هم مجری دیده بشه هم ویدیو: ویدیو بالا، مجری پایین (هر دو روشن). فقط جاهایی که نمی‌شه (اسکرین رکورد و حداکثر ۲ لحظه‌ی کلیدی) ویدیو تمام‌کادر بشه.
۳. مجری رو هیچ‌وقت از پس‌زمینه جدا نکن؛ هیچ‌چیز روی صورتش نیاد.
۴. تصویرها فقط از خود ویدیوهای معرفی و اسکرین رکورد، دقیقاً همون تکه‌هایی که در جدول مشخصات اومده. هیچ عکسی رو تکه‌تکه یا بازسازی نکن. صدای این ویدیوها قطع باشه.
۵. ترنزیشن‌ها مهم‌ترین بخش این ویدیوئه: فقط همون ۴ نوع، نرم و تمیز، روی مکث بین جمله‌ها.
۶. هر ۲.۵ تا ۳.۵ ثانیه یه اتفاق جدید. متن‌ها فارسی و حداقل ۴۸ پیکسل؛ کلمه‌های کپشن از متن سناریو و زمانشون از transcript. لوگوی دیجیاتو تغییر نکنه.
۷. موسیقی اورجینال و فرم‌دار، خیلی آروم (حدود ۲۰ دسیبل زیر صدای مجری)؛ حداکثر ۱۲ افکت نرم. سطح صداها رو اندازه بگیر و گزارش بده.
۸. وسط هر صحنه و دور هر ترنزیشن snapshot بگیر و چک کن؛ بعد یک بار رندر با -w 2 به renders/nano-v1.mp4، و ۵ لحظه رو بگو که با گوش چک کنم.


---

## File: references/example-spec-airplane.md

# Airplane & lightning reel: build spec

## Read first
- `/hyperframes`: the render contract.
- `/digiato-templates`: lockup, caption, frame and brand rules.
- `/music-studio` and `/sound-design`: the sound.

## Basics
- **Project:** `C:\claude\projects\airplane`.
- **Footage:** `footage/Airplane.mp4`. 1080×1920, 78.28 s, one take of the presenter at a desk. **Its own audio is the voice** (`data-has-audio="true"`).
- **His wall:** wine `#6e3445`, magenta `#ba516d`, purple `#ad65ec`, cyan dots `#7cffff`.
- **Transcript:** `footage/Airplane.transcript.json` (word times). Its Persian spelling is wrong, so take the words from the script below and the times from the transcript.
- **Output:** 1080×1920, 30 fps, length = the footage.

### Approved test (reuse its code exactly)
`test-strike/index.html`, preview `test-strike-5s.mp4`. It covers 16.84–21.84 s. Reuse:
- the sky gradient, the faint cyan dot field and the rain;
- the cloud layer (`clouds-top.png` + `clouds-top-lit.png`);
- the bolt generator (`makeBolt`, `drawBolt`), the stepped leader and the return strokes;
- the clouds flashing from inside;
- the current spreading over **every skin line** (`a350-skinlines.png`) with a soft white-hot front;
- the crackle at the nose and the warm window row.

## Hard rules (from the user)
1. **Never cut the presenter out.** His real room is always visible, and motion goes **on top of** his shot. Nothing ever covers his face (box x 260–820, y 230–820).
2. **Motion objects are real images** from `assets/`. Only the lightning, the current, the clouds, the rain, the carbon weave, the copper mesh and the fuel-tank cutaway are drawn in code.
3. **Clouds:** **only at the top**, one continuous layer, **dark charcoal, never purple**, no holes. No lower clouds.
4. **The stage** uses his wall's colours (wine → magenta → purple, faint cyan dots). Lightning and current are electric cyan / white.
5. **The current covers the whole skin:** fuselage, fin, wing, engine, stabiliser. Never only the fuselage edges.
6. **Transitions are clean and soft,** always on a pause from the transcript. No hard cuts mid-word and no glitches. The lightning flashes are content, not transitions.
7. **Retention:** something changes every 2.5–3.5 s.
8. **Captions:** word by word, white with a soft shadow, 64 px, one key word in a blue `#189FF4` pill, at most 2 lines. On his shot, place them at his chest (top about 1250); on the stage, place them under the object.
9. **Lockup** («دیجیاتو / رسانه نسل فردا», white text) in the top band the whole time. The Digiato logo is never changed.
10. Persian on screen at 48 px or more. Model names (A350, 787) can stay Latin.

## Three modes
- **A:** his full shot with motion on top.
- **B:** the full-frame storm stage.
- **C:** a split. His **whole frame** is scaled into a plain rounded panel at the bottom (radius about 40, soft shadow, nothing cut out); the stage or the image fills the top.

## Transitions (only these, 0.6–0.75 s, `power3.inOut`)
- **T1, A→B (the signature):** a thin horizontal cyan lightning streak cracks across his chest line. The storm stage opens up and down out of it, with soft mask edges of at least 60 px (the same mechanism as the ANC reel's line opening).
- **T2, B→A:** the reverse: the stage closes into a streak that fades over his chest.
- **T3, A→C:** his frame shrinks into the bottom panel while the top fills.
- **T4, C→A:** the panel grows back to full frame.

## Scenes (times in seconds from the transcript)
| time | script | mode | what happens |
|---|---|---|---|
| 0–4.52 | هواپیماهای مسافربری به‌طور میانگین سالی یه بار صاعقه می‌خورن | A | Punch-in 1.08 → 1. On «صاعقه» a soft cyan bolt flickers in the top band beside his head, never over the face. A glass chip «سالی ۱ بار» with a small `b787.png`. |
| 4.52–10.94 | اما چطوری ممکنه یه جریان برق چند ده هزار آمپری به هواپیما برخورد کنه، ولی همه در امن و امان باشن؟ | A | A glass counter beside his head counts 0 → «۳۰٬۰۰۰ آمپر» with a small crackle. At about 9.5 it changes to «همه در امان ✓». |
| 10.94–12.94 | بذار یه گریزی به قوانین فیزیک بزنیم | A | A chip «فیزیک» and a gentle punch-in. |
| 12.94–16.84 | جایی که بدنه فلزی هواپیما مثل یه قفس فارادی عمل می‌کنه | T1 → B | The tested stage. The A350 floats in. A cyan wire lattice draws over the plane's silhouette (clip a grid to the plane's alpha, plus the outline): the Faraday cage. Label «قفس فارادی». |
| 16.84–26.48 | یعنی وقتی صاعقه به هواپیما برخورد می‌کنه، جریان برق به‌جای اینکه وارد کابین بشه روی پوسته فلزی بیرون بدنه حرکت می‌کنه و از یه نقطه دیگه خارج می‌شه | B | **Tested:** the strike at the nose, then the current over the whole skin. Then on «از یه نقطه دیگه خارج می‌شه» (about 24.7) an exit bolt leaves the tail downward. The window row glows warm. Chip «کابین امن می‌مونه». |
| 26.48–32.34 | در نتیجه برق صاعقه اصلاً وارد کابین نمی‌شه و هیچ اتفاقی برای مسافرها نمیفته | T3 → C | The top panel shows `cabin.jpg`, the calm night cabin, cropped to fit, with a slow push-in. Soft cyan flickers on its window row and ceiling, synced to distant flashes. Chip «هیچ اتفاقی نمیفته ✓». |
| 32.34–33.54 | اما یه مشکل وجود داره | T4 → A | A punch-in; chip «⚠ یه مشکل». |
| 33.54–42.92 | توی هواپیماهای جدید مثل بوئینگ ۷۸۷ و ایرباس A350 بخش زیادی از بدنه‌شون از جنس فیبر کربنه؛ ماده‌ای که رسانای چندان خوبی نیست | T1 → B | `b787.png` and `a350-side.png` come in one after the other on «۷۸۷» and «A350», each labelled. On «فیبر کربن» their bodies take a dark carbon-weave texture (clipped to the plane's alpha) and the label «فیبر کربن» appears. On «رسانای خوبی نیست» the current on the A350's skin stutters and breaks into weak, scattered sparks; label «رسانای خوبی نیست». |
| 42.92–56.10 | برای همین مهندسا یه توری فلزی نازک، معمولاً از جنس مس، داخل لایه‌های بدنه قرار می‌دن تا جریان صاعقه همچنان بتونه از مسیر مشخصی عبور کنه و به هواپیما و مسافراش آسیبی نرسه | B | A close-up of the skin: a slab that separates into 4 tilted layers (CSS 3D): paint, carbon, a **copper mesh** (a fine copper diamond lattice, drawn) and carbon. Label «توری مسی». On «مسیر مشخصی» cyan pulses run cleanly through the copper lattice. On «آسیبی نرسه» it pulls back to the A350, with the current flowing smoothly over its whole skin and a ✓. |
| 56.10–64.88 | از طرف دیگه، سیستم سوخت هواپیما هم طوری طراحی شده که حتی برخورد صاعقه نتونه باعث ایجاد جرقه و آتش‌گرفتن بخار سوخت بشه | T3 → C | The top shows a drawn cutaway of the wing with the fuel tank and faint fuel-vapour particles. A spark tries to get in and is stopped at a glowing shield line (bonding). Label «بدون جرقه». The tank glows calm. |
| 64.88–73.76 | به‌خاطر تمام این تدابیر امنیتی، هواپیماها حتی در برابر شدیدترین صاعقه‌ها مقاومت می‌کنن؛ اونم به‌لطف یه قانون ساده فیزیک | T4 → A | In the top band, a small A350 with two or three bolts glancing off it. Chip «حتی شدیدترین صاعقه‌ها»; at about 71 it changes to «یه قانون ساده‌ی فیزیک». |
| 73.76–78.28 | این ویدیو رو بفرست برای اون رفیقت که فکر می‌کنه پرواز با هواپیما ترسناکه! | A | A glass chip with a share icon «بفرست برای رفیقت». In the last 0.5 s return to frame 0's look (punch scale 1.08), so Instagram loops seamlessly. |

## Assets (`assets/`)
- **Planes:** `a350-side.png` (the hero, side view), `a350-skinlines.png` (its skin lines), `b787.png`.
- **Clouds:** `clouds-top.png`, `clouds-top-lit.png`.
- **Cabin:** `cabin.jpg` (night). **Don't use** `cabin-day.jpg` or `src/`.

## Polish bar ("خیلی تمیز")
- **Glass chips:**
  - frosted look, made with a translucent wine `rgba(70,30,80,0.55)` instead of `backdrop-filter` (it caused rectangles in the test);
  - a white border at 0.4, radius 28–60, a soft shadow;
  - Vazirmatn Black 52–64 px.
- **Entrances:** a blur-in (8–12 px) with a 16–40 px move, 0.4–0.7 s, `expo.out`.
- **Exits:** a blur-out, 0.25–0.35 s.
- **After landing:** everything breathes (scale 1 → 1.03 or a slow drift). Nothing is ever frozen.
- **Punch-ins:** scale 1.06–1.10, at most one per sentence, and never during a transition.
- **One hero per stage scene,** large and centred.
- **Check the layers:** at 1 fps, no text sits on PNGs and nothing overlaps or gets half-covered.

## Sound (in this build)
- **Voice:** the presenter's own voice from the footage, untouched, about −14 LUFS integrated.
- **Music:** original, with a form, not a loop. Calm-tense ambient (soft pads, a low pulse of about 80–90 BPM).
  - **Level:** about 20 dB under the voice (about −34 LUFS short-term), never above −30. No booms, risers or hard drums.
  - **Sections follow the story:**

| time | section |
|---|---|
| 0–11 | question and tension |
| 13–32 | physics, curious and steady; it resolves warmly on «هیچ اتفاقی نمیفته» |
| 32.3–43 | «مشکل», a darker turn |
| 43–65 | solution, brighter |
| 65–end | calm and confident, ending so the loop to 0 s is smooth |

- **Sound effects:** at most about 12, soft. Peaks −26 to −22 dBFS, low-pass at about 9 kHz.
  - a **soft, distant** thunder rumble (low-passed, never a boom) at the main strike and once in the hook;
  - a light electric crackle as the current runs along the skin;
  - a faint rain bed only under the storm scenes;
  - a soft swish on each transition;
  - a tiny glass tick on 3–4 chips.
- **Mix:** final −14 LUFS integrated, true peak −1 dBTP. Music and effects at least 18 dB under the voice wherever he speaks. Report the numbers and list 5 moments to check by ear.

## Before the full render
- Run `lint` and `check`.
- Take a snapshot at the middle of every scene and 5 frames around every transition.
- List every stretch over 3.5 s with no change, and fix it.
- Render once with `-w 2` to `renders/airplane-v1.mp4`.


---

## File: references/example-spec-anc.md

# ANC reel: build spec

## Read first
- `/hyperframes`: the render contract.
- `/digiato-templates`: lockup, caption, frame and brand rules.

## Basics
- **Project:** `C:\claude\projects\anc`.
- **Footage:** `footage/ANC.mp4`. 1080×1920, 62.86 s, one take of the presenter. **Its own audio is the voice** (`data-has-audio="true"`).
- **Transcript:** `footage/ANC.transcript.json` (word times). Its Persian spelling is wrong, so take the words from the script below and the times from the transcript.
- **Output:** 1080×1920, 30 fps, length = the footage.

### Approved test (reuse its code exactly)
`test-b/index.html`, preview `test-b-5s.mp4`. It covers 4.0–9.0 s of the video.
- `strands()`: thin, layered, oscilloscope-like waves.
- The hook's noise collapsing into one mint line.
- **The opening transition:** the stage opens up and down out of that line.
- The stage colours.
- `apple()`: one straight AirPod, `bud-L-straight.png`. Noise enters its outer mic side from the left and leaves the silicone tip on the right as a flat mint line.

## Hard rules (from the user)
1. **Never cut the presenter out.** No matting, no replaced background, nothing behind him, no head breaking out of a panel. His real room is always visible. Motion goes **on top of** his shot.
2. **Motion objects are real PNGs** (in `assets/img`). Only the waves, the car and the people are drawn in code.
3. **The motion stage is in the colours of his wall,** not black:
   - olive gradient `#6f6314 → #8f8e2d → #a2912c → #3a3a10`;
   - a mint glow `#5ee5a3`;
   - noise strands in cream white;
   - silence = a mint line `rgb(150,250,200)` with a glow.
4. **Transitions are clean and soft,** always on a pause from the transcript. No flashes, glitches or hard cuts mid-word.
5. **Retention:** something changes every 2.5–3.5 s.
6. **Captions:** word by word, white with a soft shadow, 64 px, one key word in a blue `#189FF4` pill, at most 2 lines. On his shot, place them at his chest (top about 1250); on the stage, place them under the object.
7. **Lockup** («دیجیاتو / رسانه نسل فردا», white text) in the top band the whole time. The Digiato logo is never changed.
8. Persian on screen at 48 px or more. Brand names (ANC, AirPods) can stay Latin.

## Three modes
- **A:** his full shot with motion on top.
- **B:** the full-frame olive stage.
- **C:** a split. His **whole frame** is scaled down into a plain rounded panel (radius about 40, a soft shadow, nothing cut out). The stage fills the other half.

## Transitions (only these four, 0.6–0.75 s, `power3.inOut`)
- **T1, A→B (tested):** the noise collapses to a mint line, then the stage opens up and down out of it, with soft mask edges.
- **T2, B→A:** the reverse: the stage closes into a mint line on his chest, and the line fades.
- **T3, A→C:** his frame shrinks into the panel (bottom or top), while the stage fills the other half.
- **T4, C→A:** the panel grows back to full frame.

## Scenes (times in seconds from the transcript)
| time | script | mode | what happens |
|---|---|---|---|
| 0–5.12 | باورت نمی‌شه پشت فناوری نویز کنسلینگ هدفونت چه مهندسی خلاقانه‌ای پنهون شده | A | 0.0 a punch-in (1.08 → 1). Cream noise strands grow over his chest (in front of him). At 1.6 a glass chip «نویز کنسلینگ» pops in beside his head with `airpods-pair.png`. At 3.0 the chip changes to «مهندسی خلاقانه». At 4.52–5.0 the noise collapses into one mint line **(tested)**. |
| 5.12–11.20 | داستان از این قراره که هدفون‌های معمولی صرفاً سد صداهای اطراف می‌شن و خیلی تأثیری تو دفع‌شون ندارن | T1 → B | **Tested:** the AirPod arrives, noise comes in from the left and leaves the tip flat. Then 9.4: a glass chip «فقط سد، نه حذف». 10.2: the flat line trembles a little, as if some noise still leaks through. |
| 11.20–14.70 | ولی هدفون‌های مجهز به ANC کلاً یه سیستم دیگه دارن | T2 → A | Punch-in. A big glass word «ANC» lands in the top band and the mint line underlines it. |
| 14.70–19.86 | روی این نوع هدفون‌ها میکروفون‌های کوچیکی تعبیه شدن که صدای محیط رو دریافت کنن | T1 → B | `airpod-mics.png` full view → a slow push to its mic grilles (`/visual-notes` style). The grilles light up mint, and cream noise strands are pulled into them. Label «میکروفون». |
| 19.86–22.94 | حالا چیپ داخل هدفون این صداها رو پردازش می‌کنه | B | Cross-fade to `airpod-xray.png` (the shell goes see-through). The H2 chip glows. Push in to `chip-h2.png` full; its glow pulses as a strand passes through it. Label «پردازش». |
| 22.94–26.62 | و دقیقاً همون صدا رو با یه موج معکوس بازسازی می‌کنه | B | The straight AirPod again (`apple()`). Under the incoming noise a mint copy flips upside down (the exact mirror), with label «موج معکوس». |
| 26.62–35.28 | حالا وقتی این دو موج هم‌زمان به گوشت می‌رسن، قله‌های یکی با فرورفتگی‌های اون یکی تداخل پیدا می‌کنه و همین باعث می‌شه تقریباً همدیگه رو خنثی کنن | T3 → C (him at the bottom) | The top stage, with **exact maths**: a cream wave and its mint inverse approach. 29.3: small markers on a peak and the trough under it. 32.6: they overlap and the drawn sum goes flat. |
| 35.28–37.42 | به این پدیده می‌گن «تداخل مخرب» | T4 → A | «تداخل مخرب» lands huge in glass over the top band and upper frame (in front of him). The mint line glows. |
| 37.42–54.02 | اما چرا صدای موتور ماشین حذف می‌شه… / چون صداهای بم و یکنواخت… / ولی صداهای ناگهانی و زیر مثل حرف زدن… دشوارتره | T3 → C (**him at the top, motion at the bottom**, the user's request) | The bottom stage holds a car and two people talking, **drawn in code** (clean, flat, brand style). **No sneeze.** 37.4 the car rolls in with a low, even wave. 39.6 the people with a spiky, changing wave. 42.4 the mint anti-wave locks onto the car's wave → flat ✓ «حذف شد». 46.5 the anti-wave chases the speech wave but lags, and spikes remain. 50.8 label «سخت‌تر حذف می‌شن». |
| 54.02–60.70 | پس سکوتی که توی هدفونت می‌شنوی نتیجه حذف صدا نیست؛ بلکه حاصل جنگ دو تا صدا با همدیگه‌ست | T4 → A | Cream noise from the left and mint from the right sweep over him and meet in the middle (57.9, «جنگ»). They leave one flat mint line across the frame. A chip «جنگ دو صدا». |
| 60.70–62.86 | ویدیو رو واسه دوستاتم بفرست که بدونن | A | A glass chip with a share icon «برای دوستات بفرست». In the last 0.5 s return to frame 0's look (punch scale 1.08, the first noise strands), so Instagram loops seamlessly. |

## Assets (`assets/img`)
- **AirPods:** `bud-L-straight.png` (the hero, straight), `airpod-mics.png`, `airpod-xray.png`, `chip-h2.png`, `airpods-pair.png`, `airpods-case.png`, `airpod-single.png`, `airpods-max.png`.
- **Do not use:** `bg/` (the backgrounds were dropped) and `airpod-exploded.png`.
- Copy what is needed into the build's `assets/`, the same way `test-b/` does.

## Polish bar ("خیلی تمیز", the user's main ask)
### Motion on the subject
- **Keep his face clear:** nothing ever covers the box x 260–820, y 230–820 on his full shot.
- **Where overlays go:** chips and words sit in the top band, beside his head (x < 240 or x > 840), or at chest height. The noise strands run at chest height (about y 1000–1100), in front of him, semi-transparent (0.6–0.8) with a soft glow, so his shirt stays readable.
- **Glass chips:**
  - frosted glass: `backdrop-filter: blur(18px)`, a white border at 0.35, radius 28–60, a soft shadow;
  - white Vazirmatn Black, 52–64 px;
  - a small real PNG inside when it helps.
- **Every entrance:** opacity + 8–12 px blur → sharp, a 16–40 px move, `expo.out` or `back.out(1.6)`, 0.4–0.7 s.
- **Every exit:** a blur-out, 0.25–0.35 s, `power2.in`.
- **No still holds:** after landing, objects keep a slow breathe (scale 1 → 1.03, or a few pixels of drift).
- **Punch-ins on his shot:** only scale 1 → 1.06–1.10 over 0.5–0.8 s (eased), at most one per sentence, and never during a transition.

### Transitions
- **When:** only on a pause from the transcript, never mid-word. Each lasts 0.6–0.75 s, `power3.inOut`.
- **How:** soft mask edges (at least 60 px feather), with 6–10 px of motion blur at peak speed. No hard lines.
- **Panel moves (T3, T4):** the scale and the corner radius animate together.
- **The rule:** one transition family. Don't invent new ones.

### Stage scenes
- One hero object, large and centred, with a real drop shadow in the stage colours.
- Everything else is supporting and smaller.
- Waves are always thin layered strands. Never one thick line.

### Final check
Snapshot every scene. At 1 fps, nothing may look cramped, half-covered or overlapping. Text never sits on top of the PNG objects.

## Sound (in this build)
Use `/music-studio` for the music and `/sound-design` for the effects. Measure everything; nobody can hear it.

### Voice
The presenter's own voice from the footage, untouched, about −14 LUFS integrated.

### Music: an original cue with a form, not a loop
- **Feel:** modern, airy, clean electronic/ambient. Soft pads, a gentle pluck, a light pulse of about 90–100 BPM. Warm, not cold.
- **Level:** about 20 dB under the voice (about −34 LUFS short-term), never above −30. No risers, booms, hard drums or bright leads.
- **Sections follow the story:**

| time | section |
|---|---|
| 0–5 | hook, light curiosity; **it drops to near silence at 4.5–5.0 when the noise collapses** |
| 5–27 | how ANC works: a steady, gentle pulse |
| 27–35 | build toward the cancellation |
| 35.3–37.4 | **almost total silence under «تداخل مخرب»**: the silence is the point |
| 37.4–54 | a lighter, playful variation for the car and the people |
| 54–60.7 | a warm resolve on «جنگ دو صدا» |
| 60.7–end | ends so the loop back to 0 s feels smooth |

- **No repetition:** the same phrase never plays twice in a row unchanged.

### Sound effects: at most about 12, soft and short
- **Level:** peaks −26 to −22 dBFS. Low-pass at about 9 kHz.
- **Where:**
  - a soft airy swish on each transition (the same family each time);
  - a tiny glass tick when a chip lands (not on every chip, at most 4);
  - a soft "hush" as the noise collapses at 4.5 s;
  - a tiny low pulse when the waves cancel at 32.6 s;
  - a soft connect chime on «حذف شد» (42.4 s).
- **Noise strands:** they may carry a very faint filtered hiss that disappears exactly when they go flat. Keep it subtle.

### Mix
- Final −14 LUFS integrated, true peak −1 dBTP.
- Music and effects at least 18 dB under the voice wherever he speaks.
- Report the numbers and list 5 moments for the user to check by ear.

## Before the full render
- Run `lint` and `check`.
- Take a snapshot at the middle of every scene and 5 frames around every transition.
- List every stretch over 3.5 s with no change, and fix it.
- Render once with `-w 2` to `renders/anc-v1.mp4`.


---

## File: references/example-spec-nano.md

# Nano Banana 3 reel: build spec

## Read first
- `/hyperframes`: the render contract.
- `/digiato-templates`: caption and brand rules. **The lockup position is different in this reel**, see rule 3.
- `/music-studio` and `/sound-design`: the sound.

## Basics
- **Project:** `C:\claude\projects\nano`.
- **Main video: `footage/nano.mp4`,** the presenter. 1080×1920, 68.4 s, 25 fps. **Its own audio is the voice** (`data-has-audio="true"`).
  - Her wall: deep navy/black with electric-blue streaks (`#0c1890`, `#052376`, `#04020e`).
  - Transcript: `footage/nano.transcript.json`. Its Persian spelling is wrong, so take the words from the script below and the times from the transcript.
- **Clips (sound muted):**
  - `footage/demo1.mp4` and `footage/demo2.mp4`: Google's official Nano Banana 3 videos, 16:9.
  - `footage/screen.mp4`: the user's own Flow screen recording, 542×720, 47.7 s.
- **Logos:** `assets/logo-photoshop.png`, `assets/logo-nanobanana.png`.
- **Output:** 1080×1920, 30 fps, length = the main video.

### Approved test: reuse its code
`test-peel/index.html`, preview `test-peel-5s.mp4`, covering 16.9–21.9 s. Reuse:
- the navy stage with blue streaks;
- the layer peel (rotateX, scale, rounding, a blue edge);
- clip cards with rounded corners, a thin glowing blue edge and a soft shadow;
- the clip-to-clip crossfade (scale and blur);
- the chips placed beside the clip.

**Change from the test:**
- She is **not darkened**. After the peel she settles at full brightness in her panel (rule 2).
- The lockup moves to the bottom (rule 3).

## Hard rules (from the user)
1. **Never cut the presenter out** (no matting). Her real room is always visible. Nothing covers her face.
2. **Show both her and the clip together, most of the time,** like the ANC and airplane reels.
   - **The default for clip moments is the split:** the clip on top, her below, both at full brightness. Never dim or blur her while a clip plays.
   - A clip goes full-frame without her **only** where a split can't work: the 3:4 screen recording moments, and at most 2 short moments for a key shot.
3. **The Digiato lockup (logo + «دیجیاتو / رسانه نسل فردا») sits at the bottom of the frame in this reel, not the top.**
   - Centred, top about 1600 px (in the bottom band, above Instagram's heaviest UI), white text.
   - It stays the whole time. The logo is never changed.
4. **Images come from the clips.** Never cut images up or redraw them; use the exact clip moments in the table.
5. **The transitions are the heart of this reel:** clean and soft, always on a pause from the transcript, one family only (below). No flashes, glitches or hard cuts mid-word.
6. **Retention:** something changes every 2.5–3.5 s.
7. **Captions:**
   - word by word, white with a soft shadow, 64 px, one key word in a blue `#189FF4` pill, at most 2 lines;
   - on her full shot, at chest height (top about 1250);
   - in the split, on her panel, over her chest;
   - never over a clip, and never overlapping the lockup.
8. Persian on screen at 48 px or more. Brand names can stay Latin.

## Layouts
- **A, her full shot:** chips and logos around her head, never on her face.
- **C, split (the default for clips):**
  - **Top panel:** the 16:9 clip at 1080×608 (y about 120–728), rounded 34 px, with a thin glowing blue edge.
  - **Bottom panel:** her shot, **cropped** to her face and upper body (no matting, just a crop: about source y 180–1400, scaled to fill 1080 wide), a rounded panel about y 760–1560, full brightness.
  - The lockup sits under it at about 1600.
- **B, full-frame clip on the stage:** the navy stage with blue streaks.
  - 16:9 clips: a card about 1000×562, centred.
  - The 3:4 screen recording: a card about 760×1010, centred.
  - Use B only for the screen-recording moments and at most 2 key shots.

## Transitions (only these)
- **T1, A → C (the layer peel, signature):**
  1. Her full frame becomes a layer: a blue edge lights, the corners round, and it tilts back slightly (rotateX about 20°).
  2. It **settles into the bottom panel at full brightness**.
  3. The clip arrives on top as a new layer from above (tilted, blurred → flat and sharp).
  - 0.65–0.7 s, `power3.inOut`.
- **T2, C → A:** the reverse. The clip layer lifts away upward and fades with blur, and her panel grows back to full frame.
- **T3, clip → clip inside a panel:** a crossfade with a slight scale (1.04 → 1) and blur (6 → 0 px), 0.4 s.
- **T4, C → B → C, the screen-recording moments only:** her panel slides down and out, the card grows to the stage, then returns.

## Lines → layouts → clips (presenter times from the transcript; clip times are mm:ss in that clip)
| time | line | layout | clip / motion |
|---|---|---|---|
| 0.00–4.00 | نانو بنانا ۳ رسماً اومده مچ فتوشاپ رو بخوابونه | A | punch-in 1.08 → 1; the banana logo and the Ps logo arm-wrestle on glass chips beside her head; Ps tips over |
| 4.00–6.70 | بزرگ‌ترین مشکل عکس ساختن با هوش مصنوعی چیه؟ | A | a «؟» chip beside her head |
| 6.70–9.94 | هرچی می‌ساختی یه تصویر تخت و تک‌لایه بود | T1 → C | top: **demo2 00:38–00:41** (one flat product image); label «تخت و تک‌لایه» |
| 9.94–14.18 | یه ادیت ساده کل جزئیاتش رو به‌هم بریزه | C | T3 → **demo1 00:28–00:30** (the portrait that blurs away); label «جزئیات به‌هم می‌ریزه» |
| 14.18–17.70 | اما نانو بنانا ۳ دقیقاً دست گذاشته رو این نقطه ضعف | T2 → A | punch-in; the banana logo chip |
| 17.70–20.82 | الان دیگه عین فتوشاپ می‌تونی یه عکس رو به لایه‌های جدا… | T1 → C | top: **demo2 00:06.5–00:10.8**, timed so the watercolour **explodes into layers on «لایه‌های»** (as in the test) |
| 20.82–23.72 | …مثل پس‌زمینه، سوژه و نوشته‌ها تقسیم کنی | T4 → B | **screen.mp4 00:00–00:10 at 2×**: the hover selects «Airplane cabin interior» and «Man»; chips «پس‌زمینه» and «سوژه» beside the card on those words; then back to C with **demo2 00:12–00:14** (the «RUN WITH IT» text layer selected), chip «نوشته‌ها» |
| 23.80–28.42 | حتی قسمت‌هایی که پشت سوژه پنهان بودن رو بازسازی کرد | C | top: **demo1 00:23–00:25** (the empty wall gets a shelf); label «بازسازی» |
| 28.50–33.96 | خروجی SVG لایه‌باز با نوشته‌های قابل ویرایش هم می‌ده | C | top: **demo2 00:48–00:54** (the sketch A becomes a vector font with all its glyphs); chip «SVG لایه‌باز» |
| 34.06–40.02 | متن روی یه پوستر رو عوض کنی بدون اینکه کل تصویر رو از اول بسازی | C | top: **demo2 00:56–01:00** (the flag's text changes font), T3 → **demo2 01:05–01:10** (the can «MAKE» → «POP» → «Change the text on the can to Korean» → Korean); chip «متن قابل ویرایش» |
| 40.02–43.98 | پس‌زمینه شفاف و کنترل دقیق رنگ با کد HEX | C | top: **demo2 00:45–00:47** (the A cut out clean), T3 → **demo2 00:57–00:58** (the colour palette); chips «پس‌زمینه شفاف», «#HEX» |
| 43.98–49.78 | حفظ جزئیات کاراکترها با عکس‌های مرجع و آپ‌اسکیل تا 8K | C | top: **demo1 00:30–00:32** (the same portrait restyled), chip «کاراکتر ثابت»; T3 → **demo1 00:44–00:46** («Naria») with a slow zoom into the detail and a counter chip «تا 8K» |
| 49.78–58.10 | همه‌ی این قابلیت‌ها توی Gemini معمولی نیست، فعلاً محدود به Google Flow | T2 → A | chips «Gemini معمولی ✕» then «Google Flow ✓» beside her head |
| 58.10–63.40 | حتی آدمای عادی هم می‌تونن طراحی‌های خیلی حرفه‌ای انجام بدن | T4 → B → C | **screen.mp4**: the prompt typed (00:12–00:16), then a soft **before/after wipe slider** from the before frame (00:01) to the after frame (00:44, the blue ceiling, the same people); chip «فقط با یه جمله». **Never show 00:18–00:41** (the blurry wait). |
| 63.40–68.42 | به‌نظرت هوش مصنوعی می‌تونه جای فتوشاپ رو بگیره؟ کامنت کن | T2 → A | the Ps and banana logos face each other with a «؟»; a comment chip «نظرت رو کامنت کن 👇»; in the last 0.5 s return to frame 0's look for a seamless loop |

## Polish bar ("خیلی تمیز")
- **Glass chips:** made with a translucent navy `rgba(14,28,90,0.72)`, not `backdrop-filter` (it caused rectangles before); a white border at 0.45, radius 28–60, a soft shadow; Vazirmatn Black 52–64 px.
- **Entrances:** a blur-in (8–12 px) with a 16–40 px move, 0.4–0.7 s, `expo.out`. **Exits:** a blur-out, 0.25–0.35 s.
- **After landing:** everything breathes (clip cards scale 1 → 1.03, chips drift a few px).
- **Punch-ins on her shot:** scale 1.06–1.10, at most one per sentence, never during a transition.
- **Clip preparation:** cut each clip to its exact range with ffmpeg (`-an`, 30 fps, crf 16). Time each `<video>` with `data-start` and `data-duration`.
- **Check the layers:** at 1 fps, nothing overlaps or gets half-covered.

## Sound (in this build)
- **Voice:** her own, untouched, about −14 LUFS integrated.
- **Music:** original, with a form, not a loop. Modern, clean and creative (soft synth pads, a light pluck, about 95–105 BPM).
  - **Level:** about 20 dB under the voice (about −34 LUFS short-term), never above −30. No booms, risers or hard drums.
  - **Sections:**

| time | section |
|---|---|
| 0–6.7 | hook |
| 6.7–14.2 | problem (sparser) |
| 14.2–28.4 | solution, layers (lifts) |
| 28.4–49.8 | a feature run, light and lively |
| 49.8–58.1 | the caveat, quieter |
| 58.1–63.4 | warm payoff |
| 63.4–end | a question, ending so the loop to 0 s is smooth |

- **Sound effects:** at most about 12, soft. Peaks −26 to −22 dBFS, low-pass at about 9 kHz.
  - a soft swish on each layer peel and panel move (the same family each time);
  - a tiny glass tick on 3–4 chips;
  - a light "pop" when Ps tips over;
  - a soft shimmer as the layers explode.
- **Mix:** final −14 LUFS integrated, true peak −1 dBTP. Music and effects at least 18 dB under the voice wherever she speaks. Report the numbers and list 5 moments to check by ear.

## Before the full render
- Run `lint` and `check`.
- Take a snapshot at the middle of every scene and 5 frames around every transition.
- List every stretch over 3.5 s with no change, and fix it.
- Render once with `-w 2` to `renders/nano-v1.mp4`.
