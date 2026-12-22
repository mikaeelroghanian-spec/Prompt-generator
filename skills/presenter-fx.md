# /presenter-fx

> Edit a talking-head (presenter) clip into a high-end Instagram reel in HyperFrames with 24 tested effects learned from five reference edits - matte flash-in, words on a 3D arc, a big word behind the head that dissolves into dust, two-voice word-by-word captions, neon word that lights the room, whip cuts, face-tracking HUD, counters, paper-cut silhouette with brush strokes, background swaps, outline with text along the body, typewriter + selection box, floating cards, light streaks, holographic bars, chrome-bar curtain, kinetic type card, iris, gold 3D flip, logo pop - plus the TECH DRIVE car templates (logo zoom-through, price gauge / before-after card, neon price chart). Use for /presenter-fx, «افکت مجری», «ادیت مجری مثل اون ویدیوها», TECH DRIVE presenter videos, or any presenter reel that should look like the reference edits.

Complete text of this skill: its SKILL.md, 2 more guide(s) and 14 code file(s). To install it with images and libraries: [presenter-fx.zip](https://mikaeelroghanian-spec.github.io/Prompt-generator/skills/presenter-fx.zip), unzip into the skills folder.

## SKILL.md

# presenter-fx

Everything here was rendered and checked on our own presenter (2026-12-15). The test reel is
`C:\claude\projects\presenter-fx-test` (60 s, every effect once; per-effect clips in `clips/`).
Start a new video by copying that project and replacing the sections.

## Files
- `runtime/fx.js` — the effects library. One function per effect, all on one paused GSAP timeline.
- `scripts/prep.py` — makes the matte (`pres_cut.webm`) and `assets/js/track.js` (head box, body box, body outline per frame).
- `template/index.html` — the scaffold: layers, fonts, headroom shift; sections go in the script.
- `references/effects.md` — every effect: which reference, at what time, what it looks like, the call.
- `templates/` — TECH DRIVE scenes: `sting/` (intro), `logo-zoom/` (presenter → into the logo → price scene with arc gauge + neon chart), `logo-zoom-b/` (before/after price card).

## Workflow
1. **Clip.** Cut the stretch you edit to `assets/video/pres.mp4` (1080x1920, 30 fps; `-an` when the voice is not wanted, otherwise keep it and put `data-has-audio="true"` on `#bg` only).
2. **Prep.** `C:\claude\_repos\claude-editing-skills\kit\.venv\Scripts\python.exe <skill>\scripts\prep.py <project>`
   (≈0.25 s per frame on this CPU: 60 s of video ≈ 8 min; run it in the background). It writes the matte and `track.js`.
3. **Words.** Transcribe with `C:\claude\_tools\local_whisper.py` (Persian), fix spelling, keep timings. Every caption word's `at` is its spoken start.
4. **Plan the beats.** One clear event at a time; something changes every 2.5-3.5 s (user rule), a transition only on a sentence end. Pick effects by what the sentence says (number → `behindHead`/`counter`; a list → `bigWords`; "look at" → `faceHUD`; a new topic → `whip` or `streak`).
5. **Build.** Copy `template/index.html` (or the test reel), copy `runtime/fx.js` to `assets/js/`, write the sections.
6. **Check.** `node <hyperframes>/scripts/plugin-cli.mjs lint`, then `snapshot --at …` at every effect's peak and read the frames. Fix, then render `-w 2 --video-bitrate 14M`.

## Rules (from the user)
- Never cut the presenter out of the shot, never cover the face, never darken the presenter for long (`#dim` only for a flash).
- Persian text ≥ 48 px, inside x 120-960, y 230-1450 on screen. Lockup/logo rules of the page apply.
- Captions in empty space or on the chest; on a light sweater use dark ink (`color: INK`), on dark backgrounds white.
- Text behind the head reads best 30-55 % covered. Persian digits are small dots for 0: never let the head hide a zero; give the shot headroom (`FX.init(tl,{shift:260})` moves the shot down 260 px and fills the top with a mirrored copy).
- Never animate letters of Persian words apart (they must stay joined): `flip3d` flips words for Persian, letters for Latin.
- Sound: the user often wants the presenter muted in tests; music and SFX come last (`sound-design`, `music-studio`).

## How the layers work
`#shift > #stage` holds everything that must stick to the person and move with punch-ins/whips:
`#mirror`, `#bg` (footage) → `#bgSwap` (replacement backgrounds) → `#behind` (behind the person) → `#cut` (matte) →
`#cutW/#cutW2/#cutK` (white / black matte copies for flashes and silhouettes) → `#tracked` (HUD, outline, front cards).
On screen above it: `#dim`, `#tint` (colour spill), `#topfade`, `#front` (captions), `#fx` (transitions), `#vig`.
Stage coordinates = the original frame; screen y = stage y + shift.
Matte copies used for a moment need their own timed `<video>` with `data-start`, `data-duration` and `data-media-start` equal to the moment (see the test reel: `#cutW2`, `#cutK` at 18 s).

## Effect calls (details and timings in references/effects.md)
```js
FX.init(tl, { shift: 260 });
FX.flashIn(0);
FX.arcWords(0.1, [{text:"قیمت‌ها",at:0.15},{text:"این هفته",at:0.5}], { out: 1.5 });
FX.behindHead(1.8, "۲۰۰", { out: 3.5 });                 // dissolve: false to fade instead
FX.caption(2.3, [{text:"میلیون",at:2.3},{text:"گران‌تر",at:2.9,v:"box"}], { y:1330, color:INK, out:4.2, guide:2.2 });
FX.neon(6.8, "ارزون", { y: 300, dur: 1.8 });
FX.whip(9.0, { scale: 1.35, back: 12.9 });
FX.bigWords([{text:"نه",at:9.4},{text:"فقط",at:9.75}], { y: 250, out: 12.6 });
FX.faceHUD(13.6, 3.2);  FX.counter(14.2, { to: 10, suffix: "×", x: 690, y: 560 });
FX.paperCut(18, 3.7, { title: ["ردیابی", "صورت من"] });
FX.streak(22.2);  FX.bgSwap(22.5, 2.3);  FX.bgSwap(24.9, 0.4, { css: "…", fade: 0.05 });
FX.outlineText(27, 4.3, "قیمت خودرو در یک سال دو برابر شد");
FX.typewriter(31.6, "کرولا کراس رسید به ۱۰ میلیارد", { select: "۱۰ میلیارد", out: 35.6 });
FX.cards(36.1, 2.9, [{x,y,w,h,src|html,front}]);
FX.holo(40.6, 2.3, { lines: [...] });  FX.chromeBars(44.3);
FX.kineticCard(44.75, 4.6, [{text,at,box,color}]);
FX.flip3d(49.6, "TECH DRIVE", { over: "فالو کن", arrow: {x,y}, out: 52.9 });
FX.iris(53);  FX.logoPop(54.3, { out: 56.6 });
FX.done();   // last: wires the per-frame updaters (tracking, particles, typewriters)
```

## Test reel map (presenter-fx-test, rendered 60 s in 8 m 54 s with -w 2; frames in references/test-reel-frames.jpg)
0.0 flash-in · 0.1 arc words · 1.8 «۲۰۰» behind head → 3.5 dust · 2.3 chest caption + box · 4.6 heavy + serif caption · 6.8 neon ·
9.0 whip in → bigWords → 12.9 whip out · 13.6 face HUD + 14.2 counter · 18.0 paper cut · 22.2 streak → 22.5 bg swap → 24.9 red flash ·
27.0 outline + text · 31.6 typewriter + selection · 33.6 caption in guide box · 36.1 cards · 40.6 holo bars · 44.3 chrome curtain ·
44.75 kinetic card · 49.6 gold flip + arrow · 53.0 iris · 54.3 logo pop · 56.8 word behind head (fade) · 59.4 streak.

## Bugs already fixed (do not reintroduce)
- An element whose tween uses `immediateRender:false` must start hidden in its own CSS (`opacity:0` or off-screen), or it shows from frame 0.
- Never name a font family with a CSS generic word (`Serif`, `Monospace`...): it silently falls back. Use `TDSerif`, `Mono`.
- Times New Roman's Persian glyphs are ~60 % size: the serif voice is scaled ×1.75 (`serifScale`).
- Latin text inside an RTL box reverses word/letter order: captions pick `direction` from the text; `flip3d` uses ltr for Latin.
- `#dim` sits inside the stage under the matte copies, or the white flash turns grey.
- The outline path goes bottom-left → up → over the head → down the right, so Persian along it stays upright; rows touching the frame edge are dropped.
- The typewriter stops rewriting its text once typed (otherwise the selected word loses its fill).
- During paperCut / bgSwap the top fade and vignette are switched off (they muddy light backgrounds).

## Known limits
- Head box and outline come from the matte, not a face model: good for a seated presenter facing the camera; hands raised over the head make the "head" wider for those frames.
- The outline has no holes (space between arm and body is filled).
- Serif voice uses Times New Roman Bold Italic (has Persian glyphs). Replace with the page font when the user gives it.
- Render cost: every timed `<video>` is decoded per frame; keep extra matte copies short.


---

## File: NOT-INCLUDED.md

# Files left out of the public copy

The skill's method and code are complete. Put your own file with the same name in the same place before you render an example that uses it.

- `presenter-fx/references/test-reel-frames.jpg`: frames of the presenter
- `presenter-fx/template/assets/fonts/Pelak-Medium.otf`: licensed font: install your own copy, or use Vazirmatn
- `presenter-fx/template/assets/fonts/PelakFA-Black.otf`: licensed font: install your own copy, or use Vazirmatn
- `presenter-fx/template/assets/fonts/PelakFA-Bold.otf`: licensed font: install your own copy, or use Vazirmatn
- `presenter-fx/template/assets/fonts/PelakFA-ExtraBold.otf`: licensed font: install your own copy, or use Vazirmatn
- `presenter-fx/template/assets/fonts/PelakFA-Medium.otf`: licensed font: install your own copy, or use Vazirmatn
- `presenter-fx/template/assets/fonts/PelakFA-Regular.otf`: licensed font: install your own copy, or use Vazirmatn
- `presenter-fx/template/assets/fonts/PelakFA-SemiBold.otf`: licensed font: install your own copy, or use Vazirmatn
- `presenter-fx/template/assets/fonts/consola.ttf`: Windows font: copy from C:\Windows\Fonts
- `presenter-fx/template/assets/fonts/times.ttf`: Windows font: copy from C:\Windows\Fonts
- `presenter-fx/template/assets/fonts/timesbi.ttf`: Windows font: copy from C:\Windows\Fonts
- `presenter-fx/templates/logo-zoom-b/assets/fonts/Pelak-Medium.otf`: licensed font: install your own copy, or use Vazirmatn
- `presenter-fx/templates/logo-zoom-b/assets/fonts/PelakFA-Black.otf`: licensed font: install your own copy, or use Vazirmatn
- `presenter-fx/templates/logo-zoom-b/assets/fonts/PelakFA-Bold.otf`: licensed font: install your own copy, or use Vazirmatn
- `presenter-fx/templates/logo-zoom-b/assets/fonts/PelakFA-ExtraBold.otf`: licensed font: install your own copy, or use Vazirmatn
- `presenter-fx/templates/logo-zoom-b/assets/fonts/PelakFA-Medium.otf`: licensed font: install your own copy, or use Vazirmatn
- `presenter-fx/templates/logo-zoom-b/assets/fonts/PelakFA-Regular.otf`: licensed font: install your own copy, or use Vazirmatn
- `presenter-fx/templates/logo-zoom-b/assets/fonts/PelakFA-SemiBold.otf`: licensed font: install your own copy, or use Vazirmatn
- `presenter-fx/templates/logo-zoom-b/assets/video/pres.mp4`: video (presenter footage, clips of others, or a large preview)
- `presenter-fx/templates/logo-zoom/assets/fonts/Pelak-Medium.otf`: licensed font: install your own copy, or use Vazirmatn
- `presenter-fx/templates/logo-zoom/assets/fonts/PelakFA-Black.otf`: licensed font: install your own copy, or use Vazirmatn
- `presenter-fx/templates/logo-zoom/assets/fonts/PelakFA-Bold.otf`: licensed font: install your own copy, or use Vazirmatn
- `presenter-fx/templates/logo-zoom/assets/fonts/PelakFA-ExtraBold.otf`: licensed font: install your own copy, or use Vazirmatn
- `presenter-fx/templates/logo-zoom/assets/fonts/PelakFA-Medium.otf`: licensed font: install your own copy, or use Vazirmatn
- `presenter-fx/templates/logo-zoom/assets/fonts/PelakFA-Regular.otf`: licensed font: install your own copy, or use Vazirmatn
- `presenter-fx/templates/logo-zoom/assets/fonts/PelakFA-SemiBold.otf`: licensed font: install your own copy, or use Vazirmatn
- `presenter-fx/templates/logo-zoom/assets/video/pres.mp4`: video (presenter footage, clips of others, or a large preview)


---

## File: references/effects.md

# Effect catalogue (what each reference does, and the fx.js call that makes it)

References (in `C:\claude\projects\techdrive\reference\`, frame analysis in `techdrive/REFERENCE-BREAKDOWN.md`):
- **1817191** talking head + kinetic captions (the main model for presenter edits)
- **1334810** UI demo with a presenter in a white studio
- **3044987** full-motion brand promo (red/black)
- **5748813** raw vs edited showcase on two phone cards
- **6011943** composed frame: title + app window + counter

Measured motion language, shared by all five:
- Something new every 0.5-1.5 s; a big event every 2-3 s.
- Entrances 0.25-0.35 s `expo.out` from blur 12-16 px and scale 1.25-1.7. Exits 0.25-0.3 s `power2/3.in` with blur.
- Transitions are 3-8 frames (0.1-0.3 s).
- Two type voices: a heavy sans and an elegant serif/italic for the emphasised word.
- The person is matted in almost every effect (text behind, background swaps, silhouettes, outlines).

| # | Effect | Reference (time) | What you see | Call |
|---|---|---|---|---|
| 1 | Matte flash-in | 1817191 @0.0 | The person appears as a white glowing silhouette for 2 frames, then melts into the footage; the shot settles from 1.06 | `FX.flashIn(t)` (needs `#cutW`) |
| 2 | Arc words | 1817191 @0.5 | Words fly in one by one on a 3D arc above the head from blur, scale 1.7; older words shrink; all leave outward with blur | `FX.arcWords(t, [{text,at}], {out})` |
| 3 | Big word behind the head | 1817191 @1.6, @5.3; 5748813 "9/10" | A huge word/number lands behind the head (hair in front), 30-55 % covered, with a punch-in | `FX.behindHead(t, text, {out})` |
| 4 | Particle dissolve | 1817191 @3.9, @10.9 | The word blows away as dust from the reading side | `FX.behindHead(..., {out, dissolve:true})` (default) |
| 5 | Word-by-word caption, two voices | 1817191 throughout | Heavy words + one serif/italic word; key word in a box | `FX.caption(t, [{text,at,v}], {y,color,out})`, `v: serif / box / hot / accent` |
| 6 | Dashed guide box | 1817191 @21.3 | A dashed rectangle draws around the caption | `FX.caption(..., {guide: t, guideH})` |
| 7 | Neon word that lights the room | 1817191 @7.2 | Neon word flickers through yellow → red → blue and tints the whole room each time | `FX.neon(t, text, {y, dur, colors})` |
| 8 | Whip cut to a new framing | 1817191 @4.6 | Horizontal motion blur, the shot lands closer; whip back later | `FX.whip(t, {scale, back})` |
| 9 | One huge word per beat | 1334810 @4.0 | One white word at the top, replaced on every beat | `FX.bigWords([{text,at}], {y,out})` |
| 10 | Face-tracking HUD | 1817191 @16.3 | Corner brackets + eye marks follow the face, mono readout "FACE 0.93 / X Y" updates | `FX.faceHUD(t, dur)` |
| 11 | Counter beside the face | 1817191 @17 "10x", 6011943 3→6 | A big number counts up next to the face | `FX.counter(t, {from,to,suffix,x,y})` |
| 12 | Paper cut | 1817191 @1.5, @16.5 | Matte flashes white, cut to a black silhouette on cream paper, a brown brush stroke draws behind AND in front, a serif title types with a gold caret | `FX.paperCut(t, dur, {title:[small, big]})` (needs `#cutW2`, `#cutK`) |
| 13 | Background swap | 1817191 @26.3, @28.3 | The room is replaced behind the person; a 2-frame flash to another background on a word | `FX.bgSwap(t, dur, {css or src})` |
| 14 | Outline + text along the body | 1817191 @22.5 | Marching dashed outline around the person, a sentence runs along it | `FX.outlineText(t, dur, text)` |
| 15 | Typewriter + selection box | 1334810 @0.3, @10 | Letters type with a caret; a Figma-style box with handles selects a word, which fills with colour | `FX.typewriter(t, text, {select})` |
| 16 | Floating cards | 1334810 @0.4 | A cluster of cards pops in (stagger 0.1 s, blur, back.out) behind and in front of the person, drifts, flies off blurred | `FX.cards(t, dur, items)` |
| 17 | Light-streak transition | 1817191 @20.0 | White/teal streaks cross the frame with a flash | `FX.streak(t)` |
| 18 | Holographic UI bars | 1334810 @8.4 | Glassy cyan bars with mono text sweep across in front of the person, with a scan line | `FX.holo(t, dur, {lines})` |
| 19 | Chrome-bar curtain | 3044987 @12.3 | Vertical chrome bars drop from the top (centre first), cover, then fall away | `FX.chromeBars(t)` |
| 20 | Kinetic type card | 3044987 @6.3 | Grey-white page, words type on tilted −8°, a black box on one word, red word, the camera drifts up; a capsule lens closes it | `FX.kineticCard(t, dur, lines)` |
| 21 | Iris close / open | 1817191 @30.0 | A circle closes on the face to black, then opens | `FX.iris(t)` |
| 22 | 3D gold flip + arrow | 1817191 @30.6 | Gold letters flip in one by one, a small word above, a hand-drawn arrow | `FX.flip3d(t, text, {over, arrow})` |
| 23 | Logo pop | 1334810 @3.4 | The logo lands huge and spins down into the lockup, the wordmark wipes in | `FX.logoPop(t)` |
| 24 | Punch-in | all | The shot pushes in 4-5 % on an emphasis | `FX.punch(t)` |

Not in fx.js (use the TECH DRIVE templates or the registry):
- 3D phone fly-through (3044987 @0): registry `parallax-device-dive`, or `app-preview-craft`.
- 3D logo chip with orbiting letters (3044987 @3.5): `video-3d-studio`.
- Drip/melting letters (3044987 @11.7): not built.
- Raw-vs-edited phone cards (5748813): a layout, build with two `<video>` cards.
- Composed frame with title + app window (6011943): a layout.
- Logo zoom-through into a scene, price card, gauge, neon chart: `templates/` in this skill.


---

## File: runtime/fx.js

```js
/* presenter-fx runtime: effects for talking-head reels in HyperFrames (1080x1920), learned from 5 reference edits.
   Needs: gsap, window.TRACK (scripts/prep.py), and the scaffold DOM of template/index.html.
   Every effect adds its own elements and tweens to the ONE paused timeline at an absolute time t (seconds).
   Coordinates: "stage" = the original footage frame (1080x1920); the whole shot sits FX.shift px lower on screen
   (headroom). Things that must stick to the person (behind-head words, HUD, outline) live in the stage;
   captions and transitions live on screen.  Deterministic: no Math.random, no timers. */
(function () {
  const FX = {};
  const NS = "http://www.w3.org/2000/svg";
  const $ = s => document.querySelector(s);
  const el = (tag, attrs = {}, parent) => {
    const e = tag.startsWith("svg:") ? document.createElementNS(NS, tag.slice(4)) : document.createElement(tag);
    for (const [k, v] of Object.entries(attrs)) {
      if (k === "style") e.style.cssText = v; else if (k === "text") e.textContent = v; else if (k === "html") e.innerHTML = v;
      else e.setAttribute(k, v);
    }
    if (parent) (typeof parent === "string" ? $(parent) : parent).appendChild(e);
    return e;
  };
  const rng = seed => () => { seed = (seed * 1664525 + 1013904223) >>> 0; return seed / 4294967296; };
  const fa = n => String(Math.round(n)).replace(/\B(?=(\d{3})+(?!\d))/g, "٬").replace(/\d/g, d => "۰۱۲۳۴۵۶۷۸۹"[d]);
  FX.fa = fa; FX.el = el; FX.rng = rng;
  const updaters = [];
  let tl, uid = 0;
  const id = p => `${p}${++uid}`;

  /* ---------------- set-up ---------------- */
  FX.init = (timeline, o = {}) => {
    tl = timeline;
    FX.shift = o.shift ?? 260;        // headroom: footage moved down this many px
    FX.offset = o.trackOffset ?? 0;   // seconds into the source clip where TRACK frame 0 is
    FX.font = Object.assign({ heavy: "PBlack", bold: "PXBold", med: "PMed", serif: "TDSerif", mono: "Mono" }, o.font || {});
    FX.color = Object.assign({ accent: "#39d0c3", hot: "#ff2a3a", ink: "#0c2325", gold: "#f5c542" }, o.color || {});
    return FX;
  };
  FX.done = () => {
    const run = () => { const t = tl.time(); for (const f of updaters) f(t); };
    tl.eventCallback("onUpdate", run); run();
  };
  const T = window.TRACK;
  const frame = t => Math.max(0, Math.min(T.n - 1, Math.round((t + FX.offset) * T.fps)));
  /* head box in stage px at time t: {cx, top, w, h, cy} (cy ~ eyes) */
  FX.head = t => { const [cx, top, w] = T.head[frame(t)]; return { cx, top, w, h: w * 1.3, cy: top + w * 0.55 }; };
  FX.body = t => { const [x0, y0, x1, y1] = T.body[frame(t)]; return { x0, y0, x1, y1 }; };
  /* closed outline of the person (stage px) at time t, smoothed, as an SVG path */
  FX.outlinePath = (t, pad = 0) => {
    const f = frame(t), L = T.L[f], R = T.R[f], rows = T.rows, left = [], right = [];
    for (let i = 0; i < rows.length; i++) { if (L[i] < 0) continue; if (L[i] <= 6 || R[i] >= T.w - 6) break; left.push([L[i] - pad, rows[i]]); right.push([R[i] + pad, rows[i]]); }
    if (left.length < 3) return "";
    const topY = left[0][1] - pad, midX = (left[0][0] + right[0][0]) / 2;
    const pts = left.slice().reverse().concat([[midX, topY]], right);       // bottom-left → up → over the head → down the right
    let d = `M${pts[0][0].toFixed(1)} ${pts[0][1].toFixed(1)}`;
    for (let i = 0; i < pts.length - 1; i++) {
      const p0 = pts[Math.max(0, i - 1)], p1 = pts[i], p2 = pts[i + 1], p3 = pts[Math.min(pts.length - 1, i + 2)];
      d += ` C${(p1[0] + (p2[0] - p0[0]) / 6).toFixed(1)} ${(p1[1] + (p2[1] - p0[1]) / 6).toFixed(1)} ${(p2[0] - (p3[0] - p1[0]) / 6).toFixed(1)} ${(p2[1] - (p3[1] - p1[1]) / 6).toFixed(1)} ${p2[0].toFixed(1)} ${p2[1].toFixed(1)}`;
    }
    return d;
  };
  /* ---------------- A. matte flash-in: the person appears as a white glowing silhouette ---------------- */
  FX.flashIn = (t, o = {}) => {
    const w = o.white || "#cutW";
    tl.fromTo("#dim", { opacity: 0.6 }, { opacity: 0, duration: 0.35, ease: "power2.out", immediateRender: false }, t);
    tl.fromTo(w, { opacity: 1 }, { opacity: 0, duration: 0.28, ease: "power2.in", immediateRender: false }, t + 0.06);
    tl.fromTo("#stage", { scale: 1.06 }, { scale: 1, duration: 0.5, ease: "expo.out", immediateRender: false }, t);
  };

  /* ---------------- punch-in / out on the shot (all stage layers move together) ---------------- */
  FX.punch = (t, scale = 1.045, hold = 1.2) => {
    tl.to("#stage", { scale, duration: 0.45, ease: "expo.out" }, t);
    if (hold) tl.to("#stage", { scale: 1, duration: hold, ease: "sine.inOut" }, t + 0.5);
  };

  /* ---------------- B. words fly in on a 3D arc above the head (behind the hair) ---------------- */
  FX.arcWords = (t, words, o = {}) => {
    const h = FX.head(t + 0.5), r = o.radius ?? 400, cy = h.top + (o.lift ?? 250), out = o.out ?? (words.at(-1).at + 1);
    const wrap = el("div", { style: "position:absolute;inset:0;perspective:900px" }, o.layer || "#behind");
    const n = words.length, spread = o.spread ?? 84;
    words.forEach((w, i) => {
      const a = (n === 1 ? 0 : (spread / 2 - (spread * i) / (n - 1))) * Math.PI / 180;   // first word on the right (Persian)
      const x = h.cx + r * Math.sin(a), y = cy - r * Math.cos(a);
      const d = el("div", { text: w.text, style: `position:absolute;left:${x - 300}px;top:${y - 60}px;width:600px;text-align:center;direction:rtl;white-space:nowrap;
        font-family:${FX.font.bold};font-size:${o.size ?? 74}px;color:#fff;text-shadow:0 0 22px rgba(0,0,0,.45),0 0 40px rgba(57,208,195,.45);transform-style:preserve-3d` }, wrap);
      const ry = -a * 180 / Math.PI;
      tl.fromTo(d, { opacity: 0, scale: 1.7, rotationY: ry * 1.6, rotation: ry * 0.5, z: 220, filter: "blur(16px)" },
        { opacity: 1, scale: 1, rotationY: ry * 0.35, rotation: ry * 0.5, z: 0, filter: "blur(0px)", duration: 0.34, ease: "expo.out" }, w.at);
      words.slice(i + 1).forEach(nw => tl.to(d, { scale: "-=0.08", opacity: "-=0.12", duration: 0.3, ease: "power2.out" }, nw.at));
      tl.to(d, { x: Math.sin(a) * 160, y: -110, scale: 0.4, opacity: 0, filter: "blur(14px)", duration: 0.28, ease: "power3.in" }, out + i * 0.04);
    });
  };

  /* ---------------- C + E. a big word behind the head; optional particle dissolve ---------------- */
  FX.behindHead = (t, text, o = {}) => {
    const h = FX.head(t + 0.3), size = o.size ?? 480, x = o.x ?? 540, base = o.baseline ?? (h.top + size * 0.32);
    const cv = el("canvas", { width: 1080, height: 1920, style: `position:absolute;left:0;top:${-FX.shift}px;width:1080px;height:1920px;transform-origin:${x}px ${base + FX.shift - size * 0.3}px` }, o.layer || "#behind");
    const ctx = cv.getContext("2d"), font = `${size}px "${o.font || FX.font.heavy}"`, Y = base + FX.shift;
    const paint = c => {
      c.font = font; c.direction = "rtl"; c.textAlign = "center"; c.textBaseline = "alphabetic";
      const g = c.createLinearGradient(0, Y - size * 0.8, 0, Y); g.addColorStop(0, "#ffffff"); g.addColorStop(0.6, "#eafffd"); g.addColorStop(1, o.tint || "#7fe3d8");
      c.fillStyle = o.color || g; c.fillText(text, x, Y);
    };
    let parts = null; const st = { p: 0, on: 0 };
    const sample = () => {
      if (parts) return parts; if (!document.fonts.check(font)) return null;
      const off = el("canvas", { width: 1080, height: 1920 }), oc = off.getContext("2d"); paint(oc);
      const y0 = Math.max(0, Y - size), H = Math.min(1920 - y0, size * 1.3), d = oc.getImageData(0, y0, 1080, H).data, r = rng(7), L = [];
      for (let y = 0; y < H; y += 3) for (let xx = 0; xx < 1080; xx += 3) {
        const i = (y * 1080 + xx) * 4; if (d[i + 3] < 120) continue;
        L.push({ x: xx, y: y + y0, c: `rgb(${d[i]},${d[i + 1]},${d[i + 2]})`, delay: (1 - xx / 1080) * 0.45 + r() * 0.12,
          vx: -60 - r() * 280, vy: -90 - r() * 280, sw: 20 + r() * 50, ph: r() * 6.28, s: 2.2 + r() * 2.4 });
      }
      return (parts = L);
    };
    const draw = () => {
      ctx.clearRect(0, 0, 1080, 1920); if (!st.on) return;
      if (st.p <= 0) { paint(ctx); return; }
      const ps = sample(); if (!ps) return;
      for (const q of ps) {
        const e = Math.min(1, Math.max(0, (st.p - q.delay) / 0.5)); if (e >= 1) continue;
        const k = e * e; ctx.globalAlpha = (1 - e) * (e > 0 ? 0.9 : 1); ctx.fillStyle = q.c; const s = q.s * (1 + e * 1.8);
        ctx.fillRect(q.x + q.vx * k + Math.sin(q.ph + e * 5) * q.sw * e, q.y + q.vy * k, s, s);
      }
      ctx.globalAlpha = 1;
    };
    updaters.push(draw);
    tl.set(st, { on: 1 }, t);
    tl.fromTo(cv, { opacity: 0, scale: 1.45, filter: "blur(24px)" }, { opacity: 1, scale: 1, filter: `blur(0px) drop-shadow(0 0 34px ${o.glow || "rgba(57,208,195,.6)"})`, duration: 0.42, ease: "expo.out", immediateRender: false }, t);
    if (o.punch !== false) FX.punch(t, 1.045, 1.2);
    if (o.out != null) {
      if (o.dissolve === false) tl.to(cv, { opacity: 0, filter: "blur(20px)", duration: 0.3 }, o.out);
      else tl.fromTo(st, { p: 0 }, { p: 1, duration: 0.85, ease: "none", immediateRender: false }, o.out);
      tl.set(st, { on: 0 }, o.out + (o.dissolve === false ? 0.3 : 0.9));
    }
  };

  /* ---------------- D. word-by-word caption: two voices (heavy / serif), accent box, optional guide box ---------------- */
  /* words: [{text, at, v:'heavy'|'serif'|'box'|'accent', br:true}] ; o: {y (screen px), out, color, size} */
  FX.caption = (t, words, o = {}) => {
    const box = el("div", { style: `position:absolute;left:${o.left ?? 120}px;width:${o.width ?? 840}px;top:${o.y ?? 1180}px;direction:${o.dir || (/[؀-ۿ]/.test(words.map(w => w.text).join("")) ? "rtl" : "ltr")};text-align:center;line-height:1.25` }, o.layer || "#front");
    const col = o.color ?? "#fff", sh = o.shadow ?? (col === "#fff" ? "0 4px 30px rgba(0,0,0,.6)" : "none");
    let line = el("div", {}, box);
    words.forEach(w => {
      if (w.br) line = el("div", {}, box);
      let css = `display:inline-block;margin:0 12px;font-family:${FX.font.heavy};font-size:${o.size ?? 100}px;color:${col};text-shadow:${sh}`;
      if (w.v === "serif") css = `display:inline-block;margin:0 12px;font-family:${FX.font.serif};font-size:${(o.size ?? 100) * (o.serifScale ?? 1.75)}px;line-height:0.8;vertical-align:-0.05em;color:${col};text-shadow:${sh}`;
      if (w.v === "accent") css += `;color:${FX.color.accent};text-shadow:0 0 26px rgba(57,208,195,.85)`;
      if (w.v === "box") css += `;margin:0 18px;color:#03181a;background:${FX.color.accent};padding:0 30px 10px;border-radius:18px;box-shadow:0 10px 40px rgba(57,208,195,.55);text-shadow:none`;
      if (w.v === "hot") css += `;margin:0 18px;color:#fff;background:${FX.color.hot};padding:0 30px 10px;border-radius:18px;box-shadow:0 10px 40px rgba(255,42,58,.55);text-shadow:none`;
      const s = el("span", { text: w.text, style: css }, line);
      tl.fromTo(s, { opacity: 0, y: 40, scale: w.v ? 1.5 : 1.25, filter: "blur(12px)" }, { opacity: 1, y: 0, scale: 1, filter: "blur(0px)", duration: 0.3, ease: "expo.out" }, w.at);
    });
    if (o.guide) {    // dashed guide box drawn around the caption (1817191 @21.3)
      const g = el("svg:svg", { style: "position:absolute;left:-30px;top:-20px;overflow:visible", width: (o.width ?? 840) + 60, height: 10 }, box);
      tl.call(() => {}, null, t);   // placeholder to keep order
      const r = el("svg:rect", { x: 0, y: 0, width: (o.width ?? 840) + 60, height: o.guideH ?? 300, rx: 6, fill: "none", stroke: "rgba(255,255,255,.85)", "stroke-width": 3, "stroke-dasharray": "10 10" }, g);
      g.setAttribute("height", (o.guideH ?? 300) + 4);
      const P = 2 * ((o.width ?? 840) + 60 + (o.guideH ?? 300));
      tl.call(() => { const hh = o.guideH ?? box.offsetHeight + 40; r.setAttribute("height", hh); g.setAttribute("height", hh + 4); }, null, o.guide);
      tl.fromTo(r, { strokeDashoffset: 3000, "stroke-dasharray": `10 10` }, { strokeDashoffset: 0, duration: 0.6, ease: "power2.out" }, o.guide);
      tl.fromTo(g, { opacity: 0 }, { opacity: 1, duration: 0.15 }, o.guide);
    }
    if (o.out != null) tl.to(box.querySelectorAll("span"), { opacity: 0, y: -20, filter: "blur(14px)", duration: 0.26, stagger: 0.04, ease: "power2.in" }, o.out);
    if (o.out != null && o.guide) tl.to(box.querySelector("svg"), { opacity: 0, duration: 0.2 }, o.out);
    return box;
  };

  /* ---------------- neon word that lights the room, colours cycle (1817191 @7.2) ---------------- */
  FX.neon = (t, text, o = {}) => {
    const cols = o.colors || ["#ffd36b", "#ff3b5c", "#6fa8ff"], dur = o.dur ?? 1.6;
    const d = el("div", { text, style: `position:absolute;left:0;width:1080px;top:${o.y ?? 1180}px;text-align:center;direction:rtl;font-family:${FX.font.bold};font-size:${o.size ?? 120}px;color:#fff;opacity:0` }, o.layer || "#front");
    const step = dur / cols.length;
    tl.set("#tint", { opacity: 0 }, t);
    cols.forEach((c, i) => {
      const at = t + i * step;
      tl.set(d, { color: "#ffffff", textShadow: `0 0 10px #fff, 0 0 30px ${c}, 0 0 70px ${c}, 0 0 120px ${c}`, opacity: 1 }, at);
      tl.set(d, { color: c }, at + 0.06);
      tl.set(d, { opacity: 0.35 }, at + 0.09); tl.set(d, { opacity: 1 }, at + 0.13);          // flicker
      tl.set("#tint", { backgroundColor: c }, at);
      tl.fromTo("#tint", { opacity: 0.38 }, { opacity: 0.22, duration: step, ease: "sine.out", immediateRender: false }, at);
    });
    tl.to([d, "#tint"], { opacity: 0, duration: 0.3 }, t + dur);
  };

  /* ---------------- whip: directional blur cut to a new framing (1817191 @4.6) ---------------- */
  FX.whip = (t, o = {}) => {
    const f = $("#whipBlur feGaussianBlur"), dir = o.dir ?? 1, st = { b: 0 };
    tl.set("#stage", { filter: "url(#whipBlur)" }, t);
    tl.fromTo(st, { b: 0 }, { b: 90, duration: 0.12, ease: "power2.in", onUpdate: () => f.setAttribute("stdDeviation", `${st.b} 0`), immediateRender: false }, t);
    tl.to("#stage", { x: -dir * 260, duration: 0.12, ease: "power2.in" }, t);
    tl.set("#stage", { x: dir * 260, scale: o.scale ?? 1.3, transformOrigin: o.origin ?? "540px 620px" }, t + 0.12);
    tl.to(st, { b: 0, duration: 0.18, ease: "power2.out", onUpdate: () => f.setAttribute("stdDeviation", `${st.b} 0`) }, t + 0.12);
    tl.to("#stage", { x: 0, duration: 0.18, ease: "power2.out" }, t + 0.12);
    tl.set("#stage", { filter: "none" }, t + 0.31);
    if (o.back != null) {   // whip back to the wide framing
      tl.set("#stage", { filter: "url(#whipBlur)" }, o.back);
      tl.to(st, { b: 90, duration: 0.12, ease: "power2.in", onUpdate: () => f.setAttribute("stdDeviation", `${st.b} 0`) }, o.back);
      tl.to("#stage", { x: dir * 260, duration: 0.12, ease: "power2.in" }, o.back);
      tl.set("#stage", { x: -dir * 260, scale: 1 }, o.back + 0.12);
      tl.to(st, { b: 0, duration: 0.18, ease: "power2.out", onUpdate: () => f.setAttribute("stdDeviation", `${st.b} 0`) }, o.back + 0.12);
      tl.to("#stage", { x: 0, duration: 0.18, ease: "power2.out" }, o.back + 0.12);
      tl.set("#stage", { filter: "none", transformOrigin: "540px 700px" }, o.back + 0.31);
    }
  };

  /* ---------------- one huge word per beat, top of frame (1334810 @4.0) ---------------- */
  FX.bigWords = (words, o = {}) => {
    words.forEach((w, i) => {
      const d = el("div", { text: w.text, style: `position:absolute;left:0;width:1080px;top:${o.y ?? 250}px;text-align:center;direction:rtl;font-family:${FX.font.heavy};font-size:${o.size ?? 150}px;color:#fff;text-shadow:0 6px 40px rgba(0,0,0,.5);opacity:0` }, o.layer || "#front");
      const end = words[i + 1] ? words[i + 1].at : (o.out ?? w.at + 0.6);
      tl.fromTo(d, { opacity: 0, scale: 1.25, filter: "blur(8px)" }, { opacity: 1, scale: 1, filter: "blur(0px)", duration: 0.12, ease: "power3.out", immediateRender: false }, w.at);
      tl.set(d, { opacity: 0 }, end);
    });
  };

  /* ---------------- face-tracking HUD: corner brackets, eye marks, live readout (1817191 @16.3) ---------------- */
  FX.faceHUD = (t, dur, o = {}) => {
    const col = o.color || FX.color.gold, g = el("svg:svg", { style: "position:absolute;left:0;top:0;width:1080px;height:1920px;overflow:visible;opacity:0" }, "#tracked");
    const br = el("svg:path", { fill: "none", stroke: col, "stroke-width": 6, "stroke-linecap": "square" }, g);
    const eyes = el("svg:path", { fill: "none", stroke: col, "stroke-width": 4 }, g);
    const txt = el("svg:text", { fill: "#fff", "font-size": 26, "font-family": FX.font.mono, "text-anchor": "end", style: "letter-spacing:1px" }, g);
    const l1 = el("svg:tspan", {}, txt), l2 = el("svg:tspan", {}, txt);
    const r = rng(3); const jitter = Array.from({ length: 400 }, () => r());
    updaters.push(tt => {
      if (tt < t || tt > t + dur) return;
      const h = FX.head(tt), w = h.w * 0.78, x0 = h.cx - w / 2, y0 = h.top + h.w * 0.32, hh = w * 1.05, c = 42;
      br.setAttribute("d", `M${x0} ${y0 + c}V${y0}H${x0 + c} M${x0 + w - c} ${y0}H${x0 + w}V${y0 + c} M${x0 + w} ${y0 + hh - c}V${y0 + hh}H${x0 + w - c} M${x0 + c} ${y0 + hh}H${x0}V${y0 + hh - c}`);
      const ey = y0 + hh * 0.42, e1 = h.cx - w * 0.2, e2 = h.cx + w * 0.2, s = 12;
      eyes.setAttribute("d", `M${e1 - s} ${ey}H${e1 + s}M${e1} ${ey - s}V${ey + s}M${e2 - s} ${ey}H${e2 + s}M${e2} ${ey - s}V${ey + s}`);
      const f = frame(tt) % 400;
      l1.setAttribute("x", x0 - 18); l1.setAttribute("y", y0 + 30); l1.textContent = `FACE 0.${(920 + Math.floor(jitter[f] * 15))}`;
      l2.setAttribute("x", x0 - 18); l2.setAttribute("y", y0 + 62); l2.textContent = `X ${String(Math.round(h.cx)).padStart(4, "0")}  Y ${String(Math.round(y0)).padStart(4, "0")}`;
    });
    tl.fromTo(g, { opacity: 0 }, { opacity: 1, duration: 0.05 }, t);
    tl.fromTo(br, { scale: 1.5, transformOrigin: "50% 50%" }, { scale: 1, duration: 0.25, ease: "back.out(2)", immediateRender: false }, t);
    tl.set(g, { opacity: 0 }, t + dur);
  };

  /* ---------------- big counter beside the face (1817191 @17 "10x", 6011943 counting) ---------------- */
  FX.counter = (t, o = {}) => {
    const st = { v: o.from ?? 0 };
    const d = el("div", { style: `position:absolute;left:${o.x ?? 120}px;top:${o.y ?? 300}px;width:${o.w ?? 400}px;text-align:${o.align ?? "center"};font-family:${o.font || FX.font.heavy};font-size:${o.size ?? 200}px;color:${o.color || FX.color.gold};direction:ltr;text-shadow:0 0 30px ${o.glow || "rgba(245,197,66,.5)"};opacity:0` }, o.layer || "#front");
    const put = () => { d.textContent = (o.persian === false ? String(Math.round(st.v)) : fa(st.v)) + (o.suffix || ""); };
    tl.fromTo(d, { opacity: 0, scale: 1.4, filter: "blur(12px)" }, { opacity: 1, scale: 1, filter: "blur(0px)", duration: 0.3, ease: "expo.out", immediateRender: false }, t);
    tl.fromTo(st, { v: o.from ?? 0 }, { v: o.to ?? 10, duration: o.dur ?? 0.8, ease: "power3.out", onUpdate: put, immediateRender: false }, t);
    if (o.out != null) tl.to(d, { opacity: 0, filter: "blur(14px)", y: -30, duration: 0.3 }, o.out);
    put(); return d;
  };

  /* ---------------- paper cut: matte flashes white, then a black silhouette on cream paper,
                      a brush stroke draws behind AND in front of him, a serif title types on (1817191 @1.5, @16.5) ---------------- */
  FX.paperCut = (t, dur, o = {}) => {
    const paper = el("div", { style: `position:absolute;left:0;top:${-FX.shift - 20}px;width:1080px;height:${1920 + FX.shift + 40}px;opacity:0;
      background:radial-gradient(ellipse 80% 60% at 50% 40%, #f6f1e7 0%, #ebe4d6 100%)` }, "#bgSwap");
    const mk = layer => el("svg:svg", { style: `position:absolute;left:0;top:${-FX.shift}px;width:1080px;height:1920px;overflow:visible`, viewBox: "0 0 1080 1920" }, layer);
    const back = mk("#behind"), front = mk("#tracked");
    const grad = (svg, gid) => { const d = el("svg:defs", {}, svg), lg = el("svg:linearGradient", { id: gid, x1: 0, y1: 0, x2: 1, y2: 1 }, d);
      el("svg:stop", { offset: 0, "stop-color": o.c1 || "#7a4a24" }, lg); el("svg:stop", { offset: 0.5, "stop-color": o.c2 || "#b9824c" }, lg); el("svg:stop", { offset: 1, "stop-color": o.c1 || "#7a4a24" }, lg); };
    grad(back, "pcG1"); grad(front, "pcG2");
    const sy = FX.shift;
    const p1 = el("svg:path", { d: o.pathBack || `M-60 ${520 + sy} C 260 ${300 + sy}, 760 ${380 + sy}, 1140 ${180 + sy}`, fill: "none", stroke: "url(#pcG1)", "stroke-width": 46, "stroke-linecap": "round" }, back);
    const p2 = el("svg:path", { d: o.pathFront || `M1140 ${1380 + sy} C 820 ${1180 + sy}, 360 ${1500 + sy}, -60 ${1240 + sy}`, fill: "none", stroke: "url(#pcG2)", "stroke-width": 46, "stroke-linecap": "round" }, front);
    [p1, p2].forEach(p => { const L = p.getTotalLength(); p.style.strokeDasharray = L; p.style.strokeDashoffset = L; p._L = L; });
    tl.fromTo(o.white || "#cutW2", { opacity: 1 }, { opacity: 0, duration: 0.07, immediateRender: false }, t);
    tl.set(paper, { opacity: 1 }, t + 0.07); tl.set(o.black || "#cutK", { opacity: 1 }, t + 0.07); tl.set(["#topfade", "#vig"], { opacity: 0 }, t + 0.07); tl.set(["#topfade", "#vig"], { opacity: 1 }, t + dur);
    tl.to(p1, { strokeDashoffset: 0, duration: 0.7, ease: "power2.inOut" }, t + 0.15);
    tl.to(p2, { strokeDashoffset: 0, duration: 0.7, ease: "power2.inOut" }, t + 0.45);
    if (o.title) {   // serif title that types on with a caret
      const box = el("div", { style: `position:absolute;left:120px;width:840px;top:${o.titleY ?? 300}px;direction:rtl;text-align:center;color:#1b1410` }, "#front");
      const a = el("div", { style: `font-family:${FX.font.serif};font-size:${o.titleSize ?? 96}px;line-height:1.1` }, box);
      const b = el("div", { style: `font-family:${FX.font.heavy};font-size:${(o.titleSize ?? 96) * 1.35}px;line-height:1.05;letter-spacing:0` }, box);
      const caret = el("span", { style: `display:inline-block;width:10px;height:${o.titleSize ?? 96}px;background:${FX.color.gold};vertical-align:middle;margin-right:6px` });
      const st = { n: 0 }, full = o.title[0], big = o.title[1] || "";
      const put = () => { const n = Math.round(st.n); a.textContent = full.slice(0, Math.min(n, full.length)); b.textContent = n > full.length ? big.slice(0, n - full.length) : "";
        (n > full.length ? b : a).appendChild(caret); caret.style.opacity = (Math.floor(tl.time() * 4) % 2 || st.n < full.length + big.length) ? 1 : 0; };
      tl.fromTo(st, { n: 0 }, { n: full.length + big.length, duration: o.typeDur ?? 0.9, ease: "none", onUpdate: put, immediateRender: false }, t + 0.3);
      updaters.push(tt => { if (tt >= t && tt <= t + dur) put(); });
      tl.set(box, { opacity: 0 }, 0); tl.set(box, { opacity: 1 }, t + 0.3); tl.set(box, { opacity: 0 }, t + dur);
    }
    tl.set([paper, o.black || "#cutK", back, front], { opacity: 0 }, t + dur);
  };

  /* ---------------- background swap behind the person (1817191 @26.3 plain, @28.3 flash to another room) ---------------- */
  FX.bgSwap = (t, dur, o = {}) => {
    const bg = el("div", { style: `position:absolute;left:0;top:${-FX.shift - 20}px;width:1080px;height:${1920 + FX.shift + 40}px;opacity:0;
      background:${o.css || "radial-gradient(ellipse 70% 50% at 50% 35%, #1f4a4c 0%, #0b1c1e 55%, #020707 100%)"};${o.src ? `background-image:url(${o.src});background-size:cover;background-position:center` : ""}` }, "#bgSwap");
    tl.fromTo(bg, { opacity: 0 }, { opacity: 1, duration: o.fade ?? 0.25, ease: "power2.out", immediateRender: false }, t);
    tl.to(bg, { opacity: 0, duration: o.fade ?? 0.2 }, t + dur);
    return bg;
  };

  /* ---------------- marching dashed outline around the person + text running along it (1817191 @22.5) ---------------- */
  FX.outlineText = (t, dur, text, o = {}) => {
    const svg = el("svg:svg", { style: "position:absolute;left:0;top:0;width:1080px;height:1920px;overflow:visible;opacity:0", viewBox: "0 0 1080 1920" }, "#tracked");
    const pid = id("op");
    const path = el("svg:path", { id: pid, fill: "none", stroke: "#fff", "stroke-width": 4, "stroke-dasharray": "10 12" }, svg);
    const tp = el("svg:path", { id: pid + "t", fill: "none", stroke: "none" }, svg);
    const tx = el("svg:text", { fill: "#fff", "font-size": o.size ?? 46, "font-family": FX.font.bold, style: "paint-order:stroke;stroke:rgba(0,0,0,.35);stroke-width:6px" }, svg);
    const tpath = el("svg:textPath", { href: `#${pid}t`, text: (text + "  ·  ").repeat(o.repeat ?? 2) }, tx);
    const st = { o: 0 };
    updaters.push(tt => {
      if (tt < t - 0.05 || tt > t + dur + 0.05) return;
      path.setAttribute("d", FX.outlinePath(tt, 8)); tp.setAttribute("d", FX.outlinePath(tt, o.gap ?? 40));
      path.style.strokeDashoffset = -tt * 60; tpath.setAttribute("startOffset", `${st.o}%`);
    });
    tl.fromTo(svg, { opacity: 0 }, { opacity: 1, duration: 0.25 }, t);
    tl.fromTo(st, { o: o.from ?? -40 }, { o: o.to ?? 15, duration: dur, ease: "none", immediateRender: false }, t);
    tl.to(svg, { opacity: 0, duration: 0.25 }, t + dur - 0.25);
  };

  /* ---------------- typewriter with caret, then a Figma-style selection box on one word (1334810 @0.3, @10) ---------------- */
  FX.typewriter = (t, text, o = {}) => {
    const box = el("div", { style: `position:absolute;left:120px;width:840px;top:${o.y ?? 300}px;direction:rtl;text-align:center;font-family:${FX.font.heavy};font-size:${o.size ?? 110}px;color:${o.color || "#fff"};line-height:1.2;text-shadow:0 6px 30px rgba(0,0,0,.45);opacity:0` }, o.layer || "#front");
    const span = el("span", {}, box), caret = el("span", { style: `display:inline-block;width:8px;height:${(o.size ?? 110) * 0.9}px;background:${FX.color.accent};vertical-align:middle;margin-right:8px` }, box);
    const st = { n: 0 };
    const put = () => { span.textContent = text.slice(0, Math.round(st.n)); caret.style.opacity = st.n < text.length || Math.floor(tl.time() * 4) % 2 ? 1 : 0; };
    tl.set(box, { opacity: 1 }, t);
    tl.fromTo(st, { n: 0 }, { n: text.length, duration: o.dur ?? text.length * 0.06, ease: "none", onUpdate: put, immediateRender: false }, t);
    const typed = t + (o.dur ?? text.length * 0.06);
    updaters.push(tt => { if (tt >= t && tt <= typed + 0.02) put(); else if (tt > typed && tt <= (o.out ?? t + 5)) caret.style.opacity = Math.floor(tt * 4) % 2 ? 1 : 0; });
    if (o.select) {    // selection box with corner handles, then the word fills with the accent colour
      const sel = el("div", { style: `position:absolute;border:3px solid #7ab8ff;opacity:0;pointer-events:none` }, box);
      ["0,0", "100%,0", "0,100%", "100%,100%"].forEach(p => { const [x, y] = p.split(","); el("div", { style: `position:absolute;left:${x};top:${y};width:16px;height:16px;margin:-9px 0 0 -9px;background:#fff;border:3px solid #7ab8ff` }, sel); });
      tl.call(() => {
        const full = span.textContent, i = full.indexOf(o.select); if (i < 0) return;
        span.innerHTML = full.slice(0, i) + `<span class="fxSel">${o.select}</span>` + full.slice(i + o.select.length);
        const w = span.querySelector(".fxSel"), br = w.getBoundingClientRect(), bb = box.getBoundingClientRect();
        sel.style.left = (br.left - bb.left - 10) + "px"; sel.style.top = (br.top - bb.top) + "px"; sel.style.width = (br.width + 20) + "px"; sel.style.height = br.height + "px";
      }, null, o.selectAt ?? t + (o.dur ?? text.length * 0.06) + 0.3);
      tl.fromTo(sel, { opacity: 0, scale: 1.15 }, { opacity: 1, scale: 1, duration: 0.2, ease: "back.out(2)", immediateRender: false }, o.selectAt ?? t + (o.dur ?? text.length * 0.06) + 0.3);
      tl.call(() => { const w = span.querySelector(".fxSel"); if (w) { w.style.background = FX.color.accent; w.style.color = "#03181a"; w.style.textShadow = "none"; } }, null, (o.selectAt ?? t + (o.dur ?? text.length * 0.06) + 0.3) + 0.25);
    }
    if (o.out != null) tl.to(box, { opacity: 0, filter: "blur(12px)", duration: 0.25 }, o.out);
  };

  /* ---------------- floating cards: a cluster around the person, behind and in front, then flies off (1334810 @0.4) ---------------- */
  FX.cards = (t, dur, items, o = {}) => {
    const h = FX.head(t), r = rng(5);
    items.forEach((it, i) => {
      const layer = it.front ? "#tracked" : "#behind";
      const c = el("div", { style: `position:absolute;left:${it.x}px;top:${it.y}px;width:${it.w ?? 220}px;height:${it.h ?? 280}px;border-radius:22px;overflow:hidden;
        background:${it.bg || "rgba(255,255,255,.08)"};border:2px solid rgba(255,255,255,.25);box-shadow:0 20px 50px rgba(0,0,0,.45);opacity:0`, html: it.html || (it.src ? `<img src="${it.src}" style="width:100%;height:100%;object-fit:${it.fit || "cover"}">` : "") }, layer);
      const at = t + i * (o.stagger ?? 0.1), rot = (r() - 0.5) * 14;
      tl.fromTo(c, { opacity: 0, scale: 0.6, y: 40, rotation: rot * 2, filter: "blur(14px)" }, { opacity: 1, scale: 1, y: 0, rotation: rot, filter: "blur(0px)", duration: 0.35, ease: "back.out(1.6)", immediateRender: false }, at);
      tl.to(c, { y: -30 - r() * 40, x: (r() - 0.5) * 40, duration: dur, ease: "sine.inOut" }, at + 0.35);
      tl.to(c, { opacity: 0, y: -260 - r() * 200, x: (it.x < h.cx ? -1 : 1) * (120 + r() * 160), scale: 0.7, filter: "blur(16px)", duration: 0.4, ease: "power3.in" }, t + dur + i * 0.04);
    });
  };

  /* ---------------- light-streak transition (1817191 @20.0) ---------------- */
  FX.streak = (t, o = {}) => {
    const g = el("div", { style: "position:absolute;inset:0;overflow:hidden;mix-blend-mode:screen;pointer-events:none" }, "#fx");
    const r = rng(9);
    for (let i = 0; i < 7; i++) {
      const s = el("div", { style: `position:absolute;left:-900px;top:${(o.y ?? 500) + (r() - 0.5) * 360}px;width:900px;height:${4 + r() * 10}px;border-radius:10px;
        background:linear-gradient(90deg,rgba(255,255,255,0),${o.color || "rgba(200,255,250,.95)"},#fff);box-shadow:0 0 30px 8px ${o.glow || "rgba(57,208,195,.55)"};transform:rotate(-8deg)` }, g);
      tl.fromTo(s, { x: 0 }, { x: 2200, duration: 0.45 + r() * 0.2, ease: "power2.in", immediateRender: false }, t + i * 0.035);
    }
    const fl = el("div", { style: "position:absolute;inset:0;background:#fff;opacity:0" }, g);
    tl.fromTo(fl, { opacity: 0 }, { opacity: 0.85, duration: 0.08, ease: "power2.in", immediateRender: false }, t + 0.22);
    tl.to(fl, { opacity: 0, duration: 0.3, ease: "power2.out" }, t + 0.3);
  };

  /* ---------------- holographic UI bars sweep in front of the person (1334810 @8.4) ---------------- */
  FX.holo = (t, dur, o = {}) => {
    const g = el("div", { style: "position:absolute;inset:0;overflow:hidden;pointer-events:none" }, "#front");
    const lines = o.lines || ["seq-01 ▸ render 1080x1920 · 30fps", "track.face ▸ 0.93 · lock", "grade ▸ teal/orange · 14 Mbps"], r = rng(13);
    lines.forEach((txt, i) => {
      const y = (o.y ?? 560) + i * 120;
      const bar = el("div", { style: `position:absolute;left:90px;top:${y}px;width:900px;height:74px;border-radius:12px;border:2px solid rgba(160,240,255,.75);
        background:linear-gradient(90deg,rgba(120,220,255,.28),rgba(120,220,255,.08));box-shadow:0 0 30px rgba(120,220,255,.45), inset 0 0 20px rgba(120,220,255,.25);
        font-family:${FX.font.mono};font-size:28px;color:#dff8ff;line-height:74px;padding-left:26px;direction:ltr;white-space:nowrap;overflow:hidden;opacity:0`, text: txt }, g);
      const at = t + i * 0.12;
      tl.fromTo(bar, { opacity: 0, x: -1100, scaleY: 0.3, filter: "blur(10px)" }, { opacity: 1, x: 0, scaleY: 1, filter: "blur(0px)", duration: 0.4, ease: "expo.out", immediateRender: false }, at);
      tl.to(bar, { x: 1100, opacity: 0, filter: "blur(10px)", duration: 0.35, ease: "power3.in" }, t + dur + i * 0.06);
    });
    const scan = el("div", { style: "position:absolute;left:0;width:1080px;height:6px;background:rgba(170,240,255,.9);box-shadow:0 0 30px 10px rgba(120,220,255,.5);opacity:0" }, g);
    tl.fromTo(scan, { top: 300, opacity: 0.9 }, { top: 1500, opacity: 0, duration: 0.8, ease: "power1.inOut", immediateRender: false }, t);
  };

  /* ---------------- chrome bars curtain wipe (3044987 @12.3) ---------------- */
  FX.chromeBars = (t, o = {}) => {
    const g = el("div", { style: "position:absolute;inset:0;overflow:hidden;pointer-events:none" }, "#fx");
    const n = o.n ?? 9, w = 1080 / n;
    for (let i = 0; i < n; i++) {
      const b = el("div", { style: `position:absolute;left:${i * w - 2}px;top:0;width:${w + 4}px;height:1920px;border-radius:${w / 2}px;
        background:linear-gradient(90deg,#0a0d10 0%,#5c6b75 22%,#e9f1f5 48%,#6b7a84 70%,#0b0e12 100%)` }, g);
      const at = t + Math.abs(i - (n - 1) / 2) * 0.035;
      tl.fromTo(b, { y: -2000 }, { y: 0, duration: 0.32, ease: "power3.in" }, at);
      tl.to(b, { y: 2000, duration: 0.32, ease: "power3.in" }, at + 0.42 + (o.hold ?? 0.05));
    }
  };

  /* ---------------- iris: close to black around the face, open again (1817191 @30.0) ---------------- */
  FX.iris = (t, o = {}) => {
    const h = FX.head(t), cx = h.cx, cy = h.cy + FX.shift, st = { r: 1500 };
    const m = el("div", { style: "position:absolute;inset:0;background:#000;pointer-events:none;opacity:0" }, "#fx");
    const put = () => { m.style.webkitMaskImage = m.style.maskImage = `radial-gradient(circle ${st.r}px at ${cx}px ${cy}px, transparent 92%, #000 100%)`; };
    tl.set(m, { opacity: 1 }, t);
    tl.fromTo(st, { r: 1500 }, { r: 0, duration: o.close ?? 0.45, ease: "power3.in", onUpdate: put, immediateRender: false }, t);
    tl.to(st, { r: 1500, duration: o.open ?? 0.5, ease: "power3.out", onUpdate: put }, t + (o.close ?? 0.45) + (o.hold ?? 0.15));
    tl.set(m, { opacity: 0 }, t + (o.close ?? 0.45) + (o.hold ?? 0.15) + (o.open ?? 0.5));
  };

  /* ---------------- 3D letter flip (gold), small arc word above, hand-drawn arrow (1817191 @30.6) ---------------- */
  FX.flip3d = (t, text, o = {}) => {
    const box = el("div", { style: `position:absolute;left:0;width:1080px;top:${o.y ?? 300}px;text-align:center;perspective:800px;direction:rtl` }, o.layer || "#front");
    if (o.over) { const s = el("div", { text: o.over, style: `font-family:${FX.font.bold};font-size:54px;color:#fff;text-shadow:0 4px 20px rgba(0,0,0,.6);opacity:0` }, box);
      tl.fromTo(s, { opacity: 0, y: 20 }, { opacity: 1, y: 0, duration: 0.3, ease: "expo.out", immediateRender: false }, t); }
    const fa_ = /[؀-ۿ]/.test(text);
    const row = el("div", { style: `display:inline-block;transform-style:preserve-3d;direction:${fa_ ? "rtl" : "ltr"}` }, box);
    const g = o.gold !== false ? "background:linear-gradient(180deg,#fff6c9 0%,#f5c542 35%,#b07a12 60%,#ffe08a 80%,#8a5a00 100%);-webkit-background-clip:text;background-clip:text;color:transparent;filter:drop-shadow(0 6px 10px rgba(0,0,0,.5))" : "color:#fff";
    // Persian letters must stay joined: animate words, and the letters of Latin text
    const parts = /[؀-ۿ]/.test(text) ? text.split(" ") : [...text];
    parts.forEach((p, i) => {
      const s = el("span", { text: p === " " ? " " : p + (fa_ && i < parts.length - 1 ? " " : ""), style: `display:inline-block;opacity:0;font-family:${FX.font.heavy};font-size:${o.size ?? 150}px;${g};transform-origin:50% 50% -40px` }, row);
      tl.fromTo(s, { opacity: 0, rotationY: -100, rotationX: 30 }, { opacity: 1, rotationY: 0, rotationX: 0, duration: 0.45, ease: "back.out(1.6)", immediateRender: false }, t + 0.15 + i * (o.stagger ?? 0.09));
    });
    if (o.arrow) {   // hand-drawn arrow pointing at something
      const a = el("svg:svg", { style: `position:absolute;left:${o.arrow.x}px;top:${o.arrow.y}px;overflow:visible`, width: 160, height: 160 }, "#front");
      const p = el("svg:path", { d: "M10 10 C 60 20, 110 60, 120 130 M95 108 L120 132 L138 100", fill: "none", stroke: "#fff", "stroke-width": 7, "stroke-linecap": "round", "stroke-linejoin": "round" }, a);
      const L = p.getTotalLength(); p.style.strokeDasharray = L; p.style.strokeDashoffset = L;
      tl.to(p, { strokeDashoffset: 0, duration: 0.5, ease: "power2.out" }, t + 0.3);
      if (o.out != null) tl.to(a, { opacity: 0, duration: 0.2 }, o.out);
    }
    if (o.out != null) tl.to(box, { opacity: 0, filter: "blur(12px)", duration: 0.3 }, o.out);
  };

  /* ---------------- logo pop: the emblem lands huge, then settles into the lockup (1334810 @3.4) ---------------- */
  FX.logoPop = (t, o = {}) => {
    const g = el("div", { style: `position:absolute;left:0;width:1080px;top:${o.y ?? 300}px;display:flex;justify-content:center;align-items:center;gap:26px;direction:ltr` }, o.layer || "#front");
    const e = el("img", { src: o.emblem || "assets/img/emblem.png", style: "width:150px;height:150px;opacity:0" }, g);
    const w = el("img", { src: o.word || "assets/img/wordmark-text.png", style: "height:64px;opacity:0" }, g);
    tl.fromTo(e, { opacity: 0, scale: 5, x: 200, rotation: -40, filter: "blur(10px)" }, { opacity: 1, scale: 1, x: 0, rotation: 0, filter: "blur(0px)", duration: 0.55, ease: "expo.out", immediateRender: false }, t);
    tl.fromTo(w, { opacity: 0, x: -40, clipPath: "inset(0 100% 0 0)" }, { opacity: 1, x: 0, clipPath: "inset(0 0% 0 0)", duration: 0.45, ease: "power3.out", immediateRender: false }, t + 0.35);
    if (o.out != null) tl.to(g, { opacity: 0, scale: 0.9, filter: "blur(10px)", duration: 0.3 }, o.out);
  };

  /* ---------------- kinetic type card: typed words that tilt, a black box on one word, the camera drifts (3044987 @6.3) ---------------- */
  FX.kineticCard = (t, dur, lines, o = {}) => {
    const card = el("div", { style: `position:absolute;inset:0;opacity:0;overflow:hidden;background:radial-gradient(ellipse 75% 55% at 50% 45%,#f4f4f4 0%,#d9d9d9 60%,#6b6b6b 100%)` }, "#fx");
    const cam = el("div", { style: "position:absolute;inset:0;transform-origin:50% 50%" }, card);
    lines.forEach((ln, i) => {
      const d = el("div", { style: `position:absolute;left:0;width:1080px;top:${(o.y ?? 700) + i * 170}px;text-align:center;direction:rtl;transform:rotate(-8deg)` }, cam);
      const s = el("span", { style: `display:inline-block;font-family:${FX.font.heavy};font-size:${ln.size ?? 150}px;${ln.box ? "background:#111;color:#fff;padding:0 30px 14px" : `color:${ln.color || "#2a2a2a"}`};filter:drop-shadow(0 10px 14px rgba(0,0,0,.25))` }, d);
      const st = { n: 0 }, txt = ln.text;
      tl.fromTo(st, { n: 0 }, { n: txt.length, duration: ln.type ?? txt.length * 0.05, ease: "none", onUpdate: () => { s.textContent = txt.slice(0, Math.round(st.n)); }, immediateRender: false }, ln.at);
      tl.fromTo(d, { filter: "blur(10px)", x: 60 }, { filter: "blur(0px)", x: 0, duration: 0.3, ease: "power2.out", immediateRender: false }, ln.at);
    });
    tl.set(card, { opacity: 1 }, t);
    tl.fromTo(cam, { y: 0, rotation: 0, scale: 1 }, { y: -lines.length * 120, rotation: 3, scale: 1.12, duration: dur, ease: "sine.inOut", immediateRender: false }, t);
    // exit: a capsule-shaped lens closes the card (3044987 @8.0)
    const st = { k: 0 };
    tl.fromTo(st, { k: 0 }, { k: 1, duration: 0.35, ease: "power3.in", immediateRender: false,
      onUpdate: () => { const ry = 960 * (1 - st.k) + 40, rx = 1100 * (1 - st.k * 0.4); card.style.clipPath = `ellipse(${rx}px ${ry}px at 50% 50%)`; } }, t + dur - 0.35);
    tl.set(card, { opacity: 0 }, t + dur);
  };

  window.FX = FX;
})();
```


---

## File: scripts/prep.py

```python
#!/usr/bin/env python3
"""Prepare a presenter clip for presenter-fx.

    python prep.py <project_dir> [--clip assets/video/pres.mp4] [--skip-matte]

Writes into <project_dir>/assets/video/:
  pres_cut.webm   VP9 + alpha cutout (RobustVideoMatting via the editing kit), frame-matched to the clip
  ../js/track.js  window.TRACK = per-frame head box, body box and body outline, read from the matte

Head and outline come from the matte only (no face model): the head is the top blob of the matte,
its width is the median matte width 4-12 % of the frame height under the top of the hair.
Run with the editing kit's python (it has numpy):
  C:\\claude\\_repos\\claude-editing-skills\\kit\\.venv\\Scripts\\python.exe prep.py <project_dir>
"""
import argparse
import json
import subprocess
import sys
from pathlib import Path

