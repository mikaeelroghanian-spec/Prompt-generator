# /smooth-ui-promo

> Build a silky-smooth app / product UI promo in HyperFrames, learned from a measured reference (one continuous camera, no hard cuts, motion blur on every move, blur-focus text, typing with a caret, icon-to-search-bar morphs, cards rising with a 3D tilt, a dashed path the camera follows from card to card, zoom-out to a connected map of cards, everything collapsing into the logo, seamless loop). Optional "sketch -> result" split layout. Use for "نرم و تمیز", smooth transitions, app/website/product promos, UI walkthroughs, "like the Google Maps / Drawing to Opus video".

Complete text of this skill: its SKILL.md, 0 more guide(s) and 0 code file(s). To install it with images and libraries: [smooth-ui-promo.zip](https://mikaeelroghanian-spec.github.io/Prompt-generator/skills/smooth-ui-promo.zip), unzip into the skills folder.

## SKILL.md

# Smooth UI promo (measured style)

Reference: `C:\claude\references\smooth-motion-reel\` (contact sheets `dense_*.jpg` at 6 fps with timestamps, `motion.txt` motion profile, `stylepack\` look). Render with `/hyperframes` (read its SKILL.md first; follow its render contract and work loop). Prefer the registry blocks named below over hand-building: search them with `/hyperframes-registry`.

## What makes it feel smooth (measured, keep these numbers)

1. **One continuous camera. Zero hard cuts.** Every change is a move, morph, blur or zoom. The last beat flows back into the first, so the reel loops seamlessly.
2. **Never fully still.** Motion is present ~60% of the time; holds last 1.0-1.5 s (final logo hold 2 s). During any hold, keep a slow push-in (scale 1.00 -> 1.04 over the hold) or a drifting parallax so the frame breathes.
3. **Motion blur on every fast move.** Sharpness drops to ~60% mid-move and snaps back to 100% exactly at the settle. Blur is directional (along the move: vertical for scrolls and rises, horizontal for pans), peak 12-18 px at 1080 width, zero at rest. Registry: `motion-blur`, `transitions-blur`.
4. **Beat ~1.5 s.** Arrival moves 0.45-0.6 s; camera travel between objects 0.6-0.8 s; whip/zoom transitions 0.25-0.35 s.
5. **Eases.** Arrivals `power3.out` / `expo.out`; camera pans `power2.inOut`; exits and collapses `power3.in` / `expo.in` (0.35-0.45 s); card settles `back.out(1.3)` with a tiny overshoot. Nothing linear except the typing.
6. **Text never pops.** Enter with a focus pull: blur 10 px -> 0 + opacity 0 -> 1 + y 12 px -> 0 in 0.35 s (`blur-in`, `focus-blur-resolve`, `soft-blur-in`). Exit upward with blur (`blur-out-up`). Typed lines use a blinking caret at 20-24 characters per second (`typewriter`, `typed-prompt`, `caret-swap`).
7. **Morph, don't swap.** One element becomes the next: app icon -> rounded tile -> search pill (`icon-morph-beat`, `morph-swap`, `card-resize`); logo pin -> wordmark lockup.

## Beat template (14-16 s, 9:16), adapt the content

| t (s) | Beat | How | Registry / technique |
|---|---|---|---|
| 0.0-0.8 | App list scrolls up fast and decelerates onto the hero app | vertical motion blur, `power3.out` | `scroll-feed`, `motion-blur` |
| 0.8-1.4 | Other rows blur and fade, hero row stays | stagger 0.03 s | `focus-swap` |
| 1.4-2.6 | Headline types in ("Where to next?") with the app icon; slow push-in | caret, 22 cps | `typewriter`, `caret-swap` |
| 2.6-3.0 | Headline whips up with blur, icon remains centre | 0.3 s `power3.in` | `blur-out-up` |
| 3.0-3.8 | Icon tile morphs into a search bar, query types | morph 0.4 s, then typing | `icon-morph-beat`, `typed-prompt` |
| 4.0-5.0 | Search bar lifts away; first result card rises from below with blur, rotateX 10 deg -> 0, settles | `back.out(1.3)` | `split-tilt-cards`, `motion-blur` |
| 5.2-8.6 | From the card corner a blue dot draws a dashed curve; camera follows it to the next card; repeat 3x (about 1.2 s each) | path draw 0.3 s, pan 0.7 s `power2.inOut` | `svg-line-draw-loader`, `offset-path-traveler`, `pan-stations`, `arc-motion-path` |
| 9.0-9.8 | Zoom out: all cards visible, linked by curved lines, slight perspective drift | 0.4 s whip zoom then ease | `parallax-unzoom`, `ui-focus-zoom` |
| 10.2-10.9 | Logo pin appears centre; cards and lines are sucked into it | `expo.in` 0.45 s, scale -> 0 toward pin | `zoom-through-transition` |
| 11.0-13.0 | Pin slides left, wordmark blurs in, tagline types; hold 2 s with push-in | | `logo-brand-close`, `titlecard-lockup`, `typewriter` |
| 13.0-15.0 | Lockup lifts with blur and the app list scrolls back in = loop | same motion as 0.0 | `scroll-feed` |

## Look

- Background: light lavender-white with a soft radial vignette (centre `#fbfbfc`, edges `#e4e2ea`), never flat white. Optional outer frame on near-black `#050604` (the reference's split layout).
- Cards: radius 18-24 px, white, soft layered shadow (`0 2px 6px rgba(40,30,70,.06), 0 24px 48px rgba(40,30,70,.12)`), real photos, a small blue pill button.
- Accent: one brand blue (Google-like `#1a73e8`) for typed text, dots and connector lines; body grey `#5f6368`. Saturation stays low everywhere except photos and app icons.
- Type: a clean geometric sans (Google Sans feel: Inter, Manrope; Persian: Vazirmatn or Peyda), medium weight, generous tracking on small labels.

## Optional "sketch -> result" layout (the reference format)

Left: a small white card titled "Drawing" showing a hand-drawn wireframe of the current beat (draw with `/ink-doodle` style strokes or the user's real sketch). Right: the large lavender screen with the polished beat, a small brand label above it. When the beat changes, the sketch changes with a quick pixelate/blur dissolve 0.2 s (`grid-pixelate-wipe`). Bottom: one caption line with one keyword in the accent colour. Leave this layout out for a plain full-screen promo.

## Sound

Soft whoosh on every whip and pan, key ticks while typing, a light pop when a card lands, airy pad or minimal beat underneath; mix to -14 LUFS (`/better-sfx`, `/media-use`).

## Check before delivery

- `npx hyperframes check` (watch `dead_stretch` and `line_unread`) and `snapshot --review`: every seam strip should show blur growing then resolving, never a jump.
- No frame is fully static for more than 1.5 s except the final lockup.
- The last frame matches the first for a clean loop.
- Render with `-w 2` (low RAM on this machine).
