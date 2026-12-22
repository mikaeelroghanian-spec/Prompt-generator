# /motion-polish

> The polish bar that makes a Digiato presenter reel look finished and not templated - glass chips and cards (without backdrop-filter), blur-in entrances and blur-out exits, everything breathing after it lands, punch-ins on the presenter, one hero per scene, and the retention rule that something changes on screen every 2.5-3.5 s. Use when building or reviewing motion over a presenter, or when the user says it looks cheap, static, cluttered or "like slides".

Complete text of this skill: its SKILL.md, 0 more guide(s) and 0 code file(s). To install it with images and libraries: [motion-polish.zip](https://mikaeelroghanian-spec.github.io/Prompt-generator/skills/motion-polish.zip), unzip into the skills folder.

## SKILL.md

# Motion polish

## Glass chips and cards
```css
.chip { position:absolute; padding:8px 36px 16px; border-radius:60px; border:2px solid rgba(255,255,255,.45);
        background:rgba(14,28,90,.72);           /* translucent fill, tinted from the wall colours */
        font-family:Vazirmatn; font-weight:900; font-size:54px; color:#fff; direction:rtl; white-space:nowrap;
        box-shadow:0 16px 40px rgba(0,0,30,.5); }
.card { overflow:hidden; border-radius:34px; background:#000;
        box-shadow:0 40px 80px rgba(0,0,0,.6), 0 0 0 2px rgba(110,170,255,.55), 0 0 40px rgba(40,110,255,.45); }
```
**Never `backdrop-filter`**: on chips that start hidden it rendered as blurry rectangles. Tint the fill from the wall instead. Radius 28–60, Vazirmatn Black 52–64 px.

## Movement
- **Entrance:** blur 8–12 px → 0 with a 16–40 px move, 0.4–0.7 s, `expo.out`. Use `fromTo` with `immediateRender:false`.
- **Exit:** blur-out 0.25–0.35 s, `power2.in`.
- **After landing everything breathes:** cards scale 1 → 1.03, chips drift a few px, over seconds, `sine.inOut`. Nothing freezes.
- **Punch-in on the presenter:** 1.06–1.10, at most one per sentence, never during a transition.
- Chips appear **on the spoken word** (time from the transcript), beside the object they label, never on the face.

## Retention (Instagram)
- Something on screen is added, removed or transformed every **2.5–3.5 s**. A camera move or orbit on unchanged content doesn't count.
- One clear event at a time. Transform the hero rather than adding new objects (the failed BTC reel had ~150 random objects).
- Before rendering, list every stretch over 3.5 s without a content change and fix it.

## Instagram-safe placement
Chips, labels and props stay inside x 120–960, y 230–1450 (tall phones crop the sides; Instagram's buttons cover the right column and the bottom). Never park a chip at the very edge of the frame.

## Taste (film-taste applies)
- Persian words only on screen (brand names may stay Latin), ≥ 48 px. No English sub-labels.
- No giant background words, no grey smudges, no mirror floors.
- Lighting is logical: one top source, falloff, a contact shadow. No back light, no hard light cones.
- Colour changes are gradual.
- Real images over drawings: real logos, real product clips. Don't redraw products.