import numpy as np

KIT = Path(r"C:\claude\_repos\claude-editing-skills\kit")
SW, SH = 270, 480          # analysis size (1/4 of 1080x1920)
ROW_STEP = 32              # outline rows every 32 px at full size


def probe(clip):
    s = json.loads(subprocess.check_output(["ffprobe", "-v", "error", "-select_streams", "v:0", "-show_entries",
                                            "stream=width,height,r_frame_rate", "-of", "json", str(clip)]))["streams"][0]
    a, b = s["r_frame_rate"].split("/")
    return s["width"], s["height"], float(a) / float(b)


def alpha_frames(webm):
    cmd = ["ffmpeg", "-v", "error", "-c:v", "libvpx-vp9", "-i", str(webm), "-vf", f"alphaextract,scale={SW}:{SH}",
           "-f", "rawvideo", "-pix_fmt", "gray", "-"]
    p = subprocess.Popen(cmd, stdout=subprocess.PIPE)
    n = SW * SH
    while True:
        buf = p.stdout.read(n)
        if len(buf) < n:
            break
        yield np.frombuffer(buf, np.uint8).reshape(SH, SW)


def smooth(arr, k=5):
    arr = np.asarray(arr, float)
    if len(arr) < k:
        return arr
    pad = k // 2
    ext = np.concatenate([np.repeat(arr[:1], pad, 0), arr, np.repeat(arr[-1:], pad, 0)], 0)
    ker = np.ones(k) / k
    return np.stack([np.convolve(ext[:, j], ker, "valid") for j in range(arr.shape[1])], 1)


