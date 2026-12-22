# /reference-to-prompt

> Turn a reference video the user sends into one complete, ready-to-paste production prompt (Persian) for a NEW chat - the right installed skills in order, the measured look (LUT, palette, cut rhythm), a scene-by-scene scenario and a timed narration script - so the new chat renders a high-quality video. Use whenever the user drops a video file and asks for a prompt, a scenario, narration, "شبیه این", "پرامپت بده", or "with which skills can I make this".

Complete text of this skill: its SKILL.md, 0 more guide(s) and 0 code file(s). To install it with images and libraries: [reference-to-prompt.zip](https://mikaeelroghanian-spec.github.io/Prompt-generator/skills/reference-to-prompt.zip), unzip into the skills folder.

## SKILL.md

# Reference video -> production prompt

The user makes Persian short-form videos (mostly 9:16 reels) and renders them in a separate chat. This chat's job is to study a reference video and hand back ONE prompt that a new chat can execute end to end with the installed skills. Do not render the video here unless asked.

## 1. Analyze the reference (one command)

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File C:\claude\_tools\analyze-reference.ps1 -Video "<path>" -Name <short-english-name>
```

It writes `C:\claude\references\<name>\`: `info.txt` (duration, size, fps, loudness), `sheet_NN.jpg` (1 frame per second, 4x3 per sheet, left to right in time), `cuts.txt` (shot changes), `transcript.txt/.json` (narration with word timings, local Whisper; fix obvious Persian spelling slips when you quote it) and `stylepack\` (taste-distillation: `look.cube`, `grade.json` palette/contrast/saturation, `cadence.json`, `stills\`, `plates\`). Read `stylepack.txt` for the summary numbers. Never read a `.cube` file.

It also writes `dense_NN.jpg` (6 frames per second with timestamps, for studying motion and transitions) and `motion.txt` (motion energy and sharpness per 0.1 s: sharpness dropping mid-move = motion blur; transition peaks, holds and the median beat length). Use those numbers for timings and eases in the prompt.

Then LOOK at every contact sheet and note, per shot: what is on screen, framing, on-screen text and its style, motion and camera, transitions, effects, captions style, and how the speaker (if any) is composited.

## 2. Map what you saw to installed skills

Read `~/.claude/skills-atlas.md`. Pick ONE main engine and only the helpers each shot needs:

| Reference looks like | Main path |
|---|---|
| Person talking to camera + graphics/captions | editing pack: `/behind-the-person`, `/explainer`, `/split-screen`, `/ranking-list`, `/storytelling`, `/trial-reels`, `/orbit-reel`, `/picture-stack`, `/scene-switch`, `/shape-shift`, `/visual-notes`; else `/hyperframes` with `references/overlays.md` + `captions.md` |
| Pure motion graphics, infographics, numbers, charts | `/hyperframes` (types `data`, `explainer`, `launch`) + `/hyperframes-registry` blocks |
| Product launch / promo | `/product-launch-video` (-> hyperframes `types/launch.md`), `/apple-launch-film`, `/launch-video`, `/motion-effects` |
| App / website / UI walkthrough with silky continuous motion, blur transitions, morphs, typing, cards on a path | `/smooth-ui-promo` (learned style, exact timings and registry blocks) |
| A drawn/illustrated or 3D style (paper, ink, pixel, hologram, voxel, low-poly, Kurzgesagt...) | the matching style skill from the atlas `سبک‌های انیمیشن` / `سه‌بعدی و افکت` sections |
| Cut to music | `/music-to-video`, `/kinetic-reel`, `/music-and-mix` |

For each effect you saw, name the exact skill or HyperFrames registry block (search with `/hyperframes-registry`; e.g. `swiss-grid`, `hologram`, `exploded-stack`, `world-map`, `arc-motion-path`, `notification-stack`, `browser-device-stage`, `apple-money-count`). Prefer a registry block over hand-building. Always include `/short-form-video` rules for reels and finish with `/reel-export` or `/video-check`.

## 3. Write the content

- Topic: use the user's topic if given. If not, write an ORIGINAL script on the same subject: same structure and pacing, new wording. Never copy the reference's script word for word, its logos, faces or brand.
- Narration in natural spoken Persian (the user's register: casual, «می‌کنن» not «می‌کنند»), hook in the first 3 seconds, one idea per shot, sized to the reference's duration (~2.5 Persian words per second).
- Keep the reference's measured rhythm: number of shots and mean shot length from `cadence.json` / `cuts.txt`.

## 3b. Retention rule (always, every prompt)

The user's audience is Instagram: viewers stay for the picture, not the voice. In every prompt, write the scenario as beats of at most ~3 s, and give every beat a named CONTENT change: an element added, removed or transformed (object changes state, number counts, morph, reveal, new layer, new composition). A camera angle change or orbit on the same content does not count as a change. Keep it clean: one clear event at a time, never clutter. Add a QA line: "list every stretch over 3.5 s with no content change and fix it before rendering".

## 4. Deliver the prompt

Save it to `C:\claude\prompts\<name>.md` and also print it in ONE fenced code block so the user can copy it. Use exactly this structure (Persian text, English skill names and paths):

```
# پرامپت ساخت ویدیو: <title>

## خروجی
- فرمت: 9:16، 1080x1920، 30fps، مدت <N> ثانیه، فایل نهایی MP4 در <folder>
- زبان نریشن: فارسی | صدا: <user records voice / talking-head clip at <path> / TTS via media-use>

## اسکیل‌ها (به همین ترتیب لود کن)
1. /<main> - <role>
2. /<helper> - <role>
...

## سبک بصری (اندازه‌گیری‌شده از رفرنس)
- رنگ‌بندی: LUT در C:\claude\references\<name>\stylepack\look.cube -> با `media-use resolve --type lut --from` وارد پروژه کن، شدت <0.6-1.0>
- پالت: <hex list from grade.json> | کنتراست <n> | اشباع <n>
- تایپوگرافی: <font feel, weight, size, colours, box/badge style>
- حرکت: <easing feel, entrance types, camera moves>
- ریتم کات: <n> نما، میانگین <s> ثانیه
- اوورلی‌ها: <plates to use, screen blend> | گرین: <yes/no>

## سناریو صحنه‌به‌صحنه
| زمان | تصویر | متن روی صفحه | حرکت/ترنزیشن | اسکیل یا بلوک | SFX |
|---|---|---|---|---|---|
| 0.0-3.0 | ... | ... | ... | ... | ... |

## نریشن (با زمان‌بندی)
[0.0-3.0] ...
[3.0-6.5] ...

## صدا
- موزیک: <mood, bpm, from /media-use or /better-sfx>، داک زیر نریشن
- افکت‌ها: <whoosh/pop/tick at listed times via /better-sfx>
- بلندی نهایی: -14 LUFS

## کنترل کیفیت
- قبل از رندر: npx hyperframes check و snapshot --review، هر صحنه رو نگاه کن
- رندر با -w 2 (رم سیستم کمه)
- آخر: /video-check و /reel-export؛ متن‌ها در safe area ِ ۹:۱۶
- از رفرنس فقط حس و ساختار رو بگیر؛ متن، لوگو و چهره کپی نشه
```

After the block, in 2-4 short Persian lines: which skills you chose and why, and any file the user must provide (their talking-head clip, logo, voice). If the reference needs something not installed, say so and name the closest installed alternative.
