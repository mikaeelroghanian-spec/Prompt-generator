# /reel-review

> Review a rendered Digiato presenter reel against its build spec and the user's taste, with frame sheets, transition strips and loudness numbers, then write a precise FIX-n.md (each problem with its time and an exact fix in px, seconds, colours and words) plus a "don't touch" list and a short Persian prompt for the build chat. Use when the user sends a render, says "ویدیو رو ببین", "نظرت چیه", "اینجاش مشکل داره", or before delivering any reel.

Complete text of this skill: its SKILL.md, 0 more guide(s) and 1 code file(s). To install it with images and libraries: [reel-review.zip](https://mikaeelroghanian-spec.github.io/Prompt-generator/skills/reel-review.zip), unzip into the skills folder.

## SKILL.md

# Reel review

## 1. Look (you can't judge motion from one still)
```
ffmpeg -i v.mp4 -vf "fps=1,scale=270:-1,tile=8x4" sheet_%02d.png            # the whole reel, 1 frame/s
ffmpeg -ss <t-0.5> -t 1.2 -i v.mp4 -vf "fps=5,scale=270:-1,tile=6x1" tr_<t>.png   # each transition
ffmpeg -ss <t> -i v.mp4 -frames:v 1 full_<t>.png                              # full frames at key moments
```
Open every sheet. Note the time of each issue.

## 2. Check, in this order
1. **The presenter:** never cut out, nothing on the face, not darkened while a clip shows (unless the spec says).
2. **Retention:** list every stretch > 3.5 s with no content change (a camera move alone doesn't count).
3. **Transitions:** start on pauses (compare with the transcript), soft, one family, no flash or mid-word cut.
4. **Captions:** compare word by word with the script (the user caught wrong words at 24, 47, 51, 57 s in one reel). Not over a clip, the face or the lockup. ≤ 2 lines.
5. **Layout:** the hero's size and position match the spec; nothing half-covered or overlapping; no empty bands; no floating small cards on a blank page; anchor points right (a label beside the object, a bubble's tail at the mouth).
6. **Brand:** the logo unchanged, the lockup at the very bottom (top ≈ 1792), Persian text ≥ 48 px. Captions in empty space only (under the panels), never over a face, a clip or motion.
6b. **Instagram view:** `python scripts/ig_view.py v.mp4 --at <6-10 key times> --out ig.png`. Nothing important in a shaded edge or under a red Instagram zone (cropped sides on tall phones, status bar, icon column, name/caption area).
7. **Artifacts:** rectangles from `backdrop-filter`, hard edges, seams, boxes in clouds, colours drifting (e.g. clouds turning purple when they must stay dark).
8. **Clips:** the right moment of each clip lands on its spoken word, not inside a crossfade.
8b. **Upload quality:** `ffprobe` → h264, yuv420p, 1080×1920, 30 fps, bt709, video bitrate 12–16 Mbps (render with `--video-bitrate 14M`; a 4.6 Mbps render looked blurry after Instagram's re-encode, soft gradients suffer most).
9. **Sound** (numbers, you can't hear): `ffmpeg -i v.mp4 -af ebur128=peak=true -f null -` → integrated about −14 LUFS, true peak ≤ −1 dBTP. If stems exist, music 18–20 dB under the voice wherever she/he speaks. List 5 moments for the user to check by ear.

## 3. Write FIX-n.md
```
# <reel>: FIX-<n> (on renders/<reel>-v<k>.mp4)
## Don't touch (approved)
- <scenes, transitions, timings the user liked: leave byte-for-byte>
## Fixes
| # | time | what is wrong | exact fix |
|---|---|---|---|
| 1 | 47.2 | caption says «بلوتوس» | use «بلوتوث» from the script; timing unchanged |
## Then
- snapshot each fixed moment and 5 frames around it; render to v<k+1> with -w 2; re-export changed Premiere layers.
```
Example from a real project: `../reel-director/references/example-fix-bluetooth.md`.

Then a short Persian prompt (≤ 10 lines) in one copyable block for the build chat.

## Tone with the user
Say first what works, then the problems in order of importance, then your recommendation. If the user's request would hurt the video, say so once, plainly.


---

## File: scripts/ig_view.py

```python
#!/usr/bin/env python3
"""Show frames of a 1080x1920 reel the way Instagram shows them on a tall phone.

Usage:
  python ig_view.py reel.mp4 --at 1.5,7,12.4 --out ig_check.png
  python ig_view.py frame.png --out ig_check.png

For each frame it draws, side by side:
  left  - the full frame with the edges a tall phone crops (shaded) and the Instagram-safe box (green)
  right - the phone view: the crop applied and Instagram's own buttons/text zones in red
Anything important that touches a shaded or red area will be cut or covered on Instagram.
Measured on 2026-12-12 from a real Digiato reel on an iPhone, plus a margin for taller phones.
"""
import argparse
import subprocess
import tempfile
from pathlib import Path

from PIL import Image, ImageDraw

W, H = 1080, 1920
SIDE = 100                      # cropped on each side on tall phones (52 px measured, 100 for 20:9 phones)
SAFE = (120, 230, 960, 1450)    # x0, y0, x1, y1: keep text, logos, faces and key objects inside
UI = [                          # Instagram's overlays, in frame pixels (conservative)
    ("status bar", (0, 0, W, 120)),
    ("back / camera", (100, 140, 230, 215)),
    ("back / camera", (850, 140, 980, 215)),
    ("like, comment, share, save", (870, 900, 980, 1760)),
    ("name, caption, music", (100, 1500, 860, 1920)),
]


def frames(src, times):
    p = Path(src)
    if p.suffix.lower() in (".png", ".jpg", ".jpeg", ".webp"):
        return [("image", Image.open(p).convert("RGB").resize((W, H)))]
    out = []
    with tempfile.TemporaryDirectory() as tmp:
        for t in times:
            f = Path(tmp) / f"f{t}.png"
            subprocess.run(["ffmpeg", "-v", "error", "-y", "-ss", str(t), "-i", str(p), "-frames:v", "1",
                            "-vf", f"scale={W}:{H}", str(f)], check=True)
            out.append((f"{t}s", Image.open(f).convert("RGB")))
    return out


def panel(img, label):
    full = img.copy().convert("RGBA")
    ov = Image.new("RGBA", (W, H), (0, 0, 0, 0))
    d = ImageDraw.Draw(ov)
    d.rectangle([0, 0, SIDE, H], fill=(0, 0, 0, 150))
    d.rectangle([W - SIDE, 0, W, H], fill=(0, 0, 0, 150))
    d.rectangle(SAFE, outline=(40, 220, 90, 255), width=6)
    full = Image.alpha_composite(full, ov)

    phone = img.copy().convert("RGBA")
    ov2 = Image.new("RGBA", (W, H), (0, 0, 0, 0))
    d2 = ImageDraw.Draw(ov2)
    for _, box in UI:
        d2.rectangle(box, fill=(255, 40, 40, 90), outline=(255, 40, 40, 220), width=3)
    phone = Image.alpha_composite(phone, ov2).crop((SIDE, 0, W - SIDE, H))

    gap = 40
    canvas = Image.new("RGB", (W + gap + phone.width, H + 70), (24, 24, 30))
    canvas.paste(full.convert("RGB"), (0, 70))
    canvas.paste(phone.convert("RGB"), (W + gap, 70))
    ImageDraw.Draw(canvas).text((10, 20), f"{label}   left: frame (shaded = cropped, green = safe)   right: phone view (red = Instagram UI)",
                                fill=(230, 230, 230))
    return canvas


def main():
    ap = argparse.ArgumentParser()
    ap.add_argument("src")
    ap.add_argument("--at", default="1")
    ap.add_argument("--out", default="ig_check.png")
    ap.add_argument("--scale", type=float, default=0.35)
    a = ap.parse_args()
    times = [float(x) for x in a.at.split(",")]
    panels = [panel(img, lab) for lab, img in frames(a.src, times)]
    pw, ph = panels[0].size
    sheet = Image.new("RGB", (pw, ph * len(panels)), (24, 24, 30))
    for i, p in enumerate(panels):
        sheet.paste(p, (0, i * ph))
    sheet = sheet.resize((int(sheet.width * a.scale), int(sheet.height * a.scale)))
    sheet.save(a.out)
    print("written:", a.out)


if __name__ == "__main__":
    main()
```
