# /btc-gold-explainer

> Build a dark-gold crypto/security explainer reel in HyperFrames in the exact motion language of the measured reference (4669088_0.mp4) - a 3D gold Bitcoin coin as the main character (falls, shatters, rides the price chart), one continuous world with only 3-5 hard cuts, vertical whip-blur transitions, objects that recede flat onto a dot-lattice floor and stay, crisp rebuilt tweet/source cards with a rolling date, a self-built TradingView-style chart on a tilted glass panel, and a crash sequence where the coin falls with the candles while a red % counter, zoom-out time bracket and liquidation streaks play. Captions top-centre, word-by-word, key word in a blue Figma-style selection box. Use for /btc-gold-explainer, Bitcoin / crypto / encryption / quantum / AI-security explainers, "like the bitcoin coin video".

Complete text of this skill: its SKILL.md, 1 more guide(s) and 0 code file(s). To install it with images and libraries: [btc-gold-explainer.zip](https://mikaeelroghanian-spec.github.io/Prompt-generator/skills/btc-gold-explainer.zip), unzip into the skills folder.

## SKILL.md

# BTC gold explainer (measured from the reference)

Reference: `%USERPROFILE%\Downloads\4669088_0.mp4` (720x1280, 30 fps, 108.5 s, -14.1 LUFS).
Full analysis: `C:\claude\references\crypto-reference` (sheets, dense, motion.txt, transcript).
Measured close frames are in this skill's `ref\` folder. **Open the sheet for a scene before building it**, and
compare your render against it side by side. Never open the video itself again (it costs credit); the sheets are enough.

Engine: `/hyperframes` (read it first). 3D: Three.js inside HyperFrames with the hf-seek protocol (deterministic,
time-driven, no `requestAnimationFrame` clock). Output 1080x1920, 30 fps. Render with `-w 1` or `-w 2` (7.4 GB RAM).

## 1. Look (measured)
- Background: near-black, warm. Hook shot: `linear-gradient(166deg, #0c0907, #2f241a)` with a warm top light pool.
  Info scenes: flat `#0b0a0b` / `#08070a`. Corners darker (vignette ~0.1 of centre).
- Floor: dark glossy plane with soft reflection of the objects (reflection 15-25 %, blurred). Objects always stand
  on or float just above it.
- Dot-lattice world (from 46 s on): a perspective 3D grid of thin lines with small glowing dots at intersections,
  going to a vanishing point, warm white dots `#e8dcc8` at 30-60 % opacity; slowly drifts.
- Floating dust: 40-80 tiny specks, slow drift, slight bokeh near camera.
- Gold: coin `#d9a441` base, highlights `#ffe7a3`, shadows `#6b4410`; metalness 1, roughness 0.25-0.35, warm
  key light from top-left, bloom on highlights (threshold 0.8, strength 0.6).
- Accent colours: hex/private key green `#3ddc84` (terminal mono), public key white, attack/crack red `#ff4a3d`
  with glow, candles green `#2ebd85` / red `#f6465d`, price tag red `#e8384f`, selection-box blue `#4c8dff`.
- Fonts: UI and labels Inter / Manrope; hex and code JetBrains Mono; Persian Vazirmatn.
- Labels: 22-26 px grey-white text with a thin 1 px leader line to the object (e.g. `quantum computer` /
  `(dilution refrigerator)` in smaller grey under it). Every object that matters gets a label like this.

## 2. Captions (signature)
- Top-centre, baseline at about **18.5 % of the height** (y ≈ 355 px on 1920), max 2 lines, centred.
- Size: measured 43 px on 720 wide = **about 64 px on 1080** (Vazirmatn Bold for Persian).
- Words appear one at a time on the voice: the new word comes in white (opacity 0→1 + blur 6→0 px in 0.12 s);
  earlier words of the same line turn grey `#8c8c8c`; soft dark shadow ~2 px. Line clears when its phrase ends.
- **Key word box**: one per sentence. Around the word: 2 px stroke `#4c8dff`, fill `rgba(18,30,70,0.6)`, corner
  radius 3 px, padding 4x8 px, two small handles (7 px circles, white fill, blue stroke) at top-left and
  bottom-right corners. It snaps on in 0.1 s (scale 1.08→1). Persian: RTL, the box hugs the Persian word.

## 3. Camera and transitions (measured; only 5 hard cuts in 108 s)
Something changes every 1.3 s on average. Never a slide; always one world.
| id | what | timing |
|---|---|---|
| W1 vertical whip | old scene shoots up/down with heavy vertical motion blur, new scene arrives from the other side, a small inset card is **carried across** (stays in its corner) | 0.4-0.5 s (35.0-35.5 s, 64.1-64.3 s) |
| W2 recede to floor | the current panel tilts flat (rotateX 0→75°), shrinks and settles onto the lattice floor where it stays as a prop; the next card pops above it | 1.0 s power2.inOut (46.6-47.4 s) |
| W3 card pop | card scale 0.92→1, y +20→0, opacity 0→1 | 0.2 s back.out(1.4) |
| W4 whip out sideways | card leaves right with horizontal blur, next element already there | 0.25 s (51.0-51.4 s) |
| W5 crash push | camera rams into an object (fragment) with radial blur → next scene | 0.3 s (4.3-4.6 s) |
| W6 zoom-out with blur | camera pulls back to show a longer time range, motion blur during the move | 0.4 s (74.6-75.0 s) |
| W7 light sweep | a diagonal light band sweeps across a glass panel once after it lands | 0.4 s |
| W8 flare line | a thin horizontal anamorphic light line sweeps across at a key level (price) | 0.2 s |
| W9 material swap | 3D object turns to x-ray / wireframe behind a horizontal scan line ("does not exist yet") | 0.3 s (38.0 s) |
Camera on every hold: slow push 1.00→1.04 or a slight drift; handheld micro-jitter 0.3 % is in the reference.

## 4. Scene recipes

### R1 Coin hook (ref 01, 0-4.4 s)
1. 0.0-0.6 s: gold coin falls toward the camera spinning (edge-on → face), motion blur.
2. 0.6 s: lands. A second coin already lies on the floor in the foreground (sharp, closer).
3. 0.8 s: **shatter** into 10-14 thick Voronoi chunks; the broken side faces glow orange-red `#ff5a2a` (hot
   edges), sparks burst (additive points, 0.4 s), grey dust cloud spreads low and fades over 1.2 s.
4. 1.0-4.2 s: chunks settle on the floor in a loose row, slow push in; depth of field keeps the front coin sharp.
5. 4.3 s: W5 crash push into a chunk → next scene.
Build: procedural coin (CylinderGeometry with bevel, ₿ and ring text embossed via canvas normal/bump map, reeded
edge from a stripe normal map). Chunks: Voronoi polygons of the disc, each ExtrudeGeometry with the coin texture
on the faces and an emissive orange material on the side faces. Physics is keyframed (no runtime physics).

### R2 Coin as the explainer object (sheets 1-2 of crypto-reference)
The coin keeps coming back as the thing everything is explained on: a label is printed on the coin face
(`lock` with a hex strip across the coin), the private key glows green inside the coin, the coin flips to show
the other side, the coin sits on a dark pedestal next to the "new lock" block at the end. Use it in at least
every second scene.

### R3 Quantum / curve with carried inset (ref 02, 33-38 s)
- Elliptic-curve card: tilted 3D grid of white points with arc paths, `secp256k1` title, parameter lines that
  type on one per 0.25 s, a real PDF page standing behind it.
- W1 vertical whip to a gold dilution-refrigerator chandelier (3D, gold plates + copper coils + cables),
  the point-grid card **carried across** as an inset bottom-left.
- Counter `8 hops to G` counts 8→5→2→0 while a red path draws hop by hop on the inset (0.15 s per hop, red glow);
  a hex string under it scrambles and resolves to the green private key; a green ring lands on point G.
- W9 material swap at the end.

### R4 Tweet / source card (ref 03-04, 46-53 s)
- **Rebuild the post as HTML, never a screenshot**: white card, radius 14 px, width 86 % of frame, avatar 44 px,
  name bold 26 px, handle grey 22 px, X logo top-right, 2 lines of the real post text 26 px ending in "…".
- Enters with W3 above the receded previous panel (W2).
- Under it, the date **rolls**: digits scroll fast from an older date to the real date and lock (0.5 s,
  e.g. `November 18, 2022` → `November 29, 2026` → `November 30, 2026`), white bold 34 px.
- Then the card shrinks to 70 % and lifts while the company wordmark appears above it (white, letter-spaced);
  a **source row** types on bottom-left: logo mark + 2 lines (`an unreleased internal` / key word in accent) +
  publication name small grey.
- Leaves with W4; the next visual (red zigzag attack path over the lattice floor) is already drawing.

### R5 Self-built chart on a glass panel (ref 05, 63.9-65 s)
- W1 whip lands on a TradingView-style panel **built in HTML/canvas** (not a screenshot): header (pair, interval,
  exchange), candle area, right price axis, right sidebar with the big live price, volume bars.
- Panel is tilted (rotateY -12°, rotateX 6°), sits on the reflective floor, a second blurred panel behind it.
- W7 light sweep across it once; the live price ticks every 0.15 s (58,939 → 58,933); slow push in.
- Data: **real OHLC data**, e.g. Binance public API
  `https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=1h&startTime=<ms>&endTime=<ms>`.
  Never invent prices; write the source and date range in the build log.

### R6 Crash with the coin (ref 06-07, 69-78 s) - the money shot
1. Hard cut to the chart full-frame, flat, black background, candles only, right price axis with round levels.
2. The gold coin (3D render, slightly tilted) **sits on the last candle** and rides the price.
3. W8 flare line sweeps along the current price level; red price tag on the axis.
4. Candles draw forward one by one (0.08-0.12 s each), the coin falls with them with motion blur, red candles glow
   (bloom), a big red counter bottom-left counts `-0%` → `-5%` → `-12%` with the price (Inter ExtraBold 110 px).
   Time bracket under the drop (`Thu, Dec 3`) with a thin line.
5. W6 zoom-out: the view jumps out to the multi-year range, a white line runs from the earlier low to the new
   low with a bracket label (`2 years, 4 months`), start and end dates, price tag `50,855`.
6. Back in: a dollar counter counts up to the liquidation total (`$981,037,037` → `$1,000,000,000+`); white
   speed streaks shoot right from the falling candles (liquidations), a `Live Liquidations` list scrolls on the
   left (rows: pair, price, amount green), a bracket `4 hours`. The coin lies at the bottom, small.
All numbers from real sources; if a number is not sourced, leave it out.

### R7 Explainer cards (sheets 2, 5)
Mono hex cards (green private key, white public key with `33 bytes` label, `x G` operator), transaction card,
"bitcoin signatures / websites / bank cards" trio cards with a red crack line running through them, big number
`2^128` with the full digits beside it. Each card enters with W3, gets a label with a leader line, then becomes a
prop for the next idea (shrinks, recedes, or is carried as an inset).

## 5. Rules
- Retention: something is added, removed or transformed every 1.3-3 s; never more than 3.5 s without a change.
  Camera moves alone do not count.
- One clear event at a time. The previous object stays (receded, inset or behind) so the world keeps continuity.
- No glassmorphism stacks, no generic stock, no invented numbers or quotes. Source cards use the real text.
- Audio: narration untouched (soxr 48 kHz once). Music bed 18-20 dB under the voice with ducking. 15-25 soft
  SFX at about -20 dB only on: coin impact and shatter, whips, card pops, counters landing, the crash. Master:
  limiter then two-pass loudnorm I=-14, TP=-1, AAC 320k.

## 6. Staged build (low credit)
1. Still frame of R1 (coin + chunks + floor + light) for look approval.
2. Render the first 15 s next to `ref\01-coin-hook_0-4s.png`; fix only what differs.
3. Build scenes in narration order; after each 20-30 s, a 2 fps sheet beside the matching `ref\` sheet.
4. Final render `-w 2`, then `/video-check`.


---

## File: NOT-INCLUDED.md

# Files left out of the public copy

The skill's method and code are complete. Put your own file with the same name in the same place before you render an example that uses it.

- `btc-gold-explainer/ref/01-coin-hook_0-4s.png`: frames of somebody else's reference video
- `btc-gold-explainer/ref/02-quantum-whip_33-38s.png`: frames of somebody else's reference video
- `btc-gold-explainer/ref/03-recede-and-tweet_46-48s.png`: frames of somebody else's reference video
- `btc-gold-explainer/ref/04-tweet-source-zigzag_48-53s.png`: frames of somebody else's reference video
- `btc-gold-explainer/ref/05-chart-panel-whip_63-65s.png`: frames of somebody else's reference video
- `btc-gold-explainer/ref/06-chart-coin-intro_69-70s.png`: frames of somebody else's reference video
- `btc-gold-explainer/ref/07-crash_69-77s.png`: frames of somebody else's reference video
- `btc-gold-explainer/ref/08-cards-to-chart_61-67s.png`: frames of somebody else's reference video
