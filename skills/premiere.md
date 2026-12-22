# /premiere

> Deliver a finished HyperFrames reel as a layered Adobe Premiere Pro project the user can open and edit - the presenter's original file on V1, each motion group as a transparent ProRes 4444 MOV, the lockup and the captions on their own tracks (plus an SRT), and the voice, music and effects on separate audio tracks, all placed by one FCP7 XML (File > Import). Use when the user asks for "خروجی پریمیر", "پروژه‌ی پریمیر", "لایه‌لایه", a Premiere/XML export, or wants to edit the reel further in Premiere. Also read it BEFORE building any reel that will need this export, because the composition must be built in layer groups.

Complete text of this skill: its SKILL.md, 1 more guide(s) and 5 code file(s). To install it with images and libraries: [premiere.zip](https://mikaeelroghanian-spec.github.io/Prompt-generator/skills/premiere.zip), unzip into the skills folder.

## SKILL.md

# Premiere: a layered, editable timeline

Motion made in HTML can't become native Premiere graphics. So the delivery is: original media + one transparent video per layer group + one XML that stacks them in the right order and time.

| Track | Content | Source |
|---|---|---|
| V1 | the presenter, original file | copied, untouched |
| V2…Vn | each motion group, transparent MOV (ProRes 4444, `yuva444p12le`), full length, transparent where the group is idle | `render --format mov --variables '{"layer":"<group>"}'` |
| V(n+1) | the lockup | same, `layer: lockup` |
| top | the captions + `captions.srt` | same, `layer: captions` |
| A1 | the voice | the presenter file |
| A2, A3 | music, effects | `audio/music.wav`, `audio/sfx.wav` |

Tested on 2026-12-11 (5 s Nano Banana peel shot): the layers stacked in ffmpeg match the full render frame for frame. Opening the XML in Premiere was not yet confirmed by the user. If something fails in Premiere, record the fix here.

## 1. Build the reel in layer groups (do this from the start)

One composition, groups with class `g g-<name>`, and a layer switch read from a HyperFrames variable. Full working project (with its media): `examples/layered-reel/index.html`.

```html
<html lang="fa" data-composition-variables='[{"id":"layer","type":"string","label":"Layer","default":"all"}]'>
<style>
  #root { background: #04030e; }                                   /* layer=all: the normal video */
  #root[data-layer]:not([data-layer="all"]) { background: transparent; }
  #root[data-layer]:not([data-layer="all"]) .g { display: none; }
  /* the show rule MUST be stronger than the hide rule (.g.g-x + !important).
     With a plain `.g-x` selector every layer rendered empty. */
  #root[data-layer="peel"] .g.g-peel,
  #root[data-layer="lockup"] .g.g-lockup,
  #root[data-layer="captions"] .g.g-captions { display: block !important; }
</style>
<div id="root" data-composition-id="main" ...>
  <div class="g g-v1 full"><video class="clip" src="presenter.mp4" data-has-audio="true" ...></video></div>
  <div class="g g-peel full"> stage, clip cards, chips, a MUTED presenter copy if this group transforms her </div>
  <div class="g g-lockup full"> lockup </div>
  <div id="capWrap" class="g g-captions"> captions </div>
  <audio id="sfx1" ...></audio>
</div>
<script>
  const vars = (window.__hyperframes && window.__hyperframes.getVariables) ? window.__hyperframes.getVariables() : {};
  document.getElementById("root").dataset.layer = vars.layer || "all";
  // ... timeline ...
</script>
```

Rules:
- 4–8 groups: presenter, 1–4 motion groups (by scene or by kind), lockup, captions. Each becomes one track.
- A group that **transforms the presenter** (split panel, layer peel, punch-in inside a panel) contains its own **muted** copy of the presenter video with the same timing, and is **hidden until the transform starts**: `tl.fromTo("#gPeel",{opacity:0},{opacity:1,duration:0.01,immediateRender:true}, P)`. At that frame the copy equals V1, so the hand-off is invisible and V1 stays editable before it.
- Full-frame presenter moments: V1 shows, overlays above it are transparent.
- The voice comes only from V1's `<video data-has-audio="true">`. Sound effects are `<audio>` in the root, and also exported as one WAV.

## 2. Export (after the user approves the final MP4)

From the project folder (`<SKILLS>` = the skills folder):

1. Render every group except V1:
   ```
   node <SKILLS>/hyperframes/scripts/plugin-cli.mjs render --format mov -w 1 --variables "{\"layer\":\"captions\"}" -o premiere/layers/captions-raw.mov
   ```
   On PowerShell, escape the inner quotes as `{\"layer\":\"captions\"}` inside a double-quoted string.
2. The MOVs contain an audio track. Strip it: `ffmpeg -i x-raw.mov -an -c:v copy x.mov`, then delete the raw file.
3. **Check every layer:** composite on magenta at 2–3 moments:
   `ffmpeg -f lavfi -i color=c=0xff00ff:s=1080x1920:d=1 -ss T -i x.mov -filter_complex "[0][1]overlay=format=auto,scale=270:-1" -frames:v 1 x-T.png`
   You should see transparency where the group is idle and content where it acts.
   **Check the stack:** overlay all layers on the presenter in track order, encode, and compare frames with the final MP4. They must match.
4. Copy into `premiere/media/`: the presenter, `music.wav`, `sfx.wav` (or the individual effects).
5. Write `premiere/captions.srt` (UTF-8 with BOM): one cue per caption group, the script's exact words.
6. Copy `scripts/make_premiere_xml.py` to `premiere/` and write `premiere/manifest.json`:
   ```json
   {"name":"<reel>-v3","fps":30,"width":1080,"height":1920,
    "video_tracks":[
      [{"file":"media/presenter.mp4","start":0,"audio":true}],
      [{"file":"layers/peel.mov","start":0}],
      [{"file":"layers/lockup.mov","start":0}],
      [{"file":"layers/captions.mov","start":0}]],
    "audio_tracks":[[{"file":"media/music.wav","start":0}],[{"file":"media/sfx.wav","start":0}]]}
   ```
   Paths are relative to the manifest. Clip fields: `file`, `start` (s on the timeline), `in` (s into the file), `dur`, `audio` (true = its sound goes on A1). V1 is the first list.
7. `python premiere/make_premiere_xml.py premiere/manifest.json` → `premiere/<name>.xml`.

## 3. Tell the user (in Persian, short)
- In Premiere: **File → Import → `<name>.xml`**. A sequence appears with all tracks.
- If Premiere says media is missing (the folder was moved or copied to another computer), point it to one file in `premiere/`; it finds the rest.
- What is editable: the presenter (cut, colour, punch-ins in A-mode moments), timing of every layer, the audio levels, the captions (SRT to retype). What is baked: the motion inside each MOV.
- Size: an opaque 5 s ProRes layer is about 145 MB; mostly transparent layers are much smaller.

## Fully layered mode (the user's preference: every element on its own layer)
When the user wants to edit everything in Premiere, don't group. One element = one clip:
- **Presenter:** the original file only (V1, segments after cuts, linked). Where she is scaled into a panel, the original file again on V2 with Motion (scale, position, crop, keyframes). Only what Premiere can't do (rounded corners, glow, 3D peel) goes as a separate transparent frame or mask layer above.
- **Each clip / B-roll:** the original clip file on its own track with Motion and keyframes (not baked). Its frame and glow go as a separate transparent layer.
- **Each motion element** (each chip, icon, counter, chart, 3D object, transition): its own ProRes 4444 MOV, trimmed to its own lifetime (render with the layer switch, then `ffmpeg -ss A -to B -c copy -an`; ProRes is intra-frame, so the cut is exact).
- **Static elements** (lockup, panel frames, still backgrounds): transparent PNG still clips (an animated entrance = a short MOV, then the PNG).
- **Captions:** one transparent MOV per caption group, plus `captions.srt` and `captions.txt`.
- **Audio:** the voice on A1, music on A2 (one clip per section if built in sections), **each sound effect as its own clip** on A3/A4 alternating.
- **Tracks (bottom → top):**
  - V1 presenter;
  - V2 presenter in panels;
  - V3 stage;
  - V4–V5 clips;
  - V6 frames;
  - V7–V9 motion elements;
  - V10 captions;
  - V11 lockup.
- Render at the original's fps (`--fps`), compute times in frames, and give every clip a readable name. Use markers for anything the user must supply.
- `make_premiere_xml.py` handles media clips. Extend a copy for still images (give `dur`, since ffprobe has no duration), clip names, `<enabled>`, markers and the Basic Motion and Opacity filters with keyframes.
- **Before the full export,** build a 5-second test XML with one of each kind and get the user's confirmation that it opens correctly in Premiere. Motion values (centre units, scale) can import differently.
- The ready-to-paste Persian prompt for this mode: `C:\claude\prompts\premiere-layered-export.md` (on the user's machines).

## Pitfalls
- Hide/show CSS specificity (above): verify with the magenta check before writing the XML.
- Do not render more than `-w 2` on low-RAM machines.
- Premiere's own captions may draw Persian differently; the captions MOV is the one that looks right.
- Never put the voice in more than one layer.


---

## File: NOT-INCLUDED.md

# Files left out of the public copy

The skill's method and code are complete. Put your own file with the same name in the same place before you render an example that uses it.

- `premiere/examples/layered-reel/assets/video/layers.mp4`: video (presenter footage, clips of others, or a large preview)
- `premiere/examples/layered-reel/assets/video/pres.mp4`: video (presenter footage, clips of others, or a large preview)
- `premiere/examples/layered-reel/assets/video/screen2x.mp4`: video (presenter footage, clips of others, or a large preview)


---

## File: examples/layered-reel/assets/css/dg.css

```css
/* Digiato template base: fonts, frame, lower-third caption. Theme colours come from the variables on #root. */
@font-face { font-family: "Vazirmatn"; src: url("../fonts/Vazirmatn-Bold.woff2") format("woff2"); font-weight: 700; }
@font-face { font-family: "Vazirmatn"; src: url("../fonts/Vazirmatn-Black.woff2") format("woff2"); font-weight: 900; }
* { margin: 0; padding: 0; box-sizing: border-box; }
html, body { width: 1080px; height: 1920px; overflow: hidden; }
#root { position: relative; width: 1080px; height: 1920px; overflow: hidden; background: var(--bg, #000); }
.full { position: absolute; inset: 0; }
/* Main action zone 36..1044 x 219..1467. Caption sits in the lower third of it. */
#capWrap { position: absolute; inset: 0; z-index: 20; }
#cap { position: absolute; left: 60px; right: 60px; top: 1250px; text-align: center; direction: rtl;
       font-family: "Vazirmatn", sans-serif; font-weight: 900; font-size: 68px; line-height: 1.35;
       color: var(--cap-color, #fff); text-shadow: var(--cap-shadow, none); }
#cap .w { display: inline-block; margin: 0 8px; position: relative; isolation: isolate; }
#cap .k { padding: 0 22px; color: var(--pill-color, #fff); }
/* Brand lockup: always the same place, centred in the top band (logo right, name + tagline left, RTL). */
#lockup { position: absolute; left: 0; right: 0; top: 78px; height: 96px; display: flex; justify-content: center;
          align-items: center; gap: 22px; direction: rtl; z-index: 15; }
#lockup img { width: 86px; height: 87px; display: block; }
#lockup .lw { font-family: "Vazirmatn", sans-serif; font-weight: 900; font-size: 50px; line-height: 1.05; color: var(--lock-word, #2f7fe0); }
#lockup .lt { font-family: "Vazirmatn", sans-serif; font-weight: 700; font-size: 25px; line-height: 1.3; color: var(--lock-tag, #5b636d); }
#cap .k .pill { position: absolute; inset: 6px 0 2px 0; border-radius: 18px; background: var(--pill-bg, #189FF4);
                z-index: -1; box-shadow: var(--pill-shadow, none); }
```


---

## File: examples/layered-reel/assets/js/dg.js

```js
/* Digiato template helpers (shared by every theme). Deterministic: everything is a function of timeline time. */
(function () {
  // seeded random (mulberry32)
  window.dgRng = function (seed) {
    let s = seed | 0;
    return function () {
      s = (s + 0x6d2b79f5) | 0;
      let t = Math.imul(s ^ (s >>> 15), 1 | s);
      t = (t + Math.imul(t ^ (t >>> 7), 61 | t)) ^ t;
      return ((t ^ (t >>> 14)) >>> 0) / 4294967296;
    };
  };

  // Drive a canvas painter from the timeline. A property SETTER is used, not onUpdate:
  // gsap's seek() suppresses events, so onUpdate would freeze the canvas on render.
  window.dgDriver = function (tl, dur, draw) {
    const d = { _t: 0 };
    Object.defineProperty(d, "t", {
      get() { return this._t; },
      set(v) { this._t = v; draw(v); },
    });
    tl.to(d, { t: dur, duration: dur, ease: "none" }, 0);
    draw(0);
  };

  // Brand lockup in the top band: logo turns in, name and tagline slide out from it.
  window.dgLockup = function (tl, at) {
    tl.fromTo("#lockup img", { opacity: 0, rotation: -90, scale: 0.6 }, { opacity: 1, rotation: 0, scale: 1, duration: 0.6, ease: "expo.out" }, at);
    tl.fromTo("#lockup .lw", { opacity: 0, x: 30 }, { opacity: 1, x: 0, duration: 0.5, ease: "expo.out" }, at + 0.15);
    tl.fromTo("#lockup .lt", { opacity: 0, x: 30 }, { opacity: 1, x: 0, duration: 0.5, ease: "expo.out" }, at + 0.25);
  };

  // Lower-third caption: words come in one by one (blur + rise), the key word's pill wipes in.
  // words: array of element ids in reading order; pill: id of the key word's pill or null.
  window.dgCaption = function (tl, words, start, step, pill, pillWordIndex) {
    words.forEach(function (w, i) {
      tl.fromTo("#" + w, { opacity: 0, y: 26, filter: "blur(8px)" },
        { opacity: 1, y: 0, filter: "blur(0px)", duration: 0.22, ease: "power3.out" }, start + i * step);
    });
    if (pill) {
      tl.fromTo("#" + pill, { scaleX: 0, transformOrigin: "100% 50%" },
        { scaleX: 1, duration: 0.25, ease: "expo.out" }, start + pillWordIndex * step + 0.05);
    }
  };
})();
```


---

## File: examples/layered-reel/hyperframes.json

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

## File: examples/layered-reel/index.html

```html
<!doctype html>
<html lang="fa" data-composition-variables='[{"id":"layer","type":"string","label":"Layer to render (all, peel, lockup, captions)","default":"all"}]'>
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=1080, height=1920" />
<script src="assets/js/gsap.min.js"></script>
<script src="assets/js/dg.js"></script>
<link rel="stylesheet" href="assets/css/dg.css" />
<style>
  /* Premiere layer test (the Nano Banana peel shot, 5 s).
     Groups (.g) = Premiere tracks. Render one group with --variables '{"layer":"<name>"}' --format mov (transparent).
     V1 presenter = the original file (not rendered) · V2 peel (opaque from the peel on) · V3 lockup · V4 captions. */
  #root { background: #04030e; --lock-word: #ffffff; --lock-tag: rgba(225,232,255,0.8); }
  #root[data-layer]:not([data-layer="all"]) { background: transparent; }
  #root[data-layer]:not([data-layer="all"]) .g { display: none; }
  #root[data-layer="peel"] .g.g-peel, #root[data-layer="lockup"] .g.g-lockup, #root[data-layer="captions"] .g.g-captions { display: block !important; }
  .full { position: absolute; left: 0; top: 0; width: 1080px; height: 1920px; }
  #presV1 video { width: 1080px; height: 1920px; display: block; }
  #stage { background: radial-gradient(ellipse 80% 50% at 50% 40%, #0b1240 0%, #060828 45%, #03020c 100%); }
  .streak { position: absolute; width: 180px; height: 1500px; background: linear-gradient(180deg, rgba(40,90,255,0) 0%, rgba(40,90,255,0.55) 45%, rgba(40,90,255,0) 100%);
            filter: blur(26px); transform-origin: 50% 50%; }
  #layers { perspective: 1700px; perspective-origin: 50% 35%; }
  .layer { position: absolute; transform-style: preserve-3d; }
  #pres { left: 0; top: 0; width: 1080px; height: 1920px; transform-origin: 50% 100%; border-radius: 0; overflow: hidden; }
  #pres video { width: 1080px; height: 1920px; display: block; }
  #presEdge { position: absolute; inset: 0; border-radius: inherit; box-shadow: inset 0 0 0 3px rgba(90,150,255,0.0); }
  .card { overflow: hidden; border-radius: 34px; background: #000;
          box-shadow: 0 40px 80px rgba(0,0,0,0.6), 0 0 0 2px rgba(110,170,255,0.55), 0 0 40px rgba(40,110,255,0.45); }
  .card video { width: 100%; height: 100%; display: block; object-fit: cover; }
  #cardL { left: 40px; top: 470px; width: 1000px; height: 562px; opacity: 0; }
  #cardS { left: 220px; top: 290px; width: 640px; height: 850px; opacity: 0; }
  .chip { position: absolute; padding: 8px 36px 16px; border-radius: 60px; border: 2px solid rgba(255,255,255,0.45);
          background: rgba(14,28,90,0.72); font-family: Vazirmatn; font-weight: 900; font-size: 54px; color: #fff; direction: rtl; white-space: nowrap;
          box-shadow: 0 16px 40px rgba(0,0,30,0.5); opacity: 0; }
  .cap { position: absolute; left: 60px; right: 60px; top: 1250px; text-align: center; direction: rtl; font-family: Vazirmatn;
         font-weight: 900; font-size: 64px; line-height: 1.35; color: #fff; text-shadow: 0 3px 14px rgba(0,0,0,0.6); }
  .cap .w { display: inline-block; margin: 0 7px; position: relative; isolation: isolate; opacity: 0; }
  .cap .k { padding: 0 20px; }
  .cap .k .pill { position: absolute; inset: 6px 0 2px 0; border-radius: 16px; background: #189FF4; z-index: -1; }
</style>
</head>
<body>
<div id="root" data-composition-id="main" data-start="0" data-duration="5" data-width="1080" data-height="1920">
  <!-- V1: the presenter, full frame, with her voice -->
  <div class="g g-v1 full" id="presV1">
    <video id="v1" class="clip" src="assets/video/pres.mp4" data-start="0" data-duration="5" data-track-index="1" data-has-audio="true"></video>
  </div>

  <!-- V2: the peel scene. Hidden until the peel starts; it carries its own (muted) copy of the presenter because it transforms her frame -->
  <div class="g g-peel full" id="gPeel">
    <div id="stage" class="full"></div>
    <div class="streak" id="s1" style="left:120px;top:-200px;"></div>
    <div class="streak" id="s2" style="left:760px;top:-260px;"></div>
    <div id="layers" class="full">
      <div class="layer" id="pres">
        <video id="vp" class="clip" src="assets/video/pres.mp4" data-start="0" data-duration="5" data-track-index="2" muted></video>
        <div id="presEdge"></div>
      </div>
      <div class="layer card" id="cardL">
        <video id="vl" class="clip" src="assets/video/layers.mp4" data-start="0.7" data-duration="4.3" data-track-index="3" muted></video>
      </div>
      <div class="layer card" id="cardS">
        <video id="vs" class="clip" src="assets/video/screen2x.mp4" data-start="3.8" data-duration="1.2" data-track-index="4" muted></video>
      </div>
    </div>
    <div class="chip" id="chBg" style="left:40px;top:420px;">پس‌زمینه</div>
    <div class="chip" id="chSub" style="right:40px;top:960px;">سوژه</div>
  </div>

  <!-- V3: the brand lockup -->
  <div class="g g-lockup full">
    <div id="lockup"><img src="assets/img/digiato-logo-hd.png" alt="Digiato" /><div><div class="lw">دیجیاتو</div><div class="lt">رسانه نسل فردا</div></div></div>
  </div>

  <!-- V4: captions -->
  <div id="capWrap" class="g g-captions">
    <div class="cap" id="c1"><span class="w" data-t="-1">روی</span><span class="w" data-t="-1">همین</span><br><span class="w" data-t="0.28">نقطه</span><span class="w k" data-t="0.55"><span class="pill"></span>ضعف</span></div>
    <div class="cap" id="c2"><span class="w" data-t="0.80">الان</span><span class="w" data-t="1.10">دیگه</span><span class="w" data-t="1.26">عین</span><span class="w k" data-t="1.48"><span class="pill"></span>فتوشاپ</span><br><span class="w" data-t="2.06">می‌تونی</span><span class="w" data-t="2.38">یه</span><span class="w" data-t="2.50">عکس رو</span></div>
    <div class="cap" id="c3"><span class="w" data-t="2.92">به</span><span class="w k" data-t="3.08"><span class="pill"></span>لایه‌های</span><span class="w" data-t="3.56">جدا</span></div>
    <div class="cap" id="c4"><span class="w" data-t="3.92">مثل</span><span class="w k" data-t="4.18"><span class="pill"></span>پس‌زمینه،</span><span class="w" data-t="4.86">سوژه</span></div>
  </div>

  <audio id="sfxPeel" class="clip" src="assets/audio/swish.wav" data-start="0.7" data-duration="0.7" data-track-index="9"></audio>
</div>
<script>
  const vars = (window.__hyperframes && window.__hyperframes.getVariables) ? window.__hyperframes.getVariables() : {};
  document.getElementById("root").dataset.layer = vars.layer || "all";

  const tl = gsap.timeline({ paused: true });
  tl.set(["#lockup img", "#lockup .lw", "#lockup .lt"], { opacity: 1 }, 0);
  tl.fromTo("#s1", { x: 0, rotation: 24, opacity: 0.8 }, { x: 60, rotation: 26, opacity: 1, duration: 5, ease: "sine.inOut" }, 0);
  tl.fromTo("#s2", { x: 0, rotation: 24, opacity: 0.7 }, { x: -50, rotation: 22, opacity: 0.9, duration: 5, ease: "sine.inOut" }, 0);

  const P = 0.78, D = 0.68;
  // the peel layer appears exactly when the peel starts (its presenter copy matches V1 at that frame, so the hand-off is invisible)
  tl.fromTo("#gPeel", { opacity: 0 }, { opacity: 1, duration: 0.01, ease: "none", immediateRender: true }, P);
  tl.fromTo("#pres", { rotationX: 0, scale: 1, y: 0, borderRadius: 0, filter: "blur(0px) brightness(1)" },
    { rotationX: 32, scale: 0.78, y: 300, borderRadius: 60, filter: "blur(2px) brightness(0.55)", duration: D, ease: "power3.inOut", immediateRender: false }, P);
  tl.fromTo("#presEdge", { boxShadow: "inset 0 0 0 3px rgba(90,150,255,0)" }, { boxShadow: "inset 0 0 0 4px rgba(90,150,255,0.9)", duration: 0.3, ease: "sine.out", immediateRender: false }, P);
  tl.to("#pres", { opacity: 0.2, filter: "blur(5px) brightness(0.5)", duration: 0.6, ease: "sine.inOut" }, P + D - 0.1);
  tl.fromTo("#cardL", { opacity: 0, y: -160, rotationX: -18, scale: 1.08, filter: "blur(10px)" },
    { opacity: 1, y: 0, rotationX: 0, scale: 1, filter: "blur(0px)", duration: D, ease: "power3.out", immediateRender: false }, P + 0.22);
  tl.to("#cardL", { scale: 1.035, duration: 2.6, ease: "sine.inOut" }, P + 0.9);
  tl.to("#cardL", { opacity: 0, scale: 0.96, filter: "blur(6px)", duration: 0.4, ease: "power2.in" }, 3.8);
  tl.fromTo("#cardS", { opacity: 0, scale: 1.05, filter: "blur(6px)" }, { opacity: 1, scale: 1, filter: "blur(0px)", duration: 0.45, ease: "power2.out", immediateRender: false }, 3.82);
  const chip = (sel, at) => tl.fromTo(sel, { opacity: 0, y: 24, filter: "blur(8px)" }, { opacity: 1, y: 0, filter: "blur(0px)", duration: 0.4, ease: "expo.out", immediateRender: false }, at);
  chip("#chBg", 4.18); chip("#chSub", 4.86);

  const groups = [...document.querySelectorAll(".cap")];
  groups.forEach((g, gi) => {
    [...g.querySelectorAll(".w")].forEach((w, wi) => { w.id = `${g.id}w${wi}`; const p = w.querySelector(".pill"); if (p) p.id = w.id + "p";
      const at = parseFloat(w.dataset.t);
      if (at < 0) tl.set(w, { opacity: 1 }, 0); else dgCaption(tl, [w.id], at, 0, p ? p.id : null, 0); });
    const nx = groups[gi + 1];
    if (nx) tl.to(g, { opacity: 0, filter: "blur(8px)", y: -14, duration: 0.18, ease: "power2.in" }, parseFloat(nx.querySelector(".w").dataset.t) - 0.2);
  });
  window.__timelines = window.__timelines || {};
  window.__timelines["main"] = tl;
</script>
</body>
</html>
```


---

## File: scripts/make_premiere_xml.py

```python
#!/usr/bin/env python3
"""Build a Premiere Pro timeline (FCP 7 XML, File > Import) from a manifest.

Usage:  python make_premiere_xml.py projects/<name>/premiere/manifest.json
Writes: <manifest folder>/<name>.xml

manifest.json (paths relative to the manifest file):
{
  "name": "nano-v1", "fps": 30, "width": 1080, "height": 1920,
  "video_tracks": [                       # V1 is the bottom track
    [ {"file": "../footage/nano.mp4", "start": 0, "audio": true} ],
    [ {"file": "layers/scene-03.mov", "start": 6.7} ],
    [ {"file": "layers/captions.mov", "start": 0} ]
  ],
  "audio_tracks": [
    [ {"file": "../audio/music.wav", "start": 0} ],
    [ {"file": "../audio/sfx.wav",   "start": 0} ]
  ]
}
Clip fields: file, start (s, on the timeline), in (s, into the file, default 0),
dur (s, default = rest of the file), audio (true = also put its sound on A1).
"""
import json
import subprocess
import sys
import urllib.parse
from pathlib import Path
from xml.sax.saxutils import escape


def probe(path):
    out = subprocess.run(
        ["ffprobe", "-v", "error", "-show_entries",
         "stream=codec_type,width,height:format=duration", "-of", "json", str(path)],
        capture_output=True, text=True, check=True).stdout
    j = json.loads(out)
    v = [s for s in j.get("streams", []) if s["codec_type"] == "video"]
    a = [s for s in j.get("streams", []) if s["codec_type"] == "audio"]
    return float(j["format"]["duration"]), (v[0] if v else None), bool(a)


def pathurl(p):
    return "file://localhost/" + urllib.parse.quote(Path(p).resolve().as_posix(), safe="/")


def rate(fps):
    return f"<rate><timebase>{fps}</timebase><ntsc>FALSE</ntsc></rate>"


class Builder:
    def __init__(self, m, base):
        self.m, self.base, self.fps = m, base, int(m.get("fps", 30))
        self.files, self.n = {}, 0

    def f(self, sec):
        return int(round(sec * self.fps))

    def file_xml(self, path):
        key = str(path.resolve()).lower()
        if key in self.files:
            return f'<file id="{self.files[key]["id"]}"/>', self.files[key]
        dur, v, has_a = probe(path)
        info = {"id": f"file-{len(self.files) + 1}", "dur": dur, "video": v, "audio": has_a}
        self.files[key] = info
        media = ""
        if v:
            media += (f"<video><samplecharacteristics><width>{v['width']}</width>"
                      f"<height>{v['height']}</height></samplecharacteristics></video>")
        if has_a:
            media += ("<audio><samplecharacteristics><depth>16</depth><samplerate>48000</samplerate>"
                      "</samplecharacteristics><channelcount>2</channelcount></audio>")
        xml = (f'<file id="{info["id"]}"><name>{escape(path.name)}</name><pathurl>{pathurl(path)}</pathurl>'
               f"{rate(self.fps)}<duration>{self.f(dur)}</duration><media>{media}</media></file>")
        return xml, info

    def clip(self, c, kind):
        path = (self.base / c["file"])
        if not path.exists():
            sys.exit(f"missing file: {path}")
        fxml, info = self.file_xml(path)
        cin = float(c.get("in", 0))
        dur = float(c.get("dur", info["dur"] - cin))
        st, en = self.f(c["start"]), self.f(c["start"] + dur)
        self.n += 1
        src = ""
        if kind == "audio":
            src = "<sourcetrack><mediatype>audio</mediatype><trackindex>1</trackindex></sourcetrack>"
        return (f'<clipitem id="clip-{self.n}"><name>{escape(path.stem)}</name><enabled>TRUE</enabled>'
                f"<duration>{self.f(info['dur'])}</duration>{rate(self.fps)}"
                f"<start>{st}</start><end>{en}</end><in>{self.f(cin)}</in><out>{self.f(cin) + en - st}</out>"
                f"{fxml}{src}</clipitem>"), en

    def build(self):
        m, end = self.m, 0
        vtracks, a1 = [], []
        for track in m["video_tracks"]:
            items = []
            for c in track:
                x, e = self.clip(c, "video")
                items.append(x)
                end = max(end, e)
                if c.get("audio"):
                    a1.append(c)
            vtracks.append("<track>" + "".join(items) + "</track>")
        atracks = []
        for track in ([a1] if a1 else []) + m.get("audio_tracks", []):
            items = []
            for c in track:
                x, e = self.clip(c, "audio")
                items.append(x)
                end = max(end, e)
            atracks.append("<track>" + "".join(items) + "</track>")
        w, h = m.get("width", 1080), m.get("height", 1920)
        fmt = (f"<format><samplecharacteristics>{rate(self.fps)}<width>{w}</width><height>{h}</height>"
               "<pixelaspectratio>square</pixelaspectratio><fielddominance>none</fielddominance>"
               "</samplecharacteristics></format>")
        return ('<?xml version="1.0" encoding="UTF-8"?>\n<!DOCTYPE xmeml>\n<xmeml version="4">'
                f'<sequence id="seq-1"><name>{escape(m["name"])}</name><duration>{end}</duration>{rate(self.fps)}'
                f"<media><video>{fmt}{''.join(vtracks)}</video>"
                f"<audio><numOutputChannels>2</numOutputChannels>{''.join(atracks)}</audio></media>"
                "</sequence></xmeml>\n")


def main():
    if len(sys.argv) != 2:
        sys.exit(__doc__)
    mpath = Path(sys.argv[1]).resolve()
    m = json.loads(mpath.read_text(encoding="utf-8"))
    out = mpath.parent / f"{m['name']}.xml"
    out.write_text(Builder(m, mpath.parent).build(), encoding="utf-8")
    print("written:", out)


if __name__ == "__main__":
    main()
```


---

## Only in the zip (images, fonts, models, libraries)

- `examples/layered-reel/assets/audio/swish.wav` (131 KB)
- `examples/layered-reel/assets/fonts/Vazirmatn-Black.woff2` (49 KB)
- `examples/layered-reel/assets/fonts/Vazirmatn-Bold.woff2` (49 KB)
- `examples/layered-reel/assets/img/digiato-logo-hd.png` (125 KB)
- `examples/layered-reel/assets/js/gsap.min.js` (71 KB)
