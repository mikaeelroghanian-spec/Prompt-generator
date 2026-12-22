# /visual-check

> Look at a render or snapshot the way the user will, BEFORE showing it to them - every object at 100 %, mirrored or blurry pictures found automatically against the original files, things in front of the presenter's face, text leaving its box, objects cut by the frame or hidden behind another one, all compared with the user's own rules. Use after every snapshot or render and before giving the user any video or frame, and for «چک کن بعد بده», «خودت نگاه کن», «برعکسه», «بی کیفیته», «بیرون زده». It checks the picture's content; video-check measures the file, reel-review writes the FIX list.

Complete text of this skill: its SKILL.md, 0 more guide(s) and 1 code file(s). To install it with images and libraries: [visual-check.zip](https://mikaeelroghanian-spec.github.io/Prompt-generator/skills/visual-check.zip), unzip into the skills folder.

## SKILL.md

# Visual check

Small contact sheets hide the faults the user sees at once on a phone. On the Yalda hook the user found all of these in renders that had already been «checked»: a mirrored book cover, a blurry cover, verses leaving their column, the moon half behind a curtain, a page leaf in front of the mouth, curtains that did not look like cloth. So: big pictures, one object at a time, one question at a time.

Python: any Python 3 with numpy, Pillow and `opencv-contrib-python`. `VC` = `scripts/visual_check.py` in this skill. It works on an `.mp4` and on a single `.png/.jpg` frame, and only reads the project.

## 1. List what can go wrong
From the composition, write down each object, text and picture, and the seconds where it: appears, is at its largest, turns or opens, leaves. Those seconds are the ones to check, not an even spread.

## 2. Run the automatic tests
Run them at the same time; each takes seconds.
```
python VC match v.mp4 --ref assets/img/cover.jpg assets/img/moon.png --at 1.2,1.4,1.6
python VC face  v.mp4 --out _work/face.jpg
```
- `match` finds each original in the frames. **MIRRORED** = the picture is flipped: fix the texture. **ENLARGED** = it will look blurry: get a bigger file or show it smaller. «cut by the frame» and «outside the safe zone» = decide whether that is intended. «mirror unclear» = a symmetric picture: look at its writing. Fast or turning objects are found in few frames, so give `--at` the moments it faces the camera; without `--at` it samples every 0.5 s.
- NOT FOUND is not a pass. Smooth pictures (moon), folded cloth and strongly turned objects are not recognised: check those by eye.
- `face` prints moments when something may be in front of the face, and writes a strip. Orange or red cells: open and judge. A pass under 0.3 s during a move is allowed, anything longer is not. **Look at the strip even when nothing is printed.**

## 3. Look
```
python VC look v.mp4 --at 1.4,2.2,3,8,10 --out _work/look
python VC crop v.mp4 --box cover@1.4:360,940,350,370 page@2.2:230,920,640,460 --out _work/crop.jpg
```
`look` gives the top and bottom half of each moment at 100 % and an overview with the Instagram-safe zone in yellow. `crop` enlarges single objects. Open every file. For each object answer:

| Question | Typical fault |
|---|---|
| Can I read the writing, in the right direction? | mirrored texture, letters joined wrongly |
| Is all text inside its box, column or page, and clear of other text? | verses out of the column, label touching a number |
| Is it as sharp as the presenter? | small file enlarged |
| Is it whole? | cut by the frame, half behind a curtain or panel |
| Does it cover the face, or a word? | a leaf, card or prop that stays |
| Does it look like the real thing? | cloth without folds, phone like paper, battery like a cylinder |
| Does anything poke through or float? | pages through the cover, a coloured bar in the gutter, no shadow |
| Is it washed out, or dirty at the rim? | too much glow, white halo of a bad cut-out |
| Is its word being spoken now? | an object the narration does not name |

Also check five frames around each fast move (`--at` 0.04 s apart), because faults in a turn last only a few frames.

## 4. Compare with the user's rules
`../scenario-director/references/rules.md` is the list. Run `../scenario-director/scripts/check_text.py` on the files that hold on-screen text (joined ye, vowel marks) and `../scenario-director/scripts/smooth.py` on the mp4 (frozen stretch, jump).

## 5. Fix, then check that moment again
Fix every fault you would expect the user to mention; check only the changed moments again. Then show it. Tell the user plainly what you could not judge (sound by ear, taste) and any fault you left, with its second. Never write «چک شد» for something you only saw in a small sheet.

When the user still finds a fault, add its question to the table above (and to `rules.md` if it is general).


---

## File: scripts/visual_check.py

```python
#!/usr/bin/env python3
"""Looks at a rendered reel (or snapshot images) the way the user does: big, object by object. Needs numpy, OpenCV.

  look   VIDEO --at 1.2,3,5.5 --out DIR            each moment at 100 %: top half, bottom half, plus one overview with the Instagram-safe zone
  crop   VIDEO --box NAME@T:x,y,w,h ... --out F    named objects cut out at 100 % and enlarged x2, on one sheet
  match  VIDEO --ref IMG ... --at 1,2,3 | --every 0.5   finds each original image in the frames: MIRRORED? enlarged (blurry)? cut by the frame? out of the safe zone?
  face   VIDEO [--every 0.2] --out F.jpg           where the presenter's face is missing or covered, with a strip of face crops to look at

VIDEO may also be a .png/.jpg frame (times are ignored). Times are seconds. Exit code 1 when match finds a fault."""
import argparse, os, sys
import cv2
import numpy as np

SAFE = (120, 230, 960, 1450)
F = cv2.FONT_HERSHEY_SIMPLEX


def write(p, im):
    os.makedirs(os.path.dirname(os.path.abspath(p)), exist_ok=True)
    cv2.imencode(os.path.splitext(p)[1] or ".jpg", im, [cv2.IMWRITE_JPEG_QUALITY, 92])[1].tofile(p)
    print("->", p)


def read(p, flag=cv2.IMREAD_COLOR):
    im = cv2.imdecode(np.fromfile(p, np.uint8), flag)
    if im is None:
        sys.exit("cannot read " + p)
    return im


class Src:
    def __init__(self, p):
        if not os.path.exists(p):
            sys.exit("no such file: " + p)
        self.still = read(p) if p.lower().endswith((".png", ".jpg", ".jpeg", ".webp")) else None
        if self.still is None:
            self.cap = cv2.VideoCapture(p)
            self.fps = self.cap.get(cv2.CAP_PROP_FPS) or 30
            self.n = int(self.cap.get(cv2.CAP_PROP_FRAME_COUNT))
            self.dur = self.n / self.fps
        else:
            self.dur, self.fps, self.n = 0, 30, 1

    def at(self, t):
        if self.still is not None:
            return self.still.copy()
        self.cap.set(cv2.CAP_PROP_POS_FRAMES, min(self.n - 1, max(0, round(t * self.fps))))
        ok, f = self.cap.read()
        if not ok:
            sys.exit(f"no frame at {t} s (video is {self.dur:.2f} s)")
        return f

    def steps(self, every):
        """(t, frame) in order, decoding once"""
        if self.still is not None:
            yield 0.0, self.still.copy(); return
        k = max(1, round(every * self.fps))
        self.cap.set(cv2.CAP_PROP_POS_FRAMES, 0)
        for i in range(self.n):
            if not self.cap.grab():
                return
            if i % k == 0:
                ok, f = self.cap.retrieve()
                if ok:
                    yield i / self.fps, f


def times(o, s):
    return [float(x) for x in o.at.split(",")] if o.at else ([0.0] if s.still is not None else [])


def label(im, txt, x=10, y=34, c=(255, 255, 255)):
    cv2.putText(im, txt, (x, y), F, 0.9, (0, 0, 0), 5, cv2.LINE_AA)
    cv2.putText(im, txt, (x, y), F, 0.9, c, 2, cv2.LINE_AA)


def do_look(o):
    s, over = Src(o.video), []
    for t in times(o, s):
        f = s.at(t)
        h, w = f.shape[:2]
        for part, y in (("top", 0), ("bottom", h // 2)):
            write(os.path.join(o.out, f"{t:06.2f}-{part}.jpg"), f[y:y + h // 2])
        g = cv2.resize(f, (1080, round(h * 1080 / w)))
        cv2.rectangle(g, SAFE[:2], SAFE[2:], (0, 255, 255), 3)
        label(g, f"{t:.2f} s", y=60)
        over.append(cv2.resize(g, None, fx=0.4, fy=0.4, interpolation=cv2.INTER_AREA))
    for i in range(0, len(over), 4):
        write(os.path.join(o.out, f"overview-{i // 4 + 1}.jpg"), np.hstack(over[i:i + 4]))


def do_crop(o):
    s, cells = Src(o.video), []
    for b in o.box:
        try:
            name, rest = b.split("@"); t, r = rest.split(":"); x, y, w, h = (int(float(v)) for v in r.split(","))
        except ValueError:
            sys.exit(f"write a box as NAME@T:x,y,w,h, not {b}")
        f = s.at(float(t))
        c = f[max(0, y):y + h, max(0, x):x + w]
        if c.size == 0:
            sys.exit(f"box outside the frame: {b}")
        k = min(2.0, 900 / max(c.shape[:2]))
        c = cv2.resize(c, None, fx=k, fy=k, interpolation=cv2.INTER_CUBIC if k > 1 else cv2.INTER_AREA)
        c = cv2.copyMakeBorder(c, 46, 8, 8, 8, cv2.BORDER_CONSTANT, value=(40, 40, 40))
        label(c, f"{name} {t}s x{k:.1f}")
        cells.append(c)
    H = max(c.shape[0] for c in cells)
    write(o.out, np.hstack([cv2.copyMakeBorder(c, 0, H - c.shape[0], 0, 0, cv2.BORDER_CONSTANT, value=(40, 40, 40)) for c in cells]))


def ref_image(p, side=1000):
    im = read(p, cv2.IMREAD_UNCHANGED)
    if im.ndim == 2:
        im = cv2.cvtColor(im, cv2.COLOR_GRAY2BGR)
    mask = None
    if im.shape[2] == 4:
        a = im[..., 3]
        ys, xs = np.nonzero(a > 40)
        im = im[ys.min():ys.max() + 1, xs.min():xs.max() + 1]
        mask = (im[..., 3] > 200).astype(np.uint8) * 255
        al = im[..., 3:].astype(np.float32) / 255
        im = (im[..., :3] * al + 60 * (1 - al)).astype(np.uint8)
    full = max(im.shape[:2])
    k = min(1.0, side / full)
    g = cv2.cvtColor(cv2.resize(im, None, fx=k, fy=k, interpolation=cv2.INTER_AREA), cv2.COLOR_BGR2GRAY)
    return g, None if mask is None else cv2.resize(mask, (g.shape[1], g.shape[0]), interpolation=cv2.INTER_NEAREST), k


def fit(sift, a, b):
    """inliers and homography from reference features a to frame features b"""
    if a[1] is None or b[1] is None or len(a[0]) < 8 or len(b[0]) < 8:
        return 0, None
    m = [p[0] for p in cv2.BFMatcher().knnMatch(a[1], b[1], k=2) if len(p) == 2 and p[0].distance < 0.75 * p[1].distance]
    if len(m) < 8:
        return 0, None
    A = np.float32([a[0][i.queryIdx].pt for i in m]); B = np.float32([b[0][i.trainIdx].pt for i in m])
    H, ok = cv2.findHomography(A, B, cv2.RANSAC, 5.0)
    if H is None:
        return 0, None
    # points must be spread over distinct places, or it is a repeated ornament
    return len({(int(x) // 4, int(y) // 4) for x, y in B[ok.ravel() > 0]}), H


def do_match(o):
    s = Src(o.video)
    sift = cv2.SIFT_create(3000)
    refs = []
    for p in o.ref:
        g, m, k = ref_image(p)
        fg = cv2.flip(g, 1)
        fm = None if m is None else cv2.flip(m, 1)
        refs.append((os.path.basename(p), g, k, sift.detectAndCompute(g, m), sift.detectAndCompute(fg, fm)))
    seq = ((t, s.at(t)) for t in times(o, s)) if o.at or s.still is not None else s.steps(o.every)
    rows = {r[0]: [] for r in refs}
    for t, f in seq:
        fh, fw = f.shape[:2]
        fk = sift.detectAndCompute(cv2.cvtColor(f, cv2.COLOR_BGR2GRAY), None)
        for name, g, k, n, fl in refs:
            i1, H1 = fit(sift, n, fk)
            i2, H2 = fit(sift, fl, fk)
            best, H = (i1, H1) if i1 >= i2 else (i2, H2)
            if best < o.min or H is None:
                continue
            h, w = g.shape
            q = cv2.perspectiveTransform(np.float32([[[0, 0], [w, 0], [w, h], [0, h]]]), H)[0]
            area = cv2.contourArea(q)
            if not cv2.isContourConvex(q.astype(np.float32)) or area < 40 * 40 or area > 6 * fw * fh or cv2.contourArea(q, True) <= 0:
                continue
            notes = []
            if max(i1, i2) > 2 * min(i1, i2) + 6:
                if i2 > i1: notes.append("MIRRORED")
            else:
                notes.append("mirror unclear (symmetric picture): look")
            scale = float(np.sqrt(area / (w * h))) * k
            if scale > 1.15: notes.append(f"ENLARGED x{scale:.2f}, will look blurry")
            x0, y0, x1, y1 = q[:, 0].min(), q[:, 1].min(), q[:, 0].max(), q[:, 1].max()
            u = 1080 / fw
            if x0 < -4 or y0 < -4 or x1 > fw + 4 or y1 > fh + 4: notes.append("cut by the frame")
            elif x0 * u < SAFE[0] - 6 or x1 * u > SAFE[2] + 6 or y0 * u < SAFE[1] - 6 or y1 * u > SAFE[3] + 6: notes.append("outside the safe zone")
            rows[name].append((t, best, f"{x0:.0f},{y0:.0f} {x1 - x0:.0f}x{y1 - y0:.0f}", scale, notes))
    bad = False
    for name, r in rows.items():
        print(f"\n{name}: " + (f"found in {len(r)} frame(s)" if r else "NOT FOUND (absent, too small, strongly turned, or a smooth picture without detail): check by eye"))
        last = None
        for t, n, box, sc, notes in r:
            if notes != last or o.at:
                print(f"   {t:6.2f} s  box {box}  scale x{sc:.2f}  {n} points  " + ("; ".join(notes) or "ok"))
            last = notes
            bad |= any(x.isupper() or x.startswith("ENLARGED") for x in notes)
    sys.exit(1 if bad else 0)


def do_face(o):
    s = Src(o.video)
    cc = [cv2.CascadeClassifier(cv2.data.haarcascades + n) for n in ("haarcascade_frontalface_default.xml", "haarcascade_profileface.xml")]
    rec = []
    for t, f in s.steps(o.every):
        k = 480 / f.shape[1]
        g = cv2.equalizeHist(cv2.cvtColor(cv2.resize(f, None, fx=k, fy=k), cv2.COLOR_BGR2GRAY))
        b = None
        for c in cc:
            d = c.detectMultiScale(g, 1.1, 6, minSize=(50, 50))
            if len(d):
                b = tuple(int(v / k) for v in max(d, key=lambda r: r[2] * r[3])); break
        rec.append((t, b, None))
        if True:   # keep only the face crop
            h, w = f.shape[:2]
            last = b or next((r[1] for r in reversed(rec[:-1]) if r[1]), None)
            if last:
                x, y, a, c_ = last; m = a // 3
                cr = f[max(0, y - m):min(h, y + c_ + m), max(0, x - m):min(w, x + a + m)]
                cr = cv2.resize(cr, (190, 190), interpolation=cv2.INTER_AREA)
            else:
                cr = cv2.resize(f, (190, 190), interpolation=cv2.INTER_AREA)
            cv2.rectangle(cr, (0, 0), (189, 189), (90, 90, 90) if b else (0, 0, 255), 4)
            cv2.putText(cr, f"{t:.1f}", (8, 180), F, 0.6, (0, 0, 0), 4); cv2.putText(cr, f"{t:.1f}", (8, 180), F, 0.6, (255, 255, 255), 1)
            rec[-1] = (t, b, cr)
    # a card or prop over the face: this crop differs from the crops around it (the detector alone can miss it)
    small = [cv2.resize(cv2.GaussianBlur(r[2], (0, 0), 6)[25:165, 25:165], (14, 14)).astype(np.float32) for r in rec]
    odd = []
    for i in range(len(small)):
        near = [small[j] for j in range(max(0, i - 6), min(len(small), i + 7)) if j != i]
        if near and rec[i][1]:
            d = float(np.abs(small[i] - np.median(near, axis=0)).mean())
            if d > o.odd: odd.append((rec[i][0], d)); cv2.rectangle(rec[i][2], (4, 4), (185, 185), (0, 200, 255), 4)
    for t, d in odd:
        print(f"   {t:.1f} s: something may be in front of the face (difference {d:.0f}) -> look at this cell")
    got = sum(1 for r in rec if r[1])
    print(f"face found in {got} of {len(rec)} samples")
    gaps, st = [], None
    for t, b, _ in rec + [(rec[-1][0] + o.every, (0,), None)]:
        if b is None and st is None: st = t
        if b is not None and st is not None:
            if t - st > 0.3: gaps.append((st, t))
            st = None
    for a, b in gaps:
        print(f"   no face {a:.1f}-{b:.1f} s: covered, turned away, or not on screen -> look at these cells")
    if o.out:
        c = [r[2] for r in rec]
        for p in range(0, len(c), 80):
            q = c[p:p + 80]
            q += [np.zeros_like(c[0])] * (-len(q) % 8)
            write(o.out if len(c) <= 80 else "{0}-{2}{1}".format(*os.path.splitext(o.out), p // 80 + 1), np.vstack([np.hstack(q[i:i + 8]) for i in range(0, len(q), 8)]))


def main():
    p = argparse.ArgumentParser(description=__doc__, formatter_class=argparse.RawDescriptionHelpFormatter)
    sp = p.add_subparsers(dest="cmd", required=True)
    c = sp.add_parser("look"); c.add_argument("video"); c.add_argument("--at"); c.add_argument("--out", required=True); c.set_defaults(fn=do_look)
    c = sp.add_parser("crop"); c.add_argument("video"); c.add_argument("--box", nargs="+", required=True); c.add_argument("--out", required=True); c.set_defaults(fn=do_crop)
    c = sp.add_parser("match"); c.add_argument("video"); c.add_argument("--ref", nargs="+", required=True); c.add_argument("--at"); c.add_argument("--every", type=float, default=0.5); c.add_argument("--min", type=int, default=14); c.set_defaults(fn=do_match)
    c = sp.add_parser("face"); c.add_argument("video"); c.add_argument("--every", type=float, default=0.2); c.add_argument("--out"); c.add_argument("--odd", type=float, default=26); c.set_defaults(fn=do_face)
    o = p.parse_args()
    if o.cmd == "look" and not o.at and not o.video.lower().endswith((".png", ".jpg", ".jpeg", ".webp")):
        p.error("look needs --at")
    o.fn(o)


if __name__ == "__main__":
    main()
```