def main():
    ap = argparse.ArgumentParser()
    ap.add_argument("project")
    ap.add_argument("--clip", default="assets/video/pres.mp4")
    ap.add_argument("--skip-matte", action="store_true")
    a = ap.parse_args()
    proj = Path(a.project)
    clip = proj / a.clip
    cut = clip.with_name(clip.stem + "_cut.webm")
    W, H, fps = probe(clip)
    if not a.skip_matte or not cut.exists():
        subprocess.check_call([sys.executable, str(KIT / "cutout.py"), str(clip), str(cut)])
    sx, sy = W / SW, H / SH
    rows = list(range(0, H, ROW_STEP))
    heads, bodies, L, R = [], [], [], []
    for al in alpha_frames(cut):
        m = al > 128
        ys = np.where(m.any(1))[0]
        if len(ys) == 0:
            heads.append(heads[-1] if heads else [W / 2, H / 3, W / 5]); bodies.append(bodies[-1] if bodies else [0, 0, W, H])
            L.append(L[-1] if L else [-1] * len(rows)); R.append(R[-1] if R else [-1] * len(rows)); continue
        top = ys[0]
        xs = np.where(m.any(0))[0]
        bodies.append([xs[0] * sx, top * sy, (xs[-1] + 1) * sx, (ys[-1] + 1) * sy])
        r0, r1 = top + int(0.04 * SH), top + int(0.12 * SH)
        widths, centers = [], []
        for r in range(r0, min(r1, SH)):
            c = np.where(m[r])[0]
            if len(c):
                widths.append(c[-1] - c[0] + 1); centers.append((c[-1] + c[0]) / 2)
        hw = float(np.median(widths)) if widths else SW / 5
        hc = float(np.median(centers)) if centers else SW / 2
        heads.append([hc * sx, top * sy, hw * sx])
        lrow, rrow = [], []
        for y in rows:
            r = min(SH - 1, int(y / sy))
            c = np.where(m[r])[0]
            lrow.append(int(c[0] * sx) if len(c) else -1); rrow.append(int((c[-1] + 1) * sx) if len(c) else -1)
        L.append(lrow); R.append(rrow)
    heads = smooth(heads, 5); bodies = smooth(bodies, 5)
    out = {"fps": fps, "w": W, "h": H, "n": len(heads), "rows": rows,
           "head": [[round(v) for v in h] for h in heads],      # [centre x, top of hair y, head width]
           "body": [[round(v) for v in b] for b in bodies],      # [x0, y0, x1, y1]
           "L": L, "R": R}                                       # outline: left / right matte edge per row (-1 = empty)
    js = proj / "assets" / "js" / "track.js"
    js.parent.mkdir(parents=True, exist_ok=True)
    js.write_text("window.TRACK=" + json.dumps(out, separators=(",", ":")) + ";\n", encoding="utf-8")
    print(f"wrote {js}  ({len(heads)} frames, head at frame 0: {out['head'][0]})")


