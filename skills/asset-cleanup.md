# /asset-cleanup

> Prepare the user's images and clips for a reel with one tested tool instead of new code each time - check real or fake transparency, cut an object off a white or black background, split several objects in one image, straighten a photographed book cover, page or screen, sharpen, flatten, and warn when a file is too small, then look at everything on the video's real background. Also finds and cuts the right seconds of a clip. Use whenever the user sends images or clips for a video, for «این عکس رو تمیز کن», «بک‌گراندشو بردار», «صافش کن», «کیفیت نداره», or when an image has a painted grey-white checkerboard.

Complete text of this skill: its SKILL.md, 0 more guide(s) and 2 code file(s). To install it with images and libraries: [asset-cleanup.zip](https://mikaeelroghanian-spec.github.io/Prompt-generator/skills/asset-cleanup.zip), unzip into the skills folder.

## SKILL.md

# Asset cleanup

The user finds or generates the images; you make them usable. Never redraw a real product or logo, never cut the presenter or a person out of a real photo unless asked, never overwrite the raw file.

Python: any Python 3 with numpy, Pillow and `opencv-contrib-python`. Below, `PREP` = `scripts/asset_prep.py` in this skill.

## Order of work
1. **Copy the raw files** to `assets/raw` with plain names. Take the largest original (Downloads and the chat images folder may both hold a copy).
2. **Inspect all of them together, on the colour of the video's background:**
   ```
   python PREP inspect assets/raw/*.png --bg 1a040c --use 300x450 --sheet _work/check.jpg
   ```
   (PowerShell does not expand `*`: pass `(Get-ChildItem assets\raw).FullName`.) `--use` is the size the object has in the 1080x1920 frame. **Open the sheet.** The report names the background type and prints what is wrong.
3. **Fix** with the table below, output to `assets/img`.
4. **Inspect the results again** and open the sheet: dirty rim, leftover shadow, missing part, mirrored writing.
5. Tell the user in one or two lines which file is too small or damaged, and give an image prompt for a new one. Don't ship a damaged cut-out.

| The report says | Do |
|---|---|
| background: alpha | It is already transparent. `cutout IN OUT.png` only crops it and cleans hidden pixels. **Never rebuild the transparency** (it destroyed the moon) and never `.convert("RGB")` (black or noisy areas) |
| plain white / black | `cutout IN OUT.png --long 1400`. Object eaten: move `--thr` towards the background (white: higher, black: lower). Background or shadow left: the other way, or raise `--sat`. White between legs or in a handle: `--open-holes` |
| full, but you see a plain background | the border is uneven: `cutout --bg white` or `--bg black`, tune `--thr` |
| FAKE TRANSPARENCY | `python scripts/remove_checkerboard.py in.png out.png`, add `--hull` when the object's own light parts get eaten |
| several separate objects | `split IN assets/img/part` gives `part-1.png`, `part-2.png`… left to right |
| SMALL / TOO SMALL | use it small, or ask for a bigger one. Enlarging and sharpening adds no detail |
| looks soft | open it at 100 % before deciding: smooth things (a candle, skin) score low too |

## Straighten a cover, page or screen
```
python PREP grid IN _work/grid.jpg                       # open it, read the four corners
python PREP warp IN assets/img/cover.jpg --corners 392,172 1478,165 1478,1782 412,1680 --size 1100x1570
```
Corners in the order top-left, top-right, bottom-right, bottom-left; a wrong order is refused because it would come out mirrored. Keep the corners just inside the object. `--size` in the object's real proportions and not larger than the photo holds. Then `sharpen` lightly if it is shown small.

`flatten IN OUT.jpg --paper e4d4aa` puts a transparent image on a plain colour (a texture for a 3D object).

## Limits, tested
- A soft floor shadow on a white background does not come off cleanly under furniture or between table legs. Try `--thr`/`--open-holes` once or twice, then ask for a transparent PNG instead of retouching by hand.
- Objects that touch each other cannot be split. Hair and fur keep a slightly hard rim.
- Taking printed text out of a photographed page leaves ghosts; draw the page in code instead.
- A photo of a real person pasted on a graphic background often looks fake: propose another treatment.

## Screenshots and logos
- Remove names, accounts, photos, family, Wi-Fi names and addresses. Raw private files are named `*-PRIVATE.*` and never used in a video. Status bar 9:41, full signal, battery 80.
- Logos: crop to the ink only. No recolour, no redraw.

## In a three.js scene
Draw the image into a canvas first and use that as the texture. After building the object, check that the writing is not mirrored (`visual-check` does it automatically).

## Clips
1. Contact sheet: `ffmpeg -i demo.mp4 -vf "fps=1,scale=320:-1,tile=6x5" sheet_%02d.png`, and look at it.
2. Pick the second that shows exactly what the sentence says. Avoid loading screens and blurry waits.
3. Cut, silent, 30 fps: `ffmpeg -ss A -to B -i demo.mp4 -an -r 30 -c:v libx264 -crf 16 -pix_fmt yuv420p footage/cuts/<name>.mp4` (`setpts=0.5*PTS` when the action is slow).
4. Real files in the project folder: the HyperFrames renderer does not follow links.

## When an image must be generated
One separate copyable English prompt per file, with the file name, ending in: `single object, centered, fully visible, no text, no logo, no shadow, isolated on a transparent background, PNG, high resolution, long side at least 1500 px`. The user generates it, you clean it.


---

## File: scripts/asset_prep.py

```python
#!/usr/bin/env python3
"""Checks and prepares the user's images for a reel. Needs numpy, Pillow, OpenCV.

  inspect  FILES... [--bg 1a040c] [--use 300x450] [--sheet check.jpg]   what is wrong with each file + a sheet on the real background
  cutout   IN OUT.png [--bg auto|alpha|white|black] [--thr N] [--sat N] [--keep 0.02] [--open-holes] [--long N]
  split    IN OUTPREFIX [--min 0.02]                                    several objects in one image -> one file each
  flatten  IN OUT.jpg [--paper e4d4aa]                                  put a transparent image on a plain colour (never .convert("RGB"))
  grid     IN OUT.jpg [--step 100]                                      coordinate grid, to read the corners off
  warp     IN OUT --corners x,y x,y x,y x,y --size WxH                  straighten a photographed cover, page or screen (TL TR BR BL)
  sharpen  IN OUT [--amount 0.8] [--radius 2]                           for a texture that is shown small

The raw file is never overwritten: IN and OUT must differ."""
import argparse, os, sys
import cv2
import numpy as np
from PIL import Image, ImageDraw, ImageFont


def load(p):
    return Image.open(p).convert("RGBA")


def hexrgb(h):
    h = h.lstrip("#")
    return tuple(int(h[i:i + 2], 16) for i in (0, 2, 4))


def save(im, out, src=None):
    if src and os.path.abspath(src).lower() == os.path.abspath(out).lower():
        sys.exit("OUT is the raw file: choose another name")
    os.makedirs(os.path.dirname(os.path.abspath(out)), exist_ok=True)
    if out.lower().endswith((".jpg", ".jpeg")):
        if im.mode == "RGBA" and np.asarray(im)[..., 3].min() < 255:
            sys.exit("this image has transparency: use flatten, or save as .png")
        im.convert("RGB").save(out, quality=95)
    else:
        im.save(out)
    print(f"-> {out}  {im.size[0]}x{im.size[1]}")


def clean_hidden(a):
    """Transparent pixels often carry black or noise. Give them the colour of the nearest solid pixel, so scaling never makes a dark edge."""
    solid = a[..., 3] > 200
    if solid.all() or not solid.any():
        return a
    _, lab = cv2.distanceTransformWithLabels((~solid).astype(np.uint8), cv2.DIST_L2, 5, labelType=cv2.DIST_LABEL_PIXEL)
    ys, xs = np.nonzero(solid)
    lut = np.zeros((lab.max() + 1, 3), np.uint8)
    lut[lab[ys, xs]] = a[ys, xs, :3]
    out = a.copy()
    hid = a[..., 3] < 3
    out[hid, :3] = lut[lab[hid]]
    return out


def border(a):
    return np.concatenate([a[0], a[-1], a[:, 0], a[:, -1]])


def background_kind(a):
    """alpha (real transparency) | white | black | checker | full (a picture that fills its frame)"""
    if (a[..., 3] < 10).mean() > 0.01:
        return "alpha"
    b = border(a)[:, :3].astype(int)
    lum, sat = b.mean(1), b.max(1) - b.min(1)
    light = (lum > 170) & (sat < 14)
    if light.mean() > 0.9:
        v = lum[light]
        hi, lo = (v > 248).mean(), ((v > 180) & (v < 242)).mean()
        return "checker" if hi > 0.2 and lo > 0.2 else "white"
    if ((lum < 22).mean()) > 0.9:
        return "black"
    return "full"


def parts(mask, min_share):
    n, lab, st, _ = cv2.connectedComponentsWithStats(mask.astype(np.uint8), connectivity=8)
    if n < 2:
        return lab, []
    big = st[1:, cv2.CC_STAT_AREA].max()
    ids = [i for i in range(1, n) if st[i, cv2.CC_STAT_AREA] >= min_share * big]
    return lab, sorted(ids, key=lambda i: st[i, cv2.CC_STAT_LEFT])


def sharpness(im):
    """share of detail lost when the image is halved and doubled again: a really sharp image loses a lot, an enlarged one almost nothing"""
    g = np.asarray(im.convert("L"), np.float32)
    if min(g.shape) < 16:
        return 0.0
    h, w = g.shape
    s = cv2.resize(cv2.resize(g, (w // 2, h // 2), interpolation=cv2.INTER_AREA), (w, h), interpolation=cv2.INTER_CUBIC)
    m = np.asarray(im)[..., 3] > 200
    m = cv2.erode(m.astype(np.uint8), np.ones((7, 7), np.uint8)) > 0
    if m.sum() < 100:
        return 0.0
    return float(np.abs(g - s)[m].mean() / (g[m].std() + 1e-3) * 100)


def do_inspect(o):
    use = tuple(int(v) for v in o.use.lower().split("x")) if o.use else None
    cells = []
    for f in o.files:
        raw = Image.open(f)
        im = raw.convert("RGBA")
        a = np.asarray(im)
        k = background_kind(a)
        W, H = im.size
        notes = []
        obj = im
        if k == "alpha":
            m = a[..., 3] > 12
            ys, xs = np.nonzero(m)
            if len(ys) == 0:
                print(f"\n{f}\n   EMPTY: fully transparent"); continue
            obj = im.crop((int(xs.min()), int(ys.min()), int(xs.max()) + 1, int(ys.max()) + 1))
            hid = a[..., 3] < 3
            rim = hid & (cv2.dilate((a[..., 3] > 100).astype(np.uint8), np.ones((9, 9), np.uint8)) > 0)
            if rim.sum() > 50 and np.abs(a[rim][:, :3].astype(int) - clean_hidden(a)[rim][:, :3]).mean() > 25:
                notes.append("NOISE UNDER THE TRANSPARENCY: never use .convert('RGB') on it; run cutout or flatten")
            if (xs.min() == 0) + (ys.min() == 0) + (xs.max() == W - 1) + (ys.max() == H - 1) and (a[..., 3] > 200)[[0, -1]].mean() + (a[..., 3] > 200)[:, [0, -1]].mean() > 0.02:
                notes.append("the object touches the image edge: part of it may be missing")
            lab, ids = parts(a[..., 3] > 40, 0.05)
            if len(ids) > 1:
                notes.append(f"{len(ids)} separate objects: split it if they are used one by one")
        elif k == "checker":
            notes.append("FAKE TRANSPARENCY (painted checkerboard): run remove_checkerboard.py")
        elif k in ("white", "black"):
            notes.append(f"plain {k} background: run cutout if the object must stand on something else")
        ow, oh = obj.size
        sh = sharpness(obj)
        if max(ow, oh) < 700:
            notes.append(f"SMALL: long side {max(ow, oh)} px, show it at {int(max(ow, oh) / 1.3)} px or less")
        if sh < 2.0:
            notes.append(f"looks soft (detail {sh:.1f}): probably enlarged or blurred, look at it at 100%")
        if use:
            r = max(use[0] / ow, use[1] / oh)
            notes.append(f"at {use[0]}x{use[1]} it is scaled x{r:.2f}" + (" -> TOO SMALL, it will be blurry" if r > 0.85 else ""))
        print(f"\n{f}\n   {W}x{H} {raw.mode} {raw.format} | background: {k} | object {ow}x{oh} | detail {sh:.1f}")
        for n in notes:
            print("   -", n)
        cells.append((os.path.basename(f), obj, k, bool([n for n in notes if n.split()[0].isupper()])))
    if o.sheet and cells:
        cw, ch, cols = 420, 470, min(4, len(cells))
        rows = (len(cells) + cols - 1) // cols
        t = Image.new("RGB", (cols * cw, rows * ch), hexrgb(o.bg))
        d = ImageDraw.Draw(t)
        for i, (n, im, k, bad) in enumerate(cells):
            x, y = (i % cols) * cw, (i // cols) * ch
            c = im.copy()
            c.thumbnail((cw - 30, ch - 60), Image.LANCZOS)
            t.paste(c, (x + (cw - c.width) // 2, y + 40 + (ch - 60 - c.height) // 2), c)
            d.text((x + 12, y + 10), f"{n} [{k}]", fill=(255, 110, 90) if bad else (255, 255, 255), font=ImageFont.load_default(18))
            d.rectangle((x, y, x + cw - 1, y + ch - 1), outline=(110, 90, 90))
        t.save(o.sheet, quality=92)
        print(f"\nsheet -> {o.sheet}  (open it: is any writing mirrored, any edge dirty, anything missing?)")


def do_cutout(o):
    im = load(o.inp)
    a = np.asarray(im).copy()
    k = background_kind(a) if o.bg == "auto" else o.bg
    print("background:", k)
    if k == "checker":
        sys.exit("painted checkerboard: use remove_checkerboard.py")
    if k == "full":
        sys.exit("no plain background found. Use the picture whole, or name it with --bg white|black")
    if k == "alpha":
        lab, ids = parts(a[..., 3] > 2, o.keep)
        near = cv2.dilate(np.isin(lab, ids).astype(np.uint8), np.ones((5, 5), np.uint8)) > 0
        a[~near, 3] = 0
    else:
        rgb = a[..., :3].astype(np.float32)
        lum, sat = rgb.mean(2), rgb.max(2) - rgb.min(2)
        bl, bs = border(lum[..., None])[:, 0], border(sat[..., None])[:, 0]
        if k == "white":
            thr, st_ = o.thr or max(120, np.percentile(bl, 2) - 28), o.sat or min(34, np.percentile(bs, 98) + 9)
            cand = (lum > thr) & (sat < st_)
        else:
            thr, st_ = o.thr or min(70, np.percentile(bl, 98) + 8), 0
            cand = lum < thr
        print(f"threshold {thr:.0f}" + (f", saturation under {st_:.0f}" if st_ else "") + "  (change with --thr / --sat if the object is eaten or background is left)")
        _, lab = cv2.connectedComponents(cand.astype(np.uint8), connectivity=4)
        edge = np.setdiff1d(np.unique(border(lab[..., None])), [0])
        fg = ~(np.isin(lab, edge) & cand)
        l2, ids = parts(fg, o.keep)
        fg = np.isin(l2, ids)
        if o.open_holes:
            holes = cand & ~np.isin(lab, edge)
            cnt = np.bincount(lab[holes]) if holes.any() else np.zeros(1)
            fg &= ~np.isin(lab, np.nonzero(cnt > 0.002 * fg.sum())[0])
        else:
            holes = cand & ~np.isin(lab, edge)
            cnt = np.bincount(lab[holes]) if holes.any() else np.zeros(1)
            big = np.nonzero(cnt > 0.002 * fg.sum())[0]
            if len(big):
                print(f"note: {len(big)} {k} area(s) inside the object were KEPT (between legs, in a handle: add --open-holes)")
        # soft edge: the background colour that is mixed into the rim is taken out again
        al = cv2.GaussianBlur(cv2.erode(fg.astype(np.uint8) * 255, np.ones((3, 3), np.uint8)), (0, 0), 0.9).astype(np.float32) / 255
        b0 = 255.0 if k == "white" else 0.0
        rim = (al > 0.02) & (al < 0.98)
        rgb[rim] = np.clip((rgb[rim] - b0 * (1 - al[rim])[:, None] * 0.6) / (1 - 0.6 * (1 - al[rim]))[:, None], 0, 255)
        a[..., :3] = rgb.astype(np.uint8)
        a[..., 3] = (al * 255).astype(np.uint8)
    if (a[..., 3] > 12).sum() == 0:
        sys.exit("nothing left: change --thr")
    a = clean_hidden(a)
    ys, xs = np.nonzero(a[..., 3] > 2)
    out = Image.fromarray(a, "RGBA").crop((max(0, int(xs.min()) - 3), max(0, int(ys.min()) - 3), int(xs.max()) + 4, int(ys.max()) + 4))
    if o.long and max(out.size) > o.long:
        s = o.long / max(out.size)
        out = Image.fromarray(clean_hidden(np.asarray(out.resize((round(out.width * s), round(out.height * s)), Image.LANCZOS))), "RGBA")
    save(out, o.out, o.inp)


def do_split(o):
    im = load(o.inp)
    a = np.asarray(im)
    if background_kind(a) != "alpha":
        sys.exit("run cutout first: split needs real transparency")
    lab, ids = parts(a[..., 3] > 40, o.min)
    if len(ids) < 2:
        sys.exit("only one object found (parts that touch cannot be split)")
    own = np.stack([cv2.distanceTransform((lab != i).astype(np.uint8), cv2.DIST_L2, 5) for i in ids]).argmin(0)
    for j in range(len(ids)):
        p = a.copy()
        p[own != j, 3] = 0
        ys, xs = np.nonzero(p[..., 3] > 12)
        save(Image.fromarray(clean_hidden(p), "RGBA").crop((int(xs.min()), int(ys.min()), int(xs.max()) + 1, int(ys.max()) + 1)), f"{o.prefix}-{j + 1}.png", o.inp)


def do_flatten(o):
    im = load(o.inp)
    t = Image.new("RGBA", im.size, hexrgb(o.paper) + (255,))
    t.alpha_composite(im)
    save(t.convert("RGB"), o.out, o.inp)


def do_grid(o):
    im = load(o.inp)
    t = Image.new("RGBA", im.size, (60, 60, 60, 255))
    t.alpha_composite(im)
    d = ImageDraw.Draw(t)
    f = ImageFont.load_default(max(14, im.width // 70))
    for x in range(0, im.width, o.step):
        d.line((x, 0, x, im.height), fill=(255, 0, 0) if x % (o.step * 5) == 0 else (0, 220, 90), width=1)
        d.text((x + 3, 2), str(x), fill=(255, 255, 0), font=f)
    for y in range(0, im.height, o.step):
        d.line((0, y, im.width, y), fill=(255, 0, 0) if y % (o.step * 5) == 0 else (0, 220, 90), width=1)
        d.text((3, y + 2), str(y), fill=(255, 255, 0), font=f)
    save(t.convert("RGB"), o.out, o.inp)


def do_warp(o):
    q = np.float32([[float(v) for v in c.split(",")] for c in o.corners])
    w, h = (int(v) for v in o.size.lower().split("x"))
    side = np.linalg.norm(q - np.roll(q, -1, 0), axis=1)
    cross = [float(np.cross(np.append(q[(i + 1) % 4] - q[i], 0), np.append(q[(i + 2) % 4] - q[(i + 1) % 4], 0))[2]) for i in range(4)]
    if min(cross) < 0:
        sys.exit("corner order is wrong: it would come out mirrored or folded. Give top-left, top-right, bottom-right, bottom-left")
    print(f"photographed size about {max(side[0], side[2]):.0f}x{max(side[1], side[3]):.0f}")
    if w > 1.3 * max(side[0], side[2]):
        print("note: the output is larger than the photo holds, it adds no detail")
    a = clean_hidden(np.asarray(load(o.inp)))
    r = cv2.warpPerspective(a, cv2.getPerspectiveTransform(q, np.float32([[0, 0], [w, 0], [w, h], [0, h]])), (w, h), flags=cv2.INTER_LANCZOS4, borderMode=cv2.BORDER_REPLICATE)
    if (r[..., 3] < 128).mean() > 0.001:
        print("note: transparent pixels inside the result: move the corners inwards")
    if o.out.lower().endswith((".jpg", ".jpeg")):
        r[..., 3] = 255
    save(Image.fromarray(r, "RGBA"), o.out, o.inp)


def do_sharpen(o):
    a = np.asarray(load(o.inp)).copy()
    f = a[..., :3].astype(np.float32)
    a[..., :3] = np.clip(f + o.amount * (f - cv2.GaussianBlur(f, (0, 0), o.radius)), 0, 255).astype(np.uint8)
    save(Image.fromarray(a, "RGBA"), o.out, o.inp)


def main():
    p = argparse.ArgumentParser(description=__doc__, formatter_class=argparse.RawDescriptionHelpFormatter)
    s = p.add_subparsers(dest="cmd", required=True)
    c = s.add_parser("inspect"); c.add_argument("files", nargs="+"); c.add_argument("--bg", default="1a040c"); c.add_argument("--use"); c.add_argument("--sheet"); c.set_defaults(fn=do_inspect)
    c = s.add_parser("cutout"); c.add_argument("inp"); c.add_argument("out"); c.add_argument("--bg", default="auto", choices=["auto", "alpha", "white", "black"]); c.add_argument("--thr", type=float); c.add_argument("--sat", type=float); c.add_argument("--keep", type=float, default=0.02); c.add_argument("--open-holes", action="store_true", help="also remove background areas enclosed by the object (between legs, inside a handle)"); c.add_argument("--long", type=int); c.set_defaults(fn=do_cutout)
    c = s.add_parser("split"); c.add_argument("inp"); c.add_argument("prefix"); c.add_argument("--min", type=float, default=0.02); c.set_defaults(fn=do_split)
    c = s.add_parser("flatten"); c.add_argument("inp"); c.add_argument("out"); c.add_argument("--paper", default="e4d4aa"); c.set_defaults(fn=do_flatten)
    c = s.add_parser("grid"); c.add_argument("inp"); c.add_argument("out"); c.add_argument("--step", type=int, default=100); c.set_defaults(fn=do_grid)
    c = s.add_parser("warp"); c.add_argument("inp"); c.add_argument("out"); c.add_argument("--corners", nargs=4, required=True); c.add_argument("--size", required=True); c.set_defaults(fn=do_warp)
    c = s.add_parser("sharpen"); c.add_argument("inp"); c.add_argument("out"); c.add_argument("--amount", type=float, default=0.8); c.add_argument("--radius", type=float, default=2.0); c.set_defaults(fn=do_sharpen)
    o = p.parse_args()
    o.fn(o)


if __name__ == "__main__":
    main()
```


---

## File: scripts/remove_checkerboard.py

```python
#!/usr/bin/env python3
"""Remove a fake transparency checkerboard baked into a PNG/JPG and write a real transparent PNG.

Usage: python remove_checkerboard.py in.png out.png [--tol 20] [--hull] [--feather 1.0]

How: the two checker colours are read from the image border; every pixel close to them that is CONNECTED
to the border is background (so white parts inside the object stay). Small specks are dropped.
--hull keeps everything inside the main object's convex hull (use when the object's own light parts touch
its outline and got eaten). Always check the result on a dark background.
Needs numpy and Pillow (scipy is used if installed, otherwise a slower pure-numpy fill).
"""
import argparse
from collections import Counter

import numpy as np
from PIL import Image, ImageDraw, ImageFilter


def border_colours(a):
    b = np.concatenate([a[0], a[-1], a[:, 0], a[:, -1]]).astype(int)
    q = [tuple((c // 8) * 8) for c in b]
    top = [np.array(c) + 4 for c, _ in Counter(q).most_common(2)]
    return top


def connected_to_border(cand):
    try:
        from scipy import ndimage
        lab, _ = ndimage.label(cand)
        edge = np.unique(np.concatenate([lab[0], lab[-1], lab[:, 0], lab[:, -1]]))
        edge = edge[edge > 0]
        return np.isin(lab, edge)
    except ImportError:
        bg = np.zeros_like(cand)
        bg[0], bg[-1], bg[:, 0], bg[:, -1] = cand[0], cand[-1], cand[:, 0], cand[:, -1]
        while True:
            d = bg.copy()
            d[1:] |= bg[:-1]; d[:-1] |= bg[1:]; d[:, 1:] |= bg[:, :-1]; d[:, :-1] |= bg[:, 1:]
            d &= cand
            if (d == bg).all():
                return bg
            bg = d


def main():
    ap = argparse.ArgumentParser()
    ap.add_argument("inp"); ap.add_argument("out")
    ap.add_argument("--tol", type=float, default=20)
    ap.add_argument("--hull", action="store_true")
    ap.add_argument("--feather", type=float, default=1.0)
    a = ap.parse_args()

    im = Image.open(a.inp).convert("RGB")
    arr = np.asarray(im).astype(int)
    cols = border_colours(arr)
    cand = np.zeros(arr.shape[:2], bool)
    for c in cols:
        cand |= np.sqrt(((arr - c) ** 2).sum(-1)) < a.tol
    bg = connected_to_border(cand)
    fg = ~bg

    # drop specks, keep real parts (> 0.2 % of the biggest part)
    try:
        from scipy import ndimage
        lab, n = ndimage.label(fg)
        if n:
            sizes = ndimage.sum(fg, lab, range(1, n + 1))
            keep = [i + 1 for i, s in enumerate(sizes) if s >= 0.002 * sizes.max()]
            fg = np.isin(lab, keep)
    except ImportError:
        pass

    mask = Image.fromarray((fg * 255).astype(np.uint8))
    mask = mask.filter(ImageFilter.MaxFilter(3)).filter(ImageFilter.MinFilter(3))   # close 1-px gaps
    if a.hull:
        ys, xs = np.nonzero(np.asarray(mask) > 0)
        pts = sorted(set(zip(xs.tolist(), ys.tolist())))
        def cross(o, p, q): return (p[0]-o[0])*(q[1]-o[1]) - (p[1]-o[1])*(q[0]-o[0])
        lower, upper = [], []
        for p in pts:
            while len(lower) >= 2 and cross(lower[-2], lower[-1], p) <= 0: lower.pop()
            lower.append(p)
        for p in reversed(pts):
            while len(upper) >= 2 and cross(upper[-2], upper[-1], p) <= 0: upper.pop()
            upper.append(p)
        hull = Image.new("L", mask.size, 0)
        ImageDraw.Draw(hull).polygon(lower[:-1] + upper[:-1], fill=255)
        mask = hull
    if a.feather > 0:
        mask = mask.filter(ImageFilter.GaussianBlur(a.feather))
    out = im.convert("RGBA")
    out.putalpha(mask)
    bbox = mask.getbbox()
    if bbox:
        out = out.crop(bbox)
    out.save(a.out)
    print(f"checker colours: {[tuple(int(x) for x in c) for c in cols]}  kept {fg.mean() * 100:.1f}% of pixels  -> {a.out}")


if __name__ == "__main__":
    main()
```
