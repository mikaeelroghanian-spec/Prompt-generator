# /persian-captions

> Word-by-word Persian captions for Digiato presenter reels - the exact words of the script (never Whisper's spelling) timed from the Whisper transcript with scripts/align_captions.py, grouped into short captions, styled white with a soft shadow and one key word in a blue pill, placed at chest height and never over a clip, the face or the lockup; also writes the SRT for Premiere. Use whenever a reel needs captions or subtitles, or the user says a caption word is wrong.

Complete text of this skill: its SKILL.md, 0 more guide(s) and 1 code file(s). To install it with images and libraries: [persian-captions.zip](https://mikaeelroghanian-spec.github.io/Prompt-generator/skills/persian-captions.zip), unzip into the skills folder.

## SKILL.md

# Persian captions

## 1. Words and times
1. Transcribe with word times (`transcribe` skill / local Whisper) → `<video>.transcript.json`.
2. Put the narration **exactly as the user wrote it** in `script.txt`. Whisper's Persian spelling is often wrong (a real reel had wrong caption words at 24, 47, 51 and 57 s).
3. Align:
   ```
   python scripts/align_captions.py footage/<video>.transcript.json script.txt --out captions --max-words 6 --pause 0.3
   ```
   → `captions.json` (groups with each word's start time) and `captions.srt`. Matching words become anchors; misheard words get times spread between anchors.
4. **Check the start of every group** against the transcript, especially after filler words the presenter said but the script doesn't have («آفرین، اینکه…»). Adjust by hand where a group starts early or late. Move breaks so a group never splits a phrase («هوش / مصنوعی»): merge or split groups in the JSON.

## 2. Style (the Digiato caption)
```css
.cap { position:absolute; left:140px; right:140px; top:1385px; text-align:center; direction:rtl;
       font-family:Vazirmatn; font-weight:900; font-size:64px; line-height:1.35; color:#fff;
       text-shadow:0 3px 14px rgba(0,0,0,.6); }
.cap .w { display:inline-block; margin:0 7px; position:relative; isolation:isolate; opacity:0; }
.cap .k { padding:0 20px; }
.cap .k .pill { position:absolute; inset:6px 0 2px 0; border-radius:16px; background:#189FF4; z-index:-1; }
```
- Each word comes in on its time: `dgCaption(tl, [wordId], t, 0, pillId|null, 0)` from `digiato-templates/assets/js/dg.js` (blur 8 → 0, rise 26 px, 0.22 s; the pill wipes in from the right).
- One key word per group in the blue pill (the word that carries the meaning).
- The group leaves 0.2 s before the next starts: `opacity 0, blur 8px, y -14`, 0.18 s.
- At most 2 lines, about 3–4 words per line. Persian ≥ 48 px (64 is the default).
- The `.cap .w` parent needs `isolation:isolate`, or the pill with `z-index:-1` disappears behind an opaque root.
- Working markup and timeline: `../premiere/examples/layered-reel/index.html` (`#capWrap`).

## 3. Placement
- **Always in empty space** (the user's rule, 2026-12-12): never over the presenter's face, a clip, an image or motion.
- Split layout: under the panels, top ≈ 1385, 140 px from each side (Instagram crops the edges on tall phones).
- Full motion: under the hero object. Presenter full-frame: the empty area below her hands, not on her chest or face.
- Never over a clip, the face, a chip or the lockup (the lockup is at the very bottom, ≈ 1792–1888).
- Put all captions in one group (`g g-captions`) so `premiere` can export them as their own track, and hand over `captions.srt` with it.

## Subtitles for long English interviews
For translating a long English video into Persian subtitles, transcribe in English, translate in natural spoken Persian, keep the segment times, and burn with FFmpeg's `subtitles` filter using Vazirmatn. Captions-only work doesn't need HyperFrames.


---

## File: scripts/align_captions.py

```python
#!/usr/bin/env python3
"""Time the script's exact words from a Whisper transcript, group them into captions, write JSON + SRT.

Usage:
  python align_captions.py <video>.transcript.json script.txt [--out captions] [--max-words 6] [--pause 0.3]

- transcript.json: {"words":[{"word","start","end"},...]} (local Whisper / transcribe skill).
- script.txt: the narration exactly as it must appear (UTF-8). Line breaks are ignored; sentence punctuation
  (. ! ? ؟ ، ,) and pauses in the speech start a new caption group.
Writes <out>.json  ([{"start","end","words":[{"w","t"}]}])  and  <out>.srt (UTF-8 with BOM).
Words Whisper misheard still get times: matched words are anchors, the rest are spread between anchors.
"""
import argparse
import difflib
import json
import re
from pathlib import Path

FA_MAP = str.maketrans({"ي": "ی", "ك": "ک", "ة": "ه", "أ": "ا", "إ": "ا", "آ": "ا", "ۀ": "ه", "‌": ""})
DIGITS = str.maketrans("۰۱۲۳۴۵۶۷۸۹٠١٢٣٤٥٦٧٨٩", "01234567890123456789")


def norm(w):
    w = w.translate(FA_MAP).translate(DIGITS).lower()
    return re.sub(r"[^\w]", "", w)


def srt_time(s):
    ms = int(round(s * 1000))
    h, ms = divmod(ms, 3600000)
    m, ms = divmod(ms, 60000)
    sec, ms = divmod(ms, 1000)
    return f"{h:02d}:{m:02d}:{sec:02d},{ms:03d}"


def main():
    ap = argparse.ArgumentParser()
    ap.add_argument("transcript")
    ap.add_argument("script")
    ap.add_argument("--out", default="captions")
    ap.add_argument("--max-words", type=int, default=6)
    ap.add_argument("--pause", type=float, default=0.3)
    a = ap.parse_args()

    tw = json.loads(Path(a.transcript).read_text(encoding="utf-8"))["words"]
    script = Path(a.script).read_text(encoding="utf-8")
    sw = script.split()
    n = len(sw)

    # anchors: script words that match transcript words (exact, then fuzzy inside unmatched blocks)
    times = [None] * n
    A = [norm(w) for w in sw]
    B = [norm(w["word"]) for w in tw]
    sm = difflib.SequenceMatcher(a=A, b=B, autojunk=False)
    last_i = last_j = 0
    blocks = sm.get_matching_blocks()
    for blk in blocks:
        # fuzzy pass over the gap before this block, in order
        gi, gj = last_i, last_j
        while gi < blk.a and gj < blk.b:
            best, bj = 0.0, None
            for j in range(gj, min(blk.b, gj + 4)):
                r = difflib.SequenceMatcher(a=A[gi], b=B[j]).ratio()
                if r > best:
                    best, bj = r, j
            if bj is not None and best >= 0.6:
                times[gi] = (tw[bj]["start"], tw[bj]["end"])
                gj = bj + 1
            gi += 1
        for k in range(blk.size):
            times[blk.a + k] = (tw[blk.b + k]["start"], tw[blk.b + k]["end"])
        last_i, last_j = blk.a + blk.size, blk.b + blk.size

    # spread the unmatched words between anchors
    t0 = tw[0]["start"] if tw else 0.0
    t1 = tw[-1]["end"] if tw else 1.0
    i = 0
    while i < n:
        if times[i] is not None:
            i += 1
            continue
        j = i
        while j < n and times[j] is None:
            j += 1
        left = times[i - 1][1] if i > 0 else t0
        right = times[j][0] if j < n else t1
        step = max(0.05, (right - left) / (j - i))
        for k in range(i, j):
            s = left + (k - i) * step
            times[k] = (s, s + step)
        i = j

    # group into captions
    groups, cur = [], []
    for k, w in enumerate(sw):
        if cur:
            gap = times[k][0] - times[k - 1][1]
            if len(cur) >= a.max_words or gap >= a.pause or re.search(r"[.!?؟،,:;]$", sw[k - 1]):
                groups.append(cur)
                cur = []
        cur.append(k)
    if cur:
        groups.append(cur)

    out = []
    for gi, g in enumerate(groups):
        start = times[g[0]][0]
        end = times[groups[gi + 1][0]][0] if gi + 1 < len(groups) else times[g[-1]][1] + 0.4
        out.append({"start": round(start, 3), "end": round(end, 3),
                    "words": [{"w": sw[k], "t": round(times[k][0], 3)} for k in g]})

    Path(a.out + ".json").write_text(json.dumps(out, ensure_ascii=False, indent=1), encoding="utf-8")
    srt = "\n".join(f"{i + 1}\n{srt_time(c['start'])} --> {srt_time(c['end'])}\n{' '.join(x['w'] for x in c['words'])}\n"
                    for i, c in enumerate(out))
    Path(a.out + ".srt").write_text(srt, encoding="utf-8-sig")
    matched = sum(1 for k in range(n) if times[k] is not None)
    print(f"script words: {n}, caption groups: {len(out)}, written: {a.out}.json, {a.out}.srt")


if __name__ == "__main__":
    main()
```