if __name__ == "__main__":
    main()
```


---

## File: template/assets/img/parts.json

```json
{
 "x": {
  "x": 102,
  "y": 98,
  "w": 600,
  "h": 605
 },
 "right": {
  "x": 669,
  "y": 187,
  "w": 131,
  "h": 426
 },
 "bottom": {
  "x": 195,
  "y": 668,
  "w": 415,
  "h": 131
 },
 "left": {
  "x": 4,
  "y": 187,
  "w": 130,
  "h": 426
 },
 "top": {
  "x": 192,
  "y": 3,
  "w": 420,
  "h": 123
 },
 "emblem": {
  "w": 914,
  "h": 913
 },
 "text": {
  "w": 1476,
  "h": 188
 }
}
```


---

## File: template/hyperframes.json

```json
{
  "$schema": "https://hyperframes.heygen.com/schema/hyperframes.json",
  "registry": "https://raw.githubusercontent.com/heygen-com/hyperframes/main/registry",
  "paths": {
    "blocks": "compositions",
    "components": "compositions/components",
    "assets": "assets"
  },
  "media": {
    "autoProxy": true
  },
  "authoringSkill": "hyperframes"
}
```


---

## File: template/index.html

```html
<!doctype html>
<html lang="fa">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=1080, height=1920" />
<script src="assets/js/gsap.min.js"></script>
<script src="assets/js/track.js"></script>
<script src="assets/js/fx.js"></script>
<style>
  /* presenter-fx TEST REEL: every effect of the skill once, on our presenter (60 s). Sections are listed in the script. */
  @font-face { font-family: "PBlack"; src: url(assets/fonts/PelakFA-Black.otf); }
  @font-face { font-family: "PXBold"; src: url(assets/fonts/PelakFA-ExtraBold.otf); }
  @font-face { font-family: "PMed"; src: url(assets/fonts/PelakFA-Medium.otf); }
  @font-face { font-family: "TDSerif"; src: url(assets/fonts/times.ttf); }
  @font-face { font-family: "Mono"; src: url(assets/fonts/consola.ttf); }
  * { margin: 0; padding: 0; box-sizing: border-box; }
  html, body { width: 1080px; height: 1920px; overflow: hidden; background: #000; }
  #root { position: relative; width: 1080px; height: 1920px; overflow: hidden; background: #000; }
  .layer, .vid { position: absolute; left: 0; top: 0; width: 1080px; height: 1920px; }
  .vid { object-fit: cover; }
  #shift { position: absolute; left: 0; top: 260px; width: 1080px; height: 1920px; }
  #stage { position: absolute; inset: 0; transform-origin: 540px 700px; }
  #mirror { top: -1920px; transform: scaleY(-1); }
  #cutW, #cutW2 { opacity: 0; filter: brightness(0) invert(1) drop-shadow(0 0 18px #fff) drop-shadow(0 0 50px rgba(190,255,250,.9)); }
  #cutK { opacity: 0; filter: brightness(0); }
  #tint { position: absolute; inset: 0; pointer-events: none; opacity: 0; }
  #tint { mix-blend-mode: overlay; background: #fff; }
  #topfade { position: absolute; left: 0; top: 0; width: 1080px; height: 420px; pointer-events: none;
             background: linear-gradient(180deg, rgba(8,14,38,.85) 0%, rgba(8,14,38,.35) 55%, rgba(8,14,38,0) 100%); }
  #front, #fx { position: absolute; inset: 0; pointer-events: none; }
  #vig { position: absolute; inset: 0; pointer-events: none; background: radial-gradient(ellipse 80% 65% at 50% 45%, rgba(0,0,0,0) 55%, rgba(0,0,0,.45) 100%); }
  .mini { width: 100%; height: 100%; display: flex; flex-direction: column; justify-content: center; align-items: center; color: #fff; direction: rtl;
          font-family: "PBlack"; background: linear-gradient(160deg, rgba(10,30,32,.92), rgba(4,12,13,.92)); }
