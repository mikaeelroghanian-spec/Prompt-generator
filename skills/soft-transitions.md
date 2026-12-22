# /soft-transitions

> The soft, clean transitions the user approved for Digiato presenter reels, with working HyperFrames/GSAP code - the layer peel (the presenter's frame tilts back into a panel and a clip arrives as a new layer), the reverse, a clip-to-clip crossfade with scale and blur, panel slides, the silent line that opens into a stage, and radial/linear mask reveals (white to notebook). All sit on pauses between sentences. Use when a reel needs transitions between the presenter, motion and clips, or the user asks for "ترنزیشن نرم و تمیز".

Complete text of this skill: its SKILL.md, 1 more guide(s) and 11 code file(s). To install it with images and libraries: [soft-transitions.zip](https://mikaeelroghanian-spec.github.io/Prompt-generator/skills/soft-transitions.zip), unzip into the skills folder.

## SKILL.md

# Soft transitions

The user's bar: «تمیز و نرم و زیبا». No flashes, glitches, whip-pans or hard cuts mid-word. One family per reel: one signature move plus 2–3 quiet ones. **Every transition starts on a pause** from the transcript (gap ≥ 0.25 s).

## T1: the layer peel (signature of the Nano Banana reel), A → C
`examples/layer-peel/index.html` (5 s, approved; a runnable project with its footage).
1. The presenter's full frame becomes a layer: a blue inner edge lights (`inset 0 0 0 4px rgba(90,150,255,.9)` over 0.3 s), the corners round to 60 px, it tilts back: `rotationX: 32, scale: 0.78, y: 300`, `transform-origin: 50% 100%`, inside a parent with `perspective: 1700px; perspective-origin: 50% 35%`. 0.68 s, `power3.inOut`.
2. It settles into the bottom panel **at full brightness** (the test darkened her; the user rejected that: keep her bright).
3. The clip arrives on top as a new layer from above: `y: -160, rotationX: -18, scale: 1.08, blur 10px` → flat and sharp, 0.68 s, `power3.out`, starting 0.22 s after the peel.
4. Then the card breathes (scale 1 → 1.035 over ~2.6 s, `sine.inOut`).

## T2: the reverse, C → A
The clip layer lifts away upward and fades with blur (0.4–0.5 s), the presenter panel grows back to the full frame (`rotationX → 0, scale → 1, y → 0, borderRadius → 0`), 0.65 s, `power3.inOut`.

## T3: clip → clip inside a panel
Old: `opacity 0, scale 0.96, blur 6px` in 0.4 s `power2.in`. New, 0.02 s later: from `scale 1.05, blur 6px` to sharp in 0.45 s `power2.out`. Time the clip so its key moment lands **after** the crossfade, on the spoken word.

## T4: panel slides (to a full-frame card and back)
The presenter panel slides down and out (0.5 s `power2.inOut`), the clip card grows to the stage size, then the reverse. Use only where a split can't work.

## T5: the silent line opening (ANC)
`examples/silent-line-opening/index.html` (runnable). Noise strands over the real shot flatten into one calm line across the chest; the line opens vertically into a full-motion stage in the wall's colours. Implement the opening with a mask driven by a CSS variable that GSAP animates.

## T6: soft mask reveals (Bluetooth)
`examples/bluetooth-masks-code-only.html` (the approved final Bluetooth reel; code reference only, its assets are not included). A radial mask with a wide soft edge:
```css
#bookIn  { --r: 0; mask-image: radial-gradient(circle at 50% 45%, #000 calc(var(--r)*1px - 460px), transparent calc(var(--r)*1px)); }
#bookOut { --h: 0; mask-image: radial-gradient(circle at 50% 45%, transparent calc(var(--h)*1px - 460px), #000 calc(var(--h)*1px)); }
```
`tl.to("#bookIn", {"--r": 2400, duration: 1.1, ease: "sine.inOut"})`. The 460 px soft edge is what makes it feel like paper soaking through. Linear wipes the same way with `--s` (position) and `--f` (feather). Content blurs away (6–10 px) while the mask moves. The user asked that the transition out of a white background be especially clean and soft.

## Rules
- 0.4–0.7 s for most moves; eases `power3.inOut` / `expo.out` / `sine.inOut`. No `bounce`, no `elastic`.
- Never animate a transition during a punch-in.
- Check every transition at 5 fps (`reel-review`); stills can't judge them.
- Ready-made alternatives: search `hyperframes-registry` (`catalog --query "soft blur crossfade"`), then soften to this bar.


---

## File: NOT-INCLUDED.md

# Files left out of the public copy

The skill's method and code are complete. Put your own file with the same name in the same place before you render an example that uses it.

- `soft-transitions/examples/layer-peel/assets/video/layers.mp4`: video (presenter footage, clips of others, or a large preview)
- `soft-transitions/examples/layer-peel/assets/video/pres.mp4`: video (presenter footage, clips of others, or a large preview)
- `soft-transitions/examples/layer-peel/assets/video/screen2x.mp4`: video (presenter footage, clips of others, or a large preview)
- `soft-transitions/examples/silent-line-opening/assets/video/clip.mp4`: video (presenter footage, clips of others, or a large preview)


---

## File: examples/bluetooth-masks-code-only.html

```html
<!doctype html>
<html lang="fa">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=1080, height=1920" />
<script src="assets/js/gsap.min.js"></script>
<script src="assets/js/dg.js"></script>
<link rel="stylesheet" href="assets/css/dg.css" />
<style>
  /* Bluetooth name reel. Today = سپید (light) theme; the past = the tested yellow notebook. */
  #root { --lock-word: #2f7fe0; --lock-tag: #5b636d; --bg: #f4f9fe; --cap-color: #00082F; --pill-bg: #189FF4; --pill-color: #fff; }
  .ab { position: absolute; }
  .it { position: absolute; opacity: 0; }
  .full { position: absolute; left: 0; top: 0; width: 1080px; height: 1920px; }
  img { display: block; }

  /* ---------- white world (سپید) ---------- */
  #wbg { background: radial-gradient(ellipse 80% 55% at 50% 40%, #ffffff 0%, #eef6fd 55%, #d3e6f7 100%); }
  #tex { width: 1080px; height: 1920px; mix-blend-mode: multiply; opacity: 0.85; }
  .petal { position: absolute; width: 300px; height: 300px; }
  .petal svg { width: 100%; height: 100%; display: block; }

  /* ---------- notebook world ---------- */
  #bookIn { z-index: 2; --r: 0;
    -webkit-mask-image: radial-gradient(circle at 50% 45%, #000 calc(var(--r) * 1px - 460px), transparent calc(var(--r) * 1px));
            mask-image: radial-gradient(circle at 50% 45%, #000 calc(var(--r) * 1px - 460px), transparent calc(var(--r) * 1px)); }
  #bookOut { --h: 0;
    -webkit-mask-image: radial-gradient(circle at 50% 45%, transparent calc(var(--h) * 1px - 460px), #000 calc(var(--h) * 1px));
            mask-image: radial-gradient(circle at 50% 45%, transparent calc(var(--h) * 1px - 460px), #000 calc(var(--h) * 1px)); }
  #page { position: absolute; left: -20px; top: -30px; width: 1120px; height: 1990px; background: #e6cf98; }
  #page img { width: 100%; height: 100%; }
  #scenes { z-index: 5; }
  .ink { font-family: "Vazirmatn", sans-serif; font-weight: 900; color: #3a2412; direction: rtl; white-space: nowrap; }
  .row { position: absolute; left: 0; width: 1080px; text-align: center; }
  .row > span { display: inline-block; }

  /* map print */
  #mapCard { left: 90px; top: 300px; width: 900px; height: 695px; padding: 14px; background: #f3e8cc;
             box-shadow: 0 18px 40px rgba(60,35,10,0.35), 0 2px 6px rgba(60,35,10,0.25); }
  #mapCard > img { width: 872px; height: 667px; }
  .flag { position: absolute; width: 90px; }
  .flag img { width: 90px; box-shadow: 0 6px 10px rgba(60,35,10,0.35); }
  .flag i { position: absolute; left: 37px; top: -14px; width: 16px; height: 16px; border-radius: 50%;
            background: radial-gradient(circle at 35% 35%, #e9c27a, #8a5a1c); box-shadow: 0 3px 4px rgba(60,35,10,0.4); }

  /* Harald (tested scene) */
  #hcan { position: absolute; left: 70px; top: 250px; width: 940px; height: 940px; }
  #dust { position: absolute; left: 0; top: 0; }
  /* the dark tooth (from tooth-test): pops out of the mouth and lands top-left, above its label */
  #toothW { position: absolute; left: 120px; top: 318px; width: 160px; height: 215px; opacity: 0; }
  #tooth3d { width: 160px; height: 215px; display: block; filter: drop-shadow(10px 18px 10px rgba(60,35,10,0.38)); }
  #l1 { position: absolute; left: 30px; top: 560px; width: 340px; text-align: center; font-size: 56px; }
  #quillWrap { z-index: 12; }
  #quill { position: absolute; left: 0; top: 0; width: 110px; height: 418px; transform-origin: 55px 407px; }
  #quill img { width: 100%; height: 100%; filter: drop-shadow(10px 16px 10px rgba(60,35,10,0.35)); }

  /* white-world cards */
  /* frosted glass: blur behind, thin white border, soft shadow */
  .card { position: absolute; border-radius: 38px; background: rgba(255,255,255,0.52);
          -webkit-backdrop-filter: blur(18px) saturate(1.4); backdrop-filter: blur(18px) saturate(1.4);
          border: 2px solid rgba(255,255,255,0.92);
          box-shadow: 0 30px 60px rgba(0,8,47,0.16), 0 4px 12px rgba(0,8,47,0.08), inset 0 1px 0 rgba(255,255,255,0.9); }
  #wglow { position: absolute; left: 40px; top: 160px; width: 1000px; height: 1000px; border-radius: 50%;
           background: radial-gradient(circle, rgba(83,188,251,0.42) 0%, rgba(83,188,251,0.16) 38%, rgba(83,188,251,0) 66%); }
  .cshadow { position: absolute; border-radius: 50%; background: radial-gradient(ellipse, rgba(0,8,47,0.28) 0%, rgba(0,8,47,0) 70%); }
  #kLeft { --s: 540; --f: 2;
    -webkit-mask-image: linear-gradient(to right, #000 calc(var(--s) * 1px - var(--f) * 1px), transparent calc(var(--s) * 1px + var(--f) * 1px));
            mask-image: linear-gradient(to right, #000 calc(var(--s) * 1px - var(--f) * 1px), transparent calc(var(--s) * 1px + var(--f) * 1px)); }
  .center { display: flex; align-items: center; justify-content: center; }
  .navy { font-family: "Vazirmatn", sans-serif; font-weight: 900; color: #00082F; }
  .lat { font-family: "Vazirmatn", "Segoe UI", sans-serif; font-weight: 900; color: #00082F; direction: ltr; }
  .chip { position: absolute; padding: 10px 46px 18px; border-radius: 60px; background: #189FF4; color: #fff;
          font-family: "Vazirmatn", sans-serif; font-weight: 900; font-size: 64px; direction: rtl; white-space: nowrap;
          box-shadow: 0 16px 40px rgba(24,159,244,0.35); }
  .ring { position: absolute; border-radius: 50%; border: 5px solid #189FF4; opacity: 0; }
  .stamp { position: absolute; padding: 4px 26px 10px; border: 6px solid #d8262f; border-radius: 16px; color: #d8262f;
           font-family: "Vazirmatn", sans-serif; font-weight: 900; font-size: 50px; direction: rtl; white-space: nowrap;
           display: flex; align-items: center; gap: 14px; background: rgba(255,255,255,0.55); }
  .stamp.blue { border-color: #0D93E8; color: #0D93E8; font-size: 76px; border-width: 8px; }
  .stamp.big { font-size: 60px; border-width: 8px; padding: 6px 30px 12px; }

  /* Jim Kardach printed photo */
  #jim { left: 220px; top: 330px; width: 640px; height: 523px; background: #fdfdfb;
         box-shadow: 0 26px 50px rgba(0,8,47,0.28), 0 3px 8px rgba(0,8,47,0.18); }
  #jimPh { position: absolute; left: 26px; top: 26px; width: 588px; height: 427px; overflow: hidden; }
  #jimImg { width: 588px; height: 427px; }
  .tape { position: absolute; width: 150px; height: 46px; background: rgba(238,226,196,0.82);
          box-shadow: 0 2px 4px rgba(0,0,0,0.12); }
  #bub { left: 30px; top: 380px; width: 470px; height: 200px; }
  #bubTxt { position: absolute; left: 0; top: 18px; width: 470px; text-align: center; font-size: 52px; line-height: 1.25; direction: rtl; }

  /* screen UI */
  .scr { position: absolute; border-radius: 10px; background: rgba(6,12,34,0.88); }
  #scr11 { position: absolute; left: 19.7px; top: 16.4px; width: 375.6px; height: 815.9px; border-radius: 57px; overflow: hidden;
           background: radial-gradient(ellipse 90% 50% at 50% 30%, #1a2a55 0%, #0b1226 70%); }
  #pTitle { position: absolute; left: 0; top: 70px; width: 375.6px; text-align: center; font-family: Vazirmatn; font-weight: 900;
            font-size: 58px; color: #fff; direction: rtl; }
  #pCirc { position: absolute; left: 113px; top: 175px; width: 150px; height: 150px; border-radius: 50%; background: #ffffff;
           box-shadow: 0 10px 30px rgba(0,0,0,0.35); }
  #pIcon, #pIconW { position: absolute; left: 50.5px; top: 35px; width: 49px; height: 80px; opacity: 0; }
  #pIconW { filter: brightness(0) invert(1); }
  .pRow { position: absolute; left: 18px; width: 340px; border-radius: 26px; background: rgba(255,255,255,0.09); }
  .pTxt { position: absolute; font-family: Vazirmatn; font-weight: 900; font-size: 48px; direction: rtl; white-space: nowrap; line-height: 1.3; }
  #track { position: absolute; left: 18px; top: 25px; width: 108px; height: 60px; border-radius: 40px; background: #5b6170; }
  #knob { position: absolute; left: 5px; top: 5px; width: 50px; height: 50px; border-radius: 50%; background: #fff;
          box-shadow: 0 3px 6px rgba(0,0,0,0.3); }  .paperCard { position: absolute; background: url(assets/img/harald/page.jpg) center / 1080px 1920px; border-radius: 14px;
               box-shadow: 0 18px 40px rgba(0,8,47,0.25); overflow: hidden; }

  /* captions: lower third, word by word, one key word in a pill */
  .cap { position: absolute; left: 60px; right: 60px; top: 1250px; text-align: center; direction: rtl;
         font-family: "Vazirmatn", sans-serif; font-weight: 900; font-size: 68px; line-height: 1.35;
         color: var(--cap-color, #fff); }
  .cap .w { display: inline-block; margin: 0 8px; position: relative; isolation: isolate; opacity: 0; }
  .cap .k { padding: 0 22px; color: var(--pill-color, #fff); }
  .cap .k .pill { position: absolute; inset: 6px 0 2px 0; border-radius: 18px; background: var(--pill-bg, #189FF4); z-index: -1; }
</style>
</head>
<body>
<div id="root" data-composition-id="main" data-start="0" data-duration="70.5" data-width="1080" data-height="1920">
  <!-- final mix v4 (FIX-3 score with form): narration (unchanged) + original score + 16 soft effects, -14 LUFS / -1 dBTP; stems in assets/audio and tracks/ -->
  <audio id="vo" class="clip" src="assets/audio/mix_v4.wav" data-start="0" data-duration="70.5" data-track-index="9" data-volume="1"></audio>
  <svg width="0" height="0" style="position:absolute">
    <defs>
      <mask id="mIE" maskUnits="userSpaceOnUse"><path id="kIE" d="M540 420 Q 720 560 790 830" stroke="#fff" stroke-width="30" fill="none"/></mask>
      <mask id="mIN" maskUnits="userSpaceOnUse"><path id="kIN" d="M540 420 Q 360 560 290 830" stroke="#fff" stroke-width="30" fill="none"/></mask>
      <mask id="mEN" maskUnits="userSpaceOnUse"><path id="kEN" d="M790 830 Q 540 960 290 830" stroke="#fff" stroke-width="30" fill="none"/></mask>
    </defs>
  </svg>

  <!-- ===== white world: soft studio, glass petals, rising specks ===== -->
  <div id="white" class="full" data-layout-ignore>
    <div id="wbg" class="full"></div>
    <img id="tex" class="full" src="assets/img/paper-texture.jpg" alt="" />
    <div id="wglow"></div>
    <div class="petal" id="p1" style="left:-60px;top:40px;"></div>
    <div class="petal" id="p2" style="left:760px;top:-40px;"></div>
    <div class="petal" id="p3" style="left:840px;top:780px;"></div>
    <div class="petal" id="p4" style="left:-90px;top:900px;"></div>
    <div class="petal" id="p5" style="left:120px;top:1560px;"></div>
    <div class="petal" id="p6" style="left:700px;top:1600px;"></div>
    <div class="petal" id="p7" style="left:430px;top:110px;"></div>
    <canvas id="dots" class="full" width="1080" height="1920"></canvas>
  </div>

  <!-- ===== notebook world: page + dust, revealed through a soft radial mask ===== -->
  <div id="bookIn" class="full" data-layout-ignore>
    <div id="bookOut" class="full">
      <div id="page"><img src="assets/img/harald/page.jpg" alt="" /></div>
      <canvas id="dust" width="1080" height="1920"></canvas>
    </div>
  </div>

  <div id="scenes" class="full" data-layout-allow-overlap>
    <!-- S1 hook -->
    <div id="s1" class="full">
      <div class="ring" id="r1a" style="left:280px;top:340px;width:520px;height:520px;"></div>
      <div class="ring" id="r1b" style="left:280px;top:340px;width:520px;height:520px;"></div>
      <svg class="full" viewBox="0 0 1080 1920" data-layout-ignore>
        <path id="a1p" class="arc" d="M425 640 Q 300 560 240 690" />
        <path id="a1h" class="arc" d="M660 580 Q 760 500 830 600" />
        <path id="a1l" class="arc" d="M540 790 Q 585 820 545 860" />
        <circle class="dot" id="d1p0" r="9"/><circle class="dot" id="d1p1" r="9"/>
        <circle class="dot" id="d1h0" r="9"/><circle class="dot" id="d1h1" r="9"/>
        <circle class="dot" id="d1l0" r="9"/><circle class="dot" id="d1l1" r="9"/>
      </svg>
      <div class="cshadow it" id="sh1" style="left:180px;top:1150px;width:720px;height:80px;"></div>
      <img class="it" id="bt1" src="assets/img/brand/bluetooth-blue.png" style="left:429px;top:420px;width:222px;height:360px;" alt="Bluetooth" />
      <img class="it" id="ph1" src="assets/img/devices/phone.png" style="left:30px;top:600px;width:220px;height:458px;" alt="" />
      <img class="it" id="hp1" src="assets/img/devices/headphones.png" style="left:800px;top:560px;width:250px;height:277px;" alt="" />
      <img class="it" id="lp1" src="assets/img/devices/laptop-air.png" style="left:250px;top:830px;width:580px;height:381px;" alt="" />
    </div>

    <!-- S2 map print -->
    <div class="it" id="mapCard">
      <img src="assets/img/brand/map-scandinavia.png" alt="Denmark and Norway" />
      <svg class="ab" style="left:0;top:0;" width="900" height="695" viewBox="0 0 900 695" data-layout-ignore>
        <path id="lnNO" d="M348 274 C 366 270, 384 282, 398 290" fill="none" stroke="#3a2412" stroke-width="4" stroke-linecap="round" />
        <path id="lnDK" d="M383 453 C 392 448, 402 452, 410 452" fill="none" stroke="#3a2412" stroke-width="4" stroke-linecap="round" />
        <circle id="pnNO" cx="400" cy="291" r="9" fill="#8a5a1c" stroke="#3a2412" stroke-width="3" opacity="0" />
        <circle id="pnDK" cx="412" cy="452" r="9" fill="#8a5a1c" stroke="#3a2412" stroke-width="3" opacity="0" />
      </svg>
      <div class="flag it" id="fDK" style="left:293px;top:419px;"><img src="assets/img/brand/flag-denmark.webp" alt="" /><i></i></div>
      <div class="flag it" id="fNO" style="left:258px;top:241px;"><img src="assets/img/brand/flag-norway.webp" alt="" /><i></i></div>
    </div>
    <div class="row ink" style="top:1030px;font-size:84px;"><span id="yearTxt">قرن دهم میلادی</span></div>
    <svg class="full" viewBox="0 0 1080 1920" data-layout-ignore>
      <path id="plusA" d="M540 1040 L540 1150" fill="none" stroke="#3a2412" stroke-width="12" stroke-linecap="round" />
      <path id="plusB" d="M486 1096 L596 1094" fill="none" stroke="#3a2412" stroke-width="12" stroke-linecap="round" />
    </svg>

    <!-- S3 Harald (tested) -->
    <div id="harald" class="full" style="opacity:0;">
      <canvas id="hcan" width="940" height="940"></canvas>
      <svg class="full" viewBox="0 0 1080 1920" data-layout-ignore>
        <path id="ring" d="M520 772 C 532 730, 430 716, 392 744 C 352 774, 392 832, 470 828 C 540 824, 548 770, 500 748"
              fill="none" stroke="#3a2412" stroke-width="7" stroke-linecap="round" />
        <path id="arrow" d="M230 655 C 260 700, 320 740, 384 758 M384 758 l -30 -14 M384 758 l -22 22"
              fill="none" stroke="#3a2412" stroke-width="6" stroke-linecap="round" stroke-linejoin="round" />
      </svg>
      <div id="toothW" data-layout-ignore><img id="tooth3d" src="assets/img/harald/tooth-dark.png" alt="" /></div>
      <div id="l1" class="ink it">دندان تیره</div>
      <div class="ink" style="position:absolute;left:640px;top:268px;width:400px;text-align:right;font-size:50px;"><span id="nRiv" style="display:inline-block;">طبق یه روایت</span></div>
    </div>

    <!-- S4 a thousand years later -->
    <div class="row ink it" id="year" style="top:520px;font-size:230px;line-height:1.2;">۹۵۸</div>
    <div class="row ink" style="top:860px;font-size:70px;"><span id="yNote">هزار سال بعد</span></div>

    <!-- S5 Intel, Ericsson, Nokia: each arrives large in the centre, then settles into a triangle -->
    <div id="logos" class="full">
      <svg class="full" viewBox="0 0 1080 1920" data-layout-ignore>
        <path class="dl" d="M540 420 Q 720 560 790 830" mask="url(#mIE)" />
        <path class="dl" d="M540 420 Q 360 560 290 830" mask="url(#mIN)" />
        <path class="dl" d="M790 830 Q 540 960 290 830" mask="url(#mEN)" />
      </svg>
      <div class="card center it" id="cI" style="left:375px;top:315px;width:330px;height:210px;"><img src="assets/img/brand/intel.webp" style="height:150px;" alt="Intel" /></div>
      <div class="card center it" id="cE" style="left:625px;top:725px;width:330px;height:210px;"><img src="assets/img/brand/ericsson.webp" style="height:160px;" alt="Ericsson" /></div>
      <div class="card center it" id="cN" style="left:125px;top:725px;width:330px;height:210px;"><img src="assets/img/brand/nokia.webp" style="width:260px;" alt="Nokia" /></div>
    </div>
    <div class="chip it" id="chip" style="left:0;right:0;margin:auto;width:max-content;top:1010px;">استاندارد بی‌سیم</div>

    <!-- S6 a wireless standard: laptop large in the centre, phone and headphones overlapping its edges -->
    <div id="s6" class="full">
      <div class="cshadow it" id="sh6" style="left:120px;top:1080px;width:840px;height:80px;"></div>
      <svg class="full" viewBox="0 0 1080 1920" data-layout-ignore>
        <path id="a6p" class="arc" d="M250 640 Q 200 540 140 610" />
        <path id="a6h" class="arc" d="M830 640 Q 880 540 940 650" />
        <circle class="dot" id="d6p0" r="9"/><circle class="dot" id="d6p1" r="9"/>
        <circle class="dot" id="d6h0" r="9"/><circle class="dot" id="d6h1" r="9"/>
      </svg>
      <img class="it" id="lp6" src="assets/img/devices/laptop-air.png" style="left:130px;top:560px;width:820px;height:539px;" alt="" />
      <div class="scr it" id="scr6" style="left:235px;top:567px;width:611px;height:407px;border-radius:9px;"></div>
      <img class="it" id="ph6" src="assets/img/devices/phone.png" style="left:10px;top:650px;width:240px;height:500px;" alt="" />
      <img class="it" id="hp6" src="assets/img/devices/headphones.png" style="left:790px;top:700px;width:280px;height:310px;" alt="" />
    </div>
    <!-- the Bluetooth icon: born in the middle of the triangle, then it lands on the laptop screen -->
    <img class="it" id="bt5" src="assets/img/brand/bluetooth-blue.png" style="left:478.4px;top:593px;width:123.1px;height:200px;" alt="Bluetooth" />
    <!-- S7 Jim Kardach: printed photo card -->
    <div class="it" id="jim">
      <div id="jimPh"><img id="jimImg" src="assets/img/jim-kardach.jpg" alt="Jim Kardach" /></div>
      <div class="tape" style="left:-40px;top:-8px;transform:rotate(-34deg);"></div>
      <div class="tape" style="left:530px;top:-8px;transform:rotate(32deg);"></div>
      <svg class="ab" style="left:0;top:-140px;overflow:visible;" width="640" height="663" viewBox="0 -140 640 663" data-layout-ignore>
        <path id="jRing" d="M528 238 C 532 196, 404 186, 376 222 C 350 258, 408 292, 474 288 C 528 284, 540 248, 506 216"
              fill="none" stroke="#189FF4" stroke-width="8" stroke-linecap="round" />
      </svg>
    </div>
    <div class="row navy" style="top:880px;font-size:68px;direction:rtl;"><span id="jName" class="it" style="position:relative;">جیم کارداچ</span></div>
    <div class="row navy" style="top:975px;font-size:52px;color:#4a5875;direction:rtl;"><span id="jRole" class="it" style="position:relative;">مهندس اینتل</span></div>
    <div class="it" id="bub">
      <svg class="ab" style="left:0;top:0;overflow:visible;" width="470" height="200" viewBox="0 0 470 200" data-layout-ignore>
        <path d="M40 10 H430 Q460 10 460 40 V150 Q460 180 430 180 H440 L552 222 L385 180 H40 Q10 180 10 150 V40 Q10 10 40 10 Z"
              fill="#ffffff" stroke="#189FF4" stroke-width="6" stroke-linejoin="round" />
      </svg>
      <div id="bubTxt" class="navy">اسمش رو بذاریم<br><bdi dir="ltr" style="color:#0D93E8;">Bluetooth!</bdi></div>
    </div>

    <!-- S8 like the king: two worlds side by side (notebook | white), then both become the Bluetooth icon -->
    <div id="king" class="full">
      <div id="kLeft" class="full it">
        <img src="assets/img/harald/page.jpg" style="position:absolute;left:-20px;top:-30px;width:1120px;height:1990px;" alt="" />
        <img id="kH" src="assets/img/harald/harald-ink.png" style="position:absolute;left:30px;top:380px;width:480px;height:480px;" alt="Harald" />
      </div>
      <div id="kRight" class="full">
        <div class="cshadow it" id="sh8" style="left:580px;top:1040px;width:480px;height:50px;"></div>
        <svg class="full" viewBox="0 0 1080 1920" data-layout-ignore>
          <path id="a8a" class="arc" d="M752 560 Q 785 470 830 545" />
          <path id="a8b" class="arc" d="M930 735 Q 965 760 925 800" />
          <path id="a8c" class="arc" d="M690 760 Q 650 790 700 800" />
        </svg>
        <img class="it" id="lp8" src="assets/img/devices/laptop-air.png" style="left:580px;top:760px;width:470px;height:309px;" alt="" />
        <img class="it" id="ph8" src="assets/img/devices/phone.png" style="left:590px;top:420px;width:160px;height:333px;" alt="" />
        <img class="it" id="hp8" src="assets/img/devices/headphones.png" style="left:800px;top:450px;width:240px;height:266px;" alt="" />
      </div>
      <svg class="full" viewBox="0 0 1080 1920" data-layout-ignore>
        <path id="kLine" d="M470 600 C 560 520, 600 720, 720 790" fill="none" stroke="#189FF4" stroke-width="10" stroke-linecap="round" />
      </svg>
    </div>
    <img class="it" id="bt8" src="assets/img/brand/bluetooth-blue.png" style="left:448px;top:470px;width:185px;height:300px;" alt="Bluetooth" />
    <!-- S9 a temporary name: beats that change the composition -->
    <div class="card it" id="cBT" style="left:160px;top:500px;width:760px;height:260px;">
      <div class="center" style="position:absolute;inset:0;gap:34px;direction:ltr;">
        <img src="assets/img/brand/bluetooth-blue.png" style="height:160px;" alt="" />
        <span class="lat" style="font-size:104px;">Bluetooth</span>
      </div>
      <div class="stamp big it" id="tagTmp" style="left:-40px;top:-58px;">موقت
        <svg id="tmpX" class="ab" style="left:-6px;top:-6px;overflow:visible;" width="190" height="100" viewBox="0 0 190 100"><path id="tmpStrike" d="M-6 84 L196 14" stroke="#00082F" stroke-width="9" stroke-linecap="round" fill="none"/></svg></div>
      <div class="stamp blue it" id="stD" style="left:430px;top:150px;">دائمی</div>
    </div>
    <div class="card center it" id="cPAN" style="left:40px;top:790px;width:480px;height:230px;">
      <span class="lat" style="font-size:120px;">PAN</span>
      <div class="stamp big it" id="stP" style="left:40px;top:66px;">ثبت تجاری<svg width="48" height="48" viewBox="0 0 40 40"><path d="M6 6 L34 34 M34 6 L6 34" stroke="#d8262f" stroke-width="7" stroke-linecap="round"/></svg></div>
    </div>
    <div class="card center it" id="cRW" style="left:560px;top:790px;width:480px;height:230px;">
      <span class="lat" style="font-size:84px;">RadioWire</span>
      <div class="stamp big it" id="stR" style="left:40px;top:66px;">ثبت تجاری<svg width="48" height="48" viewBox="0 0 40 40"><path d="M6 6 L34 34 M34 6 L6 34" stroke="#d8262f" stroke-width="7" stroke-linecap="round"/></svg></div>
    </div>
    <!-- S9 end / S10 climax / S11: the big logo, in the exact box the runes merge into -->
    <div class="ring" id="r9" style="left:220px;top:400px;width:640px;height:640px;"></div>
    <img class="it" id="btBig" src="assets/img/brand/bluetooth-blue.png" style="left:367.6px;top:440px;width:344.7px;height:560px;" alt="Bluetooth" />
    <div class="navy it" id="qm" style="left:760px;top:430px;font-size:200px;line-height:1;">؟</div>
    <div class="ink it" id="lH" style="left:704px;top:1020px;width:140px;text-align:center;font-size:96px;"><span id="lHs" style="display:inline-block;">ه</span></div>
    <div class="ink it" id="lB" style="left:251px;top:1020px;width:140px;text-align:center;font-size:96px;"><span id="lBs" style="display:inline-block;">ب</span></div>

    <!-- S11 every time you turn on Bluetooth: the phone (frame cut from the user's PNG, screen designed here) -->
    <div class="cshadow it" id="sh11" style="left:330px;top:1145px;width:420px;height:56px;"></div>
    <div class="it" id="ph11" style="left:333px;top:330px;width:414px;height:848px;">
      <div id="scr11">
        <div id="pTitle">بلوتوث</div>
        <div id="pCirc"><img id="pIcon" src="assets/img/brand/bluetooth-blue.png" alt="" /><img id="pIconW" src="assets/img/brand/bluetooth-blue.png" alt="" /></div>
        <div class="pRow" id="tRow" style="top:385px;height:110px;">
          <div id="track"><div id="knob"></div></div>
          <div class="pTxt" id="tOff" style="right:24px;top:22px;color:#8d96aa;">خاموش</div>
          <div class="pTxt" id="tOn" style="right:24px;top:22px;color:#fff;opacity:0;">روشن</div>
        </div>
        <div class="pRow it" id="dRow" style="top:525px;height:120px;">
          <img src="assets/img/devices/headphones.png" style="position:absolute;right:22px;top:16px;width:80px;height:88px;" alt="" />
          <div class="pTxt" style="right:120px;top:24px;color:#fff;">هدفون</div>
        </div>
        <div class="row it" id="stat" style="left:0;width:375.6px;top:670px;font-family:Vazirmatn;font-weight:900;font-size:50px;color:#35d07f;direction:rtl;">متصل شد</div>
      </div>
      <img src="assets/img/devices/phone-frame-cut.png" style="position:absolute;left:0;top:0;width:414px;height:848px;" alt="" />
    </div>
    <svg class="full" viewBox="0 0 1080 1920" data-layout-ignore>
      <path id="a11" class="arc" d="M755 800 Q 800 700 870 760" />
      <circle class="dot" id="d11a" r="9"/><circle class="dot" id="d11b" r="9"/>
    </svg>
    <img class="it" id="hp11" src="assets/img/devices/headphones.png" style="left:800px;top:730px;width:240px;height:266px;" alt="" />
    <div class="paperCard it" id="hCard2" style="left:40px;top:300px;width:260px;height:260px;">
      <img src="assets/img/harald/harald-ink.png" style="position:absolute;left:8px;top:8px;width:244px;height:244px;" alt="Harald" />
    </div>
    <div class="navy it" id="hName" style="left:0px;top:585px;width:340px;text-align:center;font-size:48px;direction:rtl;white-space:nowrap;">هارالد بلوتوث</div>
    <!-- S12 close -->
    <div class="ring" id="dr1" style="left:290px;top:372px;width:500px;height:500px;"></div>
    <div class="ring" id="dr2" style="left:290px;top:372px;width:500px;height:500px;"></div>
    <img class="it" id="dlogo" src="assets/img/digiato-logo-hd.png" style="left:340px;top:420px;width:400px;height:405px;" alt="Digiato" />
    <img class="it" id="c12a" src="assets/img/devices/phone.png" style="left:120px;top:500px;width:110px;height:229px;" alt="" />
    <img class="it" id="c12b" src="assets/img/devices/headphones.png" style="left:830px;top:530px;width:150px;height:166px;" alt="" />
    <img class="it" id="c12c" src="assets/img/devices/laptop-air.png" style="left:410px;top:930px;width:260px;height:171px;" alt="" />
  </div>

  <!-- S10 the runes: ᚼ (h) and ᛒ (b), drawn in the exact box of bluetooth-blue.png (viewBox = its pixels) -->
  <div id="runes" class="full" style="z-index:6;" data-layout-ignore>
    <svg id="runeH" class="ab" style="left:367.6px;top:440px;overflow:visible;" width="344.7" height="560" viewBox="0 0 453 736">
      <path class="rp" id="h1" d="M243 60 L243 676" />
      <path class="rp" id="h2" d="M18.2 167.4 L419.4 522.4" />
      <path class="rp" id="h3" d="M18.2 568.6 L419.4 213.6" />
    </svg>
    <svg id="runeB" class="ab" style="left:367.6px;top:440px;overflow:visible;" width="344.7" height="560" viewBox="0 0 453 736">
      <path class="rp" id="b1" d="M243 676 L243 60 L419.4 213.6 L243 368 L419.4 522.4 Z" stroke-linejoin="miter" />
    </svg>
  </div>

  <div id="quillWrap" class="full" style="opacity:0;" data-layout-ignore><div id="quill"><img src="assets/img/harald/quill.svg" alt="" /></div></div>
  <div id="lockup"><img src="assets/img/digiato-logo-hd.png" alt="Digiato" /><div><div class="lw">دیجیاتو</div><div class="lt">رسانه نسل فردا</div></div></div>

  <!-- captions: every word carries its narration time (data-t) -->
  <div id="capWrap" data-layout-allow-caption-zone>
    <div class="cap" id="c1"><span class="w" data-t="0.05">تا</span><span class="w" data-t="0.34">حالا</span><span class="w" data-t="0.52">فکر کردی</span><br><span class="w" data-t="1.00">اسم</span><span class="w k" data-t="1.36"><span class="pill"></span>بلوتوث</span><span class="w" data-t="1.80">از</span><span class="w" data-t="2.08">کجا</span><span class="w" data-t="2.44">اومده؟</span></div>
    <div class="cap" id="c2"><span class="w" data-t="3.06">ماجرا</span><span class="w" data-t="3.16">برمی‌گرده</span><br><span class="w" data-t="4.04">به</span><span class="w k" data-t="4.10"><span class="pill"></span>قرن دهم</span><span class="w" data-t="4.74">میلادی</span></div>
    <div class="cap" id="c3"><span class="w" data-t="5.30">زمانی که</span><span class="w" data-t="5.80">پادشاهی</span><span class="w" data-t="6.44">به اسم</span><br><span class="w" data-t="6.74">هارالد</span><span class="w k" data-t="7.24"><span class="pill"></span>بلوتوث</span></div>
    <div class="cap" id="c4"><span class="w" data-t="7.66">تونست</span><span class="w" data-t="7.92">قلمروهای</span><span class="w" data-t="8.56">دانمارک</span><br><span class="w" data-t="9.00">و</span><span class="w" data-t="9.08">نروژ</span><span class="w" data-t="9.42">رو با هم</span><span class="w k" data-t="9.68"><span class="pill"></span>متحد کنه</span></div>
    <div class="cap" id="c5"><span class="w" data-t="10.44">طبق</span><span class="w" data-t="10.74">یه روایت</span><span class="w" data-t="11.20">مشهور،</span><br><span class="w" data-t="11.82">لقب</span><span class="w k" data-t="12.10"><span class="pill"></span>بلوتوث</span></div>
    <div class="cap" id="c6"><span class="w" data-t="12.58">به خاطر</span><span class="w" data-t="12.92">یکی از</span><br><span class="w" data-t="13.26">دندون‌های</span><span class="w k" data-t="13.86"><span class="pill"></span>تیره‌رنگ</span></div>
    <div class="cap" id="c7"><span class="w" data-t="14.34">این</span><span class="w k" data-t="14.50"><span class="pill"></span>پادشاه</span><br><span class="w" data-t="15.08">بهش داده</span><span class="w" data-t="15.48">شده بود</span></div>
    <div class="cap" id="c8"><span class="w" data-t="15.92">اما</span><span class="w" data-t="16.22">حدود</span><br><span class="w k" data-t="16.50"><span class="pill"></span>هزار سال</span><span class="w" data-t="17.18">بعد</span></div>
    <div class="cap" id="c9"><span class="w" data-t="17.44">یه گروه</span><span class="w" data-t="17.76">از</span><span class="w k" data-t="17.90"><span class="pill"></span>مهندسان</span><br><span class="w" data-t="18.46">اینتل،</span><span class="w" data-t="18.98">اریکسون</span><span class="w" data-t="19.40">و نوکیا</span></div>
    <div class="cap" id="c10"><span class="w" data-t="20.00">دنبال</span><span class="w" data-t="20.40">ساختن یه</span><br><span class="w" data-t="20.92">استاندارد</span><span class="w k" data-t="21.44"><span class="pill"></span>بی‌سیم</span><span class="w" data-t="21.82">بودن</span></div>
    <div class="cap" id="c11"><span class="w" data-t="22.28">که</span><span class="w" data-t="22.44">دستگاه‌ها</span><span class="w" data-t="22.92">و شرکت‌های</span><br><span class="w" data-t="23.54">مختلف رو</span><span class="w" data-t="24.04">به هم</span><span class="w k" data-t="24.28"><span class="pill"></span>وصل کنه</span></div>
    <div class="cap" id="c12"><span class="w" data-t="25.10">اینجا بود که</span><br><span class="w k" data-t="25.54"><span class="pill"></span>جیم کارداچ،</span><span class="w" data-t="26.38">مهندس</span><span class="w" data-t="26.80">اینتل</span></div>
    <div class="cap" id="c13"><span class="w" data-t="27.30">یه</span><span class="w" data-t="27.48">پیشنهاد</span><span class="w k" data-t="27.92"><span class="pill"></span>عجیب</span><span class="w" data-t="28.36">داد</span></div>
    <div class="cap" id="c14"><span class="w" data-t="28.74">اسم</span><span class="w" data-t="28.92">پروژه رو</span><br><span class="w" data-t="29.44">بذاریم</span><span class="w k" data-t="29.78"><span class="pill"></span>بلوتوث</span></div>
    <div class="cap" id="c15"><span class="w" data-t="30.42">چون</span><span class="w" data-t="30.50">درست مثل</span><br><span class="w" data-t="31.04">اون</span><span class="w k" data-t="31.20"><span class="pill"></span>پادشاه</span></div>
    <div class="cap" id="c16"><span class="w" data-t="31.80">قراره</span><span class="w" data-t="32.22">چند</span><span class="w" data-t="32.48">دنیای</span><span class="w" data-t="32.86">متفاوت رو</span><br><span class="w" data-t="33.48">با هم</span><span class="w k" data-t="33.72"><span class="pill"></span>متحد کنه</span></div>
    <div class="cap" id="c17"><span class="w" data-t="34.66">اولش</span><span class="w" data-t="35.08">قرار بود</span><span class="w" data-t="35.48">این اسم</span><br><span class="w" data-t="35.86">به طور</span><span class="w k" data-t="36.10"><span class="pill"></span>موقت</span></div>
    <div class="cap" id="c18"><span class="w" data-t="36.68">روی این</span><span class="w k" data-t="36.94"><span class="pill"></span>پروژه</span><span class="w" data-t="37.28">بمونه</span></div>
    <div class="cap" id="c19"><span class="w" data-t="37.80">واسه همین</span><span class="w" data-t="38.36">اسم‌هایی</span><span class="w" data-t="38.78">مثل</span><br><span class="w" data-t="39.04">پن</span><span class="w" data-t="39.34">و رادیووایر</span><span class="w" data-t="40.16">هم</span><span class="w k" data-t="40.36"><span class="pill"></span>پیشنهاد شدن</span></div>
    <div class="cap" id="c20"><span class="w" data-t="41.16">اما</span><span class="w" data-t="41.42">در نهایت</span><br><span class="w" data-t="42.14">مشکلات</span><span class="w k" data-t="42.66"><span class="pill"></span>ثبت تجاری</span></div>
    <div class="cap" id="c21"><span class="w" data-t="43.48">باعث شد</span><span class="w" data-t="43.92">هیچ‌کدوم</span><br><span class="w" data-t="44.38">جایگزین</span><span class="w k" data-t="44.88"><span class="pill"></span>بلوتوث</span><span class="w" data-t="45.24">نشن</span></div>
    <div class="cap" id="c22"><span class="w" data-t="45.70">و همین</span><span class="w" data-t="46.04">اسم موقت</span><br><span class="w" data-t="46.84">برای</span><span class="w k" data-t="47.24"><span class="pill"></span>همیشه</span><span class="w" data-t="47.56">باقی</span><span class="w" data-t="47.82">بمونه</span></div>
    <div class="cap" id="c23"><span class="w" data-t="48.14">ولی</span><span class="w" data-t="48.40">این</span><span class="w" data-t="48.54">تمام</span><span class="w k" data-t="48.84"><span class="pill"></span>ماجرا</span><span class="w" data-t="49.15">نیست</span></div>
    <div class="cap" id="c24"><span class="w" data-t="49.46">چون</span><span class="w" data-t="49.64">لوگوی</span><span class="w" data-t="50.00">بلوتوث</span><br><span class="w" data-t="50.42">هم یه</span><span class="w k" data-t="50.68"><span class="pill"></span>راز تاریخی</span><span class="w" data-t="51.44">پشتش</span><span class="w" data-t="51.90">داره</span></div>
    <div class="cap" id="c25"><span class="w" data-t="52.12">این نماد</span><span class="w" data-t="52.60">در واقع</span><br><span class="w" data-t="53.06">از</span><span class="w k" data-t="53.14"><span class="pill"></span>ترکیب</span><span class="w" data-t="53.58">دو حرف</span></div>
    <div class="cap" id="c26"><span class="w" data-t="53.92">باستانی</span><span class="w k" data-t="54.52"><span class="pill"></span>وایکینگ‌ها</span><br><span class="w" data-t="55.18">ساخته شده</span></div>
    <div class="cap" id="c27"><span class="w" data-t="55.86">که</span><span class="w" data-t="56.02">اولین</span><span class="w" data-t="56.46">حرف</span><br><span class="w" data-t="56.66">اسم و فامیل</span><span class="w k" data-t="57.40"><span class="pill"></span>هارالد</span><span class="w" data-t="57.84">بلوتوثه</span></div>
    <div class="cap" id="c28"><span class="w" data-t="58.36">پس هر بار که</span><span class="w k" data-t="59.10"><span class="pill"></span>بلوتوث</span><br><span class="w" data-t="59.42">گوشیتو</span><span class="w" data-t="59.82">روشن می‌کنی</span></div>
    <div class="cap" id="c29"><span class="w" data-t="60.60">در واقع</span><span class="w" data-t="61.00">داری از</span><br><span class="w k" data-t="61.32"><span class="pill"></span>فناوری‌ای</span><span class="w" data-t="61.90">استفاده می‌کنی</span></div>
    <div class="cap" id="c30"><span class="w" data-t="62.78">که به افتخار</span><span class="w" data-t="63.52">یه پادشاه</span><br><span class="w k" data-t="63.98"><span class="pill"></span>وایکینگ</span><span class="w" data-t="64.54">نام‌گذاری شده</span></div>
    <div class="cap" id="c31"><span class="w" data-t="65.40">اگه می‌خوای</span><span class="w" data-t="65.92">داستان</span><span class="w" data-t="66.28">پشت</span><br><span class="w k" data-t="66.52"><span class="pill"></span>فناوری‌های روز</span><span class="w" data-t="67.46">رو بدونی</span></div>
    <div class="cap" id="c32"><span class="w" data-t="67.94">جات</span><span class="w" data-t="68.14">تو</span><span class="w k" data-t="68.28"><span class="pill"></span>دیجیاتو</span><span class="w" data-t="68.76">خالیه</span></div>
  </div>
</div>
<style>
  .arc { fill: none; stroke: #189FF4; stroke-width: 6; stroke-linecap: round; opacity: 0; }
  .dot { fill: #189FF4; opacity: 0; }
  .dl { fill: none; stroke: #189FF4; stroke-width: 10; stroke-linecap: round; stroke-dasharray: 0 24; }
  .rp { fill: none; stroke: #3a2412; stroke-width: 55; stroke-linecap: butt; stroke-linejoin: miter; stroke-miterlimit: 8; }
</style>
<script>
  // ---------------- shared helpers ----------------
  const $ = (id) => document.getElementById(id);
  const toFa = (n) => String(n).replace(/\d/g, (d) => "۰۱۲۳۴۵۶۷۸۹"[d]);
  const ease = (p) => (p < 0.5 ? 2 * p * p : 1 - Math.pow(-2 * p + 2, 2) / 2);
  const clamp01 = (v) => Math.min(1, Math.max(0, v));
  function boxOf(el) { // layout box in root pixels (ignores transforms, so it is right in render and Studio)
    let x = 0, y = 0, e = el;
    while (e && e.id !== "root") { x += e.offsetLeft; y += e.offsetTop; e = e.offsetParent; }
    return { x, y, w: el.offsetWidth, h: el.offsetHeight };
  }

  // ---------------- white world ambience (from the سپید theme) ----------------
  const leaf = (op) => `<svg viewBox="0 0 100 100"><defs><linearGradient id="g" x1="0" y1="0" x2="1" y2="1"><stop offset="0" stop-color="#53BCFB"/><stop offset="1" stop-color="#0D93E8"/></linearGradient></defs><path d="M8 70 C 20 20, 70 8, 92 30 C 70 40, 40 60, 30 92 C 18 88, 10 80, 8 70 Z" fill="url(#g)" opacity="${op}"/></svg>`;
  const P = [["p1",0.55,26,1.3],["p2",0.45,34,1.0],["p3",0.5,18,0.9],["p4",0.5,22,1.1],["p5",0.6,30,1.4],["p6",0.45,40,1.2],["p7",0.35,46,0.7]];
  P.forEach(([id, op, blur]) => { const el = $(id); el.innerHTML = leaf(op); el.style.filter = `blur(${blur}px)`; });
  const RS = dgRng(3), specks = [];
  for (let i = 0; i < 90; i++) specks.push({ x: RS() * 1080, y: RS() * 1920, z: 0.3 + RS() * 0.7, ph: RS() * 6.28 });
  const sc = $("dots").getContext("2d");

  // ---------------- notebook ambience + Harald (exactly the tested code, shifted to 5.1 s) ----------------
  const hc = $("hcan").getContext("2d");
  const ink = new Image(); ink.src = "assets/img/harald/harald-ink.png";
  const R = dgRng(11);
  const hpath = []; const rowH = 52;
  for (let r = 0, y = 30; y < 900; r++, y += rowH) {
    const xs = [], dir = r % 2 ? -1 : 1;
    for (let x = 70; x <= 880; x += 30) xs.push(x);
    if (dir < 0) xs.reverse();
    xs.forEach((x, i) => hpath.push([x + (R() - 0.5) * 10, y + (i % 2 ? rowH * 1.55 : 0) + (R() - 0.5) * 12]));
  }
  const segLen = [0];
  for (let i = 1; i < hpath.length; i++) segLen.push(segLen[i - 1] + Math.hypot(hpath[i][0] - hpath[i - 1][0], hpath[i][1] - hpath[i - 1][1]));
  const htotal = segLen[segLen.length - 1];
  const H0 = 5.1, D0 = 0.25, D1 = 2.55;       // Harald: tested drawing window, starting at 5.1 s
  const dust = []; const RD = dgRng(5);
  for (let i = 0; i < 90; i++) dust.push({ x: RD() * 1080, y: RD() * 1920, r: 0.8 + RD() * 2.4, v: 6 + RD() * 18, ph: RD() * 6.28 });
  const dc = $("dust").getContext("2d");
  const quill = $("quill");

  function drawHarald(tl0) { // returns the quill tip in root pixels
    const p = clamp01((tl0 - D0) / (D1 - D0));
    const L = ease(p) * htotal;
    hc.clearRect(0, 0, 940, 940);
    let tip = hpath[0];
    if (p >= 1) { if (ink.complete) hc.drawImage(ink, 0, 0, 940, 940); tip = hpath[hpath.length - 1]; }
    else if (L > 0) {
      hc.save();
      hc.lineCap = "round"; hc.lineJoin = "round"; hc.lineWidth = 92; hc.strokeStyle = "#000";
      hc.beginPath(); hc.moveTo(hpath[0][0], hpath[0][1]);
      for (let i = 1; i < hpath.length; i++) {
        if (segLen[i] <= L) { hc.lineTo(hpath[i][0], hpath[i][1]); tip = hpath[i]; }
        else { const k = (L - segLen[i - 1]) / (segLen[i] - segLen[i - 1]);
               tip = [hpath[i - 1][0] + (hpath[i][0] - hpath[i - 1][0]) * k, hpath[i - 1][1] + (hpath[i][1] - hpath[i - 1][1]) * k];
               hc.lineTo(tip[0], tip[1]); break; }
      }
      hc.stroke();
      hc.globalCompositeOperation = "source-in";
      if (ink.complete) hc.drawImage(ink, 0, 0, 940, 940);
      hc.restore();
    }
    return [70 + tip[0], 250 + tip[1]];
  }

  // ---------------- quill writing jobs (ink text, Harald, runes) ----------------
  const BT = { L: 367.6, T: 440, s: 560 / 736 };
  const RX = { h: 240, b: -300 };              // where each rune is written before they slide together
  function textJob(id, t0, t1) {
    const el = $(id);
    const tipAt = (p) => { const b = boxOf(el); return [b.x + b.w * (1 - p), b.y + b.h * 0.62]; };
    return { t0, t1, tipAt, run(p) {
      el.style.clipPath = `inset(-30px 0 -30px ${((1 - p) * 100).toFixed(2)}%)`;
      return tipAt(p);
    } };
  }
  function pathJob(id, rune, t0, t1) {
    const el = $(id), len = el.getTotalLength();
    el.style.strokeDasharray = `${len} ${len}`;
    const tipAt = (p) => { const pt = el.getPointAtLength(len * p); return [BT.L + pt.x * BT.s + RX[rune], BT.T + pt.y * BT.s]; };
    return { t0, t1, tipAt, run(p) {
      // once finished, drop the dash so the closing corner is a true miter (matches the logo's point)
      el.style.strokeDasharray = p >= 1 ? "none" : `${len} ${len}`;
      el.style.strokeDashoffset = p >= 1 ? "0" : (len * (1 - p)).toFixed(2);
      return tipAt(p);
    } };
  }
  const haraldJob = { t0: H0 + D0, t1: H0 + D1, run: () => drawHarald(lastT - H0),
    tipAt: (p) => { const q = p >= 1 ? hpath[hpath.length - 1] : hpath[0]; return [70 + q[0], 250 + q[1]]; } };
  let lastT = 0;
  const jobs = [
    textJob("yearTxt", 4.12, 5.0), haraldJob,
    textJob("nRiv", 10.74, 11.45),
    textJob("yNote", 16.5, 17.08),
    pathJob("h1", "h", 52.3, 52.7), pathJob("h2", "h", 52.76, 53.16), pathJob("h3", "h", 53.22, 53.58),
    textJob("lHs", 53.64, 53.86),
    pathJob("b1", "b", 53.96, 55.1),
    textJob("lBs", 55.18, 55.42),
  ];
  const arcsDots = [ // travelling signal dots along arcs: [path, [dots], from, to]
    ["a1p", ["d1p0", "d1p1"], 1.9, 3.0], ["a1h", ["d1h0", "d1h1"], 1.9, 3.0], ["a1l", ["d1l0", "d1l1"], 1.9, 3.0],
    ["a6p", ["d6p0", "d6p1"], 24.5, 25.1], ["a6h", ["d6h0", "d6h1"], 24.5, 25.1],
    ["a11", ["d11a", "d11b"], 61.4, 65.4],
  ].map(([p, ds, a, b]) => ({ p: $(p), len: $(p).getTotalLength(), ds: ds.map($), a, b }));

  function draw(t) {
    lastT = t;
    // white ambience: petals drift, specks rise
    P.forEach(([id, , , s], i) => {
      const dx = Math.sin(t * 0.21 + i * 1.7) * (40 + i * 8), dy = Math.cos(t * 0.17 + i) * 40;
      $(id).style.transform = `translate(${dx.toFixed(1)}px, ${dy.toFixed(1)}px) rotate(${(i * 40 + t * 7).toFixed(1)}deg) scale(${s})`;
    });
    sc.clearRect(0, 0, 1080, 1920);
    for (const s of specks) {
      const y = ((s.y - t * 50 * s.z) % 1920 + 1920) % 1920, x = s.x + Math.sin(t + s.ph) * 10;
      sc.beginPath(); sc.fillStyle = `rgba(24,159,244,${(0.18 + 0.35 * s.z).toFixed(3)})`; sc.arc(x, y, 1.2 + s.z * 2.4, 0, 6.283); sc.fill();
    }
    // notebook dust (tested)
    dc.clearRect(0, 0, 1080, 1920);
    for (const d of dust) {
      const y = (d.y - t * d.v + 1920 * 10) % 1920, x = d.x + Math.sin(t * 0.8 + d.ph) * 14;
      const band = (y < 260 || y > 1450) ? 1 : 0.45;
      dc.fillStyle = `rgba(110,72,30,${(0.28 * band).toFixed(3)})`;
      dc.beginPath(); dc.arc(x, y, d.r, 0, 6.283); dc.fill();
    }
    // quill: on the active job's tip; between close jobs it glides from one to the next
    let tip = null, prev = null, next = null;
    for (const j of jobs) {
      const pt = j.run(clamp01((t - j.t0) / (j.t1 - j.t0)));   // applies the ink state for this time
      if (t >= j.t0 && t <= j.t1) tip = pt;
      else if (j.t1 < t) prev = j;
      else if (!next) next = j;
    }
    if (!tip) {
      if (prev && next && next.t0 - prev.t1 < 1.0) {
        const k = ease(clamp01((t - prev.t1) / (next.t0 - prev.t1)));
        const a = prev.tipAt(1), b = next.tipAt(0);
        tip = [a[0] + (b[0] - a[0]) * k, a[1] + (b[1] - a[1]) * k];
      } else if (next && (!prev || next.t0 - t < t - prev.t1)) tip = next.tipAt(0);
      else if (prev) tip = prev.tipAt(1);
    }
    if (tip) {
      const qx = tip[0], qy = tip[1] + Math.sin(t * 38) * 3;
      quill.style.transform = `translate(${(qx - 55).toFixed(1)}px, ${(qy - 407).toFixed(1)}px) rotate(${(24 + Math.sin(t * 9) * 3).toFixed(2)}deg)`;
    }
    // ink year counter ۹۵۸ → ۱۹۹۷
    const yp = clamp01((t - 16.25) / 1.0);
    $("year").textContent = toFa(Math.round(958 + (1997 - 958) * (1 - Math.pow(1 - yp, 3))));
    // signal dots
    for (const a of arcsDots) {
      const on = t >= a.a && t <= a.b;
      a.ds.forEach((d, k) => {
        if (!on) { d.style.opacity = 0; return; }
        const u = ((t - a.a) * 0.95 + k / a.ds.length) % 1;
        const pt = a.p.getPointAtLength(u * a.len);
        d.setAttribute("cx", pt.x.toFixed(1)); d.setAttribute("cy", pt.y.toFixed(1));
        d.style.opacity = (Math.sin(u * Math.PI) * Math.min(1, (t - a.a) / 0.2, (a.b - t) / 0.2)).toFixed(3);
      });
    }
  }

  // ---------------- timeline ----------------
  const tl = gsap.timeline({ paused: true });
  ink.onload = () => draw(tl.time());
  dgDriver(tl, 70.5, draw);
  const IN = (sel, at, d = 0.6, from = {}, to = {}) => tl.fromTo(sel,
    Object.assign({ opacity: 0, filter: "blur(12px)", scale: 1.04 }, from),
    Object.assign({ opacity: 1, filter: "blur(0px)", scale: 1, duration: d, ease: "power2.out", immediateRender: false }, to), at);
  const OUT = (sel, at, d = 0.5, to = {}) => tl.fromTo(sel, { opacity: 1, filter: "blur(0px)" },
    Object.assign({ opacity: 0, filter: "blur(10px)", scale: 0.97, duration: d, ease: "power2.in", immediateRender: false }, to), at);
  const POP = (sel, at, d = 0.5, from = {}) => tl.fromTo(sel, Object.assign({ opacity: 0, scale: 0.4, filter: "blur(6px)" }, from),
    { opacity: 1, scale: 1, filter: "blur(0px)", duration: d, ease: "back.out(1.8)", immediateRender: false }, at);
  const DRAWP = (sel, at, d = 0.5, e = "power2.inOut") => { const el = typeof sel === "string" ? $(sel) : sel; const L = el.getTotalLength();
    tl.set(el, { strokeDasharray: L + 1, strokeDashoffset: L + 1, opacity: 0 }, 0);
    tl.set(el, { opacity: 1 }, at);
    tl.to(el, { strokeDashoffset: 0, duration: d, ease: e }, at); };
  const PULSE = (sel, at, s0 = 1, s1 = 1.6) => tl.fromTo(sel, { scale: s0, opacity: 0.9 }, { scale: s1, opacity: 0, duration: 0.9, ease: "power2.out", immediateRender: false }, at);
  const toBook = (at) => { // white → notebook: content blurs away, paper soaks through a very soft radial mask
    tl.fromTo("#bookIn", { "--r": 0, scale: 1.08 }, { "--r": 1800, scale: 1, duration: 1.0, ease: "power2.inOut", immediateRender: false }, at);
    tl.to("#root", { "--lock-word": "#3a2412", "--lock-tag": "rgba(58,36,18,0.72)", "--cap-color": "#2a190b", duration: 0.5, ease: "sine.inOut" }, at + 0.3);
  };
  const toWhite = (at) => { // notebook → white: the yellow drains from the centre outward
    tl.fromTo("#bookOut", { "--h": 0, scale: 1 }, { "--h": 1800, scale: 1.08, duration: 1.0, ease: "power2.inOut", immediateRender: false }, at);
    tl.to("#root", { "--lock-word": "#2f7fe0", "--lock-tag": "#5b636d", "--cap-color": "#00082F", duration: 0.5, ease: "sine.inOut" }, at + 0.3);
  };
  const QUILL = (tin, tout) => {
    tl.fromTo("#quillWrap", { x: 380, y: -260, opacity: 0 }, { x: 0, y: 0, opacity: 1, duration: 0.3, ease: "power3.out", immediateRender: false }, tin);
    tl.to("#quillWrap", { x: 420, y: -520, opacity: 0, duration: 0.45, ease: "power2.in" }, tout);
  };

  // S1 hook (white) 0 – 3.0
  POP("#bt1", 0.12, 0.6);
  PULSE("#r1a", 0.5); PULSE("#r1b", 1.55);
  IN("#ph1", 0.7, 0.55, { x: -160, scale: 1 }, { x: 0, ease: "expo.out" });
  IN("#hp1", 1.0, 0.55, { x: 160, scale: 1 }, { x: 0, ease: "expo.out" });
  IN("#lp1", 1.3, 0.55, { y: 120, scale: 1 }, { y: 0, ease: "expo.out" });
  IN("#sh1", 1.3, 0.55, { scale: 0.6 });
  DRAWP("a1p", 1.55, 0.4); DRAWP("a1h", 1.65, 0.4); DRAWP("a1l", 1.75, 0.4);
  tl.to("#bt1", { scale: 1.08, duration: 0.25, yoyo: true, repeat: 1, ease: "power2.out" }, 2.44);
  PULSE("#r1a", 2.44);
  OUT("#s1", 3.0, 0.7, { scale: 1.02 });

  // → notebook 3.0 – 4.0
  toBook(3.0);
  // S2 the 10th century: map lands like a pasted print, ink date is written
  tl.fromTo("#mapCard", { opacity: 0, scale: 1.12, rotation: -6, y: -40, filter: "blur(6px)" },
    { opacity: 1, scale: 1, rotation: -2.5, y: 0, filter: "blur(0px)", duration: 0.7, ease: "back.out(1.3)", immediateRender: false }, 3.7);
  QUILL(3.85, 7.7);
  tl.set("#yearTxt", { opacity: 1 }, 0);
  OUT("#mapCard", 5.15, 0.5, { scale: 1 });
  OUT("#yearTxt", 5.15, 0.5, { scale: 1 });
  // S3 Harald drawn with the quill (tested scene)
  tl.set("#harald", { opacity: 1 }, 5.1);
  tl.fromTo("#hcan", { filter: "contrast(1) brightness(1.08)" }, { filter: "contrast(1.08) brightness(0.96)", duration: 0.6, ease: "sine.out", immediateRender: false }, H0 + 2.4);
  // back to the map: Denmark and Norway (the map never moves, it only dissolves)
  OUT("#harald", 7.7, 0.5, { scale: 1 });
  IN("#mapCard", 7.8, 0.5, { scale: 1, rotation: -2.5 }, { rotation: -2.5 });
  tl.fromTo("#fDK", { opacity: 0, y: -70, scale: 1.35 }, { opacity: 1, y: 0, scale: 1, duration: 0.45, ease: "back.out(2)", immediateRender: false }, 8.56);
  tl.fromTo("#fNO", { opacity: 0, y: -70, scale: 1.35 }, { opacity: 1, y: 0, scale: 1, duration: 0.45, ease: "back.out(2)", immediateRender: false }, 9.08);
  // flags slide together under the map (targets in the card's own rotated frame)
  const toLocal = (tx, ty) => { const a = 2.5 * Math.PI / 180, dx = tx - 540, dy = ty - 647.5;
    return [450 + dx * Math.cos(a) - dy * Math.sin(a), 347.5 + dx * Math.sin(a) + dy * Math.cos(a)]; };
  // each flag sits at sea beside its country; an ink line runs to a pin on the red land
  DRAWP("lnDK", 8.78, 0.3, "power1.out"); tl.to("#pnDK", { opacity: 1, duration: 0.15 }, 9.02);
  DRAWP("lnNO", 9.3, 0.3, "power1.out"); tl.to("#pnNO", { opacity: 1, duration: 0.15 }, 9.5);
  tl.to(["#lnDK", "#lnNO", "#pnDK", "#pnNO"], { opacity: 0, duration: 0.3 }, 9.62);
  const dk = toLocal(700, 1100), no = toLocal(380, 1100);
  tl.to("#fDK", { x: dk[0] - (293 + 45), y: dk[1] - (419 + 34), scale: 1.75, rotation: 2.5, duration: 0.6, ease: "power3.inOut" }, 9.62);
  tl.to("#fNO", { x: no[0] - (258 + 45), y: no[1] - (241 + 33), scale: 1.75, rotation: 2.5, duration: 0.6, ease: "power3.inOut" }, 9.68);
  DRAWP("plusA", 9.95, 0.22, "power1.inOut"); DRAWP("plusB", 10.12, 0.2, "power1.inOut");
  OUT("#mapCard", 10.4, 0.5, { scale: 1 });
  OUT(["#plusA", "#plusB"], 10.4, 0.5, { scale: 1 });
  // Harald returns for the tooth legend
  IN("#harald", 10.45, 0.55, { scale: 1 });
  QUILL(10.5, 11.5);
  tl.set("#nRiv", { opacity: 1 }, 0);
  const ring = $("ring"), arrow = $("arrow");
  const rl = ring.getTotalLength(), al = arrow.getTotalLength();
  tl.set(ring, { strokeDasharray: rl, strokeDashoffset: rl }, 0);
  tl.set(arrow, { strokeDasharray: al, strokeDashoffset: al }, 0);
  tl.to(ring, { strokeDashoffset: 0, duration: 0.5, ease: "power2.inOut" }, 13.26);
  tl.to(arrow, { strokeDashoffset: 0, duration: 0.35, ease: "power2.out" }, 13.62);
  tl.fromTo("#l1", { opacity: 0, y: 16, rotation: -6 }, { opacity: 1, y: 0, rotation: -4, duration: 0.3, ease: "back.out(2)", immediateRender: false }, 13.86);
  // the dark tooth (tooth-test, shifted): starts on «دندون‌های» 13.26 s, lands by «تیره‌رنگ» 13.86 s
  const TX = 456 - 200, TY = 782 - 425;          // mouth centre minus the tooth's resting centre
  tl.fromTo("#toothW", { opacity: 0 }, { opacity: 1, duration: 0.1, ease: "none", immediateRender: false }, 13.26);
  tl.fromTo("#toothW", { x: TX, y: TY, scale: 0.12, rotation: 30, filter: "blur(4px)" },
    { x: TX, y: TY - 30, scale: 0.6, rotation: 12, filter: "blur(0px)", duration: 0.2, ease: "back.out(2.4)", immediateRender: false }, 13.26);
  tl.fromTo("#toothW", { x: TX }, { x: 0, duration: 0.4, ease: "power3.out", immediateRender: false }, 13.46);
  tl.fromTo("#toothW", { y: TY - 30 }, { y: 0, duration: 0.4, ease: "power2.inOut", immediateRender: false }, 13.46);
  tl.fromTo("#toothW", { scale: 0.6, rotation: 12 }, { scale: 1, rotation: -7, duration: 0.4, ease: "back.out(1.8)", immediateRender: false }, 13.46);
  tl.fromTo("#tooth3d", { scaleY: 1, scaleX: 1 }, { scaleY: 0.9, scaleX: 1.08, transformOrigin: "50% 100%", duration: 0.08, yoyo: true, repeat: 1, ease: "power2.out", immediateRender: false }, 13.8);
  tl.to("#toothW", { y: -10, rotation: -3, duration: 0.9, ease: "sine.inOut", yoyo: true, repeat: 1 }, 14.0);  tl.to(ring, { strokeWidth: 10, duration: 0.25, ease: "power2.out", yoyo: true, repeat: 1 }, 14.5);
  tl.fromTo("#hcan", { scale: 1 }, { scale: 1.05, transformOrigin: "40% 55%", duration: 1.3, ease: "sine.inOut", immediateRender: false }, 14.5);
  // S4 a thousand years later: ink counter, then back to white
  OUT("#harald", 15.9, 0.45, { scale: 1 });
  IN("#year", 16.05, 0.4, { scale: 1.06 });
  QUILL(16.3, 17.1);
  tl.set("#yNote", { opacity: 1 }, 0);
  OUT(["#year", "#yNote"], 17.3, 0.6, { scale: 1.02 });
  toWhite(17.3);

  // S5 Intel, Ericsson, Nokia: each arrives large (≈520 px) in the centre, then settles into the triangle
  const BIG = (id, cx, cy, tin, tset) => {
    const dx = 540 - cx, dy = 640 - cy;
    tl.fromTo(id, { opacity: 0, x: dx, y: dy, scale: 1.1, filter: "blur(10px)" },
      { opacity: 1, x: dx, y: dy, scale: 1.58, filter: "blur(0px)", duration: 0.4, ease: "back.out(1.6)", immediateRender: false }, tin);
    tl.to(id, { x: 0, y: 0, scale: 1, duration: 0.45, ease: "power3.inOut" }, tset);
  };
  BIG("#cI", 540, 420, 18.46, 18.86); BIG("#cE", 790, 830, 18.98, 19.4); BIG("#cN", 290, 830, 19.52, 19.95);
  ["kIE", "kIN", "kEN"].forEach((k, i) => DRAWP(k, [19.5, 20.1, 20.35][i], 0.45));
  POP("#chip", 20.92, 0.5);
  POP("#bt5", 20.92, 0.6, { scale: 0.2 });
  tl.fromTo("#bt5", { scale: 1 }, { scale: 1.12, duration: 0.2, yoyo: true, repeat: 1, ease: "power2.out", immediateRender: false }, 21.44);
  OUT("#chip", 22.15, 0.4);
  OUT("#logos", 22.2, 0.45, { scale: 1.04 });
  // S6 a wireless standard: the icon lands on the laptop screen, the devices gather around it
  tl.to("#bt5", { y: 77, scale: 1.2, duration: 0.6, ease: "power3.inOut" }, 22.3);
  IN("#lp6", 22.3, 0.55, { y: 60 }, { y: 0 });
  IN("#sh6", 22.3, 0.55, { scale: 0.6 });
  IN("#scr6", 22.45, 0.45, { scale: 1 });
  IN("#ph6", 22.6, 0.5, { x: -140, scale: 1 }, { x: 0, ease: "expo.out" });
  IN("#hp6", 22.9, 0.5, { x: 140, scale: 1 }, { x: 0, ease: "expo.out" });
  tl.fromTo("#bt5", { scale: 1.2 }, { scale: 1.34, duration: 0.22, yoyo: true, repeat: 1, ease: "power2.out", immediateRender: false }, 23.54);
  DRAWP("a6p", 24.25, 0.35); DRAWP("a6h", 24.32, 0.35);
  OUT(["#s6", "#bt5"], 25.0, 0.5, { scale: 1.02 });

  // S7 Jim Kardach as a printed photo card
  tl.fromTo("#jim", { opacity: 0, y: -90, scale: 1.12, rotation: -7, filter: "blur(6px)" },
    { opacity: 1, y: 0, scale: 1, rotation: -3, filter: "blur(0px)", duration: 0.75, ease: "back.out(1.5)", immediateRender: false }, 25.3);
  tl.fromTo("#jimImg", { scale: 1 }, { scale: 1.04, duration: 5.2, ease: "none", immediateRender: false }, 25.3);
  tl.fromTo("#jName", { opacity: 1, clipPath: "inset(-20px 0 -20px 100%)" }, { opacity: 1, clipPath: "inset(-20px 0 -20px 0%)", duration: 0.55, ease: "power1.inOut", immediateRender: false }, 25.6);
  tl.fromTo("#jRole", { opacity: 1, clipPath: "inset(-20px 0 -20px 100%)" }, { opacity: 1, clipPath: "inset(-20px 0 -20px 0%)", duration: 0.45, ease: "power1.inOut", immediateRender: false }, 26.4);
  DRAWP("jRing", 27.3, 0.55);
  POP("#bub", 28.74, 0.5, { transformOrigin: "100% 100%" });
  OUT(["#jim", "#jName", "#jRole", "#bub"], 30.3, 0.5);

  // S8 like the king: two worlds side by side, a blue ink line joins them, the seam melts, both become the icon
  IN("#kLeft", 30.45, 0.6, { scale: 1 });
  tl.fromTo("#kH", { scale: 1 }, { scale: 1.06, transformOrigin: "50% 60%", duration: 0.25, yoyo: true, repeat: 1, ease: "power2.out", immediateRender: false }, 31.2);
  IN("#ph8", 31.5, 0.45, { y: 40, scale: 1 }, { y: 0 });
  IN("#hp8", 31.8, 0.45, { x: 60, scale: 1 }, { x: 0 });
  IN("#lp8", 32.1, 0.45, { y: 50, scale: 1 }, { y: 0 });
  IN("#sh8", 32.1, 0.45, { scale: 0.6 });
  DRAWP("a8a", 32.4, 0.3); DRAWP("a8b", 32.55, 0.3); DRAWP("a8c", 32.7, 0.3);
  DRAWP("kLine", 32.86, 0.5, "power2.inOut");
  tl.to("#kLeft", { "--f": 420, duration: 0.55, ease: "sine.inOut" }, 33.2);
  tl.to("#king", { scale: 0.12, opacity: 0, filter: "blur(12px)", transformOrigin: "540px 620px", duration: 0.5, ease: "power3.in" }, 33.72);
  POP("#bt8", 34.15, 0.5, { scale: 0.2 });
  PULSE("#r9", 34.25, 0.7, 1.3);
  OUT("#bt8", 34.66, 0.4, { scale: 0.8, y: -20 });

  // S9 a temporary name, in beats
  IN("#cBT", 34.7, 0.5, { scale: 0.9 });
  tl.fromTo("#tagTmp", { opacity: 0, scale: 2.2, rotation: -26 }, { opacity: 1, scale: 1, rotation: -12, duration: 0.3, ease: "power4.in", immediateRender: false }, 36.1);
  tl.fromTo("#cBT", { x: 0 }, { x: 9, duration: 0.05, yoyo: true, repeat: 3, ease: "none", immediateRender: false }, 36.4);
  tl.to("#cBT", { y: -230, scale: 0.82, duration: 0.6, ease: "power3.inOut" }, 37.8);
  POP("#cPAN", 39.04, 0.5); POP("#cRW", 39.44, 0.5);
  tl.to(["#cPAN", "#cRW"], { boxShadow: "0 0 0 7px rgba(216,38,47,0.55), 0 30px 60px rgba(0,8,47,0.16)", duration: 0.4, ease: "sine.inOut" }, 41.4);
  tl.fromTo("#stP", { opacity: 0, scale: 2.4, rotation: -26 }, { opacity: 1, scale: 1, rotation: -12, duration: 0.28, ease: "power4.in", immediateRender: false }, 42.66);
  tl.fromTo("#cPAN", { x: 0 }, { x: 10, duration: 0.05, yoyo: true, repeat: 3, ease: "none", immediateRender: false }, 42.94);
  tl.fromTo("#stR", { opacity: 0, scale: 2.4, rotation: 6 }, { opacity: 1, scale: 1, rotation: -8, duration: 0.28, ease: "power4.in", immediateRender: false }, 43.02);
  tl.fromTo("#cRW", { x: 0 }, { x: 10, duration: 0.05, yoyo: true, repeat: 3, ease: "none", immediateRender: false }, 43.3);
  tl.to("#cPAN", { y: 1150, rotation: -30, opacity: 0, filter: "blur(6px)", duration: 0.8, ease: "power2.in" }, 43.92);
  tl.to("#cRW", { y: 1150, rotation: 26, opacity: 0, filter: "blur(6px)", duration: 0.8, ease: "power2.in" }, 44.05);
  tl.to("#cBT", { y: 0, scale: 1.05, duration: 0.6, ease: "power3.inOut" }, 44.8);
  DRAWP("tmpStrike", 46.1, 0.3, "power2.out");
  tl.fromTo("#stD", { opacity: 0, scale: 2.4, rotation: -22 }, { opacity: 1, scale: 1, rotation: -9, duration: 0.28, ease: "power4.in", immediateRender: false }, 47.24);
  tl.fromTo("#cBT", { x: 0 }, { x: 9, duration: 0.05, yoyo: true, repeat: 3, ease: "none", immediateRender: false }, 47.52);
  // the card zooms toward the camera into the logo
  tl.to("#cBT", { scale: 2.6, opacity: 0, filter: "blur(14px)", duration: 0.55, ease: "power2.in" }, 48.14);  // the logo itself, then its secret
  IN("#btBig", 48.3, 0.6, { scale: 0.9 });
  PULSE("#r9", 49.64, 0.85, 1.35);
  tl.fromTo("#qm", { opacity: 0, scale: 0.4, rotation: -20 }, { opacity: 1, scale: 1, rotation: 0, duration: 0.5, ease: "back.out(1.8)", immediateRender: false }, 50.68);
  OUT(["#btBig", "#qm"], 51.0, 0.6, { scale: 1.03 });

  // S10 the logo's secret (climax): runes written in ink, overlapped, turned blue, become the logo
  tl.set("#bookIn", { "--r": 0, scale: 1.08 }, 50.95);   // reset both masks while the page is hidden
  tl.set("#bookOut", { "--h": 0, scale: 1 }, 50.95);
  toBook(51.0);
  QUILL(52.0, 55.5);
  tl.set("#runeH", { x: RX.h }, 0); tl.set("#runeB", { x: RX.b }, 0);
  tl.set(["#lH", "#lB"], { opacity: 1 }, 0);
  tl.to("#runeH", { x: 0, duration: 0.95, ease: "power3.inOut" }, 55.86);
  tl.to("#runeB", { x: 0, duration: 0.95, ease: "power3.inOut" }, 55.86);
  tl.to(".rp", { stroke: "#0082FC", duration: 0.6, ease: "sine.inOut" }, 56.9);
  tl.fromTo("#lHs", { scale: 1 }, { scale: 1.25, duration: 0.2, yoyo: true, repeat: 1, ease: "power2.out", immediateRender: false }, 57.4);
  tl.fromTo("#lBs", { scale: 1 }, { scale: 1.25, duration: 0.2, yoyo: true, repeat: 1, ease: "power2.out", immediateRender: false }, 57.84);
  OUT(["#lH", "#lB"], 58.0, 0.5, { scale: 1 });
  toWhite(57.95);
  tl.fromTo("#btBig", { opacity: 0, filter: "blur(0px)", scale: 1 }, { opacity: 1, filter: "blur(0px)", scale: 1, duration: 0.45, ease: "sine.inOut", immediateRender: false }, 58.35);
  tl.to("#runes", { opacity: 0, duration: 0.45, ease: "sine.inOut" }, 58.35);

  // S11 every time you turn on Bluetooth (on the phone)
  IN("#ph11", 58.95, 0.55, { y: 60, scale: 1 }, { y: 0 });
  IN("#sh11", 58.95, 0.55, { scale: 0.6 });
  tl.to("#btBig", { x: 540.7 - 540, y: 596.4 - 720, scale: 80 / 560, duration: 0.6, ease: "power3.inOut" }, 58.9);
  tl.set("#pIcon", { opacity: 1 }, 59.5); tl.set("#btBig", { opacity: 0 }, 59.5);
  tl.to("#knob", { x: 48, duration: 0.3, ease: "power3.out" }, 59.82);
  tl.to("#track", { backgroundColor: "#189FF4", duration: 0.3, ease: "sine.out" }, 59.82);
  tl.to("#pCirc", { backgroundColor: "#189FF4", duration: 0.3, ease: "sine.out" }, 59.82);
  tl.to("#pIcon", { opacity: 0, duration: 0.3 }, 59.82); tl.to("#pIconW", { opacity: 1, duration: 0.3 }, 59.82);
  tl.to("#tOff", { opacity: 0, duration: 0.25 }, 59.82); tl.to("#tOn", { opacity: 1, duration: 0.25 }, 59.9);
  tl.fromTo("#pCirc", { scale: 1 }, { scale: 1.15, duration: 0.2, yoyo: true, repeat: 1, ease: "power2.out", immediateRender: false }, 59.9);
  IN("#hp11", 60.6, 0.55, { x: 160, scale: 1 }, { x: 0, ease: "expo.out" });
  DRAWP("a11", 61.15, 0.35);
  POP("#dRow", 61.3, 0.45, { scale: 0.85 });
  IN("#stat", 61.6, 0.4, { y: 16, scale: 1 }, { y: 0 });  tl.fromTo("#hCard2", { opacity: 0, y: -60, rotation: -12, scale: 1.1, filter: "blur(6px)" },
    { opacity: 1, y: 0, rotation: -5, scale: 1, filter: "blur(0px)", duration: 0.6, ease: "back.out(1.6)", immediateRender: false }, 63.5);
  tl.fromTo("#hName", { opacity: 1, clipPath: "inset(-20px 0 -20px 100%)" }, { opacity: 1, clipPath: "inset(-20px 0 -20px 0%)", duration: 0.5, ease: "power1.inOut", immediateRender: false }, 64.54);
  OUT(["#ph11", "#sh11", "#hp11", "#hCard2", "#hName", "#a11"], 65.4, 0.5, { scale: 1.02 });

  // S12 close: the Digiato logo, unchanged, with a ring pulse
  IN("#dlogo", 65.65, 0.7, { scale: 0.7, rotation: -60 }, { rotation: 0, ease: "expo.out" });
  PULSE("#dr1", 66.0, 1, 1.5);
  POP("#c12a", 66.52, 0.45); POP("#c12b", 66.72, 0.45); POP("#c12c", 66.92, 0.45);
  tl.fromTo("#dlogo", { scale: 1 }, { scale: 1.08, duration: 0.22, yoyo: true, repeat: 1, ease: "power2.out", immediateRender: false }, 68.28);
  PULSE("#dr2", 68.28, 1, 1.6);
  OUT(["#c12a", "#c12b", "#c12c"], 69.2, 0.5);
  PULSE("#dr1", 69.4, 1, 1.5);

  // captions: words in at their narration time, each group leaves just before the next starts
  const groups = [...document.querySelectorAll(".cap")];
  groups.forEach((g, gi) => {
    const words = [...g.querySelectorAll(".w")];
    words.forEach((w, wi) => {
      w.id = w.id || `${g.id}w${wi}`;
      const pill = w.querySelector(".pill");
      if (pill) pill.id = `${w.id}p`;
      dgCaption(tl, [w.id], parseFloat(w.dataset.t), 0, pill ? pill.id : null, 0);
    });
    const next = groups[gi + 1];
    if (next) {
      const tn = parseFloat(next.querySelector(".w").dataset.t);
      tl.to(g, { opacity: 0, filter: "blur(8px)", y: -14, duration: 0.18, ease: "power2.in" }, tn - 0.2);
    }
  });
  dgLockup(tl, 0.3);
  window.__timelines = window.__timelines || {};
  window.__timelines["main"] = tl;
</script>
</body>
</html>
```


---

## File: examples/layer-peel/assets/css/dg.css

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

## File: examples/layer-peel/assets/js/dg.js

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

## File: examples/layer-peel/assets/js/logo-points.js

```js
window.DG_LOGO_POINTS=[[238,0,"#1096eb"],[245,0,"#0e95ea"],[252,0,"#0d8cde"],[259,0,"#0b8cde"],[266,0,"#0b92e5"],[273,0,"#1098ed"],[196,7,"#0f9bf3"],[203,7,"#1190e0"],[210,7,"#18a1f6"],[217,7,"#189ff4"],[224,7,"#189ff4"],[231,7,"#189ff4"],[238,7,"#189ff4"],[245,7,"#189ff4"],[252,7,"#189ff4"],[259,7,"#189ff4"],[266,7,"#189ff4"],[273,7,"#189ff4"],[280,7,"#189ff4"],[287,7,"#189ff4"],[294,7,"#189ff4"],[301,7,"#18a0f5"],[308,7,"#189ef3"],[315,7,"#18a6ff"],[175,14,"#1086d4"],[182,14,"#189ff4"],[189,14,"#189ff4"],[196,14,"#189ff4"],[203,14,"#189ff4"],[210,14,"#189ff4"],[217,14,"#189ff4"],[224,14,"#189ff4"],[231,14,"#189ff4"],[238,14,"#189ff4"],[245,14,"#189ff4"],[252,14,"#189ff4"],[259,14,"#189ff4"],[266,14,"#189ff4"],[273,14,"#189ff4"],[280,14,"#189ff4"],[287,14,"#189ff4"],[294,14,"#189ff4"],[301,14,"#189ff4"],[308,14,"#189ff4"],[315,14,"#189ff4"],[322,14,"#189ff4"],[329,14,"#179ef2"],[154,21,"#0f99f1"],[161,21,"#1299ee"],[168,21,"#189ff4"],[175,21,"#189ff4"],[182,21,"#189ff4"],[189,21,"#189ff4"],[196,21,"#189ff4"],[203,21,"#189ff4"],[210,21,"#189ff4"],[217,21,"#189ff4"],[224,21,"#189ff4"],[231,21,"#189ff4"],[238,21,"#189ff4"],[245,21,"#189ff4"],[252,21,"#189ff4"],[259,21,"#189ff4"],[266,21,"#189ff4"],[273,21,"#189ff4"],[280,21,"#189ff4"],[287,21,"#189ff4"],[294,21,"#189ff4"],[301,21,"#189ff4"],[308,21,"#189ff4"],[315,21,"#189ff4"],[322,21,"#189ff4"],[329,21,"#179ef2"],[140,28,"#0e8cdd"],[147,28,"#189ff4"],[154,28,"#189ff4"],[161,28,"#189ff4"],[168,28,"#189ff4"],[175,28,"#189ff4"],[182,28,"#189ff4"],[189,28,"#189ff4"],[196,28,"#189ff4"],[203,28,"#189ff4"],[210,28,"#189ff4"],[217,28,"#189ff4"],[224,28,"#189ff4"],[231,28,"#189ff4"],[238,28,"#189ff4"],[245,28,"#189ff4"],[252,28,"#189ff4"],[259,28,"#189ff4"],[266,28,"#189ff4"],[273,28,"#189ff4"],[280,28,"#189ff4"],[287,28,"#189ff4"],[294,28,"#189ff4"],[301,28,"#189ff4"],[308,28,"#189ff4"],[315,28,"#189ff4"],[322,28,"#189ff4"],[329,28,"#189ef2"],[126,35,"#0f88d7"],[133,35,"#189ff4"],[140,35,"#189ff4"],[147,35,"#189ff4"],[154,35,"#189ff4"],[161,35,"#189ff4"],[168,35,"#189ff4"],[175,35,"#189ff4"],[182,35,"#189ff4"],[189,35,"#189ff4"],[196,35,"#189ff4"],[203,35,"#189ff4"],[210,35,"#189ff4"],[217,35,"#189ff4"],[224,35,"#189ff4"],[231,35,"#189ff4"],[238,35,"#189ff4"],[245,35,"#189ff4"],[252,35,"#189ff4"],[259,35,"#189ff4"],[266,35,"#189ff4"],[273,35,"#189ff4"],[280,35,"#189ff4"],[287,35,"#189ff4"],[294,35,"#189ff4"],[301,35,"#189ff4"],[308,35,"#189ff4"],[315,35,"#189ff4"],[322,35,"#189ff4"],[329,35,"#179ff4"],[336,35,"#1087d3"],[119,42,"#189ff4"],[126,42,"#189ff4"],[133,42,"#189ff4"],[140,42,"#189ff4"],[147,42,"#189ff4"],[154,42,"#189ff4"],[161,42,"#189ff4"],[168,42,"#189ff4"],[175,42,"#189ff4"],[182,42,"#189ff4"],[189,42,"#189ff4"],[196,42,"#189ff4"],[203,42,"#189ff4"],[210,42,"#189ff4"],[217,42,"#189ff4"],[224,42,"#189ff4"],[231,42,"#189ff4"],[238,42,"#189ff4"],[245,42,"#189ff4"],[252,42,"#189ff4"],[259,42,"#189ff4"],[266,42,"#189ff4"],[273,42,"#189ff4"],[280,42,"#189ff4"],[287,42,"#189ff4"],[294,42,"#189ff4"],[301,42,"#189ff4"],[308,42,"#189ff4"],[315,42,"#189ff4"],[322,42,"#189ff4"],[329,42,"#0d93e8"],[336,42,"#1088d6"],[343,42,"#1088d6"],[350,42,"#1088d6"],[357,42,"#0c94e8"],[105,49,"#0f85d3"],[112,49,"#1399ee"],[119,49,"#189ff4"],[126,49,"#189ff4"],[133,49,"#189ff4"],[140,49,"#189ff4"],[147,49,"#189ff4"],[154,49,"#189ff4"],[161,49,"#189ff4"],[168,49,"#189ff4"],[175,49,"#189ff4"],[182,49,"#189ff4"],[189,49,"#189ff4"],[196,49,"#189ff4"],[203,49,"#189ff4"],[210,49,"#189ff4"],[217,49,"#189ff4"],[224,49,"#189ff4"],[231,49,"#189ff4"],[238,49,"#189ff4"],[245,49,"#189ff4"],[252,49,"#189ff4"],[259,49,"#189ff4"],[266,49,"#189ff4"],[273,49,"#189ff4"],[280,49,"#189ff4"],[287,49,"#189ff4"],[294,49,"#189ff4"],[301,49,"#189ff4"],[308,49,"#189ff4"],[315,49,"#189ff4"],[322,49,"#189ff4"],[329,49,"#0f88d7"],[336,49,"#1088d6"],[343,49,"#1088d6"],[350,49,"#1087d5"],[357,49,"#0d93e8"],[364,49,"#0d93e9"],[371,49,"#0c94ea"],[98,56,"#189ff4"],[105,56,"#189ff4"],[112,56,"#189ff4"],[119,56,"#189ff4"],[126,56,"#189ff4"],[133,56,"#189ff4"],[140,56,"#189ff4"],[147,56,"#189ff4"],[154,56,"#189ff4"],[161,56,"#189ff4"],[168,56,"#189ff4"],[175,56,"#189ff4"],[182,56,"#189ff4"],[189,56,"#189ff4"],[196,56,"#189ff4"],[203,56,"#189ff4"],[210,56,"#189ff4"],[217,56,"#189ff4"],[224,56,"#189ff4"],[231,56,"#189ff4"],[238,56,"#189ff4"],[245,56,"#189ff4"],[252,56,"#189ff4"],[259,56,"#189ff4"],[266,56,"#189ff4"],[273,56,"#189ff4"],[280,56,"#189ff4"],[287,56,"#189ff4"],[294,56,"#189ff4"],[301,56,"#189ff4"],[308,56,"#189ff4"],[315,56,"#189ff4"],[322,56,"#189ff4"],[329,56,"#1088d6"],[336,56,"#1088d6"],[343,56,"#1088d6"],[350,56,"#0d91e4"],[357,56,"#0d93e8"],[364,56,"#0d93e8"],[371,56,"#0d93e8"],[378,56,"#0e8ee0"],[91,63,"#189ff4"],[98,63,"#189ff4"],[105,63,"#189ff4"],[112,63,"#189ff4"],[119,63,"#189ff4"],[126,63,"#189ff4"],[133,63,"#189ff4"],[140,63,"#189ff4"],[147,63,"#189ff4"],[154,63,"#189ff4"],[161,63,"#189ff4"],[168,63,"#189ff4"],[175,63,"#189ff4"],[182,63,"#189ff4"],[189,63,"#189ff4"],[196,63,"#189ff4"],[203,63,"#189ff4"],[210,63,"#189ff4"],[217,63,"#189ff4"],[224,63,"#189ff4"],[231,63,"#189ff4"],[238,63,"#189ff4"],[245,63,"#189ff4"],[252,63,"#189ff4"],[259,63,"#189ff4"],[266,63,"#189ff4"],[273,63,"#189ff4"],[280,63,"#189ff4"],[287,63,"#189ff4"],[294,63,"#189ff4"],[301,63,"#189ff4"],[308,63,"#189ff4"],[315,63,"#189ff4"],[322,63,"#189ff4"],[329,63,"#1088d6"],[336,63,"#1088d6"],[343,63,"#1088d6"],[350,63,"#0d93e8"],[357,63,"#0d93e8"],[364,63,"#0d93e8"],[371,63,"#0d93e8"],[378,63,"#0d93e8"],[385,63,"#0d93e8"],[392,63,"#108cdb"],[77,70,"#0e9cf6"],[84,70,"#189ff4"],[91,70,"#189ff4"],[98,70,"#189ff4"],[105,70,"#189ff4"],[112,70,"#189ff4"],[119,70,"#189ff4"],[126,70,"#189ff4"],[133,70,"#189ff4"],[140,70,"#189ff4"],[147,70,"#189ff4"],[154,70,"#189ff4"],[161,70,"#189ff4"],[168,70,"#189ff4"],[175,70,"#189ff4"],[182,70,"#189ff4"],[189,70,"#189ff4"],[196,70,"#189ff4"],[203,70,"#189ff4"],[210,70,"#189ff4"],[217,70,"#189ff4"],[224,70,"#189ff4"],[231,70,"#189ff4"],[238,70,"#189ff4"],[245,70,"#189ff4"],[252,70,"#189ff4"],[259,70,"#189ff4"],[266,70,"#189ff4"],[273,70,"#189ff4"],[280,70,"#189ff4"],[287,70,"#189ff4"],[294,70,"#189ff4"],[301,70,"#189ff4"],[308,70,"#189ff4"],[315,70,"#189ff4"],[322,70,"#139aef"],[329,70,"#1088d6"],[336,70,"#1088d6"],[343,70,"#1088d6"],[350,70,"#0d93e8"],[357,70,"#0d93e8"],[364,70,"#0d93e8"],[371,70,"#0d93e8"],[378,70,"#0d93e8"],[385,70,"#0d93e8"],[392,70,"#0d93e8"],[399,70,"#0d92e6"],[70,77,"#19a7ff"],[77,77,"#189ff4"],[84,77,"#189ff4"],[91,77,"#189ff4"],[98,77,"#189ff4"],[105,77,"#189ff4"],[112,77,"#189ff4"],[119,77,"#189ff4"],[126,77,"#189ff4"],[133,77,"#189ff4"],[140,77,"#189ff4"],[147,77,"#189ff4"],[154,77,"#189ff4"],[161,77,"#189ff4"],[168,77,"#189ff4"],[175,77,"#189ff4"],[182,77,"#189ff4"],[189,77,"#189ff4"],[196,77,"#189ff4"],[203,77,"#189ff4"],[210,77,"#189ff4"],[217,77,"#189ff4"],[224,77,"#189ff4"],[231,77,"#189ff4"],[238,77,"#189ff4"],[245,77,"#189ff4"],[252,77,"#189ff4"],[259,77,"#189ff4"],[266,77,"#189ff4"],[273,77,"#189ff4"],[280,77,"#189ff4"],[287,77,"#189ff4"],[294,77,"#189ff4"],[301,77,"#189ff4"],[308,77,"#189ff4"],[315,77,"#189ff4"],[322,77,"#1088d5"],[329,77,"#1088d6"],[336,77,"#1088d6"],[343,77,"#1087d6"],[350,77,"#0d93e8"],[357,77,"#0d93e8"],[364,77,"#0d93e8"],[371,77,"#0d93e8"],[378,77,"#0d93e8"],[385,77,"#0d93e8"],[392,77,"#0d93e8"],[399,77,"#0d93e8"],[406,77,"#0d93e8"],[63,84,"#13a0f8"],[70,84,"#189ff4"],[77,84,"#189ff4"],[84,84,"#189ff4"],[91,84,"#189ff4"],[98,84,"#189ff4"],[105,84,"#189ff4"],[112,84,"#189ff4"],[119,84,"#189ff4"],[126,84,"#189ff4"],[133,84,"#189ff4"],[140,84,"#189ff4"],[147,84,"#189ff4"],[154,84,"#189ff4"],[161,84,"#189ff4"],[168,84,"#189ff4"],[175,84,"#189ff4"],[182,84,"#189ff4"],[189,84,"#189ff4"],[196,84,"#189ff4"],[203,84,"#189ff4"],[210,84,"#189ff4"],[217,84,"#189ff4"],[224,84,"#189ff4"],[231,84,"#189ff4"],[238,84,"#189ff4"],[245,84,"#189ff4"],[252,84,"#189ff4"],[259,84,"#189ff4"],[266,84,"#189ff4"],[273,84,"#189ff4"],[280,84,"#189ff4"],[287,84,"#189ff4"],[294,84,"#189ff4"],[301,84,"#189ff4"],[308,84,"#189ff4"],[315,84,"#199ff4"],[322,84,"#1088d6"],[329,84,"#1088d6"],[336,84,"#1088d6"],[343,84,"#0d93e8"],[350,84,"#0d93e8"],[357,84,"#0d93e8"],[364,84,"#0d93e8"],[371,84,"#0d93e8"],[378,84,"#0d93e8"],[385,84,"#0d93e8"],[392,84,"#0d93e8"],[399,84,"#0d93e8"],[406,84,"#0d93e8"],[413,84,"#0d93e8"],[420,84,"#0d96ee"],[63,91,"#189ff4"],[70,91,"#189ff4"],[77,91,"#189ff4"],[84,91,"#189ff4"],[91,91,"#189ff4"],[98,91,"#189ff4"],[105,91,"#189ff4"],[112,91,"#189ff4"],[119,91,"#189ff4"],[126,91,"#189ff4"],[133,91,"#189ff4"],[140,91,"#189ff4"],[147,91,"#189ff4"],[154,91,"#189ff4"],[161,91,"#189ff4"],[168,91,"#189ff4"],[175,91,"#189ff4"],[182,91,"#189ff4"],[189,91,"#189ff4"],[196,91,"#189ff4"],[203,91,"#189ff4"],[210,91,"#189ff4"],[217,91,"#189ff4"],[224,91,"#189ff4"],[231,91,"#189ff4"],[238,91,"#189ff4"],[245,91,"#189ff4"],[252,91,"#189ff4"],[259,91,"#189ff4"],[266,91,"#189ff4"],[273,91,"#189ff4"],[280,91,"#189ff4"],[287,91,"#189ff4"],[294,91,"#189ff4"],[301,91,"#189ff4"],[308,91,"#189ff4"],[315,91,"#0f8bdb"],[322,91,"#1088d6"],[329,91,"#1088d6"],[336,91,"#1088d6"],[343,91,"#0d93e8"],[350,91,"#0d93e8"],[357,91,"#0d93e8"],[364,91,"#0d93e8"],[371,91,"#0d93e8"],[378,91,"#0d93e8"],[385,91,"#0d93e8"],[392,91,"#0d93e8"],[399,91,"#0d93e8"],[406,91,"#0d93e8"],[413,91,"#0d93e8"],[420,91,"#0d93e8"],[427,91,"#0e91e4"],[56,98,"#189ff4"],[63,98,"#189ff4"],[70,98,"#189ff4"],[77,98,"#189ff4"],[84,98,"#189ff4"],[91,98,"#189ff4"],[98,98,"#189ff4"],[105,98,"#189ff4"],[112,98,"#189ff4"],[119,98,"#189ff4"],[126,98,"#189ff4"],[133,98,"#189ff4"],[140,98,"#189ff4"],[147,98,"#189ff4"],[154,98,"#189ff4"],[161,98,"#189ff4"],[168,98,"#189ff4"],[175,98,"#189ff4"],[182,98,"#189ff4"],[189,98,"#189ff4"],[196,98,"#189ff4"],[203,98,"#189ff4"],[210,98,"#189ff4"],[217,98,"#189ff4"],[224,98,"#189ff4"],[231,98,"#189ff4"],[238,98,"#189ff4"],[245,98,"#189ff4"],[252,98,"#189ff4"],[259,98,"#189ff4"],[266,98,"#189ff4"],[273,98,"#189ff4"],[280,98,"#189ff4"],[287,98,"#189ff4"],[294,98,"#189ff4"],[301,98,"#189ff4"],[308,98,"#189ff4"],[315,98,"#1088d6"],[322,98,"#1088d6"],[329,98,"#1088d6"],[336,98,"#0d94e9"],[343,98,"#0d93e8"],[350,98,"#0d93e8"],[357,98,"#0d93e8"],[364,98,"#0d93e8"],[371,98,"#0d93e8"],[378,98,"#0d93e8"],[385,98,"#0d93e8"],[392,98,"#0d93e8"],[399,98,"#0d93e8"],[406,98,"#0d93e8"],[413,98,"#0d93e8"],[420,98,"#0d93e8"],[427,98,"#0d93e8"],[434,98,"#0d96ee"],[49,105,"#0d93e8"],[56,105,"#189ff4"],[63,105,"#189ff4"],[70,105,"#189ff4"],[77,105,"#189ff4"],[84,105,"#189ff4"],[91,105,"#189ff4"],[98,105,"#189ff4"],[105,105,"#189ff4"],[112,105,"#189ff4"],[119,105,"#189ff4"],[126,105,"#189ff4"],[133,105,"#189ff4"],[140,105,"#189ff4"],[147,105,"#189ff4"],[154,105,"#189ff4"],[161,105,"#189ff4"],[168,105,"#189ff4"],[175,105,"#189ff4"],[182,105,"#189ff4"],[189,105,"#189ff4"],[196,105,"#189ff4"],[203,105,"#189ff4"],[210,105,"#189ff4"],[217,105,"#189ff4"],[224,105,"#189ff4"],[231,105,"#189ff4"],[238,105,"#189ff4"],[245,105,"#189ff4"],[252,105,"#189ff4"],[259,105,"#189ff4"],[266,105,"#189ff4"],[273,105,"#189ff4"],[280,105,"#189ff4"],[287,105,"#189ff4"],[294,105,"#189ff4"],[301,105,"#189ff4"],[308,105,"#1088d6"],[315,105,"#1088d6"],[322,105,"#1088d6"],[329,105,"#1088d6"],[336,105,"#0d93e8"],[343,105,"#0d93e8"],[350,105,"#0d93e8"],[357,105,"#0d93e8"],[364,105,"#0d93e8"],[371,105,"#0d93e8"],[378,105,"#0d93e8"],[385,105,"#0d93e8"],[392,105,"#0d93e8"],[399,105,"#0d93e8"],[406,105,"#0d93e8"],[413,105,"#0d93e8"],[420,105,"#0d93e8"],[427,105,"#0d93e8"],[434,105,"#0d93e8"],[441,105,"#0e96ee"],[42,112,"#0f8ee0"],[49,112,"#189ff4"],[56,112,"#189ff4"],[63,112,"#189ff4"],[70,112,"#189ff4"],[77,112,"#189ff4"],[84,112,"#189ff4"],[91,112,"#189ff4"],[98,112,"#189ff4"],[105,112,"#189ff4"],[112,112,"#189ff4"],[119,112,"#189ff4"],[126,112,"#189ff4"],[133,112,"#189ff4"],[140,112,"#189ff4"],[147,112,"#189ff4"],[154,112,"#189ff4"],[161,112,"#189ff4"],[168,112,"#189ff4"],[175,112,"#189ff4"],[182,112,"#189ff4"],[189,112,"#189ff4"],[196,112,"#189ff4"],[203,112,"#189ff4"],[210,112,"#189ff4"],[217,112,"#189ff4"],[224,112,"#189ff4"],[231,112,"#189ff4"],[238,112,"#189ff4"],[245,112,"#189ff4"],[252,112,"#189ff4"],[259,112,"#189ff4"],[266,112,"#189ff4"],[273,112,"#189ff4"],[280,112,"#189ff4"],[287,112,"#189ff4"],[294,112,"#189ff4"],[301,112,"#0e94ea"],[308,112,"#1088d6"],[315,112,"#1088d6"],[322,112,"#1088d6"],[329,112,"#0d94e9"],[336,112,"#0d93e8"],[343,112,"#0d93e8"],[350,112,"#0d93e8"],[357,112,"#0d93e8"],[364,112,"#0d93e8"],[371,112,"#0d93e8"],[378,112,"#0d93e8"],[385,112,"#0d93e8"],[392,112,"#0d93e8"],[399,112,"#0d93e8"],[406,112,"#0d93e8"],[413,112,"#0d93e8"],[420,112,"#0d93e8"],[427,112,"#0d93e8"],[434,112,"#0d93e8"],[441,112,"#0d93e8"],[42,119,"#189ff4"],[49,119,"#189ff4"],[56,119,"#189ff4"],[63,119,"#189ff4"],[70,119,"#189ff4"],[77,119,"#189ff4"],[84,119,"#189ff4"],[91,119,"#189ff4"],[98,119,"#189ff4"],[105,119,"#189ff4"],[112,119,"#189ff4"],[119,119,"#189ff4"],[126,119,"#189ff4"],[133,119,"#189ff4"],[140,119,"#189ff4"],[147,119,"#189ff4"],[154,119,"#189ff4"],[161,119,"#189ff4"],[168,119,"#189ff4"],[175,119,"#189ff4"],[182,119,"#189ff4"],[189,119,"#189ff4"],[196,119,"#189ff4"],[203,119,"#189ff4"],[210,119,"#189ff4"],[217,119,"#189ff4"],[224,119,"#189ff4"],[231,119,"#189ff4"],[238,119,"#189ff4"],[245,119,"#189ff4"],[252,119,"#189ff4"],[259,119,"#189ff4"],[266,119,"#189ff4"],[273,119,"#189ff4"],[280,119,"#189ff4"],[287,119,"#189ff4"],[294,119,"#19a0f5"],[301,119,"#1088d6"],[308,119,"#1088d6"],[315,119,"#1088d6"],[322,119,"#1088d6"],[329,119,"#0d93e8"],[336,119,"#0d93e8"],[343,119,"#0d93e8"],[350,119,"#0d93e8"],[357,119,"#0d93e8"],[364,119,"#0d93e8"],[371,119,"#0d93e8"],[378,119,"#0d93e8"],[385,119,"#0d93e8"],[392,119,"#0d93e8"],[399,119,"#0d93e8"],[406,119,"#0d93e8"],[413,119,"#0d93e8"],[420,119,"#0d93e8"],[427,119,"#0d93e8"],[434,119,"#0d93e8"],[441,119,"#0d93e8"],[448,119,"#0d93e8"],[49,126,"#189ff4"],[56,126,"#189ff4"],[63,126,"#189ff4"],[70,126,"#189ff4"],[77,126,"#189ff4"],[84,126,"#189ff4"],[91,126,"#189ff4"],[98,126,"#189ff4"],[105,126,"#189ff4"],[112,126,"#189ff4"],[119,126,"#189ff4"],[126,126,"#189ff4"],[133,126,"#189ff4"],[140,126,"#189ff4"],[147,126,"#189ff4"],[154,126,"#189ff4"],[161,126,"#189ff4"],[168,126,"#189ff4"],[175,126,"#189ff4"],[182,126,"#189ff4"],[189,126,"#189ff4"],[196,126,"#189ff4"],[203,126,"#189ff4"],[210,126,"#189ff4"],[217,126,"#189ff4"],[224,126,"#189ff4"],[231,126,"#189ff4"],[238,126,"#189ff4"],[245,126,"#189ff4"],[252,126,"#189ff4"],[259,126,"#189ff4"],[266,126,"#189ff4"],[273,126,"#189ff4"],[280,126,"#189ff4"],[287,126,"#189ff4"],[294,126,"#1088d6"],[301,126,"#1088d6"],[308,126,"#1088d6"],[315,126,"#1088d6"],[322,126,"#0d93e8"],[329,126,"#0d93e8"],[336,126,"#0d93e8"],[343,126,"#0d93e8"],[350,126,"#0d93e8"],[357,126,"#0d93e8"],[364,126,"#0d93e8"],[371,126,"#0d93e8"],[378,126,"#0d93e8"],[385,126,"#0d93e8"],[392,126,"#0d93e8"],[399,126,"#0d93e8"],[406,126,"#0d93e8"],[413,126,"#0d93e8"],[420,126,"#0d93e8"],[427,126,"#0d93e8"],[434,126,"#0d93e8"],[441,126,"#0d93e8"],[448,126,"#0d93e8"],[455,126,"#1086d4"],[56,133,"#189ff4"],[63,133,"#189ff4"],[70,133,"#189ff4"],[77,133,"#189ff4"],[84,133,"#189ff4"],[91,133,"#189ff4"],[98,133,"#189ff4"],[105,133,"#189ff4"],[112,133,"#189ff4"],[119,133,"#189ff4"],[126,133,"#189ff4"],[133,133,"#189ff4"],[140,133,"#189ff4"],[147,133,"#189ff4"],[154,133,"#189ff4"],[161,133,"#189ff4"],[168,133,"#189ff4"],[175,133,"#189ff4"],[182,133,"#189ff4"],[189,133,"#189ff4"],[196,133,"#189ff4"],[203,133,"#189ff4"],[210,133,"#189ff4"],[217,133,"#189ff4"],[224,133,"#189ff4"],[231,133,"#189ff4"],[238,133,"#189ff4"],[245,133,"#189ff4"],[252,133,"#189ff4"],[259,133,"#189ff4"],[266,133,"#189ff4"],[273,133,"#189ff4"],[280,133,"#189ff4"],[287,133,"#1088d6"],[294,133,"#1088d6"],[301,133,"#1088d6"],[308,133,"#1088d6"],[315,133,"#0d94e9"],[322,133,"#0d93e8"],[329,133,"#0d93e8"],[336,133,"#0d93e8"],[343,133,"#0d93e8"],[350,133,"#0d93e8"],[357,133,"#0d93e8"],[364,133,"#0d93e8"],[371,133,"#0d93e8"],[378,133,"#0d93e8"],[385,133,"#0d93e8"],[392,133,"#0d93e8"],[399,133,"#0d93e8"],[406,133,"#0d93e8"],[413,133,"#0d93e8"],[420,133,"#0d93e8"],[427,133,"#0d93e8"],[434,133,"#0d93e8"],[441,133,"#0d93e8"],[448,133,"#0f8cdc"],[455,133,"#1088d6"],[49,140,"#1088d6"],[56,140,"#1088d6"],[63,140,"#189ff4"],[70,140,"#189ff4"],[77,140,"#189ff4"],[84,140,"#189ff4"],[91,140,"#189ff4"],[98,140,"#189ff4"],[105,140,"#189ff4"],[112,140,"#189ff4"],[119,140,"#189ff4"],[126,140,"#189ff4"],[133,140,"#189ff4"],[140,140,"#189ff4"],[147,140,"#189ff4"],[154,140,"#189ff4"],[161,140,"#189ff4"],[168,140,"#189ff4"],[175,140,"#189ff4"],[182,140,"#189ff4"],[189,140,"#189ff4"],[196,140,"#189ff4"],[203,140,"#189ff4"],[210,140,"#189ff4"],[217,140,"#189ff4"],[224,140,"#189ff4"],[231,140,"#189ff4"],[238,140,"#189ff4"],[245,140,"#189ff4"],[252,140,"#189ff4"],[259,140,"#189ff4"],[266,140,"#189ff4"],[273,140,"#189ff4"],[280,140,"#1088d6"],[287,140,"#1088d6"],[294,140,"#1088d6"],[301,140,"#1088d6"],[308,140,"#1088d6"],[315,140,"#0d93e8"],[322,140,"#0d93e8"],[329,140,"#0d93e8"],[336,140,"#0d93e8"],[343,140,"#0d93e8"],[350,140,"#0d93e8"],[357,140,"#0d93e8"],[364,140,"#0d93e8"],[371,140,"#0d93e8"],[378,140,"#0d93e8"],[385,140,"#0d93e8"],[392,140,"#0d93e8"],[399,140,"#0d93e8"],[406,140,"#0d93e8"],[413,140,"#0d93e8"],[420,140,"#0d93e8"],[427,140,"#0d93e8"],[434,140,"#1088d6"],[441,140,"#1088d6"],[448,140,"#1088d6"],[455,140,"#1088d6"],[462,140,"#1088d6"],[49,147,"#1088d6"],[56,147,"#1088d6"],[63,147,"#1088d6"],[70,147,"#189ff4"],[77,147,"#189ff4"],[84,147,"#189ff4"],[91,147,"#189ff4"],[98,147,"#189ff4"],[105,147,"#189ff4"],[112,147,"#189ff4"],[119,147,"#189ff4"],[126,147,"#189ff4"],[133,147,"#189ff4"],[140,147,"#189ff4"],[147,147,"#189ff4"],[154,147,"#189ff4"],[161,147,"#189ff4"],[168,147,"#189ff4"],[175,147,"#189ff4"],[182,147,"#189ff4"],[189,147,"#189ff4"],[196,147,"#189ff4"],[203,147,"#189ff4"],[210,147,"#189ff4"],[217,147,"#189ff4"],[224,147,"#189ff4"],[231,147,"#189ff4"],[238,147,"#189ff4"],[245,147,"#189ff4"],[252,147,"#189ff4"],[259,147,"#189ff4"],[266,147,"#189ef3"],[273,147,"#1088d6"],[280,147,"#1088d6"],[287,147,"#1088d6"],[294,147,"#1088d6"],[301,147,"#1087d5"],[308,147,"#0d93e8"],[315,147,"#0d93e8"],[322,147,"#0d93e8"],[329,147,"#0d93e8"],[336,147,"#0d93e8"],[343,147,"#0d93e8"],[350,147,"#0d93e8"],[357,147,"#0d93e8"],[364,147,"#0d93e8"],[371,147,"#0d93e8"],[378,147,"#0d93e8"],[385,147,"#0d93e8"],[392,147,"#0d93e8"],[399,147,"#0d93e8"],[406,147,"#0d93e8"],[413,147,"#0d93e8"],[420,147,"#1087d5"],[427,147,"#1088d6"],[434,147,"#1088d6"],[441,147,"#1088d6"],[448,147,"#1088d6"],[455,147,"#1088d6"],[462,147,"#1088d6"],[469,147,"#1092e6"],[483,147,"#0d95eb"],[490,147,"#0f89d8"],[42,154,"#1087d5"],[49,154,"#1088d6"],[56,154,"#1088d6"],[63,154,"#1088d6"],[70,154,"#1088d6"],[77,154,"#1199ef"],[84,154,"#189ff4"],[91,154,"#189ff4"],[98,154,"#189ff4"],[105,154,"#189ff4"],[112,154,"#189ff4"],[119,154,"#189ff4"],[126,154,"#189ff4"],[133,154,"#189ff4"],[140,154,"#189ff4"],[147,154,"#189ff4"],[154,154,"#189ff4"],[161,154,"#189ff4"],[168,154,"#189ff4"],[175,154,"#189ff4"],[182,154,"#189ff4"],[189,154,"#189ff4"],[196,154,"#189ff4"],[203,154,"#189ff4"],[210,154,"#189ff4"],[217,154,"#189ff4"],[224,154,"#189ff4"],[231,154,"#189ff4"],[238,154,"#189ff4"],[245,154,"#189ff4"],[252,154,"#189ff4"],[259,154,"#0e8ada"],[266,154,"#1088d6"],[273,154,"#1088d6"],[280,154,"#1088d6"],[287,154,"#1088d6"],[294,154,"#1087d5"],[301,154,"#0d93e8"],[308,154,"#0d93e8"],[315,154,"#0d93e8"],[322,154,"#0d93e8"],[329,154,"#0d93e8"],[336,154,"#0d93e8"],[343,154,"#0d93e8"],[350,154,"#0d93e8"],[357,154,"#0d93e8"],[364,154,"#0d93e8"],[371,154,"#0d93e8"],[378,154,"#0d93e8"],[385,154,"#0d93e8"],[392,154,"#0d93e8"],[399,154,"#0d93e8"],[406,154,"#0d94e9"],[413,154,"#1088d6"],[420,154,"#1088d6"],[427,154,"#1088d6"],[434,154,"#1088d6"],[441,154,"#1088d6"],[448,154,"#1088d6"],[455,154,"#1088d5"],[462,154,"#1197ec"],[469,154,"#189ff4"],[476,154,"#189ff4"],[483,154,"#189ff4"],[490,154,"#1097ec"],[42,161,"#0d93e8"],[49,161,"#1088d6"],[56,161,"#1088d6"],[63,161,"#1088d6"],[70,161,"#1088d6"],[77,161,"#1088d6"],[84,161,"#1088d6"],[91,161,"#199ff4"],[98,161,"#189ff4"],[105,161,"#189ff4"],[112,161,"#189ff4"],[119,161,"#189ff4"],[126,161,"#189ff4"],[133,161,"#189ff4"],[140,161,"#189ff4"],[147,161,"#189ff4"],[154,161,"#189ff4"],[161,161,"#189ff4"],[168,161,"#189ff4"],[175,161,"#189ff4"],[182,161,"#189ff4"],[189,161,"#189ff4"],[196,161,"#189ff4"],[203,161,"#189ff4"],[210,161,"#189ff4"],[217,161,"#189ff4"],[224,161,"#189ff4"],[231,161,"#189ff4"],[238,161,"#189ff4"],[245,161,"#18a0f5"],[252,161,"#1088d6"],[259,161,"#1088d6"],[266,161,"#1088d6"],[273,161,"#1088d6"],[280,161,"#1088d6"],[287,161,"#0f8bdb"],[294,161,"#0d93e8"],[301,161,"#0d93e8"],[308,161,"#0d93e8"],[315,161,"#0d93e8"],[322,161,"#0d93e8"],[329,161,"#0d93e8"],[336,161,"#0d93e8"],[343,161,"#0d93e8"],[350,161,"#0d93e8"],[357,161,"#0d93e8"],[364,161,"#0d93e8"],[371,161,"#0d93e8"],[378,161,"#0d93e8"],[385,161,"#0d93e8"],[392,161,"#0d93e8"],[399,161,"#0f8bdb"],[406,161,"#1088d6"],[413,161,"#1088d6"],[420,161,"#1088d6"],[427,161,"#1088d6"],[434,161,"#1088d6"],[441,161,"#0f8ada"],[448,161,"#189ff4"],[455,161,"#189ff4"],[462,161,"#189ff4"],[469,161,"#189ff4"],[476,161,"#189ff4"],[483,161,"#189ff4"],[490,161,"#189ff4"],[497,161,"#0f9df7"],[35,168,"#1087d5"],[42,168,"#0d93e8"],[49,168,"#0d93e8"],[56,168,"#0f89d9"],[63,168,"#1088d6"],[70,168,"#1088d6"],[77,168,"#1088d6"],[84,168,"#1088d6"],[91,168,"#1088d6"],[98,168,"#1087d4"],[105,168,"#139aef"],[112,168,"#189ff4"],[119,168,"#189ff4"],[126,168,"#189ff4"],[133,168,"#189ff4"],[140,168,"#189ff4"],[147,168,"#189ff4"],[154,168,"#189ff4"],[161,168,"#189ff4"],[168,168,"#189ff4"],[175,168,"#189ff4"],[182,168,"#189ff4"],[189,168,"#189ff4"],[196,168,"#189ff4"],[203,168,"#189ff4"],[210,168,"#189ff4"],[217,168,"#189ff4"],[224,168,"#189ff4"],[231,168,"#159cf1"],[238,168,"#1088d6"],[245,168,"#1088d6"],[252,168,"#1088d6"],[259,168,"#1088d6"],[266,168,"#1088d6"],[273,168,"#1088d6"],[280,168,"#0d94e9"],[287,168,"#0d93e8"],[294,168,"#0d93e8"],[301,168,"#0d93e8"],[308,168,"#0d93e8"],[315,168,"#0d93e8"],[322,168,"#0d93e8"],[329,168,"#0d93e8"],[336,168,"#0d93e8"],[343,168,"#0d93e8"],[350,168,"#0d93e8"],[357,168,"#0d93e8"],[364,168,"#0d93e8"],[371,168,"#0d93e8"],[378,168,"#0d93e8"],[385,168,"#0d93e8"],[392,168,"#0e8bdb"],[399,168,"#1088d6"],[406,168,"#1088d6"],[413,168,"#1088d6"],[420,168,"#1088d6"],[427,168,"#1088d5"],[434,168,"#189ff4"],[441,168,"#189ff4"],[448,168,"#189ff4"],[455,168,"#189ff4"],[462,168,"#189ff4"],[469,168,"#189ff4"],[476,168,"#189ff4"],[483,168,"#189ff4"],[490,168,"#189ff4"],[497,168,"#18a0f4"],[35,175,"#0d93e8"],[42,175,"#0d93e8"],[49,175,"#0d93e8"],[56,175,"#0d93e8"],[63,175,"#0d93e8"],[70,175,"#1088d6"],[77,175,"#1088d6"],[84,175,"#1088d6"],[91,175,"#1088d6"],[98,175,"#1088d6"],[105,175,"#1088d6"],[112,175,"#1088d6"],[119,175,"#0e8ddf"],[126,175,"#179ef3"],[133,175,"#189ff4"],[140,175,"#189ff4"],[147,175,"#189ff4"],[154,175,"#189ff4"],[161,175,"#189ff4"],[168,175,"#189ff4"],[175,175,"#189ff4"],[182,175,"#189ff4"],[189,175,"#189ff4"],[196,175,"#189ff4"],[203,175,"#189ff4"],[210,175,"#169df3"],[217,175,"#1088d5"],[224,175,"#1088d6"],[231,175,"#1088d6"],[238,175,"#1088d6"],[245,175,"#1088d6"],[252,175,"#1088d6"],[259,175,"#1088d6"],[266,175,"#1088d5"],[273,175,"#0d93e8"],[280,175,"#0d93e8"],[287,175,"#0d93e8"],[294,175,"#0d93e8"],[301,175,"#0d93e8"],[308,175,"#0d93e8"],[315,175,"#0d93e8"],[322,175,"#0d93e8"],[329,175,"#0d93e8"],[336,175,"#0d93e8"],[343,175,"#0d93e8"],[350,175,"#0d93e8"],[357,175,"#0d93e8"],[364,175,"#0d93e8"],[371,175,"#0d93e8"],[378,175,"#0d93e8"],[385,175,"#1087d5"],[392,175,"#1088d6"],[399,175,"#1088d6"],[406,175,"#1088d6"],[413,175,"#1088d6"],[420,175,"#0e94ea"],[427,175,"#189ff4"],[434,175,"#189ff4"],[441,175,"#189ff4"],[448,175,"#189ff4"],[455,175,"#189ff4"],[462,175,"#189ff4"],[469,175,"#189ff4"],[476,175,"#189ff4"],[483,175,"#189ff4"],[490,175,"#189ff4"],[497,175,"#189ff4"],[28,182,"#0e9bf4"],[35,182,"#0d93e8"],[42,182,"#0d93e8"],[49,182,"#0d93e8"],[56,182,"#0d93e8"],[63,182,"#0d93e8"],[70,182,"#0d93e8"],[77,182,"#0d92e7"],[84,182,"#1088d6"],[91,182,"#1088d6"],[98,182,"#1088d6"],[105,182,"#1088d6"],[112,182,"#1088d6"],[119,182,"#1088d6"],[126,182,"#1088d6"],[133,182,"#1088d6"],[140,182,"#1088d6"],[147,182,"#1088d6"],[154,182,"#0f8ad9"],[161,182,"#0f8bdb"],[168,182,"#0f8bdb"],[175,182,"#0f8bdb"],[182,182,"#1087d5"],[189,182,"#1088d6"],[196,182,"#1088d6"],[203,182,"#1088d6"],[210,182,"#1088d6"],[217,182,"#1088d6"],[224,182,"#1088d6"],[231,182,"#1088d6"],[238,182,"#1088d6"],[245,182,"#1088d6"],[252,182,"#1088d6"],[259,182,"#0d93e8"],[266,182,"#0d93e8"],[273,182,"#0d93e8"],[280,182,"#0d93e8"],[287,182,"#0d93e8"],[294,182,"#0d93e8"],[301,182,"#0d93e8"],[308,182,"#0d93e8"],[315,182,"#0d93e8"],[322,182,"#0d93e8"],[329,182,"#0d93e8"],[336,182,"#0d93e8"],[343,182,"#0d93e8"],[350,182,"#0d93e8"],[357,182,"#0d93e8"],[364,182,"#0d93e8"],[371,182,"#0d93e8"],[378,182,"#1087d5"],[385,182,"#1088d6"],[392,182,"#1088d6"],[399,182,"#1088d6"],[406,182,"#1088d6"],[413,182,"#1197ec"],[420,182,"#189ff4"],[427,182,"#189ff4"],[434,182,"#189ff4"],[441,182,"#189ff4"],[448,182,"#189ff4"],[455,182,"#189ff4"],[462,182,"#189ff4"],[469,182,"#189ff4"],[476,182,"#189ff4"],[483,182,"#189ff4"],[490,182,"#189ff4"],[497,182,"#189ff4"],[504,182,"#0f92e6"],[28,189,"#0d94e9"],[35,189,"#0d93e8"],[42,189,"#0d93e8"],[49,189,"#0d93e8"],[56,189,"#0d93e8"],[63,189,"#0d93e8"],[70,189,"#0d93e8"],[77,189,"#0d93e8"],[84,189,"#0d93e8"],[91,189,"#0d94e9"],[98,189,"#1088d6"],[105,189,"#1088d6"],[112,189,"#1088d6"],[119,189,"#1088d6"],[126,189,"#1088d6"],[133,189,"#1088d6"],[140,189,"#1088d6"],[147,189,"#1088d6"],[154,189,"#1088d6"],[161,189,"#1088d6"],[168,189,"#1088d6"],[175,189,"#1088d6"],[182,189,"#1088d6"],[189,189,"#1088d6"],[196,189,"#1088d6"],[203,189,"#1088d6"],[210,189,"#1088d6"],[217,189,"#1088d6"],[224,189,"#1088d6"],[231,189,"#1088d6"],[238,189,"#1087d5"],[245,189,"#0d93e8"],[252,189,"#0d93e8"],[259,189,"#0d93e8"],[266,189,"#0d93e8"],[273,189,"#0d93e8"],[280,189,"#0d93e8"],[287,189,"#0d93e8"],[294,189,"#0d93e8"],[301,189,"#0d93e8"],[308,189,"#0d93e8"],[315,189,"#0d93e8"],[322,189,"#0d93e8"],[329,189,"#0d93e8"],[336,189,"#0d93e8"],[343,189,"#0d93e8"],[350,189,"#0d93e8"],[357,189,"#0d93e8"],[364,189,"#0d93e8"],[371,189,"#0f8cdc"],[378,189,"#1088d6"],[385,189,"#1088d6"],[392,189,"#1088d6"],[399,189,"#1088d6"],[406,189,"#139aef"],[413,189,"#189ff4"],[420,189,"#189ff4"],[427,189,"#189ff4"],[434,189,"#189ff4"],[441,189,"#189ff4"],[448,189,"#189ff4"],[455,189,"#189ff4"],[462,189,"#189ff4"],[469,189,"#189ff4"],[476,189,"#189ff4"],[483,189,"#189ff4"],[490,189,"#189ff4"],[497,189,"#189ff4"],[504,189,"#199ff4"],[28,196,"#0d93e8"],[35,196,"#0d93e8"],[42,196,"#0d93e8"],[49,196,"#0d93e8"],[56,196,"#0d93e8"],[63,196,"#0d93e8"],[70,196,"#0d93e8"],[77,196,"#0d93e8"],[84,196,"#0d93e8"],[91,196,"#0d93e8"],[98,196,"#0d93e8"],[105,196,"#0d93e8"],[112,196,"#0e8fe1"],[119,196,"#1088d6"],[126,196,"#1088d6"],[133,196,"#1088d6"],[140,196,"#1088d6"],[147,196,"#1088d6"],[154,196,"#1088d6"],[161,196,"#1088d6"],[168,196,"#1088d6"],[175,196,"#1088d6"],[182,196,"#1088d6"],[189,196,"#1088d6"],[196,196,"#1088d6"],[203,196,"#1088d6"],[210,196,"#1088d6"],[217,196,"#1087d5"],[224,196,"#0d92e7"],[231,196,"#0d93e8"],[238,196,"#0d93e8"],[245,196,"#0d93e8"],[252,196,"#0d93e8"],[259,196,"#0d93e8"],[266,196,"#0d93e8"],[273,196,"#0d93e8"],[280,196,"#0d93e8"],[287,196,"#0d93e8"],[294,196,"#0d93e8"],[301,196,"#0d93e8"],[308,196,"#0d93e8"],[315,196,"#0d93e8"],[322,196,"#0d93e8"],[329,196,"#0d93e8"],[336,196,"#0d93e8"],[343,196,"#0d93e8"],[350,196,"#0d93e8"],[357,196,"#0d93e8"],[364,196,"#0d93e8"],[371,196,"#1088d6"],[378,196,"#1088d6"],[385,196,"#1088d6"],[392,196,"#1088d6"],[399,196,"#179ff4"],[406,196,"#189ff4"],[413,196,"#189ff4"],[420,196,"#189ff4"],[427,196,"#189ff4"],[434,196,"#189ff4"],[441,196,"#189ff4"],[448,196,"#189ff4"],[455,196,"#189ff4"],[462,196,"#189ff4"],[469,196,"#189ff4"],[476,196,"#189ff4"],[483,196,"#189ff4"],[490,196,"#189ff4"],[497,196,"#189ff4"],[504,196,"#189ff4"],[21,203,"#0e8fe0"],[28,203,"#0d93e8"],[35,203,"#0d93e8"],[42,203,"#0d93e8"],[49,203,"#0d93e8"],[56,203,"#0d93e8"],[63,203,"#0d93e8"],[70,203,"#0d93e8"],[77,203,"#0d93e8"],[84,203,"#0d93e8"],[91,203,"#0d93e8"],[98,203,"#0d93e8"],[105,203,"#0d93e8"],[112,203,"#0d93e8"],[119,203,"#0d93e8"],[126,203,"#0d93e8"],[133,203,"#0d94e9"],[140,203,"#0d94e9"],[147,203,"#0f8ddf"],[154,203,"#0f8ddf"],[161,203,"#0f8ddf"],[168,203,"#0f8ddf"],[175,203,"#0f8ddf"],[182,203,"#0f8ddf"],[189,203,"#0e8ee1"],[196,203,"#0d94e9"],[203,203,"#0d93e8"],[210,203,"#0d93e8"],[217,203,"#0d93e8"],[224,203,"#0d93e8"],[231,203,"#0d93e8"],[238,203,"#0d93e8"],[245,203,"#0d93e8"],[252,203,"#0d93e8"],[259,203,"#0d93e8"],[266,203,"#0d93e8"],[273,203,"#0d93e8"],[280,203,"#0d93e8"],[287,203,"#0d93e8"],[294,203,"#0d93e8"],[301,203,"#0d93e8"],[308,203,"#0d93e8"],[315,203,"#0d93e8"],[322,203,"#0d93e8"],[329,203,"#0d93e8"],[336,203,"#0d93e8"],[343,203,"#0d93e8"],[350,203,"#0d93e8"],[357,203,"#0d93e8"],[364,203,"#1088d6"],[371,203,"#1088d6"],[378,203,"#1088d6"],[385,203,"#1088d6"],[392,203,"#139aef"],[399,203,"#189ff4"],[406,203,"#189ff4"],[413,203,"#189ff4"],[420,203,"#189ff4"],[427,203,"#189ff4"],[434,203,"#189ff4"],[441,203,"#189ff4"],[448,203,"#189ff4"],[455,203,"#189ff4"],[462,203,"#189ff4"],[469,203,"#189ff4"],[476,203,"#189ff4"],[483,203,"#189ff4"],[490,203,"#189ff4"],[497,203,"#189ff4"],[504,203,"#189ff4"],[511,203,"#0e94e9"],[21,210,"#1086d3"],[28,210,"#0d93e8"],[35,210,"#0d93e8"],[42,210,"#0d93e8"],[49,210,"#0d93e8"],[56,210,"#0d93e8"],[63,210,"#0d93e8"],[70,210,"#0d93e8"],[77,210,"#0d93e8"],[84,210,"#0d93e8"],[91,210,"#0d93e8"],[98,210,"#0d93e8"],[105,210,"#0d93e8"],[112,210,"#0d93e8"],[119,210,"#0d93e8"],[126,210,"#0d93e8"],[133,210,"#0d93e8"],[140,210,"#0d93e8"],[147,210,"#0d93e8"],[154,210,"#0d93e8"],[161,210,"#0d93e8"],[168,210,"#0d93e8"],[175,210,"#0d93e8"],[182,210,"#0d93e8"],[189,210,"#0d93e8"],[196,210,"#0d93e8"],[203,210,"#0d93e8"],[210,210,"#0d93e8"],[217,210,"#0d93e8"],[224,210,"#0d93e8"],[231,210,"#0d93e8"],[238,210,"#0d93e8"],[245,210,"#0d93e8"],[252,210,"#0d93e8"],[259,210,"#0d93e8"],[266,210,"#0d93e8"],[273,210,"#0d93e8"],[280,210,"#0d93e8"],[287,210,"#0d93e8"],[294,210,"#0d93e8"],[301,210,"#0d93e8"],[308,210,"#0d93e8"],[315,210,"#0d93e8"],[322,210,"#0d93e8"],[329,210,"#0d93e8"],[336,210,"#0d93e8"],[343,210,"#0d93e8"],[350,210,"#0d93e8"],[357,210,"#1088d6"],[364,210,"#1088d6"],[371,210,"#1088d6"],[378,210,"#1088d6"],[385,210,"#0d91e6"],[392,210,"#189ff4"],[399,210,"#189ff4"],[406,210,"#189ff4"],[413,210,"#189ff4"],[420,210,"#189ff4"],[427,210,"#189ff4"],[434,210,"#189ff4"],[441,210,"#189ff4"],[448,210,"#189ff4"],[455,210,"#189ff4"],[462,210,"#189ff4"],[469,210,"#189ff4"],[476,210,"#189ff4"],[483,210,"#189ff4"],[490,210,"#189ff4"],[497,210,"#189ff4"],[504,210,"#189ff4"],[511,210,"#189ff4"],[21,217,"#0d93e8"],[28,217,"#0d93e8"],[35,217,"#0d93e8"],[42,217,"#0d93e8"],[49,217,"#0d93e8"],[56,217,"#0d93e8"],[63,217,"#0d93e8"],[70,217,"#0d93e8"],[77,217,"#0d93e8"],[84,217,"#0d93e8"],[91,217,"#0d93e8"],[98,217,"#0d93e8"],[105,217,"#0d93e8"],[112,217,"#0d93e8"],[119,217,"#0d93e8"],[126,217,"#0d93e8"],[133,217,"#0d93e8"],[140,217,"#0d93e8"],[147,217,"#0d93e8"],[154,217,"#0d93e8"],[161,217,"#0d93e8"],[168,217,"#0d93e8"],[175,217,"#0d93e8"],[182,217,"#0d93e8"],[189,217,"#0d93e8"],[196,217,"#0d93e8"],[203,217,"#0d93e8"],[210,217,"#0d93e8"],[217,217,"#0d93e8"],[224,217,"#0d93e8"],[231,217,"#0d93e8"],[238,217,"#0d93e8"],[245,217,"#0d93e8"],[252,217,"#0d93e8"],[259,217,"#0d93e8"],[266,217,"#0d93e8"],[273,217,"#0d93e8"],[280,217,"#0d93e8"],[287,217,"#0d93e8"],[294,217,"#0d93e8"],[301,217,"#0d93e8"],[308,217,"#0d93e8"],[315,217,"#0d93e8"],[322,217,"#0d93e8"],[329,217,"#0d93e8"],[336,217,"#0d93e8"],[343,217,"#0d93e8"],[350,217,"#0d93e8"],[357,217,"#1088d6"],[364,217,"#1088d6"],[371,217,"#1088d6"],[378,217,"#1088d5"],[385,217,"#189ff4"],[392,217,"#189ff4"],[399,217,"#189ff4"],[406,217,"#189ff4"],[413,217,"#189ff4"],[420,217,"#189ff4"],[427,217,"#189ff4"],[434,217,"#189ff4"],[441,217,"#189ff4"],[448,217,"#189ff4"],[455,217,"#189ff4"],[462,217,"#189ff4"],[469,217,"#189ff4"],[476,217,"#189ff4"],[483,217,"#189ff4"],[490,217,"#189ff4"],[497,217,"#189ff4"],[504,217,"#189ff4"],[511,217,"#189ff4"],[21,224,"#0d93e8"],[28,224,"#0d93e8"],[35,224,"#0d93e8"],[42,224,"#0d93e8"],[49,224,"#0d93e8"],[56,224,"#0d93e8"],[63,224,"#0d93e8"],[70,224,"#0d93e8"],[77,224,"#0d93e8"],[84,224,"#0d93e8"],[91,224,"#0d93e8"],[98,224,"#0d93e8"],[105,224,"#0d93e8"],[112,224,"#0d93e8"],[119,224,"#0d93e8"],[126,224,"#0d93e8"],[133,224,"#0d93e8"],[140,224,"#0d93e8"],[147,224,"#0d93e8"],[154,224,"#0d93e8"],[161,224,"#0d93e8"],[168,224,"#0d93e8"],[175,224,"#0d93e8"],[182,224,"#0d93e8"],[189,224,"#0d93e8"],[196,224,"#0d93e8"],[203,224,"#0d93e8"],[210,224,"#0d93e8"],[217,224,"#0d93e8"],[224,224,"#0d93e8"],[231,224,"#0d93e8"],[238,224,"#0d93e8"],[245,224,"#0d93e8"],[252,224,"#0d93e8"],[259,224,"#0d93e8"],[266,224,"#0d93e8"],[273,224,"#0d93e8"],[280,224,"#0d93e8"],[287,224,"#0d93e8"],[294,224,"#0d93e8"],[301,224,"#0d93e8"],[308,224,"#0d93e8"],[315,224,"#0d93e8"],[322,224,"#0d93e8"],[329,224,"#0d93e8"],[336,224,"#0d93e8"],[343,224,"#0d93e8"],[350,224,"#1088d6"],[357,224,"#1088d6"],[364,224,"#1088d6"],[371,224,"#1088d6"],[378,224,"#189ff4"],[385,224,"#189ff4"],[392,224,"#189ff4"],[399,224,"#189ff4"],[406,224,"#189ff4"],[413,224,"#189ff4"],[420,224,"#189ff4"],[427,224,"#189ff4"],[434,224,"#189ff4"],[441,224,"#189ff4"],[448,224,"#189ff4"],[455,224,"#189ff4"],[462,224,"#189ff4"],[469,224,"#189ff4"],[476,224,"#189ff4"],[483,224,"#189ff4"],[490,224,"#189ff4"],[497,224,"#189ff4"],[504,224,"#189ff4"],[511,224,"#189ff4"],[21,231,"#0d93e8"],[28,231,"#0d93e8"],[35,231,"#0d93e8"],[42,231,"#0d93e8"],[49,231,"#0d93e8"],[56,231,"#0d93e8"],[63,231,"#0d93e8"],[70,231,"#0d93e8"],[77,231,"#0d93e8"],[84,231,"#0d93e8"],[91,231,"#0d93e8"],[98,231,"#0d93e8"],[105,231,"#0d93e8"],[112,231,"#0d93e8"],[119,231,"#0d93e8"],[126,231,"#0d93e8"],[133,231,"#0d93e8"],[140,231,"#0d93e8"],[147,231,"#0d93e8"],[154,231,"#0d93e8"],[161,231,"#0d93e8"],[168,231,"#0d93e8"],[175,231,"#0d93e8"],[182,231,"#0d93e8"],[189,231,"#0d93e8"],[196,231,"#0d93e8"],[203,231,"#0d93e8"],[210,231,"#0d93e8"],[217,231,"#0d93e8"],[224,231,"#0d93e8"],[231,231,"#0d93e8"],[238,231,"#0d93e8"],[245,231,"#0d93e8"],[252,231,"#0d93e8"],[259,231,"#0d93e8"],[266,231,"#0d93e8"],[273,231,"#0d93e8"],[280,231,"#0d93e8"],[287,231,"#0d93e8"],[294,231,"#0d93e8"],[301,231,"#0d93e8"],[308,231,"#0d93e8"],[315,231,"#0d93e8"],[322,231,"#0d93e8"],[329,231,"#0d93e8"],[336,231,"#0d93e8"],[343,231,"#0d93e8"],[350,231,"#1088d6"],[357,231,"#1088d6"],[364,231,"#1088d6"],[371,231,"#0f8dde"],[378,231,"#189ff4"],[385,231,"#189ff4"],[392,231,"#189ff4"],[399,231,"#189ff4"],[406,231,"#189ff4"],[413,231,"#189ff4"],[420,231,"#189ff4"],[427,231,"#189ff4"],[434,231,"#189ff4"],[441,231,"#189ff4"],[448,231,"#189ff4"],[455,231,"#189ff4"],[462,231,"#189ff4"],[469,231,"#189ff4"],[476,231,"#189ff4"],[483,231,"#189ff4"],[490,231,"#189ff4"],[497,231,"#189ff4"],[504,231,"#189ff4"],[511,231,"#189ff4"],[21,238,"#0d93e8"],[28,238,"#0d93e8"],[35,238,"#0d93e8"],[42,238,"#0d93e8"],[49,238,"#0d93e8"],[56,238,"#0d93e8"],[63,238,"#0d93e8"],[70,238,"#0d93e8"],[77,238,"#0d93e8"],[84,238,"#0d93e8"],[91,238,"#0d93e8"],[98,238,"#0d93e8"],[105,238,"#0d93e8"],[112,238,"#0d93e8"],[119,238,"#0d93e8"],[126,238,"#0d93e8"],[133,238,"#0d93e8"],[140,238,"#0d93e8"],[147,238,"#0d93e8"],[154,238,"#0d93e8"],[161,238,"#0d93e8"],[168,238,"#0d93e8"],[175,238,"#0d93e8"],[182,238,"#0d93e8"],[189,238,"#0d93e8"],[196,238,"#0d93e8"],[203,238,"#0d93e8"],[210,238,"#0d93e8"],[217,238,"#0d93e8"],[224,238,"#0d93e8"],[231,238,"#0d93e8"],[238,238,"#0d93e8"],[245,238,"#0d93e8"],[252,238,"#0d93e8"],[259,238,"#0d93e8"],[266,238,"#0d93e8"],[273,238,"#0d93e8"],[280,238,"#0d93e8"],[287,238,"#0d93e8"],[294,238,"#0d93e8"],[301,238,"#0d93e8"],[308,238,"#0d93e8"],[315,238,"#0d93e8"],[322,238,"#0d93e8"],[329,238,"#0d93e8"],[336,238,"#0d93e8"],[343,238,"#0f8cde"],[350,238,"#1088d6"],[357,238,"#1088d6"],[364,238,"#1088d6"],[371,238,"#189ff4"],[378,238,"#189ff4"],[385,238,"#189ff4"],[392,238,"#189ff4"],[399,238,"#189ff4"],[406,238,"#189ff4"],[413,238,"#189ff4"],[420,238,"#189ff4"],[427,238,"#189ff4"],[434,238,"#189ff4"],[441,238,"#189ff4"],[448,238,"#189ff4"],[455,238,"#189ff4"],[462,238,"#189ff4"],[469,238,"#189ff4"],[476,238,"#189ff4"],[483,238,"#189ff4"],[490,238,"#189ff4"],[497,238,"#189ff4"],[504,238,"#189ff4"],[511,238,"#189ff4"],[14,245,"#1198ed"],[21,245,"#0d93e8"],[28,245,"#0d93e8"],[35,245,"#0d93e8"],[42,245,"#0d93e8"],[49,245,"#0d93e8"],[56,245,"#0d93e8"],[63,245,"#0d93e8"],[70,245,"#0d93e8"],[77,245,"#0d93e8"],[84,245,"#0d93e8"],[91,245,"#0d93e8"],[98,245,"#0d93e8"],[105,245,"#0d93e8"],[112,245,"#0d93e8"],[119,245,"#0d93e8"],[126,245,"#0d93e8"],[133,245,"#0d93e8"],[140,245,"#0d93e8"],[147,245,"#0d93e8"],[154,245,"#0d93e8"],[161,245,"#0d93e8"],[168,245,"#0d93e8"],[175,245,"#0d93e8"],[182,245,"#0d93e8"],[189,245,"#0d93e8"],[196,245,"#0d93e8"],[203,245,"#0d93e8"],[210,245,"#0d93e8"],[217,245,"#0d93e8"],[224,245,"#0d93e8"],[231,245,"#0d93e8"],[238,245,"#0d93e8"],[245,245,"#0d93e8"],[252,245,"#0d93e8"],[259,245,"#0d93e8"],[266,245,"#0d93e8"],[273,245,"#0d93e8"],[280,245,"#0d93e8"],[287,245,"#0d93e8"],[294,245,"#0d93e8"],[301,245,"#0d93e8"],[308,245,"#0d93e8"],[315,245,"#0d93e8"],[322,245,"#0d93e8"],[329,245,"#0d93e8"],[336,245,"#0d93e8"],[343,245,"#1088d6"],[350,245,"#1088d6"],[357,245,"#1088d6"],[364,245,"#0e8fe1"],[371,245,"#189ff4"],[378,245,"#189ff4"],[385,245,"#189ff4"],[392,245,"#189ff4"],[399,245,"#189ff4"],[406,245,"#189ff4"],[413,245,"#189ff4"],[420,245,"#189ff4"],[427,245,"#189ff4"],[434,245,"#189ff4"],[441,245,"#189ff4"],[448,245,"#189ff4"],[455,245,"#189ff4"],[462,245,"#189ff4"],[469,245,"#189ff4"],[476,245,"#189ff4"],[483,245,"#189ff4"],[490,245,"#189ff4"],[497,245,"#189ff4"],[504,245,"#189ff4"],[511,245,"#189ff4"],[14,252,"#0e95ea"],[21,252,"#0d93e8"],[28,252,"#0d93e8"],[35,252,"#0d93e8"],[42,252,"#0d93e8"],[49,252,"#0d93e8"],[56,252,"#0d93e8"],[63,252,"#0d93e8"],[70,252,"#0d93e8"],[77,252,"#0d93e8"],[84,252,"#0d93e8"],[91,252,"#0d93e8"],[98,252,"#0d93e8"],[105,252,"#0d93e8"],[112,252,"#0d93e8"],[119,252,"#0d93e8"],[126,252,"#0d93e8"],[133,252,"#0d93e8"],[140,252,"#0d93e8"],[147,252,"#0d93e8"],[154,252,"#0d93e8"],[161,252,"#0d93e8"],[168,252,"#0d93e8"],[175,252,"#0d93e8"],[182,252,"#0d93e8"],[189,252,"#0d93e8"],[196,252,"#0d93e8"],[203,252,"#0d93e8"],[210,252,"#0d93e8"],[217,252,"#0d93e8"],[224,252,"#0d93e8"],[231,252,"#0d93e8"],[238,252,"#0d93e8"],[245,252,"#0d93e8"],[252,252,"#0d93e8"],[259,252,"#0d93e8"],[266,252,"#0d93e8"],[273,252,"#0d93e8"],[280,252,"#0d93e8"],[287,252,"#0d93e8"],[294,252,"#0d93e8"],[301,252,"#0d93e8"],[308,252,"#0d93e8"],[315,252,"#0d93e8"],[322,252,"#0d93e8"],[329,252,"#0d93e8"],[336,252,"#0d93e9"],[343,252,"#1088d6"],[350,252,"#1088d6"],[357,252,"#1088d6"],[364,252,"#169df2"],[371,252,"#189ff4"],[378,252,"#189ff4"],[385,252,"#189ff4"],[392,252,"#189ff4"],[399,252,"#189ff4"],[406,252,"#189ff4"],[413,252,"#189ff4"],[420,252,"#189ff4"],[427,252,"#189ff4"],[434,252,"#189ff4"],[441,252,"#189ff4"],[448,252,"#189ff4"],[455,252,"#189ff4"],[462,252,"#189ff4"],[469,252,"#189ff4"],[476,252,"#189ff4"],[483,252,"#189ff4"],[490,252,"#189ff4"],[497,252,"#189ff4"],[504,252,"#189ff4"],[511,252,"#189ff4"],[518,252,"#129af2"],[14,259,"#0f89d8"],[21,259,"#0d93e8"],[28,259,"#0d93e8"],[35,259,"#0d93e8"],[42,259,"#0d93e8"],[49,259,"#0d93e8"],[56,259,"#0d93e8"],[63,259,"#0d93e8"],[70,259,"#0d93e8"],[77,259,"#0d93e8"],[84,259,"#0d93e8"],[91,259,"#0d93e8"],[98,259,"#0d93e8"],[105,259,"#0d93e8"],[112,259,"#0d93e8"],[119,259,"#0d93e8"],[126,259,"#0d93e8"],[133,259,"#0d93e8"],[140,259,"#0d93e8"],[147,259,"#0d93e8"],[154,259,"#0d93e8"],[161,259,"#0d93e8"],[168,259,"#0d93e8"],[175,259,"#0d93e8"],[182,259,"#0d93e8"],[189,259,"#0d93e8"],[196,259,"#0d93e8"],[203,259,"#0d93e8"],[210,259,"#0d93e8"],[217,259,"#0d93e8"],[224,259,"#0d93e8"],[231,259,"#0d93e8"],[238,259,"#0d93e8"],[245,259,"#0d93e8"],[252,259,"#0d93e8"],[259,259,"#0d93e8"],[266,259,"#0d93e8"],[273,259,"#0d93e8"],[280,259,"#0d93e8"],[287,259,"#0d93e8"],[294,259,"#0d93e8"],[301,259,"#0d93e8"],[308,259,"#0d93e8"],[315,259,"#0d93e8"],[322,259,"#0d93e8"],[329,259,"#0d93e8"],[336,259,"#0d94e9"],[343,259,"#1088d6"],[350,259,"#1088d6"],[357,259,"#1088d6"],[364,259,"#189ff4"],[371,259,"#189ff4"],[378,259,"#189ff4"],[385,259,"#189ff4"],[392,259,"#189ff4"],[399,259,"#189ff4"],[406,259,"#189ff4"],[413,259,"#189ff4"],[420,259,"#189ff4"],[427,259,"#189ff4"],[434,259,"#189ff4"],[441,259,"#189ff4"],[448,259,"#189ff4"],[455,259,"#189ff4"],[462,259,"#189ff4"],[469,259,"#189ff4"],[476,259,"#189ff4"],[483,259,"#189ff4"],[490,259,"#189ff4"],[497,259,"#189ff4"],[504,259,"#189ff4"],[511,259,"#189ff4"],[518,259,"#129cf3"],[14,266,"#1089d8"],[21,266,"#0d93e8"],[28,266,"#0d93e8"],[35,266,"#0d93e8"],[42,266,"#0d93e8"],[49,266,"#0d93e8"],[56,266,"#0d93e8"],[63,266,"#0d93e8"],[70,266,"#0d93e8"],[77,266,"#0d93e8"],[84,266,"#0d93e8"],[91,266,"#0d93e8"],[98,266,"#0d93e8"],[105,266,"#0d93e8"],[112,266,"#0d93e8"],[119,266,"#0d93e8"],[126,266,"#0d93e8"],[133,266,"#0d93e8"],[140,266,"#0d93e8"],[147,266,"#0d93e8"],[154,266,"#0d93e8"],[161,266,"#0d93e8"],[168,266,"#0d93e8"],[175,266,"#0d93e8"],[182,266,"#0d93e8"],[189,266,"#0d93e8"],[196,266,"#0d93e8"],[203,266,"#0d93e8"],[210,266,"#0d93e8"],[217,266,"#0d93e8"],[224,266,"#0d93e8"],[231,266,"#0d93e8"],[238,266,"#0d93e8"],[245,266,"#0d93e8"],[252,266,"#0d93e8"],[259,266,"#0d93e8"],[266,266,"#0d93e8"],[273,266,"#0d93e8"],[280,266,"#0d93e8"],[287,266,"#0d93e8"],[294,266,"#0d93e8"],[301,266,"#0d93e8"],[308,266,"#0d93e8"],[315,266,"#0d93e8"],[322,266,"#0d93e8"],[329,266,"#0d93e8"],[336,266,"#1088d6"],[343,266,"#1088d6"],[350,266,"#1088d6"],[357,266,"#0f8bdc"],[364,266,"#189ff4"],[371,266,"#189ff4"],[378,266,"#189ff4"],[385,266,"#189ff4"],[392,266,"#189ff4"],[399,266,"#189ff4"],[406,266,"#189ff4"],[413,266,"#189ff4"],[420,266,"#189ff4"],[427,266,"#189ff4"],[434,266,"#189ff4"],[441,266,"#189ff4"],[448,266,"#189ff4"],[455,266,"#189ff4"],[462,266,"#189ff4"],[469,266,"#189ff4"],[476,266,"#189ff4"],[483,266,"#189ff4"],[490,266,"#189ff4"],[497,266,"#189ff4"],[504,266,"#189ff4"],[511,266,"#189ff4"],[518,266,"#15a0f9"],[14,273,"#0f89d8"],[21,273,"#0d93e8"],[28,273,"#0d93e8"],[35,273,"#0d93e8"],[42,273,"#0d93e8"],[49,273,"#0d93e8"],[56,273,"#0d93e8"],[63,273,"#0d93e8"],[70,273,"#0d93e8"],[77,273,"#0d93e8"],[84,273,"#0d93e8"],[91,273,"#0d93e8"],[98,273,"#0d93e8"],[105,273,"#0d93e8"],[112,273,"#0d93e8"],[119,273,"#0d93e8"],[126,273,"#0d93e8"],[133,273,"#0d93e8"],[140,273,"#0d93e8"],[147,273,"#0d93e8"],[154,273,"#0d93e8"],[161,273,"#0d93e8"],[168,273,"#0d93e8"],[175,273,"#0d93e8"],[182,273,"#0d93e8"],[189,273,"#0d93e8"],[196,273,"#0d93e8"],[203,273,"#0d93e8"],[210,273,"#0d93e8"],[217,273,"#0d93e8"],[224,273,"#0d93e8"],[231,273,"#0d93e8"],[238,273,"#0d93e8"],[245,273,"#0d93e8"],[252,273,"#0d93e8"],[259,273,"#0d93e8"],[266,273,"#0d93e8"],[273,273,"#0d93e8"],[280,273,"#0d93e8"],[287,273,"#0d93e8"],[294,273,"#0d93e8"],[301,273,"#0d93e8"],[308,273,"#0d93e8"],[315,273,"#0d93e8"],[322,273,"#0d93e8"],[329,273,"#0d93e8"],[336,273,"#1088d6"],[343,273,"#1088d6"],[350,273,"#1088d6"],[357,273,"#0f96eb"],[364,273,"#189ff4"],[371,273,"#189ff4"],[378,273,"#189ff4"],[385,273,"#189ff4"],[392,273,"#189ff4"],[399,273,"#189ff4"],[406,273,"#189ff4"],[413,273,"#189ff4"],[420,273,"#189ff4"],[427,273,"#189ff4"],[434,273,"#189ff4"],[441,273,"#189ff4"],[448,273,"#189ff4"],[455,273,"#189ff4"],[462,273,"#189ff4"],[469,273,"#189ff4"],[476,273,"#189ff4"],[483,273,"#189ff4"],[490,273,"#189ff4"],[497,273,"#189ff4"],[504,273,"#189ff4"],[511,273,"#189ff4"],[518,273,"#19a5fe"],[14,280,"#1198ed"],[21,280,"#0d93e8"],[28,280,"#0d93e8"],[35,280,"#0d93e8"],[42,280,"#0d94e9"],[49,280,"#0d94e9"],[56,280,"#1087d5"],[63,280,"#1088d6"],[70,280,"#1088d6"],[77,280,"#1088d6"],[84,280,"#1088d6"],[91,280,"#1088d6"],[98,280,"#1088d6"],[105,280,"#1088d6"],[112,280,"#1088d6"],[119,280,"#0f8ad9"],[126,280,"#0d94e9"],[133,280,"#0d93e8"],[140,280,"#0d93e8"],[147,280,"#0d93e8"],[154,280,"#0d93e8"],[161,280,"#0d93e8"],[168,280,"#0d93e8"],[175,280,"#0d93e8"],[182,280,"#0d93e8"],[189,280,"#0d93e8"],[196,280,"#0d93e8"],[203,280,"#0d93e8"],[210,280,"#0d93e8"],[217,280,"#0d93e8"],[224,280,"#0d93e8"],[231,280,"#0d93e8"],[238,280,"#0d93e8"],[245,280,"#0d93e8"],[252,280,"#0d93e8"],[259,280,"#0d93e8"],[266,280,"#0d93e8"],[273,280,"#0d93e8"],[280,280,"#0d93e8"],[287,280,"#0d93e8"],[294,280,"#0d93e8"],[301,280,"#0d93e8"],[308,280,"#0d93e8"],[315,280,"#0d93e8"],[322,280,"#0d93e8"],[329,280,"#0d93e8"],[336,280,"#1088d6"],[343,280,"#1088d6"],[350,280,"#1088d6"],[357,280,"#19a0f5"],[364,280,"#189ff4"],[371,280,"#189ff4"],[378,280,"#189ff4"],[385,280,"#189ff4"],[392,280,"#189ff4"],[399,280,"#189ff4"],[406,280,"#189ff4"],[413,280,"#189ff4"],[420,280,"#189ff4"],[427,280,"#189ff4"],[434,280,"#189ff4"],[441,280,"#189ff4"],[448,280,"#189ff4"],[455,280,"#189ff4"],[462,280,"#189ff4"],[469,280,"#189ff4"],[476,280,"#189ff4"],[483,280,"#189ff4"],[490,280,"#189ff4"],[497,280,"#189ff4"],[504,280,"#189ff4"],[511,280,"#189ff4"],[21,287,"#0d94e9"],[28,287,"#1088d6"],[35,287,"#1088d6"],[42,287,"#1088d6"],[49,287,"#1088d6"],[56,287,"#1088d6"],[63,287,"#1088d6"],[70,287,"#1088d6"],[77,287,"#1088d6"],[84,287,"#1088d6"],[91,287,"#1088d6"],[98,287,"#1088d6"],[105,287,"#1088d6"],[112,287,"#1088d6"],[119,287,"#1088d6"],[126,287,"#1088d6"],[133,287,"#1088d6"],[140,287,"#1088d6"],[147,287,"#0e8ee1"],[154,287,"#0d93e8"],[161,287,"#0d93e8"],[168,287,"#0d93e8"],[175,287,"#0d93e8"],[182,287,"#0d93e8"],[189,287,"#0d93e8"],[196,287,"#0d93e8"],[203,287,"#0d93e8"],[210,287,"#0d93e8"],[217,287,"#0d93e8"],[224,287,"#0d93e8"],[231,287,"#0d93e8"],[238,287,"#0d93e8"],[245,287,"#0d93e8"],[252,287,"#0d93e8"],[259,287,"#0d93e8"],[266,287,"#0d93e8"],[273,287,"#0d93e8"],[280,287,"#0d93e8"],[287,287,"#0d93e8"],[294,287,"#0d93e8"],[301,287,"#0d93e8"],[308,287,"#0d93e8"],[315,287,"#0d93e8"],[322,287,"#0d93e8"],[329,287,"#0d93e8"],[336,287,"#1088d6"],[343,287,"#1088d6"],[350,287,"#1088d6"],[357,287,"#189ff4"],[364,287,"#189ff4"],[371,287,"#189ff4"],[378,287,"#189ff4"],[385,287,"#189ff4"],[392,287,"#189ff4"],[399,287,"#189ff4"],[406,287,"#189ff4"],[413,287,"#189ff4"],[420,287,"#189ff4"],[427,287,"#189ff4"],[434,287,"#189ff4"],[441,287,"#189ff4"],[448,287,"#189ff4"],[455,287,"#189ff4"],[462,287,"#189ff4"],[469,287,"#189ff4"],[476,287,"#189ff4"],[483,287,"#189ff4"],[490,287,"#189ff4"],[497,287,"#189ff4"],[504,287,"#189ff4"],[511,287,"#189ff4"],[21,294,"#1088d6"],[28,294,"#1088d6"],[35,294,"#1088d6"],[42,294,"#1088d6"],[49,294,"#1088d6"],[56,294,"#1088d6"],[63,294,"#1088d6"],[70,294,"#1088d6"],[77,294,"#1088d6"],[84,294,"#1088d6"],[91,294,"#1088d6"],[98,294,"#1088d6"],[105,294,"#1088d6"],[112,294,"#1088d6"],[119,294,"#1088d6"],[126,294,"#1088d6"],[133,294,"#1088d6"],[140,294,"#1088d6"],[147,294,"#1088d6"],[154,294,"#1088d6"],[161,294,"#1088d6"],[168,294,"#0d93e9"],[175,294,"#0d93e8"],[182,294,"#0d93e8"],[189,294,"#0d93e8"],[196,294,"#0d93e8"],[203,294,"#0d93e8"],[210,294,"#0d93e8"],[217,294,"#0d93e8"],[224,294,"#0d93e8"],[231,294,"#0d93e8"],[238,294,"#0d93e8"],[245,294,"#0d93e8"],[252,294,"#0d93e8"],[259,294,"#0d93e8"],[266,294,"#0d93e8"],[273,294,"#0d93e8"],[280,294,"#0d93e8"],[287,294,"#0d93e8"],[294,294,"#0d93e8"],[301,294,"#0d93e8"],[308,294,"#0d93e8"],[315,294,"#0d93e8"],[322,294,"#0d93e8"],[329,294,"#0d93e8"],[336,294,"#1088d6"],[343,294,"#1088d6"],[350,294,"#1088d6"],[357,294,"#189ff4"],[364,294,"#189ff4"],[371,294,"#189ff4"],[378,294,"#189ff4"],[385,294,"#189ff4"],[392,294,"#189ff4"],[399,294,"#189ff4"],[406,294,"#189ff4"],[413,294,"#189ff4"],[420,294,"#189ff4"],[427,294,"#189ff4"],[434,294,"#189ff4"],[441,294,"#189ff4"],[448,294,"#189ff4"],[455,294,"#189ff4"],[462,294,"#189ff4"],[469,294,"#189ff4"],[476,294,"#189ff4"],[483,294,"#189ff4"],[490,294,"#189ff4"],[497,294,"#189ff4"],[504,294,"#189ff4"],[511,294,"#189ff4"],[21,301,"#1088d6"],[28,301,"#1088d6"],[35,301,"#1088d6"],[42,301,"#1088d6"],[49,301,"#1088d6"],[56,301,"#1087d5"],[63,301,"#0d8ee1"],[70,301,"#0c93e8"],[77,301,"#1399ee"],[84,301,"#1399ef"],[91,301,"#1399ef"],[98,301,"#1399ef"],[105,301,"#0c93e8"],[112,301,"#0d8ee1"],[119,301,"#1087d5"],[126,301,"#1088d6"],[133,301,"#1088d6"],[140,301,"#1088d6"],[147,301,"#1088d6"],[154,301,"#1088d6"],[161,301,"#1088d6"],[168,301,"#1088d6"],[175,301,"#1088d6"],[182,301,"#0d93e8"],[189,301,"#0d93e8"],[196,301,"#0d93e8"],[203,301,"#0d93e8"],[210,301,"#0d93e8"],[217,301,"#0d93e8"],[224,301,"#0d93e8"],[231,301,"#0d93e8"],[238,301,"#0d93e8"],[245,301,"#0d93e8"],[252,301,"#0d93e8"],[259,301,"#0d93e8"],[266,301,"#0d93e8"],[273,301,"#0d93e8"],[280,301,"#0d93e8"],[287,301,"#0d93e8"],[294,301,"#0d93e8"],[301,301,"#0d93e8"],[308,301,"#0d93e8"],[315,301,"#0d93e8"],[322,301,"#0d93e8"],[329,301,"#0d93e8"],[336,301,"#1088d6"],[343,301,"#1088d6"],[350,301,"#1088d6"],[357,301,"#189ff4"],[364,301,"#189ff4"],[371,301,"#189ff4"],[378,301,"#189ff4"],[385,301,"#189ff4"],[392,301,"#189ff4"],[399,301,"#189ff4"],[406,301,"#189ff4"],[413,301,"#189ff4"],[420,301,"#189ff4"],[427,301,"#189ff4"],[434,301,"#189ff4"],[441,301,"#189ff4"],[448,301,"#189ff4"],[455,301,"#189ff4"],[462,301,"#189ff4"],[469,301,"#189ff4"],[476,301,"#189ff4"],[483,301,"#189ff4"],[490,301,"#189ff4"],[497,301,"#189ff4"],[504,301,"#189ff4"],[511,301,"#189ff4"],[21,308,"#1088d6"],[28,308,"#1087d5"],[35,308,"#0c93e9"],[42,308,"#189ff4"],[49,308,"#189ff4"],[56,308,"#189ff4"],[63,308,"#189ff4"],[70,308,"#189ff4"],[77,308,"#189ff4"],[84,308,"#189ff4"],[91,308,"#189ff4"],[98,308,"#189ff4"],[105,308,"#189ff4"],[112,308,"#189ff4"],[119,308,"#189ff4"],[126,308,"#189ff4"],[133,308,"#0e94e9"],[140,308,"#0f8bda"],[147,308,"#1088d6"],[154,308,"#1088d6"],[161,308,"#1088d6"],[168,308,"#1088d6"],[175,308,"#1088d6"],[182,308,"#1088d6"],[189,308,"#1088d6"],[196,308,"#0d93e8"],[203,308,"#0d93e8"],[210,308,"#0d93e8"],[217,308,"#0d93e8"],[224,308,"#0d93e8"],[231,308,"#0d93e8"],[238,308,"#0d93e8"],[245,308,"#0d93e8"],[252,308,"#0d93e8"],[259,308,"#0d93e8"],[266,308,"#0d93e8"],[273,308,"#0d93e8"],[280,308,"#0d93e8"],[287,308,"#0d93e8"],[294,308,"#0d93e8"],[301,308,"#0d93e8"],[308,308,"#0d93e8"],[315,308,"#0d93e8"],[322,308,"#0d93e8"],[329,308,"#0d93e8"],[336,308,"#1088d6"],[343,308,"#1088d6"],[350,308,"#1088d6"],[357,308,"#189ff4"],[364,308,"#189ff4"],[371,308,"#189ff4"],[378,308,"#189ff4"],[385,308,"#189ff4"],[392,308,"#189ff4"],[399,308,"#189ff4"],[406,308,"#189ff4"],[413,308,"#189ff4"],[420,308,"#189ff4"],[427,308,"#189ff4"],[434,308,"#189ff4"],[441,308,"#189ff4"],[448,308,"#189ff4"],[455,308,"#189ff4"],[462,308,"#189ff4"],[469,308,"#189ff4"],[476,308,"#189ff4"],[483,308,"#189ff4"],[490,308,"#189ff4"],[497,308,"#189ff4"],[504,308,"#189ff4"],[511,308,"#189ff4"],[21,315,"#0d94e9"],[28,315,"#189ff4"],[35,315,"#189ff4"],[42,315,"#189ff4"],[49,315,"#189ff4"],[56,315,"#189ff4"],[63,315,"#189ff4"],[70,315,"#189ff4"],[77,315,"#189ff4"],[84,315,"#189ff4"],[91,315,"#189ff4"],[98,315,"#189ff4"],[105,315,"#189ff4"],[112,315,"#189ff4"],[119,315,"#189ff4"],[126,315,"#189ff4"],[133,315,"#189ff4"],[140,315,"#189ff4"],[147,315,"#189ff4"],[154,315,"#0d93e8"],[161,315,"#1088d5"],[168,315,"#1088d6"],[175,315,"#1088d6"],[182,315,"#1088d6"],[189,315,"#1088d6"],[196,315,"#1088d6"],[203,315,"#0d93e8"],[210,315,"#0d93e8"],[217,315,"#0d93e8"],[224,315,"#0d93e8"],[231,315,"#0d93e8"],[238,315,"#0d93e8"],[245,315,"#0d93e8"],[252,315,"#0d93e8"],[259,315,"#0d93e8"],[266,315,"#0d93e8"],[273,315,"#0d93e8"],[280,315,"#0d93e8"],[287,315,"#0d93e8"],[294,315,"#0d93e8"],[301,315,"#0d93e8"],[308,315,"#0d93e8"],[315,315,"#0d93e8"],[322,315,"#0d93e8"],[329,315,"#0d93e8"],[336,315,"#1088d6"],[343,315,"#1088d6"],[350,315,"#1088d6"],[357,315,"#189ff4"],[364,315,"#189ff4"],[371,315,"#189ff4"],[378,315,"#189ff4"],[385,315,"#189ff4"],[392,315,"#189ff4"],[399,315,"#189ff4"],[406,315,"#189ff4"],[413,315,"#189ff4"],[420,315,"#189ff4"],[427,315,"#189ff4"],[434,315,"#189ff4"],[441,315,"#189ff4"],[448,315,"#189ff4"],[455,315,"#189ff4"],[462,315,"#189ff4"],[469,315,"#189ff4"],[476,315,"#189ff4"],[483,315,"#189ff4"],[490,315,"#189ff4"],[497,315,"#189ff4"],[504,315,"#189ff4"],[511,315,"#189ff5"],[7,322,"#0f91e4"],[14,322,"#189ff4"],[21,322,"#189ff4"],[28,322,"#189ff4"],[35,322,"#189ff4"],[42,322,"#189ff4"],[49,322,"#189ff4"],[56,322,"#189ff4"],[63,322,"#189ff4"],[70,322,"#189ff4"],[77,322,"#189ff4"],[84,322,"#189ff4"],[91,322,"#189ff4"],[98,322,"#189ff4"],[105,322,"#189ff4"],[112,322,"#189ff4"],[119,322,"#189ff4"],[126,322,"#189ff4"],[133,322,"#189ff4"],[140,322,"#189ff4"],[147,322,"#189ff4"],[154,322,"#189ff4"],[161,322,"#189ff4"],[168,322,"#0e95ea"],[175,322,"#1088d6"],[182,322,"#1088d6"],[189,322,"#1088d6"],[196,322,"#1088d6"],[203,322,"#1088d6"],[210,322,"#0d93e8"],[217,322,"#0d93e8"],[224,322,"#0d93e8"],[231,322,"#0d93e8"],[238,322,"#0d93e8"],[245,322,"#0d93e8"],[252,322,"#0d93e8"],[259,322,"#0d93e8"],[266,322,"#0d93e8"],[273,322,"#0d93e8"],[280,322,"#0d93e8"],[287,322,"#0d93e8"],[294,322,"#0d93e8"],[301,322,"#0d93e8"],[308,322,"#0d93e8"],[315,322,"#0d93e8"],[322,322,"#0d93e8"],[329,322,"#0d93e8"],[336,322,"#1088d6"],[343,322,"#1088d6"],[350,322,"#1088d6"],[357,322,"#189ff4"],[364,322,"#189ff4"],[371,322,"#189ff4"],[378,322,"#189ff4"],[385,322,"#189ff4"],[392,322,"#189ff4"],[399,322,"#189ff4"],[406,322,"#189ff4"],[413,322,"#189ff4"],[420,322,"#189ff4"],[427,322,"#189ff4"],[434,322,"#189ff4"],[441,322,"#189ff4"],[448,322,"#189ff4"],[455,322,"#189ff4"],[462,322,"#189ff4"],[469,322,"#189ff4"],[476,322,"#189ff4"],[483,322,"#189ff4"],[490,322,"#189ff4"],[497,322,"#189ff4"],[504,322,"#189ff4"],[511,322,"#0f94e9"],[7,329,"#189ff4"],[14,329,"#189ff4"],[21,329,"#189ff4"],[28,329,"#189ff4"],[35,329,"#189ff4"],[42,329,"#189ff4"],[49,329,"#189ff4"],[56,329,"#189ff4"],[63,329,"#189ff4"],[70,329,"#189ff4"],[77,329,"#189ff4"],[84,329,"#189ff4"],[91,329,"#189ff4"],[98,329,"#189ff4"],[105,329,"#189ff4"],[112,329,"#189ff4"],[119,329,"#189ff4"],[126,329,"#189ff4"],[133,329,"#189ff4"],[140,329,"#189ff4"],[147,329,"#189ff4"],[154,329,"#189ff4"],[161,329,"#189ff4"],[168,329,"#189ff4"],[175,329,"#189ff4"],[182,329,"#108ad9"],[189,329,"#1088d6"],[196,329,"#1088d6"],[203,329,"#1088d6"],[210,329,"#1088d6"],[217,329,"#0d94e9"],[224,329,"#0d93e8"],[231,329,"#0d93e8"],[238,329,"#0d93e8"],[245,329,"#0d93e8"],[252,329,"#0d93e8"],[259,329,"#0d93e8"],[266,329,"#0d93e8"],[273,329,"#0d93e8"],[280,329,"#0d93e8"],[287,329,"#0d93e8"],[294,329,"#0d93e8"],[301,329,"#0d93e8"],[308,329,"#0d93e8"],[315,329,"#0d93e8"],[322,329,"#0d93e8"],[329,329,"#0d93e8"],[336,329,"#1088d6"],[343,329,"#1088d6"],[350,329,"#1088d6"],[357,329,"#189ff4"],[364,329,"#189ff4"],[371,329,"#189ff4"],[378,329,"#189ff4"],[385,329,"#189ff4"],[392,329,"#189ff4"],[399,329,"#189ff4"],[406,329,"#189ff4"],[413,329,"#189ff4"],[420,329,"#189ff4"],[427,329,"#189ff4"],[434,329,"#189ff4"],[441,329,"#189ff4"],[448,329,"#189ff4"],[455,329,"#189ff4"],[462,329,"#189ff4"],[469,329,"#189ff4"],[476,329,"#189ff4"],[483,329,"#189ff4"],[490,329,"#189ff4"],[497,329,"#189ff4"],[504,329,"#189ff4"],[7,336,"#19a0f5"],[14,336,"#189ff4"],[21,336,"#189ff4"],[28,336,"#189ff4"],[35,336,"#189ff4"],[42,336,"#189ff4"],[49,336,"#189ff4"],[56,336,"#189ff4"],[63,336,"#189ff4"],[70,336,"#189ff4"],[77,336,"#189ff4"],[84,336,"#189ff4"],[91,336,"#189ff4"],[98,336,"#189ff4"],[105,336,"#189ff4"],[112,336,"#189ff4"],[119,336,"#189ff4"],[126,336,"#189ff4"],[133,336,"#189ff4"],[140,336,"#189ff4"],[147,336,"#189ff4"],[154,336,"#189ff4"],[161,336,"#189ff4"],[168,336,"#189ff4"],[175,336,"#189ff4"],[182,336,"#189ff4"],[189,336,"#0d93e9"],[196,336,"#1088d6"],[203,336,"#1088d6"],[210,336,"#1088d6"],[217,336,"#1088d6"],[224,336,"#0d92e7"],[231,336,"#0d93e8"],[238,336,"#0d93e8"],[245,336,"#0d93e8"],[252,336,"#0d93e8"],[259,336,"#0d93e8"],[266,336,"#0d93e8"],[273,336,"#0d93e8"],[280,336,"#0d93e8"],[287,336,"#0d93e8"],[294,336,"#0d93e8"],[301,336,"#0d93e8"],[308,336,"#0d93e8"],[315,336,"#0d93e8"],[322,336,"#0d93e8"],[329,336,"#0d93e8"],[336,336,"#1088d6"],[343,336,"#1088d6"],[350,336,"#1088d6"],[357,336,"#19a0f5"],[364,336,"#189ff4"],[371,336,"#189ff4"],[378,336,"#189ff4"],[385,336,"#189ff4"],[392,336,"#189ff4"],[399,336,"#189ff4"],[406,336,"#189ff4"],[413,336,"#189ff4"],[420,336,"#189ff4"],[427,336,"#189ff4"],[434,336,"#189ff4"],[441,336,"#189ff4"],[448,336,"#189ff4"],[455,336,"#189ff4"],[462,336,"#189ff4"],[469,336,"#189ff4"],[476,336,"#189ff4"],[483,336,"#189ff4"],[490,336,"#189ff4"],[497,336,"#189ff4"],[504,336,"#189ff4"],[7,343,"#1398ed"],[14,343,"#189ff4"],[21,343,"#189ff4"],[28,343,"#189ff4"],[35,343,"#189ff4"],[42,343,"#189ff4"],[49,343,"#189ff4"],[56,343,"#189ff4"],[63,343,"#189ff4"],[70,343,"#189ff4"],[77,343,"#189ff4"],[84,343,"#189ff4"],[91,343,"#189ff4"],[98,343,"#189ff4"],[105,343,"#189ff4"],[112,343,"#189ff4"],[119,343,"#189ff4"],[126,343,"#189ff4"],[133,343,"#189ff4"],[140,343,"#189ff4"],[147,343,"#189ff4"],[154,343,"#189ff4"],[161,343,"#189ff4"],[168,343,"#189ff4"],[175,343,"#189ff4"],[182,343,"#189ff4"],[189,343,"#189ff4"],[196,343,"#179ef3"],[203,343,"#1088d6"],[210,343,"#1088d6"],[217,343,"#1088d6"],[224,343,"#1088d6"],[231,343,"#0d93e9"],[238,343,"#0d93e8"],[245,343,"#0d93e8"],[252,343,"#0d93e8"],[259,343,"#0d93e8"],[266,343,"#0d93e8"],[273,343,"#0d93e8"],[280,343,"#0d93e8"],[287,343,"#0d93e8"],[294,343,"#0d93e8"],[301,343,"#0d93e8"],[308,343,"#0d93e8"],[315,343,"#0d93e8"],[322,343,"#0d93e8"],[329,343,"#0d93e8"],[336,343,"#1088d6"],[343,343,"#1088d6"],[350,343,"#1088d6"],[357,343,"#0f96eb"],[364,343,"#189ff4"],[371,343,"#189ff4"],[378,343,"#189ff4"],[385,343,"#189ff4"],[392,343,"#189ff4"],[399,343,"#189ff4"],[406,343,"#189ff4"],[413,343,"#189ff4"],[420,343,"#189ff4"],[427,343,"#189ff4"],[434,343,"#189ff4"],[441,343,"#189ff4"],[448,343,"#189ff4"],[455,343,"#189ff4"],[462,343,"#189ff4"],[469,343,"#189ff4"],[476,343,"#189ff4"],[483,343,"#189ff4"],[490,343,"#189ff4"],[497,343,"#189ff4"],[504,343,"#189ff3"],[14,350,"#189ff4"],[21,350,"#189ff4"],[28,350,"#189ff4"],[35,350,"#189ff4"],[42,350,"#189ff4"],[49,350,"#189ff4"],[56,350,"#189ff4"],[63,350,"#189ff4"],[70,350,"#189ff4"],[77,350,"#189ff4"],[84,350,"#189ff4"],[91,350,"#189ff4"],[98,350,"#189ff4"],[105,350,"#189ff4"],[112,350,"#189ff4"],[119,350,"#189ff4"],[126,350,"#189ff4"],[133,350,"#189ff4"],[140,350,"#189ff4"],[147,350,"#189ff4"],[154,350,"#189ff4"],[161,350,"#189ff4"],[168,350,"#189ff4"],[175,350,"#189ff4"],[182,350,"#189ff4"],[189,350,"#189ff4"],[196,350,"#189ff4"],[203,350,"#179ef3"],[210,350,"#1088d6"],[217,350,"#1088d6"],[224,350,"#1088d6"],[231,350,"#1088d6"],[238,350,"#0d93e8"],[245,350,"#0d93e8"],[252,350,"#0d93e8"],[259,350,"#0d93e8"],[266,350,"#0d93e8"],[273,350,"#0d93e8"],[280,350,"#0d93e8"],[287,350,"#0d93e8"],[294,350,"#0d93e8"],[301,350,"#0d93e8"],[308,350,"#0d93e8"],[315,350,"#0d93e8"],[322,350,"#0d93e8"],[329,350,"#0d93e8"],[336,350,"#1088d5"],[343,350,"#1088d6"],[350,350,"#1088d6"],[357,350,"#1088d5"],[364,350,"#189ff4"],[371,350,"#189ff4"],[378,350,"#189ff4"],[385,350,"#189ff4"],[392,350,"#189ff4"],[399,350,"#189ff4"],[406,350,"#189ff4"],[413,350,"#189ff4"],[420,350,"#189ff4"],[427,350,"#189ff4"],[434,350,"#189ff4"],[441,350,"#189ff4"],[448,350,"#189ff4"],[455,350,"#189ff4"],[462,350,"#189ff4"],[469,350,"#189ff4"],[476,350,"#189ff4"],[483,350,"#189ff4"],[490,350,"#189ff4"],[497,350,"#189ff4"],[504,350,"#0e94ea"],[14,357,"#189ff4"],[21,357,"#189ff4"],[28,357,"#189ff4"],[35,357,"#189ff4"],[42,357,"#189ff4"],[49,357,"#189ff4"],[56,357,"#189ff4"],[63,357,"#189ff4"],[70,357,"#189ff4"],[77,357,"#189ff4"],[84,357,"#189ff4"],[91,357,"#189ff4"],[98,357,"#189ff4"],[105,357,"#189ff4"],[112,357,"#189ff4"],[119,357,"#189ff4"],[126,357,"#189ff4"],[133,357,"#189ff4"],[140,357,"#189ff4"],[147,357,"#189ff4"],[154,357,"#189ff4"],[161,357,"#189ff4"],[168,357,"#189ff4"],[175,357,"#189ff4"],[182,357,"#189ff4"],[189,357,"#189ff4"],[196,357,"#189ff4"],[203,357,"#189ff4"],[210,357,"#1197ec"],[217,357,"#1088d6"],[224,357,"#1088d6"],[231,357,"#1088d6"],[238,357,"#1087d5"],[245,357,"#0d93e8"],[252,357,"#0d93e8"],[259,357,"#0d93e8"],[266,357,"#0d93e8"],[273,357,"#0d93e8"],[280,357,"#0d93e8"],[287,357,"#0d93e8"],[294,357,"#0d93e8"],[301,357,"#0d93e8"],[308,357,"#0d93e8"],[315,357,"#0d93e8"],[322,357,"#0d93e8"],[329,357,"#0d93e8"],[336,357,"#0d94e9"],[343,357,"#1088d6"],[350,357,"#1088d6"],[357,357,"#1088d6"],[364,357,"#189ff4"],[371,357,"#189ff4"],[378,357,"#189ff4"],[385,357,"#189ff4"],[392,357,"#189ff4"],[399,357,"#189ff4"],[406,357,"#189ff4"],[413,357,"#189ff4"],[420,357,"#189ff4"],[427,357,"#189ff4"],[434,357,"#189ff4"],[441,357,"#189ff4"],[448,357,"#189ff4"],[455,357,"#189ff4"],[462,357,"#189ff4"],[469,357,"#189ff4"],[476,357,"#189ff4"],[483,357,"#189ff4"],[490,357,"#189ff4"],[497,357,"#189ff4"],[14,364,"#0e89d7"],[21,364,"#189ff4"],[28,364,"#189ff4"],[35,364,"#189ff4"],[42,364,"#189ff4"],[49,364,"#189ff4"],[56,364,"#189ff4"],[63,364,"#189ff4"],[70,364,"#189ff4"],[77,364,"#189ff4"],[84,364,"#189ff4"],[91,364,"#189ff4"],[98,364,"#189ff4"],[105,364,"#189ff4"],[112,364,"#189ff4"],[119,364,"#189ff4"],[126,364,"#189ff4"],[133,364,"#189ff4"],[140,364,"#189ff4"],[147,364,"#189ff4"],[154,364,"#189ff4"],[161,364,"#189ff4"],[168,364,"#189ff4"],[175,364,"#189ff4"],[182,364,"#189ff4"],[189,364,"#189ff4"],[196,364,"#189ff4"],[203,364,"#189ff4"],[210,364,"#189ff4"],[217,364,"#0e8dde"],[224,364,"#1088d6"],[231,364,"#1088d6"],[238,364,"#1088d6"],[245,364,"#0e8ee0"],[252,364,"#0d93e8"],[259,364,"#0d93e8"],[266,364,"#0d93e8"],[273,364,"#0d93e8"],[280,364,"#0d93e8"],[287,364,"#0d93e8"],[294,364,"#0d93e8"],[301,364,"#0d93e8"],[308,364,"#0d93e8"],[315,364,"#0d93e8"],[322,364,"#0d93e8"],[329,364,"#0d93e8"],[336,364,"#0d93e8"],[343,364,"#1088d6"],[350,364,"#1088d6"],[357,364,"#1088d6"],[364,364,"#18a0f5"],[371,364,"#189ff4"],[378,364,"#189ff4"],[385,364,"#189ff4"],[392,364,"#189ff4"],[399,364,"#189ff4"],[406,364,"#189ff4"],[413,364,"#189ff4"],[420,364,"#189ff4"],[427,364,"#189ff4"],[434,364,"#189ff4"],[441,364,"#189ff4"],[448,364,"#189ff4"],[455,364,"#189ff4"],[462,364,"#189ff4"],[469,364,"#189ff4"],[476,364,"#189ff4"],[483,364,"#189ff4"],[490,364,"#189ff4"],[497,364,"#1aa6fc"],[21,371,"#189ff4"],[28,371,"#189ff4"],[35,371,"#189ff4"],[42,371,"#189ff4"],[49,371,"#189ff4"],[56,371,"#189ff4"],[63,371,"#189ff4"],[70,371,"#189ff4"],[77,371,"#189ff4"],[84,371,"#189ff4"],[91,371,"#189ff4"],[98,371,"#189ff4"],[105,371,"#189ff4"],[112,371,"#189ff4"],[119,371,"#189ff4"],[126,371,"#189ff4"],[133,371,"#189ff4"],[140,371,"#189ff4"],[147,371,"#189ff4"],[154,371,"#189ff4"],[161,371,"#189ff4"],[168,371,"#189ff4"],[175,371,"#189ff4"],[182,371,"#189ff4"],[189,371,"#189ff4"],[196,371,"#189ff4"],[203,371,"#189ff4"],[210,371,"#189ff4"],[217,371,"#189ff4"],[224,371,"#1088d6"],[231,371,"#1088d6"],[238,371,"#1088d6"],[245,371,"#1088d6"],[252,371,"#0d93e8"],[259,371,"#0d93e8"],[266,371,"#0d93e8"],[273,371,"#0d93e8"],[280,371,"#0d93e8"],[287,371,"#0d93e8"],[294,371,"#0d93e8"],[301,371,"#0d93e8"],[308,371,"#0d93e8"],[315,371,"#0d93e8"],[322,371,"#0d93e8"],[329,371,"#0d93e8"],[336,371,"#0d93e8"],[343,371,"#1088d6"],[350,371,"#1088d6"],[357,371,"#1088d6"],[364,371,"#1088d5"],[371,371,"#189ff4"],[378,371,"#189ff4"],[385,371,"#189ff4"],[392,371,"#189ff4"],[399,371,"#189ff4"],[406,371,"#189ff4"],[413,371,"#189ff4"],[420,371,"#189ff4"],[427,371,"#189ff4"],[434,371,"#189ff4"],[441,371,"#189ff4"],[448,371,"#189ff4"],[455,371,"#189ff4"],[462,371,"#189ff4"],[469,371,"#189ff4"],[476,371,"#189ff4"],[483,371,"#189ff4"],[490,371,"#189ff4"],[21,378,"#118fe0"],[28,378,"#189ff4"],[35,378,"#189ff4"],[42,378,"#189ff4"],[49,378,"#189ff4"],[56,378,"#189ff4"],[63,378,"#189ff4"],[70,378,"#189ff4"],[77,378,"#189ff4"],[84,378,"#189ff4"],[91,378,"#189ff4"],[98,378,"#189ff4"],[105,378,"#189ff4"],[112,378,"#189ff4"],[119,378,"#189ff4"],[126,378,"#189ff4"],[133,378,"#189ff4"],[140,378,"#189ff4"],[147,378,"#189ff4"],[154,378,"#189ff4"],[161,378,"#189ff4"],[168,378,"#189ff4"],[175,378,"#189ff4"],[182,378,"#189ff4"],[189,378,"#189ff4"],[196,378,"#189ff4"],[203,378,"#189ff4"],[210,378,"#189ff4"],[217,378,"#189ff4"],[224,378,"#189ff4"],[231,378,"#1088d6"],[238,378,"#1088d6"],[245,378,"#1088d6"],[252,378,"#1087d5"],[259,378,"#0d93e8"],[266,378,"#0d93e8"],[273,378,"#0d93e8"],[280,378,"#0d93e8"],[287,378,"#0d93e8"],[294,378,"#0d93e8"],[301,378,"#0d93e8"],[308,378,"#0d93e8"],[315,378,"#0d93e8"],[322,378,"#0d93e8"],[329,378,"#0d93e8"],[336,378,"#0d93e8"],[343,378,"#0e8fe1"],[350,378,"#1088d6"],[357,378,"#1088d6"],[364,378,"#1088d6"],[371,378,"#19a0f5"],[378,378,"#189ff4"],[385,378,"#189ff4"],[392,378,"#189ff4"],[399,378,"#189ff4"],[406,378,"#189ff4"],[413,378,"#189ff4"],[420,378,"#189ff4"],[427,378,"#189ff4"],[434,378,"#189ff4"],[441,378,"#189ff4"],[448,378,"#189ff4"],[455,378,"#189ff4"],[462,378,"#189ff4"],[469,378,"#189ff4"],[476,378,"#189ff4"],[483,378,"#189ff4"],[490,378,"#179cf1"],[28,385,"#189ff4"],[35,385,"#189ff4"],[42,385,"#189ff4"],[49,385,"#189ff4"],[56,385,"#189ff4"],[63,385,"#189ff4"],[70,385,"#189ff4"],[77,385,"#189ff4"],[84,385,"#189ff4"],[91,385,"#189ff4"],[98,385,"#189ff4"],[105,385,"#189ff4"],[112,385,"#189ff4"],[119,385,"#189ff4"],[126,385,"#189ff4"],[133,385,"#189ff4"],[140,385,"#189ff4"],[147,385,"#189ff4"],[154,385,"#189ff4"],[161,385,"#189ff4"],[168,385,"#189ff4"],[175,385,"#189ff4"],[182,385,"#189ff4"],[189,385,"#189ff4"],[196,385,"#189ff4"],[203,385,"#189ff4"],[210,385,"#189ff4"],[217,385,"#189ff4"],[224,385,"#189ff4"],[231,385,"#0e8de0"],[238,385,"#1088d6"],[245,385,"#1088d6"],[252,385,"#1088d6"],[259,385,"#0d93e8"],[266,385,"#0d93e8"],[273,385,"#0d93e8"],[280,385,"#0d93e8"],[287,385,"#0d93e8"],[294,385,"#0d93e8"],[301,385,"#0d93e8"],[308,385,"#0d93e8"],[315,385,"#0d93e8"],[322,385,"#0d93e8"],[329,385,"#0d93e8"],[336,385,"#0d93e8"],[343,385,"#0d93e8"],[350,385,"#1088d6"],[357,385,"#1088d6"],[364,385,"#1088d6"],[371,385,"#1088d5"],[378,385,"#189ff4"],[385,385,"#189ff4"],[392,385,"#189ff4"],[399,385,"#189ff4"],[406,385,"#189ff4"],[413,385,"#189ff4"],[420,385,"#189ff4"],[427,385,"#189ff4"],[434,385,"#189ff4"],[441,385,"#189ff4"],[448,385,"#189ff4"],[455,385,"#189ff4"],[462,385,"#189ff4"],[469,385,"#189ff4"],[476,385,"#189ff4"],[483,385,"#189ff4"],[28,392,"#139bef"],[35,392,"#189ff4"],[42,392,"#189ff4"],[49,392,"#189ff4"],[56,392,"#189ff4"],[63,392,"#189ff4"],[70,392,"#189ff4"],[77,392,"#189ff4"],[84,392,"#189ff4"],[91,392,"#189ff4"],[98,392,"#189ff4"],[105,392,"#189ff4"],[112,392,"#189ff4"],[119,392,"#189ff4"],[126,392,"#189ff4"],[133,392,"#189ff4"],[140,392,"#189ff4"],[147,392,"#189ff4"],[154,392,"#189ff4"],[161,392,"#189ff4"],[168,392,"#189ff4"],[175,392,"#189ff4"],[182,392,"#189ff4"],[189,392,"#189ff4"],[196,392,"#189ff4"],[203,392,"#189ff4"],[210,392,"#189ff4"],[217,392,"#189ff4"],[224,392,"#189ff4"],[231,392,"#189ff4"],[238,392,"#1088d6"],[245,392,"#1088d6"],[252,392,"#1088d6"],[259,392,"#0e8dde"],[266,392,"#0d93e8"],[273,392,"#0d93e8"],[280,392,"#0d93e8"],[287,392,"#0d93e8"],[294,392,"#0d93e8"],[301,392,"#0d93e8"],[308,392,"#0d93e8"],[315,392,"#0d93e8"],[322,392,"#0d93e8"],[329,392,"#0d93e8"],[336,392,"#0d93e8"],[343,392,"#0d93e8"],[350,392,"#0e8fe1"],[357,392,"#1088d6"],[364,392,"#1088d6"],[371,392,"#1088d6"],[378,392,"#19a0f5"],[385,392,"#189ff4"],[392,392,"#189ff4"],[399,392,"#189ff4"],[406,392,"#189ff4"],[413,392,"#189ff4"],[420,392,"#189ff4"],[427,392,"#189ff4"],[434,392,"#189ff4"],[441,392,"#189ff4"],[448,392,"#189ff4"],[455,392,"#189ff4"],[462,392,"#189ff4"],[469,392,"#189ff4"],[476,392,"#189ff4"],[483,392,"#1095e8"],[35,399,"#19a0f5"],[42,399,"#189ff4"],[49,399,"#189ff4"],[56,399,"#189ff4"],[63,399,"#189ff4"],[70,399,"#189ff4"],[77,399,"#189ff4"],[84,399,"#189ff4"],[91,399,"#189ff4"],[98,399,"#189ff4"],[105,399,"#189ff4"],[112,399,"#189ff4"],[119,399,"#189ff4"],[126,399,"#189ff4"],[133,399,"#189ff4"],[140,399,"#189ff4"],[147,399,"#189ff4"],[154,399,"#189ff4"],[161,399,"#189ff4"],[168,399,"#189ff4"],[175,399,"#189ff4"],[182,399,"#189ff4"],[189,399,"#189ff4"],[196,399,"#189ff4"],[203,399,"#189ff4"],[210,399,"#189ff4"],[217,399,"#189ff4"],[224,399,"#189ff4"],[231,399,"#189ff4"],[238,399,"#0f89d8"],[245,399,"#1088d6"],[252,399,"#1088d6"],[259,399,"#1088d6"],[266,399,"#0d93e8"],[273,399,"#0d93e8"],[280,399,"#0d93e8"],[287,399,"#0d93e8"],[294,399,"#0d93e8"],[301,399,"#0d93e8"],[308,399,"#0d93e8"],[315,399,"#0d93e8"],[322,399,"#0d93e8"],[329,399,"#0d93e8"],[336,399,"#0d93e8"],[343,399,"#0d93e8"],[350,399,"#0d93e8"],[357,399,"#1088d6"],[364,399,"#1088d6"],[371,399,"#1088d6"],[378,399,"#1088d6"],[385,399,"#189ff4"],[392,399,"#189ff4"],[399,399,"#189ff4"],[406,399,"#189ff4"],[413,399,"#189ff4"],[420,399,"#189ff4"],[427,399,"#189ff4"],[434,399,"#189ff4"],[441,399,"#189ff4"],[448,399,"#189ff4"],[455,399,"#189ff4"],[462,399,"#189ff4"],[469,399,"#189ff4"],[476,399,"#189ff4"],[42,406,"#189ff4"],[49,406,"#189ff4"],[56,406,"#189ff4"],[63,406,"#189ff4"],[70,406,"#189ff4"],[77,406,"#189ff4"],[84,406,"#189ff4"],[91,406,"#189ff4"],[98,406,"#189ff4"],[105,406,"#189ff4"],[112,406,"#189ff4"],[119,406,"#189ff4"],[126,406,"#189ff4"],[133,406,"#189ff4"],[140,406,"#189ff4"],[147,406,"#189ff4"],[154,406,"#189ff4"],[161,406,"#189ff4"],[168,406,"#189ff4"],[175,406,"#189ff4"],[182,406,"#189ff4"],[189,406,"#189ff4"],[196,406,"#189ff4"],[203,406,"#189ff4"],[210,406,"#189ff4"],[217,406,"#189ff4"],[224,406,"#189ff4"],[231,406,"#189ff4"],[238,406,"#19a0f5"],[245,406,"#1088d6"],[252,406,"#1088d6"],[259,406,"#1088d6"],[266,406,"#0d93e8"],[273,406,"#0d93e8"],[280,406,"#0d93e8"],[287,406,"#0d93e8"],[294,406,"#0d93e8"],[301,406,"#0d93e8"],[308,406,"#0d93e8"],[315,406,"#0d93e8"],[322,406,"#0d93e8"],[329,406,"#0d93e8"],[336,406,"#0d93e8"],[343,406,"#0d93e8"],[350,406,"#0d93e8"],[357,406,"#0d93e9"],[364,406,"#1088d6"],[371,406,"#1088d6"],[378,406,"#1088d6"],[385,406,"#0e8ad9"],[392,406,"#189ff4"],[399,406,"#189ff4"],[406,406,"#189ff4"],[413,406,"#189ff4"],[420,406,"#189ff4"],[427,406,"#189ff4"],[434,406,"#189ff4"],[441,406,"#189ff4"],[448,406,"#189ff4"],[455,406,"#189ff4"],[462,406,"#189ff4"],[469,406,"#189ff4"],[476,406,"#139cf2"],[42,413,"#189ff2"],[49,413,"#189ff4"],[56,413,"#189ff4"],[63,413,"#189ff4"],[70,413,"#189ff4"],[77,413,"#189ff4"],[84,413,"#189ff4"],[91,413,"#189ff4"],[98,413,"#189ff4"],[105,413,"#189ff4"],[112,413,"#189ff4"],[119,413,"#189ff4"],[126,413,"#189ff4"],[133,413,"#189ff4"],[140,413,"#189ff4"],[147,413,"#189ff4"],[154,413,"#189ff4"],[161,413,"#189ff4"],[168,413,"#189ff4"],[175,413,"#189ff4"],[182,413,"#189ff4"],[189,413,"#189ff4"],[196,413,"#189ff4"],[203,413,"#189ff4"],[210,413,"#189ff4"],[217,413,"#189ff4"],[224,413,"#189ff4"],[231,413,"#189ff4"],[238,413,"#189ff4"],[245,413,"#1088d6"],[252,413,"#1088d6"],[259,413,"#1088d6"],[266,413,"#0e90e3"],[273,413,"#0d93e8"],[280,413,"#0d93e8"],[287,413,"#0d93e8"],[294,413,"#0d93e8"],[301,413,"#0d93e8"],[308,413,"#0d93e8"],[315,413,"#0d93e8"],[322,413,"#0d93e8"],[329,413,"#0d93e8"],[336,413,"#0d93e8"],[343,413,"#0d93e8"],[350,413,"#0d93e8"],[357,413,"#0d93e8"],[364,413,"#1088d5"],[371,413,"#1088d6"],[378,413,"#1088d6"],[385,413,"#1088d6"],[392,413,"#1098ed"],[399,413,"#189ff4"],[406,413,"#189ff4"],[413,413,"#189ff4"],[420,413,"#189ff4"],[427,413,"#189ff4"],[434,413,"#189ff4"],[441,413,"#189ff4"],[448,413,"#189ff4"],[455,413,"#189ff4"],[462,413,"#189ff4"],[469,413,"#18a0f5"],[49,420,"#189ff4"],[56,420,"#189ff4"],[63,420,"#189ff4"],[70,420,"#189ff4"],[77,420,"#189ff4"],[84,420,"#189ff4"],[91,420,"#189ff4"],[98,420,"#189ff4"],[105,420,"#189ff4"],[112,420,"#189ff4"],[119,420,"#189ff4"],[126,420,"#189ff4"],[133,420,"#189ff4"],[140,420,"#189ff4"],[147,420,"#189ff4"],[154,420,"#189ff4"],[161,420,"#189ff4"],[168,420,"#189ff4"],[175,420,"#189ff4"],[182,420,"#189ff4"],[189,420,"#189ff4"],[196,420,"#189ff4"],[203,420,"#189ff4"],[210,420,"#189ff4"],[217,420,"#189ff4"],[224,420,"#189ff4"],[231,420,"#189ff4"],[238,420,"#189ff4"],[245,420,"#0d91e5"],[252,420,"#1088d6"],[259,420,"#1088d6"],[266,420,"#1088d6"],[273,420,"#0d93e8"],[280,420,"#0d93e8"],[287,420,"#0d93e8"],[294,420,"#0d93e8"],[301,420,"#0d93e8"],[308,420,"#0d93e8"],[315,420,"#0d93e8"],[322,420,"#0d93e8"],[329,420,"#0d93e8"],[336,420,"#0d93e8"],[343,420,"#0d93e8"],[350,420,"#0d93e8"],[357,420,"#0d93e8"],[364,420,"#0d93e8"],[371,420,"#1088d6"],[378,420,"#1088d6"],[385,420,"#1088d6"],[392,420,"#1088d6"],[399,420,"#199ff4"],[406,420,"#189ff4"],[413,420,"#189ff4"],[420,420,"#189ff4"],[427,420,"#189ff4"],[434,420,"#189ff4"],[441,420,"#189ff4"],[448,420,"#189ff4"],[455,420,"#189ff4"],[462,420,"#189ff4"],[56,427,"#189ff4"],[63,427,"#189ff4"],[70,427,"#189ff4"],[77,427,"#189ff4"],[84,427,"#189ff4"],[91,427,"#189ff4"],[98,427,"#189ff4"],[105,427,"#189ff4"],[112,427,"#189ff4"],[119,427,"#189ff4"],[126,427,"#189ff4"],[133,427,"#189ff4"],[140,427,"#189ff4"],[147,427,"#189ff4"],[154,427,"#189ff4"],[161,427,"#189ff4"],[168,427,"#189ff4"],[175,427,"#189ff4"],[182,427,"#189ff4"],[189,427,"#189ff4"],[196,427,"#189ff4"],[203,427,"#189ff4"],[210,427,"#189ff4"],[217,427,"#189ff4"],[224,427,"#189ff4"],[231,427,"#189ff4"],[238,427,"#189ff4"],[245,427,"#189ff4"],[252,427,"#1088d6"],[259,427,"#1088d6"],[266,427,"#1088d6"],[273,427,"#0d93e8"],[280,427,"#0d93e8"],[287,427,"#0d93e8"],[294,427,"#0d93e8"],[301,427,"#0d93e8"],[308,427,"#0d93e8"],[315,427,"#0d93e8"],[322,427,"#0d93e8"],[329,427,"#0d93e8"],[336,427,"#0d93e8"],[343,427,"#0d93e8"],[350,427,"#0d93e8"],[357,427,"#0d93e8"],[364,427,"#0d93e8"],[371,427,"#0d94e9"],[378,427,"#1088d6"],[385,427,"#1088d6"],[392,427,"#1088d6"],[399,427,"#1088d6"],[406,427,"#1197ec"],[413,427,"#189ff4"],[420,427,"#189ff4"],[427,427,"#189ff4"],[434,427,"#189ff4"],[441,427,"#189ff4"],[448,427,"#189ff4"],[455,427,"#189ff4"],[56,434,"#129cf2"],[63,434,"#189ff4"],[70,434,"#189ff4"],[77,434,"#189ff4"],[84,434,"#189ff4"],[91,434,"#189ff4"],[98,434,"#189ff4"],[105,434,"#189ff4"],[112,434,"#189ff4"],[119,434,"#189ff4"],[126,434,"#189ff4"],[133,434,"#189ff4"],[140,434,"#189ff4"],[147,434,"#189ff4"],[154,434,"#189ff4"],[161,434,"#189ff4"],[168,434,"#189ff4"],[175,434,"#189ff4"],[182,434,"#189ff4"],[189,434,"#189ff4"],[196,434,"#189ff4"],[203,434,"#189ff4"],[210,434,"#189ff4"],[217,434,"#189ff4"],[224,434,"#189ff4"],[231,434,"#189ff4"],[238,434,"#189ff4"],[245,434,"#189ff4"],[252,434,"#1088d6"],[259,434,"#1088d6"],[266,434,"#1088d6"],[273,434,"#0d93e8"],[280,434,"#0d93e8"],[287,434,"#0d93e8"],[294,434,"#0d93e8"],[301,434,"#0d93e8"],[308,434,"#0d93e8"],[315,434,"#0d93e8"],[322,434,"#0d93e8"],[329,434,"#0d93e8"],[336,434,"#0d93e8"],[343,434,"#0d93e8"],[350,434,"#0d93e8"],[357,434,"#0d93e8"],[364,434,"#0d93e8"],[371,434,"#0d93e8"],[378,434,"#0d92e7"],[385,434,"#1088d6"],[392,434,"#1088d6"],[399,434,"#1088d6"],[406,434,"#1088d6"],[413,434,"#0e90e3"],[420,434,"#189ff4"],[427,434,"#189ff4"],[434,434,"#189ff4"],[441,434,"#189ff4"],[448,434,"#189ff4"],[455,434,"#129cf3"],[63,441,"#19a7ff"],[70,441,"#189ff4"],[77,441,"#189ff4"],[84,441,"#189ff4"],[91,441,"#189ff4"],[98,441,"#189ff4"],[105,441,"#189ff4"],[112,441,"#189ff4"],[119,441,"#189ff4"],[126,441,"#189ff4"],[133,441,"#189ff4"],[140,441,"#189ff4"],[147,441,"#189ff4"],[154,441,"#189ff4"],[161,441,"#189ff4"],[168,441,"#189ff4"],[175,441,"#189ff4"],[182,441,"#189ff4"],[189,441,"#189ff4"],[196,441,"#189ff4"],[203,441,"#189ff4"],[210,441,"#189ff4"],[217,441,"#189ff4"],[224,441,"#189ff4"],[231,441,"#189ff4"],[238,441,"#189ff4"],[245,441,"#189ff4"],[252,441,"#1088d6"],[259,441,"#1088d6"],[266,441,"#1088d6"],[273,441,"#0d94e9"],[280,441,"#0d93e8"],[287,441,"#0d93e8"],[294,441,"#0d93e8"],[301,441,"#0d93e8"],[308,441,"#0d93e8"],[315,441,"#0d93e8"],[322,441,"#0d93e8"],[329,441,"#0d93e8"],[336,441,"#0d93e8"],[343,441,"#0d93e8"],[350,441,"#0d93e8"],[357,441,"#0d93e8"],[364,441,"#0d93e8"],[371,441,"#0d93e8"],[378,441,"#0d93e8"],[385,441,"#0d94e9"],[392,441,"#1088d6"],[399,441,"#1088d6"],[406,441,"#1088d6"],[413,441,"#1088d6"],[420,441,"#0f86d3"],[427,441,"#189ff4"],[434,441,"#189ff4"],[441,441,"#189ff4"],[448,441,"#1195e8"],[70,448,"#149bf2"],[77,448,"#189ff4"],[84,448,"#189ff4"],[91,448,"#189ff4"],[98,448,"#189ff4"],[105,448,"#189ff4"],[112,448,"#189ff4"],[119,448,"#189ff4"],[126,448,"#189ff4"],[133,448,"#189ff4"],[140,448,"#189ff4"],[147,448,"#189ff4"],[154,448,"#189ff4"],[161,448,"#189ff4"],[168,448,"#189ff4"],[175,448,"#189ff4"],[182,448,"#189ff4"],[189,448,"#189ff4"],[196,448,"#189ff4"],[203,448,"#189ff4"],[210,448,"#189ff4"],[217,448,"#189ff4"],[224,448,"#189ff4"],[231,448,"#189ff4"],[238,448,"#189ff4"],[245,448,"#189ff4"],[252,448,"#1088d5"],[259,448,"#1088d6"],[266,448,"#1088d6"],[273,448,"#0d94e9"],[280,448,"#0d93e8"],[287,448,"#0d93e8"],[294,448,"#0d93e8"],[301,448,"#0d93e8"],[308,448,"#0d93e8"],[315,448,"#0d93e8"],[322,448,"#0d93e8"],[329,448,"#0d93e8"],[336,448,"#0d93e8"],[343,448,"#0d93e8"],[350,448,"#0d93e8"],[357,448,"#0d93e8"],[364,448,"#0d93e8"],[371,448,"#0d93e8"],[378,448,"#0d93e8"],[385,448,"#0d93e8"],[392,448,"#0d94e9"],[399,448,"#1088d6"],[406,448,"#1088d6"],[413,448,"#118edf"],[434,448,"#129cf2"],[441,448,"#1196ea"],[77,455,"#14a7ff"],[84,455,"#189ff4"],[91,455,"#189ff4"],[98,455,"#189ff4"],[105,455,"#189ff4"],[112,455,"#189ff4"],[119,455,"#189ff4"],[126,455,"#189ff4"],[133,455,"#189ff4"],[140,455,"#189ff4"],[147,455,"#189ff4"],[154,455,"#189ff4"],[161,455,"#189ff4"],[168,455,"#189ff4"],[175,455,"#189ff4"],[182,455,"#189ff4"],[189,455,"#189ff4"],[196,455,"#189ff4"],[203,455,"#189ff4"],[210,455,"#189ff4"],[217,455,"#189ff4"],[224,455,"#189ff4"],[231,455,"#189ff4"],[238,455,"#189ff4"],[245,455,"#189ff4"],[252,455,"#1088d5"],[259,455,"#1088d6"],[266,455,"#1088d6"],[273,455,"#0e8ee0"],[280,455,"#0d93e8"],[287,455,"#0d93e8"],[294,455,"#0d93e8"],[301,455,"#0d93e8"],[308,455,"#0d93e8"],[315,455,"#0d93e8"],[322,455,"#0d93e8"],[329,455,"#0d93e8"],[336,455,"#0d93e8"],[343,455,"#0d93e8"],[350,455,"#0d93e8"],[357,455,"#0d93e8"],[364,455,"#0d93e8"],[371,455,"#0d93e8"],[378,455,"#0d93e8"],[385,455,"#0d93e8"],[392,455,"#0d93e8"],[399,455,"#0d93e9"],[84,462,"#129ef5"],[91,462,"#189ff4"],[98,462,"#189ff4"],[105,462,"#189ff4"],[112,462,"#189ff4"],[119,462,"#189ff4"],[126,462,"#189ff4"],[133,462,"#189ff4"],[140,462,"#189ff4"],[147,462,"#189ff4"],[154,462,"#189ff4"],[161,462,"#189ff4"],[168,462,"#189ff4"],[175,462,"#189ff4"],[182,462,"#189ff4"],[189,462,"#189ff4"],[196,462,"#189ff4"],[203,462,"#189ff4"],[210,462,"#189ff4"],[217,462,"#189ff4"],[224,462,"#189ff4"],[231,462,"#189ff4"],[238,462,"#189ff4"],[245,462,"#189ff4"],[252,462,"#1087d5"],[259,462,"#1088d6"],[266,462,"#1088d6"],[273,462,"#0f8cde"],[280,462,"#0d93e8"],[287,462,"#0d93e8"],[294,462,"#0d93e8"],[301,462,"#0d93e8"],[308,462,"#0d93e8"],[315,462,"#0d93e8"],[322,462,"#0d93e8"],[329,462,"#0d93e8"],[336,462,"#0d93e8"],[343,462,"#0d93e8"],[350,462,"#0d93e8"],[357,462,"#0d93e8"],[364,462,"#0d93e8"],[371,462,"#0d93e8"],[378,462,"#0d93e8"],[385,462,"#0d93e8"],[392,462,"#1088d7"],[98,469,"#189ff4"],[105,469,"#189ff4"],[112,469,"#189ff4"],[119,469,"#189ff4"],[126,469,"#189ff4"],[133,469,"#189ff4"],[140,469,"#189ff4"],[147,469,"#189ff4"],[154,469,"#189ff4"],[161,469,"#189ff4"],[168,469,"#189ff4"],[175,469,"#189ff4"],[182,469,"#189ff4"],[189,469,"#189ff4"],[196,469,"#189ff4"],[203,469,"#189ff4"],[210,469,"#189ff4"],[217,469,"#189ff4"],[224,469,"#189ff4"],[231,469,"#189ff4"],[238,469,"#189ff4"],[245,469,"#189ff4"],[252,469,"#1087d5"],[259,469,"#1088d6"],[266,469,"#1088d6"],[273,469,"#0f8cde"],[280,469,"#0d93e8"],[287,469,"#0d93e8"],[294,469,"#0d93e8"],[301,469,"#0d93e8"],[308,469,"#0d93e8"],[315,469,"#0d93e8"],[322,469,"#0d93e8"],[329,469,"#0d93e8"],[336,469,"#0d93e8"],[343,469,"#0d93e8"],[350,469,"#0d93e8"],[357,469,"#0d93e8"],[364,469,"#0d93e8"],[371,469,"#0d93e8"],[378,469,"#0d93e8"],[385,469,"#0e92e5"],[105,476,"#169df1"],[112,476,"#189ff4"],[119,476,"#189ff4"],[126,476,"#189ff4"],[133,476,"#189ff4"],[140,476,"#189ff4"],[147,476,"#189ff4"],[154,476,"#189ff4"],[161,476,"#189ff4"],[168,476,"#189ff4"],[175,476,"#189ff4"],[182,476,"#189ff4"],[189,476,"#189ff4"],[196,476,"#189ff4"],[203,476,"#189ff4"],[210,476,"#189ff4"],[217,476,"#189ff4"],[224,476,"#189ff4"],[231,476,"#189ff4"],[238,476,"#189ff4"],[245,476,"#189ff4"],[252,476,"#1088d5"],[259,476,"#1088d6"],[266,476,"#1088d6"],[273,476,"#0d94e9"],[280,476,"#0d93e8"],[287,476,"#0d93e8"],[294,476,"#0d93e8"],[301,476,"#0d93e8"],[308,476,"#0d93e8"],[315,476,"#0d93e8"],[322,476,"#0d93e8"],[329,476,"#0d93e8"],[336,476,"#0d93e8"],[343,476,"#0d93e8"],[350,476,"#0d93e8"],[357,476,"#0d93e8"],[364,476,"#0d93e8"],[371,476,"#0f88d6"],[119,483,"#189ff4"],[126,483,"#189ff4"],[133,483,"#189ff4"],[140,483,"#189ff4"],[147,483,"#189ff4"],[154,483,"#189ff4"],[161,483,"#189ff4"],[168,483,"#189ff4"],[175,483,"#189ff4"],[182,483,"#189ff4"],[189,483,"#189ff4"],[196,483,"#189ff4"],[203,483,"#189ff4"],[210,483,"#189ff4"],[217,483,"#189ff4"],[224,483,"#189ff4"],[231,483,"#189ff4"],[238,483,"#189ff4"],[245,483,"#189ff4"],[252,483,"#1088d6"],[259,483,"#1088d6"],[266,483,"#1088d6"],[273,483,"#0d94e9"],[280,483,"#0d93e8"],[287,483,"#0d93e8"],[294,483,"#0d93e8"],[301,483,"#0d93e8"],[308,483,"#0d93e8"],[315,483,"#0d93e8"],[322,483,"#0d93e8"],[329,483,"#0d93e8"],[336,483,"#0d93e8"],[343,483,"#0d93e8"],[350,483,"#0d93e8"],[357,483,"#118ee0"],[126,490,"#179df2"],[133,490,"#189ff4"],[140,490,"#189ff4"],[147,490,"#189ff4"],[154,490,"#189ff4"],[161,490,"#189ff4"],[168,490,"#189ff4"],[175,490,"#189ff4"],[182,490,"#189ff4"],[189,490,"#189ff4"],[196,490,"#189ff4"],[203,490,"#189ff4"],[210,490,"#189ff4"],[217,490,"#189ff4"],[224,490,"#189ff4"],[231,490,"#189ff4"],[238,490,"#189ff4"],[245,490,"#189ff4"],[252,490,"#1088d6"],[259,490,"#1088d6"],[266,490,"#1088d6"],[273,490,"#0d93e8"],[280,490,"#0d93e8"],[287,490,"#0d93e8"],[294,490,"#0d93e8"],[301,490,"#0d93e8"],[308,490,"#0d93e8"],[315,490,"#0d93e8"],[322,490,"#0d93e8"],[329,490,"#0d93e8"],[336,490,"#0d92e7"],[343,490,"#0e8fe3"],[140,497,"#159bf0"],[147,497,"#189ff4"],[154,497,"#189ff4"],[161,497,"#189ff4"],[168,497,"#189ff4"],[175,497,"#189ff4"],[182,497,"#189ff4"],[189,497,"#189ff4"],[196,497,"#189ff4"],[203,497,"#189ff4"],[210,497,"#189ff4"],[217,497,"#189ff4"],[224,497,"#189ff4"],[231,497,"#189ff4"],[238,497,"#189ff4"],[245,497,"#189ff4"],[252,497,"#1088d6"],[259,497,"#1088d6"],[266,497,"#1088d6"],[273,497,"#0d93e8"],[280,497,"#0d93e8"],[287,497,"#0d93e8"],[294,497,"#0d93e8"],[301,497,"#0d93e8"],[308,497,"#0d94ea"],[315,497,"#0d8cde"],[322,497,"#0c95ea"],[154,504,"#19a4fb"],[161,504,"#189ff4"],[168,504,"#189ff4"],[175,504,"#189ff4"],[182,504,"#189ff4"],[189,504,"#189ff4"],[196,504,"#189ff4"],[203,504,"#189ff4"],[210,504,"#189ff4"],[217,504,"#189ff4"],[224,504,"#189ff4"],[231,504,"#189ff4"],[238,504,"#189ff4"],[245,504,"#0f93e7"],[252,504,"#1087d5"],[259,504,"#1087d5"],[266,504,"#1087d4"],[273,504,"#118cdc"],[280,504,"#0f8fe1"],[175,511,"#189ff3"],[182,511,"#189ff4"],[189,511,"#189ff4"],[196,511,"#189ff4"],[203,511,"#189ff4"],[210,511,"#189ff4"],[217,511,"#189ff4"],[224,511,"#189ff4"],[231,511,"#189ff4"],[238,511,"#189ff4"],[196,518,"#1aa9ff"],[203,518,"#189ff3"],[210,518,"#189ff4"],[217,518,"#189ff4"],[224,518,"#189ff4"],[231,518,"#189ff4"],[238,518,"#189ff4"]];
```


---

## File: examples/layer-peel/hyperframes.json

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

## File: examples/layer-peel/index.html

```html
<!doctype html>
<html lang="fa">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=1080, height=1920" />
<script src="assets/js/gsap.min.js"></script>
<script src="assets/js/dg.js"></script>
<link rel="stylesheet" href="assets/css/dg.css" />
<style>
  /* 5 s test = nano.mp4 16.9–21.9 s: her frame peels back as a layer → Google's watercolour exploding into layers arrives
     as the new top layer → soft clip-to-clip crossfade → the user's screen recording selecting background / subject. */
  #root { background: #04030e; --lock-word: #ffffff; --lock-tag: rgba(225,232,255,0.8); }
  .full { position: absolute; left: 0; top: 0; width: 1080px; height: 1920px; }
  /* the stage: her wall's navy/black with electric-blue light streaks */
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
  <div id="stage" class="full"></div>
  <div class="streak" id="s1" style="left:120px;top:-200px;"></div>
  <div class="streak" id="s2" style="left:760px;top:-260px;"></div>
  <div id="layers" class="full">
    <!-- layer 1: her real shot (with her voice) -->
    <div class="layer" id="pres">
      <video id="vp" class="clip" src="assets/video/pres.mp4" data-start="0" data-duration="5" data-track-index="1" data-has-audio="true"></video>
      <div id="presEdge"></div>
    </div>
    <!-- layer 2: Google's watercolour that explodes into layers (demo2 00:05–00:10) -->
    <div class="layer card" id="cardL">
      <video id="vl" class="clip" src="assets/video/layers.mp4" data-start="0.7" data-duration="4.3" data-track-index="2" muted></video>
    </div>
    <!-- layer 3: the user's screen recording, 2× (background / subject get selected) -->
    <div class="layer card" id="cardS">
      <video id="vs" class="clip" src="assets/video/screen2x.mp4" data-start="3.8" data-duration="1.2" data-track-index="3" muted></video>
    </div>
  </div>
  <div class="chip" id="chBg" style="left:40px;top:420px;">پس‌زمینه</div>
  <div class="chip" id="chSub" style="right:40px;top:960px;">سوژه</div>

  <div id="lockup"><img src="assets/img/digiato-logo-hd.png" alt="Digiato" /><div><div class="lw">دیجیاتو</div><div class="lt">رسانه نسل فردا</div></div></div>
  <div id="capWrap">
    <div class="cap" id="c1"><span class="w" data-t="-1">روی</span><span class="w" data-t="-1">همین</span><br><span class="w" data-t="0.28">نقطه</span><span class="w k" data-t="0.55"><span class="pill"></span>ضعف</span></div>
    <div class="cap" id="c2"><span class="w" data-t="0.80">الان</span><span class="w" data-t="1.10">دیگه</span><span class="w" data-t="1.26">عین</span><span class="w k" data-t="1.48"><span class="pill"></span>فتوشاپ</span><br><span class="w" data-t="2.06">می‌تونی</span><span class="w" data-t="2.38">یه</span><span class="w" data-t="2.50">عکس رو</span></div>
    <div class="cap" id="c3"><span class="w" data-t="2.92">به</span><span class="w k" data-t="3.08"><span class="pill"></span>لایه‌های</span><span class="w" data-t="3.56">جدا</span></div>
    <div class="cap" id="c4"><span class="w" data-t="3.92">مثل</span><span class="w k" data-t="4.18"><span class="pill"></span>پس‌زمینه،</span><span class="w" data-t="4.86">سوژه</span></div>
  </div>
</div>
<script>
  const tl = gsap.timeline({ paused: true });
  tl.set(["#lockup img", "#lockup .lw", "#lockup .lt"], { opacity: 1 }, 0);
  // the streaks drift slowly (the stage is alive)
  tl.fromTo("#s1", { x: 0, rotation: 24, opacity: 0.8 }, { x: 60, rotation: 26, opacity: 1, duration: 5, ease: "sine.inOut" }, 0);
  tl.fromTo("#s2", { x: 0, rotation: 24, opacity: 0.7 }, { x: -50, rotation: 22, opacity: 0.9, duration: 5, ease: "sine.inOut" }, 0);

  // 0.78 LAYER PEEL: her frame becomes a layer — corners round, a blue edge lights, it tilts back and sinks into the stack
  const P = 0.78, D = 0.68;
  tl.fromTo("#pres", { rotationX: 0, scale: 1, y: 0, borderRadius: 0, filter: "blur(0px) brightness(1)" },
    { rotationX: 32, scale: 0.78, y: 300, borderRadius: 60, filter: "blur(2px) brightness(0.55)", duration: D, ease: "power3.inOut", immediateRender: false }, P);
  tl.fromTo("#presEdge", { boxShadow: "inset 0 0 0 3px rgba(90,150,255,0)" }, { boxShadow: "inset 0 0 0 4px rgba(90,150,255,0.9)", duration: 0.3, ease: "sine.out", immediateRender: false }, P);
  tl.to("#pres", { opacity: 0.2, filter: "blur(5px) brightness(0.5)", duration: 0.6, ease: "sine.inOut" }, P + D - 0.1);
  // the new layer slides on top: from above, tilted forward, blurred → flat and sharp
  tl.fromTo("#cardL", { opacity: 0, y: -160, rotationX: -18, scale: 1.08, filter: "blur(10px)" },
    { opacity: 1, y: 0, rotationX: 0, scale: 1, filter: "blur(0px)", duration: D, ease: "power3.out", immediateRender: false }, P + 0.22);
  tl.to("#cardL", { scale: 1.035, duration: 2.6, ease: "sine.inOut" }, P + 0.9);      // breathes while the layers explode
  // 3.80 clip → clip: a soft crossfade with a slight scale and blur
  tl.to("#cardL", { opacity: 0, scale: 0.96, filter: "blur(6px)", duration: 0.4, ease: "power2.in" }, 3.8);
  tl.fromTo("#cardS", { opacity: 0, scale: 1.05, filter: "blur(6px)" }, { opacity: 1, scale: 1, filter: "blur(0px)", duration: 0.45, ease: "power2.out", immediateRender: false }, 3.82);
  // chips on the words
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

## File: examples/silent-line-opening/assets/css/dg.css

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

## File: examples/silent-line-opening/assets/js/dg.js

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

## File: examples/silent-line-opening/assets/js/logo-points.js

```js
window.DG_LOGO_POINTS=[[238,0,"#1096eb"],[245,0,"#0e95ea"],[252,0,"#0d8cde"],[259,0,"#0b8cde"],[266,0,"#0b92e5"],[273,0,"#1098ed"],[196,7,"#0f9bf3"],[203,7,"#1190e0"],[210,7,"#18a1f6"],[217,7,"#189ff4"],[224,7,"#189ff4"],[231,7,"#189ff4"],[238,7,"#189ff4"],[245,7,"#189ff4"],[252,7,"#189ff4"],[259,7,"#189ff4"],[266,7,"#189ff4"],[273,7,"#189ff4"],[280,7,"#189ff4"],[287,7,"#189ff4"],[294,7,"#189ff4"],[301,7,"#18a0f5"],[308,7,"#189ef3"],[315,7,"#18a6ff"],[175,14,"#1086d4"],[182,14,"#189ff4"],[189,14,"#189ff4"],[196,14,"#189ff4"],[203,14,"#189ff4"],[210,14,"#189ff4"],[217,14,"#189ff4"],[224,14,"#189ff4"],[231,14,"#189ff4"],[238,14,"#189ff4"],[245,14,"#189ff4"],[252,14,"#189ff4"],[259,14,"#189ff4"],[266,14,"#189ff4"],[273,14,"#189ff4"],[280,14,"#189ff4"],[287,14,"#189ff4"],[294,14,"#189ff4"],[301,14,"#189ff4"],[308,14,"#189ff4"],[315,14,"#189ff4"],[322,14,"#189ff4"],[329,14,"#179ef2"],[154,21,"#0f99f1"],[161,21,"#1299ee"],[168,21,"#189ff4"],[175,21,"#189ff4"],[182,21,"#189ff4"],[189,21,"#189ff4"],[196,21,"#189ff4"],[203,21,"#189ff4"],[210,21,"#189ff4"],[217,21,"#189ff4"],[224,21,"#189ff4"],[231,21,"#189ff4"],[238,21,"#189ff4"],[245,21,"#189ff4"],[252,21,"#189ff4"],[259,21,"#189ff4"],[266,21,"#189ff4"],[273,21,"#189ff4"],[280,21,"#189ff4"],[287,21,"#189ff4"],[294,21,"#189ff4"],[301,21,"#189ff4"],[308,21,"#189ff4"],[315,21,"#189ff4"],[322,21,"#189ff4"],[329,21,"#179ef2"],[140,28,"#0e8cdd"],[147,28,"#189ff4"],[154,28,"#189ff4"],[161,28,"#189ff4"],[168,28,"#189ff4"],[175,28,"#189ff4"],[182,28,"#189ff4"],[189,28,"#189ff4"],[196,28,"#189ff4"],[203,28,"#189ff4"],[210,28,"#189ff4"],[217,28,"#189ff4"],[224,28,"#189ff4"],[231,28,"#189ff4"],[238,28,"#189ff4"],[245,28,"#189ff4"],[252,28,"#189ff4"],[259,28,"#189ff4"],[266,28,"#189ff4"],[273,28,"#189ff4"],[280,28,"#189ff4"],[287,28,"#189ff4"],[294,28,"#189ff4"],[301,28,"#189ff4"],[308,28,"#189ff4"],[315,28,"#189ff4"],[322,28,"#189ff4"],[329,28,"#189ef2"],[126,35,"#0f88d7"],[133,35,"#189ff4"],[140,35,"#189ff4"],[147,35,"#189ff4"],[154,35,"#189ff4"],[161,35,"#189ff4"],[168,35,"#189ff4"],[175,35,"#189ff4"],[182,35,"#189ff4"],[189,35,"#189ff4"],[196,35,"#189ff4"],[203,35,"#189ff4"],[210,35,"#189ff4"],[217,35,"#189ff4"],[224,35,"#189ff4"],[231,35,"#189ff4"],[238,35,"#189ff4"],[245,35,"#189ff4"],[252,35,"#189ff4"],[259,35,"#189ff4"],[266,35,"#189ff4"],[273,35,"#189ff4"],[280,35,"#189ff4"],[287,35,"#189ff4"],[294,35,"#189ff4"],[301,35,"#189ff4"],[308,35,"#189ff4"],[315,35,"#189ff4"],[322,35,"#189ff4"],[329,35,"#179ff4"],[336,35,"#1087d3"],[119,42,"#189ff4"],[126,42,"#189ff4"],[133,42,"#189ff4"],[140,42,"#189ff4"],[147,42,"#189ff4"],[154,42,"#189ff4"],[161,42,"#189ff4"],[168,42,"#189ff4"],[175,42,"#189ff4"],[182,42,"#189ff4"],[189,42,"#189ff4"],[196,42,"#189ff4"],[203,42,"#189ff4"],[210,42,"#189ff4"],[217,42,"#189ff4"],[224,42,"#189ff4"],[231,42,"#189ff4"],[238,42,"#189ff4"],[245,42,"#189ff4"],[252,42,"#189ff4"],[259,42,"#189ff4"],[266,42,"#189ff4"],[273,42,"#189ff4"],[280,42,"#189ff4"],[287,42,"#189ff4"],[294,42,"#189ff4"],[301,42,"#189ff4"],[308,42,"#189ff4"],[315,42,"#189ff4"],[322,42,"#189ff4"],[329,42,"#0d93e8"],[336,42,"#1088d6"],[343,42,"#1088d6"],[350,42,"#1088d6"],[357,42,"#0c94e8"],[105,49,"#0f85d3"],[112,49,"#1399ee"],[119,49,"#189ff4"],[126,49,"#189ff4"],[133,49,"#189ff4"],[140,49,"#189ff4"],[147,49,"#189ff4"],[154,49,"#189ff4"],[161,49,"#189ff4"],[168,49,"#189ff4"],[175,49,"#189ff4"],[182,49,"#189ff4"],[189,49,"#189ff4"],[196,49,"#189ff4"],[203,49,"#189ff4"],[210,49,"#189ff4"],[217,49,"#189ff4"],[224,49,"#189ff4"],[231,49,"#189ff4"],[238,49,"#189ff4"],[245,49,"#189ff4"],[252,49,"#189ff4"],[259,49,"#189ff4"],[266,49,"#189ff4"],[273,49,"#189ff4"],[280,49,"#189ff4"],[287,49,"#189ff4"],[294,49,"#189ff4"],[301,49,"#189ff4"],[308,49,"#189ff4"],[315,49,"#189ff4"],[322,49,"#189ff4"],[329,49,"#0f88d7"],[336,49,"#1088d6"],[343,49,"#1088d6"],[350,49,"#1087d5"],[357,49,"#0d93e8"],[364,49,"#0d93e9"],[371,49,"#0c94ea"],[98,56,"#189ff4"],[105,56,"#189ff4"],[112,56,"#189ff4"],[119,56,"#189ff4"],[126,56,"#189ff4"],[133,56,"#189ff4"],[140,56,"#189ff4"],[147,56,"#189ff4"],[154,56,"#189ff4"],[161,56,"#189ff4"],[168,56,"#189ff4"],[175,56,"#189ff4"],[182,56,"#189ff4"],[189,56,"#189ff4"],[196,56,"#189ff4"],[203,56,"#189ff4"],[210,56,"#189ff4"],[217,56,"#189ff4"],[224,56,"#189ff4"],[231,56,"#189ff4"],[238,56,"#189ff4"],[245,56,"#189ff4"],[252,56,"#189ff4"],[259,56,"#189ff4"],[266,56,"#189ff4"],[273,56,"#189ff4"],[280,56,"#189ff4"],[287,56,"#189ff4"],[294,56,"#189ff4"],[301,56,"#189ff4"],[308,56,"#189ff4"],[315,56,"#189ff4"],[322,56,"#189ff4"],[329,56,"#1088d6"],[336,56,"#1088d6"],[343,56,"#1088d6"],[350,56,"#0d91e4"],[357,56,"#0d93e8"],[364,56,"#0d93e8"],[371,56,"#0d93e8"],[378,56,"#0e8ee0"],[91,63,"#189ff4"],[98,63,"#189ff4"],[105,63,"#189ff4"],[112,63,"#189ff4"],[119,63,"#189ff4"],[126,63,"#189ff4"],[133,63,"#189ff4"],[140,63,"#189ff4"],[147,63,"#189ff4"],[154,63,"#189ff4"],[161,63,"#189ff4"],[168,63,"#189ff4"],[175,63,"#189ff4"],[182,63,"#189ff4"],[189,63,"#189ff4"],[196,63,"#189ff4"],[203,63,"#189ff4"],[210,63,"#189ff4"],[217,63,"#189ff4"],[224,63,"#189ff4"],[231,63,"#189ff4"],[238,63,"#189ff4"],[245,63,"#189ff4"],[252,63,"#189ff4"],[259,63,"#189ff4"],[266,63,"#189ff4"],[273,63,"#189ff4"],[280,63,"#189ff4"],[287,63,"#189ff4"],[294,63,"#189ff4"],[301,63,"#189ff4"],[308,63,"#189ff4"],[315,63,"#189ff4"],[322,63,"#189ff4"],[329,63,"#1088d6"],[336,63,"#1088d6"],[343,63,"#1088d6"],[350,63,"#0d93e8"],[357,63,"#0d93e8"],[364,63,"#0d93e8"],[371,63,"#0d93e8"],[378,63,"#0d93e8"],[385,63,"#0d93e8"],[392,63,"#108cdb"],[77,70,"#0e9cf6"],[84,70,"#189ff4"],[91,70,"#189ff4"],[98,70,"#189ff4"],[105,70,"#189ff4"],[112,70,"#189ff4"],[119,70,"#189ff4"],[126,70,"#189ff4"],[133,70,"#189ff4"],[140,70,"#189ff4"],[147,70,"#189ff4"],[154,70,"#189ff4"],[161,70,"#189ff4"],[168,70,"#189ff4"],[175,70,"#189ff4"],[182,70,"#189ff4"],[189,70,"#189ff4"],[196,70,"#189ff4"],[203,70,"#189ff4"],[210,70,"#189ff4"],[217,70,"#189ff4"],[224,70,"#189ff4"],[231,70,"#189ff4"],[238,70,"#189ff4"],[245,70,"#189ff4"],[252,70,"#189ff4"],[259,70,"#189ff4"],[266,70,"#189ff4"],[273,70,"#189ff4"],[280,70,"#189ff4"],[287,70,"#189ff4"],[294,70,"#189ff4"],[301,70,"#189ff4"],[308,70,"#189ff4"],[315,70,"#189ff4"],[322,70,"#139aef"],[329,70,"#1088d6"],[336,70,"#1088d6"],[343,70,"#1088d6"],[350,70,"#0d93e8"],[357,70,"#0d93e8"],[364,70,"#0d93e8"],[371,70,"#0d93e8"],[378,70,"#0d93e8"],[385,70,"#0d93e8"],[392,70,"#0d93e8"],[399,70,"#0d92e6"],[70,77,"#19a7ff"],[77,77,"#189ff4"],[84,77,"#189ff4"],[91,77,"#189ff4"],[98,77,"#189ff4"],[105,77,"#189ff4"],[112,77,"#189ff4"],[119,77,"#189ff4"],[126,77,"#189ff4"],[133,77,"#189ff4"],[140,77,"#189ff4"],[147,77,"#189ff4"],[154,77,"#189ff4"],[161,77,"#189ff4"],[168,77,"#189ff4"],[175,77,"#189ff4"],[182,77,"#189ff4"],[189,77,"#189ff4"],[196,77,"#189ff4"],[203,77,"#189ff4"],[210,77,"#189ff4"],[217,77,"#189ff4"],[224,77,"#189ff4"],[231,77,"#189ff4"],[238,77,"#189ff4"],[245,77,"#189ff4"],[252,77,"#189ff4"],[259,77,"#189ff4"],[266,77,"#189ff4"],[273,77,"#189ff4"],[280,77,"#189ff4"],[287,77,"#189ff4"],[294,77,"#189ff4"],[301,77,"#189ff4"],[308,77,"#189ff4"],[315,77,"#189ff4"],[322,77,"#1088d5"],[329,77,"#1088d6"],[336,77,"#1088d6"],[343,77,"#1087d6"],[350,77,"#0d93e8"],[357,77,"#0d93e8"],[364,77,"#0d93e8"],[371,77,"#0d93e8"],[378,77,"#0d93e8"],[385,77,"#0d93e8"],[392,77,"#0d93e8"],[399,77,"#0d93e8"],[406,77,"#0d93e8"],[63,84,"#13a0f8"],[70,84,"#189ff4"],[77,84,"#189ff4"],[84,84,"#189ff4"],[91,84,"#189ff4"],[98,84,"#189ff4"],[105,84,"#189ff4"],[112,84,"#189ff4"],[119,84,"#189ff4"],[126,84,"#189ff4"],[133,84,"#189ff4"],[140,84,"#189ff4"],[147,84,"#189ff4"],[154,84,"#189ff4"],[161,84,"#189ff4"],[168,84,"#189ff4"],[175,84,"#189ff4"],[182,84,"#189ff4"],[189,84,"#189ff4"],[196,84,"#189ff4"],[203,84,"#189ff4"],[210,84,"#189ff4"],[217,84,"#189ff4"],[224,84,"#189ff4"],[231,84,"#189ff4"],[238,84,"#189ff4"],[245,84,"#189ff4"],[252,84,"#189ff4"],[259,84,"#189ff4"],[266,84,"#189ff4"],[273,84,"#189ff4"],[280,84,"#189ff4"],[287,84,"#189ff4"],[294,84,"#189ff4"],[301,84,"#189ff4"],[308,84,"#189ff4"],[315,84,"#199ff4"],[322,84,"#1088d6"],[329,84,"#1088d6"],[336,84,"#1088d6"],[343,84,"#0d93e8"],[350,84,"#0d93e8"],[357,84,"#0d93e8"],[364,84,"#0d93e8"],[371,84,"#0d93e8"],[378,84,"#0d93e8"],[385,84,"#0d93e8"],[392,84,"#0d93e8"],[399,84,"#0d93e8"],[406,84,"#0d93e8"],[413,84,"#0d93e8"],[420,84,"#0d96ee"],[63,91,"#189ff4"],[70,91,"#189ff4"],[77,91,"#189ff4"],[84,91,"#189ff4"],[91,91,"#189ff4"],[98,91,"#189ff4"],[105,91,"#189ff4"],[112,91,"#189ff4"],[119,91,"#189ff4"],[126,91,"#189ff4"],[133,91,"#189ff4"],[140,91,"#189ff4"],[147,91,"#189ff4"],[154,91,"#189ff4"],[161,91,"#189ff4"],[168,91,"#189ff4"],[175,91,"#189ff4"],[182,91,"#189ff4"],[189,91,"#189ff4"],[196,91,"#189ff4"],[203,91,"#189ff4"],[210,91,"#189ff4"],[217,91,"#189ff4"],[224,91,"#189ff4"],[231,91,"#189ff4"],[238,91,"#189ff4"],[245,91,"#189ff4"],[252,91,"#189ff4"],[259,91,"#189ff4"],[266,91,"#189ff4"],[273,91,"#189ff4"],[280,91,"#189ff4"],[287,91,"#189ff4"],[294,91,"#189ff4"],[301,91,"#189ff4"],[308,91,"#189ff4"],[315,91,"#0f8bdb"],[322,91,"#1088d6"],[329,91,"#1088d6"],[336,91,"#1088d6"],[343,91,"#0d93e8"],[350,91,"#0d93e8"],[357,91,"#0d93e8"],[364,91,"#0d93e8"],[371,91,"#0d93e8"],[378,91,"#0d93e8"],[385,91,"#0d93e8"],[392,91,"#0d93e8"],[399,91,"#0d93e8"],[406,91,"#0d93e8"],[413,91,"#0d93e8"],[420,91,"#0d93e8"],[427,91,"#0e91e4"],[56,98,"#189ff4"],[63,98,"#189ff4"],[70,98,"#189ff4"],[77,98,"#189ff4"],[84,98,"#189ff4"],[91,98,"#189ff4"],[98,98,"#189ff4"],[105,98,"#189ff4"],[112,98,"#189ff4"],[119,98,"#189ff4"],[126,98,"#189ff4"],[133,98,"#189ff4"],[140,98,"#189ff4"],[147,98,"#189ff4"],[154,98,"#189ff4"],[161,98,"#189ff4"],[168,98,"#189ff4"],[175,98,"#189ff4"],[182,98,"#189ff4"],[189,98,"#189ff4"],[196,98,"#189ff4"],[203,98,"#189ff4"],[210,98,"#189ff4"],[217,98,"#189ff4"],[224,98,"#189ff4"],[231,98,"#189ff4"],[238,98,"#189ff4"],[245,98,"#189ff4"],[252,98,"#189ff4"],[259,98,"#189ff4"],[266,98,"#189ff4"],[273,98,"#189ff4"],[280,98,"#189ff4"],[287,98,"#189ff4"],[294,98,"#189ff4"],[301,98,"#189ff4"],[308,98,"#189ff4"],[315,98,"#1088d6"],[322,98,"#1088d6"],[329,98,"#1088d6"],[336,98,"#0d94e9"],[343,98,"#0d93e8"],[350,98,"#0d93e8"],[357,98,"#0d93e8"],[364,98,"#0d93e8"],[371,98,"#0d93e8"],[378,98,"#0d93e8"],[385,98,"#0d93e8"],[392,98,"#0d93e8"],[399,98,"#0d93e8"],[406,98,"#0d93e8"],[413,98,"#0d93e8"],[420,98,"#0d93e8"],[427,98,"#0d93e8"],[434,98,"#0d96ee"],[49,105,"#0d93e8"],[56,105,"#189ff4"],[63,105,"#189ff4"],[70,105,"#189ff4"],[77,105,"#189ff4"],[84,105,"#189ff4"],[91,105,"#189ff4"],[98,105,"#189ff4"],[105,105,"#189ff4"],[112,105,"#189ff4"],[119,105,"#189ff4"],[126,105,"#189ff4"],[133,105,"#189ff4"],[140,105,"#189ff4"],[147,105,"#189ff4"],[154,105,"#189ff4"],[161,105,"#189ff4"],[168,105,"#189ff4"],[175,105,"#189ff4"],[182,105,"#189ff4"],[189,105,"#189ff4"],[196,105,"#189ff4"],[203,105,"#189ff4"],[210,105,"#189ff4"],[217,105,"#189ff4"],[224,105,"#189ff4"],[231,105,"#189ff4"],[238,105,"#189ff4"],[245,105,"#189ff4"],[252,105,"#189ff4"],[259,105,"#189ff4"],[266,105,"#189ff4"],[273,105,"#189ff4"],[280,105,"#189ff4"],[287,105,"#189ff4"],[294,105,"#189ff4"],[301,105,"#189ff4"],[308,105,"#1088d6"],[315,105,"#1088d6"],[322,105,"#1088d6"],[329,105,"#1088d6"],[336,105,"#0d93e8"],[343,105,"#0d93e8"],[350,105,"#0d93e8"],[357,105,"#0d93e8"],[364,105,"#0d93e8"],[371,105,"#0d93e8"],[378,105,"#0d93e8"],[385,105,"#0d93e8"],[392,105,"#0d93e8"],[399,105,"#0d93e8"],[406,105,"#0d93e8"],[413,105,"#0d93e8"],[420,105,"#0d93e8"],[427,105,"#0d93e8"],[434,105,"#0d93e8"],[441,105,"#0e96ee"],[42,112,"#0f8ee0"],[49,112,"#189ff4"],[56,112,"#189ff4"],[63,112,"#189ff4"],[70,112,"#189ff4"],[77,112,"#189ff4"],[84,112,"#189ff4"],[91,112,"#189ff4"],[98,112,"#189ff4"],[105,112,"#189ff4"],[112,112,"#189ff4"],[119,112,"#189ff4"],[126,112,"#189ff4"],[133,112,"#189ff4"],[140,112,"#189ff4"],[147,112,"#189ff4"],[154,112,"#189ff4"],[161,112,"#189ff4"],[168,112,"#189ff4"],[175,112,"#189ff4"],[182,112,"#189ff4"],[189,112,"#189ff4"],[196,112,"#189ff4"],[203,112,"#189ff4"],[210,112,"#189ff4"],[217,112,"#189ff4"],[224,112,"#189ff4"],[231,112,"#189ff4"],[238,112,"#189ff4"],[245,112,"#189ff4"],[252,112,"#189ff4"],[259,112,"#189ff4"],[266,112,"#189ff4"],[273,112,"#189ff4"],[280,112,"#189ff4"],[287,112,"#189ff4"],[294,112,"#189ff4"],[301,112,"#0e94ea"],[308,112,"#1088d6"],[315,112,"#1088d6"],[322,112,"#1088d6"],[329,112,"#0d94e9"],[336,112,"#0d93e8"],[343,112,"#0d93e8"],[350,112,"#0d93e8"],[357,112,"#0d93e8"],[364,112,"#0d93e8"],[371,112,"#0d93e8"],[378,112,"#0d93e8"],[385,112,"#0d93e8"],[392,112,"#0d93e8"],[399,112,"#0d93e8"],[406,112,"#0d93e8"],[413,112,"#0d93e8"],[420,112,"#0d93e8"],[427,112,"#0d93e8"],[434,112,"#0d93e8"],[441,112,"#0d93e8"],[42,119,"#189ff4"],[49,119,"#189ff4"],[56,119,"#189ff4"],[63,119,"#189ff4"],[70,119,"#189ff4"],[77,119,"#189ff4"],[84,119,"#189ff4"],[91,119,"#189ff4"],[98,119,"#189ff4"],[105,119,"#189ff4"],[112,119,"#189ff4"],[119,119,"#189ff4"],[126,119,"#189ff4"],[133,119,"#189ff4"],[140,119,"#189ff4"],[147,119,"#189ff4"],[154,119,"#189ff4"],[161,119,"#189ff4"],[168,119,"#189ff4"],[175,119,"#189ff4"],[182,119,"#189ff4"],[189,119,"#189ff4"],[196,119,"#189ff4"],[203,119,"#189ff4"],[210,119,"#189ff4"],[217,119,"#189ff4"],[224,119,"#189ff4"],[231,119,"#189ff4"],[238,119,"#189ff4"],[245,119,"#189ff4"],[252,119,"#189ff4"],[259,119,"#189ff4"],[266,119,"#189ff4"],[273,119,"#189ff4"],[280,119,"#189ff4"],[287,119,"#189ff4"],[294,119,"#19a0f5"],[301,119,"#1088d6"],[308,119,"#1088d6"],[315,119,"#1088d6"],[322,119,"#1088d6"],[329,119,"#0d93e8"],[336,119,"#0d93e8"],[343,119,"#0d93e8"],[350,119,"#0d93e8"],[357,119,"#0d93e8"],[364,119,"#0d93e8"],[371,119,"#0d93e8"],[378,119,"#0d93e8"],[385,119,"#0d93e8"],[392,119,"#0d93e8"],[399,119,"#0d93e8"],[406,119,"#0d93e8"],[413,119,"#0d93e8"],[420,119,"#0d93e8"],[427,119,"#0d93e8"],[434,119,"#0d93e8"],[441,119,"#0d93e8"],[448,119,"#0d93e8"],[49,126,"#189ff4"],[56,126,"#189ff4"],[63,126,"#189ff4"],[70,126,"#189ff4"],[77,126,"#189ff4"],[84,126,"#189ff4"],[91,126,"#189ff4"],[98,126,"#189ff4"],[105,126,"#189ff4"],[112,126,"#189ff4"],[119,126,"#189ff4"],[126,126,"#189ff4"],[133,126,"#189ff4"],[140,126,"#189ff4"],[147,126,"#189ff4"],[154,126,"#189ff4"],[161,126,"#189ff4"],[168,126,"#189ff4"],[175,126,"#189ff4"],[182,126,"#189ff4"],[189,126,"#189ff4"],[196,126,"#189ff4"],[203,126,"#189ff4"],[210,126,"#189ff4"],[217,126,"#189ff4"],[224,126,"#189ff4"],[231,126,"#189ff4"],[238,126,"#189ff4"],[245,126,"#189ff4"],[252,126,"#189ff4"],[259,126,"#189ff4"],[266,126,"#189ff4"],[273,126,"#189ff4"],[280,126,"#189ff4"],[287,126,"#189ff4"],[294,126,"#1088d6"],[301,126,"#1088d6"],[308,126,"#1088d6"],[315,126,"#1088d6"],[322,126,"#0d93e8"],[329,126,"#0d93e8"],[336,126,"#0d93e8"],[343,126,"#0d93e8"],[350,126,"#0d93e8"],[357,126,"#0d93e8"],[364,126,"#0d93e8"],[371,126,"#0d93e8"],[378,126,"#0d93e8"],[385,126,"#0d93e8"],[392,126,"#0d93e8"],[399,126,"#0d93e8"],[406,126,"#0d93e8"],[413,126,"#0d93e8"],[420,126,"#0d93e8"],[427,126,"#0d93e8"],[434,126,"#0d93e8"],[441,126,"#0d93e8"],[448,126,"#0d93e8"],[455,126,"#1086d4"],[56,133,"#189ff4"],[63,133,"#189ff4"],[70,133,"#189ff4"],[77,133,"#189ff4"],[84,133,"#189ff4"],[91,133,"#189ff4"],[98,133,"#189ff4"],[105,133,"#189ff4"],[112,133,"#189ff4"],[119,133,"#189ff4"],[126,133,"#189ff4"],[133,133,"#189ff4"],[140,133,"#189ff4"],[147,133,"#189ff4"],[154,133,"#189ff4"],[161,133,"#189ff4"],[168,133,"#189ff4"],[175,133,"#189ff4"],[182,133,"#189ff4"],[189,133,"#189ff4"],[196,133,"#189ff4"],[203,133,"#189ff4"],[210,133,"#189ff4"],[217,133,"#189ff4"],[224,133,"#189ff4"],[231,133,"#189ff4"],[238,133,"#189ff4"],[245,133,"#189ff4"],[252,133,"#189ff4"],[259,133,"#189ff4"],[266,133,"#189ff4"],[273,133,"#189ff4"],[280,133,"#189ff4"],[287,133,"#1088d6"],[294,133,"#1088d6"],[301,133,"#1088d6"],[308,133,"#1088d6"],[315,133,"#0d94e9"],[322,133,"#0d93e8"],[329,133,"#0d93e8"],[336,133,"#0d93e8"],[343,133,"#0d93e8"],[350,133,"#0d93e8"],[357,133,"#0d93e8"],[364,133,"#0d93e8"],[371,133,"#0d93e8"],[378,133,"#0d93e8"],[385,133,"#0d93e8"],[392,133,"#0d93e8"],[399,133,"#0d93e8"],[406,133,"#0d93e8"],[413,133,"#0d93e8"],[420,133,"#0d93e8"],[427,133,"#0d93e8"],[434,133,"#0d93e8"],[441,133,"#0d93e8"],[448,133,"#0f8cdc"],[455,133,"#1088d6"],[49,140,"#1088d6"],[56,140,"#1088d6"],[63,140,"#189ff4"],[70,140,"#189ff4"],[77,140,"#189ff4"],[84,140,"#189ff4"],[91,140,"#189ff4"],[98,140,"#189ff4"],[105,140,"#189ff4"],[112,140,"#189ff4"],[119,140,"#189ff4"],[126,140,"#189ff4"],[133,140,"#189ff4"],[140,140,"#189ff4"],[147,140,"#189ff4"],[154,140,"#189ff4"],[161,140,"#189ff4"],[168,140,"#189ff4"],[175,140,"#189ff4"],[182,140,"#189ff4"],[189,140,"#189ff4"],[196,140,"#189ff4"],[203,140,"#189ff4"],[210,140,"#189ff4"],[217,140,"#189ff4"],[224,140,"#189ff4"],[231,140,"#189ff4"],[238,140,"#189ff4"],[245,140,"#189ff4"],[252,140,"#189ff4"],[259,140,"#189ff4"],[266,140,"#189ff4"],[273,140,"#189ff4"],[280,140,"#1088d6"],[287,140,"#1088d6"],[294,140,"#1088d6"],[301,140,"#1088d6"],[308,140,"#1088d6"],[315,140,"#0d93e8"],[322,140,"#0d93e8"],[329,140,"#0d93e8"],[336,140,"#0d93e8"],[343,140,"#0d93e8"],[350,140,"#0d93e8"],[357,140,"#0d93e8"],[364,140,"#0d93e8"],[371,140,"#0d93e8"],[378,140,"#0d93e8"],[385,140,"#0d93e8"],[392,140,"#0d93e8"],[399,140,"#0d93e8"],[406,140,"#0d93e8"],[413,140,"#0d93e8"],[420,140,"#0d93e8"],[427,140,"#0d93e8"],[434,140,"#1088d6"],[441,140,"#1088d6"],[448,140,"#1088d6"],[455,140,"#1088d6"],[462,140,"#1088d6"],[49,147,"#1088d6"],[56,147,"#1088d6"],[63,147,"#1088d6"],[70,147,"#189ff4"],[77,147,"#189ff4"],[84,147,"#189ff4"],[91,147,"#189ff4"],[98,147,"#189ff4"],[105,147,"#189ff4"],[112,147,"#189ff4"],[119,147,"#189ff4"],[126,147,"#189ff4"],[133,147,"#189ff4"],[140,147,"#189ff4"],[147,147,"#189ff4"],[154,147,"#189ff4"],[161,147,"#189ff4"],[168,147,"#189ff4"],[175,147,"#189ff4"],[182,147,"#189ff4"],[189,147,"#189ff4"],[196,147,"#189ff4"],[203,147,"#189ff4"],[210,147,"#189ff4"],[217,147,"#189ff4"],[224,147,"#189ff4"],[231,147,"#189ff4"],[238,147,"#189ff4"],[245,147,"#189ff4"],[252,147,"#189ff4"],[259,147,"#189ff4"],[266,147,"#189ef3"],[273,147,"#1088d6"],[280,147,"#1088d6"],[287,147,"#1088d6"],[294,147,"#1088d6"],[301,147,"#1087d5"],[308,147,"#0d93e8"],[315,147,"#0d93e8"],[322,147,"#0d93e8"],[329,147,"#0d93e8"],[336,147,"#0d93e8"],[343,147,"#0d93e8"],[350,147,"#0d93e8"],[357,147,"#0d93e8"],[364,147,"#0d93e8"],[371,147,"#0d93e8"],[378,147,"#0d93e8"],[385,147,"#0d93e8"],[392,147,"#0d93e8"],[399,147,"#0d93e8"],[406,147,"#0d93e8"],[413,147,"#0d93e8"],[420,147,"#1087d5"],[427,147,"#1088d6"],[434,147,"#1088d6"],[441,147,"#1088d6"],[448,147,"#1088d6"],[455,147,"#1088d6"],[462,147,"#1088d6"],[469,147,"#1092e6"],[483,147,"#0d95eb"],[490,147,"#0f89d8"],[42,154,"#1087d5"],[49,154,"#1088d6"],[56,154,"#1088d6"],[63,154,"#1088d6"],[70,154,"#1088d6"],[77,154,"#1199ef"],[84,154,"#189ff4"],[91,154,"#189ff4"],[98,154,"#189ff4"],[105,154,"#189ff4"],[112,154,"#189ff4"],[119,154,"#189ff4"],[126,154,"#189ff4"],[133,154,"#189ff4"],[140,154,"#189ff4"],[147,154,"#189ff4"],[154,154,"#189ff4"],[161,154,"#189ff4"],[168,154,"#189ff4"],[175,154,"#189ff4"],[182,154,"#189ff4"],[189,154,"#189ff4"],[196,154,"#189ff4"],[203,154,"#189ff4"],[210,154,"#189ff4"],[217,154,"#189ff4"],[224,154,"#189ff4"],[231,154,"#189ff4"],[238,154,"#189ff4"],[245,154,"#189ff4"],[252,154,"#189ff4"],[259,154,"#0e8ada"],[266,154,"#1088d6"],[273,154,"#1088d6"],[280,154,"#1088d6"],[287,154,"#1088d6"],[294,154,"#1087d5"],[301,154,"#0d93e8"],[308,154,"#0d93e8"],[315,154,"#0d93e8"],[322,154,"#0d93e8"],[329,154,"#0d93e8"],[336,154,"#0d93e8"],[343,154,"#0d93e8"],[350,154,"#0d93e8"],[357,154,"#0d93e8"],[364,154,"#0d93e8"],[371,154,"#0d93e8"],[378,154,"#0d93e8"],[385,154,"#0d93e8"],[392,154,"#0d93e8"],[399,154,"#0d93e8"],[406,154,"#0d94e9"],[413,154,"#1088d6"],[420,154,"#1088d6"],[427,154,"#1088d6"],[434,154,"#1088d6"],[441,154,"#1088d6"],[448,154,"#1088d6"],[455,154,"#1088d5"],[462,154,"#1197ec"],[469,154,"#189ff4"],[476,154,"#189ff4"],[483,154,"#189ff4"],[490,154,"#1097ec"],[42,161,"#0d93e8"],[49,161,"#1088d6"],[56,161,"#1088d6"],[63,161,"#1088d6"],[70,161,"#1088d6"],[77,161,"#1088d6"],[84,161,"#1088d6"],[91,161,"#199ff4"],[98,161,"#189ff4"],[105,161,"#189ff4"],[112,161,"#189ff4"],[119,161,"#189ff4"],[126,161,"#189ff4"],[133,161,"#189ff4"],[140,161,"#189ff4"],[147,161,"#189ff4"],[154,161,"#189ff4"],[161,161,"#189ff4"],[168,161,"#189ff4"],[175,161,"#189ff4"],[182,161,"#189ff4"],[189,161,"#189ff4"],[196,161,"#189ff4"],[203,161,"#189ff4"],[210,161,"#189ff4"],[217,161,"#189ff4"],[224,161,"#189ff4"],[231,161,"#189ff4"],[238,161,"#189ff4"],[245,161,"#18a0f5"],[252,161,"#1088d6"],[259,161,"#1088d6"],[266,161,"#1088d6"],[273,161,"#1088d6"],[280,161,"#1088d6"],[287,161,"#0f8bdb"],[294,161,"#0d93e8"],[301,161,"#0d93e8"],[308,161,"#0d93e8"],[315,161,"#0d93e8"],[322,161,"#0d93e8"],[329,161,"#0d93e8"],[336,161,"#0d93e8"],[343,161,"#0d93e8"],[350,161,"#0d93e8"],[357,161,"#0d93e8"],[364,161,"#0d93e8"],[371,161,"#0d93e8"],[378,161,"#0d93e8"],[385,161,"#0d93e8"],[392,161,"#0d93e8"],[399,161,"#0f8bdb"],[406,161,"#1088d6"],[413,161,"#1088d6"],[420,161,"#1088d6"],[427,161,"#1088d6"],[434,161,"#1088d6"],[441,161,"#0f8ada"],[448,161,"#189ff4"],[455,161,"#189ff4"],[462,161,"#189ff4"],[469,161,"#189ff4"],[476,161,"#189ff4"],[483,161,"#189ff4"],[490,161,"#189ff4"],[497,161,"#0f9df7"],[35,168,"#1087d5"],[42,168,"#0d93e8"],[49,168,"#0d93e8"],[56,168,"#0f89d9"],[63,168,"#1088d6"],[70,168,"#1088d6"],[77,168,"#1088d6"],[84,168,"#1088d6"],[91,168,"#1088d6"],[98,168,"#1087d4"],[105,168,"#139aef"],[112,168,"#189ff4"],[119,168,"#189ff4"],[126,168,"#189ff4"],[133,168,"#189ff4"],[140,168,"#189ff4"],[147,168,"#189ff4"],[154,168,"#189ff4"],[161,168,"#189ff4"],[168,168,"#189ff4"],[175,168,"#189ff4"],[182,168,"#189ff4"],[189,168,"#189ff4"],[196,168,"#189ff4"],[203,168,"#189ff4"],[210,168,"#189ff4"],[217,168,"#189ff4"],[224,168,"#189ff4"],[231,168,"#159cf1"],[238,168,"#1088d6"],[245,168,"#1088d6"],[252,168,"#1088d6"],[259,168,"#1088d6"],[266,168,"#1088d6"],[273,168,"#1088d6"],[280,168,"#0d94e9"],[287,168,"#0d93e8"],[294,168,"#0d93e8"],[301,168,"#0d93e8"],[308,168,"#0d93e8"],[315,168,"#0d93e8"],[322,168,"#0d93e8"],[329,168,"#0d93e8"],[336,168,"#0d93e8"],[343,168,"#0d93e8"],[350,168,"#0d93e8"],[357,168,"#0d93e8"],[364,168,"#0d93e8"],[371,168,"#0d93e8"],[378,168,"#0d93e8"],[385,168,"#0d93e8"],[392,168,"#0e8bdb"],[399,168,"#1088d6"],[406,168,"#1088d6"],[413,168,"#1088d6"],[420,168,"#1088d6"],[427,168,"#1088d5"],[434,168,"#189ff4"],[441,168,"#189ff4"],[448,168,"#189ff4"],[455,168,"#189ff4"],[462,168,"#189ff4"],[469,168,"#189ff4"],[476,168,"#189ff4"],[483,168,"#189ff4"],[490,168,"#189ff4"],[497,168,"#18a0f4"],[35,175,"#0d93e8"],[42,175,"#0d93e8"],[49,175,"#0d93e8"],[56,175,"#0d93e8"],[63,175,"#0d93e8"],[70,175,"#1088d6"],[77,175,"#1088d6"],[84,175,"#1088d6"],[91,175,"#1088d6"],[98,175,"#1088d6"],[105,175,"#1088d6"],[112,175,"#1088d6"],[119,175,"#0e8ddf"],[126,175,"#179ef3"],[133,175,"#189ff4"],[140,175,"#189ff4"],[147,175,"#189ff4"],[154,175,"#189ff4"],[161,175,"#189ff4"],[168,175,"#189ff4"],[175,175,"#189ff4"],[182,175,"#189ff4"],[189,175,"#189ff4"],[196,175,"#189ff4"],[203,175,"#189ff4"],[210,175,"#169df3"],[217,175,"#1088d5"],[224,175,"#1088d6"],[231,175,"#1088d6"],[238,175,"#1088d6"],[245,175,"#1088d6"],[252,175,"#1088d6"],[259,175,"#1088d6"],[266,175,"#1088d5"],[273,175,"#0d93e8"],[280,175,"#0d93e8"],[287,175,"#0d93e8"],[294,175,"#0d93e8"],[301,175,"#0d93e8"],[308,175,"#0d93e8"],[315,175,"#0d93e8"],[322,175,"#0d93e8"],[329,175,"#0d93e8"],[336,175,"#0d93e8"],[343,175,"#0d93e8"],[350,175,"#0d93e8"],[357,175,"#0d93e8"],[364,175,"#0d93e8"],[371,175,"#0d93e8"],[378,175,"#0d93e8"],[385,175,"#1087d5"],[392,175,"#1088d6"],[399,175,"#1088d6"],[406,175,"#1088d6"],[413,175,"#1088d6"],[420,175,"#0e94ea"],[427,175,"#189ff4"],[434,175,"#189ff4"],[441,175,"#189ff4"],[448,175,"#189ff4"],[455,175,"#189ff4"],[462,175,"#189ff4"],[469,175,"#189ff4"],[476,175,"#189ff4"],[483,175,"#189ff4"],[490,175,"#189ff4"],[497,175,"#189ff4"],[28,182,"#0e9bf4"],[35,182,"#0d93e8"],[42,182,"#0d93e8"],[49,182,"#0d93e8"],[56,182,"#0d93e8"],[63,182,"#0d93e8"],[70,182,"#0d93e8"],[77,182,"#0d92e7"],[84,182,"#1088d6"],[91,182,"#1088d6"],[98,182,"#1088d6"],[105,182,"#1088d6"],[112,182,"#1088d6"],[119,182,"#1088d6"],[126,182,"#1088d6"],[133,182,"#1088d6"],[140,182,"#1088d6"],[147,182,"#1088d6"],[154,182,"#0f8ad9"],[161,182,"#0f8bdb"],[168,182,"#0f8bdb"],[175,182,"#0f8bdb"],[182,182,"#1087d5"],[189,182,"#1088d6"],[196,182,"#1088d6"],[203,182,"#1088d6"],[210,182,"#1088d6"],[217,182,"#1088d6"],[224,182,"#1088d6"],[231,182,"#1088d6"],[238,182,"#1088d6"],[245,182,"#1088d6"],[252,182,"#1088d6"],[259,182,"#0d93e8"],[266,182,"#0d93e8"],[273,182,"#0d93e8"],[280,182,"#0d93e8"],[287,182,"#0d93e8"],[294,182,"#0d93e8"],[301,182,"#0d93e8"],[308,182,"#0d93e8"],[315,182,"#0d93e8"],[322,182,"#0d93e8"],[329,182,"#0d93e8"],[336,182,"#0d93e8"],[343,182,"#0d93e8"],[350,182,"#0d93e8"],[357,182,"#0d93e8"],[364,182,"#0d93e8"],[371,182,"#0d93e8"],[378,182,"#1087d5"],[385,182,"#1088d6"],[392,182,"#1088d6"],[399,182,"#1088d6"],[406,182,"#1088d6"],[413,182,"#1197ec"],[420,182,"#189ff4"],[427,182,"#189ff4"],[434,182,"#189ff4"],[441,182,"#189ff4"],[448,182,"#189ff4"],[455,182,"#189ff4"],[462,182,"#189ff4"],[469,182,"#189ff4"],[476,182,"#189ff4"],[483,182,"#189ff4"],[490,182,"#189ff4"],[497,182,"#189ff4"],[504,182,"#0f92e6"],[28,189,"#0d94e9"],[35,189,"#0d93e8"],[42,189,"#0d93e8"],[49,189,"#0d93e8"],[56,189,"#0d93e8"],[63,189,"#0d93e8"],[70,189,"#0d93e8"],[77,189,"#0d93e8"],[84,189,"#0d93e8"],[91,189,"#0d94e9"],[98,189,"#1088d6"],[105,189,"#1088d6"],[112,189,"#1088d6"],[119,189,"#1088d6"],[126,189,"#1088d6"],[133,189,"#1088d6"],[140,189,"#1088d6"],[147,189,"#1088d6"],[154,189,"#1088d6"],[161,189,"#1088d6"],[168,189,"#1088d6"],[175,189,"#1088d6"],[182,189,"#1088d6"],[189,189,"#1088d6"],[196,189,"#1088d6"],[203,189,"#1088d6"],[210,189,"#1088d6"],[217,189,"#1088d6"],[224,189,"#1088d6"],[231,189,"#1088d6"],[238,189,"#1087d5"],[245,189,"#0d93e8"],[252,189,"#0d93e8"],[259,189,"#0d93e8"],[266,189,"#0d93e8"],[273,189,"#0d93e8"],[280,189,"#0d93e8"],[287,189,"#0d93e8"],[294,189,"#0d93e8"],[301,189,"#0d93e8"],[308,189,"#0d93e8"],[315,189,"#0d93e8"],[322,189,"#0d93e8"],[329,189,"#0d93e8"],[336,189,"#0d93e8"],[343,189,"#0d93e8"],[350,189,"#0d93e8"],[357,189,"#0d93e8"],[364,189,"#0d93e8"],[371,189,"#0f8cdc"],[378,189,"#1088d6"],[385,189,"#1088d6"],[392,189,"#1088d6"],[399,189,"#1088d6"],[406,189,"#139aef"],[413,189,"#189ff4"],[420,189,"#189ff4"],[427,189,"#189ff4"],[434,189,"#189ff4"],[441,189,"#189ff4"],[448,189,"#189ff4"],[455,189,"#189ff4"],[462,189,"#189ff4"],[469,189,"#189ff4"],[476,189,"#189ff4"],[483,189,"#189ff4"],[490,189,"#189ff4"],[497,189,"#189ff4"],[504,189,"#199ff4"],[28,196,"#0d93e8"],[35,196,"#0d93e8"],[42,196,"#0d93e8"],[49,196,"#0d93e8"],[56,196,"#0d93e8"],[63,196,"#0d93e8"],[70,196,"#0d93e8"],[77,196,"#0d93e8"],[84,196,"#0d93e8"],[91,196,"#0d93e8"],[98,196,"#0d93e8"],[105,196,"#0d93e8"],[112,196,"#0e8fe1"],[119,196,"#1088d6"],[126,196,"#1088d6"],[133,196,"#1088d6"],[140,196,"#1088d6"],[147,196,"#1088d6"],[154,196,"#1088d6"],[161,196,"#1088d6"],[168,196,"#1088d6"],[175,196,"#1088d6"],[182,196,"#1088d6"],[189,196,"#1088d6"],[196,196,"#1088d6"],[203,196,"#1088d6"],[210,196,"#1088d6"],[217,196,"#1087d5"],[224,196,"#0d92e7"],[231,196,"#0d93e8"],[238,196,"#0d93e8"],[245,196,"#0d93e8"],[252,196,"#0d93e8"],[259,196,"#0d93e8"],[266,196,"#0d93e8"],[273,196,"#0d93e8"],[280,196,"#0d93e8"],[287,196,"#0d93e8"],[294,196,"#0d93e8"],[301,196,"#0d93e8"],[308,196,"#0d93e8"],[315,196,"#0d93e8"],[322,196,"#0d93e8"],[329,196,"#0d93e8"],[336,196,"#0d93e8"],[343,196,"#0d93e8"],[350,196,"#0d93e8"],[357,196,"#0d93e8"],[364,196,"#0d93e8"],[371,196,"#1088d6"],[378,196,"#1088d6"],[385,196,"#1088d6"],[392,196,"#1088d6"],[399,196,"#179ff4"],[406,196,"#189ff4"],[413,196,"#189ff4"],[420,196,"#189ff4"],[427,196,"#189ff4"],[434,196,"#189ff4"],[441,196,"#189ff4"],[448,196,"#189ff4"],[455,196,"#189ff4"],[462,196,"#189ff4"],[469,196,"#189ff4"],[476,196,"#189ff4"],[483,196,"#189ff4"],[490,196,"#189ff4"],[497,196,"#189ff4"],[504,196,"#189ff4"],[21,203,"#0e8fe0"],[28,203,"#0d93e8"],[35,203,"#0d93e8"],[42,203,"#0d93e8"],[49,203,"#0d93e8"],[56,203,"#0d93e8"],[63,203,"#0d93e8"],[70,203,"#0d93e8"],[77,203,"#0d93e8"],[84,203,"#0d93e8"],[91,203,"#0d93e8"],[98,203,"#0d93e8"],[105,203,"#0d93e8"],[112,203,"#0d93e8"],[119,203,"#0d93e8"],[126,203,"#0d93e8"],[133,203,"#0d94e9"],[140,203,"#0d94e9"],[147,203,"#0f8ddf"],[154,203,"#0f8ddf"],[161,203,"#0f8ddf"],[168,203,"#0f8ddf"],[175,203,"#0f8ddf"],[182,203,"#0f8ddf"],[189,203,"#0e8ee1"],[196,203,"#0d94e9"],[203,203,"#0d93e8"],[210,203,"#0d93e8"],[217,203,"#0d93e8"],[224,203,"#0d93e8"],[231,203,"#0d93e8"],[238,203,"#0d93e8"],[245,203,"#0d93e8"],[252,203,"#0d93e8"],[259,203,"#0d93e8"],[266,203,"#0d93e8"],[273,203,"#0d93e8"],[280,203,"#0d93e8"],[287,203,"#0d93e8"],[294,203,"#0d93e8"],[301,203,"#0d93e8"],[308,203,"#0d93e8"],[315,203,"#0d93e8"],[322,203,"#0d93e8"],[329,203,"#0d93e8"],[336,203,"#0d93e8"],[343,203,"#0d93e8"],[350,203,"#0d93e8"],[357,203,"#0d93e8"],[364,203,"#1088d6"],[371,203,"#1088d6"],[378,203,"#1088d6"],[385,203,"#1088d6"],[392,203,"#139aef"],[399,203,"#189ff4"],[406,203,"#189ff4"],[413,203,"#189ff4"],[420,203,"#189ff4"],[427,203,"#189ff4"],[434,203,"#189ff4"],[441,203,"#189ff4"],[448,203,"#189ff4"],[455,203,"#189ff4"],[462,203,"#189ff4"],[469,203,"#189ff4"],[476,203,"#189ff4"],[483,203,"#189ff4"],[490,203,"#189ff4"],[497,203,"#189ff4"],[504,203,"#189ff4"],[511,203,"#0e94e9"],[21,210,"#1086d3"],[28,210,"#0d93e8"],[35,210,"#0d93e8"],[42,210,"#0d93e8"],[49,210,"#0d93e8"],[56,210,"#0d93e8"],[63,210,"#0d93e8"],[70,210,"#0d93e8"],[77,210,"#0d93e8"],[84,210,"#0d93e8"],[91,210,"#0d93e8"],[98,210,"#0d93e8"],[105,210,"#0d93e8"],[112,210,"#0d93e8"],[119,210,"#0d93e8"],[126,210,"#0d93e8"],[133,210,"#0d93e8"],[140,210,"#0d93e8"],[147,210,"#0d93e8"],[154,210,"#0d93e8"],[161,210,"#0d93e8"],[168,210,"#0d93e8"],[175,210,"#0d93e8"],[182,210,"#0d93e8"],[189,210,"#0d93e8"],[196,210,"#0d93e8"],[203,210,"#0d93e8"],[210,210,"#0d93e8"],[217,210,"#0d93e8"],[224,210,"#0d93e8"],[231,210,"#0d93e8"],[238,210,"#0d93e8"],[245,210,"#0d93e8"],[252,210,"#0d93e8"],[259,210,"#0d93e8"],[266,210,"#0d93e8"],[273,210,"#0d93e8"],[280,210,"#0d93e8"],[287,210,"#0d93e8"],[294,210,"#0d93e8"],[301,210,"#0d93e8"],[308,210,"#0d93e8"],[315,210,"#0d93e8"],[322,210,"#0d93e8"],[329,210,"#0d93e8"],[336,210,"#0d93e8"],[343,210,"#0d93e8"],[350,210,"#0d93e8"],[357,210,"#1088d6"],[364,210,"#1088d6"],[371,210,"#1088d6"],[378,210,"#1088d6"],[385,210,"#0d91e6"],[392,210,"#189ff4"],[399,210,"#189ff4"],[406,210,"#189ff4"],[413,210,"#189ff4"],[420,210,"#189ff4"],[427,210,"#189ff4"],[434,210,"#189ff4"],[441,210,"#189ff4"],[448,210,"#189ff4"],[455,210,"#189ff4"],[462,210,"#189ff4"],[469,210,"#189ff4"],[476,210,"#189ff4"],[483,210,"#189ff4"],[490,210,"#189ff4"],[497,210,"#189ff4"],[504,210,"#189ff4"],[511,210,"#189ff4"],[21,217,"#0d93e8"],[28,217,"#0d93e8"],[35,217,"#0d93e8"],[42,217,"#0d93e8"],[49,217,"#0d93e8"],[56,217,"#0d93e8"],[63,217,"#0d93e8"],[70,217,"#0d93e8"],[77,217,"#0d93e8"],[84,217,"#0d93e8"],[91,217,"#0d93e8"],[98,217,"#0d93e8"],[105,217,"#0d93e8"],[112,217,"#0d93e8"],[119,217,"#0d93e8"],[126,217,"#0d93e8"],[133,217,"#0d93e8"],[140,217,"#0d93e8"],[147,217,"#0d93e8"],[154,217,"#0d93e8"],[161,217,"#0d93e8"],[168,217,"#0d93e8"],[175,217,"#0d93e8"],[182,217,"#0d93e8"],[189,217,"#0d93e8"],[196,217,"#0d93e8"],[203,217,"#0d93e8"],[210,217,"#0d93e8"],[217,217,"#0d93e8"],[224,217,"#0d93e8"],[231,217,"#0d93e8"],[238,217,"#0d93e8"],[245,217,"#0d93e8"],[252,217,"#0d93e8"],[259,217,"#0d93e8"],[266,217,"#0d93e8"],[273,217,"#0d93e8"],[280,217,"#0d93e8"],[287,217,"#0d93e8"],[294,217,"#0d93e8"],[301,217,"#0d93e8"],[308,217,"#0d93e8"],[315,217,"#0d93e8"],[322,217,"#0d93e8"],[329,217,"#0d93e8"],[336,217,"#0d93e8"],[343,217,"#0d93e8"],[350,217,"#0d93e8"],[357,217,"#1088d6"],[364,217,"#1088d6"],[371,217,"#1088d6"],[378,217,"#1088d5"],[385,217,"#189ff4"],[392,217,"#189ff4"],[399,217,"#189ff4"],[406,217,"#189ff4"],[413,217,"#189ff4"],[420,217,"#189ff4"],[427,217,"#189ff4"],[434,217,"#189ff4"],[441,217,"#189ff4"],[448,217,"#189ff4"],[455,217,"#189ff4"],[462,217,"#189ff4"],[469,217,"#189ff4"],[476,217,"#189ff4"],[483,217,"#189ff4"],[490,217,"#189ff4"],[497,217,"#189ff4"],[504,217,"#189ff4"],[511,217,"#189ff4"],[21,224,"#0d93e8"],[28,224,"#0d93e8"],[35,224,"#0d93e8"],[42,224,"#0d93e8"],[49,224,"#0d93e8"],[56,224,"#0d93e8"],[63,224,"#0d93e8"],[70,224,"#0d93e8"],[77,224,"#0d93e8"],[84,224,"#0d93e8"],[91,224,"#0d93e8"],[98,224,"#0d93e8"],[105,224,"#0d93e8"],[112,224,"#0d93e8"],[119,224,"#0d93e8"],[126,224,"#0d93e8"],[133,224,"#0d93e8"],[140,224,"#0d93e8"],[147,224,"#0d93e8"],[154,224,"#0d93e8"],[161,224,"#0d93e8"],[168,224,"#0d93e8"],[175,224,"#0d93e8"],[182,224,"#0d93e8"],[189,224,"#0d93e8"],[196,224,"#0d93e8"],[203,224,"#0d93e8"],[210,224,"#0d93e8"],[217,224,"#0d93e8"],[224,224,"#0d93e8"],[231,224,"#0d93e8"],[238,224,"#0d93e8"],[245,224,"#0d93e8"],[252,224,"#0d93e8"],[259,224,"#0d93e8"],[266,224,"#0d93e8"],[273,224,"#0d93e8"],[280,224,"#0d93e8"],[287,224,"#0d93e8"],[294,224,"#0d93e8"],[301,224,"#0d93e8"],[308,224,"#0d93e8"],[315,224,"#0d93e8"],[322,224,"#0d93e8"],[329,224,"#0d93e8"],[336,224,"#0d93e8"],[343,224,"#0d93e8"],[350,224,"#1088d6"],[357,224,"#1088d6"],[364,224,"#1088d6"],[371,224,"#1088d6"],[378,224,"#189ff4"],[385,224,"#189ff4"],[392,224,"#189ff4"],[399,224,"#189ff4"],[406,224,"#189ff4"],[413,224,"#189ff4"],[420,224,"#189ff4"],[427,224,"#189ff4"],[434,224,"#189ff4"],[441,224,"#189ff4"],[448,224,"#189ff4"],[455,224,"#189ff4"],[462,224,"#189ff4"],[469,224,"#189ff4"],[476,224,"#189ff4"],[483,224,"#189ff4"],[490,224,"#189ff4"],[497,224,"#189ff4"],[504,224,"#189ff4"],[511,224,"#189ff4"],[21,231,"#0d93e8"],[28,231,"#0d93e8"],[35,231,"#0d93e8"],[42,231,"#0d93e8"],[49,231,"#0d93e8"],[56,231,"#0d93e8"],[63,231,"#0d93e8"],[70,231,"#0d93e8"],[77,231,"#0d93e8"],[84,231,"#0d93e8"],[91,231,"#0d93e8"],[98,231,"#0d93e8"],[105,231,"#0d93e8"],[112,231,"#0d93e8"],[119,231,"#0d93e8"],[126,231,"#0d93e8"],[133,231,"#0d93e8"],[140,231,"#0d93e8"],[147,231,"#0d93e8"],[154,231,"#0d93e8"],[161,231,"#0d93e8"],[168,231,"#0d93e8"],[175,231,"#0d93e8"],[182,231,"#0d93e8"],[189,231,"#0d93e8"],[196,231,"#0d93e8"],[203,231,"#0d93e8"],[210,231,"#0d93e8"],[217,231,"#0d93e8"],[224,231,"#0d93e8"],[231,231,"#0d93e8"],[238,231,"#0d93e8"],[245,231,"#0d93e8"],[252,231,"#0d93e8"],[259,231,"#0d93e8"],[266,231,"#0d93e8"],[273,231,"#0d93e8"],[280,231,"#0d93e8"],[287,231,"#0d93e8"],[294,231,"#0d93e8"],[301,231,"#0d93e8"],[308,231,"#0d93e8"],[315,231,"#0d93e8"],[322,231,"#0d93e8"],[329,231,"#0d93e8"],[336,231,"#0d93e8"],[343,231,"#0d93e8"],[350,231,"#1088d6"],[357,231,"#1088d6"],[364,231,"#1088d6"],[371,231,"#0f8dde"],[378,231,"#189ff4"],[385,231,"#189ff4"],[392,231,"#189ff4"],[399,231,"#189ff4"],[406,231,"#189ff4"],[413,231,"#189ff4"],[420,231,"#189ff4"],[427,231,"#189ff4"],[434,231,"#189ff4"],[441,231,"#189ff4"],[448,231,"#189ff4"],[455,231,"#189ff4"],[462,231,"#189ff4"],[469,231,"#189ff4"],[476,231,"#189ff4"],[483,231,"#189ff4"],[490,231,"#189ff4"],[497,231,"#189ff4"],[504,231,"#189ff4"],[511,231,"#189ff4"],[21,238,"#0d93e8"],[28,238,"#0d93e8"],[35,238,"#0d93e8"],[42,238,"#0d93e8"],[49,238,"#0d93e8"],[56,238,"#0d93e8"],[63,238,"#0d93e8"],[70,238,"#0d93e8"],[77,238,"#0d93e8"],[84,238,"#0d93e8"],[91,238,"#0d93e8"],[98,238,"#0d93e8"],[105,238,"#0d93e8"],[112,238,"#0d93e8"],[119,238,"#0d93e8"],[126,238,"#0d93e8"],[133,238,"#0d93e8"],[140,238,"#0d93e8"],[147,238,"#0d93e8"],[154,238,"#0d93e8"],[161,238,"#0d93e8"],[168,238,"#0d93e8"],[175,238,"#0d93e8"],[182,238,"#0d93e8"],[189,238,"#0d93e8"],[196,238,"#0d93e8"],[203,238,"#0d93e8"],[210,238,"#0d93e8"],[217,238,"#0d93e8"],[224,238,"#0d93e8"],[231,238,"#0d93e8"],[238,238,"#0d93e8"],[245,238,"#0d93e8"],[252,238,"#0d93e8"],[259,238,"#0d93e8"],[266,238,"#0d93e8"],[273,238,"#0d93e8"],[280,238,"#0d93e8"],[287,238,"#0d93e8"],[294,238,"#0d93e8"],[301,238,"#0d93e8"],[308,238,"#0d93e8"],[315,238,"#0d93e8"],[322,238,"#0d93e8"],[329,238,"#0d93e8"],[336,238,"#0d93e8"],[343,238,"#0f8cde"],[350,238,"#1088d6"],[357,238,"#1088d6"],[364,238,"#1088d6"],[371,238,"#189ff4"],[378,238,"#189ff4"],[385,238,"#189ff4"],[392,238,"#189ff4"],[399,238,"#189ff4"],[406,238,"#189ff4"],[413,238,"#189ff4"],[420,238,"#189ff4"],[427,238,"#189ff4"],[434,238,"#189ff4"],[441,238,"#189ff4"],[448,238,"#189ff4"],[455,238,"#189ff4"],[462,238,"#189ff4"],[469,238,"#189ff4"],[476,238,"#189ff4"],[483,238,"#189ff4"],[490,238,"#189ff4"],[497,238,"#189ff4"],[504,238,"#189ff4"],[511,238,"#189ff4"],[14,245,"#1198ed"],[21,245,"#0d93e8"],[28,245,"#0d93e8"],[35,245,"#0d93e8"],[42,245,"#0d93e8"],[49,245,"#0d93e8"],[56,245,"#0d93e8"],[63,245,"#0d93e8"],[70,245,"#0d93e8"],[77,245,"#0d93e8"],[84,245,"#0d93e8"],[91,245,"#0d93e8"],[98,245,"#0d93e8"],[105,245,"#0d93e8"],[112,245,"#0d93e8"],[119,245,"#0d93e8"],[126,245,"#0d93e8"],[133,245,"#0d93e8"],[140,245,"#0d93e8"],[147,245,"#0d93e8"],[154,245,"#0d93e8"],[161,245,"#0d93e8"],[168,245,"#0d93e8"],[175,245,"#0d93e8"],[182,245,"#0d93e8"],[189,245,"#0d93e8"],[196,245,"#0d93e8"],[203,245,"#0d93e8"],[210,245,"#0d93e8"],[217,245,"#0d93e8"],[224,245,"#0d93e8"],[231,245,"#0d93e8"],[238,245,"#0d93e8"],[245,245,"#0d93e8"],[252,245,"#0d93e8"],[259,245,"#0d93e8"],[266,245,"#0d93e8"],[273,245,"#0d93e8"],[280,245,"#0d93e8"],[287,245,"#0d93e8"],[294,245,"#0d93e8"],[301,245,"#0d93e8"],[308,245,"#0d93e8"],[315,245,"#0d93e8"],[322,245,"#0d93e8"],[329,245,"#0d93e8"],[336,245,"#0d93e8"],[343,245,"#1088d6"],[350,245,"#1088d6"],[357,245,"#1088d6"],[364,245,"#0e8fe1"],[371,245,"#189ff4"],[378,245,"#189ff4"],[385,245,"#189ff4"],[392,245,"#189ff4"],[399,245,"#189ff4"],[406,245,"#189ff4"],[413,245,"#189ff4"],[420,245,"#189ff4"],[427,245,"#189ff4"],[434,245,"#189ff4"],[441,245,"#189ff4"],[448,245,"#189ff4"],[455,245,"#189ff4"],[462,245,"#189ff4"],[469,245,"#189ff4"],[476,245,"#189ff4"],[483,245,"#189ff4"],[490,245,"#189ff4"],[497,245,"#189ff4"],[504,245,"#189ff4"],[511,245,"#189ff4"],[14,252,"#0e95ea"],[21,252,"#0d93e8"],[28,252,"#0d93e8"],[35,252,"#0d93e8"],[42,252,"#0d93e8"],[49,252,"#0d93e8"],[56,252,"#0d93e8"],[63,252,"#0d93e8"],[70,252,"#0d93e8"],[77,252,"#0d93e8"],[84,252,"#0d93e8"],[91,252,"#0d93e8"],[98,252,"#0d93e8"],[105,252,"#0d93e8"],[112,252,"#0d93e8"],[119,252,"#0d93e8"],[126,252,"#0d93e8"],[133,252,"#0d93e8"],[140,252,"#0d93e8"],[147,252,"#0d93e8"],[154,252,"#0d93e8"],[161,252,"#0d93e8"],[168,252,"#0d93e8"],[175,252,"#0d93e8"],[182,252,"#0d93e8"],[189,252,"#0d93e8"],[196,252,"#0d93e8"],[203,252,"#0d93e8"],[210,252,"#0d93e8"],[217,252,"#0d93e8"],[224,252,"#0d93e8"],[231,252,"#0d93e8"],[238,252,"#0d93e8"],[245,252,"#0d93e8"],[252,252,"#0d93e8"],[259,252,"#0d93e8"],[266,252,"#0d93e8"],[273,252,"#0d93e8"],[280,252,"#0d93e8"],[287,252,"#0d93e8"],[294,252,"#0d93e8"],[301,252,"#0d93e8"],[308,252,"#0d93e8"],[315,252,"#0d93e8"],[322,252,"#0d93e8"],[329,252,"#0d93e8"],[336,252,"#0d93e9"],[343,252,"#1088d6"],[350,252,"#1088d6"],[357,252,"#1088d6"],[364,252,"#169df2"],[371,252,"#189ff4"],[378,252,"#189ff4"],[385,252,"#189ff4"],[392,252,"#189ff4"],[399,252,"#189ff4"],[406,252,"#189ff4"],[413,252,"#189ff4"],[420,252,"#189ff4"],[427,252,"#189ff4"],[434,252,"#189ff4"],[441,252,"#189ff4"],[448,252,"#189ff4"],[455,252,"#189ff4"],[462,252,"#189ff4"],[469,252,"#189ff4"],[476,252,"#189ff4"],[483,252,"#189ff4"],[490,252,"#189ff4"],[497,252,"#189ff4"],[504,252,"#189ff4"],[511,252,"#189ff4"],[518,252,"#129af2"],[14,259,"#0f89d8"],[21,259,"#0d93e8"],[28,259,"#0d93e8"],[35,259,"#0d93e8"],[42,259,"#0d93e8"],[49,259,"#0d93e8"],[56,259,"#0d93e8"],[63,259,"#0d93e8"],[70,259,"#0d93e8"],[77,259,"#0d93e8"],[84,259,"#0d93e8"],[91,259,"#0d93e8"],[98,259,"#0d93e8"],[105,259,"#0d93e8"],[112,259,"#0d93e8"],[119,259,"#0d93e8"],[126,259,"#0d93e8"],[133,259,"#0d93e8"],[140,259,"#0d93e8"],[147,259,"#0d93e8"],[154,259,"#0d93e8"],[161,259,"#0d93e8"],[168,259,"#0d93e8"],[175,259,"#0d93e8"],[182,259,"#0d93e8"],[189,259,"#0d93e8"],[196,259,"#0d93e8"],[203,259,"#0d93e8"],[210,259,"#0d93e8"],[217,259,"#0d93e8"],[224,259,"#0d93e8"],[231,259,"#0d93e8"],[238,259,"#0d93e8"],[245,259,"#0d93e8"],[252,259,"#0d93e8"],[259,259,"#0d93e8"],[266,259,"#0d93e8"],[273,259,"#0d93e8"],[280,259,"#0d93e8"],[287,259,"#0d93e8"],[294,259,"#0d93e8"],[301,259,"#0d93e8"],[308,259,"#0d93e8"],[315,259,"#0d93e8"],[322,259,"#0d93e8"],[329,259,"#0d93e8"],[336,259,"#0d94e9"],[343,259,"#1088d6"],[350,259,"#1088d6"],[357,259,"#1088d6"],[364,259,"#189ff4"],[371,259,"#189ff4"],[378,259,"#189ff4"],[385,259,"#189ff4"],[392,259,"#189ff4"],[399,259,"#189ff4"],[406,259,"#189ff4"],[413,259,"#189ff4"],[420,259,"#189ff4"],[427,259,"#189ff4"],[434,259,"#189ff4"],[441,259,"#189ff4"],[448,259,"#189ff4"],[455,259,"#189ff4"],[462,259,"#189ff4"],[469,259,"#189ff4"],[476,259,"#189ff4"],[483,259,"#189ff4"],[490,259,"#189ff4"],[497,259,"#189ff4"],[504,259,"#189ff4"],[511,259,"#189ff4"],[518,259,"#129cf3"],[14,266,"#1089d8"],[21,266,"#0d93e8"],[28,266,"#0d93e8"],[35,266,"#0d93e8"],[42,266,"#0d93e8"],[49,266,"#0d93e8"],[56,266,"#0d93e8"],[63,266,"#0d93e8"],[70,266,"#0d93e8"],[77,266,"#0d93e8"],[84,266,"#0d93e8"],[91,266,"#0d93e8"],[98,266,"#0d93e8"],[105,266,"#0d93e8"],[112,266,"#0d93e8"],[119,266,"#0d93e8"],[126,266,"#0d93e8"],[133,266,"#0d93e8"],[140,266,"#0d93e8"],[147,266,"#0d93e8"],[154,266,"#0d93e8"],[161,266,"#0d93e8"],[168,266,"#0d93e8"],[175,266,"#0d93e8"],[182,266,"#0d93e8"],[189,266,"#0d93e8"],[196,266,"#0d93e8"],[203,266,"#0d93e8"],[210,266,"#0d93e8"],[217,266,"#0d93e8"],[224,266,"#0d93e8"],[231,266,"#0d93e8"],[238,266,"#0d93e8"],[245,266,"#0d93e8"],[252,266,"#0d93e8"],[259,266,"#0d93e8"],[266,266,"#0d93e8"],[273,266,"#0d93e8"],[280,266,"#0d93e8"],[287,266,"#0d93e8"],[294,266,"#0d93e8"],[301,266,"#0d93e8"],[308,266,"#0d93e8"],[315,266,"#0d93e8"],[322,266,"#0d93e8"],[329,266,"#0d93e8"],[336,266,"#1088d6"],[343,266,"#1088d6"],[350,266,"#1088d6"],[357,266,"#0f8bdc"],[364,266,"#189ff4"],[371,266,"#189ff4"],[378,266,"#189ff4"],[385,266,"#189ff4"],[392,266,"#189ff4"],[399,266,"#189ff4"],[406,266,"#189ff4"],[413,266,"#189ff4"],[420,266,"#189ff4"],[427,266,"#189ff4"],[434,266,"#189ff4"],[441,266,"#189ff4"],[448,266,"#189ff4"],[455,266,"#189ff4"],[462,266,"#189ff4"],[469,266,"#189ff4"],[476,266,"#189ff4"],[483,266,"#189ff4"],[490,266,"#189ff4"],[497,266,"#189ff4"],[504,266,"#189ff4"],[511,266,"#189ff4"],[518,266,"#15a0f9"],[14,273,"#0f89d8"],[21,273,"#0d93e8"],[28,273,"#0d93e8"],[35,273,"#0d93e8"],[42,273,"#0d93e8"],[49,273,"#0d93e8"],[56,273,"#0d93e8"],[63,273,"#0d93e8"],[70,273,"#0d93e8"],[77,273,"#0d93e8"],[84,273,"#0d93e8"],[91,273,"#0d93e8"],[98,273,"#0d93e8"],[105,273,"#0d93e8"],[112,273,"#0d93e8"],[119,273,"#0d93e8"],[126,273,"#0d93e8"],[133,273,"#0d93e8"],[140,273,"#0d93e8"],[147,273,"#0d93e8"],[154,273,"#0d93e8"],[161,273,"#0d93e8"],[168,273,"#0d93e8"],[175,273,"#0d93e8"],[182,273,"#0d93e8"],[189,273,"#0d93e8"],[196,273,"#0d93e8"],[203,273,"#0d93e8"],[210,273,"#0d93e8"],[217,273,"#0d93e8"],[224,273,"#0d93e8"],[231,273,"#0d93e8"],[238,273,"#0d93e8"],[245,273,"#0d93e8"],[252,273,"#0d93e8"],[259,273,"#0d93e8"],[266,273,"#0d93e8"],[273,273,"#0d93e8"],[280,273,"#0d93e8"],[287,273,"#0d93e8"],[294,273,"#0d93e8"],[301,273,"#0d93e8"],[308,273,"#0d93e8"],[315,273,"#0d93e8"],[322,273,"#0d93e8"],[329,273,"#0d93e8"],[336,273,"#1088d6"],[343,273,"#1088d6"],[350,273,"#1088d6"],[357,273,"#0f96eb"],[364,273,"#189ff4"],[371,273,"#189ff4"],[378,273,"#189ff4"],[385,273,"#189ff4"],[392,273,"#189ff4"],[399,273,"#189ff4"],[406,273,"#189ff4"],[413,273,"#189ff4"],[420,273,"#189ff4"],[427,273,"#189ff4"],[434,273,"#189ff4"],[441,273,"#189ff4"],[448,273,"#189ff4"],[455,273,"#189ff4"],[462,273,"#189ff4"],[469,273,"#189ff4"],[476,273,"#189ff4"],[483,273,"#189ff4"],[490,273,"#189ff4"],[497,273,"#189ff4"],[504,273,"#189ff4"],[511,273,"#189ff4"],[518,273,"#19a5fe"],[14,280,"#1198ed"],[21,280,"#0d93e8"],[28,280,"#0d93e8"],[35,280,"#0d93e8"],[42,280,"#0d94e9"],[49,280,"#0d94e9"],[56,280,"#1087d5"],[63,280,"#1088d6"],[70,280,"#1088d6"],[77,280,"#1088d6"],[84,280,"#1088d6"],[91,280,"#1088d6"],[98,280,"#1088d6"],[105,280,"#1088d6"],[112,280,"#1088d6"],[119,280,"#0f8ad9"],[126,280,"#0d94e9"],[133,280,"#0d93e8"],[140,280,"#0d93e8"],[147,280,"#0d93e8"],[154,280,"#0d93e8"],[161,280,"#0d93e8"],[168,280,"#0d93e8"],[175,280,"#0d93e8"],[182,280,"#0d93e8"],[189,280,"#0d93e8"],[196,280,"#0d93e8"],[203,280,"#0d93e8"],[210,280,"#0d93e8"],[217,280,"#0d93e8"],[224,280,"#0d93e8"],[231,280,"#0d93e8"],[238,280,"#0d93e8"],[245,280,"#0d93e8"],[252,280,"#0d93e8"],[259,280,"#0d93e8"],[266,280,"#0d93e8"],[273,280,"#0d93e8"],[280,280,"#0d93e8"],[287,280,"#0d93e8"],[294,280,"#0d93e8"],[301,280,"#0d93e8"],[308,280,"#0d93e8"],[315,280,"#0d93e8"],[322,280,"#0d93e8"],[329,280,"#0d93e8"],[336,280,"#1088d6"],[343,280,"#1088d6"],[350,280,"#1088d6"],[357,280,"#19a0f5"],[364,280,"#189ff4"],[371,280,"#189ff4"],[378,280,"#189ff4"],[385,280,"#189ff4"],[392,280,"#189ff4"],[399,280,"#189ff4"],[406,280,"#189ff4"],[413,280,"#189ff4"],[420,280,"#189ff4"],[427,280,"#189ff4"],[434,280,"#189ff4"],[441,280,"#189ff4"],[448,280,"#189ff4"],[455,280,"#189ff4"],[462,280,"#189ff4"],[469,280,"#189ff4"],[476,280,"#189ff4"],[483,280,"#189ff4"],[490,280,"#189ff4"],[497,280,"#189ff4"],[504,280,"#189ff4"],[511,280,"#189ff4"],[21,287,"#0d94e9"],[28,287,"#1088d6"],[35,287,"#1088d6"],[42,287,"#1088d6"],[49,287,"#1088d6"],[56,287,"#1088d6"],[63,287,"#1088d6"],[70,287,"#1088d6"],[77,287,"#1088d6"],[84,287,"#1088d6"],[91,287,"#1088d6"],[98,287,"#1088d6"],[105,287,"#1088d6"],[112,287,"#1088d6"],[119,287,"#1088d6"],[126,287,"#1088d6"],[133,287,"#1088d6"],[140,287,"#1088d6"],[147,287,"#0e8ee1"],[154,287,"#0d93e8"],[161,287,"#0d93e8"],[168,287,"#0d93e8"],[175,287,"#0d93e8"],[182,287,"#0d93e8"],[189,287,"#0d93e8"],[196,287,"#0d93e8"],[203,287,"#0d93e8"],[210,287,"#0d93e8"],[217,287,"#0d93e8"],[224,287,"#0d93e8"],[231,287,"#0d93e8"],[238,287,"#0d93e8"],[245,287,"#0d93e8"],[252,287,"#0d93e8"],[259,287,"#0d93e8"],[266,287,"#0d93e8"],[273,287,"#0d93e8"],[280,287,"#0d93e8"],[287,287,"#0d93e8"],[294,287,"#0d93e8"],[301,287,"#0d93e8"],[308,287,"#0d93e8"],[315,287,"#0d93e8"],[322,287,"#0d93e8"],[329,287,"#0d93e8"],[336,287,"#1088d6"],[343,287,"#1088d6"],[350,287,"#1088d6"],[357,287,"#189ff4"],[364,287,"#189ff4"],[371,287,"#189ff4"],[378,287,"#189ff4"],[385,287,"#189ff4"],[392,287,"#189ff4"],[399,287,"#189ff4"],[406,287,"#189ff4"],[413,287,"#189ff4"],[420,287,"#189ff4"],[427,287,"#189ff4"],[434,287,"#189ff4"],[441,287,"#189ff4"],[448,287,"#189ff4"],[455,287,"#189ff4"],[462,287,"#189ff4"],[469,287,"#189ff4"],[476,287,"#189ff4"],[483,287,"#189ff4"],[490,287,"#189ff4"],[497,287,"#189ff4"],[504,287,"#189ff4"],[511,287,"#189ff4"],[21,294,"#1088d6"],[28,294,"#1088d6"],[35,294,"#1088d6"],[42,294,"#1088d6"],[49,294,"#1088d6"],[56,294,"#1088d6"],[63,294,"#1088d6"],[70,294,"#1088d6"],[77,294,"#1088d6"],[84,294,"#1088d6"],[91,294,"#1088d6"],[98,294,"#1088d6"],[105,294,"#1088d6"],[112,294,"#1088d6"],[119,294,"#1088d6"],[126,294,"#1088d6"],[133,294,"#1088d6"],[140,294,"#1088d6"],[147,294,"#1088d6"],[154,294,"#1088d6"],[161,294,"#1088d6"],[168,294,"#0d93e9"],[175,294,"#0d93e8"],[182,294,"#0d93e8"],[189,294,"#0d93e8"],[196,294,"#0d93e8"],[203,294,"#0d93e8"],[210,294,"#0d93e8"],[217,294,"#0d93e8"],[224,294,"#0d93e8"],[231,294,"#0d93e8"],[238,294,"#0d93e8"],[245,294,"#0d93e8"],[252,294,"#0d93e8"],[259,294,"#0d93e8"],[266,294,"#0d93e8"],[273,294,"#0d93e8"],[280,294,"#0d93e8"],[287,294,"#0d93e8"],[294,294,"#0d93e8"],[301,294,"#0d93e8"],[308,294,"#0d93e8"],[315,294,"#0d93e8"],[322,294,"#0d93e8"],[329,294,"#0d93e8"],[336,294,"#1088d6"],[343,294,"#1088d6"],[350,294,"#1088d6"],[357,294,"#189ff4"],[364,294,"#189ff4"],[371,294,"#189ff4"],[378,294,"#189ff4"],[385,294,"#189ff4"],[392,294,"#189ff4"],[399,294,"#189ff4"],[406,294,"#189ff4"],[413,294,"#189ff4"],[420,294,"#189ff4"],[427,294,"#189ff4"],[434,294,"#189ff4"],[441,294,"#189ff4"],[448,294,"#189ff4"],[455,294,"#189ff4"],[462,294,"#189ff4"],[469,294,"#189ff4"],[476,294,"#189ff4"],[483,294,"#189ff4"],[490,294,"#189ff4"],[497,294,"#189ff4"],[504,294,"#189ff4"],[511,294,"#189ff4"],[21,301,"#1088d6"],[28,301,"#1088d6"],[35,301,"#1088d6"],[42,301,"#1088d6"],[49,301,"#1088d6"],[56,301,"#1087d5"],[63,301,"#0d8ee1"],[70,301,"#0c93e8"],[77,301,"#1399ee"],[84,301,"#1399ef"],[91,301,"#1399ef"],[98,301,"#1399ef"],[105,301,"#0c93e8"],[112,301,"#0d8ee1"],[119,301,"#1087d5"],[126,301,"#1088d6"],[133,301,"#1088d6"],[140,301,"#1088d6"],[147,301,"#1088d6"],[154,301,"#1088d6"],[161,301,"#1088d6"],[168,301,"#1088d6"],[175,301,"#1088d6"],[182,301,"#0d93e8"],[189,301,"#0d93e8"],[196,301,"#0d93e8"],[203,301,"#0d93e8"],[210,301,"#0d93e8"],[217,301,"#0d93e8"],[224,301,"#0d93e8"],[231,301,"#0d93e8"],[238,301,"#0d93e8"],[245,301,"#0d93e8"],[252,301,"#0d93e8"],[259,301,"#0d93e8"],[266,301,"#0d93e8"],[273,301,"#0d93e8"],[280,301,"#0d93e8"],[287,301,"#0d93e8"],[294,301,"#0d93e8"],[301,301,"#0d93e8"],[308,301,"#0d93e8"],[315,301,"#0d93e8"],[322,301,"#0d93e8"],[329,301,"#0d93e8"],[336,301,"#1088d6"],[343,301,"#1088d6"],[350,301,"#1088d6"],[357,301,"#189ff4"],[364,301,"#189ff4"],[371,301,"#189ff4"],[378,301,"#189ff4"],[385,301,"#189ff4"],[392,301,"#189ff4"],[399,301,"#189ff4"],[406,301,"#189ff4"],[413,301,"#189ff4"],[420,301,"#189ff4"],[427,301,"#189ff4"],[434,301,"#189ff4"],[441,301,"#189ff4"],[448,301,"#189ff4"],[455,301,"#189ff4"],[462,301,"#189ff4"],[469,301,"#189ff4"],[476,301,"#189ff4"],[483,301,"#189ff4"],[490,301,"#189ff4"],[497,301,"#189ff4"],[504,301,"#189ff4"],[511,301,"#189ff4"],[21,308,"#1088d6"],[28,308,"#1087d5"],[35,308,"#0c93e9"],[42,308,"#189ff4"],[49,308,"#189ff4"],[56,308,"#189ff4"],[63,308,"#189ff4"],[70,308,"#189ff4"],[77,308,"#189ff4"],[84,308,"#189ff4"],[91,308,"#189ff4"],[98,308,"#189ff4"],[105,308,"#189ff4"],[112,308,"#189ff4"],[119,308,"#189ff4"],[126,308,"#189ff4"],[133,308,"#0e94e9"],[140,308,"#0f8bda"],[147,308,"#1088d6"],[154,308,"#1088d6"],[161,308,"#1088d6"],[168,308,"#1088d6"],[175,308,"#1088d6"],[182,308,"#1088d6"],[189,308,"#1088d6"],[196,308,"#0d93e8"],[203,308,"#0d93e8"],[210,308,"#0d93e8"],[217,308,"#0d93e8"],[224,308,"#0d93e8"],[231,308,"#0d93e8"],[238,308,"#0d93e8"],[245,308,"#0d93e8"],[252,308,"#0d93e8"],[259,308,"#0d93e8"],[266,308,"#0d93e8"],[273,308,"#0d93e8"],[280,308,"#0d93e8"],[287,308,"#0d93e8"],[294,308,"#0d93e8"],[301,308,"#0d93e8"],[308,308,"#0d93e8"],[315,308,"#0d93e8"],[322,308,"#0d93e8"],[329,308,"#0d93e8"],[336,308,"#1088d6"],[343,308,"#1088d6"],[350,308,"#1088d6"],[357,308,"#189ff4"],[364,308,"#189ff4"],[371,308,"#189ff4"],[378,308,"#189ff4"],[385,308,"#189ff4"],[392,308,"#189ff4"],[399,308,"#189ff4"],[406,308,"#189ff4"],[413,308,"#189ff4"],[420,308,"#189ff4"],[427,308,"#189ff4"],[434,308,"#189ff4"],[441,308,"#189ff4"],[448,308,"#189ff4"],[455,308,"#189ff4"],[462,308,"#189ff4"],[469,308,"#189ff4"],[476,308,"#189ff4"],[483,308,"#189ff4"],[490,308,"#189ff4"],[497,308,"#189ff4"],[504,308,"#189ff4"],[511,308,"#189ff4"],[21,315,"#0d94e9"],[28,315,"#189ff4"],[35,315,"#189ff4"],[42,315,"#189ff4"],[49,315,"#189ff4"],[56,315,"#189ff4"],[63,315,"#189ff4"],[70,315,"#189ff4"],[77,315,"#189ff4"],[84,315,"#189ff4"],[91,315,"#189ff4"],[98,315,"#189ff4"],[105,315,"#189ff4"],[112,315,"#189ff4"],[119,315,"#189ff4"],[126,315,"#189ff4"],[133,315,"#189ff4"],[140,315,"#189ff4"],[147,315,"#189ff4"],[154,315,"#0d93e8"],[161,315,"#1088d5"],[168,315,"#1088d6"],[175,315,"#1088d6"],[182,315,"#1088d6"],[189,315,"#1088d6"],[196,315,"#1088d6"],[203,315,"#0d93e8"],[210,315,"#0d93e8"],[217,315,"#0d93e8"],[224,315,"#0d93e8"],[231,315,"#0d93e8"],[238,315,"#0d93e8"],[245,315,"#0d93e8"],[252,315,"#0d93e8"],[259,315,"#0d93e8"],[266,315,"#0d93e8"],[273,315,"#0d93e8"],[280,315,"#0d93e8"],[287,315,"#0d93e8"],[294,315,"#0d93e8"],[301,315,"#0d93e8"],[308,315,"#0d93e8"],[315,315,"#0d93e8"],[322,315,"#0d93e8"],[329,315,"#0d93e8"],[336,315,"#1088d6"],[343,315,"#1088d6"],[350,315,"#1088d6"],[357,315,"#189ff4"],[364,315,"#189ff4"],[371,315,"#189ff4"],[378,315,"#189ff4"],[385,315,"#189ff4"],[392,315,"#189ff4"],[399,315,"#189ff4"],[406,315,"#189ff4"],[413,315,"#189ff4"],[420,315,"#189ff4"],[427,315,"#189ff4"],[434,315,"#189ff4"],[441,315,"#189ff4"],[448,315,"#189ff4"],[455,315,"#189ff4"],[462,315,"#189ff4"],[469,315,"#189ff4"],[476,315,"#189ff4"],[483,315,"#189ff4"],[490,315,"#189ff4"],[497,315,"#189ff4"],[504,315,"#189ff4"],[511,315,"#189ff5"],[7,322,"#0f91e4"],[14,322,"#189ff4"],[21,322,"#189ff4"],[28,322,"#189ff4"],[35,322,"#189ff4"],[42,322,"#189ff4"],[49,322,"#189ff4"],[56,322,"#189ff4"],[63,322,"#189ff4"],[70,322,"#189ff4"],[77,322,"#189ff4"],[84,322,"#189ff4"],[91,322,"#189ff4"],[98,322,"#189ff4"],[105,322,"#189ff4"],[112,322,"#189ff4"],[119,322,"#189ff4"],[126,322,"#189ff4"],[133,322,"#189ff4"],[140,322,"#189ff4"],[147,322,"#189ff4"],[154,322,"#189ff4"],[161,322,"#189ff4"],[168,322,"#0e95ea"],[175,322,"#1088d6"],[182,322,"#1088d6"],[189,322,"#1088d6"],[196,322,"#1088d6"],[203,322,"#1088d6"],[210,322,"#0d93e8"],[217,322,"#0d93e8"],[224,322,"#0d93e8"],[231,322,"#0d93e8"],[238,322,"#0d93e8"],[245,322,"#0d93e8"],[252,322,"#0d93e8"],[259,322,"#0d93e8"],[266,322,"#0d93e8"],[273,322,"#0d93e8"],[280,322,"#0d93e8"],[287,322,"#0d93e8"],[294,322,"#0d93e8"],[301,322,"#0d93e8"],[308,322,"#0d93e8"],[315,322,"#0d93e8"],[322,322,"#0d93e8"],[329,322,"#0d93e8"],[336,322,"#1088d6"],[343,322,"#1088d6"],[350,322,"#1088d6"],[357,322,"#189ff4"],[364,322,"#189ff4"],[371,322,"#189ff4"],[378,322,"#189ff4"],[385,322,"#189ff4"],[392,322,"#189ff4"],[399,322,"#189ff4"],[406,322,"#189ff4"],[413,322,"#189ff4"],[420,322,"#189ff4"],[427,322,"#189ff4"],[434,322,"#189ff4"],[441,322,"#189ff4"],[448,322,"#189ff4"],[455,322,"#189ff4"],[462,322,"#189ff4"],[469,322,"#189ff4"],[476,322,"#189ff4"],[483,322,"#189ff4"],[490,322,"#189ff4"],[497,322,"#189ff4"],[504,322,"#189ff4"],[511,322,"#0f94e9"],[7,329,"#189ff4"],[14,329,"#189ff4"],[21,329,"#189ff4"],[28,329,"#189ff4"],[35,329,"#189ff4"],[42,329,"#189ff4"],[49,329,"#189ff4"],[56,329,"#189ff4"],[63,329,"#189ff4"],[70,329,"#189ff4"],[77,329,"#189ff4"],[84,329,"#189ff4"],[91,329,"#189ff4"],[98,329,"#189ff4"],[105,329,"#189ff4"],[112,329,"#189ff4"],[119,329,"#189ff4"],[126,329,"#189ff4"],[133,329,"#189ff4"],[140,329,"#189ff4"],[147,329,"#189ff4"],[154,329,"#189ff4"],[161,329,"#189ff4"],[168,329,"#189ff4"],[175,329,"#189ff4"],[182,329,"#108ad9"],[189,329,"#1088d6"],[196,329,"#1088d6"],[203,329,"#1088d6"],[210,329,"#1088d6"],[217,329,"#0d94e9"],[224,329,"#0d93e8"],[231,329,"#0d93e8"],[238,329,"#0d93e8"],[245,329,"#0d93e8"],[252,329,"#0d93e8"],[259,329,"#0d93e8"],[266,329,"#0d93e8"],[273,329,"#0d93e8"],[280,329,"#0d93e8"],[287,329,"#0d93e8"],[294,329,"#0d93e8"],[301,329,"#0d93e8"],[308,329,"#0d93e8"],[315,329,"#0d93e8"],[322,329,"#0d93e8"],[329,329,"#0d93e8"],[336,329,"#1088d6"],[343,329,"#1088d6"],[350,329,"#1088d6"],[357,329,"#189ff4"],[364,329,"#189ff4"],[371,329,"#189ff4"],[378,329,"#189ff4"],[385,329,"#189ff4"],[392,329,"#189ff4"],[399,329,"#189ff4"],[406,329,"#189ff4"],[413,329,"#189ff4"],[420,329,"#189ff4"],[427,329,"#189ff4"],[434,329,"#189ff4"],[441,329,"#189ff4"],[448,329,"#189ff4"],[455,329,"#189ff4"],[462,329,"#189ff4"],[469,329,"#189ff4"],[476,329,"#189ff4"],[483,329,"#189ff4"],[490,329,"#189ff4"],[497,329,"#189ff4"],[504,329,"#189ff4"],[7,336,"#19a0f5"],[14,336,"#189ff4"],[21,336,"#189ff4"],[28,336,"#189ff4"],[35,336,"#189ff4"],[42,336,"#189ff4"],[49,336,"#189ff4"],[56,336,"#189ff4"],[63,336,"#189ff4"],[70,336,"#189ff4"],[77,336,"#189ff4"],[84,336,"#189ff4"],[91,336,"#189ff4"],[98,336,"#189ff4"],[105,336,"#189ff4"],[112,336,"#189ff4"],[119,336,"#189ff4"],[126,336,"#189ff4"],[133,336,"#189ff4"],[140,336,"#189ff4"],[147,336,"#189ff4"],[154,336,"#189ff4"],[161,336,"#189ff4"],[168,336,"#189ff4"],[175,336,"#189ff4"],[182,336,"#189ff4"],[189,336,"#0d93e9"],[196,336,"#1088d6"],[203,336,"#1088d6"],[210,336,"#1088d6"],[217,336,"#1088d6"],[224,336,"#0d92e7"],[231,336,"#0d93e8"],[238,336,"#0d93e8"],[245,336,"#0d93e8"],[252,336,"#0d93e8"],[259,336,"#0d93e8"],[266,336,"#0d93e8"],[273,336,"#0d93e8"],[280,336,"#0d93e8"],[287,336,"#0d93e8"],[294,336,"#0d93e8"],[301,336,"#0d93e8"],[308,336,"#0d93e8"],[315,336,"#0d93e8"],[322,336,"#0d93e8"],[329,336,"#0d93e8"],[336,336,"#1088d6"],[343,336,"#1088d6"],[350,336,"#1088d6"],[357,336,"#19a0f5"],[364,336,"#189ff4"],[371,336,"#189ff4"],[378,336,"#189ff4"],[385,336,"#189ff4"],[392,336,"#189ff4"],[399,336,"#189ff4"],[406,336,"#189ff4"],[413,336,"#189ff4"],[420,336,"#189ff4"],[427,336,"#189ff4"],[434,336,"#189ff4"],[441,336,"#189ff4"],[448,336,"#189ff4"],[455,336,"#189ff4"],[462,336,"#189ff4"],[469,336,"#189ff4"],[476,336,"#189ff4"],[483,336,"#189ff4"],[490,336,"#189ff4"],[497,336,"#189ff4"],[504,336,"#189ff4"],[7,343,"#1398ed"],[14,343,"#189ff4"],[21,343,"#189ff4"],[28,343,"#189ff4"],[35,343,"#189ff4"],[42,343,"#189ff4"],[49,343,"#189ff4"],[56,343,"#189ff4"],[63,343,"#189ff4"],[70,343,"#189ff4"],[77,343,"#189ff4"],[84,343,"#189ff4"],[91,343,"#189ff4"],[98,343,"#189ff4"],[105,343,"#189ff4"],[112,343,"#189ff4"],[119,343,"#189ff4"],[126,343,"#189ff4"],[133,343,"#189ff4"],[140,343,"#189ff4"],[147,343,"#189ff4"],[154,343,"#189ff4"],[161,343,"#189ff4"],[168,343,"#189ff4"],[175,343,"#189ff4"],[182,343,"#189ff4"],[189,343,"#189ff4"],[196,343,"#179ef3"],[203,343,"#1088d6"],[210,343,"#1088d6"],[217,343,"#1088d6"],[224,343,"#1088d6"],[231,343,"#0d93e9"],[238,343,"#0d93e8"],[245,343,"#0d93e8"],[252,343,"#0d93e8"],[259,343,"#0d93e8"],[266,343,"#0d93e8"],[273,343,"#0d93e8"],[280,343,"#0d93e8"],[287,343,"#0d93e8"],[294,343,"#0d93e8"],[301,343,"#0d93e8"],[308,343,"#0d93e8"],[315,343,"#0d93e8"],[322,343,"#0d93e8"],[329,343,"#0d93e8"],[336,343,"#1088d6"],[343,343,"#1088d6"],[350,343,"#1088d6"],[357,343,"#0f96eb"],[364,343,"#189ff4"],[371,343,"#189ff4"],[378,343,"#189ff4"],[385,343,"#189ff4"],[392,343,"#189ff4"],[399,343,"#189ff4"],[406,343,"#189ff4"],[413,343,"#189ff4"],[420,343,"#189ff4"],[427,343,"#189ff4"],[434,343,"#189ff4"],[441,343,"#189ff4"],[448,343,"#189ff4"],[455,343,"#189ff4"],[462,343,"#189ff4"],[469,343,"#189ff4"],[476,343,"#189ff4"],[483,343,"#189ff4"],[490,343,"#189ff4"],[497,343,"#189ff4"],[504,343,"#189ff3"],[14,350,"#189ff4"],[21,350,"#189ff4"],[28,350,"#189ff4"],[35,350,"#189ff4"],[42,350,"#189ff4"],[49,350,"#189ff4"],[56,350,"#189ff4"],[63,350,"#189ff4"],[70,350,"#189ff4"],[77,350,"#189ff4"],[84,350,"#189ff4"],[91,350,"#189ff4"],[98,350,"#189ff4"],[105,350,"#189ff4"],[112,350,"#189ff4"],[119,350,"#189ff4"],[126,350,"#189ff4"],[133,350,"#189ff4"],[140,350,"#189ff4"],[147,350,"#189ff4"],[154,350,"#189ff4"],[161,350,"#189ff4"],[168,350,"#189ff4"],[175,350,"#189ff4"],[182,350,"#189ff4"],[189,350,"#189ff4"],[196,350,"#189ff4"],[203,350,"#179ef3"],[210,350,"#1088d6"],[217,350,"#1088d6"],[224,350,"#1088d6"],[231,350,"#1088d6"],[238,350,"#0d93e8"],[245,350,"#0d93e8"],[252,350,"#0d93e8"],[259,350,"#0d93e8"],[266,350,"#0d93e8"],[273,350,"#0d93e8"],[280,350,"#0d93e8"],[287,350,"#0d93e8"],[294,350,"#0d93e8"],[301,350,"#0d93e8"],[308,350,"#0d93e8"],[315,350,"#0d93e8"],[322,350,"#0d93e8"],[329,350,"#0d93e8"],[336,350,"#1088d5"],[343,350,"#1088d6"],[350,350,"#1088d6"],[357,350,"#1088d5"],[364,350,"#189ff4"],[371,350,"#189ff4"],[378,350,"#189ff4"],[385,350,"#189ff4"],[392,350,"#189ff4"],[399,350,"#189ff4"],[406,350,"#189ff4"],[413,350,"#189ff4"],[420,350,"#189ff4"],[427,350,"#189ff4"],[434,350,"#189ff4"],[441,350,"#189ff4"],[448,350,"#189ff4"],[455,350,"#189ff4"],[462,350,"#189ff4"],[469,350,"#189ff4"],[476,350,"#189ff4"],[483,350,"#189ff4"],[490,350,"#189ff4"],[497,350,"#189ff4"],[504,350,"#0e94ea"],[14,357,"#189ff4"],[21,357,"#189ff4"],[28,357,"#189ff4"],[35,357,"#189ff4"],[42,357,"#189ff4"],[49,357,"#189ff4"],[56,357,"#189ff4"],[63,357,"#189ff4"],[70,357,"#189ff4"],[77,357,"#189ff4"],[84,357,"#189ff4"],[91,357,"#189ff4"],[98,357,"#189ff4"],[105,357,"#189ff4"],[112,357,"#189ff4"],[119,357,"#189ff4"],[126,357,"#189ff4"],[133,357,"#189ff4"],[140,357,"#189ff4"],[147,357,"#189ff4"],[154,357,"#189ff4"],[161,357,"#189ff4"],[168,357,"#189ff4"],[175,357,"#189ff4"],[182,357,"#189ff4"],[189,357,"#189ff4"],[196,357,"#189ff4"],[203,357,"#189ff4"],[210,357,"#1197ec"],[217,357,"#1088d6"],[224,357,"#1088d6"],[231,357,"#1088d6"],[238,357,"#1087d5"],[245,357,"#0d93e8"],[252,357,"#0d93e8"],[259,357,"#0d93e8"],[266,357,"#0d93e8"],[273,357,"#0d93e8"],[280,357,"#0d93e8"],[287,357,"#0d93e8"],[294,357,"#0d93e8"],[301,357,"#0d93e8"],[308,357,"#0d93e8"],[315,357,"#0d93e8"],[322,357,"#0d93e8"],[329,357,"#0d93e8"],[336,357,"#0d94e9"],[343,357,"#1088d6"],[350,357,"#1088d6"],[357,357,"#1088d6"],[364,357,"#189ff4"],[371,357,"#189ff4"],[378,357,"#189ff4"],[385,357,"#189ff4"],[392,357,"#189ff4"],[399,357,"#189ff4"],[406,357,"#189ff4"],[413,357,"#189ff4"],[420,357,"#189ff4"],[427,357,"#189ff4"],[434,357,"#189ff4"],[441,357,"#189ff4"],[448,357,"#189ff4"],[455,357,"#189ff4"],[462,357,"#189ff4"],[469,357,"#189ff4"],[476,357,"#189ff4"],[483,357,"#189ff4"],[490,357,"#189ff4"],[497,357,"#189ff4"],[14,364,"#0e89d7"],[21,364,"#189ff4"],[28,364,"#189ff4"],[35,364,"#189ff4"],[42,364,"#189ff4"],[49,364,"#189ff4"],[56,364,"#189ff4"],[63,364,"#189ff4"],[70,364,"#189ff4"],[77,364,"#189ff4"],[84,364,"#189ff4"],[91,364,"#189ff4"],[98,364,"#189ff4"],[105,364,"#189ff4"],[112,364,"#189ff4"],[119,364,"#189ff4"],[126,364,"#189ff4"],[133,364,"#189ff4"],[140,364,"#189ff4"],[147,364,"#189ff4"],[154,364,"#189ff4"],[161,364,"#189ff4"],[168,364,"#189ff4"],[175,364,"#189ff4"],[182,364,"#189ff4"],[189,364,"#189ff4"],[196,364,"#189ff4"],[203,364,"#189ff4"],[210,364,"#189ff4"],[217,364,"#0e8dde"],[224,364,"#1088d6"],[231,364,"#1088d6"],[238,364,"#1088d6"],[245,364,"#0e8ee0"],[252,364,"#0d93e8"],[259,364,"#0d93e8"],[266,364,"#0d93e8"],[273,364,"#0d93e8"],[280,364,"#0d93e8"],[287,364,"#0d93e8"],[294,364,"#0d93e8"],[301,364,"#0d93e8"],[308,364,"#0d93e8"],[315,364,"#0d93e8"],[322,364,"#0d93e8"],[329,364,"#0d93e8"],[336,364,"#0d93e8"],[343,364,"#1088d6"],[350,364,"#1088d6"],[357,364,"#1088d6"],[364,364,"#18a0f5"],[371,364,"#189ff4"],[378,364,"#189ff4"],[385,364,"#189ff4"],[392,364,"#189ff4"],[399,364,"#189ff4"],[406,364,"#189ff4"],[413,364,"#189ff4"],[420,364,"#189ff4"],[427,364,"#189ff4"],[434,364,"#189ff4"],[441,364,"#189ff4"],[448,364,"#189ff4"],[455,364,"#189ff4"],[462,364,"#189ff4"],[469,364,"#189ff4"],[476,364,"#189ff4"],[483,364,"#189ff4"],[490,364,"#189ff4"],[497,364,"#1aa6fc"],[21,371,"#189ff4"],[28,371,"#189ff4"],[35,371,"#189ff4"],[42,371,"#189ff4"],[49,371,"#189ff4"],[56,371,"#189ff4"],[63,371,"#189ff4"],[70,371,"#189ff4"],[77,371,"#189ff4"],[84,371,"#189ff4"],[91,371,"#189ff4"],[98,371,"#189ff4"],[105,371,"#189ff4"],[112,371,"#189ff4"],[119,371,"#189ff4"],[126,371,"#189ff4"],[133,371,"#189ff4"],[140,371,"#189ff4"],[147,371,"#189ff4"],[154,371,"#189ff4"],[161,371,"#189ff4"],[168,371,"#189ff4"],[175,371,"#189ff4"],[182,371,"#189ff4"],[189,371,"#189ff4"],[196,371,"#189ff4"],[203,371,"#189ff4"],[210,371,"#189ff4"],[217,371,"#189ff4"],[224,371,"#1088d6"],[231,371,"#1088d6"],[238,371,"#1088d6"],[245,371,"#1088d6"],[252,371,"#0d93e8"],[259,371,"#0d93e8"],[266,371,"#0d93e8"],[273,371,"#0d93e8"],[280,371,"#0d93e8"],[287,371,"#0d93e8"],[294,371,"#0d93e8"],[301,371,"#0d93e8"],[308,371,"#0d93e8"],[315,371,"#0d93e8"],[322,371,"#0d93e8"],[329,371,"#0d93e8"],[336,371,"#0d93e8"],[343,371,"#1088d6"],[350,371,"#1088d6"],[357,371,"#1088d6"],[364,371,"#1088d5"],[371,371,"#189ff4"],[378,371,"#189ff4"],[385,371,"#189ff4"],[392,371,"#189ff4"],[399,371,"#189ff4"],[406,371,"#189ff4"],[413,371,"#189ff4"],[420,371,"#189ff4"],[427,371,"#189ff4"],[434,371,"#189ff4"],[441,371,"#189ff4"],[448,371,"#189ff4"],[455,371,"#189ff4"],[462,371,"#189ff4"],[469,371,"#189ff4"],[476,371,"#189ff4"],[483,371,"#189ff4"],[490,371,"#189ff4"],[21,378,"#118fe0"],[28,378,"#189ff4"],[35,378,"#189ff4"],[42,378,"#189ff4"],[49,378,"#189ff4"],[56,378,"#189ff4"],[63,378,"#189ff4"],[70,378,"#189ff4"],[77,378,"#189ff4"],[84,378,"#189ff4"],[91,378,"#189ff4"],[98,378,"#189ff4"],[105,378,"#189ff4"],[112,378,"#189ff4"],[119,378,"#189ff4"],[126,378,"#189ff4"],[133,378,"#189ff4"],[140,378,"#189ff4"],[147,378,"#189ff4"],[154,378,"#189ff4"],[161,378,"#189ff4"],[168,378,"#189ff4"],[175,378,"#189ff4"],[182,378,"#189ff4"],[189,378,"#189ff4"],[196,378,"#189ff4"],[203,378,"#189ff4"],[210,378,"#189ff4"],[217,378,"#189ff4"],[224,378,"#189ff4"],[231,378,"#1088d6"],[238,378,"#1088d6"],[245,378,"#1088d6"],[252,378,"#1087d5"],[259,378,"#0d93e8"],[266,378,"#0d93e8"],[273,378,"#0d93e8"],[280,378,"#0d93e8"],[287,378,"#0d93e8"],[294,378,"#0d93e8"],[301,378,"#0d93e8"],[308,378,"#0d93e8"],[315,378,"#0d93e8"],[322,378,"#0d93e8"],[329,378,"#0d93e8"],[336,378,"#0d93e8"],[343,378,"#0e8fe1"],[350,378,"#1088d6"],[357,378,"#1088d6"],[364,378,"#1088d6"],[371,378,"#19a0f5"],[378,378,"#189ff4"],[385,378,"#189ff4"],[392,378,"#189ff4"],[399,378,"#189ff4"],[406,378,"#189ff4"],[413,378,"#189ff4"],[420,378,"#189ff4"],[427,378,"#189ff4"],[434,378,"#189ff4"],[441,378,"#189ff4"],[448,378,"#189ff4"],[455,378,"#189ff4"],[462,378,"#189ff4"],[469,378,"#189ff4"],[476,378,"#189ff4"],[483,378,"#189ff4"],[490,378,"#179cf1"],[28,385,"#189ff4"],[35,385,"#189ff4"],[42,385,"#189ff4"],[49,385,"#189ff4"],[56,385,"#189ff4"],[63,385,"#189ff4"],[70,385,"#189ff4"],[77,385,"#189ff4"],[84,385,"#189ff4"],[91,385,"#189ff4"],[98,385,"#189ff4"],[105,385,"#189ff4"],[112,385,"#189ff4"],[119,385,"#189ff4"],[126,385,"#189ff4"],[133,385,"#189ff4"],[140,385,"#189ff4"],[147,385,"#189ff4"],[154,385,"#189ff4"],[161,385,"#189ff4"],[168,385,"#189ff4"],[175,385,"#189ff4"],[182,385,"#189ff4"],[189,385,"#189ff4"],[196,385,"#189ff4"],[203,385,"#189ff4"],[210,385,"#189ff4"],[217,385,"#189ff4"],[224,385,"#189ff4"],[231,385,"#0e8de0"],[238,385,"#1088d6"],[245,385,"#1088d6"],[252,385,"#1088d6"],[259,385,"#0d93e8"],[266,385,"#0d93e8"],[273,385,"#0d93e8"],[280,385,"#0d93e8"],[287,385,"#0d93e8"],[294,385,"#0d93e8"],[301,385,"#0d93e8"],[308,385,"#0d93e8"],[315,385,"#0d93e8"],[322,385,"#0d93e8"],[329,385,"#0d93e8"],[336,385,"#0d93e8"],[343,385,"#0d93e8"],[350,385,"#1088d6"],[357,385,"#1088d6"],[364,385,"#1088d6"],[371,385,"#1088d5"],[378,385,"#189ff4"],[385,385,"#189ff4"],[392,385,"#189ff4"],[399,385,"#189ff4"],[406,385,"#189ff4"],[413,385,"#189ff4"],[420,385,"#189ff4"],[427,385,"#189ff4"],[434,385,"#189ff4"],[441,385,"#189ff4"],[448,385,"#189ff4"],[455,385,"#189ff4"],[462,385,"#189ff4"],[469,385,"#189ff4"],[476,385,"#189ff4"],[483,385,"#189ff4"],[28,392,"#139bef"],[35,392,"#189ff4"],[42,392,"#189ff4"],[49,392,"#189ff4"],[56,392,"#189ff4"],[63,392,"#189ff4"],[70,392,"#189ff4"],[77,392,"#189ff4"],[84,392,"#189ff4"],[91,392,"#189ff4"],[98,392,"#189ff4"],[105,392,"#189ff4"],[112,392,"#189ff4"],[119,392,"#189ff4"],[126,392,"#189ff4"],[133,392,"#189ff4"],[140,392,"#189ff4"],[147,392,"#189ff4"],[154,392,"#189ff4"],[161,392,"#189ff4"],[168,392,"#189ff4"],[175,392,"#189ff4"],[182,392,"#189ff4"],[189,392,"#189ff4"],[196,392,"#189ff4"],[203,392,"#189ff4"],[210,392,"#189ff4"],[217,392,"#189ff4"],[224,392,"#189ff4"],[231,392,"#189ff4"],[238,392,"#1088d6"],[245,392,"#1088d6"],[252,392,"#1088d6"],[259,392,"#0e8dde"],[266,392,"#0d93e8"],[273,392,"#0d93e8"],[280,392,"#0d93e8"],[287,392,"#0d93e8"],[294,392,"#0d93e8"],[301,392,"#0d93e8"],[308,392,"#0d93e8"],[315,392,"#0d93e8"],[322,392,"#0d93e8"],[329,392,"#0d93e8"],[336,392,"#0d93e8"],[343,392,"#0d93e8"],[350,392,"#0e8fe1"],[357,392,"#1088d6"],[364,392,"#1088d6"],[371,392,"#1088d6"],[378,392,"#19a0f5"],[385,392,"#189ff4"],[392,392,"#189ff4"],[399,392,"#189ff4"],[406,392,"#189ff4"],[413,392,"#189ff4"],[420,392,"#189ff4"],[427,392,"#189ff4"],[434,392,"#189ff4"],[441,392,"#189ff4"],[448,392,"#189ff4"],[455,392,"#189ff4"],[462,392,"#189ff4"],[469,392,"#189ff4"],[476,392,"#189ff4"],[483,392,"#1095e8"],[35,399,"#19a0f5"],[42,399,"#189ff4"],[49,399,"#189ff4"],[56,399,"#189ff4"],[63,399,"#189ff4"],[70,399,"#189ff4"],[77,399,"#189ff4"],[84,399,"#189ff4"],[91,399,"#189ff4"],[98,399,"#189ff4"],[105,399,"#189ff4"],[112,399,"#189ff4"],[119,399,"#189ff4"],[126,399,"#189ff4"],[133,399,"#189ff4"],[140,399,"#189ff4"],[147,399,"#189ff4"],[154,399,"#189ff4"],[161,399,"#189ff4"],[168,399,"#189ff4"],[175,399,"#189ff4"],[182,399,"#189ff4"],[189,399,"#189ff4"],[196,399,"#189ff4"],[203,399,"#189ff4"],[210,399,"#189ff4"],[217,399,"#189ff4"],[224,399,"#189ff4"],[231,399,"#189ff4"],[238,399,"#0f89d8"],[245,399,"#1088d6"],[252,399,"#1088d6"],[259,399,"#1088d6"],[266,399,"#0d93e8"],[273,399,"#0d93e8"],[280,399,"#0d93e8"],[287,399,"#0d93e8"],[294,399,"#0d93e8"],[301,399,"#0d93e8"],[308,399,"#0d93e8"],[315,399,"#0d93e8"],[322,399,"#0d93e8"],[329,399,"#0d93e8"],[336,399,"#0d93e8"],[343,399,"#0d93e8"],[350,399,"#0d93e8"],[357,399,"#1088d6"],[364,399,"#1088d6"],[371,399,"#1088d6"],[378,399,"#1088d6"],[385,399,"#189ff4"],[392,399,"#189ff4"],[399,399,"#189ff4"],[406,399,"#189ff4"],[413,399,"#189ff4"],[420,399,"#189ff4"],[427,399,"#189ff4"],[434,399,"#189ff4"],[441,399,"#189ff4"],[448,399,"#189ff4"],[455,399,"#189ff4"],[462,399,"#189ff4"],[469,399,"#189ff4"],[476,399,"#189ff4"],[42,406,"#189ff4"],[49,406,"#189ff4"],[56,406,"#189ff4"],[63,406,"#189ff4"],[70,406,"#189ff4"],[77,406,"#189ff4"],[84,406,"#189ff4"],[91,406,"#189ff4"],[98,406,"#189ff4"],[105,406,"#189ff4"],[112,406,"#189ff4"],[119,406,"#189ff4"],[126,406,"#189ff4"],[133,406,"#189ff4"],[140,406,"#189ff4"],[147,406,"#189ff4"],[154,406,"#189ff4"],[161,406,"#189ff4"],[168,406,"#189ff4"],[175,406,"#189ff4"],[182,406,"#189ff4"],[189,406,"#189ff4"],[196,406,"#189ff4"],[203,406,"#189ff4"],[210,406,"#189ff4"],[217,406,"#189ff4"],[224,406,"#189ff4"],[231,406,"#189ff4"],[238,406,"#19a0f5"],[245,406,"#1088d6"],[252,406,"#1088d6"],[259,406,"#1088d6"],[266,406,"#0d93e8"],[273,406,"#0d93e8"],[280,406,"#0d93e8"],[287,406,"#0d93e8"],[294,406,"#0d93e8"],[301,406,"#0d93e8"],[308,406,"#0d93e8"],[315,406,"#0d93e8"],[322,406,"#0d93e8"],[329,406,"#0d93e8"],[336,406,"#0d93e8"],[343,406,"#0d93e8"],[350,406,"#0d93e8"],[357,406,"#0d93e9"],[364,406,"#1088d6"],[371,406,"#1088d6"],[378,406,"#1088d6"],[385,406,"#0e8ad9"],[392,406,"#189ff4"],[399,406,"#189ff4"],[406,406,"#189ff4"],[413,406,"#189ff4"],[420,406,"#189ff4"],[427,406,"#189ff4"],[434,406,"#189ff4"],[441,406,"#189ff4"],[448,406,"#189ff4"],[455,406,"#189ff4"],[462,406,"#189ff4"],[469,406,"#189ff4"],[476,406,"#139cf2"],[42,413,"#189ff2"],[49,413,"#189ff4"],[56,413,"#189ff4"],[63,413,"#189ff4"],[70,413,"#189ff4"],[77,413,"#189ff4"],[84,413,"#189ff4"],[91,413,"#189ff4"],[98,413,"#189ff4"],[105,413,"#189ff4"],[112,413,"#189ff4"],[119,413,"#189ff4"],[126,413,"#189ff4"],[133,413,"#189ff4"],[140,413,"#189ff4"],[147,413,"#189ff4"],[154,413,"#189ff4"],[161,413,"#189ff4"],[168,413,"#189ff4"],[175,413,"#189ff4"],[182,413,"#189ff4"],[189,413,"#189ff4"],[196,413,"#189ff4"],[203,413,"#189ff4"],[210,413,"#189ff4"],[217,413,"#189ff4"],[224,413,"#189ff4"],[231,413,"#189ff4"],[238,413,"#189ff4"],[245,413,"#1088d6"],[252,413,"#1088d6"],[259,413,"#1088d6"],[266,413,"#0e90e3"],[273,413,"#0d93e8"],[280,413,"#0d93e8"],[287,413,"#0d93e8"],[294,413,"#0d93e8"],[301,413,"#0d93e8"],[308,413,"#0d93e8"],[315,413,"#0d93e8"],[322,413,"#0d93e8"],[329,413,"#0d93e8"],[336,413,"#0d93e8"],[343,413,"#0d93e8"],[350,413,"#0d93e8"],[357,413,"#0d93e8"],[364,413,"#1088d5"],[371,413,"#1088d6"],[378,413,"#1088d6"],[385,413,"#1088d6"],[392,413,"#1098ed"],[399,413,"#189ff4"],[406,413,"#189ff4"],[413,413,"#189ff4"],[420,413,"#189ff4"],[427,413,"#189ff4"],[434,413,"#189ff4"],[441,413,"#189ff4"],[448,413,"#189ff4"],[455,413,"#189ff4"],[462,413,"#189ff4"],[469,413,"#18a0f5"],[49,420,"#189ff4"],[56,420,"#189ff4"],[63,420,"#189ff4"],[70,420,"#189ff4"],[77,420,"#189ff4"],[84,420,"#189ff4"],[91,420,"#189ff4"],[98,420,"#189ff4"],[105,420,"#189ff4"],[112,420,"#189ff4"],[119,420,"#189ff4"],[126,420,"#189ff4"],[133,420,"#189ff4"],[140,420,"#189ff4"],[147,420,"#189ff4"],[154,420,"#189ff4"],[161,420,"#189ff4"],[168,420,"#189ff4"],[175,420,"#189ff4"],[182,420,"#189ff4"],[189,420,"#189ff4"],[196,420,"#189ff4"],[203,420,"#189ff4"],[210,420,"#189ff4"],[217,420,"#189ff4"],[224,420,"#189ff4"],[231,420,"#189ff4"],[238,420,"#189ff4"],[245,420,"#0d91e5"],[252,420,"#1088d6"],[259,420,"#1088d6"],[266,420,"#1088d6"],[273,420,"#0d93e8"],[280,420,"#0d93e8"],[287,420,"#0d93e8"],[294,420,"#0d93e8"],[301,420,"#0d93e8"],[308,420,"#0d93e8"],[315,420,"#0d93e8"],[322,420,"#0d93e8"],[329,420,"#0d93e8"],[336,420,"#0d93e8"],[343,420,"#0d93e8"],[350,420,"#0d93e8"],[357,420,"#0d93e8"],[364,420,"#0d93e8"],[371,420,"#1088d6"],[378,420,"#1088d6"],[385,420,"#1088d6"],[392,420,"#1088d6"],[399,420,"#199ff4"],[406,420,"#189ff4"],[413,420,"#189ff4"],[420,420,"#189ff4"],[427,420,"#189ff4"],[434,420,"#189ff4"],[441,420,"#189ff4"],[448,420,"#189ff4"],[455,420,"#189ff4"],[462,420,"#189ff4"],[56,427,"#189ff4"],[63,427,"#189ff4"],[70,427,"#189ff4"],[77,427,"#189ff4"],[84,427,"#189ff4"],[91,427,"#189ff4"],[98,427,"#189ff4"],[105,427,"#189ff4"],[112,427,"#189ff4"],[119,427,"#189ff4"],[126,427,"#189ff4"],[133,427,"#189ff4"],[140,427,"#189ff4"],[147,427,"#189ff4"],[154,427,"#189ff4"],[161,427,"#189ff4"],[168,427,"#189ff4"],[175,427,"#189ff4"],[182,427,"#189ff4"],[189,427,"#189ff4"],[196,427,"#189ff4"],[203,427,"#189ff4"],[210,427,"#189ff4"],[217,427,"#189ff4"],[224,427,"#189ff4"],[231,427,"#189ff4"],[238,427,"#189ff4"],[245,427,"#189ff4"],[252,427,"#1088d6"],[259,427,"#1088d6"],[266,427,"#1088d6"],[273,427,"#0d93e8"],[280,427,"#0d93e8"],[287,427,"#0d93e8"],[294,427,"#0d93e8"],[301,427,"#0d93e8"],[308,427,"#0d93e8"],[315,427,"#0d93e8"],[322,427,"#0d93e8"],[329,427,"#0d93e8"],[336,427,"#0d93e8"],[343,427,"#0d93e8"],[350,427,"#0d93e8"],[357,427,"#0d93e8"],[364,427,"#0d93e8"],[371,427,"#0d94e9"],[378,427,"#1088d6"],[385,427,"#1088d6"],[392,427,"#1088d6"],[399,427,"#1088d6"],[406,427,"#1197ec"],[413,427,"#189ff4"],[420,427,"#189ff4"],[427,427,"#189ff4"],[434,427,"#189ff4"],[441,427,"#189ff4"],[448,427,"#189ff4"],[455,427,"#189ff4"],[56,434,"#129cf2"],[63,434,"#189ff4"],[70,434,"#189ff4"],[77,434,"#189ff4"],[84,434,"#189ff4"],[91,434,"#189ff4"],[98,434,"#189ff4"],[105,434,"#189ff4"],[112,434,"#189ff4"],[119,434,"#189ff4"],[126,434,"#189ff4"],[133,434,"#189ff4"],[140,434,"#189ff4"],[147,434,"#189ff4"],[154,434,"#189ff4"],[161,434,"#189ff4"],[168,434,"#189ff4"],[175,434,"#189ff4"],[182,434,"#189ff4"],[189,434,"#189ff4"],[196,434,"#189ff4"],[203,434,"#189ff4"],[210,434,"#189ff4"],[217,434,"#189ff4"],[224,434,"#189ff4"],[231,434,"#189ff4"],[238,434,"#189ff4"],[245,434,"#189ff4"],[252,434,"#1088d6"],[259,434,"#1088d6"],[266,434,"#1088d6"],[273,434,"#0d93e8"],[280,434,"#0d93e8"],[287,434,"#0d93e8"],[294,434,"#0d93e8"],[301,434,"#0d93e8"],[308,434,"#0d93e8"],[315,434,"#0d93e8"],[322,434,"#0d93e8"],[329,434,"#0d93e8"],[336,434,"#0d93e8"],[343,434,"#0d93e8"],[350,434,"#0d93e8"],[357,434,"#0d93e8"],[364,434,"#0d93e8"],[371,434,"#0d93e8"],[378,434,"#0d92e7"],[385,434,"#1088d6"],[392,434,"#1088d6"],[399,434,"#1088d6"],[406,434,"#1088d6"],[413,434,"#0e90e3"],[420,434,"#189ff4"],[427,434,"#189ff4"],[434,434,"#189ff4"],[441,434,"#189ff4"],[448,434,"#189ff4"],[455,434,"#129cf3"],[63,441,"#19a7ff"],[70,441,"#189ff4"],[77,441,"#189ff4"],[84,441,"#189ff4"],[91,441,"#189ff4"],[98,441,"#189ff4"],[105,441,"#189ff4"],[112,441,"#189ff4"],[119,441,"#189ff4"],[126,441,"#189ff4"],[133,441,"#189ff4"],[140,441,"#189ff4"],[147,441,"#189ff4"],[154,441,"#189ff4"],[161,441,"#189ff4"],[168,441,"#189ff4"],[175,441,"#189ff4"],[182,441,"#189ff4"],[189,441,"#189ff4"],[196,441,"#189ff4"],[203,441,"#189ff4"],[210,441,"#189ff4"],[217,441,"#189ff4"],[224,441,"#189ff4"],[231,441,"#189ff4"],[238,441,"#189ff4"],[245,441,"#189ff4"],[252,441,"#1088d6"],[259,441,"#1088d6"],[266,441,"#1088d6"],[273,441,"#0d94e9"],[280,441,"#0d93e8"],[287,441,"#0d93e8"],[294,441,"#0d93e8"],[301,441,"#0d93e8"],[308,441,"#0d93e8"],[315,441,"#0d93e8"],[322,441,"#0d93e8"],[329,441,"#0d93e8"],[336,441,"#0d93e8"],[343,441,"#0d93e8"],[350,441,"#0d93e8"],[357,441,"#0d93e8"],[364,441,"#0d93e8"],[371,441,"#0d93e8"],[378,441,"#0d93e8"],[385,441,"#0d94e9"],[392,441,"#1088d6"],[399,441,"#1088d6"],[406,441,"#1088d6"],[413,441,"#1088d6"],[420,441,"#0f86d3"],[427,441,"#189ff4"],[434,441,"#189ff4"],[441,441,"#189ff4"],[448,441,"#1195e8"],[70,448,"#149bf2"],[77,448,"#189ff4"],[84,448,"#189ff4"],[91,448,"#189ff4"],[98,448,"#189ff4"],[105,448,"#189ff4"],[112,448,"#189ff4"],[119,448,"#189ff4"],[126,448,"#189ff4"],[133,448,"#189ff4"],[140,448,"#189ff4"],[147,448,"#189ff4"],[154,448,"#189ff4"],[161,448,"#189ff4"],[168,448,"#189ff4"],[175,448,"#189ff4"],[182,448,"#189ff4"],[189,448,"#189ff4"],[196,448,"#189ff4"],[203,448,"#189ff4"],[210,448,"#189ff4"],[217,448,"#189ff4"],[224,448,"#189ff4"],[231,448,"#189ff4"],[238,448,"#189ff4"],[245,448,"#189ff4"],[252,448,"#1088d5"],[259,448,"#1088d6"],[266,448,"#1088d6"],[273,448,"#0d94e9"],[280,448,"#0d93e8"],[287,448,"#0d93e8"],[294,448,"#0d93e8"],[301,448,"#0d93e8"],[308,448,"#0d93e8"],[315,448,"#0d93e8"],[322,448,"#0d93e8"],[329,448,"#0d93e8"],[336,448,"#0d93e8"],[343,448,"#0d93e8"],[350,448,"#0d93e8"],[357,448,"#0d93e8"],[364,448,"#0d93e8"],[371,448,"#0d93e8"],[378,448,"#0d93e8"],[385,448,"#0d93e8"],[392,448,"#0d94e9"],[399,448,"#1088d6"],[406,448,"#1088d6"],[413,448,"#118edf"],[434,448,"#129cf2"],[441,448,"#1196ea"],[77,455,"#14a7ff"],[84,455,"#189ff4"],[91,455,"#189ff4"],[98,455,"#189ff4"],[105,455,"#189ff4"],[112,455,"#189ff4"],[119,455,"#189ff4"],[126,455,"#189ff4"],[133,455,"#189ff4"],[140,455,"#189ff4"],[147,455,"#189ff4"],[154,455,"#189ff4"],[161,455,"#189ff4"],[168,455,"#189ff4"],[175,455,"#189ff4"],[182,455,"#189ff4"],[189,455,"#189ff4"],[196,455,"#189ff4"],[203,455,"#189ff4"],[210,455,"#189ff4"],[217,455,"#189ff4"],[224,455,"#189ff4"],[231,455,"#189ff4"],[238,455,"#189ff4"],[245,455,"#189ff4"],[252,455,"#1088d5"],[259,455,"#1088d6"],[266,455,"#1088d6"],[273,455,"#0e8ee0"],[280,455,"#0d93e8"],[287,455,"#0d93e8"],[294,455,"#0d93e8"],[301,455,"#0d93e8"],[308,455,"#0d93e8"],[315,455,"#0d93e8"],[322,455,"#0d93e8"],[329,455,"#0d93e8"],[336,455,"#0d93e8"],[343,455,"#0d93e8"],[350,455,"#0d93e8"],[357,455,"#0d93e8"],[364,455,"#0d93e8"],[371,455,"#0d93e8"],[378,455,"#0d93e8"],[385,455,"#0d93e8"],[392,455,"#0d93e8"],[399,455,"#0d93e9"],[84,462,"#129ef5"],[91,462,"#189ff4"],[98,462,"#189ff4"],[105,462,"#189ff4"],[112,462,"#189ff4"],[119,462,"#189ff4"],[126,462,"#189ff4"],[133,462,"#189ff4"],[140,462,"#189ff4"],[147,462,"#189ff4"],[154,462,"#189ff4"],[161,462,"#189ff4"],[168,462,"#189ff4"],[175,462,"#189ff4"],[182,462,"#189ff4"],[189,462,"#189ff4"],[196,462,"#189ff4"],[203,462,"#189ff4"],[210,462,"#189ff4"],[217,462,"#189ff4"],[224,462,"#189ff4"],[231,462,"#189ff4"],[238,462,"#189ff4"],[245,462,"#189ff4"],[252,462,"#1087d5"],[259,462,"#1088d6"],[266,462,"#1088d6"],[273,462,"#0f8cde"],[280,462,"#0d93e8"],[287,462,"#0d93e8"],[294,462,"#0d93e8"],[301,462,"#0d93e8"],[308,462,"#0d93e8"],[315,462,"#0d93e8"],[322,462,"#0d93e8"],[329,462,"#0d93e8"],[336,462,"#0d93e8"],[343,462,"#0d93e8"],[350,462,"#0d93e8"],[357,462,"#0d93e8"],[364,462,"#0d93e8"],[371,462,"#0d93e8"],[378,462,"#0d93e8"],[385,462,"#0d93e8"],[392,462,"#1088d7"],[98,469,"#189ff4"],[105,469,"#189ff4"],[112,469,"#189ff4"],[119,469,"#189ff4"],[126,469,"#189ff4"],[133,469,"#189ff4"],[140,469,"#189ff4"],[147,469,"#189ff4"],[154,469,"#189ff4"],[161,469,"#189ff4"],[168,469,"#189ff4"],[175,469,"#189ff4"],[182,469,"#189ff4"],[189,469,"#189ff4"],[196,469,"#189ff4"],[203,469,"#189ff4"],[210,469,"#189ff4"],[217,469,"#189ff4"],[224,469,"#189ff4"],[231,469,"#189ff4"],[238,469,"#189ff4"],[245,469,"#189ff4"],[252,469,"#1087d5"],[259,469,"#1088d6"],[266,469,"#1088d6"],[273,469,"#0f8cde"],[280,469,"#0d93e8"],[287,469,"#0d93e8"],[294,469,"#0d93e8"],[301,469,"#0d93e8"],[308,469,"#0d93e8"],[315,469,"#0d93e8"],[322,469,"#0d93e8"],[329,469,"#0d93e8"],[336,469,"#0d93e8"],[343,469,"#0d93e8"],[350,469,"#0d93e8"],[357,469,"#0d93e8"],[364,469,"#0d93e8"],[371,469,"#0d93e8"],[378,469,"#0d93e8"],[385,469,"#0e92e5"],[105,476,"#169df1"],[112,476,"#189ff4"],[119,476,"#189ff4"],[126,476,"#189ff4"],[133,476,"#189ff4"],[140,476,"#189ff4"],[147,476,"#189ff4"],[154,476,"#189ff4"],[161,476,"#189ff4"],[168,476,"#189ff4"],[175,476,"#189ff4"],[182,476,"#189ff4"],[189,476,"#189ff4"],[196,476,"#189ff4"],[203,476,"#189ff4"],[210,476,"#189ff4"],[217,476,"#189ff4"],[224,476,"#189ff4"],[231,476,"#189ff4"],[238,476,"#189ff4"],[245,476,"#189ff4"],[252,476,"#1088d5"],[259,476,"#1088d6"],[266,476,"#1088d6"],[273,476,"#0d94e9"],[280,476,"#0d93e8"],[287,476,"#0d93e8"],[294,476,"#0d93e8"],[301,476,"#0d93e8"],[308,476,"#0d93e8"],[315,476,"#0d93e8"],[322,476,"#0d93e8"],[329,476,"#0d93e8"],[336,476,"#0d93e8"],[343,476,"#0d93e8"],[350,476,"#0d93e8"],[357,476,"#0d93e8"],[364,476,"#0d93e8"],[371,476,"#0f88d6"],[119,483,"#189ff4"],[126,483,"#189ff4"],[133,483,"#189ff4"],[140,483,"#189ff4"],[147,483,"#189ff4"],[154,483,"#189ff4"],[161,483,"#189ff4"],[168,483,"#189ff4"],[175,483,"#189ff4"],[182,483,"#189ff4"],[189,483,"#189ff4"],[196,483,"#189ff4"],[203,483,"#189ff4"],[210,483,"#189ff4"],[217,483,"#189ff4"],[224,483,"#189ff4"],[231,483,"#189ff4"],[238,483,"#189ff4"],[245,483,"#189ff4"],[252,483,"#1088d6"],[259,483,"#1088d6"],[266,483,"#1088d6"],[273,483,"#0d94e9"],[280,483,"#0d93e8"],[287,483,"#0d93e8"],[294,483,"#0d93e8"],[301,483,"#0d93e8"],[308,483,"#0d93e8"],[315,483,"#0d93e8"],[322,483,"#0d93e8"],[329,483,"#0d93e8"],[336,483,"#0d93e8"],[343,483,"#0d93e8"],[350,483,"#0d93e8"],[357,483,"#118ee0"],[126,490,"#179df2"],[133,490,"#189ff4"],[140,490,"#189ff4"],[147,490,"#189ff4"],[154,490,"#189ff4"],[161,490,"#189ff4"],[168,490,"#189ff4"],[175,490,"#189ff4"],[182,490,"#189ff4"],[189,490,"#189ff4"],[196,490,"#189ff4"],[203,490,"#189ff4"],[210,490,"#189ff4"],[217,490,"#189ff4"],[224,490,"#189ff4"],[231,490,"#189ff4"],[238,490,"#189ff4"],[245,490,"#189ff4"],[252,490,"#1088d6"],[259,490,"#1088d6"],[266,490,"#1088d6"],[273,490,"#0d93e8"],[280,490,"#0d93e8"],[287,490,"#0d93e8"],[294,490,"#0d93e8"],[301,490,"#0d93e8"],[308,490,"#0d93e8"],[315,490,"#0d93e8"],[322,490,"#0d93e8"],[329,490,"#0d93e8"],[336,490,"#0d92e7"],[343,490,"#0e8fe3"],[140,497,"#159bf0"],[147,497,"#189ff4"],[154,497,"#189ff4"],[161,497,"#189ff4"],[168,497,"#189ff4"],[175,497,"#189ff4"],[182,497,"#189ff4"],[189,497,"#189ff4"],[196,497,"#189ff4"],[203,497,"#189ff4"],[210,497,"#189ff4"],[217,497,"#189ff4"],[224,497,"#189ff4"],[231,497,"#189ff4"],[238,497,"#189ff4"],[245,497,"#189ff4"],[252,497,"#1088d6"],[259,497,"#1088d6"],[266,497,"#1088d6"],[273,497,"#0d93e8"],[280,497,"#0d93e8"],[287,497,"#0d93e8"],[294,497,"#0d93e8"],[301,497,"#0d93e8"],[308,497,"#0d94ea"],[315,497,"#0d8cde"],[322,497,"#0c95ea"],[154,504,"#19a4fb"],[161,504,"#189ff4"],[168,504,"#189ff4"],[175,504,"#189ff4"],[182,504,"#189ff4"],[189,504,"#189ff4"],[196,504,"#189ff4"],[203,504,"#189ff4"],[210,504,"#189ff4"],[217,504,"#189ff4"],[224,504,"#189ff4"],[231,504,"#189ff4"],[238,504,"#189ff4"],[245,504,"#0f93e7"],[252,504,"#1087d5"],[259,504,"#1087d5"],[266,504,"#1087d4"],[273,504,"#118cdc"],[280,504,"#0f8fe1"],[175,511,"#189ff3"],[182,511,"#189ff4"],[189,511,"#189ff4"],[196,511,"#189ff4"],[203,511,"#189ff4"],[210,511,"#189ff4"],[217,511,"#189ff4"],[224,511,"#189ff4"],[231,511,"#189ff4"],[238,511,"#189ff4"],[196,518,"#1aa9ff"],[203,518,"#189ff3"],[210,518,"#189ff4"],[217,518,"#189ff4"],[224,518,"#189ff4"],[231,518,"#189ff4"],[238,518,"#189ff4"]];
```


---

## File: examples/silent-line-opening/hyperframes.json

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

## File: examples/silent-line-opening/index.html

```html
<!doctype html>
<html lang="fa">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=1080, height=1920" />
<script src="assets/js/gsap.min.js"></script>
<script src="assets/js/dg.js"></script>
<link rel="stylesheet" href="assets/css/dg.css" />
<style>
  /* 5 s test = ANC.mp4 4.0–9.0 s, no cutout: noise waves over his real shot fall silent → the silent line opens
     into a full-motion stage in the colours of his own wall → an AirPod between noise from both sides, silent inside */
  #root { background: #27290c; --lock-word: #ffffff; --lock-tag: rgba(255,250,225,0.8); }
  .full { position: absolute; left: 0; top: 0; width: 1080px; height: 1920px; }
  #v { width: 1080px; height: 1920px; display: block; }
  /* the stage: his wall's olive (#6e5a10 → #a2912c), a mint glow like his wall light (#5ee5a3), dark olive edges */
  #stageWrap { --h: 0;
    -webkit-mask-image: linear-gradient(to bottom, transparent calc(1050px - var(--h) * 1px - 70px), #000 calc(1050px - var(--h) * 1px), #000 calc(1050px + var(--h) * 1px), transparent calc(1050px + var(--h) * 1px + 70px));
            mask-image: linear-gradient(to bottom, transparent calc(1050px - var(--h) * 1px - 70px), #000 calc(1050px - var(--h) * 1px), #000 calc(1050px + var(--h) * 1px), transparent calc(1050px + var(--h) * 1px + 70px)); }
  #stage { background:
      radial-gradient(ellipse 55% 30% at 50% 40%, rgba(94,229,163,0.55) 0%, rgba(94,229,163,0.18) 45%, rgba(94,229,163,0) 75%),
      linear-gradient(180deg, #6f6314 0%, #8f8e2d 38%, #a2912c 55%, #8a8524 75%, #3a3a10 100%); }
  #vig { background: radial-gradient(ellipse 85% 70% at 50% 45%, rgba(0,0,0,0) 55%, rgba(25,22,4,0.55) 100%); }
  #halo { position: absolute; left: 640px; top: 442px; width: 420px; height: 420px; border-radius: 50%;
          background: radial-gradient(circle, rgba(200,255,230,0.55) 0%, rgba(94,229,163,0.28) 40%, rgba(94,229,163,0) 70%); opacity: 0; }
  #pod { position: absolute; left: 0; top: 0; width: 1080px; height: 1920px; opacity: 0; }
  #pod img { position: absolute; top: 420px; height: 525px; display: block; filter: drop-shadow(0 34px 40px rgba(30,25,0,0.55)); }
  #budL { left: 330px; width: 383px; }
  .cap { position: absolute; left: 60px; right: 60px; top: 1250px; text-align: center; direction: rtl; font-family: Vazirmatn;
         font-weight: 900; font-size: 64px; line-height: 1.35; color: #fff; text-shadow: 0 3px 14px rgba(0,0,0,0.55); }
  .cap .w { display: inline-block; margin: 0 7px; position: relative; isolation: isolate; opacity: 0; }
  .cap .k { padding: 0 20px; }
  .cap .k .pill { position: absolute; inset: 6px 0 2px 0; border-radius: 16px; background: #189FF4; z-index: -1; }
</style>
</head>
<body>
<div id="root" data-composition-id="main" data-start="0" data-duration="5" data-width="1080" data-height="1920">
  <!-- his real shot, untouched, with its sound -->
  <video id="v" class="clip" src="assets/video/clip.mp4" data-start="0" data-duration="5" data-track-index="1" data-has-audio="true"></video>
  <!-- noise waves on top of him (hook), then the silent line -->
  <canvas id="nz" class="full" width="1080" height="1920"></canvas>
  <!-- the motion stage opens out of that line -->
  <div id="stageWrap" class="full">
    <div id="stage" class="full"></div>
    <div id="vig" class="full"></div>
    <div id="halo"></div>
    <canvas id="sw" class="full" width="1080" height="1920"></canvas>
    <div id="pod"><img id="budL" src="assets/img2/bud-L-straight.png" alt="AirPods Pro" /></div>
  </div>
  <canvas id="edge" class="full" width="1080" height="1920"></canvas>

  <div id="lockup"><img src="assets/img/digiato-logo-hd.png" alt="Digiato" /><div><div class="lw">دیجیاتو</div><div class="lt">رسانه نسل فردا</div></div></div>
  <div id="capWrap">
    <div class="cap" id="c1"><span class="w" data-t="-1">چه</span><span class="w" data-t="-1">مهندسی</span><span class="w" data-t="-1">خلاقانه‌ای</span><br><span class="w k" data-t="0.52"><span class="pill"></span>پنهون</span><span class="w" data-t="0.84">شده</span></div>
    <div class="cap" id="c2"><span class="w" data-t="1.12">داستان</span><span class="w" data-t="1.50">از این</span><span class="w" data-t="1.72">قراره که</span><br><span class="w" data-t="2.06">هدفون‌های</span><span class="w k" data-t="2.48"><span class="pill"></span>معمولی</span></div>
    <div class="cap" id="c3"><span class="w" data-t="3.00">صرفاً</span><span class="w k" data-t="3.66"><span class="pill"></span>سد</span><span class="w" data-t="4.00">صداهای</span><br><span class="w" data-t="4.54">اطراف</span><span class="w" data-t="4.94">می‌شن</span></div>
  </div>
</div>
<script>
  // thin layered strands, like an oscilloscope
  const R = dgRng(9), PH = []; for (let i = 0; i < 40; i++) PH.push(R() * 6.283);
  function strands(ctx, x0, x1, y, amp, t, o) {
    const { n = 7, color = "255,250,230", alpha = 0.6, jag = 1, width = 1.8, env = () => 1, glow = 10, dir = 1 } = o;
    ctx.save(); ctx.lineWidth = width; ctx.shadowColor = `rgba(${color},0.9)`; ctx.shadowBlur = glow;
    for (let s = 0; s < n; s++) {
      ctx.beginPath(); ctx.strokeStyle = `rgba(${color},${(alpha * (0.45 + 0.55 * (s % 3) / 2)).toFixed(3)})`;
      for (let x = x0; x <= x1; x += 4) {
        const u = x / 1080, e = env(x), tt = t * dir;
        const v = Math.sin(u * 23 + tt * 9 + PH[s]) * 0.55 + Math.sin(u * 61 - tt * 14 + PH[s + 7]) * 0.3 * jag
                + Math.sin(u * 137 + tt * 31 + PH[s + 14]) * 0.22 * jag + Math.sin(u * 7 + tt * 2 + s) * 0.35;
        const yy = y + v * amp * e * (0.7 + 0.3 * Math.sin(s * 1.7 + t));
        x === x0 ? ctx.moveTo(x, yy) : ctx.lineTo(x, yy);
      }
      ctx.stroke();
    }
    ctx.restore();
  }
  const nz = document.getElementById("nz").getContext("2d");
  const sw = document.getElementById("sw").getContext("2d");
  const ed = document.getElementById("edge").getContext("2d");
  const S = { calm: 0, open: 0, front: 0, quiet: 0 };
  const lerp = (a, b, k) => a + (b - a) * k;
  const MINT = "120,240,185";
  function draw(t) {
    // hook on his real shot: noise strands across his chest; "calm" flattens them into one mint line
    nz.clearRect(0, 0, 1080, 1920);
    const c = S.calm;
    if (S.open < 1) {
      const col = `${Math.round(lerp(255, 120, c))},${Math.round(lerp(250, 240, c))},${Math.round(lerp(230, 185, c))}`;
      strands(nz, 0, 1080, 1050, 230 * (1 - c) + 0.0001, t, { n: 9, color: col, alpha: lerp(0.75, 0.95, c), jag: 1 - c, glow: lerp(10, 18, c), width: lerp(2.0, 3.0, c) });
    }
    // the opening: two glowing mint lines ride the edges of the stage as it opens up and down from the silent line
    ed.clearRect(0, 0, 1080, 1920);
    if (S.open > 0 && S.open < 1) {
      const h = S.open * 1100;
      for (const y of [1050 - h, 1050 + h]) strands(ed, 0, 1080, y, 0.0001, t, { n: 2, color: MINT, alpha: 0.95 * (1 - S.open * 0.6), glow: 20, width: 3 });
    }
    // stage: noise comes from the left and the right; around the AirPod it flattens into a calm mint line
    sw.clearRect(0, 0, 1080, 1920);
    if (S.front > 0) {
      // noise comes from OUTSIDE: from the left into the left bud's outer side (its mic), from the right into the right bud;
      // between the two eartips (where your ear is) it is silent
      // like Apple's ANC picture, mirrored for the pair: bumpy noise (lumps of fine spikes) rolls in from outside to each
      // bud's mic side, and from each eartip a line leaves that wobbles a little and settles flat; the two meet in the middle
      apple(sw, t, 1, S.front, S.quiet);
    }
  }
  // side = 1: the left bud (noise from x=0 to its mic at x≈190, silence from its eartip x≈460 to the centre)
  // side = -1: the mirror for the right bud
  // one bud, straight: noise enters its outer (mic) side on the left, leaves the silicone tip on the right with no noise
  const LANE = 652, MIC = 353, TIP = 702, MID = 1080;
  function apple(ctx, t, side, front, quiet) {
    const X = (x) => side > 0 ? x : 1080 - x;              // draw in left-bud coordinates, mirror for the right
    // the noise: a travelling envelope of soft lumps, filled with fine spikes, many thin strands (white → grey)
    const head = lerp(-60, MIC, front);                       // how far the noise has arrived
    ctx.save(); ctx.shadowColor = "rgba(255,255,240,0.7)"; ctx.shadowBlur = 6;
    for (let s = 0; s < 8; s++) {
      ctx.beginPath(); ctx.lineWidth = 1.2;
      ctx.strokeStyle = `rgba(255,252,235,${(0.28 + 0.09 * (s % 4)).toFixed(3)})`;
      for (let x = 0; x <= head; x += 2) {
        const p = x - t * 210 * side * side;                   // the lumps roll toward the bud
        const lump = 0.25 + 0.95 * Math.max(0, Math.sin(p / 95 + PH[s] * 0.15)) ** 2 + 0.55 * Math.max(0, Math.sin(p / 41 + 1.3)) ** 3;
        const spike = Math.sin(x * 0.9 + t * 40 + PH[s] * 3) * 0.6 + Math.sin(x * 2.3 - t * 55 + PH[s + 9]) * 0.4;
        const taper = Math.min(1, (head - x) / 40) * Math.min(1, (MIC - x) / 70 + 0.12);
        const yy = LANE - Math.abs(spike) * 200 * lump * taper * (0.55 + 0.45 * ((s * 37) % 10) / 10) * (s % 2 ? 1 : -0.35);
        x === 0 ? ctx.moveTo(X(x), yy) : ctx.lineTo(X(x), yy);
      }
      ctx.stroke();
    }
    ctx.restore();
    // the quiet side: from the eartip a mint line leaves with a small fading wobble and settles perfectly flat
    if (quiet > 0) {
      const end = lerp(TIP, MID, quiet);
      ctx.save(); ctx.shadowColor = "rgba(120,240,185,1)"; ctx.shadowBlur = 18;
      for (let s = 0; s < 3; s++) {
        ctx.beginPath(); ctx.lineWidth = s === 0 ? 3 : 1.3; ctx.strokeStyle = `rgba(150,250,200,${s === 0 ? 0.95 : 0.55})`;
        for (let x = TIP; x <= end; x += 2) {
          const fade = Math.max(0, 1 - (x - TIP) / 70);
          const yy = LANE + Math.sin(x * 1.1 + t * 45 + s * 2) * 9 * fade * fade;
          x === TIP ? ctx.moveTo(X(x), yy) : ctx.lineTo(X(x), yy);
        }
        ctx.stroke();
      }
      ctx.restore();
    }
  }
  const tl = gsap.timeline({ paused: true });
  dgDriver(tl, 5, draw);
  tl.set(["#lockup img", "#lockup .lw", "#lockup .lt"], { opacity: 1 }, 0);   // the lockup is already on screen at 4.0 s

  // 0.52–0.97 "پنهون شده": the noise falls silent into one mint line across his chest
  tl.to(S, { calm: 1, duration: 0.45, ease: "power2.inOut" }, 0.52);
  // 1.12–1.85 the silent line opens: the motion stage grows up and down out of it (soft edges, no hard wipe)
  tl.to(S, { open: 1, duration: 0.73, ease: "power3.inOut" }, 1.12);
  tl.set("#stageWrap", { opacity: 0 }, 0); tl.set("#stageWrap", { opacity: 1 }, 1.12);
  tl.fromTo("#stageWrap", { "--h": 0 }, { "--h": 1100, duration: 0.73, ease: "power3.inOut", immediateRender: false }, 1.12);
  tl.fromTo("#stage", { scale: 1.06 }, { scale: 1, duration: 1.2, ease: "power2.out", immediateRender: false }, 1.12);
  // the AirPod arrives in the mint light
  tl.fromTo("#pod", { opacity: 0, y: 50, scale: 0.9, transformOrigin: "521px 682px", filter: "blur(8px)" },
    { opacity: 1, y: 0, scale: 1, filter: "blur(0px)", duration: 0.75, ease: "expo.out", immediateRender: false }, 1.55);
  tl.to("#pod", { scale: 1.025, duration: 1.4, ease: "sine.inOut", yoyo: true, repeat: 1 }, 2.3);
  // noise rushes in from both sides …
  tl.to(S, { front: 1, duration: 1.3, ease: "power2.out" }, 2.0);
  // … and at the AirPod it goes quiet: mint line through it, a calm halo breathes out ("سد")
  tl.to(S, { quiet: 1, duration: 0.6, ease: "sine.out" }, 3.1);
  tl.fromTo("#halo", { opacity: 0, scale: 0.6 }, { opacity: 1, scale: 1, duration: 0.7, ease: "power2.out", immediateRender: false }, 3.62);
  tl.to("#halo", { scale: 1.12, opacity: 0.75, duration: 0.6, ease: "sine.inOut", yoyo: true, repeat: 1 }, 4.3);

  // captions: words at their spoken time; a group leaves just before the next begins
  const groups = [...document.querySelectorAll(".cap")];
  groups.forEach((g, gi) => {
    [...g.querySelectorAll(".w")].forEach((w, wi) => {
      w.id = `${g.id}w${wi}`; const p = w.querySelector(".pill"); if (p) p.id = w.id + "p";
      const at = parseFloat(w.dataset.t);
      if (at < 0) tl.set(w, { opacity: 1 }, 0); else dgCaption(tl, [w.id], at, 0, p ? p.id : null, 0);
    });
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

## Only in the zip (images, fonts, models, libraries)

- `examples/layer-peel/assets/fonts/Vazirmatn-Black.woff2` (49 KB)
- `examples/layer-peel/assets/fonts/Vazirmatn-Bold.woff2` (49 KB)
- `examples/layer-peel/assets/fonts/Vazirmatn-Medium.woff2` (49 KB)
- `examples/layer-peel/assets/fonts/Vazirmatn-Regular.woff2` (49 KB)
- `examples/layer-peel/assets/img/digiato-logo-hd.png` (125 KB)
- `examples/layer-peel/assets/img/paper-texture.jpg` (674 KB)
- `examples/layer-peel/assets/js/gsap.min.js` (71 KB)
- `examples/silent-line-opening/assets/fonts/Vazirmatn-Black.woff2` (49 KB)
- `examples/silent-line-opening/assets/fonts/Vazirmatn-Bold.woff2` (49 KB)
- `examples/silent-line-opening/assets/fonts/Vazirmatn-Medium.woff2` (49 KB)
- `examples/silent-line-opening/assets/fonts/Vazirmatn-Regular.woff2` (49 KB)
- `examples/silent-line-opening/assets/img/digiato-logo-hd.png` (125 KB)
- `examples/silent-line-opening/assets/img/paper-texture.jpg` (674 KB)
- `examples/silent-line-opening/assets/img2/airpod-mics.png` (230 KB)
- `examples/silent-line-opening/assets/img2/bud-L-straight.png` (52 KB)
- `examples/silent-line-opening/assets/img2/bud-L.png` (43 KB)
- `examples/silent-line-opening/assets/img2/bud-R.png` (43 KB)
- `examples/silent-line-opening/assets/js/gsap.min.js` (71 KB)
