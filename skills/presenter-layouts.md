# /presenter-layouts

> The three screen layouts for Digiato presenter reels (1080x1920) with exact pixel sizes - A the presenter full-frame with overlays beside the head, B a full-motion stage built from the presenter's own wall colours, C a split with a clip or motion on top and the presenter cropped (never cut out) in a rounded panel below - plus the lockup and caption positions and how to measure the wall. Use when planning or building any reel that mixes a talking presenter with motion graphics or clips.

Complete text of this skill: its SKILL.md, 0 more guide(s) and 0 code file(s). To install it with images and libraries: [presenter-layouts.zip](https://mikaeelroghanian-spec.github.io/Prompt-generator/skills/presenter-layouts.zip), unzip into the skills folder.

## SKILL.md

# Presenter layouts

The presenter is real footage, always. **No matting, no background removal** (the user rejected it: «دوربری خوب نشده»). Motion goes on top of the real shot, or the shot is cropped into a panel.

## Measure the wall first
```
ffmpeg -ss 1 -i presenter.mp4 -frames:v 1 f1.png   (and two more times)
```
Sample pixels around the person (corners, the band above the head), cluster, write 3–4 hex colours and their role (base, light, accent). Examples: Nano's wall `#0c1890 #052376 #04020e` (navy with electric-blue streaks); ANC's mint/olive wall; the airplane presenter's magenta/purple wall with cyan dots. The B stage and the panel edges use these, so cuts between the real shot and motion feel like one world.

## A: presenter full-frame + overlays
- Overlays sit **beside or above the head**, or across the chest band, never on the face. Find the face's y-range first.
- Typical: glass chips (`motion-polish`), product logos, a small prop, noise waves across the chest (ANC hook).
- A punch-in (scale 1.06–1.10) at most once per sentence, never during a transition.

## B: full motion on the wall-colour stage
- Background: radial gradient from the wall colours, e.g. `radial-gradient(ellipse 80% 50% at 50% 40%, #0b1240 0%, #060828 45%, #03020c 100%)`, plus slow ambient light (blurred streaks drifting a few px over seconds).
- The hero fills the frame: at least ~70 % of the width, placed in the Instagram-safe zone (x 120–960, y 230–1450). What fills the rest is decided per scene; never a small card floating on a blank page.
- 16:9 clip card ≈ 860×484 centred (x 110–970); 3:4 screen recording ≈ 690×920 centred.
- Working stage: `../soft-transitions/examples/silent-line-opening/index.html` (ANC: the silent line opens into a stage in his wall's colours).

## C: split (the default whenever a clip plays)
- **Top panel:** the clip at 860×484 (x 110–970, y ≈ 240–724), radius 34 px, a thin glowing blue edge (`0 0 0 2px rgba(110,170,255,.55), 0 0 40px rgba(40,110,255,.45)`), soft shadow.
- **Bottom panel:** the presenter **cropped** to face and upper body (≈ source y 180–1400, scaled to fill 1080 wide) in a rounded panel ≈ x 110–970, y 750–1330, **full brightness**. Never dim or blur the presenter while a clip plays.
- Both visible most of the time. A clip goes full-frame (B) only where a split can't work (a 3:4 screen recording) and at most ~2 key moments.
- Working code (the peel into a split): `../soft-transitions/examples/layer-peel/index.html`.

## Fixed positions
- **Lockup (logo + «دیجیاتو / رسانه نسل فردا") at the bottom:** centred at the **very bottom of the frame, top ≈ 1792** (the user's decision), the whole time. Use the logo file, `dg.css` (its `#lockup` sits at top 1792 by default) and the `dgLockup` helper from `digiato-templates`. Never recolour or redraw the logo.
- **Captions** (`persian-captions`): always in **empty space**, never over the presenter's face, a clip, an image or motion. In the split they sit **under the panels** (top ≈ 1385, 140 px from each side); in full motion, under the hero; with the presenter full-frame, on the empty desk area below her hands.
- The areas outside the safe zone are not empty: the background and quiet ambient motion continue there, but nothing that must be read or seen.

## Instagram's zoom (always design for it)
On tall phones Instagram zooms a 1080×1920 reel to fill the screen and crops about 100 px from each side; it also covers the top ~120 px (status bar, back/camera buttons), a column on the right (like, comment, share, save: x ≈ 870–980, y ≈ 900–1760) and the bottom from ~1500 (account name, caption, music). So:
- faces, text, logos, product shots and key objects stay inside **x 120–960, y 230–1450**;
- nothing important on the right edge of the lower half;
- check key frames with `../reel-review/scripts/ig_view.py` before rendering the full reel.

## Layer groups
Build every layout inside the layer groups the `premiere` skill describes, so the reel can be exported layer by layer. A group that crops or transforms the presenter holds its own muted copy of the presenter video.