</style>
</head>
<body>
<div id="root" data-composition-id="main" data-start="0" data-duration="60" data-width="1080" data-height="1920">
  <svg width="0" height="0" style="position:absolute"><filter id="whipBlur" x="-30%" y="0%" width="160%" height="100%"><feGaussianBlur stdDeviation="0 0"/></filter></svg>
  <div id="shift"><div id="stage">
    <video id="mirror" class="clip vid" src="assets/video/pres.mp4" data-start="0" data-duration="60" data-track-index="0" muted playsinline></video>
    <video id="bg" class="clip vid" src="assets/video/pres.mp4" data-start="0" data-duration="60" data-track-index="1" muted playsinline></video>
    <div id="dim" style="position:absolute;left:0;top:-300px;width:1080px;height:2300px;background:#000;opacity:0;pointer-events:none"></div>
    <div id="bgSwap" class="layer"></div>
    <div id="behind" class="layer"></div>
    <video id="cut" class="clip vid" src="assets/video/pres_cut.webm" data-start="0" data-duration="60" data-track-index="2" muted playsinline data-layout-allow-occlusion></video>
    <video id="cutW" class="clip vid" src="assets/video/pres_cut.webm" data-start="0" data-duration="0.6" data-track-index="3" muted playsinline data-layout-allow-occlusion></video>
    <video id="cutW2" class="clip vid" src="assets/video/pres_cut.webm" data-start="18" data-duration="0.3" data-media-start="18" data-track-index="4" muted playsinline data-layout-allow-occlusion></video>
    <video id="cutK" class="clip vid" src="assets/video/pres_cut.webm" data-start="18" data-duration="3.8" data-media-start="18" data-track-index="5" muted playsinline data-layout-allow-occlusion></video>
    <div id="tracked" class="layer"></div>
  </div></div>
  <div id="tint"></div>
  <div id="topfade"></div>
  <div id="front"></div>
  <div id="fx"></div>
  <div id="vig"></div>
</div>
<script>
  const tl = gsap.timeline({ paused: true });
  FX.init(tl, { shift: 260 });
  const INK = "#0c2325";

  // S1 0-4.5  matte flash-in · arc words · big number behind the head + dissolve · chest caption with box
  FX.flashIn(0);
  FX.arcWords(0.1, [{ text: "قیمت‌ها", at: 0.15 }, { text: "این هفته", at: 0.5 }, { text: "دوباره", at: 0.85 }], { out: 1.55 });
  FX.behindHead(1.8, "۲۰۰", { out: 3.5 });
  FX.caption(2.3, [{ text: "میلیون", at: 2.3 }, { text: "تومان", at: 2.55 }, { text: "گران‌تر", at: 2.9, v: "box" }], { y: 1330, color: INK, out: 4.2 });

  // S2 4.5-9  two type voices (heavy + serif) · neon word that lights the room
  FX.caption(4.6, [{ text: "این ماشین", at: 4.6 }, { text: "واقعاً", at: 5.0, v: "serif" }, { text: "ارزونه؟", at: 5.4, v: "box", br: true }], { y: 1280, color: INK, out: 6.6 });
  FX.neon(6.8, "ارزون", { y: 300, dur: 1.8 });

  // S3 9-13.5  whip cut to a close framing · one huge word per beat · whip back
  FX.whip(9.0, { scale: 1.35, origin: "540px 620px", back: 12.9 });
  FX.bigWords([{ text: "نه", at: 9.4 }, { text: "فقط", at: 9.75 }, { text: "قیمت", at: 10.1 }, { text: "بلکه", at: 10.5 }, { text: "هزینه", at: 10.9 }, { text: "نگهداری", at: 11.35 }, { text: "هم", at: 11.8 }], { y: 250, out: 12.6 });

  // S4 13.5-18  face-tracking HUD · counter beside the face · caption
  FX.faceHUD(13.6, 3.2);
  FX.counter(14.2, { from: 0, to: 10, suffix: "×", x: 680, y: 360, w: 300, size: 170, out: 16.7 });
  FX.caption(15.0, [{ text: "۱۰ برابر", at: 15.0, v: "hot" }, { text: "سریع‌تر", at: 15.35 }], { y: 1330, color: INK, out: 17.5 });

  // S5 18-22.5  paper cut: white matte flash, black silhouette on paper, brush stroke behind + in front, serif title types on
  FX.paperCut(18.0, 3.7, { title: ["ردیابی", "صورت من"], titleY: 280, titleSize: 96 });

  // S6 22.5-27  light-streak transition · background swap · flash to another background on a word
  FX.streak(22.2);
  FX.bgSwap(22.5, 2.3);
  FX.bgSwap(24.9, 0.4, { css: "radial-gradient(ellipse 70% 50% at 50% 35%, #ff4d5e 0%, #7a0d18 60%, #1a0205 100%)", fade: 0.05 });
  FX.caption(22.8, [{ text: "اتاق", at: 22.8 }, { text: "عوض", at: 23.15 }, { text: "شد", at: 23.45, v: "box" }], { y: 1330, color: INK, out: 26.4 });

  // S7 27-31.5  marching outline around the person + text running along the body
  FX.outlineText(27.0, 4.3, "قیمت خودرو در یک سال دو برابر شد", { size: 46, gap: 40 });

  // S8 31.5-36  typewriter with caret + selection box · caption inside a dashed guide box
  FX.typewriter(31.6, "کرولا کراس رسید به ۱۰ میلیارد", { y: 250, size: 92, select: "۱۰ میلیارد", out: 35.6 });
  FX.caption(33.6, [{ text: "قیمت", at: 33.6 }, { text: "رسمی", at: 33.9 }, { text: "نیست", at: 34.2, v: "hot" }], { y: 1300, color: INK, guide: 34.3, out: 35.7 });

  // S9 36-40.5  floating cards around the person (behind and in front), then they fly off
  FX.cards(36.1, 2.9, [
    { x: 90, y: -10, w: 240, h: 300, src: "assets/img/car.png", fit: "contain", bg: "linear-gradient(160deg,#163335,#04100f)" },
    { x: 750, y: 0, w: 240, h: 300, html: '<div class="mini"><div style="font-size:30px;color:#ff6b78">سال پیش</div><div style="font-size:64px;direction:ltr">۴٬۹۰۰</div></div>' },
    { x: 420, y: -40, w: 200, h: 200, src: "assets/img/emblem.png", fit: "contain", bg: "rgba(0,0,0,.55)" },
    { x: 50, y: 360, w: 240, h: 170, front: true, html: '<div class="mini"><div style="font-size:28px;color:#39d0c3">امروز</div><div style="font-size:60px;direction:ltr">۱۰٬۴۰۰</div></div>' },
    { x: 790, y: 380, w: 230, h: 160, front: true, html: '<div class="mini" style="background:linear-gradient(180deg,#ff3b4a,#9e0012)"><div style="font-size:64px">▲ ۱۱۲٪</div></div>' }
  ], { stagger: 0.1 });
  FX.caption(37.0, [{ text: "همه‌چیز", at: 37.0 }, { text: "یک‌جا", at: 37.35, v: "box" }], { y: 1330, color: INK, out: 39.4 });

  // S10 40.5-45  holographic UI bars sweep in front · chrome-bar curtain wipe out
  FX.holo(40.6, 2.3, { y: 520, lines: ["price.track ▸ corolla-cross · 52w", "delta ▸ +5,500 M · +112%", "source ▸ market · weekly"] });
  FX.caption(41.4, [{ text: "داده‌ها", at: 41.4 }, { text: "زنده", at: 41.75, v: "box" }], { y: 1330, color: INK, out: 43.6 });
  FX.chromeBars(44.3);

  // S11 45-49.5  kinetic type card: typed words, black box, drifting camera, capsule lens exit
  FX.kineticCard(44.75, 4.6, [{ text: "قیمت‌ها", at: 45.0 }, { text: "باز هم", at: 45.7, box: true }, { text: "بالا رفت", at: 46.4, color: "#e0182a" }], { y: 640 });

  // S12 49.5-54  3D letter flip (gold) + hand-drawn arrow · iris close/open
  FX.flip3d(49.6, "TECH DRIVE", { y: 250, size: 130, over: "فالو کن", arrow: { x: 800, y: 560 }, out: 52.9 });
  FX.caption(50.4, [{ text: "هر هفته", at: 50.4 }, { text: "قیمت تازه", at: 50.8, v: "box" }], { y: 1330, color: INK, out: 52.9 });
  FX.iris(53.0, { close: 0.45, hold: 0.15, open: 0.5 });

  // S13 54-60  logo pop into the lockup · a second big word behind the head (fade, no dissolve) · closing streak
  FX.logoPop(54.3, { y: 300, out: 56.6 });
  FX.behindHead(56.8, "تک‌درایو", { size: 210, baseline: 400, out: 59.4, dissolve: false });
  FX.caption(57.3, [{ text: "TECH", at: 57.3 }, { text: "DRIVE", at: 57.6, v: "box" }], { y: 1330, color: INK, out: 59.5 });
  FX.streak(59.4);

  FX.done();
  window.__timelines = window.__timelines || {};
  window.__timelines["main"] = tl;
</script>
</body>
</html>
```


---

## File: templates/logo-zoom-b/assets/img/parts.json

```json
{
 "x": {
  "x": 102,
  "y": 98,
  "w": 600,
  "h": 605
 },
 "right": {
  "x": 669,
  "y": 187,
  "w": 131,
  "h": 426
 },
 "bottom": {
  "x": 195,
  "y": 668,
  "w": 415,
  "h": 131
 },
 "left": {
  "x": 4,
  "y": 187,
  "w": 130,
  "h": 426
 },
 "top": {
  "x": 192,
  "y": 3,
  "w": 420,
  "h": 123
 },
 "emblem": {
  "w": 914,
  "h": 913
 },
 "text": {
  "w": 1476,
  "h": 188
 }
}
```


---

## File: templates/logo-zoom-b/hyperframes.json

```json
{
  "$schema": "https://hyperframes.heygen.com/schema/hyperframes.json",
  "registry": "https://raw.githubusercontent.com/heygen-com/hyperframes/main/registry",
  "paths": {
    "blocks": "compositions",
    "components": "compositions/components",
    "assets": "assets"
  },
  "media": {
    "autoProxy": true
  },
  "authoringSkill": "hyperframes"
}
```


---

## File: templates/logo-zoom-b/index.html

```html
<!doctype html>
<html lang="fa">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=1080, height=1920" />
<script src="assets/js/gsap.min.js"></script>
<style>
  /* TECH DRIVE: presenter → into the logo → weekly price scene (6.6 s, 1080x1920).
     The chrome emblem assembles on the presenter's chest, the camera dives into its centre, the scene opens out of the
     centre of the logo (nothing of it shows before), the car (PNG) drives in, the old price is struck, the new price
     rolls up, the chart draws. Swap the car: assets/img/car.png + the two name lines + the prices. */
  @font-face { font-family: "PBlack"; src: url(assets/fonts/PelakFA-Black.otf); }
  @font-face { font-family: "PXBold"; src: url(assets/fonts/PelakFA-ExtraBold.otf); }
  @font-face { font-family: "PBold"; src: url(assets/fonts/PelakFA-Bold.otf); }
  @font-face { font-family: "PMed"; src: url(assets/fonts/PelakFA-Medium.otf); }
  * { margin: 0; padding: 0; box-sizing: border-box; }
  html, body { width: 1080px; height: 1920px; overflow: hidden; background: #000; }
  #root { position: relative; width: 1080px; height: 1920px; overflow: hidden; background: #000; direction: rtl; }
  .full { position: absolute; left: 0; top: 0; width: 1080px; height: 1920px; }
  #pres { object-fit: cover; }
  #dim { background: #000; opacity: 0; }

  /* ---------- the scene ---------- */
  #win { overflow: hidden; clip-path: circle(0px at 540px 1040px); }
  #scene { transform-origin: 540px 1040px; background: #020707; }
  .blob { position: absolute; border-radius: 50%; }
  #b1 { left: -300px; top: 80px; width: 1300px; height: 1300px; background: radial-gradient(circle, rgba(22,51,53,0.95) 0%, rgba(22,51,53,0) 68%); }
  #b2 { left: 380px; top: 700px; width: 1100px; height: 1100px; background: radial-gradient(circle, rgba(57,208,195,0.22) 0%, rgba(57,208,195,0) 66%); }
  #b3 { left: -200px; top: 1100px; width: 1000px; height: 1000px; background: radial-gradient(circle, rgba(14,70,74,0.75) 0%, rgba(14,70,74,0) 66%); }
  #b4 { left: 520px; top: -250px; width: 900px; height: 900px; background: radial-gradient(circle, rgba(57,208,195,0.14) 0%, rgba(57,208,195,0) 66%); }
  #beam { position: absolute; left: 290px; top: -100px; width: 500px; height: 1000px;
          background: linear-gradient(180deg, rgba(160,245,236,0.16), rgba(160,245,236,0) 85%); filter: blur(34px); }

  #pill { position: absolute; left: 0; width: 1080px; top: 232px; text-align: center; }
  #pill span { display: inline-block; font-family: "PMed"; font-size: 40px; color: #39d0c3; padding: 6px 30px 12px;
               border: 2px solid rgba(57,208,195,0.6); border-radius: 40px; background: rgba(57,208,195,0.08); }
  #brand { position: absolute; left: 0; width: 1080px; top: 350px; text-align: center; font-family: "PBold"; font-size: 50px; color: rgba(255,255,255,0.7); }
  #model { position: absolute; left: 0; width: 1080px; top: 405px; text-align: center; font-family: "PBlack"; font-size: 116px; color: #fff;
           text-shadow: 0 0 44px rgba(57,208,195,0.35); }

  #carWrap { position: absolute; left: 120px; top: 585px; width: 840px; height: 394px; }
  #car { width: 840px; height: 394px; display: block; }
  #sweep { position: absolute; inset: 0; mix-blend-mode: screen; opacity: 0.9;
           -webkit-mask-image: url(assets/img/car.png); mask-image: url(assets/img/car.png); -webkit-mask-size: 100% 100%; mask-size: 100% 100%;
           background: linear-gradient(105deg, rgba(255,255,255,0) 40%, rgba(255,255,255,0.75) 50%, rgba(190,255,248,0.4) 53%, rgba(255,255,255,0) 62%);
           background-size: 300% 100%; background-position: 100% 0; }
  #glowFloor { position: absolute; left: 140px; top: 915px; width: 800px; height: 120px; border-radius: 50%;
               background: radial-gradient(ellipse at center, rgba(57,208,195,0.35) 0%, rgba(57,208,195,0) 70%); }
  #streak { position: absolute; left: 0; top: 820px; width: 760px; height: 5px; border-radius: 6px; opacity: 0;
            background: linear-gradient(270deg, rgba(57,208,195,0), rgba(200,255,250,0.95)); box-shadow: 0 0 24px 6px rgba(57,208,195,0.5); }

  /* price panel: one glass panel, last week on the right, this week on the left */
  /* price card: before/after above the two ends of a red neon chart, chamfered like a dashboard panel */
  #card { position: absolute; left: 120px; top: 1010px; width: 840px; height: 590px; }
  #cardSvg { position: absolute; left: 0; top: 0; width: 840px; height: 590px; overflow: visible; direction: ltr; }
  #cardSvg text { font-family: "PMed"; }
  .pv { position: absolute; top: 34px; }
  #pvOld { left: 44px; text-align: left; }
  #pvNew { right: 44px; text-align: right; }
  .pl { font-family: "PMed"; font-size: 30px; color: rgba(255,255,255,0.55); }
  #pvNew .pl { color: #ff7e89; }
  .pn { font-family: "PBold"; direction: ltr; font-feature-settings: "tnum" 1; }
  #pvOld .pn { font-size: 66px; line-height: 92px; color: rgba(255,255,255,0.62); }
  #newNum { font-size: 98px; line-height: 112px; color: #fff; text-shadow: 0 0 30px rgba(255,40,60,0.55); }
  .pu { font-family: "PMed"; font-size: 24px; color: rgba(255,255,255,0.45); }
  #badge { position: absolute; left: 120px; top: 262px; pointer-events: none; }
  #badge span { display: inline-block; font-family: "PBlack"; font-size: 56px; color: #fff; direction: rtl; white-space: nowrap;
                padding: 0 24px 10px; border-radius: 16px; border: 2px solid rgba(255,120,130,0.85);
                background: linear-gradient(180deg, #ff3b4a 0%, #d0101f 55%, #9e0012 100%);
                box-shadow: 0 0 30px rgba(255,30,50,0.75), 0 0 80px rgba(255,30,50,0.3), inset 0 2px 0 rgba(255,255,255,0.35);
                text-shadow: 0 3px 8px rgba(0,0,0,0.45); }  #lock { position: absolute; left: 0; width: 1080px; top: 1662px; display: flex; justify-content: center; align-items: center; gap: 22px; direction: ltr; }
  #lock img.e { width: 74px; height: 74px; }
  #lock img.t { height: 34px; }

  /* ---------- the emblem ---------- */
  #emb { position: absolute; left: 0; top: 0; width: 914px; height: 913px; transform-origin: 0 0; }
  .pc { position: absolute; display: block; }
  #ring { position: absolute; left: 540px; top: 1040px; width: 0; height: 0; }
  #ring div { position: absolute; left: -100px; top: -100px; width: 200px; height: 200px; border-radius: 50%; opacity: 0;
              border: 6px solid rgba(200,255,250,0.95); box-shadow: 0 0 40px 10px rgba(57,208,195,0.7), inset 0 0 40px 10px rgba(57,208,195,0.6); }
</style>
</head>
<body>
<div id="root" data-composition-id="main" data-start="0" data-duration="7.0" data-width="1080" data-height="1920">
  <video id="pres" class="clip full" src="assets/video/pres.mp4" data-start="0" data-duration="1.7" data-track-index="0" muted playsinline></video>
  <div id="dim" class="full"></div>

  <div id="emb">
    <img class="pc" id="pTop" src="assets/img/part-top.png" style="left:192px;top:3px;width:420px;height:123px" />
    <img class="pc" id="pBottom" src="assets/img/part-bottom.png" style="left:195px;top:668px;width:415px;height:131px" />
    <img class="pc" id="pLeft" src="assets/img/part-left.png" style="left:4px;top:187px;width:130px;height:426px" />
    <img class="pc" id="pRight" src="assets/img/part-right.png" style="left:669px;top:187px;width:131px;height:426px" />
    <img class="pc" id="pX" src="assets/img/part-x.png" style="left:102px;top:98px;width:600px;height:605px" />
  </div>

  <div id="win" class="full"><div id="scene" class="full">
    <div class="blob" id="b1"></div><div class="blob" id="b2"></div><div class="blob" id="b3"></div><div class="blob" id="b4"></div>
    <div id="beam"></div>
    <div id="pill"><span>گزارش قیمت این هفته</span></div>
    <div id="brand">تویوتا</div>
    <div id="model">کرولا کراس</div>
    <div id="glowFloor"></div>
    <div id="streak"></div>
    <div id="carWrap"><img id="car" src="assets/img/car.png" alt="Toyota Corolla Cross" /><div id="sweep"></div></div>

    <div id="card">
      <svg id="cardSvg" viewBox="0 0 840 590">
        <defs>
          <linearGradient id="cFill" x1="0" y1="0" x2="0" y2="1"><stop offset="0" stop-color="#ffffff" stop-opacity="0.075"/><stop offset="1" stop-color="#ffffff" stop-opacity="0.012"/></linearGradient>
          <linearGradient id="cEdge" x1="0" y1="0" x2="1" y2="0"><stop offset="0" stop-color="#39d0c3"/><stop offset="1" stop-color="#ff2a3a"/></linearGradient>
          <radialGradient id="edgeFadeG" cx="0.5" cy="0.5" r="0.62"><stop offset="0.68" stop-color="#1a1a1a"/><stop offset="1" stop-color="#ffffff"/></radialGradient>
          <mask id="edgeFade" maskUnits="userSpaceOnUse" x="-20" y="-20" width="880" height="630"><rect x="-20" y="-20" width="880" height="630" fill="url(#edgeFadeG)"/></mask>
          <linearGradient id="area" x1="0" y1="0" x2="0" y2="1"><stop offset="0" stop-color="#ff1e32" stop-opacity="0.42"/><stop offset="1" stop-color="#ff1e32" stop-opacity="0"/></linearGradient>
          <filter id="neon1" x="-10%" y="-40%" width="120%" height="180%"><feGaussianBlur stdDeviation="5"/></filter>
          <filter id="neon2" x="-10%" y="-60%" width="120%" height="220%"><feGaussianBlur stdDeviation="14"/></filter>
          <clipPath id="reveal"><rect id="revealR" x="0" y="150" width="0" height="440"/></clipPath>
        </defs>
        <polygon id="cBody" points="30,0 810,0 840,30 840,560 810,590 30,590 0,560 0,30" fill="url(#cFill)"/>
        <polygon id="cEdgeP" points="30,0 810,0 840,30 840,560 810,590 30,590 0,560 0,30" fill="none" stroke="url(#cEdge)" stroke-width="2.5" mask="url(#edgeFade)"/>
        <line id="axis" x1="60" y1="536" x2="780" y2="536" stroke="rgba(255,235,235,0.35)" stroke-width="2"/>
        <line id="gOld" x1="70" y1="212" x2="70" y2="520" stroke="rgba(255,255,255,0.35)" stroke-width="2" stroke-dasharray="5 8"/>
        <line id="gNew" x1="770" y1="232" x2="770" y2="262" stroke="rgba(255,120,130,0.7)" stroke-width="2" stroke-dasharray="5 8"/>
        <g clip-path="url(#reveal)">
          <path id="areaP" fill="url(#area)"/>
          <path id="glow2" fill="none" stroke="#ff1e32" stroke-width="16" stroke-linejoin="round" opacity="0.55" filter="url(#neon2)"/>
          <path id="glow1" fill="none" stroke="#ff2a3a" stroke-width="8" stroke-linejoin="round" opacity="0.9" filter="url(#neon1)"/>
          <path id="lineP" fill="none" stroke="#ff4a57" stroke-width="3.5" stroke-linejoin="round"/>
        </g>
        <circle id="dOld" cx="70" cy="520" r="7" fill="#0b1c1e" stroke="rgba(255,255,255,0.7)" stroke-width="3" opacity="0"/>
        <circle id="headGlow" r="24" fill="#ff3b4a" opacity="0" filter="url(#neon1)"/>
        <circle id="head" r="7" fill="#fff" opacity="0"/>
        <text x="70" y="572" font-size="24" fill="rgba(255,255,255,0.6)" text-anchor="start">سال پیش</text>
        <text x="770" y="572" font-size="24" fill="rgba(255,255,255,0.6)" text-anchor="end">امروز</text>
      </svg>
      <div class="pv" id="pvOld"><div class="pl">سال پیش</div><div class="pn">۴٬۹۰۰</div><div class="pu">میلیون تومان</div></div>
      <div class="pv" id="pvNew"><div class="pl">امروز</div><div class="pn" id="newNum">۴٬۹۰۰</div><div class="pu">میلیون تومان</div></div>
      <div id="badge"><span>▲ ۱۱۲٪</span></div>
    </div>
    <div id="lock"><img class="e" src="assets/img/emblem.png" alt="" /><img class="t" src="assets/img/wordmark-text.png" alt="TECH DRIVE" /></div>
  </div></div>
  <div id="ring"><div id="ringC"></div></div>
</div>
<script>
  const tl = gsap.timeline({ paused: true });
  // the camera dives into the centre of the X: emblem art 914x913, X centre (402,400); on screen it sits on the chest
  const GX = 402, GY = 400, AX = 540, AY = 1040;
  const z = { s: 0.42, r: 0 };
  const emb = document.getElementById("emb"), win = document.getElementById("win");
  function place() {
    emb.style.transform = `translate(${AX - GX * z.s}px, ${AY - GY * z.s}px) scale(${z.s})`;
    win.style.clipPath = z.r >= 1500 ? "none" : `circle(${z.r.toFixed(1)}px at ${AX}px ${AY}px)`;
  }
  // Persian number with a thousands separator: 3900 -> ۳٬۹۰۰
  const fa = n => String(Math.round(n)).replace(/\B(?=(\d{3})+(?!\d))/g, "٬").replace(/\d/g, d => "۰۱۲۳۴۵۶۷۸۹"[d]);
  const price = { v: 4900 }, newNum = document.getElementById("newNum");

  // ---------- 1) the emblem assembles on the chest ----------
  tl.fromTo("#pX", { opacity: 0, rotation: -120, scale: 0.3, filter: "blur(16px) brightness(1.7)" },
    { opacity: 1, rotation: 0, scale: 1, filter: "blur(0px) brightness(1)", duration: 0.5, ease: "expo.out", transformOrigin: "50% 50%" }, 0.15);
  [["#pTop", 0, -700], ["#pRight", 700, 0], ["#pBottom", 0, 700], ["#pLeft", -700, 0]].forEach(([s, dx, dy], i) => {
    tl.fromTo(s, { opacity: 0, x: dx, y: dy, filter: "blur(12px)" }, { opacity: 1, x: 0, y: 0, filter: "blur(0px)", duration: 0.38, ease: "power4.out" }, 0.3 + i * 0.05);
  });
  tl.fromTo("#dim", { opacity: 0 }, { opacity: 0.5, duration: 0.4, ease: "sine.out" }, 0.5);
  // ---------- 2) dive into the centre of the logo; the scene opens out of it ----------
  tl.to(z, { s: 9, duration: 0.6, ease: "expo.in", onUpdate: place }, 0.95);
  tl.fromTo("#emb", { filter: "blur(0px) brightness(1)" }, { filter: "blur(6px) brightness(1.12)", duration: 0.6, ease: "expo.in" }, 0.95);
  tl.to(z, { r: 1500, duration: 0.55, ease: "power3.in", onUpdate: place }, 1.3);
  tl.fromTo("#ringC", { opacity: 0, scale: 0.2 }, { opacity: 1, scale: 1.2, duration: 0.2, ease: "power2.out" }, 1.3);
  tl.to("#ringC", { scale: 15, opacity: 0, duration: 0.55, ease: "power3.in" }, 1.36);
  tl.set("#emb", { opacity: 0 }, 1.86);
  tl.fromTo("#scene", { scale: 1.35 }, { scale: 1, duration: 0.9, ease: "expo.out" }, 1.3);

  // ---------- 3) moving colour in the background (the whole scene) ----------
  tl.fromTo("#b1", { x: 0, y: 0 }, { x: 160, y: 120, duration: 7.0, ease: "sine.inOut" }, 0);
  tl.fromTo("#b2", { x: 0, y: 0 }, { x: -260, y: -180, duration: 7.0, ease: "sine.inOut" }, 0);
  tl.fromTo("#b3", { x: 0, y: 0 }, { x: 240, y: -140, duration: 7.0, ease: "sine.inOut" }, 0);
  tl.fromTo("#b4", { x: 0, y: 0, scale: 1 }, { x: -200, y: 160, scale: 1.25, duration: 7.0, ease: "sine.inOut" }, 0);

  // ---------- 4) the car drives in ----------
  tl.fromTo("#carWrap", { x: 760, scale: 0.9, filter: "blur(12px)" }, { x: 0, scale: 1, filter: "blur(0px)", duration: 0.9, ease: "power3.out" }, 1.7);
  tl.fromTo("#glowFloor", { opacity: 0, scaleX: 0.4 }, { opacity: 1, scaleX: 1, duration: 0.8, ease: "power2.out" }, 1.9);
  tl.fromTo("#streak", { opacity: 0, x: 900 }, { opacity: 1, x: 100, duration: 0.6, ease: "power3.out" }, 1.75);
  tl.to("#streak", { opacity: 0, x: -300, duration: 0.45, ease: "power2.in" }, 2.3);
  tl.fromTo("#pill", { opacity: 0, y: -20, filter: "blur(10px)" }, { opacity: 1, y: 0, filter: "blur(0px)", duration: 0.35, ease: "expo.out" }, 2.1);
  tl.fromTo("#brand", { opacity: 0, y: 20 }, { opacity: 1, y: 0, duration: 0.35, ease: "expo.out" }, 2.25);
  tl.fromTo("#model", { opacity: 0, scale: 1.3, filter: "blur(14px)" }, { opacity: 1, scale: 1, filter: "blur(0px)", duration: 0.4, ease: "expo.out" }, 2.35);
  tl.fromTo("#lock", { opacity: 0, y: 20 }, { opacity: 1, y: 0, duration: 0.5, ease: "power2.out" }, 2.4);

  // ---------- 5+6) the price card: frame draws, last year's price, then the line climbs and today's price climbs with it ----------
  const SVGNS = "http://www.w3.org/2000/svg";
  const N = 150, CX0 = 70, CX1 = 770, VMIN = 4900, VMAX = 10400, CY0 = 520, CY1 = 262;
  const cy = v => CY0 - (v - VMIN) / (VMAX - VMIN) * (CY0 - CY1);
  const rnd = (() => { let sd = 11; return () => { sd = (sd * 1664525 + 1013904223) >>> 0; return sd / 4294967296; }; })();
  const pts = [], vals = []; let noise = 0;
  for (let i = 0; i < N; i++) {
    const t = i / (N - 1), trend = 4900 + 5500 * Math.pow(t, 1.15);
    noise = noise * 0.82 + (rnd() - 0.5) * 260;
    const v = i === 0 ? 4900 : i === N - 1 ? 10400 : Math.max(4700, trend + noise * (1 - Math.abs(2 * t - 1) * 0.3));
    vals.push(v); pts.push([CX0 + (CX1 - CX0) * t, cy(v)]);
  }
  const lineD = "M" + pts.map(p => p[0].toFixed(1) + " " + p[1].toFixed(1)).join(" L");
  ["lineP", "glow1", "glow2"].forEach(id => document.getElementById(id).setAttribute("d", lineD));
  document.getElementById("areaP").setAttribute("d", `${lineD} L${CX1} 536 L${CX0} 536 Z`);
  const edge = document.getElementById("cEdgeP"), EL = 2 * (780 + 530) + 4 * 30 * Math.SQRT2;
  edge.style.strokeDasharray = EL; edge.style.strokeDashoffset = EL;
  const ch = { p: 0 }, revealR = document.getElementById("revealR"), head = document.getElementById("head"), headGlow = document.getElementById("headGlow");
  function drawChart() {
    const x = CX0 + (CX1 - CX0) * ch.p; revealR.setAttribute("width", x + 4);
    const i = Math.min(N - 1, Math.round(ch.p * (N - 1))), on = ch.p > 0 && ch.p < 1;
    head.setAttribute("cx", pts[i][0]); head.setAttribute("cy", pts[i][1]); headGlow.setAttribute("cx", pts[i][0]); headGlow.setAttribute("cy", pts[i][1]);
    head.style.opacity = ch.p > 0 ? 1 : 0; headGlow.style.opacity = ch.p > 0 ? (on ? 1 : 0.8) : 0;
    if (ch.p > 0) newNum.textContent = fa(Math.round((ch.p >= 1 ? 10400 : vals[i]) / 100) * 100);
  }
  tl.fromTo("#cBody", { opacity: 0 }, { opacity: 1, duration: 0.5, ease: "sine.out" }, 2.8);
  tl.fromTo(edge, { strokeDashoffset: EL }, { strokeDashoffset: 0, duration: 0.8, ease: "power2.inOut" }, 2.8);
  tl.fromTo("#axis", { opacity: 0, scaleX: 0 }, { opacity: 1, scaleX: 1, duration: 0.5, ease: "power2.out", transformOrigin: "0% 50%" }, 3.0);
  tl.fromTo("#pvOld", { opacity: 0, y: 20, filter: "blur(8px)" }, { opacity: 1, y: 0, filter: "blur(0px)", duration: 0.4, ease: "expo.out" }, 3.1);
  tl.fromTo("#gOld", { opacity: 0 }, { opacity: 1, duration: 0.3 }, 3.3);
  tl.fromTo("#dOld", { opacity: 0, scale: 0 }, { opacity: 1, scale: 1, duration: 0.3, ease: "back.out(3)", transformOrigin: "50% 50%" }, 3.35);
  tl.fromTo("#pvNew", { opacity: 0, y: 20, filter: "blur(8px)" }, { opacity: 1, y: 0, filter: "blur(0px)", duration: 0.4, ease: "expo.out" }, 3.45);
  tl.fromTo(ch, { p: 0 }, { p: 1, duration: 1.3, ease: "power1.inOut", onUpdate: drawChart }, 3.55);
  tl.fromTo("#gNew", { opacity: 0 }, { opacity: 1, duration: 0.3 }, 4.8);
  tl.fromTo("#newNum", { scale: 1 }, { scale: 1.08, duration: 0.14, yoyo: true, repeat: 1, ease: "power2.out", immediateRender: false, transformOrigin: "100% 50%" }, 4.85);
  tl.fromTo("#badge span", { opacity: 0, scale: 0.4, filter: "blur(8px)" }, { opacity: 1, scale: 1, filter: "blur(0px)", duration: 0.45, ease: "back.out(2.2)" }, 4.95);
  tl.fromTo("#glow2", { opacity: 0.55 }, { opacity: 0.95, duration: 0.35, yoyo: true, repeat: 1, ease: "sine.inOut", immediateRender: false }, 5.5);
  drawChart();
  // ---------- 7) light sweep across the car ----------
  tl.fromTo("#sweep", { backgroundPosition: "100% 0" }, { backgroundPosition: "0% 0", duration: 0.8, ease: "power2.inOut" }, 6.05);
  tl.fromTo("#carWrap", { scale: 1 }, { scale: 1.035, duration: 1.0, ease: "sine.inOut", immediateRender: false }, 6.0);

  place();
  window.__timelines = window.__timelines || {};
  window.__timelines["main"] = tl;
</script>
</body>
</html>
```


---

## File: templates/logo-zoom/assets/img/parts.json

```json
{
 "x": {
  "x": 102,
  "y": 98,
  "w": 600,
  "h": 605
 },
 "right": {
  "x": 669,
  "y": 187,
  "w": 131,
  "h": 426
 },
 "bottom": {
  "x": 195,
  "y": 668,
  "w": 415,
  "h": 131
 },
 "left": {
  "x": 4,
  "y": 187,
  "w": 130,
  "h": 426
 },
 "top": {
  "x": 192,
  "y": 3,
  "w": 420,
  "h": 123
 },
 "emblem": {
  "w": 914,
  "h": 913
 },
 "text": {
  "w": 1476,
  "h": 188
 }
}
```


---

## File: templates/logo-zoom/hyperframes.json

```json
{
  "$schema": "https://hyperframes.heygen.com/schema/hyperframes.json",
  "registry": "https://raw.githubusercontent.com/heygen-com/hyperframes/main/registry",
  "paths": {
    "blocks": "compositions",
    "components": "compositions/components",
    "assets": "assets"
  },
  "media": {
    "autoProxy": true
  },
  "authoringSkill": "hyperframes"
}
```


---

## File: templates/logo-zoom/index.html

```html
<!doctype html>
<html lang="fa">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=1080, height=1920" />
<script src="assets/js/gsap.min.js"></script>
<style>
  /* TECH DRIVE: presenter → into the logo → weekly price scene (6.6 s, 1080x1920).
     The chrome emblem assembles on the presenter's chest, the camera dives into its centre, the scene opens out of the
     centre of the logo (nothing of it shows before), the car (PNG) drives in, the old price is struck, the new price
     rolls up, the chart draws. Swap the car: assets/img/car.png + the two name lines + the prices. */
  @font-face { font-family: "PBlack"; src: url(assets/fonts/PelakFA-Black.otf); }
  @font-face { font-family: "PXBold"; src: url(assets/fonts/PelakFA-ExtraBold.otf); }
  @font-face { font-family: "PBold"; src: url(assets/fonts/PelakFA-Bold.otf); }
  @font-face { font-family: "PMed"; src: url(assets/fonts/PelakFA-Medium.otf); }
  * { margin: 0; padding: 0; box-sizing: border-box; }
  html, body { width: 1080px; height: 1920px; overflow: hidden; background: #000; }
  #root { position: relative; width: 1080px; height: 1920px; overflow: hidden; background: #000; direction: rtl; }
  .full { position: absolute; left: 0; top: 0; width: 1080px; height: 1920px; }
  #pres { object-fit: cover; }
  #dim { background: #000; opacity: 0; }

  /* ---------- the scene ---------- */
  #win { overflow: hidden; clip-path: circle(0px at 540px 1040px); }
  #scene { transform-origin: 540px 1040px; background: #020707; }
  .blob { position: absolute; border-radius: 50%; }
  #b1 { left: -300px; top: 80px; width: 1300px; height: 1300px; background: radial-gradient(circle, rgba(22,51,53,0.95) 0%, rgba(22,51,53,0) 68%); }
  #b2 { left: 380px; top: 700px; width: 1100px; height: 1100px; background: radial-gradient(circle, rgba(57,208,195,0.22) 0%, rgba(57,208,195,0) 66%); }
  #b3 { left: -200px; top: 1100px; width: 1000px; height: 1000px; background: radial-gradient(circle, rgba(14,70,74,0.75) 0%, rgba(14,70,74,0) 66%); }
  #b4 { left: 520px; top: -250px; width: 900px; height: 900px; background: radial-gradient(circle, rgba(57,208,195,0.14) 0%, rgba(57,208,195,0) 66%); }
  #beam { position: absolute; left: 290px; top: -100px; width: 500px; height: 1000px;
          background: linear-gradient(180deg, rgba(160,245,236,0.16), rgba(160,245,236,0) 85%); filter: blur(34px); }

  #pill { position: absolute; left: 0; width: 1080px; top: 232px; text-align: center; }
  #pill span { display: inline-block; font-family: "PMed"; font-size: 40px; color: #39d0c3; padding: 6px 30px 12px;
               border: 2px solid rgba(57,208,195,0.6); border-radius: 40px; background: rgba(57,208,195,0.08); }
  #brand { position: absolute; left: 0; width: 1080px; top: 350px; text-align: center; font-family: "PBold"; font-size: 50px; color: rgba(255,255,255,0.7); }
  #model { position: absolute; left: 0; width: 1080px; top: 405px; text-align: center; font-family: "PBlack"; font-size: 116px; color: #fff;
           text-shadow: 0 0 44px rgba(57,208,195,0.35); }

  #carWrap { position: absolute; left: 120px; top: 585px; width: 840px; height: 394px; }
  #car { width: 840px; height: 394px; display: block; }
  #sweep { position: absolute; inset: 0; mix-blend-mode: screen; opacity: 0.9;
           -webkit-mask-image: url(assets/img/car.png); mask-image: url(assets/img/car.png); -webkit-mask-size: 100% 100%; mask-size: 100% 100%;
           background: linear-gradient(105deg, rgba(255,255,255,0) 40%, rgba(255,255,255,0.75) 50%, rgba(190,255,248,0.4) 53%, rgba(255,255,255,0) 62%);
           background-size: 300% 100%; background-position: 100% 0; }
  #glowFloor { position: absolute; left: 140px; top: 915px; width: 800px; height: 120px; border-radius: 50%;
               background: radial-gradient(ellipse at center, rgba(57,208,195,0.35) 0%, rgba(57,208,195,0) 70%); }
  #streak { position: absolute; left: 0; top: 820px; width: 760px; height: 5px; border-radius: 6px; opacity: 0;
            background: linear-gradient(270deg, rgba(57,208,195,0), rgba(200,255,250,0.95)); box-shadow: 0 0 24px 6px rgba(57,208,195,0.5); }

  /* price panel: one glass panel, last week on the right, this week on the left */
  /* price gauge: the emblem's arc as a gauge, 3,000-4,000 million, last week's price → this week's */
  #gauge { position: absolute; left: 120px; top: 1005px; width: 840px; height: 290px; }
  #gSvg { position: absolute; left: 0; top: 0; width: 840px; height: 270px; overflow: visible; }
  #gCenter { position: absolute; left: 220px; width: 400px; top: 120px; text-align: center; }
  #gLab { font-family: "PMed"; font-size: 32px; color: #ff8a95; }
  .num { font-family: "PBold"; direction: ltr; display: flex; justify-content: center; align-items: center; font-feature-settings: "tnum" 1; }
  #newNum { font-size: 100px; height: 108px; color: #fff; text-shadow: 0 0 30px rgba(255,40,60,0.5); }
  .unit { font-family: "PMed"; font-size: 28px; color: rgba(255,255,255,0.5); }
  #gOld { position: absolute; left: 0px; top: 40px; width: 190px; text-align: center; }
  #gOld .gl { font-family: "PMed"; font-size: 26px; color: rgba(255,255,255,0.5); }
  #gOld .gv { position: relative; font-family: "PBold"; font-size: 46px; color: rgba(255,255,255,0.6); direction: ltr; }
  #strike { position: absolute; left: 22px; top: 32px; width: 146px; height: 4px; border-radius: 3px; background: #ff2a3a;
            transform-origin: 100% 50%; transform: rotate(-8deg) scaleX(0); box-shadow: 0 0 10px rgba(255,42,58,0.8); }

  /* chart: no box, red neon line on the dark, thin L axes, glossy red badge */
  #chartWrap { position: absolute; left: 120px; top: 1365px; width: 840px; height: 270px; }
  #chart { position: absolute; left: 0; top: 0; width: 840px; height: 270px; overflow: visible; direction: ltr; }
  #chart text { font-family: "PMed"; }
  #badge { position: absolute; left: 160px; top: 0px; font-family: "PBlack"; font-size: 60px; color: #fff; direction: rtl; white-space: nowrap;
           padding: 2px 30px 14px; border-radius: 20px; border: 2px solid rgba(255,120,130,0.85);
           background: linear-gradient(180deg, #ff3b4a 0%, #d0101f 55%, #9e0012 100%);
           box-shadow: 0 0 36px rgba(255,30,50,0.75), 0 0 90px rgba(255,30,50,0.35), inset 0 2px 0 rgba(255,255,255,0.35);
           text-shadow: 0 3px 8px rgba(0,0,0,0.45); }  #lock { position: absolute; left: 0; width: 1080px; top: 1662px; display: flex; justify-content: center; align-items: center; gap: 22px; direction: ltr; }
  #lock img.e { width: 74px; height: 74px; }
  #lock img.t { height: 34px; }

  /* ---------- the emblem ---------- */
  #emb { position: absolute; left: 0; top: 0; width: 914px; height: 913px; transform-origin: 0 0; }
  .pc { position: absolute; display: block; }
  #ring { position: absolute; left: 540px; top: 1040px; width: 0; height: 0; }
  #ring div { position: absolute; left: -100px; top: -100px; width: 200px; height: 200px; border-radius: 50%; opacity: 0;
              border: 6px solid rgba(200,255,250,0.95); box-shadow: 0 0 40px 10px rgba(57,208,195,0.7), inset 0 0 40px 10px rgba(57,208,195,0.6); }
</style>
</head>
<body>
<div id="root" data-composition-id="main" data-start="0" data-duration="7.0" data-width="1080" data-height="1920">
  <video id="pres" class="clip full" src="assets/video/pres.mp4" data-start="0" data-duration="1.7" data-track-index="0" muted playsinline></video>
  <div id="dim" class="full"></div>

  <div id="emb">
    <img class="pc" id="pTop" src="assets/img/part-top.png" style="left:192px;top:3px;width:420px;height:123px" />
    <img class="pc" id="pBottom" src="assets/img/part-bottom.png" style="left:195px;top:668px;width:415px;height:131px" />
    <img class="pc" id="pLeft" src="assets/img/part-left.png" style="left:4px;top:187px;width:130px;height:426px" />
    <img class="pc" id="pRight" src="assets/img/part-right.png" style="left:669px;top:187px;width:131px;height:426px" />
    <img class="pc" id="pX" src="assets/img/part-x.png" style="left:102px;top:98px;width:600px;height:605px" />
  </div>

  <div id="win" class="full"><div id="scene" class="full">
    <div class="blob" id="b1"></div><div class="blob" id="b2"></div><div class="blob" id="b3"></div><div class="blob" id="b4"></div>
    <div id="beam"></div>
    <div id="pill"><span>گزارش قیمت این هفته</span></div>
    <div id="brand">تویوتا</div>
    <div id="model">کرولا کراس</div>
    <div id="glowFloor"></div>
    <div id="streak"></div>
    <div id="carWrap"><img id="car" src="assets/img/car.png" alt="Toyota Corolla Cross" /><div id="sweep"></div></div>

    <div id="gauge">
      <svg id="gSvg" viewBox="0 0 840 270">
        <defs>
          <linearGradient id="gFill" gradientUnits="userSpaceOnUse" x1="200" y1="0" x2="640" y2="0"><stop offset="0" stop-color="#39d0c3"/><stop offset="0.5" stop-color="#ff9f43"/><stop offset="1" stop-color="#ff2a3a"/></linearGradient>
          <linearGradient id="gChrome" x1="0" y1="0" x2="1" y2="1"><stop offset="0" stop-color="#ffffff"/><stop offset="0.5" stop-color="#9aa6aa"/><stop offset="1" stop-color="#e9f1f2"/></linearGradient>
          <filter id="gGlow" x="-30%" y="-30%" width="160%" height="160%"><feGaussianBlur stdDeviation="8"/></filter>
        </defs>
        <g id="gTicks"></g>
        <path id="gTrack" d="M200 250 A220 220 0 0 1 640 250" fill="none" stroke="rgba(255,255,255,0.10)" stroke-width="14" stroke-linecap="round"/>
        <path id="gFillGlow" d="M200 250 A220 220 0 0 1 640 250" fill="none" stroke="url(#gFill)" stroke-width="22" stroke-linecap="round" filter="url(#gGlow)" opacity="0.55"/>
        <path id="gFillP" d="M200 250 A220 220 0 0 1 640 250" fill="none" stroke="url(#gFill)" stroke-width="14" stroke-linecap="round"/>
        <g id="gGhost" opacity="0"><circle r="9" fill="none" stroke="rgba(255,255,255,0.6)" stroke-width="3"/></g>
        <g id="gMark"><circle r="26" fill="#ff2a3a" opacity="0.55" filter="url(#gGlow)"/><circle r="13" fill="url(#gChrome)" stroke="#0b1c1e" stroke-width="3"/></g>
        <text x="200" y="290" font-size="22" fill="rgba(255,255,255,0.4)" text-anchor="middle" font-family="PMed">۴٬۰۰۰</text>
        <text x="640" y="290" font-size="22" fill="rgba(255,255,255,0.4)" text-anchor="middle" font-family="PMed">۱۱٬۰۰۰</text>
      </svg>
      <div id="gOld"><div class="gl">سال پیش</div><div class="gv">۴٬۹۰۰<div id="strike"></div></div></div>
      <div id="gCenter"><div id="gLab">قیمت امروز</div><div class="num" id="newNum">۴٬۹۰۰</div><div class="unit">میلیون تومان</div></div>
    </div>

    <div id="chartWrap">
      <svg id="chart" viewBox="0 0 840 270">
        <defs>
          <linearGradient id="area" x1="0" y1="0" x2="0" y2="1"><stop offset="0" stop-color="#ff1e32" stop-opacity="0.42"/><stop offset="1" stop-color="#ff1e32" stop-opacity="0"/></linearGradient>
          <filter id="neon1" x="-10%" y="-40%" width="120%" height="180%"><feGaussianBlur stdDeviation="5"/></filter>
          <filter id="neon2" x="-10%" y="-60%" width="120%" height="220%"><feGaussianBlur stdDeviation="14"/></filter>
          <clipPath id="reveal"><rect id="revealR" x="0" y="-40" width="0" height="320"/></clipPath>
        </defs>
        <g id="yLab" fill="rgba(255,255,255,0.75)" font-size="24" text-anchor="end"></g>
        <path d="M106 20 L106 228 L828 228" fill="none" stroke="rgba(255,235,235,0.75)" stroke-width="2.5"/>
        <g clip-path="url(#reveal)">
          <path id="areaP" fill="url(#area)"/>
          <path id="glow2" fill="none" stroke="#ff1e32" stroke-width="16" stroke-linejoin="round" opacity="0.55" filter="url(#neon2)"/>
          <path id="glow1" fill="none" stroke="#ff2a3a" stroke-width="8" stroke-linejoin="round" opacity="0.9" filter="url(#neon1)"/>
          <path id="lineP" fill="none" stroke="#ff4a57" stroke-width="3.5" stroke-linejoin="round"/>
        </g>
        <circle id="headGlow" r="22" fill="#ff3b4a" opacity="0" filter="url(#neon1)"/>
        <circle id="head" r="6" fill="#fff" opacity="0"/>
        <text x="110" y="262" font-size="24" fill="rgba(255,255,255,0.7)" text-anchor="start">سال پیش</text>
        <text x="828" y="262" font-size="24" fill="rgba(255,255,255,0.7)" text-anchor="end">امروز</text>
      </svg>
      <div id="badge">▲ ۱۱۲٪</div>
    </div>
    <div id="lock"><img class="e" src="assets/img/emblem.png" alt="" /><img class="t" src="assets/img/wordmark-text.png" alt="TECH DRIVE" /></div>
  </div></div>
  <div id="ring"><div id="ringC"></div></div>
</div>
<script>
  const tl = gsap.timeline({ paused: true });
  // the camera dives into the centre of the X: emblem art 914x913, X centre (402,400); on screen it sits on the chest
  const GX = 402, GY = 400, AX = 540, AY = 1040;
  const z = { s: 0.42, r: 0 };
  const emb = document.getElementById("emb"), win = document.getElementById("win");
  function place() {
    emb.style.transform = `translate(${AX - GX * z.s}px, ${AY - GY * z.s}px) scale(${z.s})`;
    win.style.clipPath = z.r >= 1500 ? "none" : `circle(${z.r.toFixed(1)}px at ${AX}px ${AY}px)`;
  }
  // Persian number with a thousands separator: 3900 -> ۳٬۹۰۰
  const fa = n => String(Math.round(n)).replace(/\B(?=(\d{3})+(?!\d))/g, "٬").replace(/\d/g, d => "۰۱۲۳۴۵۶۷۸۹"[d]);
  const price = { v: 4900 }, newNum = document.getElementById("newNum");

  // ---------- 1) the emblem assembles on the chest ----------
  tl.fromTo("#pX", { opacity: 0, rotation: -120, scale: 0.3, filter: "blur(16px) brightness(1.7)" },
    { opacity: 1, rotation: 0, scale: 1, filter: "blur(0px) brightness(1)", duration: 0.5, ease: "expo.out", transformOrigin: "50% 50%" }, 0.15);
  [["#pTop", 0, -700], ["#pRight", 700, 0], ["#pBottom", 0, 700], ["#pLeft", -700, 0]].forEach(([s, dx, dy], i) => {
    tl.fromTo(s, { opacity: 0, x: dx, y: dy, filter: "blur(12px)" }, { opacity: 1, x: 0, y: 0, filter: "blur(0px)", duration: 0.38, ease: "power4.out" }, 0.3 + i * 0.05);
  });
  tl.fromTo("#dim", { opacity: 0 }, { opacity: 0.5, duration: 0.4, ease: "sine.out" }, 0.5);
  // ---------- 2) dive into the centre of the logo; the scene opens out of it ----------
  tl.to(z, { s: 9, duration: 0.6, ease: "expo.in", onUpdate: place }, 0.95);
  tl.fromTo("#emb", { filter: "blur(0px) brightness(1)" }, { filter: "blur(6px) brightness(1.12)", duration: 0.6, ease: "expo.in" }, 0.95);
  tl.to(z, { r: 1500, duration: 0.55, ease: "power3.in", onUpdate: place }, 1.3);
  tl.fromTo("#ringC", { opacity: 0, scale: 0.2 }, { opacity: 1, scale: 1.2, duration: 0.2, ease: "power2.out" }, 1.3);
  tl.to("#ringC", { scale: 15, opacity: 0, duration: 0.55, ease: "power3.in" }, 1.36);
  tl.set("#emb", { opacity: 0 }, 1.86);
  tl.fromTo("#scene", { scale: 1.35 }, { scale: 1, duration: 0.9, ease: "expo.out" }, 1.3);

  // ---------- 3) moving colour in the background (the whole scene) ----------
  tl.fromTo("#b1", { x: 0, y: 0 }, { x: 160, y: 120, duration: 7.0, ease: "sine.inOut" }, 0);
  tl.fromTo("#b2", { x: 0, y: 0 }, { x: -260, y: -180, duration: 7.0, ease: "sine.inOut" }, 0);
  tl.fromTo("#b3", { x: 0, y: 0 }, { x: 240, y: -140, duration: 7.0, ease: "sine.inOut" }, 0);
  tl.fromTo("#b4", { x: 0, y: 0, scale: 1 }, { x: -200, y: 160, scale: 1.25, duration: 7.0, ease: "sine.inOut" }, 0);

  // ---------- 4) the car drives in ----------
  tl.fromTo("#carWrap", { x: 760, scale: 0.9, filter: "blur(12px)" }, { x: 0, scale: 1, filter: "blur(0px)", duration: 0.9, ease: "power3.out" }, 1.7);
  tl.fromTo("#glowFloor", { opacity: 0, scaleX: 0.4 }, { opacity: 1, scaleX: 1, duration: 0.8, ease: "power2.out" }, 1.9);
  tl.fromTo("#streak", { opacity: 0, x: 900 }, { opacity: 1, x: 100, duration: 0.6, ease: "power3.out" }, 1.75);
  tl.to("#streak", { opacity: 0, x: -300, duration: 0.45, ease: "power2.in" }, 2.3);
  tl.fromTo("#pill", { opacity: 0, y: -20, filter: "blur(10px)" }, { opacity: 1, y: 0, filter: "blur(0px)", duration: 0.35, ease: "expo.out" }, 2.1);
  tl.fromTo("#brand", { opacity: 0, y: 20 }, { opacity: 1, y: 0, duration: 0.35, ease: "expo.out" }, 2.25);
  tl.fromTo("#model", { opacity: 0, scale: 1.3, filter: "blur(14px)" }, { opacity: 1, scale: 1, filter: "blur(0px)", duration: 0.4, ease: "expo.out" }, 2.35);
  tl.fromTo("#lock", { opacity: 0, y: 20 }, { opacity: 1, y: 0, duration: 0.5, ease: "power2.out" }, 2.4);

  // ---------- 5) prices on the arc gauge ----------
  const GCX = 420, GCY = 250, GR = 220, GLEN = Math.PI * GR, VLO = 4000, VHI = 11000;
  const gPt = (f, r) => [GCX + r * Math.cos(Math.PI * (1 - f)), GCY - r * Math.sin(Math.PI * (1 - f))];
  const SVGNS = "http://www.w3.org/2000/svg", gTicks = document.getElementById("gTicks");
  for (let i = 0; i <= 40; i++) {
    const f = i / 40, major = i % 10 === 0, [x1, y1] = gPt(f, major ? 244 : 248), [x2, y2] = gPt(f, major ? 268 : 260);
    const ln = document.createElementNS(SVGNS, "line");
    ln.setAttribute("x1", x1); ln.setAttribute("y1", y1); ln.setAttribute("x2", x2); ln.setAttribute("y2", y2);
    ln.setAttribute("stroke", major ? "rgba(255,255,255,0.55)" : "rgba(255,255,255,0.22)"); ln.setAttribute("stroke-width", major ? 3 : 2);
    gTicks.appendChild(ln);
  }
  const gFillP = document.getElementById("gFillP"), gFillGlow = document.getElementById("gFillGlow"), gTrack = document.getElementById("gTrack");
  [gFillP, gFillGlow, gTrack].forEach(e => { e.style.strokeDasharray = GLEN; e.style.strokeDashoffset = GLEN; });
  const g = { f: 0, t: 0 }, gMark = document.getElementById("gMark");
  function drawGauge() {
    gTrack.style.strokeDashoffset = GLEN * (1 - g.t);
    [gFillP, gFillGlow].forEach(e => { e.style.strokeDashoffset = GLEN * (1 - g.f); });
    const [x, y] = gPt(g.f, GR); gMark.setAttribute("transform", `translate(${x} ${y})`);
    gMark.style.opacity = g.t > 0.05 ? 1 : 0;
  }
  const fOld = (4900 - VLO) / (VHI - VLO), fNew = (10400 - VLO) / (VHI - VLO);
  { const [x, y] = gPt(fOld, GR); document.getElementById("gGhost").setAttribute("transform", `translate(${x} ${y})`); }
  tl.fromTo(g, { t: 0 }, { t: 1, duration: 0.55, ease: "power2.inOut", onUpdate: drawGauge }, 2.85);
  tl.fromTo("#gTicks", { opacity: 0 }, { opacity: 1, duration: 0.5 }, 2.9);
  tl.fromTo(g, { f: 0 }, { f: fOld, duration: 0.5, ease: "power3.out", onUpdate: drawGauge, immediateRender: false }, 3.0);
  tl.fromTo("#gOld", { opacity: 0, x: -20, filter: "blur(8px)" }, { opacity: 1, x: 0, filter: "blur(0px)", duration: 0.35, ease: "expo.out" }, 3.15);
  tl.fromTo("#gCenter", { opacity: 0, scale: 0.85, filter: "blur(10px)" }, { opacity: 1, scale: 1, filter: "blur(0px)", duration: 0.4, ease: "expo.out" }, 3.1);
  tl.to("#strike", { scaleX: 1, duration: 0.25, ease: "power2.out" }, 3.45);
  tl.set("#gGhost", { opacity: 1 }, 3.55);
  tl.to(g, { f: fNew, duration: 1.0, ease: "power3.out", onUpdate: drawGauge }, 3.55);
  tl.fromTo(price, { v: 4900 }, { v: 10400, duration: 1.0, ease: "power3.out", onUpdate: () => { newNum.textContent = fa(Math.round(price.v / 100) * 100); } }, 3.55);
  tl.fromTo("#newNum", { scale: 1 }, { scale: 1.08, duration: 0.14, yoyo: true, repeat: 1, ease: "power2.out", immediateRender: false }, 4.42);
  tl.fromTo("#gFillGlow", { opacity: 0.55 }, { opacity: 1, duration: 0.25, yoyo: true, repeat: 1, ease: "sine.inOut", immediateRender: false }, 4.4);
  drawGauge();

  // ---------- 6) chart: a week of prices, jagged like a market chart, red neon ----------
  const N = 150, CX0 = 110, CX1 = 820, VMIN = 4500, VMAX = 10800, CY0 = 224, CY1 = 26;
  const cy = v => CY0 - (v - VMIN) / (VMAX - VMIN) * (CY0 - CY1);
  const rnd = (() => { let sd = 11; return () => { sd = (sd * 1664525 + 1013904223) >>> 0; return sd / 4294967296; }; })();
  const pts = []; let noise = 0;
  for (let i = 0; i < N; i++) {
    const t = i / (N - 1), trend = 4900 + 5500 * Math.pow(t, 1.15);
    noise = noise * 0.82 + (rnd() - 0.5) * 270;
    const v = i === 0 ? 4900 : i === N - 1 ? 10400 : trend + noise * (1 - Math.abs(2 * t - 1) * 0.3);
    pts.push([CX0 + (CX1 - CX0) * t, cy(v)]);
  }
  const lineD = "M" + pts.map(p => p[0].toFixed(1) + " " + p[1].toFixed(1)).join(" L");
  ["lineP", "glow1", "glow2"].forEach(id => document.getElementById(id).setAttribute("d", lineD));
  document.getElementById("areaP").setAttribute("d", `${lineD} L${CX1} 228 L${CX0} 228 Z`);
  [4900, 7650, 10400].forEach(v => { const tx = document.createElementNS(SVGNS, "text"); tx.setAttribute("x", 98); tx.setAttribute("y", cy(v) + 8); tx.textContent = fa(v); document.getElementById("yLab").appendChild(tx); });
  const ch = { p: 0 }, revealR = document.getElementById("revealR"), head = document.getElementById("head"), headGlow = document.getElementById("headGlow");
  function drawChart() {
    const x = CX0 + (CX1 - CX0) * ch.p; revealR.setAttribute("width", x + 4);
    const i = Math.min(N - 1, Math.round(ch.p * (N - 1))), on = ch.p > 0 && ch.p < 1;
    head.setAttribute("cx", pts[i][0]); head.setAttribute("cy", pts[i][1]); headGlow.setAttribute("cx", pts[i][0]); headGlow.setAttribute("cy", pts[i][1]);
    head.style.opacity = on ? 1 : 0; headGlow.style.opacity = on ? 1 : 0;
  }
  tl.fromTo("#chartWrap", { opacity: 0, y: 40 }, { opacity: 1, y: 0, duration: 0.4, ease: "expo.out" }, 4.45);
  tl.fromTo(ch, { p: 0 }, { p: 1, duration: 1.1, ease: "power1.inOut", onUpdate: drawChart }, 4.6);
  tl.fromTo("#badge", { opacity: 0, scale: 0.5, filter: "blur(8px)" }, { opacity: 1, scale: 1, filter: "blur(0px)", duration: 0.45, ease: "back.out(2.2)" }, 5.55);
  tl.fromTo("#glow2", { opacity: 0.55 }, { opacity: 0.95, duration: 0.35, yoyo: true, repeat: 1, ease: "sine.inOut", immediateRender: false }, 6.1);
  drawChart();
  // ---------- 7) light sweep across the car ----------
  tl.fromTo("#sweep", { backgroundPosition: "100% 0" }, { backgroundPosition: "0% 0", duration: 0.8, ease: "power2.inOut" }, 6.05);
  tl.fromTo("#carWrap", { scale: 1 }, { scale: 1.035, duration: 1.0, ease: "sine.inOut", immediateRender: false }, 6.0);

  place();
  window.__timelines = window.__timelines || {};
  window.__timelines["main"] = tl;
</script>
</body>
</html>
```


---

## File: templates/sting/assets/img/parts.json

```json
{
 "x": {
  "x": 102,
  "y": 98,
  "w": 600,
  "h": 605
 },
 "right": {
  "x": 669,
  "y": 187,
  "w": 131,
  "h": 426
 },
 "bottom": {
  "x": 195,
  "y": 668,
  "w": 415,
  "h": 131
 },
 "left": {
  "x": 4,
  "y": 187,
  "w": 130,
  "h": 426
 },
 "top": {
  "x": 192,
  "y": 3,
  "w": 420,
  "h": 123
 },
 "emblem": {
  "w": 914,
  "h": 913
 },
 "text": {
  "w": 1476,
  "h": 188
 }
}
```


---

## File: templates/sting/hyperframes.json

```json
{
  "$schema": "https://hyperframes.heygen.com/schema/hyperframes.json",
  "registry": "https://raw.githubusercontent.com/heygen-com/hyperframes/main/registry",
  "paths": {
    "blocks": "compositions",
    "components": "compositions/components",
    "assets": "assets"
  },
  "media": {
    "autoProxy": true
  },
  "authoringSkill": "hyperframes"
}
```


---

## File: templates/sting/index.html

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=1080, height=1920" />
<script src="assets/js/gsap.min.js"></script>
<style>
  /* TECH DRIVE intro sting, 2.6 s, 1080×1920. "Night showroom": black into #163335 haze.
     The chrome X spins in, the four arcs fly in from four sides and lock around it, a light sweep runs across the chrome,
     the emblem slides left and shrinks while «TECH DRIVE» is revealed behind a moving glint, a headlight streak passes. */
  * { margin: 0; padding: 0; box-sizing: border-box; }
  html, body { width: 1080px; height: 1920px; overflow: hidden; background: #000; }
  #root { position: relative; width: 1080px; height: 1920px; overflow: hidden; background: #000; }
  #haze { position: absolute; inset: 0;
          background: radial-gradient(ellipse 75% 45% at 50% 46%, rgba(22,51,53,0.95) 0%, rgba(22,51,53,0.35) 45%, rgba(0,0,0,0) 75%),
                      linear-gradient(180deg, #000 0%, #071214 50%, #000 100%); }
  #grid { position: absolute; inset: -40px; opacity: 0.08;
          background-image: linear-gradient(rgba(120,220,210,0.6) 1px, transparent 1px), linear-gradient(90deg, rgba(120,220,210,0.6) 1px, transparent 1px);
          background-size: 90px 90px;
          -webkit-mask-image: radial-gradient(ellipse 60% 40% at 50% 47%, #000 0%, transparent 75%); mask-image: radial-gradient(ellipse 60% 40% at 50% 47%, #000 0%, transparent 75%); }
  #beam { position: absolute; left: 340px; top: -200px; width: 400px; height: 1400px; opacity: 0;
          background: linear-gradient(180deg, rgba(150,240,230,0.22), rgba(150,240,230,0) 85%); filter: blur(30px); transform-origin: 50% 0; }
  #glow { position: absolute; left: 540px; top: 860px; width: 0; height: 0; }
  #glow div { position: absolute; left: -380px; top: -380px; width: 760px; height: 760px; border-radius: 50%;
              background: radial-gradient(circle, rgba(57,208,195,0.28) 0%, rgba(57,208,195,0) 65%); opacity: 0; }

  #emb { position: absolute; left: 0; top: 0; width: 914px; height: 913px; transform-origin: 0 0; }
  .pc { position: absolute; display: block; }
  #sweep { position: absolute; left: 0; top: 0; width: 914px; height: 913px; mix-blend-mode: screen; opacity: 0;
           -webkit-mask-image: url(assets/img/emblem.png); mask-image: url(assets/img/emblem.png); -webkit-mask-size: 100% 100%; mask-size: 100% 100%;
           background: linear-gradient(115deg, rgba(255,255,255,0) 0%, rgba(255,255,255,0) 42%, rgba(255,255,255,0.95) 50%, rgba(190,255,248,0.6) 53%, rgba(255,255,255,0) 60%, rgba(255,255,255,0) 100%);
           background-size: 300% 100%; background-position: 100% 0; }

  #txtWrap { position: absolute; left: 321px; top: 859px; width: 644px; height: 82px; --cut: 100; clip-path: inset(-20px calc(var(--cut) * 1%) -20px 0); }
  #txt { width: 644px; height: 82px; display: block; }
  #glint { position: absolute; left: 321px; top: 836px; width: 10px; height: 128px; border-radius: 6px; opacity: 0;
           background: linear-gradient(180deg, rgba(255,255,255,0), #fff 45%, #bff8f2 55%, rgba(255,255,255,0)); box-shadow: 0 0 30px 8px rgba(120,240,230,0.55); }
  #streak { position: absolute; left: -500px; top: 1010px; width: 480px; height: 4px; border-radius: 4px; opacity: 0;
            background: linear-gradient(90deg, rgba(57,208,195,0), rgba(160,255,245,0.95) 70%, #fff); box-shadow: 0 0 22px 4px rgba(57,208,195,0.6); }
  #rule { position: absolute; left: 115px; top: 1010px; width: 850px; height: 2px; transform-origin: 0 50%; opacity: 0;
          background: linear-gradient(90deg, rgba(57,208,195,0), rgba(57,208,195,0.55) 20%, rgba(57,208,195,0.55) 80%, rgba(57,208,195,0)); }
</style>
</head>
<body>
<div id="root" data-composition-id="main" data-start="0" data-duration="2.6" data-width="1080" data-height="1920">
  <div id="haze"></div>
  <div id="grid"></div>
  <div id="beam"></div>
  <div id="glow"><div id="glowC"></div></div>

  <div id="emb">
    <img class="pc" id="pTop" src="assets/img/part-top.png" style="left:192px;top:3px;width:420px;height:123px" />
    <img class="pc" id="pBottom" src="assets/img/part-bottom.png" style="left:195px;top:668px;width:415px;height:131px" />
    <img class="pc" id="pLeft" src="assets/img/part-left.png" style="left:4px;top:187px;width:130px;height:426px" />
    <img class="pc" id="pRight" src="assets/img/part-right.png" style="left:669px;top:187px;width:131px;height:426px" />
    <img class="pc" id="pX" src="assets/img/part-x.png" style="left:102px;top:98px;width:600px;height:605px" />
    <div id="sweep"></div>
  </div>

  <div id="rule"></div>
  <div id="txtWrap"><img id="txt" src="assets/img/wordmark-text.png" alt="TECH DRIVE" /></div>
  <div id="glint"></div>
  <div id="streak"></div>
</div>
<script>
  const tl = gsap.timeline({ paused: true });
  // emblem geometry: the art is 914×913; its visual centre (the X centre) is at about (402, 400)
  const CX = 402, CY = 400;
  const at = (x, y, s) => ({ x: x - CX * s, y: y - CY * s, scale: s });
  const BIG = at(540, 860, 0.56), SMALL = at(200, 900, 0.215);

  tl.fromTo("#haze", { opacity: 0.6 }, { opacity: 1, duration: 1.2, ease: "sine.out" }, 0);
  tl.fromTo("#grid", { y: 0 }, { y: 30, duration: 2.6, ease: "none" }, 0);
  tl.fromTo("#beam", { opacity: 0, scaleY: 0.7 }, { opacity: 1, scaleY: 1, duration: 1.0, ease: "sine.out" }, 0.1);
  tl.set("#emb", BIG, 0);

  // the X spins in
  tl.fromTo("#pX", { opacity: 0, rotation: -120, scale: 0.35, filter: "blur(18px) brightness(1.6)" },
    { opacity: 1, rotation: 0, scale: 1, filter: "blur(0px) brightness(1)", duration: 0.7, ease: "expo.out", transformOrigin: "50% 50%" }, 0.05);
  // the four arcs fly in and lock
  const arcs = [["#pTop", 0, -700, -8], ["#pRight", 700, 0, 8], ["#pBottom", 0, 700, -8], ["#pLeft", -700, 0, 8]];
  arcs.forEach(([s, dx, dy, r], i) => {
    const t0 = 0.28 + i * 0.07;
    tl.fromTo(s, { opacity: 0, x: dx, y: dy, rotation: r, filter: "blur(14px)" },
      { opacity: 1, x: 0, y: 0, rotation: 0, filter: "blur(0px)", duration: 0.5, ease: "power4.out", transformOrigin: "50% 50%" }, t0);
    tl.fromTo(s, { filter: "brightness(1.9)" }, { filter: "brightness(1)", duration: 0.3, ease: "power2.out", immediateRender: false }, t0 + 0.42);
  });
  // a tiny settle of the whole emblem when the last arc locks
  tl.to("#emb", { scale: BIG.scale * 1.03, x: BIG.x - CX * BIG.scale * 0.03, y: BIG.y - CY * BIG.scale * 0.03, duration: 0.12, ease: "power2.out" }, 0.86);
  tl.to("#emb", { ...BIG, duration: 0.25, ease: "power2.inOut" }, 0.98);
  tl.fromTo("#glowC", { opacity: 0, scale: 0.6 }, { opacity: 1, scale: 1, duration: 0.6, ease: "expo.out", immediateRender: false }, 0.86);

  // the light sweep across the chrome
  tl.fromTo("#sweep", { opacity: 0, backgroundPosition: "100% 0" }, { opacity: 1, backgroundPosition: "0% 0", duration: 0.55, ease: "power2.inOut", immediateRender: false }, 0.95);
  tl.to("#sweep", { opacity: 0, duration: 0.15 }, 1.45);

  // the emblem slides left and shrinks; the wordmark is revealed behind a glint
  tl.to("#emb", { ...SMALL, duration: 0.6, ease: "power3.inOut" }, 1.25);
  tl.to("#glow", { x: -340, y: 40, duration: 0.6, ease: "power3.inOut" }, 1.25);
  tl.to("#glowC", { scale: 0.55, opacity: 0.8, duration: 0.6, ease: "power3.inOut" }, 1.25);
  tl.to("#beam", { opacity: 0.55, duration: 0.6 }, 1.25);
  tl.fromTo("#txtWrap", { "--cut": 100 }, { "--cut": 0, duration: 0.6, ease: "power3.inOut", immediateRender: false }, 1.55);
  tl.fromTo("#glint", { opacity: 0, x: 0 }, { opacity: 1, duration: 0.08, immediateRender: false }, 1.55);
  tl.fromTo("#glint", { x: 0 }, { x: 644, duration: 0.6, ease: "power3.inOut", immediateRender: false }, 1.55);
  tl.to("#glint", { opacity: 0, duration: 0.15 }, 2.12);
  tl.fromTo("#rule", { opacity: 0, scaleX: 0 }, { opacity: 1, scaleX: 1, duration: 0.6, ease: "power3.out", immediateRender: false }, 1.75);
  // a headlight streak passes along the rule
  tl.fromTo("#streak", { opacity: 0, x: 0 }, { opacity: 1, x: 1560, duration: 0.7, ease: "power2.inOut", immediateRender: false }, 1.85);
  tl.to("#streak", { opacity: 0, duration: 0.1 }, 2.48);
  // the hold breathes
  tl.to("#glowC", { opacity: 1, scale: 0.6, duration: 0.6, ease: "sine.inOut" }, 2.0);

  window.__timelines = window.__timelines || {};
  window.__timelines["main"] = tl;
</script>
</body>
</html>
```


---

## Only in the zip (images, fonts, models, libraries)

- `template/assets/img/car.png` (375 KB)
- `template/assets/img/emblem.png` (414 KB)
- `template/assets/img/part-bottom.png` (48 KB)
- `template/assets/img/part-left.png` (51 KB)
- `template/assets/img/part-right.png` (51 KB)
- `template/assets/img/part-top.png` (45 KB)
- `template/assets/img/part-x.png` (227 KB)
- `template/assets/img/wordmark-text.png` (269 KB)
- `template/assets/js/gsap.min.js` (71 KB)
- `templates/logo-zoom-b/assets/img/car.png` (375 KB)
- `templates/logo-zoom-b/assets/img/emblem.png` (414 KB)
- `templates/logo-zoom-b/assets/img/part-bottom.png` (48 KB)
- `templates/logo-zoom-b/assets/img/part-left.png` (51 KB)
- `templates/logo-zoom-b/assets/img/part-right.png` (51 KB)
- `templates/logo-zoom-b/assets/img/part-top.png` (45 KB)
- `templates/logo-zoom-b/assets/img/part-x.png` (227 KB)
- `templates/logo-zoom-b/assets/img/wordmark-text.png` (269 KB)
- `templates/logo-zoom-b/assets/js/gsap.min.js` (71 KB)
- `templates/logo-zoom/assets/img/car.png` (375 KB)
- `templates/logo-zoom/assets/img/emblem.png` (414 KB)
- `templates/logo-zoom/assets/img/part-bottom.png` (48 KB)
- `templates/logo-zoom/assets/img/part-left.png` (51 KB)
- `templates/logo-zoom/assets/img/part-right.png` (51 KB)
- `templates/logo-zoom/assets/img/part-top.png` (45 KB)
- `templates/logo-zoom/assets/img/part-x.png` (227 KB)
- `templates/logo-zoom/assets/img/wordmark-text.png` (269 KB)
- `templates/logo-zoom/assets/js/gsap.min.js` (71 KB)
- `templates/sting/assets/img/emblem.png` (414 KB)
- `templates/sting/assets/img/part-bottom.png` (48 KB)
- `templates/sting/assets/img/part-left.png` (51 KB)
- `templates/sting/assets/img/part-right.png` (51 KB)
- `templates/sting/assets/img/part-top.png` (45 KB)
- `templates/sting/assets/img/part-x.png` (227 KB)
- `templates/sting/assets/img/wordmark-text.png` (269 KB)
- `templates/sting/assets/js/gsap.min.js` (71 KB)
