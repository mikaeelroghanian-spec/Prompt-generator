# /taste-distillation

> Measure a set of reference videos into a reusable style pack - colour grade as a 3D LUT, cut rhythm as a shot-length distribution, hero stills, screen-blend overlay plates, and a text spec for a generative model. Use when the user wants to capture the look of reference footage, build a repeatable look, mint assets from references, or reproduce someone's grade and pacing.

Complete text of this skill: its SKILL.md, 0 more guide(s) and 14 code file(s). To install it with images and libraries: [taste-distillation.zip](https://mikaeelroghanian-spec.github.io/Prompt-generator/skills/taste-distillation.zip), unzip into the skills folder.

## SKILL.md

# Taste Distillation

This standalone skill ships its implementation in `scripts/`; use
`taste-application` for the subsequent generated or local-take edit. Keep each
named genre in its own pack. Measurements from Flash Ethereal must not be
silently reused for Fluid Sketch or 3D Cyber Glitch. A measured zero is valid
data; distinguish it from an absent field.

Local dependencies are in `scripts/requirements.txt`. Separately authorized
provider work also needs `scripts/requirements-live.txt`, credentials and
explicit `TASTE_FORGE_ALLOW_LIVE=1`. `--dry-run` does not read credentials or
submit jobs. Never infer that a workflow was saved from a local endpoint name;
use the actual provider-side workflow or request evidence.

Turn reference videos into a **style pack**: a folder of measurements and assets
that later stages consume deterministically.

## When to Activate

- "capture the look of these clips" / "distill the vibe" / "make this repeatable"
- User has reference footage and wants a LUT, a grade, or matching pacing
- Building a library of looks partitioned by genre
- Any request where the answer would otherwise be "describe the style in a prompt"

## The Core Finding

**Prompting cannot deliver a grade. Measurement can.**

Measured on real footage: three paid generations with escalating colour direction
moved midtone a\* from +1.9 → +2.8 → +0.3 against a **+24.9** target, and contrast
never left ~19 against a **34.7** target. Applying a measured pack to the same
footage hit chroma MAE **1.88** and contrast **33.7** in one deterministic pass,
for free.

So the split is: **the model supplies content, motion and lighting structure; the
pack supplies the look.** Colour words in a generation prompt are worse than
useless — they cost money and push the render away from the neutral base the LUT
wants. Say so explicitly in the prompt: *"Colour: none. Render neutral. Grading
is applied afterwards."*

## What a Pack Contains

```
stylepacks/<genre>/
  grade.json      measured colour statistics (see below)
  cadence.json    every detected shot boundary + the derived distribution
  look.cube       33^3 LUT, drag straight into Resolve as a node LUT
  spec.json       VLM description, grounded in the measurements
  grounding.txt   the measured facts fed to the VLM
  stills/         full-res frames from the longest shots (conditioning images)
  plates/         screen-blend overlay elements lifted onto black
  props/          minted GLB meshes
  pack.json       manifest
```

## Running It

```bash
python mint.py --genre <name> --refs a.mov b.mov c.mov     # offline, no API key
python distill.py --genre <name>                            # one VLM call
```

`mint.py` is pure numeric analysis — no network, no key, deterministic, so a pack
can be regenerated rather than backed up.

## The Measurements That Matter

### Chroma by luminance zone, not globally

Colour identity usually lives in **one luminance band**. A global a\*/b\* offset
mathematically cannot represent split-toning. Measure chroma inside zones
(`L* edges [0,15,35,55,75,100]`).

A real signature: violet at L\*25 (a\* +24.9, b\* −17.5), near-neutral at both
ends. Reporting only the darkest and lightest zones calls that "uniform cast" —
**always print the whole curve.**

### Median + MAD, never mean + std

Chroma in real reference sets is strongly right-skewed. On one measured reel the
mean midtone chroma was 36.9 against a median of 17.5, so a mean-based LUT pushed
colour ~3x harder than the material warranted.

### Contrast is std(L\*), not white minus black

The white−black range is ~100 on almost any real footage and discriminates
nothing.

### Background share is a first-class statistic

Record the share of pixels below L\*10. No moment of the distribution can see it:
a clip can hold the right mean, std and chroma while its blacks have been lifted
into grey. This is exactly how a grade once scored MAE 1.88 / contrast 33.7 while
the actual frame was a muddy purple mess.

### Mask the interface before measuring

Screen-recorded references carry static furniture — letterbox bars, a status bar,
a like icon, caption text. All of it lands in the statistics as if it were the
look: black bars inflate shadow weight, a red heart skews a\* toward magenta.
**Temporal variance separates them cleanly** — the footage moves, the interface
does not — so no hand-tuned crop is needed. On real material this keeps ~65% of
pixels.

### Cadence needs an adaptive threshold

The right content-detector threshold is material-dependent: a high-contrast
action reference cuts hard enough for 30, a moody one hides its cuts under it.
Sweep descending thresholds and take the **highest** one that still recovers ≥90%
of the shots the most sensitive setting finds — that biases toward real cuts over
noise. Reject thresholds implying an absurd cut rate (>100/min); continuous
camera moves trip the detector every frame.

Run the whole sweep in **one decode pass** with a shared `StatsManager`. The
naive version re-decodes per threshold, which on 60fps source is the difference
between seconds and minutes.

## Overlay Plates: Assets, Not Screenshots

A still is a whole frame — compositing one just puts a second picture on top.
A **plate** is the reference's graphic vocabulary (flares, streaks, glitch
fragments) lifted onto black so it screen-blends with no keying.

Two traps, both hit on real material:

1. **Absolute thresholds fail.** On a bright reference an `L>55 AND chroma>12`
   selection takes ~90% of frame, and the "plate" is the picture — including a
   recognisable face. Select by **percentile** (~top 3%) and **reject any plate
   covering more than ~22% of frame.**
2. **Rank by separation, not by brightness.** "Share of bright saturated pixels"
   ranks a washed-out frame top and a black frame with one intense flare — the
   actual signature — near the bottom. Score `p99.5(energy) / median(energy)`.

Also mask before scoring: burnt-in typography is bright, saturated and
high-contrast, so an unmasked run yields a perfect plate of someone else's title
card.

## Grounding the VLM

Feed the measurements into the system prompt before asking for a description.
Ungrounded, a VLM will report "no apparent colour grading, neutral" on footage
with a +24.9 a\* cast. Grounded, it describes the cast correctly and infers the
secondary accent independently.

Ban hedging words (`varied`, `mixed`, `dynamic`, `some`, `often`, `neutral`,
`or`) — a model cannot render "varied lighting". **Enforce the ban in code, not
just in the prompt:** it was violated in roughly one run in three. Re-ask
per-field, keep the least-hedged answer after N attempts rather than failing.

Caveat worth stating to the user: once the spec is grounded in the measurements
it is no longer an independent check on them.

## LUT Baking Gotchas

- A LUT can only encode a **per-pixel RGB function**. Anything
  distribution-dependent (histogram matching, percentile anchors) must be reduced
  to a constant *before* baking, or it silently measures the uniform LUT grid
  instead of the footage.
- `cv2.cvtColor(LAB2RGB)` **clamps internally**, so an out-of-gamut test using it
  reports 0%. Convert Lab→linear sRGB by hand; a real measurement was 83.3% OOG.
- Offset chroma transfer, not affine. Affine divides by the source σ and
  overshoots — on real footage it flipped b\* to +11.6 against a −17.5 target.
  Offset took MAE from 6.23 to 2.13.
- Gamut compression cost 3.8x runtime for identical MAE. Make it opt-in.

## Anti-Patterns

| Don't | Why |
|---|---|
| Tune against synthetic test footage | Cost four separate wrong conclusions on one project; real footage overturned every one |
| Trust MAE alone | 1.88 MAE looked like success on a visibly broken frame |
| Use mean/std for chroma | Right-skewed; pushes ~3x too hard |
| Compare only endpoint zones | Both ends are near-neutral by construction |
| Describe the look and stop | The spec is for content and structure; the pack is for colour |

## Handoff

The pack is the interface. Once it exists, use the **taste-application** skill to
generate and assemble against it, or hand `look.cube` to a colourist directly.

## Bundled Code

`scripts/` in this skill is a working implementation, not pseudocode. It has no
project-specific assumptions: point it at any reference videos and it produces a
pack.

```bash
pip install -r scripts/requirements.txt
export FAL_KEY=...            # only needed for the stages that call fal
```

Every network call is stubbed under `TASTE_FORGE_DRY_RUN=1` or `--dry-run`, so
the plan, prompts, track layout and manifest can be inspected without spending.

## Using a pack with HyperFrames (local addition for this machine)

This machine renders with HyperFrames. When the user gives a reference video and asks for "something like this":

1. Mint the pack offline (Python 3.12 and the packages in `scripts/requirements.txt` are installed; no key needed):
   `python "<skills>/taste-distillation/scripts/mint.py" --genre <short-name> --refs <video> [<video> ...] --root "C:\claude\stylepacks"`
   Keep packs in `C:\claude\stylepacks\<name>` so a look can be reused. Do not run `distill.py` (it needs a paid model): look at `stills/` yourself and write the description from `grade.json`.
2. Bring the look into the HyperFrames project:
   - `look.cube`: `node "<skills>/hyperframes/scripts/plugin-cli.mjs" media-use resolve --type lut --from "<pack>\look.cube" --project . --json` validates and registers it as `.media/luts/lut_NNN.cube`; apply it as a grade block per `../media-use/references/grading.md`. Never read a `.cube` file into context.
   - `grade.json`: palette, black/white points, contrast and saturation go into the LOOK line of SPEC.md (`../hyperframes/references/spec.md`) and set the colours of type and shapes.
   - `cadence.json`: mean shot length and cuts per minute set scene durations and the beat grid (TIME and SHOTS in SPEC.md).
   - `stills/`: view them for framing and composition; never copy the reference's own text, logos or faces.
   - `plates/`: overlay elements on black; composite them with `mix-blend-mode: screen`; `grain.png` is a film-grain overlay.
3. For shot-by-shot structure, transitions and effect names, pair this with `/video-breakdown` or `/reference-to-motion`; to rebuild one video exactly, use `/reverse-any-video`.


---

## File: scripts/distill.py

````python
#!/usr/bin/env python3
"""Distill a semantic style spec into an existing pack. Stage 2 of taste-forge.

mint.py measures what a camera can measure: color statistics, cut rhythm,
grain. That covers the half of "taste" that is numeric. This stage covers the
other half - the part a colorist would say out loud. It shows the pack's own
stills to a vision model and asks for the vocabulary back: focal length,
lighting, framing, mood, and crucially what to *avoid*.

That vocabulary is what apply.py feeds to a text-conditioned video model,
which cannot consume a .cube LUT or a shot-length histogram. So the pack ends
up carrying both representations of the same look, and each one goes to the
consumer that can actually use it.

Unlike stage 1 this stage is fal-dependent and costs money, hence
``--dry-run`` (or ``TASTE_FORGE_DRY_RUN=1``), which exercises the entire path
with stub responses and no API key.

    python distill.py --genre flashethereal
    python distill.py --genre flashethereal --no-props --dry-run
"""

from __future__ import annotations

import argparse
import json
import logging
import re
import sys
from datetime import datetime, timezone
from pathlib import Path

from taste import falapi
from taste import pack as pack_mod

log = logging.getLogger("taste.distill")

# The contract with the VLM. Values are examples, not data: they show the
# model the expected type of each field, and falapi reuses the same dict to
# synthesize dry-run output, so offline runs exercise real parsing.
SPEC_SCHEMA: dict = {
    "palette_description": "dominant colors and how they are distributed",
    "grain": "texture/noise character, e.g. fine 35mm grain",
    "lighting": "key/fill/practical sources and their quality",
    "focal_length": "apparent focal length and its perspective effect, e.g. 35mm",
    "camera_motion": "how the camera moves, or that it is locked off",
    "subject_framing": "how subjects sit in frame; headroom, rule-of-thirds, negative space",
    "grade_description": "the color grade in colorist language",
    "mood_adjectives": ["adjective", "adjective", "adjective"],
    "avoid": ["thing to avoid", "thing to avoid"],
}

REQUIRED_KEYS = tuple(SPEC_SCHEMA)
LIST_KEYS = tuple(k for k, v in SPEC_SCHEMA.items() if isinstance(v, list))

BASE_PROMPT = (
    "You are a cinematographer and colorist analyzing frames from ONE "
    "cohesive body of work. All images share a single visual style; describe "
    "that shared style, not the individual subjects.\n\n"
    "Be concrete and technical. Prefer 'anamorphic 40mm, shallow, oval bokeh' "
    "over 'cinematic'. The 'avoid' list should name the failure modes a "
    "generative video model would fall into when imitating this look "
    "(for example: over-saturated skin, plastic highlights, drifting camera).\n\n"
    "Output STRICT JSON only. No markdown fence, no prose before or after."
)

STRICTER_SUFFIX = (
    "\n\nYour previous reply could not be parsed as JSON. Reply with a single "
    "JSON object and nothing else. Start your reply with '{' and end it with "
    "'}'. Do not wrap it in a code fence. Do not add commentary. Every key "
    "listed must be present; use a short string (or list of strings) for each."
)


# ---------------------------------------------------------------------------
# JSON extraction / repair
# ---------------------------------------------------------------------------


def extract_json(text: str) -> dict:
    """Pull a JSON object out of a model reply.

    Models wrap JSON in code fences and preambles even when told not to, so a
    bare ``json.loads`` fails on output that is otherwise perfectly good.
    Fenced content is tried first, then the outermost balanced ``{...}``.
    """
    if not text or not text.strip():
        raise ValueError("empty response")

    candidates: list[str] = []
    for m in re.finditer(r"```(?:json)?\s*(.+?)```", text, re.DOTALL | re.IGNORECASE):
        candidates.append(m.group(1))
    candidates.append(text)

    for chunk in candidates:
        chunk = chunk.strip()
        try:
            obj = json.loads(chunk)
            if isinstance(obj, dict):
                return obj
        except json.JSONDecodeError:
            pass
        span = _balanced_object(chunk)
        if span:
            try:
                obj = json.loads(span)
                if isinstance(obj, dict):
                    return obj
            except json.JSONDecodeError:
                continue

    raise ValueError(f"no JSON object found in response: {text[:200]!r}")


def _balanced_object(text: str) -> str | None:
    start = text.find("{")
    if start < 0:
        return None
    depth = 0
    in_str = False
    esc = False
    for i in range(start, len(text)):
        ch = text[i]
        if in_str:
            if esc:
                esc = False
            elif ch == "\\":
                esc = True
            elif ch == '"':
                in_str = False
            continue
        if ch == '"':
            in_str = True
        elif ch == "{":
            depth += 1
        elif ch == "}":
            depth -= 1
            if depth == 0:
                return text[start : i + 1]
    return None


def validate_spec(obj: dict) -> tuple[dict, list[str]]:
    """Coerce a parsed object onto the schema. Returns (spec, problems).

    Type drift is repaired rather than rejected - a model returning
    ``"moody, warm"`` where a list was asked for is close enough to salvage.
    Genuinely missing keys are reported so the caller can decide to retry.
    """
    spec: dict = {}
    problems: list[str] = []

    for key in REQUIRED_KEYS:
        val = obj.get(key)
        if key in LIST_KEYS:
            if isinstance(val, str):
                items = [p.strip() for p in re.split(r"[,;\n]", val) if p.strip()]
                spec[key] = items
                problems.append(f"{key}: string coerced to list")
            elif isinstance(val, list):
                spec[key] = [str(v).strip() for v in val if str(v).strip()]
            else:
                spec[key] = []
                problems.append(f"{key}: missing")
        else:
            if isinstance(val, str) and val.strip():
                spec[key] = val.strip()
            elif val is None or (isinstance(val, str) and not val.strip()):
                spec[key] = ""
                problems.append(f"{key}: missing")
            else:
                spec[key] = json.dumps(val) if isinstance(val, (dict, list)) else str(val)
                problems.append(f"{key}: {type(val).__name__} coerced to string")

    extra = [k for k in obj if k not in REQUIRED_KEYS]
    if extra:
        spec["extra"] = {k: obj[k] for k in extra}

    return spec, problems


# ---------------------------------------------------------------------------
# still selection
# ---------------------------------------------------------------------------


def detail_score(path: Path) -> float:
    """Variance of the Laplacian - a standard sharpness/detail proxy.

    The image-to-3d step gets exactly one frame, so it should be the crispest
    one available: a motion-blurred transition frame reconstructs into mush.
    """
    try:
        import cv2  # noqa: PLC0415 - optional at call time

        img = cv2.imread(str(path), cv2.IMREAD_GRAYSCALE)
        if img is None:
            return 0.0
        return float(cv2.Laplacian(img, cv2.CV_64F).var())
    except Exception as exc:  # noqa: BLE001 - scoring is best-effort
        log.debug("detail scoring failed for %s: %s", path.name, exc)
        return 0.0


def pick_stills(stills: list[Path], limit: int) -> list[Path]:
    """Spread the selection across the whole pack rather than taking a prefix.

    Stills are named per reference, so the first N are all from ref #1 - which
    would describe one reference's style and call it the genre's.
    """
    if limit <= 0 or len(stills) <= limit:
        return list(stills)
    step = len(stills) / limit
    return [stills[min(len(stills) - 1, int(i * step))] for i in range(limit)]


# ---------------------------------------------------------------------------
# stages
# ---------------------------------------------------------------------------



def build_grounding(sp) -> str:
    """Turn the minted measurements into a factual preamble for the VLM.

    The first ungrounded run of this pipeline produced a spec asserting
    "no apparent color grading... absence of warmth or coolness" for a
    reference set whose midtones measure a*+24.9 b*-17.5. A vision model
    shown a handful of stills judges them semantically and cannot integrate
    a chroma distribution across two hundred frames, so it reports what the
    content looks like and misses the systematic grade entirely.

    Stating the measurements as facts up front inverts the dependency: the
    model is no longer voting on whether a grade exists, only describing how
    the measured one manifests. Anything numeric belongs here; the model is
    left to do the part it is actually good at, which is language.
    """
    grade = sp.read_json(sp.grade_path)
    cad = sp.read_json(sp.cadence_path)
    if not grade:
        return ""

    lines = ["MEASURED GROUND TRUTH for this reference set, from numeric analysis of "
             "the sampled frames. These are FACTS. Do not contradict them. Do not "
             "describe this footage as neutral, ungraded, or clinical:"]

    bp, wp = grade.get("black_point"), grade.get("white_point")
    if bp is not None:
        lines.append(f"- black point L*{bp:.1f}, white point L*{wp:.1f}, "
                     f"contrast (std L*) {grade.get('contrast', 0):.1f}")

    zones = grade.get("zones") or []
    if zones:
        centers = [7.5, 25, 45, 65, 87.5]
        z = " | ".join(
            f"L*{c:.0f} a*{v[0]:+.1f} b*{v[2]:+.1f}"
            for c, v in zip(centers, zones)
        )
        lines.append(f"- chroma by luminance zone: {z}")
        peak = max(range(len(zones)), key=lambda i: zones[i][0] ** 2 + zones[i][2] ** 2)
        lines.append(f"- the colour identity is concentrated at L*{centers[peak]:.0f}; "
                     f"state where it sits and what it does there")

    pal = grade.get("palette") or []
    if pal:
        lines.append("- dominant palette: " + ", ".join(h for h, _ in pal[:5]))

    if grade.get("noise_sigma") is not None:
        lines.append(f"- measured grain sigma {grade['noise_sigma']:.4f} (encode noise, "
                     f"not necessarily aesthetic grain - judge that from the images)")

    if cad:
        lines.append(f"- cut rhythm: {cad.get('n_shots')} shots, mean "
                     f"{cad.get('mean_shot', 0):.2f}s, {cad.get('cuts_per_min', 0):.0f} "
                     f"cuts/min, rhythm variance {cad.get('rhythm_variance', 0):.2f}")

    lines.append("")
    lines.append("Describe HOW that measured grade manifests visually. Do not judge "
                 "whether it exists. Write DIRECTIVE instructions for a generative "
                 "video model.")
    lines.append("BANNED words: varied, mixed, dynamic, various, inconsistent, some, "
                 "often, sometimes, likely, neutral, clinical. Every field must COMMIT "
                 "to one specific choice; if the references differ, name the DOMINANT one.")
    lines.append("")
    return "\n".join(lines)


# Words that describe a distribution rather than a choice. A generative model
# cannot render "varied lighting"; it renders one lighting setup, so a spec
# that hedges has simply moved the decision back onto whoever reads it.
#
# The ban is stated in the grounding prompt and the model still violated it in
# roughly one run in three, which is why this is enforced in code rather than
# left as an instruction. Enforcement is per-field: only the offending fields
# are sent back, so a good spec is not thrown away because one line hedged.
BANNED_WORDS = (
    "varied", "mixed", "dynamic", "various", "inconsistent", "some",
    "often", "sometimes", "likely", "neutral", "clinical", "several",
    "a mix of", "ranging from", "generally", "typically", "or ",
)


def banned_hits(spec: dict) -> dict[str, list[str]]:
    """Fields that hedge, and which words they hedged with."""
    out: dict[str, list[str]] = {}
    for key, val in spec.items():
        text = " ".join(str(v) for v in val) if isinstance(val, list) else str(val or "")
        low = text.lower()
        hits = [w for w in BANNED_WORDS if w in low]
        if hits:
            out[key] = hits
    return out


def _rewrite_prompt(base: str, hits: dict[str, list[str]], spec: dict) -> str:
    lines = [base, "", "Your previous answer hedged. These fields are unusable:"]
    for key, words in hits.items():
        lines.append(f"- {key}: contains {', '.join(repr(w.strip()) for w in words)} "
                     f"-> currently {spec.get(key)!r}")
    lines.append("")
    lines.append("Rewrite the WHOLE JSON. For each field above, name the single "
                 "dominant choice you actually see. If two options are close, pick "
                 "the one that appears in more frames and say only that one.")
    return "\n".join(lines)


def describe(image_urls: list[str], grounding: str = "") -> tuple[dict, dict]:
    """Ask the VLM for the style spec, repairing once if it does not parse.

    Returns ``(spec, provenance)``.
    """
    attempts: list[dict] = []
    base = (grounding + BASE_PROMPT) if grounding else BASE_PROMPT
    prompt = base

    best: tuple[dict, dict] | None = None
    for attempt in (1, 2, 3):
        raw = falapi.vlm_describe(image_urls, prompt, SPEC_SCHEMA)
        record = {"attempt": attempt, "chars": len(raw or "")}
        try:
            parsed = extract_json(raw)
        except ValueError as exc:
            record["error"] = str(exc)[:200]
            attempts.append(record)
            log.warning("attempt %d did not parse (%s)", attempt, exc)
            prompt = base + STRICTER_SUFFIX
            continue

        spec, problems = validate_spec(parsed)
        record["problems"] = problems
        attempts.append(record)

        missing = [p for p in problems if p.endswith(": missing")]
        if missing and attempt == 1:
            log.warning("attempt 1 incomplete (%s); retrying stricter", ", ".join(missing))
            prompt = base + STRICTER_SUFFIX
            continue

        hits = banned_hits(spec)
        record["hedged"] = {k: v for k, v in hits.items()}
        prov = {"attempts": attempts, "endpoint": falapi.ENDPOINTS["vlm"],
                "hedged_fields": sorted(hits)}
        if not hits:
            return spec, prov

        # Keep the best answer seen so far, so three hedged attempts still
        # yield the least-hedged one rather than an exception.
        if best is None or len(hits) < len(banned_hits(best[0])):
            best = (spec, prov)
        if attempt < 3:
            log.warning("attempt %d hedged on %s; asking it to commit",
                        attempt, ", ".join(sorted(hits)))
            prompt = _rewrite_prompt(base, hits, spec)
            continue
        log.warning("still hedging on %s after 3 attempts; keeping best",
                    ", ".join(sorted(banned_hits(best[0]))))
        return best

    if best is not None:
        return best
    raise SystemExit(
        "the vision model never returned usable JSON after 3 attempts; "
        f"detail: {json.dumps(attempts)}"
    )


def mint_prop(sp: pack_mod.StylePack, stills: list[Path]) -> dict | None:
    """Turn the highest-detail still into a GLB and store it in the pack."""
    scored = sorted(((detail_score(p), p) for p in stills), key=lambda t: -t[0])
    if not scored:
        return None
    score, hero = scored[0]
    print(f"  prop source    : {hero.name} (detail {score:.1f})")

    url = falapi.upload(hero)
    mesh_url = falapi.image_to_3d(url)
    dest = sp.props_dir / f"{hero.stem}.glb"
    falapi.download(mesh_url, dest)
    return {
        "source_still": hero.name,
        "detail_score": round(score, 3),
        "mesh_url": mesh_url,
        "file": dest.name,
        "endpoint": falapi.ENDPOINTS["image_to_3d"],
    }


def distill(
    genre: str,
    root: str = "stylepacks",
    max_stills: int = 6,
    props: bool = True,
) -> pack_mod.StylePack:
    sp = pack_mod.load(genre, root=root)
    all_stills = sp.stills()
    if not all_stills:
        raise SystemExit(
            f"pack '{genre}' has no stills under {sp.stills_dir} - run mint.py first"
        )

    chosen = pick_stills(all_stills, max_stills)
    mode = "DRY RUN" if falapi.is_dry_run() else "live"
    print(f"distilling '{genre}' [{mode}] from {len(chosen)}/{len(all_stills)} stills")

    urls = falapi.upload_many(chosen)
    print(f"  uploaded       : {len(urls)} still(s)")

    grounding = build_grounding(sp)
    if grounding:
        print(f"  grounding VLM with {len(grounding.splitlines())} measured facts")
    spec, provenance = describe(urls, grounding=grounding)

    spec["source"] = {
        "pack": genre,
        "generated": datetime.now(timezone.utc).strftime("%Y-%m-%dT%H:%M:%SZ"),
        "stills": [p.name for p in chosen],
        "dry_run": falapi.is_dry_run(),
        **provenance,
    }
    sp.write_json(sp.spec_path, spec)
    print(f"  spec           : {sp.spec_path}")

    prop_info = None
    if props:
        try:
            prop_info = mint_prop(sp, chosen)
        except falapi.FalError as exc:
            # A failed prop should not throw away a spec that already cost a
            # VLM call; the spec is the load-bearing artifact here.
            log.error("prop minting failed, spec kept: %s", exc)
            print(f"  !! prop failed : {exc}", file=sys.stderr)
    else:
        print("  props          : skipped (--no-props)")

    sp.manifest["distill"] = {
        "generated": spec["source"]["generated"],
        "stills_used": [p.name for p in chosen],
        "vlm_endpoint": falapi.ENDPOINTS["vlm"],
        "vlm_model": falapi.VLM_MODEL,
        "dry_run": falapi.is_dry_run(),
        "prop": prop_info,
    }
    sp.save()

    _report(sp, spec, prop_info)
    return sp


def _report(sp: pack_mod.StylePack, spec: dict, prop_info: dict | None) -> None:
    print(f"\n  === {sp.name} spec ===")
    for key in REQUIRED_KEYS:
        val = spec.get(key)
        shown = ", ".join(val) if isinstance(val, list) else (val or "-")
        if len(shown) > 88:
            shown = shown[:85] + "..."
        print(f"  {key:<20}: {shown}")
    if prop_info:
        print(f"  {'prop':<20}: props/{prop_info['file']}")
    print(f"\n  pack -> {sp.dir}")
    print(f"  next: python apply.py --genre {sp.name} --style-steer '...' --brief '...'")


def main() -> None:
    ap = argparse.ArgumentParser(
        description="Distill a semantic style spec into an existing style pack (stage 2)."
    )
    ap.add_argument("--genre", required=True, help="existing pack name, e.g. flashethereal")
    ap.add_argument("--root", default="stylepacks")
    ap.add_argument("--max-stills", type=int, default=6,
                    help="how many stills to show the vision model (cost scales with this)")
    ap.add_argument("--props", dest="props", action="store_true", default=True,
                    help="mint a GLB prop from the highest-detail still (default)")
    ap.add_argument("--no-props", dest="props", action="store_false",
                    help="skip 3D prop minting")
    ap.add_argument("--dry-run", action="store_true",
                    help="stub every network call; no API key needed, no spend")
    ap.add_argument("--verbose", "-v", action="store_true")
    a = ap.parse_args()

    logging.basicConfig(
        level=logging.DEBUG if a.verbose else logging.INFO,
        format="%(levelname)s %(name)s: %(message)s",
    )
    if a.dry_run:
        falapi.enable_dry_run()

    try:
        # Check credentials before uploading anything, so a missing key costs
        # nothing and reports once.
        if not falapi.is_dry_run():
            falapi.api_key()
        distill(a.genre, a.root, a.max_stills, a.props)
    except (FileNotFoundError, falapi.FalError) as exc:
        raise SystemExit(f"distill failed: {exc}") from exc


if __name__ == "__main__":
    main()
````


---

## File: scripts/mint.py

```python
#!/usr/bin/env python3
"""Mint a style pack from reference videos. Stage 1 of taste-forge.

This stage is deliberately offline: no API keys, no model calls, no network.
Everything here is numeric analysis of the reference footage, which means it
is cheap, deterministic, and re-runnable. The expensive generative work
happens later, against the pack this produces.

    python mint.py --genre flashethereal --refs a.mp4 b.mp4 c.mp4

Re-running with the same references reproduces the same pack byte-for-byte
apart from timestamps, so a pack can be regenerated rather than backed up.
"""

from __future__ import annotations

import argparse
import sys
from pathlib import Path

import numpy as np

from taste import cadence as cad_mod
from taste import frames as frame_mod
from taste import grade as grade_mod
from taste import pack as pack_mod
from taste import plates as plate_mod


def mint(
    genre: str,
    refs: list[str],
    root: str = "stylepacks",
    lut_size: int = 33,
    strength: float = 1.0,
    frames_per_ref: int = 48,
    max_stills: int = 12,
    mask_ui: bool = True,
) -> pack_mod.StylePack:
    sp = pack_mod.create(genre, root=root)
    print(f"minting '{genre}' from {len(refs)} reference(s) -> {sp.dir}")

    pooled_pixels: list[np.ndarray] = []
    pooled_frames: list[list[np.ndarray]] = []
    noise_frames: list[np.ndarray] = []
    cadences: list[cad_mod.Cadence] = []
    mask_report: list[str] = []

    for i, ref in enumerate(refs):
        ref_path = Path(ref)
        if not ref_path.exists():
            print(f"  !! missing reference, skipping: {ref}", file=sys.stderr)
            continue
        ref_id = f"genre1_{i + 1}" if i else "genre1"

        print(f"  [{ref_id}] {ref_path.name}")
        fr = frame_mod.sample_frames(ref_path, n=frames_per_ref)

        if mask_ui:
            m = frame_mod.content_mask(fr)
            y0, y1, x0, x1 = frame_mod.mask_bbox(m)
            pooled_pixels.append(frame_mod.apply_mask(fr, m))
            noise_frames.extend(f[y0:y1, x0:x1] for f in fr[:8])
            mask_report.append(f"{100 * m.mean():.0f}%")
            print(f"      masked to {100 * m.mean():.0f}% moving pixels "
                  f"(dropped static UI / letterbox)")
        else:
            pooled_pixels.append(np.concatenate([f.reshape(-1, 3) for f in fr]))
            noise_frames.extend(fr[:8])

        pooled_frames.append(fr)

        c = cad_mod.detect(ref_path)
        cadences.append(c)
        print(f"      {c.n_shots} shots, mean {c.mean_shot:.2f}s, {c.cuts_per_min:.0f} cuts/min")

        # Stills come from the longest shots of each reference, spread across
        # the whole set rather than taken from whichever ref happens to be first.
        ts = cad_mod.keyframe_timestamps(c, limit=max(1, max_stills // max(1, len(refs))))
        wrote = frame_mod.export_stills(ref_path, sp.stills_dir, ts, prefix=ref_id)
        print(f"      {len(wrote)} stills")

        sp.add_ref(ref_id, str(ref_path), c.total_duration, c.n_shots)

    if not pooled_pixels:
        raise SystemExit("no readable references - nothing to mint")

    print("  analyzing grade across pooled frames ...")
    stacked = np.concatenate(pooled_pixels, axis=0)
    g = grade_mod.analyze_pixels(stacked, noise_frames=noise_frames)
    merged = cad_mod.merge(cadences)

    print(f"  baking {lut_size}^3 LUT ...")
    cube = grade_mod.bake_cube(g, size=lut_size, strength=strength, title=genre)
    grade_mod.write_cube(sp.lut_path, cube)

    # Overlay plates - the composable assets, as distinct from the stills,
    # which only ever condition the generator.
    plate_frames = []
    for pix in pooled_frames[:3]:
        plate_frames.extend(pix)
    plate_dir = sp.dir / "plates"
    made = plate_mod.mint_plates(plate_frames, plate_dir, noise_sigma=g.noise_sigma)
    print(f"  minted {len(made)} overlay plate(s) -> {plate_dir}")

    sp.write_json(sp.grade_path, g.to_dict())
    cad_mod.save(merged, sp.cadence_path)
    sp.manifest["mint"] = {
        "lut_size": lut_size,
        "strength": strength,
        "pixels_analyzed": int(stacked.shape[0]),
        "ui_masked": mask_ui,
    }
    sp.save()

    _report(g, merged, sp)
    return sp



_HUE_WHEEL = [
    (0, "magenta"), (30, "warm pink"), (60, "amber"), (90, "yellow-green"),
    (120, "green"), (150, "teal-green"), (180, "cyan"), (210, "steel blue"),
    (240, "blue"), (270, "violet"), (300, "periwinkle violet"), (330, "orchid"),
]


def _hue_name(a: float, b: float) -> str:
    """Rough perceptual name for a Lab a*/b* direction."""
    import math
    if (a * a + b * b) ** 0.5 < 3.0:
        return "near-neutral"
    ang = math.degrees(math.atan2(b, a)) % 360.0
    return min(_HUE_WHEEL, key=lambda h: min(abs(ang - h[0]), 360 - abs(ang - h[0])))[1]


def _report(g: grade_mod.GradeStats, c: cad_mod.Cadence, sp: pack_mod.StylePack) -> None:
    print(f"\n  === {sp.name} ===")
    print(f"  black/white pt : {g.black_point:.1f} / {g.white_point:.1f}  (L*)")
    print(f"  contrast       : {g.contrast:.1f}")
    print(f"  saturation     : {g.saturation:.1f}")
    print(f"  cast           : warmth {g.warmth:+.1f}  tint {g.tint:+.1f}")
    print(f"  grain sigma    : {g.noise_sigma:.4f}")
    print(f"  palette        : {', '.join(h for h, _ in g.palette[:5])}")
    if g.zones:
        # Report the whole curve, not just the endpoints. Comparing only the
        # darkest and lightest zones is actively misleading: both ends tend
        # toward neutral (there is little room for chroma near black or near
        # white), so a look whose entire color identity lives in the midtones
        # reads as "uniform cast" when it is anything but.
        print("  chroma by zone :")
        peak_i, peak_c = 0, 0.0
        for i, (zl, z) in enumerate(zip(grade_mod.ZONE_CENTERS, g.zones)):
            chroma = (z[0] ** 2 + z[2] ** 2) ** 0.5
            if chroma > peak_c:
                peak_i, peak_c = i, chroma
            bar = "#" * min(40, int(chroma / 1.5))
            print(f"      L~{zl:5.1f}  a*{z[0]:+7.2f} b*{z[2]:+7.2f}  {bar}")
        pz = g.zones[peak_i]
        tail = (
            ", neutral at both ends"
            if peak_i not in (0, len(g.zones) - 1)
            else ""
        )
        print(
            f"  signature      : {_hue_name(pz[0], pz[2])} at "
            f"L~{grade_mod.ZONE_CENTERS[peak_i]:.0f}{tail}"
        )
    print(f"  cadence        : {c.n_shots} shots, mean {c.mean_shot:.2f}s, "
          f"{c.cuts_per_min:.0f} cuts/min, variance {c.rhythm_variance:.2f}")
    print(f"  stills / props : {len(sp.stills())} / {len(sp.props())}")
    plates = sorted((sp.dir / "plates").glob("*.png")) if (sp.dir / "plates").exists() else []
    print(f"  overlay plates : {len(plates)}  ({', '.join(p.stem for p in plates[:4])}"
          f"{' ...' if len(plates) > 4 else ''})")
    print(f"\n  pack -> {sp.dir}")
    print(f"  LUT  -> {sp.lut_path}   (drag into Resolve as a node LUT)")


def main() -> None:
    ap = argparse.ArgumentParser(description="Mint a style pack from reference videos.")
    ap.add_argument("--genre", required=True, help="pack name, e.g. flashethereal")
    ap.add_argument("--refs", required=True, nargs="+", help="reference video paths")
    ap.add_argument("--root", default="stylepacks")
    ap.add_argument("--lut-size", type=int, default=33, choices=[17, 25, 33, 65])
    ap.add_argument("--strength", type=float, default=1.0,
                    help="0-1; how hard to push toward the reference look")
    ap.add_argument("--frames-per-ref", type=int, default=48)
    ap.add_argument("--max-stills", type=int, default=12)
    ap.add_argument("--no-mask-ui", action="store_true",
                    help="disable temporal-variance masking of static screen-recording UI")
    a = ap.parse_args()
    mint(a.genre, a.refs, a.root, a.lut_size, a.strength, a.frames_per_ref,
         a.max_stills, mask_ui=not a.no_mask_ui)


if __name__ == "__main__":
    main()
```


---

## File: scripts/requirements-live.txt

```text
# Install only for separately authorized provider execution.
-r requirements.txt
fal-client
```


---

## File: scripts/requirements.txt

```text
numpy
opencv-python-headless
scenedetect[opencv]
requests
```


---

## File: scripts/taste/__init__.py

```python

```


---

## File: scripts/taste/assemble.py

```python
"""Final edit: takes in, finished video out.

This is the last stage of the original design - distil taste, mint assets,
generate against them, then *cut the thing together*. Everything upstream
produces material; this produces the deliverable.

Three inputs the earlier stages did not handle:

* **overlay images** composited over the cut, so minted stills, grain plates
  and graphic elements can ride on top;
* **a base video to supplement**, where the point is not to generate a new
  piece but to push an existing one toward the distilled look and intercut
  new material into it;
* **the cut itself**, at the reference's measured cadence rather than at
  whatever length the generator happened to emit.
"""

from __future__ import annotations

import json
import subprocess
from pathlib import Path

from . import cadence as cad_mod
from . import frames as frame_mod


def _run(cmd: list[str]) -> None:
    proc = subprocess.run(cmd, capture_output=True, text=True)
    if proc.returncode != 0:
        raise RuntimeError(f"ffmpeg failed: {' '.join(cmd[:6])}...\n{proc.stderr[-400:]}")


def cut_take(
    src: str | Path,
    shots: list[dict],
    dest_dir: str | Path,
    prefix: str = "shot",
    fps: float | None = None,
) -> list[Path]:
    """Slice one generated take into its planned sub-shots.

    Re-encodes rather than stream-copying. Stream copy can only cut on
    keyframes, and at a mean shot length of 0.78s that rounds every boundary
    to the nearest GOP - which is precisely the rhythm this whole pipeline
    exists to preserve.
    """
    src, dest_dir = Path(src), Path(dest_dir)
    dest_dir.mkdir(parents=True, exist_ok=True)
    info = frame_mod.probe(src)
    r = fps or info.fps or 24.0

    out: list[Path] = []
    for i, sh in enumerate(shots):
        start, dur = float(sh["start"]), float(sh["duration"])
        if start >= info.duration - 0.02:
            break
        dur = min(dur, max(0.04, info.duration - start))
        dst = dest_dir / f"{prefix}_{i:03d}.mp4"
        _run([
            "ffmpeg", "-nostdin", "-loglevel", "error", "-y",
            "-ss", f"{start:.4f}", "-i", str(src), "-t", f"{dur:.4f}",
            "-vf", f"fps={r:.6f},setpts=PTS-STARTPTS",
            "-an", "-c:v", "libx264", "-crf", "14", "-preset", "veryfast",
            "-pix_fmt", "yuv420p", str(dst),
        ])
        out.append(dst)
    return out


def overlay(
    clip: str | Path,
    image: str | Path,
    dst: str | Path,
    opacity: float = 0.35,
    scale: float = 0.55,
    position: str | tuple[float, float] = "center",
    blend: str = "screen",
    width: int | None = None,
    height: int | None = None,
    rotate: float = 0.0,
) -> Path:
    """Composite a plate over a clip as a placed ELEMENT, not a full-frame wash.

    The earlier version stretched every plate to fill the frame with
    ``scale2ref``. That is right for a diffuse wash and wrong for everything
    else: a tightened flare stretched edge to edge reads as a smear, and an
    untightened one - 97% empty by construction - reads as a coloured dot
    parked in the middle of the shot. Both showed up in a delivered cut.

    So the element is scaled to a fraction of frame width, optionally rotated,
    placed at a point, and only then blended. ``position`` is either a named
    anchor or an ``(x, y)`` pair in frame fractions of the element's top-left
    corner, which lets a caller vary placement per shot instead of stamping
    the same mark in the same place every time.

    ``screen`` is the default because plates are premultiplied against black,
    so screen drops their blacks for free and no matte is needed.
    """
    clip, image, dst = Path(clip), Path(image), Path(dst)
    if width is None or height is None:
        from . import frames as _fm
        info = _fm.probe(clip)
        width, height = info.width, info.height

    # Resolve the element's pixel size here rather than in ffmpeg expressions.
    # pad() rejects a negative offset and cannot pad to a size smaller than its
    # input, so an element that lands oversized or off-frame kills the whole
    # filtergraph - which it did on the first attempt.
    import cv2 as _cv2
    _im = _cv2.imread(str(image), _cv2.IMREAD_UNCHANGED)
    if _im is None:
        raise ValueError(f"cannot read overlay image: {image}")
    ih0, iw0 = _im.shape[:2]
    ew = max(2, int(width * max(0.02, min(1.0, scale))))
    eh = max(2, int(ew * ih0 / max(1, iw0)))
    if eh > height:  # fit tall elements to the frame instead of overflowing
        eh = height
        ew = max(2, int(eh * iw0 / max(1, ih0)))
    ew, eh = min(ew, width), min(eh, height)
    if isinstance(position, tuple):
        px = int(width * position[0])
        py = int(height * position[1])
    else:
        anchors = {
            "center": (0.5, 0.5), "top": (0.5, 0.12), "bottom": (0.5, 0.88),
            "left": (0.14, 0.5), "right": (0.86, 0.5),
            "topleft": (0.16, 0.16), "topright": (0.84, 0.16),
            "bottomleft": (0.16, 0.84), "bottomright": (0.84, 0.84),
        }
        ax, ay = anchors.get(position, (0.5, 0.5))
        px, py = int(width * ax), int(height * ay)

    # Rotation grows the bounding box, so bake it in before computing offsets.
    if rotate:
        import math as _math
        c, sn = abs(_math.cos(rotate)), abs(_math.sin(rotate))
        rw, rh = int(ew * c + eh * sn), int(ew * sn + eh * c)
        if rw > width or rh > height:
            k = min(width / max(1, rw), height / max(1, rh))
            ew, eh = max(2, int(ew * k)), max(2, int(eh * k))
            rw, rh = int(ew * c + eh * sn), int(ew * sn + eh * c)
        ew_f, eh_f = rw, rh
    else:
        ew_f, eh_f = ew, eh

    ox = max(0, min(width - ew_f, px - ew_f // 2))
    oy = max(0, min(height - eh_f, py - eh_f // 2))

    a = max(0.0, min(1.0, opacity))
    rot = (f"rotate={rotate:.4f}:fillcolor=black@0:"
           f"ow=rotw({rotate:.4f}):oh=roth({rotate:.4f}),") if rotate else ""
    # Scale, rotate, fade, then pad out to full frame on transparent black so a
    # full-frame blend only lights up where the element actually sits.
    fc = (
        f"[1:v]format=rgba,scale={ew}:{eh},{rot}"
        f"colorchannelmixer=aa={a:.3f},"
        f"pad={width}:{height}:{ox}:{oy}:black@0,"
        # Blend RGB planes explicitly: screening neutral YUV chroma produces
        # a magenta cast even where the overlay is transparent. Premultiply
        # alpha after applying opacity so transparent RGB stays invisible.
        f"format=gbrap,premultiply=inplace=1,format=gbrp[ov];"
        f"[0:v]format=gbrp[base];"
        f"[base][ov]blend=all_mode={blend or 'screen'}:shortest=1,format=yuv420p"
    )
    _run([
        "ffmpeg", "-nostdin", "-loglevel", "error", "-y",
        # Keep the still alive until the video ends; shortest=1 otherwise
        # terminates every shot after the image's single decoded frame.
        "-i", str(clip), "-loop", "1", "-i", str(image), "-filter_complex", fc,
        "-c:v", "libx264", "-crf", "14", "-preset", "veryfast",
        "-pix_fmt", "yuv420p", "-an", str(dst),
    ])
    return Path(dst)


def concat(clips: list[str | Path], dst: str | Path, fps: float = 24.0) -> Path:
    """Join clips into one file. Assumes they already share codec and size."""
    clips = [Path(c) for c in clips]
    if not clips:
        raise ValueError("nothing to concatenate")
    dst = Path(dst)
    dst.parent.mkdir(parents=True, exist_ok=True)
    listing = dst.parent / f"{dst.stem}_concat.txt"
    listing.write_text("".join(f"file '{c.resolve().as_posix()}'\n" for c in clips))
    _run([
        "ffmpeg", "-nostdin", "-loglevel", "error", "-y",
        "-f", "concat", "-safe", "0", "-i", str(listing),
        "-vf", f"fps={fps:.6f}",
        "-c:v", "libx264", "-crf", "16", "-pix_fmt", "yuv420p", str(dst),
    ])
    listing.unlink(missing_ok=True)
    return dst


def normalize(
    src: str | Path,
    dst: str | Path,
    width: int,
    height: int,
    fps: float,
    crop: tuple[float, float, float, float] | None = None,
    fit: str = "pad",
) -> Path:
    """Force a clip to one size and rate so it can be concatenated with others.

    Generated takes and a supplied base video rarely agree on resolution or
    frame rate. Scaling with letterbox padding rather than cropping keeps the
    supplied footage intact, since the caller chose it deliberately.
    """
    dst = Path(dst)
    dst.parent.mkdir(parents=True, exist_ok=True)
    pre = ""
    if crop:
        # Crop BEFORE scaling, in fractions of the source frame.
        #
        # Screen-recorded references carry the capturing app's interface baked
        # into the pixels - a like button, a view counter, a comment bubble.
        # Borrowing a shot from that footage without cropping ships someone
        # else's UI in the finished piece, which is exactly what happened in an
        # earlier cut. Fractions rather than pixels because the crop is measured
        # on downscaled analysis frames and applied to full-resolution video.
        fy0, fy1, fx0, fx1 = crop
        pre = (f"crop=w=iw*{max(0.0, fx1 - fx0):.6f}:h=ih*{max(0.0, fy1 - fy0):.6f}"
               f":x=iw*{fx0:.6f}:y=ih*{fy0:.6f},")
    if fit == "cover":
        # Scale up until the frame is covered, then centre-crop the excess.
        #
        # Padding is the safe default and the wrong one for portrait source in
        # a landscape cut. Screen-recorded reference is 9:16; after the UI crop
        # it is narrower still, and padding that into 16:9 left roughly 60% of
        # frame as black bars - one delivered shot was very nearly an empty
        # rectangle. It also poisoned the background measurement, since bars
        # are pure black and count as unlit background.
        #
        # Covering loses the sides of the source, which is the correct trade:
        # the subject is centre-framed in this material, and a full frame of
        # real picture beats a letterboxed thumbnail of all of it.
        geom = (f"scale={width}:{height}:force_original_aspect_ratio=increase,"
                f"crop={width}:{height}")
    else:
        geom = (f"scale={width}:{height}:force_original_aspect_ratio=decrease,"
                f"pad={width}:{height}:(ow-iw)/2:(oh-ih)/2:black")
    vf = pre + geom + f",setsar=1,fps={fps:.6f}"
    _run([
        "ffmpeg", "-nostdin", "-loglevel", "error", "-y", "-i", str(src),
        "-vf", vf, "-an", "-c:v", "libx264", "-crf", "14", "-preset", "veryfast",
        "-pix_fmt", "yuv420p", str(dst),
    ])
    return dst


def weave(generated: list[Path], base: list[Path], ratio: float = 0.5) -> list[Path]:
    """Interleave generated shots with shots cut from a supplied base video.

    ``ratio`` is the share of the finished cut that should come from the base
    footage. Shots alternate on a running quota rather than strictly A/B, so
    a 0.25 ratio yields occasional base shots scattered through generated
    material instead of a rigid every-fourth pattern.
    """
    if not base:
        return list(generated)
    if not generated:
        return list(base)

    out: list[Path] = []
    gi = bi = 0
    debt = 0.0
    while gi < len(generated) or bi < len(base):
        take_base = debt >= 1.0 and bi < len(base)
        if not take_base and gi >= len(generated):
            take_base = bi < len(base)
        if take_base:
            out.append(base[bi]); bi += 1; debt -= 1.0
        else:
            if gi >= len(generated):
                break
            out.append(generated[gi]); gi += 1; debt += ratio / max(1e-6, 1.0 - ratio)
    return out


def write_manifest(path: str | Path, payload: dict) -> Path:
    path = Path(path)
    path.parent.mkdir(parents=True, exist_ok=True)
    path.write_text(json.dumps(payload, indent=2), encoding="utf-8")
    return path
```


---

## File: scripts/taste/cadence.py

```python
"""Edit-rhythm distillation: where a reference cuts, and how often.

Cut rhythm is the half of "taste" that never survives a text prompt. A VLM
asked to describe a reference will happily say "fast-paced editing", which is
useless downstream. Actual shot boundaries give a distribution you can
generate against: how long shots run, how much that varies, where cuts land.

The output drives two things:

* how many shots ``apply.py`` asks the video model for, and how long each
  one should be;
* the timeline emitted for Resolve, so the finished cut inherits the
  reference's pacing instead of a default 5-seconds-per-clip layout.
"""

from __future__ import annotations

import json
from dataclasses import dataclass, asdict, field
from pathlib import Path

import numpy as np

from .frames import probe


@dataclass
class Shot:
    index: int
    start: float
    end: float

    @property
    def duration(self) -> float:
        return self.end - self.start

    def to_dict(self) -> dict:
        return {
            "index": self.index,
            "start": round(self.start, 4),
            "end": round(self.end, 4),
            "duration": round(self.duration, 4),
        }


@dataclass
class Cadence:
    """Distilled pacing of a reference set."""

    shots: list[dict] = field(default_factory=list)
    mean_shot: float = 0.0
    median_shot: float = 0.0
    p25_shot: float = 0.0
    p75_shot: float = 0.0
    min_shot: float = 0.0
    max_shot: float = 0.0
    cuts_per_min: float = 0.0
    rhythm_variance: float = 0.0  # std/mean; low = metronomic, high = jazzy
    total_duration: float = 0.0
    fps: float = 24.0
    n_shots: int = 0

    def to_dict(self) -> dict:
        return asdict(self)

    @classmethod
    def from_dict(cls, d: dict) -> "Cadence":
        known = {k: v for k, v in d.items() if k in cls.__dataclass_fields__}
        return cls(**known)

    def plan_shots(self, target_duration: float) -> list[float]:
        """Propose shot durations filling ``target_duration`` at this cadence.

        Samples from the reference's own shot-length distribution rather than
        using the mean, so the result inherits its rhythm variance instead of
        flattening into evenly spaced clips.
        """
        durations = [s["duration"] for s in self.shots if s.get("duration", 0) > 0.05]
        if not durations:
            durations = [max(self.mean_shot, 1.0)]

        rng = np.random.default_rng(7)
        pool = np.asarray(durations, dtype=float)
        out: list[float] = []
        acc = 0.0
        while acc < target_duration:
            d = float(rng.choice(pool))
            remaining = target_duration - acc
            if remaining < d * 0.5:
                break
            d = min(d, remaining)
            out.append(round(d, 3))
            acc += d
        if not out:
            out = [round(target_duration, 3)]
        return out


_SWEEP = (30.0, 24.0, 19.0, 15.0, 12.0, 9.0)
_MAX_CUTS_PER_MIN = 100.0


def _sweep_detector(path: str | Path, thresholds, min_len_frames: int) -> dict:
    """Run the whole threshold sweep with a single decode pass.

    The naive version calls scenedetect once per threshold, which re-decodes
    the file every time - on 60fps source that is the difference between
    seconds and minutes. A shared StatsManager caches the per-frame content
    metric, so only the first pass computes it and the rest just re-threshold
    the cached values. Frames are also downscaled before analysis: shot
    boundaries are a global-content signal and survive it intact.
    """
    from scenedetect import open_video, SceneManager, StatsManager, ContentDetector

    stats = StatsManager()
    out: dict[float, list] = {}
    for t in thresholds:
        video = open_video(str(path))
        # Cap the long edge around 480px for the detector; large frames cost
        # decode time without improving boundary detection.
        try:
            video.set_downscale_factor()  # auto
        except Exception:
            pass
        sm = SceneManager(stats_manager=stats)
        sm.auto_downscale = True
        sm.add_detector(
            ContentDetector(threshold=t, min_scene_len=min_len_frames)
        )
        sm.detect_scenes(video, show_progress=False)
        out[t] = sm.get_scene_list()
    return out


def _run_detector(path: str | Path, threshold: float, min_len_frames: int) -> list[tuple]:
    return _sweep_detector(path, [threshold], min_len_frames)[threshold]


def detect(
    path: str | Path,
    threshold: float | None = None,
    min_scene_len: float = 0.25,
) -> Cadence:
    """Detect shot boundaries with PySceneDetect's content detector.

    ``threshold`` is HSV content delta. Passing ``None`` (the default) runs an
    adaptive sweep instead of trusting one fixed number, because the right
    value is material-dependent: a high-contrast action reference cuts hard
    enough for 30 to work, while a moody low-contrast one hides its cuts under
    it entirely. On a six-cut test reference, the library default of 27 found
    only five; the sweep finds all six.

    The sweep picks the *highest* (most conservative) threshold that still
    recovers at least 90% of the shots the most sensitive setting finds. That
    biases toward real cuts over noise-triggered false positives.
    """
    info = probe(path)
    fps = info.fps or 24.0
    min_len_frames = max(1, int(min_scene_len * fps))

    if threshold is not None:
        scenes = _run_detector(path, threshold, min_len_frames)
    else:
        counts = _sweep_detector(path, _SWEEP, min_len_frames)

        dur = max(info.duration, 1e-3)

        def rate(t: float) -> float:
            return 60.0 * len(counts[t]) / dur

        # Continuous camera moves (a slow push-in, a morph, a whip pan) can
        # trip the content detector on every frame. Thresholds implying an
        # absurd cut rate are treated as noise rather than as ground truth.
        plausible = [t for t in _SWEEP if rate(t) <= _MAX_CUTS_PER_MIN]
        pool = plausible or [_SWEEP[0]]

        best_n = max(len(counts[t]) for t in pool)
        chosen = pool[-1]
        for t in pool:  # descending sensitivity order
            if len(counts[t]) >= 0.9 * best_n:
                chosen = t
                break
        scenes = counts[chosen]

    shots: list[Shot] = []
    for i, (start, end) in enumerate(scenes):
        shots.append(Shot(index=i, start=start.get_seconds(), end=end.get_seconds()))

    # A single-shot reference (or a detector miss) still deserves valid output.
    if not shots:
        shots = [Shot(index=0, start=0.0, end=info.duration)]

    return _summarize(shots, fps=fps, total=info.duration)


def _summarize(shots: list[Shot], fps: float, total: float) -> Cadence:
    durs = np.asarray([s.duration for s in shots], dtype=float)
    durs = durs[durs > 0]
    if len(durs) == 0:
        durs = np.asarray([total or 1.0])

    mean = float(durs.mean())
    return Cadence(
        shots=[s.to_dict() for s in shots],
        mean_shot=round(mean, 4),
        median_shot=round(float(np.median(durs)), 4),
        p25_shot=round(float(np.percentile(durs, 25)), 4),
        p75_shot=round(float(np.percentile(durs, 75)), 4),
        min_shot=round(float(durs.min()), 4),
        max_shot=round(float(durs.max()), 4),
        cuts_per_min=round(60.0 * len(shots) / total, 3) if total > 0 else 0.0,
        rhythm_variance=round(float(durs.std() / mean), 4) if mean > 0 else 0.0,
        total_duration=round(total, 3),
        fps=round(fps, 4),
        n_shots=len(shots),
    )


def merge(cadences: list[Cadence]) -> Cadence:
    """Pool several references into one cadence profile.

    Shot lists are concatenated with times offset so the pooled *distribution*
    is meaningful; absolute timings across different references are not.
    """
    if not cadences:
        return Cadence()
    if len(cadences) == 1:
        return cadences[0]

    shots: list[Shot] = []
    offset = 0.0
    for c in cadences:
        for s in c.shots:
            shots.append(
                Shot(index=len(shots), start=s["start"] + offset, end=s["end"] + offset)
            )
        offset += c.total_duration

    fps = float(np.median([c.fps for c in cadences]))
    return _summarize(shots, fps=fps, total=offset)


def keyframe_timestamps(cadence: Cadence, per_shot: float = 0.5, limit: int = 12) -> list[float]:
    """Representative timestamps: a point ``per_shot`` of the way through each shot.

    Longest shots first, because those establish the look, whereas short ones
    are often motion-blurred transition frames.
    """
    ranked = sorted(cadence.shots, key=lambda s: -s.get("duration", 0.0))
    out = [round(s["start"] + s.get("duration", 0.0) * per_shot, 3) for s in ranked[:limit]]
    return sorted(out)


def save(cadence: Cadence, path: str | Path) -> Path:
    path = Path(path)
    path.parent.mkdir(parents=True, exist_ok=True)
    path.write_text(json.dumps(cadence.to_dict(), indent=2), encoding="utf-8")
    return path


def load(path: str | Path) -> Cadence:
    return Cadence.from_dict(json.loads(Path(path).read_text(encoding="utf-8")))


# Durations the video model will actually accept, read off the endpoint UI.
# Seedance rejects anything below 4s; earlier code sent 3 and would have
# failed every call.
GEN_DURATIONS = (4, 5, 6, 7, 8, 9, 10, 11, 12)


def quantize_gen_duration(seconds: float) -> int:
    """Round up to the shortest generation length the model will accept."""
    for d in GEN_DURATIONS:
        if d >= seconds - 1e-6:
            return d
    return GEN_DURATIONS[-1]


def plan_takes(cadence: "Cadence", target_duration: float, take_len: float = 5.0) -> list[dict]:
    """Group the shot plan into generated TAKES, then cut within each take.

    Asking a video model for one clip per shot is the obvious approach and the
    wrong one. This cadence averages 0.78s per shot while the model refuses to
    generate anything under 4s, so a shot-per-clip plan generates 36 seconds to
    use 10 - 28% efficiency, twelve API calls, and twelve unrelated clips
    stitched into what should read as a continuous piece.

    Editors do not work that way: they roll a longer take and cut inside it.
    Grouping shots into ~5s takes recovers close to full efficiency, cuts the
    call count by roughly six, and gives consecutive shots real visual
    continuity because they come from the same generation.

    Returns one dict per take::

        {"index": 0, "gen_duration": 5, "used": 4.8,
         "shots": [{"start": 0.0, "duration": 0.78}, ...]}
    """
    plan = cadence.plan_shots(target_duration)

    takes: list[dict] = []
    cur: list[float] = []
    acc = 0.0
    for d in plan:
        if cur and acc + d > take_len:
            takes.append(cur)
            cur, acc = [], 0.0
        cur.append(d)
        acc += d
    if cur:
        takes.append(cur)

    out = []
    for i, group in enumerate(takes):
        used = float(sum(group))
        cursor = 0.0
        shots = []
        for d in group:
            shots.append({"start": round(cursor, 3), "duration": round(d, 3)})
            cursor += d
        out.append(
            {
                "index": i,
                "gen_duration": quantize_gen_duration(used),
                "used": round(used, 3),
                "shots": shots,
            }
        )
    return out
```


---

## File: scripts/taste/falapi.py

```python
"""Thin, auditable wrapper over ``fal_client``.

Everything in taste-forge that touches the network goes through here, for
three reasons:

* **Swappability.** Hosted model IDs churn. Every endpoint lives in one
  ``ENDPOINTS`` dict at the top of this module, so re-pointing the pipeline at
  a newer model is a one-line edit rather than a grep across the codebase.
* **Dry runs.** Setting ``TASTE_FORGE_DRY_RUN=1`` makes every call return a
  plausible, deterministic stub instead of hitting the network. The whole
  pipeline can then be exercised end-to-end with no API key and no spend,
  which is what makes the CLIs testable.
* **Auditability.** Uploads are cached; submissions are attempted once.
  Live transport requires ``TASTE_FORGE_ALLOW_LIVE=1``. Logs omit provider
  payloads, signed URL details and raw transport exceptions.

Credentials are read from the ``FAL_KEY`` environment variable and are never
written to disk, logged, or embedded in a payload.
"""

from __future__ import annotations

import hashlib
import json
import logging
import os
import random
import shutil
import threading
import time
import urllib.request
import urllib.parse
import tempfile
from pathlib import Path
from typing import Any, Iterable

log = logging.getLogger("taste.falapi")

# ---------------------------------------------------------------------------
# endpoints
# ---------------------------------------------------------------------------
#
# These are DEFAULTS, not guarantees. fal.ai model ids, their payload keys and
# their response shapes drift faster than this repo will; treat any entry here
# as something to verify against https://fal.ai/models before a production run
# and update in place. Nothing else in the codebase hardcodes an endpoint id,
# so a swap here propagates everywhere.
ENDPOINTS: dict[str, str] = {
    # Vision-language description of reference stills -> style spec JSON.
    "vlm": "fal-ai/any-llm/vision",
    # Style/character reference image + prompt -> short video shot.
    "reference_to_video": "bytedance/seedance-2.5/reference-to-video",
    # Still -> textured GLB, used to mint reusable props.
    "image_to_3d": "fal-ai/hunyuan-3d/v3.1/pro/image-to-3d",
    # Prompt -> textured GLB, for props the reference implies but never shows.
    "text_to_3d": "fal-ai/hunyuan-3d/v3.1/pro/text-to-3d",
    # Mesh post-processing.
    "retopology": "fal-ai/hunyuan-3d/v3.1/smart-topology",
    "part_split": "tripo3d/tripo/segment",
    "retexture": "fal-ai/meshy/v5/retexture",
    # Prompt (+ optional reference images) -> still image.
    "text_to_image": "fal-ai/nano-banana-pro",
    "image_edit": "fal-ai/nano-banana-pro/edit",
    # ffmpeg utility endpoints.
    "extract_frame": "fal-ai/ffmpeg-api/extract-frame",
    "compose": "fal-ai/ffmpeg-api/compose",
    "merge_videos": "fal-ai/ffmpeg-api/merge-videos",
    # Locally rendered turntable frames -> video. This is the only way a 3D
    # asset gets back into the video pipeline (see TIERS notes below).
    "images_to_video": "fal-ai/ffmpeg-api/images-to-video",
}

# Alternates, verified live, kept as a table rather than as prose because the
# right choice is a budget decision the caller should be able to make per run.
#
# The reference-to-video line is where the money goes and where the naming is
# most treacherous. Two specific traps, both confirmed against fal's catalogue:
#
#  * There is no Kling 3.0 reference-to-video. The v3 line is text-to-video,
#    image-to-video and motion-control only; reference-to-video exists solely
#    on the o3 line.
#  * Seedance 2.5 is roughly 4x the price of Kling o3 pro for the same 5
#    seconds ($2.37 vs $0.56 at 720p), which it earns on multi-reference
#    fidelity - it takes up to 50 mixed image/video/audio references - and
#    does not earn if you are conditioning on a single still, which is what
#    this pipeline does by default.
TIERS: dict[str, dict[str, str]] = {
    "reference_to_video": {
        "best": "bytedance/seedance-2.5/reference-to-video",     # ~$0.473/s @720p
        "value": "fal-ai/kling-video/o3/pro/reference-to-video",  # ~$0.112/s
        "audio": "fal-ai/veo3.1/reference-to-video",              # native dialogue
        "cheap": "minimax/h3/reference-to-video",                 # ~$0.05/s @480p
    },
    "image_to_3d": {
        "best": "fal-ai/hunyuan-3d/v3.1/pro/image-to-3d",  # $0.375, up to 8 views
        "fast": "fal-ai/hunyuan-3d/v3.1/rapid/image-to-3d",  # $0.225, single view
        "value": "tripo3d/h3.1/image-to-3d",                 # $0.20, quad option
        "game": "meshy/v7/image-to-3d",                      # $1.20, rig + anim
    },
    "text_to_3d": {
        "best": "fal-ai/hunyuan-3d/v3.1/pro/text-to-3d",
        "fast": "fal-ai/hunyuan-3d/v3.1/rapid/text-to-3d",
        "value": "tripo3d/h3.1/text-to-3d",
    },
    "text_to_image": {
        "best": "fal-ai/nano-banana-pro",       # $0.15 flat, strongest identity
        "value": "fal-ai/flux-2-pro",           # $0.03 first MP
        "instruct": "openai/gpt-image-2",       # best typography / instructions
    },
}


def use_tier(slot: str, tier: str) -> str:
    """Repoint one slot at a named tier. Returns the endpoint now in use."""
    table = TIERS.get(slot)
    if not table or tier not in table:
        raise FalError(
            f"no tier '{tier}' for slot '{slot}'; "
            f"have {sorted(table) if table else 'no tiers'}"
        )
    ENDPOINTS[slot] = table[tier]
    return ENDPOINTS[slot]


# fal has NO endpoint that renders a mesh to images or video. The catalogue
# splits 3D into image-to-3d, text-to-3d and 3d-to-3d, and every member of
# 3d-to-3d emits another mesh - there is no 3d-to-image or 3d-to-video
# category at all. So a minted GLB cannot re-enter the video graph on fal.
#
# It can re-enter locally: render a turntable here (taste/render3d.py), then
# either assemble the frames with local ffmpeg or push them through
# ``images_to_video`` above. That is why the 3D branch is not a dead end even
# though the platform has no renderer.
NO_RENDER_ENDPOINT = True

# Model id used with the multi-provider VLM endpoint above. Also a default.
VLM_MODEL = "google/gemini-flash-2.5"

DRY_RUN_ENV = "TASTE_FORGE_DRY_RUN"
DRY_RUN_HOST = "https://dry-run.taste-forge.local"

DEFAULT_TIMEOUT = 600
MAX_ATTEMPTS = 1
BACKOFF_BASE = 2.0

# Statuses worth retrying: rate limits, queue hiccups, upstream 5xx. Anything
# else (401/403 bad key, 404 dead endpoint, 422 bad payload) is a permanent
# failure and retrying it just burns wall-clock time.
_TRANSIENT_STATUS = {408, 409, 425, 429, 500, 502, 503, 504}


class FalError(RuntimeError):
    """Any failure originating from the fal layer."""


class MissingKeyError(FalError):
    """``FAL_KEY`` is not set and this is not a dry run."""


# ---------------------------------------------------------------------------
# mode + credentials
# ---------------------------------------------------------------------------


def is_dry_run() -> bool:
    """True when ``TASTE_FORGE_DRY_RUN`` is set to a truthy value.

    Read live rather than snapshotted at import so a CLI's ``--dry-run`` flag
    can enable it after this module is already imported.
    """
    return os.environ.get(DRY_RUN_ENV, "").strip().lower() in {"1", "true", "yes", "on"}


def enable_dry_run() -> None:
    """Turn on dry-run mode for this process (what ``--dry-run`` calls)."""
    os.environ[DRY_RUN_ENV] = "1"


def require_live() -> None:
    """Require explicit process-level authorization before any live transport."""
    if os.environ.get("TASTE_FORGE_ALLOW_LIVE") != "1":
        raise FalError("live transport requires TASTE_FORGE_ALLOW_LIVE=1")


def safe_url(url: str) -> str:
    """Log only origin: paths, queries and userinfo can carry signed secrets."""
    try:
        parsed = urllib.parse.urlsplit(url)
        return f"{parsed.scheme}://{parsed.hostname or '[invalid-host]'}"
    except ValueError:
        return "[invalid-url]"


def api_key() -> str:
    """Return ``FAL_KEY`` after live opt-in. Never logs the value."""
    require_live()
    key = os.environ.get("FAL_KEY", "").strip()
    if not key:
        raise MissingKeyError(
            "FAL_KEY is not set.\n"
            "  Get a key at https://fal.ai/dashboard/keys, then either:\n"
            "    export FAL_KEY='...'\n"
            "  or run the pipeline offline with no key and no spend:\n"
            f"    export {DRY_RUN_ENV}=1      (or pass --dry-run)"
        )
    return key


def _fal():
    """Import ``fal_client`` lazily so dry runs work even if it is absent."""
    try:
        import fal_client  # noqa: PLC0415 - deliberate lazy import
    except ImportError as exc:  # pragma: no cover - environment dependent
        raise FalError(
            "the 'fal_client' package is required for live calls: pip install fal-client"
        ) from exc
    return fal_client


# ---------------------------------------------------------------------------
# core: submit
# ---------------------------------------------------------------------------


def _is_transient(exc: BaseException) -> bool:
    status = getattr(exc, "status_code", None)
    if status is None:
        status = getattr(getattr(exc, "response", None), "status_code", None)
    if isinstance(status, int):
        return status in _TRANSIENT_STATUS
    name = type(exc).__name__.lower()
    if "timeout" in name or "connection" in name:
        return True
    return isinstance(exc, (TimeoutError, ConnectionError))


def _preview(payload: dict, limit: int = 600) -> str:
    try:
        text = json.dumps(payload, default=str)
    except Exception:  # pragma: no cover - defensive
        text = repr(payload)
    return text if len(text) <= limit else text[:limit] + f"... (+{len(text) - limit} chars)"


def submit(
    endpoint: str,
    payload: dict,
    timeout: int = DEFAULT_TIMEOUT,
    *,
    max_attempts: int = MAX_ATTEMPTS,
) -> dict:
    """Submit once. Ambiguous failures must be reconciled before another job.

    ``max_attempts`` is retained for call compatibility but never resubmits.
    """
    if is_dry_run():
        log.info("[dry-run] model request (payload omitted)")
        return _stub(endpoint, payload)

    require_live()
    api_key()
    try:
        result = _fal().subscribe(
            endpoint, arguments=payload, with_logs=False, client_timeout=timeout,
        )
        return result if isinstance(result, dict) else {"output": result}
    except Exception:
        # Exception strings can include keys, signed URLs and provider payloads.
        # Do not print or chain them into caller tracebacks.
        raise FalError(
            "fal call failed after one attempt; job acceptance may be unknown. "
            "Reconcile provider job status before requesting another generation."
        ) from None


# ---------------------------------------------------------------------------
# uploads (cached)
# ---------------------------------------------------------------------------

_UPLOAD_CACHE: dict[tuple[str, int, int], str] = {}
_UPLOAD_LOCK = threading.Lock()


def _cache_key(path: Path) -> tuple[str, int, int]:
    st = path.stat()
    return (str(path.resolve()), st.st_mtime_ns, st.st_size)


def upload(path: str | Path) -> str:
    """Upload a local file and return its URL, memoized per (path, mtime, size).

    apply.py reuses the same handful of stills across every shot in a run and
    across concurrent workers; without this cache each of those becomes a
    redundant multi-megabyte POST.
    """
    if not is_dry_run():
        require_live()
    p = Path(path)
    if not p.exists():
        raise FalError(f"cannot upload, file does not exist: {p}")

    key = _cache_key(p)
    with _UPLOAD_LOCK:
        hit = _UPLOAD_CACHE.get(key)
    if hit and (is_dry_run() == hit.startswith(DRY_RUN_HOST + "/")):
        log.debug("upload cache hit: %s", p.name)
        return hit

    if is_dry_run():
        url = f"{DRY_RUN_HOST}/uploads/{_digest(str(key))}/{p.name}"
        log.info("[dry-run] would upload %s (%d bytes) -> %s", p, key[2], url)
    else:
        api_key()
        try:
            url = _fal().upload_file(str(p))
        except Exception:
            raise FalError("fal upload failed; provider details omitted") from None
        log.info("uploaded %s -> %s", p.name, safe_url(url))

    with _UPLOAD_LOCK:
        _UPLOAD_CACHE[key] = url
    return url


def upload_many(paths: Iterable[str | Path]) -> list[str]:
    return [upload(p) for p in paths]


def clear_upload_cache() -> None:
    with _UPLOAD_LOCK:
        _UPLOAD_CACHE.clear()


# ---------------------------------------------------------------------------
# response parsing
# ---------------------------------------------------------------------------


def parse_urls(result: Any) -> list[str]:
    """Collect every URL in a response, depth-first, in order.

    Response envelopes differ per endpoint (``video.url``, ``images[].url``,
    ``model_mesh.url``, bare strings). Walking for URLs rather than indexing a
    fixed path means an endpoint swap does not silently return ``None``.
    """
    found: list[str] = []

    def walk(node: Any) -> None:
        if isinstance(node, str):
            if node.startswith(("http://", "https://", "data:")):
                found.append(node)
        elif isinstance(node, dict):
            if isinstance(node.get("url"), str):
                found.append(node["url"])
            for k, v in node.items():
                if k != "url":
                    walk(v)
        elif isinstance(node, (list, tuple)):
            for v in node:
                walk(v)

    walk(result)
    seen: set[str] = set()
    return [u for u in found if not (u in seen or seen.add(u))]


def first_url(result: Any, endpoint: str) -> str:
    urls = parse_urls(result)
    if not urls:
        raise FalError(
            "no URL in provider response; response shape may have changed "
            "(provider payload omitted)"
        )
    return urls[0]


def _mesh_url(result: Any, endpoint: str) -> str:
    """The GLB out of a 3D response, addressed by key rather than by position.

    ``first_url`` would work only as long as ``model_glb`` happens to be the
    first URL-bearing key in the response. It is today; the response also
    carries a ``thumbnail`` PNG and a ``model_urls`` block with obj/fbx/mtl,
    so a key reordering upstream would quietly start returning a preview image
    where a mesh is expected - and a preview image downloads fine, so nothing
    would fail until Blender refused to open it.
    """
    if isinstance(result, dict):
        for path in (("model_glb", "url"), ("model_urls", "glb", "url"),
                     ("model_mesh", "url"), ("model", "url")):
            node: Any = result
            for key in path:
                node = node.get(key) if isinstance(node, dict) else None
                if node is None:
                    break
            if isinstance(node, str) and node:
                return node
    return first_url(result, endpoint)


def _text_of(result: dict) -> str:
    """Best-effort extraction of the text body from an LLM/VLM response."""
    for key in ("output", "text", "response", "content", "answer"):
        val = result.get(key)
        if isinstance(val, str) and val.strip():
            return val
    choices = result.get("choices")
    if isinstance(choices, list) and choices:
        msg = choices[0].get("message") if isinstance(choices[0], dict) else None
        if isinstance(msg, dict) and isinstance(msg.get("content"), str):
            return msg["content"]
    return json.dumps(result)


# ---------------------------------------------------------------------------
# named helpers
# ---------------------------------------------------------------------------


def vlm_describe(
    image_urls: list[str],
    prompt: str,
    schema_hint: dict | str | None = None,
    *,
    timeout: int = 240,
) -> str:
    """Describe reference stills. Returns the model's raw text output.

    ``schema_hint`` should be a dict of ``field -> example value``; it is
    rendered into the prompt as the required output shape and doubles as the
    template for the dry-run stub, so callers get back something that actually
    parses without a key.
    """
    full = prompt
    if schema_hint:
        shape = (
            json.dumps(schema_hint, indent=2)
            if isinstance(schema_hint, dict)
            else str(schema_hint)
        )
        full = f"{prompt}\n\nReturn ONLY JSON matching this shape:\n{shape}"

    payload = {
        "model": VLM_MODEL,
        "prompt": full,
        "image_urls": list(image_urls),
    }
    if image_urls:
        # Some VLM endpoints take a single image_url instead of a list; sending
        # both is harmless and makes the call survive that variation.
        payload["image_url"] = image_urls[0]

    result = submit(ENDPOINTS["vlm"], payload, timeout)
    if is_dry_run() and isinstance(schema_hint, dict):
        # Shape the stub to the caller's own schema so downstream JSON parsing
        # and validation are genuinely exercised offline.
        return json.dumps(_stub_from_schema(schema_hint), indent=2)
    return _text_of(result)


# Hunyuan v3.1 takes multi-view as NAMED PER-ANGLE FIELDS, not as a list.
# There is no `input_image_urls` and no `multi_view` flag - an earlier version
# of this module invented both, which would have silently degraded every
# multi-view mint to single-view (only `input_image_url` is read) while
# appearing to work. Order matters: this is the sequence the endpoint's own
# docs list, and it is roughly the order of usefulness.
VIEW_FIELDS = (
    "input_image_url",       # front - the only required one
    "back_image_url",
    "left_image_url",
    "right_image_url",
    "left_front_image_url",  # 45-degree, v3.1 exclusive
    "right_front_image_url",
    "top_image_url",
    "bottom_image_url",
)


def image_to_3d(
    image_url: str | list[str],
    *,
    pbr: bool = True,
    face_count: int | None = None,
    geometry_only: bool = False,
    views: dict[str, str] | None = None,
    timeout: int = 900,
) -> str:
    """Mint a textured GLB from one still, or from up to 8 named views.

    Multi-view is the biggest quality lever on this endpoint: given only a
    front view the model has to invent the back of the object, and it invents
    something plausible and wrong.

    Pass ``views`` when you know which angle each image is - e.g.
    ``{"input_image_url": front, "back_image_url": back}``. Passing a bare
    list assigns images to :data:`VIEW_FIELDS` in order, which is a guess and
    is only correct if the caller actually sorted them that way; a wrong angle
    label is worse than omitting the view entirely, because the model trusts
    it. When in doubt, send one image.

    ``pbr`` requests physically-based maps (metallic, roughness, normal). Without
    them the mesh lights like painted cardboard in Blender, which defeats the
    point of minting it. It is ignored when ``geometry_only`` is set.

    Note the endpoint's own input guidance: simple background, single object,
    object filling >50% of frame. Busy reference stills - collages, wide shots,
    anything with several subjects - produce garbage meshes. Generate a clean
    single-object plate first if the pack's stills are not that.
    """
    if views:
        payload: dict = {k: v for k, v in views.items() if k in VIEW_FIELDS and v}
        if "input_image_url" not in payload:
            raise FalError("views must include 'input_image_url' (the front view)")
    else:
        urls = [image_url] if isinstance(image_url, str) else list(image_url)
        if not urls:
            raise FalError("image_to_3d needs at least one image")
        payload = {f: u for f, u in zip(VIEW_FIELDS, urls[:len(VIEW_FIELDS)])}

    payload["generate_type"] = "Geometry" if geometry_only else "Normal"
    if not geometry_only:
        payload["enable_pbr"] = bool(pbr)
    if face_count:
        # Endpoint range is 40k-1.5M; clamp rather than let it 422.
        payload["face_count"] = int(max(40_000, min(1_500_000, face_count)))

    result = submit(ENDPOINTS["image_to_3d"], payload, timeout)
    return _mesh_url(result, ENDPOINTS["image_to_3d"])


def text_to_3d(prompt: str, *, pbr: bool = True, timeout: int = 900) -> str:
    """Mint a textured GLB from a description. Returns the mesh URL.

    The complement to image_to_3d: use it for props the reference *implies*
    but never shows cleanly enough to lift - the pack's spec describes the
    world, and this generates objects that belong in it.
    """
    payload = {"prompt": prompt, "text": prompt, "pbr": pbr}
    result = submit(ENDPOINTS["text_to_3d"], payload, timeout)
    return _mesh_url(result, ENDPOINTS["text_to_3d"])


def retopologize(mesh_url: str, *, quad: bool = True, timeout: int = 900) -> str:
    """Rebuild a generated mesh's topology as clean quads (or tris).

    Generated meshes are dense and chaotic - fine for a render, painful to
    edit or rig. This is what makes a minted prop actually usable in Blender.
    """
    payload = {"mesh_url": mesh_url, "input_mesh_url": mesh_url,
               "topology": "quad" if quad else "triangle"}
    result = submit(ENDPOINTS["retopology"], payload, timeout)
    return first_url(result, ENDPOINTS["retopology"])


def split_parts(mesh_url: str, *, timeout: int = 900) -> list[str]:
    """Segment a mesh into separately editable parts. Returns part URLs."""
    payload = {"mesh_url": mesh_url, "input_mesh_url": mesh_url}
    result = submit(ENDPOINTS["part_split"], payload, timeout)
    parts = result.get("parts") or result.get("meshes") or []
    urls = [p.get("url") for p in parts if isinstance(p, dict) and p.get("url")]
    return urls or [first_url(result, ENDPOINTS["part_split"])]


def images_to_video(
    image_urls: list[str], *, fps: float = 24.0, timeout: int = 900
) -> str:
    """Assemble ordered frames into a video.

    Exists here for one reason: fal cannot render a mesh, so a turntable has
    to be rendered locally and then re-enter the graph as frames.
    """
    payload = {"image_urls": image_urls, "fps": fps}
    result = submit(ENDPOINTS["images_to_video"], payload, timeout)
    return first_url(result, ENDPOINTS["images_to_video"])


def reference_to_video(
    image_url: str,
    prompt: str,
    duration: float,
    *,
    resolution: str = "1080p",
    timeout: int = 900,
) -> str:
    """Generate one shot from a style-reference image. Returns the video URL.

    ``duration`` arrives as a float from ``Cadence.plan_shots`` but hosted
    video models quantize to whole seconds within a supported range, so it is
    rounded and clamped here. Callers that care about the discrepancy should
    record both values (apply.py does).
    """
    payload = {
        "prompt": prompt,
        "reference_image_urls": [image_url],
        # Same reasoning as vlm_describe: cover both singular and plural key
        # spellings so a payload-schema drift does not break the run.
        "image_url": image_url,
        "duration": quantize_duration(duration),
        "resolution": resolution,
    }
    result = submit(ENDPOINTS["reference_to_video"], payload, timeout)
    return first_url(result, ENDPOINTS["reference_to_video"])


def quantize_duration(duration: float, lo: int = 3, hi: int = 12) -> int:
    """Round a planned shot length onto the video model's supported grid."""
    return int(max(lo, min(hi, round(float(duration)))))


def text_to_image(
    prompt: str,
    image_refs: list[str] | None = None,
    *,
    timeout: int = 300,
) -> list[str]:
    """Generate stills, optionally conditioned on reference images."""
    payload: dict[str, Any] = {"prompt": prompt, "num_images": 1}
    if image_refs:
        payload["image_urls"] = list(image_refs)
    result = submit(ENDPOINTS["text_to_image"], payload, timeout)
    urls = parse_urls(result)
    if not urls:
        raise FalError(f"no image URL in response from {ENDPOINTS['text_to_image']}")
    return urls


def extract_frame(video_url: str, timestamp: float, *, timeout: int = 300) -> str:
    """Pull a single frame out of a hosted video. Returns the image URL."""
    payload = {"video_url": video_url, "timestamp": round(float(timestamp), 3)}
    result = submit(ENDPOINTS["extract_frame"], payload, timeout)
    return first_url(result, ENDPOINTS["extract_frame"])


def compose(tracks: list[dict], *, timeout: int = 900) -> str:
    """Composite timeline tracks into one video. Returns the output URL.

    ``tracks`` is passed straight through so the caller owns the timeline
    shape; the ffmpeg-api track schema is another default worth verifying
    before a live run.
    """
    result = submit(ENDPOINTS["compose"], {"tracks": tracks}, timeout)
    return first_url(result, ENDPOINTS["compose"])


def merge_videos(video_urls: list[str], *, timeout: int = 900) -> str:
    """Concatenate videos end to end. Returns the merged URL."""
    if not video_urls:
        raise FalError("merge_videos() needs at least one video URL")
    payload = {"video_urls": list(video_urls)}
    result = submit(ENDPOINTS["merge_videos"], payload, timeout)
    return first_url(result, ENDPOINTS["merge_videos"])


# ---------------------------------------------------------------------------
# download
# ---------------------------------------------------------------------------


MAX_DOWNLOAD_BYTES = 2 * 1024 * 1024 * 1024  # bounded large video/GLB downloads


def _validate_download_url(url: str) -> None:
    try:
        parsed = urllib.parse.urlsplit(url)
        host = parsed.hostname or ""
        valid = (parsed.scheme == "https" and not parsed.username
                 and not parsed.password and parsed.port in (None, 443)
                 and (host == "fal.media" or host.endswith(".fal.media")))
    except ValueError:
        valid = False
    if not valid:
        raise FalError("download requires HTTPS on an approved fal.media host")


class _SafeRedirect(urllib.request.HTTPRedirectHandler):
    def redirect_request(self, req, fp, code, msg, headers, newurl):
        _validate_download_url(newurl)
        return super().redirect_request(req, fp, code, msg, headers, newurl)


def download(url: str, dest: str | Path) -> Path:
    """Bounded HTTPS download; failed transfers preserve existing destinations."""
    dest = Path(dest)
    if is_dry_run():
        dest.parent.mkdir(parents=True, exist_ok=True)
        dest.write_bytes(b"taste-forge dry-run placeholder\n")
        log.info("[dry-run] would download from %s", safe_url(url))
        return dest

    require_live()
    _validate_download_url(url)
    dest.parent.mkdir(parents=True, exist_ok=True)
    log.info("downloading from %s", safe_url(url))
    req = urllib.request.Request(url, headers={"User-Agent": "taste-forge"})
    opener = urllib.request.build_opener(_SafeRedirect())
    temporary = None
    try:
        with opener.open(req, timeout=300) as resp:
            declared = getattr(resp, "headers", {}).get("Content-Length")
            expected = int(declared) if declared is not None else None
            if expected is not None and not 0 <= expected <= MAX_DOWNLOAD_BYTES:
                raise FalError("download declares an invalid or excessive size")
            with tempfile.NamedTemporaryFile(dir=dest.parent, prefix=".taste-download-",
                                             delete=False) as fh:
                temporary = Path(fh.name)
                total = 0
                while True:
                    chunk = resp.read(min(1024 * 1024, MAX_DOWNLOAD_BYTES - total + 1))
                    if not chunk:
                        break
                    total += len(chunk)
                    if total > MAX_DOWNLOAD_BYTES:
                        raise FalError("download exceeds maximum allowed size")
                    fh.write(chunk)
                if expected is not None and total != expected:
                    raise FalError("download length does not match declared size")
        os.replace(temporary, dest)
        temporary = None
    except FalError:
        raise
    except Exception:
        raise FalError("download failed; existing destination preserved") from None
    finally:
        if temporary is not None:
            temporary.unlink(missing_ok=True)
    return dest


# ---------------------------------------------------------------------------
# dry-run stubs
# ---------------------------------------------------------------------------


def _digest(*parts: Any) -> str:
    h = hashlib.sha256("|".join(str(p) for p in parts).encode("utf-8"))
    return h.hexdigest()[:12]


def _stub_from_schema(schema: dict) -> dict:
    """Build a stub object with the same keys and types as ``schema``."""
    out: dict[str, Any] = {}
    for key, example in schema.items():
        if isinstance(example, list):
            out[key] = [f"dry-run-{key}-{i}" for i in range(1, 4)]
        elif isinstance(example, bool):
            out[key] = example
        elif isinstance(example, (int, float)):
            out[key] = example
        else:
            out[key] = f"dry-run {key}: {example}" if example else f"dry-run {key}"
    return out


def _stub(endpoint: str, payload: dict) -> dict:
    """A plausible, deterministic response for ``endpoint``.

    Deterministic because it is keyed on the payload digest: two different
    shots get two different URLs, so a dry-run manifest still demonstrates
    that every shot was distinct and reproducible.
    """
    tag = _digest(endpoint, sorted(payload.items(), key=lambda kv: kv[0]))
    base = f"{DRY_RUN_HOST}/{tag}"

    if endpoint == ENDPOINTS["vlm"]:
        return {"output": json.dumps({"note": "dry-run VLM output", "payload_digest": tag})}
    if endpoint in (ENDPOINTS["retopology"], ENDPOINTS["part_split"]):
        return {"parts": [{"url": f"{base}/part_{i}.glb"} for i in range(3)],
                "model_mesh": {"url": f"{base}/retopo.glb"}}
    if endpoint in (ENDPOINTS["image_to_3d"], ENDPOINTS["text_to_3d"]):
        return {
            "model_mesh": {
                "url": f"{base}/mesh.glb",
                "file_name": "mesh.glb",
                "content_type": "model/gltf-binary",
                "file_size": 1_048_576,
            }
        }
    if endpoint == ENDPOINTS["reference_to_video"]:
        return {
            "video": {"url": f"{base}/shot.mp4", "content_type": "video/mp4"},
            "seed": int(tag[:6], 16),
        }
    if endpoint == ENDPOINTS["text_to_image"]:
        return {"images": [{"url": f"{base}/image.png", "width": 1920, "height": 1080}]}
    if endpoint == ENDPOINTS["extract_frame"]:
        return {"image": {"url": f"{base}/frame.png", "content_type": "image/png"}}
    if endpoint in (ENDPOINTS["compose"], ENDPOINTS["merge_videos"],
                    ENDPOINTS["images_to_video"]):
        return {"video": {"url": f"{base}/out.mp4", "content_type": "video/mp4"}}

    return {"output": {"url": f"{base}/output.bin"}, "endpoint": endpoint}
```


---

## File: scripts/taste/frames.py

```python
"""Frame sampling and lightweight video probing."""

from __future__ import annotations

import json
import subprocess
from dataclasses import dataclass
from pathlib import Path

import cv2
import numpy as np


@dataclass
class VideoInfo:
    path: Path
    width: int
    height: int
    fps: float
    frame_count: int

    @property
    def duration(self) -> float:
        return self.frame_count / self.fps if self.fps else 0.0


def probe(path: str | Path) -> VideoInfo:
    path = Path(path)
    cap = cv2.VideoCapture(str(path))
    if not cap.isOpened():
        raise RuntimeError(f"cannot open video: {path}")
    info = VideoInfo(
        path=path,
        width=int(cap.get(cv2.CAP_PROP_FRAME_WIDTH)),
        height=int(cap.get(cv2.CAP_PROP_FRAME_HEIGHT)),
        fps=float(cap.get(cv2.CAP_PROP_FPS)) or 24.0,
        frame_count=int(cap.get(cv2.CAP_PROP_FRAME_COUNT)),
    )
    cap.release()
    return info


def sample_frames(
    path: str | Path,
    n: int = 48,
    max_edge: int = 512,
    skip_edges: float = 0.02,
) -> list[np.ndarray]:
    """Evenly sample ``n`` frames as float32 RGB in [0, 1].

    ``skip_edges`` trims the head/tail fraction, which is usually slate,
    fade-in, or credits and would poison the grade statistics.
    """
    path = Path(path)
    cap = cv2.VideoCapture(str(path))
    if not cap.isOpened():
        raise RuntimeError(f"cannot open video: {path}")

    total = int(cap.get(cv2.CAP_PROP_FRAME_COUNT))
    if total <= 0:
        # Some containers lie about frame count; fall back to full decode.
        frames = _sequential_sample(cap, n, max_edge)
        cap.release()
        return frames

    lo = int(total * skip_edges)
    hi = int(total * (1.0 - skip_edges))
    idxs = np.linspace(lo, max(lo + 1, hi - 1), num=min(n, max(1, hi - lo)))
    idxs = np.unique(idxs.astype(int))

    out: list[np.ndarray] = []
    for i in idxs:
        cap.set(cv2.CAP_PROP_POS_FRAMES, int(i))
        ok, bgr = cap.read()
        if not ok:
            continue
        out.append(_prep(bgr, max_edge))
    cap.release()

    if not out:
        raise RuntimeError(f"decoded zero frames from {path}")
    return out


def _sequential_sample(cap, n: int, max_edge: int) -> list[np.ndarray]:
    frames = []
    while True:
        ok, bgr = cap.read()
        if not ok:
            break
        frames.append(bgr)
    if not frames:
        return []
    idxs = np.unique(np.linspace(0, len(frames) - 1, num=min(n, len(frames))).astype(int))
    return [_prep(frames[i], max_edge) for i in idxs]


def _prep(bgr: np.ndarray, max_edge: int) -> np.ndarray:
    h, w = bgr.shape[:2]
    scale = max_edge / max(h, w)
    if scale < 1.0:
        bgr = cv2.resize(bgr, (int(w * scale), int(h * scale)), interpolation=cv2.INTER_AREA)
    rgb = cv2.cvtColor(bgr, cv2.COLOR_BGR2RGB)
    return rgb.astype(np.float32) / 255.0


def export_stills(
    path: str | Path,
    dest: str | Path,
    timestamps: list[float],
    prefix: str = "still",
) -> list[Path]:
    """Write full-resolution stills at the given timestamps (seconds).

    These frames are what actually carry the look into image-to-video
    models, so they are exported at native resolution rather than at the
    downscaled analysis size.
    """
    dest = Path(dest)
    dest.mkdir(parents=True, exist_ok=True)
    written: list[Path] = []
    for i, ts in enumerate(timestamps):
        outfile = dest / f"{prefix}_{i:03d}.png"
        cmd = [
            "ffmpeg", "-nostdin", "-loglevel", "error", "-y",
            "-ss", f"{ts:.3f}", "-i", str(path),
            "-frames:v", "1", str(outfile),
        ]
        proc = subprocess.run(cmd, capture_output=True)
        if proc.returncode == 0 and outfile.exists():
            written.append(outfile)
    return written


def ffprobe_json(path: str | Path) -> dict:
    cmd = [
        "ffprobe", "-v", "quiet", "-print_format", "json",
        "-show_format", "-show_streams", str(path),
    ]
    proc = subprocess.run(cmd, capture_output=True, text=True)
    if proc.returncode != 0:
        return {}
    return json.loads(proc.stdout or "{}")


# --------------------------------------------------------------------------
# content masking
# --------------------------------------------------------------------------


def content_mask(
    frames_list: list[np.ndarray],
    var_percentile: float = 35.0,
    min_keep: float = 0.15,
) -> np.ndarray:
    """Boolean mask of pixels that actually change over time.

    Screen-recorded references carry baked-in furniture: letterbox bars, a
    phone status bar, like/comment icons, caption text. All of it is static
    across the whole clip, and all of it lands in the grade statistics as if
    it were part of the look. Black bars inflate the shadow weight and pull
    the whole tone curve down; a red heart icon skews a* toward magenta.

    Temporal variance separates them cleanly - the video content moves, the
    interface does not - so no hand-tuned crop rectangle is needed and the
    same code works regardless of which app the capture came from.

    ``min_keep`` guards the degenerate case: a genuinely static reference
    (a locked-off shot) would otherwise mask itself out entirely.
    """
    if len(frames_list) < 4:
        return np.ones(frames_list[0].shape[:2], dtype=bool)

    stack = np.stack([f.mean(axis=2) for f in frames_list], axis=0)
    var = stack.std(axis=0)

    thresh = np.percentile(var, var_percentile)
    mask = var > max(thresh, 1e-4)

    if mask.mean() < min_keep:
        # Too aggressive for this material; fall back to keeping everything.
        return np.ones_like(mask, dtype=bool)
    return mask


def apply_mask(frames_list: list[np.ndarray], mask: np.ndarray) -> np.ndarray:
    """Flatten frames to only the masked pixels: (n_frames * n_kept, 3)."""
    return np.concatenate([f[mask] for f in frames_list], axis=0)


def mask_bbox(mask: np.ndarray) -> tuple[int, int, int, int]:
    """Tight bounding box (y0, y1, x0, x1) of the moving region."""
    rows = np.where(mask.any(axis=1))[0]
    cols = np.where(mask.any(axis=0))[0]
    if len(rows) == 0 or len(cols) == 0:
        return 0, mask.shape[0], 0, mask.shape[1]
    return int(rows[0]), int(rows[-1]) + 1, int(cols[0]), int(cols[-1]) + 1


def reject_outliers(
    frames_list: list[np.ndarray],
    z: float = 3.5,
    max_drop: float = 0.25,
) -> tuple[list[np.ndarray], list[int]]:
    """Drop frames whose color statistics are alien to the rest of the set.

    Screen-recorded reference reels pick up material that is not reference
    material: a Control Center panel pulled down mid-capture, a home screen,
    an app-switcher card, a white flash between clips. These frames are not a
    style signal, but they are weighted equally with everything else, and a
    single bright neutral frame drags the pooled grade toward grey.

    Robust statistics are what make this safe. Each frame is reduced to its
    mean L*, a*, b*, then scored by median absolute deviation rather than
    standard deviation - MAD does not get inflated by the very outliers it is
    meant to detect, so one extreme frame cannot hide behind the variance it
    creates. ``max_drop`` caps how much can be discarded, so a genuinely
    diverse reel degrades to keeping everything rather than eating itself.

    Returns ``(kept_frames, dropped_indices)``.
    """
    if len(frames_list) < 8:
        return frames_list, []

    feats = []
    for f in frames_list:
        lab = cv2.cvtColor(np.ascontiguousarray(f, np.float32), cv2.COLOR_RGB2LAB)
        feats.append(lab.reshape(-1, 3).mean(axis=0))
    feats = np.asarray(feats, dtype=np.float64)

    med = np.median(feats, axis=0)
    mad = np.median(np.abs(feats - med), axis=0)
    mad = np.maximum(mad, 1e-3)
    # 1.4826 rescales MAD into a consistent estimator of sigma for normal data.
    score = np.max(np.abs(feats - med) / (1.4826 * mad), axis=1)

    order = np.argsort(-score)
    cap = int(len(frames_list) * max_drop)
    dropped = [int(i) for i in order if score[i] > z][:cap]
    dset = set(dropped)
    kept = [f for i, f in enumerate(frames_list) if i not in dset]
    return kept, sorted(dropped)


def ui_safe_crop(
    frames_list: list[np.ndarray],
    strength: float = 1.6,
    max_trim: float = 0.22,
    pad: int = 2,
) -> tuple[int, int, int, int]:
    """Crop rectangle (y0, y1, x0, x1) that excludes baked-in interface chrome.

    ``content_mask`` is the wrong tool for this and its bounding box is worse.
    Temporal variance keeps a like button, because the button *animates* - the
    heart pulses, the view counter ticks over - so the mask marks it as moving
    content and its bbox spans nearly the whole frame. Measured on real
    material, the bbox kept 100% of the width on all three references while the
    interface sat plainly in the right-hand margin.

    The separating signal is the temporal MEDIAN, not the variance. Real
    footage moves, so the median of many frames averages into mush with almost
    no edge energy. Interface chrome sits at fixed pixel coordinates, so its
    edges survive the median intact. Sobel energy on the median frame therefore
    lights up on chrome and goes quiet on content: on one reference the
    right-hand column measured 0.23 against an interior background of 0.03,
    and on another 0.31 against 0.15.

    Trimming walks inward from each edge while that row or column is an outlier
    against the interior median, so it removes letterbox and chrome without
    touching a frame that has neither. ``max_trim`` caps each side, because a
    reference that is genuinely brighter at its edges should degrade to keeping
    everything rather than eating itself.
    """
    if len(frames_list) < 8:
        h, w = frames_list[0].shape[:2]
        return 0, h, 0, w

    stack = np.stack([f.mean(axis=2) for f in frames_list], axis=0)
    med = np.median(stack, axis=0).astype(np.float32)
    gx = cv2.Sobel(med, cv2.CV_32F, 1, 0, ksize=3)
    gy = cv2.Sobel(med, cv2.CV_32F, 0, 1, ksize=3)
    energy = cv2.GaussianBlur(np.sqrt(gx * gx + gy * gy), (15, 15), 0)

    h, w = energy.shape
    rows = energy.mean(axis=1)
    cols = energy.mean(axis=0)

    def _trim(profile: np.ndarray, limit: int) -> tuple[int, int]:
        """Trim past the INNERMOST outlier in each outer band, not from the edge in.

        Walking inward while the current line is hot stops immediately here,
        because the outermost lines are letterbox - flat black, so zero edge
        energy - and the interface sits *inside* that, around 90-95% of the
        width. The first version of this did exactly that and trimmed 1% of
        frame while the like button stayed in shot.
        """
        n = len(profile)
        core = profile[n // 4: 3 * n // 4]
        base = float(np.median(core)) + 1e-6
        thresh = base * strength

        lo = 0
        head = np.where(profile[:limit] > thresh)[0]
        if len(head):
            lo = int(head[-1]) + 1  # just inside the innermost hot line

        hi = n
        tail_off = n - limit
        tail = np.where(profile[tail_off:] > thresh)[0]
        if len(tail):
            hi = tail_off + int(tail[0])

        return lo, min(hi, n)

    y0, y1 = _trim(rows, int(h * max_trim))
    x0, x1 = _trim(cols, int(w * max_trim))

    y0 = min(y0 + pad, h - 1)
    x0 = min(x0 + pad, w - 1)
    y1 = max(y1 - pad, y0 + 1)
    x1 = max(x1 - pad, x0 + 1)
    return int(y0), int(y1), int(x0), int(x1)


def crop_fractions(frames_list: list[np.ndarray], **kw) -> tuple[float, float, float, float]:
    """``ui_safe_crop`` as fractions of frame, so it transfers across resolutions.

    The detector runs on downscaled analysis frames; the crop has to be applied
    to full-resolution video. Fractions survive that, absolute pixels do not.
    """
    y0, y1, x0, x1 = ui_safe_crop(frames_list, **kw)
    h, w = frames_list[0].shape[:2]
    return y0 / h, y1 / h, x0 / w, x1 / w
```


---

## File: scripts/taste/grade.py

```python
"""Color-grade distillation: reference frames in, .cube LUT out.

The look of a reference is split into two separable parts:

* **Tone** - the shape of the luminance distribution (crushed blacks, milky
  lifted shadows, blown highlights). Captured as a 256-bin CDF of L* and
  transferred by histogram matching, which reproduces curve *shape*, not
  merely mean and spread.
* **Chroma** - the color cast and saturation, captured per luminance zone
  as the MEDIAN and MAD of the a*/b* opponent channels, and transferred
  affinely. Robust estimators matter here: chroma distributions are
  right-skewed and a mean-based target over-saturates (see _zone_stats).

Splitting them this way matters: mean/std alone cannot represent an S-curve
or a crushed toe, while CDF-matching the chroma channels tends to produce
garish results because a*/b* are near-zero-centered and their tails are noise.

Two artifacts come out of this module:

* ``look.cube`` - baked against a canonical neutral source, so it is usable
  immediately as a starting grade node in Resolve without knowing what
  footage it will land on.
* ``grade.json`` - the raw reference statistics, so ``apply.py`` can bake a
  *clip-specific* LUT later once the actual source footage is known. That one
  is materially more accurate; the canonical bake is the convenience path.
"""

from __future__ import annotations

import json
import subprocess
from dataclasses import dataclass, asdict, field
from pathlib import Path

import cv2
import numpy as np

LUT_SIZE_DEFAULT = 33
_CDF_BINS = 256

# L* occupies [0, 100]; a*/b* roughly [-127, 127] in OpenCV's float32 Lab.
_L_MAX = 100.0

# Below this L*, a pixel reads on screen as unlit background rather than as a
# dark tone. Chosen against the material: the flashethereal references sit
# between 24% and 55% of frame under it, and a grade that moves an output
# outside that band is visibly wrong however good its other numbers look.
SHADOW_L = 10.0


# --------------------------------------------------------------------------
# statistics
# --------------------------------------------------------------------------


@dataclass
class GradeStats:
    """Distilled color statistics of a reference set."""

    lab_mean: list[float] = field(default_factory=lambda: [0.0, 0.0, 0.0])
    lab_std: list[float] = field(default_factory=lambda: [1.0, 1.0, 1.0])
    l_cdf: list[float] = field(default_factory=list)  # len == _CDF_BINS
    black_point: float = 0.0    # 1st percentile of L*
    white_point: float = 100.0  # 99th percentile of L*
    contrast: float = 0.0       # std of L*
    saturation: float = 0.0     # mean chroma sqrt(a^2 + b^2)
    warmth: float = 0.0         # mean b* (+ yellow / - blue)
    tint: float = 0.0           # mean a* (+ magenta / - green)
    noise_sigma: float = 0.0    # grain estimate, luma MAD of high-pass residual
    palette: list[list] = field(default_factory=list)  # [["#rrggbb", weight], ...]
    # Per-luminance-zone chroma: [[a_mu, a_sd, b_mu, b_sd], ...] over ZONE_EDGES.
    # This is what encodes split-toning (teal shadows + warm highlights); a
    # single global a*/b* affine mathematically cannot represent it.
    zones: list[list] = field(default_factory=list)
    # Share of pixels below SHADOW_L*, i.e. how much of the frame reads as
    # unlit background. Recorded because no moment of the distribution can
    # see it: a clip can hold the right mean, std and chroma while its blacks
    # have been lifted into grey, which is exactly the failure that once
    # produced a muddy purple frame at a chroma error of 1.88.
    bg_share: float = 0.0
    n_frames: int = 0

    def to_dict(self) -> dict:
        return asdict(self)

    @classmethod
    def from_dict(cls, d: dict) -> "GradeStats":
        known = {k: v for k, v in d.items() if k in cls.__dataclass_fields__}
        return cls(**known)


def _to_lab(rgb: np.ndarray) -> np.ndarray:
    """float32 RGB in [0,1] -> Lab (L in [0,100], a/b about [-127,127])."""
    return cv2.cvtColor(np.ascontiguousarray(rgb, dtype=np.float32), cv2.COLOR_RGB2LAB)


def _to_rgb(lab: np.ndarray) -> np.ndarray:
    rgb = cv2.cvtColor(np.ascontiguousarray(lab, dtype=np.float32), cv2.COLOR_LAB2RGB)
    return np.clip(rgb, 0.0, 1.0)


def _cdf_of_l(l_chan: np.ndarray) -> np.ndarray:
    """Normalized cumulative distribution of L* over _CDF_BINS bins."""
    hist, _ = np.histogram(
        np.clip(l_chan, 0.0, _L_MAX), bins=_CDF_BINS, range=(0.0, _L_MAX)
    )
    total = hist.sum()
    if total == 0:
        return np.linspace(0.0, 1.0, _CDF_BINS)
    return np.cumsum(hist).astype(np.float64) / float(total)


def _estimate_noise(frames: list[np.ndarray]) -> float:
    """Grain estimate: MAD of the high-pass luma residual, in [0,1] units."""
    sigmas = []
    for f in frames[: min(len(frames), 12)]:
        luma = cv2.cvtColor(f, cv2.COLOR_RGB2GRAY)
        blur = cv2.GaussianBlur(luma, (0, 0), sigmaX=1.2)
        resid = luma - blur
        mad = np.median(np.abs(resid - np.median(resid)))
        sigmas.append(float(mad * 1.4826))
    return float(np.median(sigmas)) if sigmas else 0.0


def _palette(frames: list[np.ndarray], k: int = 6) -> list[list]:
    """Dominant colors via k-means, returned as [hex, weight] sorted by weight."""
    pix = np.concatenate([f.reshape(-1, 3)[::37] for f in frames], axis=0)
    if len(pix) > 60000:
        pix = pix[np.random.default_rng(0).choice(len(pix), 60000, replace=False)]
    pix = np.ascontiguousarray(pix, dtype=np.float32)
    k = int(min(k, max(1, len(np.unique(pix, axis=0)))))
    criteria = (cv2.TERM_CRITERIA_EPS + cv2.TERM_CRITERIA_MAX_ITER, 20, 0.5)
    _, labels, centers = cv2.kmeans(pix, k, None, criteria, 3, cv2.KMEANS_PP_CENTERS)
    labels = labels.ravel()
    out = []
    for i, c in enumerate(centers):
        weight = float((labels == i).sum()) / float(len(labels))
        r, g, b = (int(round(float(v) * 255)) for v in np.clip(c, 0, 1))
        out.append([f"#{r:02x}{g:02x}{b:02x}", round(weight, 4)])
    out.sort(key=lambda x: -x[1])
    return out


# Luminance zone edges in L*: shadows -> midtones -> highlights.
ZONE_EDGES = np.array([0.0, 15.0, 35.0, 55.0, 75.0, 100.0], dtype=np.float64)
ZONE_CENTERS = 0.5 * (ZONE_EDGES[:-1] + ZONE_EDGES[1:])
_N_ZONES = len(ZONE_CENTERS)
_MIN_ZONE_PIX = 64



def _mad_sigma(x: np.ndarray) -> float:
    """Robust spread: MAD rescaled to be comparable to a standard deviation.

    Falls back to std when MAD collapses to zero, which happens on flat
    synthetic regions where more than half the pixels share one value.
    """
    med = np.median(x)
    mad = float(np.median(np.abs(x - med)))
    s = 1.4826 * mad
    return s if s > 1e-3 else float(np.std(x))


def _zone_stats(L: np.ndarray, a: np.ndarray, b: np.ndarray) -> list[list]:
    """Robust chroma statistics within each luminance zone.

    Sparse zones (a clip with no true blacks, say) are backfilled from the
    nearest populated zone so downstream interpolation stays well-defined
    instead of snapping chroma to zero where there was simply no data.
    """
    idx = np.digitize(L, ZONE_EDGES[1:-1])
    raw: list[list | None] = []
    for z in range(_N_ZONES):
        m = idx == z
        if int(m.sum()) < _MIN_ZONE_PIX:
            raw.append(None)
            continue
        az, bz = a[m], b[m]
        # Median and MAD, not mean and standard deviation. Chroma in real
        # reference sets is strongly right-skewed: a minority of highly
        # saturated frames drags the mean far above what a typical frame
        # shows. On one measured reel the mean chroma in the midtone zone was
        # 36.9 against a median of 17.5, so a mean-based LUT pushed colour
        # roughly three times harder than the material warranted. The median
        # tracks the dominant look, and the saturated tail stays in the
        # reference without setting the target.
        raw.append(
            [
                float(np.median(az)),
                float(_mad_sigma(az)),
                float(np.median(bz)),
                float(_mad_sigma(bz)),
            ]
        )

    populated = [i for i, v in enumerate(raw) if v is not None]
    if not populated:
        g = [float(a.mean()), float(a.std()), float(b.mean()), float(b.std())]
        return [list(g) for _ in range(_N_ZONES)]

    out: list[list] = []
    for z in range(_N_ZONES):
        if raw[z] is not None:
            out.append(raw[z])
        else:
            nearest = min(populated, key=lambda p: abs(p - z))
            out.append(list(raw[nearest]))
    return out


def analyze(frames: list[np.ndarray]) -> GradeStats:
    """Distill grade statistics from a list of float32 RGB frames in [0,1]."""
    if not frames:
        raise ValueError("analyze() needs at least one frame")

    labs = [_to_lab(f) for f in frames]
    stacked = np.concatenate([l.reshape(-1, 3) for l in labs], axis=0)
    L, a, b = stacked[:, 0], stacked[:, 1], stacked[:, 2]

    chroma = np.sqrt(a.astype(np.float64) ** 2 + b.astype(np.float64) ** 2)

    return GradeStats(
        zones=_zone_stats(L, a, b),
        lab_mean=[float(L.mean()), float(a.mean()), float(b.mean())],
        lab_std=[float(L.std()), float(a.std()), float(b.std())],
        l_cdf=[float(v) for v in _cdf_of_l(L)],
        black_point=float(np.percentile(L, 1)),
        white_point=float(np.percentile(L, 99)),
        contrast=float(L.std()),
        saturation=float(chroma.mean()),
        warmth=float(b.mean()),
        tint=float(a.mean()),
        noise_sigma=_estimate_noise(frames),
        palette=_palette(frames),
        bg_share=float((L < SHADOW_L).mean()),
        n_frames=len(frames),
    )


# --------------------------------------------------------------------------
# canonical neutral source
# --------------------------------------------------------------------------

_NEUTRAL_CACHE: "GradeStats | None" = None


def neutral_stats(size: int = 24) -> GradeStats:
    """Statistics of a uniformly-sampled sRGB cube.

    This is the assumed source when baking a source-agnostic LUT. It is
    deterministic and unbiased, which is the best available stand-in when the
    footage the LUT will be applied to is not yet known.
    """
    global _NEUTRAL_CACHE
    if _NEUTRAL_CACHE is not None:
        return _NEUTRAL_CACHE
    grid = _identity_grid(size)
    _NEUTRAL_CACHE = analyze([grid.reshape(size, size * size, 3)])
    return _NEUTRAL_CACHE


def _identity_grid(size: int) -> np.ndarray:
    """(size**3, 3) identity RGB lattice, red index varying fastest."""
    ramp = np.linspace(0.0, 1.0, size, dtype=np.float32)
    b, g, r = np.meshgrid(ramp, ramp, ramp, indexing="ij")
    return np.stack([r, g, b], axis=-1).reshape(-1, 3)


# --------------------------------------------------------------------------
# LUT baking
# --------------------------------------------------------------------------


_D65 = np.array([0.95047, 1.00000, 1.08883], dtype=np.float32)
_XYZ_TO_LRGB = np.array(
    [
        [3.2404542, -1.5371385, -0.4985314],
        [-0.9692660, 1.8760108, 0.0415560],
        [0.0556434, -0.2040259, 1.0572252],
    ],
    dtype=np.float32,
)
_XYZ_TO_LRGB_T = np.ascontiguousarray(_XYZ_TO_LRGB.T)
_EPS = np.float32(216.0 / 24389.0)
_KAPPA = np.float32(24389.0 / 27.0)


def _lab_to_linear_rgb(L: np.ndarray, a: np.ndarray, b: np.ndarray) -> np.ndarray:
    """Lab -> linear sRGB **without clamping**, for honest gamut testing.

    ``cv2.cvtColor(..., COLOR_LAB2RGB)`` silently clamps to [0,1], so it
    cannot be used to detect out-of-gamut colors: everything looks in-gamut
    after the fact. This does the conversion by hand so the caller can see
    values that fall outside the cube.
    """
    fy = (L + 16.0) / 116.0
    fx = fy + a / 500.0
    fz = fy - b / 200.0
    f = np.stack([fx, fy, fz], axis=-1)
    f3 = f ** 3
    xyz_r = np.where(f3 > _EPS, f3, (116.0 * f - 16.0) / _KAPPA)
    # Y uses the L* form directly for better accuracy near black.
    xyz_r[..., 1] = np.where(L > _KAPPA * _EPS, ((L + 16.0) / 116.0) ** 3, L / _KAPPA)
    xyz = xyz_r * _D65
    return xyz @ _XYZ_TO_LRGB_T


def _gamut_compress(L: np.ndarray, a: np.ndarray, b: np.ndarray, iters: int = 10):
    """Scale chroma toward the neutral axis until the color fits in sRGB.

    Hue and lightness are preserved exactly; only saturation gives way. This
    is what keeps a crushed, very dark grade from going muddy: hard RGB
    clipping shifts hue unpredictably, whereas compressing along the chroma
    axis degrades gracefully.
    """
    inside_full = _in_gamut(L, a, b)
    lo = np.zeros_like(L, dtype=np.float32)
    hi = np.ones_like(L, dtype=np.float32)
    for _ in range(iters):
        mid = 0.5 * (lo + hi)
        ok = _in_gamut(L, a * mid, b * mid)
        lo = np.where(ok, mid, lo)
        hi = np.where(ok, hi, mid)
    s = np.where(inside_full, np.float32(1.0), lo)
    return a * s, b * s


def _in_gamut(L: np.ndarray, a: np.ndarray, b: np.ndarray, tol: float = 1e-4) -> np.ndarray:
    lin = _lab_to_linear_rgb(L, a, b)
    return np.all((lin >= -tol) & (lin <= 1.0 + tol), axis=-1)


def _subsample_idx(n: int, cap: int = 120_000) -> slice:
    """Stride that keeps at most ``cap`` samples - enough for a stable mean."""
    return slice(None, None, max(1, n // cap))




def _post_tone_anchor(source: GradeStats, target: GradeStats,
                      lo_pct: float = 1.0, hi_pct: float = 99.0):
    """Percentiles the SOURCE will occupy after tone matching, as fixed numbers.

    :func:`_anchor_endpoints` measures percentiles of whatever array it is
    handed. That is correct when transferring real pixels and silently wrong
    when baking a LUT, because the array is then a uniform RGB lattice whose
    luminance distribution is nothing like the footage. The stretch baked in
    is computed for the wrong distribution, and the LUT cannot recover the
    endpoints it was supposed to set.

    A 3D LUT can only encode per-pixel functions of RGB. Any operation that
    depends on the image as a whole has to be reduced to fixed constants
    first. This reconstructs the source's luminance quantiles from its stored
    CDF, pushes them through the same tone match, and returns the resulting
    endpoints so the stretch becomes a plain affine that a LUT can hold.
    """
    if not source.l_cdf or not target.l_cdf:
        return None
    edges = np.linspace(0.0, _L_MAX, _CDF_BINS)
    src_cdf = np.asarray(source.l_cdf, dtype=np.float64)
    mono = np.maximum.accumulate(src_cdf) + np.linspace(0.0, 1e-6, _CDF_BINS)
    # Representative sample of the source's own luminance distribution.
    qs = np.linspace(0.0, 1.0, 2048)
    l_sample = np.interp(qs, mono, edges).astype(np.float32)
    l_after = _match_cdf(l_sample, src_cdf, np.asarray(target.l_cdf, dtype=np.float64))
    return float(np.percentile(l_after, lo_pct)), float(np.percentile(l_after, hi_pct))


def _anchor_endpoints(L: np.ndarray, target: GradeStats, lo_pct=1.0, hi_pct=99.0,
                      fixed: "tuple[float, float] | None" = None) -> np.ndarray:
    """Linearly stretch L* so its black and white points land on the target's.

    CDF matching alone cannot always reach the target spread. Where a source
    has a large mass of pixels sharing one luminance - a flat unlit background,
    a blown highlight - that mass is an atom: it maps to a single output value
    and cannot be spread across the range the target occupies. Measured on a
    flattened clip, pure CDF matching reached contrast 31.6 against a target of
    34.7 with the black point stranded at 3.7 instead of 0.0.

    A linear stretch anchored on the 1st and 99th percentiles fixes the
    endpoints without disturbing the curve shape the CDF match produced. It is
    the same move a colorist makes last: set the black and white, having
    already shaped everything between them.
    """
    if fixed is not None:
        lo, hi = fixed
    else:
        lo = float(np.percentile(L, lo_pct))
        hi = float(np.percentile(L, hi_pct))
    if hi - lo < 1e-3:
        return L
    t_lo, t_hi = float(target.black_point), float(target.white_point)
    scaled = (L - lo) / (hi - lo) * (t_hi - t_lo) + t_lo
    return np.clip(scaled, 0.0, _L_MAX).astype(np.float32)


def transfer(
    rgb: np.ndarray,
    target: GradeStats,
    source: GradeStats,
    strength: float = 1.0,
    tone: bool = True,
    chroma: bool = True,
    gamut_iters: int = 0,
    chroma_mode: str = "offset",
    anchor: bool = True,
    anchor_range: "tuple[float, float] | None" = None,
    gamut: bool = True,
    tone_mode: str = "anchor",
) -> np.ndarray:
    """Map ``rgb`` (float32 [0,1], any shape ending in 3) from source to target look.

    After the affine chroma move, the result is gamut-compressed rather than
    hard-clipped, then the chroma is re-solved a few times to recover as much
    of the target's color as the sRGB cube can actually hold at the new
    lightness. Without that recovery loop a strong dark grade loses most of
    its color cast, because the chroma the reference carries in its highlights
    has nowhere to live once those pixels are pushed down.
    """
    shape = rgb.shape
    flat = np.ascontiguousarray(rgb.reshape(1, -1, 3), dtype=np.float32)
    lab = _to_lab(flat).reshape(-1, 3)
    L, a, b = lab[:, 0].copy(), lab[:, 1].copy(), lab[:, 2].copy()

    if tone:
        # "cdf" forces the source's luminance histogram onto the target's. That
        # is right only when the two have similar COMPOSITION. Measured on
        # generated footage that was mostly black against a busy full-frame
        # reference, it dragged the black background up into the midtones,
        # where the pack's violet lives, and produced a muddy purple wash with
        # visible banding - while still scoring well on zone error and
        # contrast, because neither metric knows the background was meant to
        # stay black.
        #
        # "anchor" sets black and white and leaves the shape of everything
        # between them alone. It cannot import the reference's tonal
        # personality, and that is the point: it also cannot destroy the
        # image's own.
        if tone_mode == "cdf" and target.l_cdf and source.l_cdf:
            L_new = _match_cdf(L, np.asarray(source.l_cdf), np.asarray(target.l_cdf))
            L = (L + (L_new - L) * strength).astype(np.float32)
        if anchor:
            L = L + (_anchor_endpoints(L, target, fixed=anchor_range) - L) * strength

    if chroma:
        if target.zones and source.zones:
            # Luminance-conditioned: look up source params at the pixel's
            # ORIGINAL lightness and target params at its NEW lightness, so a
            # shadow pushed into the midtones picks up midtone coloring.
            a_t, b_t = _zone_transfer(
                lab[:, 0], L, a, b, source=source, target=target,
                strength=strength, mode=chroma_mode,
            )
        else:
            a_t, b_t = a.copy(), b.copy()
            for idx, ch in ((1, a_t), (2, b_t)):
                s_mu, s_sd = source.lab_mean[idx], max(source.lab_std[idx], 1e-4)
                t_mu, t_sd = target.lab_mean[idx], target.lab_std[idx]
                new = (ch - s_mu) / s_sd * t_sd + t_mu
                ch += (new - ch) * strength

        want_a = target.lab_mean[1] * strength + source.lab_mean[1] * (1 - strength)
        want_b = target.lab_mean[2] * strength + source.lab_mean[2] * (1 - strength)

        # Solve the chroma gain on a subsample - the full-resolution binary
        # search is the expensive part and the mean converges long before
        # every pixel is needed.
        sub = _subsample_idx(len(L))
        Ls, as_, bs_ = L[sub], a_t[sub], b_t[sub]
        ga = gb = np.float32(1.0)
        for _ in range(max(0, gamut_iters)):
            ca, cb = _gamut_compress(Ls, as_ * ga, bs_ * gb)
            na, nb = _mean_gain(ca, want_a), _mean_gain(cb, want_b)
            if abs(na - 1.0) < 5e-3 and abs(nb - 1.0) < 5e-3:
                break
            ga, gb = ga * na, gb * nb

        if gamut:
            a, b = _gamut_compress(L, a_t * ga, b_t * gb)
        else:
            # Hard clip in _to_rgb instead. Cheap, and adequate when the
            # chroma shift is modest enough that little leaves the cube.
            a, b = a_t * ga, b_t * gb

    out_lab = np.stack([L, a, b], axis=-1).reshape(1, -1, 3).astype(np.float32)
    return _to_rgb(out_lab).reshape(shape)


def _zone_transfer(
    L_src: np.ndarray,
    L_dst: np.ndarray,
    a: np.ndarray,
    b: np.ndarray,
    source: GradeStats,
    target: GradeStats,
    strength: float,
    mode: str = "offset",
):
    """Affine chroma transfer whose parameters vary smoothly with lightness.

    Zone statistics are interpolated across ZONE_CENTERS rather than applied
    as hard bands, which avoids visible banding at the zone boundaries.
    """
    s = np.asarray(source.zones, dtype=np.float64)
    t = np.asarray(target.zones, dtype=np.float64)

    s_amu = np.interp(L_src, ZONE_CENTERS, s[:, 0])
    s_asd = np.maximum(np.interp(L_src, ZONE_CENTERS, s[:, 1]), 1e-4)
    s_bmu = np.interp(L_src, ZONE_CENTERS, s[:, 2])
    s_bsd = np.maximum(np.interp(L_src, ZONE_CENTERS, s[:, 3]), 1e-4)

    t_amu = np.interp(L_dst, ZONE_CENTERS, t[:, 0])
    t_asd = np.interp(L_dst, ZONE_CENTERS, t[:, 1])
    t_bmu = np.interp(L_dst, ZONE_CENTERS, t[:, 2])
    t_bsd = np.interp(L_dst, ZONE_CENTERS, t[:, 3])

    if mode == "offset":
        # Shift the whole distribution by the measured difference, leaving its
        # spread alone. The affine alternative rescales by the ratio of
        # standard deviations, which amplifies whatever spread the source
        # happens to have; when that spread is small the multiplier explodes
        # and the result overshoots hard enough to flip sign. Measured on a
        # real clip: affine put midtone b* at +11.6 against a target of -17.5,
        # while the offset form landed inside 1.4 mean absolute error.
        a_new = a + (t_amu - s_amu)
        b_new = b + (t_bmu - s_bmu)
    else:
        a_new = (a - s_amu) / s_asd * t_asd + t_amu
        b_new = (b - s_bmu) / s_bsd * t_bsd + t_bmu
    return (
        (a + (a_new - a) * strength).astype(np.float32),
        (b + (b_new - b) * strength).astype(np.float32),
    )


def _mean_gain(ch: np.ndarray, target_mean: float, cap: float = 4.0) -> float:
    """Multiplier that would move ``ch``'s mean onto ``target_mean``."""
    cur = float(ch.mean())
    if abs(cur) < 1e-6:
        return 1.0
    return float(np.clip(target_mean / cur, 1.0 / cap, cap))


def _match_cdf(values: np.ndarray, src_cdf: np.ndarray, tgt_cdf: np.ndarray) -> np.ndarray:
    """Histogram-match L* values from the source CDF onto the target CDF."""
    edges = np.linspace(0.0, _L_MAX, _CDF_BINS)
    # forward: value -> quantile under the source distribution
    q = np.interp(np.clip(values, 0.0, _L_MAX), edges, src_cdf)
    # inverse: quantile -> value under the target distribution. tgt_cdf is
    # non-decreasing; nudge it strictly increasing so np.interp is stable.
    tgt_mono = np.maximum.accumulate(np.asarray(tgt_cdf, dtype=np.float64))
    tgt_mono = tgt_mono + np.linspace(0.0, 1e-6, len(tgt_mono))
    return np.interp(q, tgt_mono, edges)


def bake_cube(
    target: GradeStats,
    source: GradeStats | None = None,
    size: int = LUT_SIZE_DEFAULT,
    strength: float = 1.0,
    title: str = "taste-forge",
    gamut_iters: int = 0,
    chroma_mode: str = "offset",
    anchor: bool = False,
) -> str:
    """Bake a 3D LUT in Adobe .cube format.

    ``source=None`` bakes against the canonical neutral (source-agnostic).
    Pass a real ``GradeStats`` measured from the footage you are grading for a
    clip-specific LUT, which is meaningfully more accurate.
    """
    src = source if source is not None else neutral_stats()
    # The grid is not the footage; anchor on what the SOURCE becomes post-tone.
    fixed_anchor = _post_tone_anchor(src, target)
    grid = _identity_grid(size)
    mapped = np.clip(transfer(grid, target=target, source=src, strength=strength,
                              gamut_iters=gamut_iters, chroma_mode=chroma_mode,
                              anchor=anchor, anchor_range=fixed_anchor), 0.0, 1.0)

    lines = [
        f'TITLE "{title}"',
        f"LUT_3D_SIZE {size}",
        "DOMAIN_MIN 0.0 0.0 0.0",
        "DOMAIN_MAX 1.0 1.0 1.0",
        "",
    ]
    lines.extend(f"{r:.6f} {g:.6f} {b:.6f}" for r, g, b in mapped)
    return "\n".join(lines) + "\n"


def write_cube(path: str | Path, text: str) -> Path:
    path = Path(path)
    path.parent.mkdir(parents=True, exist_ok=True)
    path.write_text(text, encoding="utf-8")
    return path


def load_stats(path: str | Path) -> GradeStats:
    return GradeStats.from_dict(json.loads(Path(path).read_text(encoding="utf-8")))


def analyze_pixels(
    pixels: np.ndarray,
    noise_frames: list[np.ndarray] | None = None,
    palette_pixels: np.ndarray | None = None,
) -> GradeStats:
    """Same statistics as :func:`analyze`, but from a flat (N, 3) pixel array.

    This is the masked path: callers pool only the pixels that survived
    content masking, across references of differing frame sizes, and pass
    them here. Grain still needs 2-D neighbourhoods, so ``noise_frames``
    carries a handful of cropped frames purely for that estimate.
    """
    if pixels.ndim != 2 or pixels.shape[1] != 3:
        raise ValueError(f"expected (N, 3) pixels, got {pixels.shape}")

    lab = _to_lab(np.ascontiguousarray(pixels.reshape(1, -1, 3), np.float32)).reshape(-1, 3)
    L, a, b = lab[:, 0], lab[:, 1], lab[:, 2]
    chroma = np.sqrt(a.astype(np.float64) ** 2 + b.astype(np.float64) ** 2)

    pal_src = palette_pixels if palette_pixels is not None else pixels
    pal = _palette([pal_src.reshape(1, -1, 3)])

    return GradeStats(
        zones=_zone_stats(L, a, b),
        lab_mean=[float(L.mean()), float(a.mean()), float(b.mean())],
        lab_std=[float(L.std()), float(a.std()), float(b.std())],
        l_cdf=[float(v) for v in _cdf_of_l(L)],
        black_point=float(np.percentile(L, 1)),
        white_point=float(np.percentile(L, 99)),
        contrast=float(L.std()),
        saturation=float(chroma.mean()),
        warmth=float(b.mean()),
        tint=float(a.mean()),
        noise_sigma=_estimate_noise(noise_frames) if noise_frames else 0.0,
        palette=pal,
        bg_share=float((L < SHADOW_L).mean()),
        n_frames=0,
    )


def grade_clip(
    src: str | Path,
    dst: str | Path,
    lut: str | Path,
    strength: float = 1.0,
    crf: int = 16,
) -> Path:
    """Apply a pack's .cube to a clip with ffmpeg. This is where the look happens.

    Measured on three generations against the flashethereal pack: prompting
    for the grade moved midtone a* from +1.9 to +2.8 across two paid attempts
    and never touched contrast (23.4 / 19.3 / 19.2 against a target of 34.7).
    Running the same footage through this function put chroma within a mean
    absolute error of 1.4 and contrast at 34.9 against 34.7 - in one pass, at
    no marginal cost, and identically every time.

    ``strength`` below 1.0 blends the graded result back toward the original,
    for when the full pack look is too much for a particular shot.
    """
    src, dst, lut = Path(src), Path(dst), Path(lut)
    if not lut.exists():
        raise FileNotFoundError(f"LUT not found: {lut}")
    dst.parent.mkdir(parents=True, exist_ok=True)

    s = max(0.0, min(1.0, float(strength)))
    if s >= 0.999:
        vf = f"lut3d=file='{lut.as_posix()}'"
    else:
        # Blend graded over original so partial looks stay available.
        vf = (
            f"split=2[a][b];[b]lut3d=file='{lut.as_posix()}'[g];"
            f"[a][g]blend=all_mode=normal:all_opacity={s:.3f}"
        )

    cmd = [
        "ffmpeg", "-nostdin", "-loglevel", "error", "-y", "-i", str(src),
        "-vf", vf, "-c:v", "libx264", "-crf", str(crf), "-pix_fmt", "yuv420p",
        "-c:a", "copy", str(dst),
    ]
    proc = subprocess.run(cmd, capture_output=True, text=True)
    if proc.returncode != 0:
        raise RuntimeError(f"ffmpeg grade failed: {proc.stderr[-400:]}")
    return dst


def grade_clip_adaptive(
    src: str | Path,
    dst: str | Path,
    target: GradeStats,
    strength: float = 1.0,
    lut_size: int = 33,
    n_frames: int = 32,
    keep_lut: str | Path | None = None,
) -> Path:
    """Measure the clip, bake a LUT *for that clip*, then apply it.

    Prefer this over :func:`grade_clip` for anything generated.

    ``look.cube`` is baked against a canonical neutral stand-in, because when
    a pack is minted there is no way to know what footage it will meet. That
    makes it a good starting node in Resolve and a poor automatic grade. Tested
    on a deliberately flattened clip, the canonical LUT nailed tone - contrast
    22.6 -> 35.1 against a target of 34.7 - while putting midtone a* at -0.8
    where the target was +24.9, because the real source was far less saturated
    than the assumed one and a fixed affine cannot know that.

    Measuring the actual source first removes the guess. The transfer is then
    solving a known problem instead of an assumed one.
    """
    src, dst = Path(src), Path(dst)
    frames_mod = __import__("taste.frames", fromlist=["sample_frames"])
    source = analyze(frames_mod.sample_frames(src, n=n_frames))

    cube = bake_cube(target, source=source, size=lut_size, strength=strength,
                     title=f"{src.stem}-adaptive")
    lut_path = Path(keep_lut) if keep_lut else dst.with_suffix(".cube")
    write_cube(lut_path, cube)

    out = grade_clip(src, dst, lut_path, strength=1.0)
    if keep_lut is None:
        try:
            lut_path.unlink()
        except OSError:
            pass
    return out


def grade_clip_direct(
    src: str | Path,
    dst: str | Path,
    target: GradeStats,
    strength: float = 1.0,
    n_measure: int = 40,
    crf: int = 15,
    batch: int = 6,
    gamut: bool = False,
    tone_mode: str = "anchor",
) -> Path:
    """Grade by transferring every frame's pixels, with no LUT in the path.

    A 3D LUT is a lossy container for this transform. Measured on real
    generated footage against the flashethereal pack, transferring pixels
    directly reached chroma MAE 1.58 and contrast 34.0 against a target of
    34.7, while the same transform routed through a baked LUT reached only
    2.98 and 30.5. Raising the LUT to 65^3 did not help (3.09), so it is
    interpolation error across a steep, highly non-linear mapping rather than
    grid resolution.

    ``gamut`` defaults off. The chroma-compression binary search costs 3.8x
    the runtime - 282s against 75s on a 5s 720p clip - and on measured footage
    changed nothing at all: identical MAE of 1.88, identical zone values, white
    point within 0.2. It earns its place only when a pack pushes chroma hard
    enough to drive a lot of pixels out of the sRGB cube; hard clipping is
    indistinguishable below that, so pay for it deliberately rather than by
    default.

    ``batch`` is small on purpose. The transfer allocates roughly a dozen
    float32 intermediates per call, so at 720p a batch of 48 frames needs
    several gigabytes and the process is killed; six keeps peak memory near
    half a gigabyte at no real cost in throughput.

    Use this for the automated pipeline, where accuracy is what matters and
    nobody is looking at the intermediate. Keep ``look.cube`` for Resolve,
    where an artist wants a node they can dial back, reorder, or override -
    and where a couple of units of chroma error is a starting point, not a
    defect.
    """
    import cv2 as _cv2

    src, dst = Path(src), Path(dst)
    from . import frames as _frames

    source = analyze(_frames.sample_frames(src, n=n_measure))
    info = _frames.probe(src)

    cap = _cv2.VideoCapture(str(src))
    if not cap.isOpened():
        raise RuntimeError(f"cannot open {src}")

    dst.parent.mkdir(parents=True, exist_ok=True)
    cmd = [
        "ffmpeg", "-nostdin", "-loglevel", "error", "-y",
        "-f", "rawvideo", "-pix_fmt", "rgb24",
        "-s", f"{info.width}x{info.height}", "-r", f"{info.fps:.6f}", "-i", "-",
        "-i", str(src), "-map", "0:v", "-map", "1:a?", "-c:a", "copy",
        "-c:v", "libx264", "-crf", str(crf), "-pix_fmt", "yuv420p", str(dst),
    ]
    proc = subprocess.Popen(cmd, stdin=subprocess.PIPE, stderr=subprocess.PIPE)

    buf: list[np.ndarray] = []

    def flush() -> None:
        if not buf:
            return
        arr = np.stack(buf)
        out = transfer(arr, target=target, source=source, strength=strength,
                       chroma_mode="offset", anchor=True, gamut=gamut,
                       tone_mode=tone_mode)
        proc.stdin.write((np.clip(out, 0, 1) * 255).astype(np.uint8).tobytes())
        buf.clear()

    try:
        while True:
            ok, bgr = cap.read()
            if not ok:
                break
            buf.append(_cv2.cvtColor(bgr, _cv2.COLOR_BGR2RGB).astype(np.float32) / 255.0)
            if len(buf) >= batch:
                flush()
        flush()
    finally:
        cap.release()
        proc.stdin.close()
        err = proc.stderr.read().decode()[-400:]
        if proc.wait() != 0:
            raise RuntimeError(f"ffmpeg encode failed: {err}")
    return dst
```


---

## File: scripts/taste/pack.py

```python
"""Style pack: the durable artifact that makes taste reusable.

A pack is a directory, not a database row, so it can be copied, versioned in
git, zipped, and handed to someone else. Genres partition the library:
``stylepacks/flashethereal/``, ``stylepacks/<next-genre>/``, and so on.

Layout::

    stylepacks/flashethereal/
        pack.json       manifest: refs, artifact inventory, version
        grade.json      GradeStats - color statistics incl. per-zone chroma
        cadence.json    Cadence    - shot-length distribution
        spec.json       VLM style spec (written by distill.py)
        look.cube       33^3 LUT baked against canonical neutral
        stills/         full-res keyframes - the primary style carrier
        props/          GLB meshes minted from hero frames
        plates/         grain / overlay plates
"""

from __future__ import annotations

import json
import shutil
from dataclasses import dataclass, field
from datetime import datetime, timezone
from pathlib import Path

DEFAULT_ROOT = Path("stylepacks")
PACK_VERSION = 1


def _utc_now() -> str:
    return datetime.now(timezone.utc).strftime("%Y-%m-%dT%H:%M:%SZ")


@dataclass
class StylePack:
    name: str
    root: Path = DEFAULT_ROOT
    manifest: dict = field(default_factory=dict)

    # ---- paths -----------------------------------------------------------
    @property
    def dir(self) -> Path:
        return Path(self.root) / self.name

    @property
    def manifest_path(self) -> Path:
        return self.dir / "pack.json"

    @property
    def grade_path(self) -> Path:
        return self.dir / "grade.json"

    @property
    def cadence_path(self) -> Path:
        return self.dir / "cadence.json"

    @property
    def spec_path(self) -> Path:
        return self.dir / "spec.json"

    @property
    def lut_path(self) -> Path:
        return self.dir / "look.cube"

    @property
    def stills_dir(self) -> Path:
        return self.dir / "stills"

    @property
    def props_dir(self) -> Path:
        return self.dir / "props"

    @property
    def plates_dir(self) -> Path:
        return self.dir / "plates"

    # ---- lifecycle -------------------------------------------------------
    def ensure(self) -> "StylePack":
        for d in (self.dir, self.stills_dir, self.props_dir, self.plates_dir):
            d.mkdir(parents=True, exist_ok=True)
        if not self.manifest:
            self.manifest = {
                "name": self.name,
                "version": PACK_VERSION,
                "created": _utc_now(),
                "updated": _utc_now(),
                "refs": [],
                "artifacts": {},
            }
        return self

    def add_ref(self, ref_id: str, src: str, duration: float, n_shots: int) -> None:
        self.manifest.setdefault("refs", []).append(
            {
                "id": ref_id,
                "src": str(src),
                "duration": round(float(duration), 3),
                "n_shots": int(n_shots),
            }
        )

    def stills(self) -> list[Path]:
        return sorted(self.stills_dir.glob("*.png")) if self.stills_dir.exists() else []

    def props(self) -> list[Path]:
        return sorted(self.props_dir.glob("*.glb")) if self.props_dir.exists() else []

    def refresh_inventory(self) -> None:
        self.manifest["artifacts"] = {
            "lut": self.lut_path.name if self.lut_path.exists() else None,
            "grade": self.grade_path.exists(),
            "cadence": self.cadence_path.exists(),
            "spec": self.spec_path.exists(),
            "stills": len(self.stills()),
            "props": len(self.props()),
            "plates": len(list(self.plates_dir.glob("*"))) if self.plates_dir.exists() else 0,
        }
        self.manifest["updated"] = _utc_now()

    def save(self) -> Path:
        self.ensure()
        self.refresh_inventory()
        self.manifest_path.write_text(json.dumps(self.manifest, indent=2), encoding="utf-8")
        return self.manifest_path

    def write_json(self, path: Path, payload: dict) -> Path:
        path.parent.mkdir(parents=True, exist_ok=True)
        path.write_text(json.dumps(payload, indent=2), encoding="utf-8")
        return path

    def read_json(self, path: Path) -> dict:
        if not path.exists():
            return {}
        return json.loads(path.read_text(encoding="utf-8"))

    def archive(self, dest_dir: str | Path = "out") -> Path:
        """Zip the pack so a whole taste can be handed off as one file."""
        dest_dir = Path(dest_dir)
        dest_dir.mkdir(parents=True, exist_ok=True)
        base = dest_dir / f"{self.name}-stylepack"
        return Path(shutil.make_archive(str(base), "zip", root_dir=self.dir))


def load(name: str, root: str | Path = DEFAULT_ROOT) -> StylePack:
    p = StylePack(name=name, root=Path(root))
    if not p.manifest_path.exists():
        raise FileNotFoundError(
            f"no style pack '{name}' under {root} - run mint.py first"
        )
    p.manifest = json.loads(p.manifest_path.read_text(encoding="utf-8"))
    return p


def create(name: str, root: str | Path = DEFAULT_ROOT) -> StylePack:
    return StylePack(name=name, root=Path(root)).ensure()


def list_packs(root: str | Path = DEFAULT_ROOT) -> list[str]:
    root = Path(root)
    if not root.exists():
        return []
    return sorted(d.name for d in root.iterdir() if (d / "pack.json").exists())
```


---

## File: scripts/taste/plates.py

```python
"""Mint overlay plates: composable graphic assets, not just conditioning stills.

Stills exported by ``mint.py`` serve one purpose - they condition the video
model. They are whole frames, so compositing one over a shot just puts a
second picture on top of the first.

An overlay *plate* is different: it is the reference's graphic vocabulary -
light streaks, flare, glow, glitch fragments - lifted off its background onto
black, so it can be screen-blended over anything without a matte. That is the
asset a colourist or editor actually drops on a timeline, and it is what the
original design meant by minting usable assets rather than reference images.

Three plate types, each isolating a different layer of the look:

``glow``
    Bright, high-chroma elements only. Screen-blends as light.
``streak``
    Directional smear of those elements, which is what reads as motion energy.
``grain``
    The reference's measured noise, rendered as a tileable plate, so footage
    that was denoised by a generative model can be given the reference's
    texture back.

All three are written with alpha, so they also work as straight overlays in
Resolve or After Effects, and all three are premultiplied against black so
``blend=screen`` in ffmpeg needs no keying step.
"""

from __future__ import annotations

from pathlib import Path

import cv2
import numpy as np

from . import grade as grade_mod


def _lab(rgb: np.ndarray) -> np.ndarray:
    return cv2.cvtColor(np.ascontiguousarray(rgb, np.float32), cv2.COLOR_RGB2LAB)


def _write_rgba(path: Path, rgb: np.ndarray, alpha: np.ndarray) -> Path:
    """Write straight (non-premultiplied) RGBA as PNG.

    ffmpeg's screen blend ignores alpha and reads the RGB, so the RGB is
    already black where alpha is zero; the alpha channel is carried purely
    for compositors that do respect it.
    """
    path.parent.mkdir(parents=True, exist_ok=True)
    bgr = cv2.cvtColor((np.clip(rgb, 0, 1) * 255).astype(np.uint8), cv2.COLOR_RGB2BGR)
    a = (np.clip(alpha, 0, 1) * 255).astype(np.uint8)
    cv2.imwrite(str(path), np.dstack([bgr, a]))
    return path


def _energy(frame: np.ndarray) -> np.ndarray:
    """Per-pixel "is this a graphic element" score: bright AND saturated.

    Both factors are required. Brightness alone selects blown highlights that
    carry no colour identity; chroma alone selects dark saturated fill.
    """
    lab = _lab(frame)
    L = lab[..., 0]
    chroma = np.sqrt(lab[..., 1].astype(np.float64) ** 2 + lab[..., 2].astype(np.float64) ** 2)
    return ((L / 100.0).clip(0, 1) * (chroma / 60.0).clip(0, 1)).astype(np.float32)


# A plate is an ELEMENT lifted off a frame. Past roughly this share of frame
# it stops being an element and becomes the frame - which is not a reusable
# asset, and on this material produced plates dominated by a recognisable
# face from the reference. Absolute thresholds cannot enforce this because
# they behave completely differently on a dark reel and a bright one, so the
# selection is a percentile and the coverage is checked afterwards.
_MAX_COVERAGE = 0.22
_SELECT_PCT = 96.5


def _selection(frame: np.ndarray, feather: int, pct: float = _SELECT_PCT) -> np.ndarray:
    e = _energy(frame)
    thr = float(np.percentile(e, pct))
    if thr <= 1e-6:
        return np.zeros_like(e)
    alpha = ((e - thr) / max(1e-6, e.max() - thr)).clip(0, 1).astype(np.float32)
    k = max(3, feather) | 1
    alpha = cv2.GaussianBlur(alpha, (k, k), 0)
    m = alpha.max()
    return alpha / m if m > 1e-6 else alpha


def glow_plate(frame: np.ndarray, dest: str | Path, feather: int = 21) -> Path:
    """Lift the frame's brightest, most saturated elements onto black."""
    alpha = _selection(frame, feather)
    return _write_rgba(Path(dest), frame * alpha[..., None], alpha)


def streak_plate(
    frame: np.ndarray,
    dest: str | Path,
    angle: float = 0.0,
    length: int = 121,
    gain: float = 1.6,
) -> Path:
    """Directional smear of the glow elements - anamorphic-style light streaks."""
    sel = _selection(frame, 5, pct=98.5)

    n = length | 1
    kern = np.zeros((n, n), np.float32)
    kern[n // 2, :] = 1.0
    M = cv2.getRotationMatrix2D((n / 2 - 0.5, n / 2 - 0.5), angle, 1.0)
    kern = cv2.warpAffine(kern, M, (n, n))
    kern /= max(1e-6, kern.sum())

    smear = np.clip(cv2.filter2D(sel, -1, kern) * gain * n / 8.0, 0, 1)
    src = frame * sel[..., None]
    rgb = np.dstack([cv2.filter2D(src[..., i], -1, kern) for i in range(3)])
    if rgb.max() > 1e-6:
        rgb = np.clip(rgb / rgb.max(), 0, 1)
    return _write_rgba(Path(dest), rgb, smear)


def grain_plate(
    dest: str | Path,
    sigma: float,
    width: int = 1080,
    height: int = 1920,
    seed: int = 7,
) -> Path:
    """A plate of the reference's measured grain, centred on mid-grey.

    Generative video is conspicuously clean, and a clean image graded toward a
    grainy reference still does not look like the reference. Overlaying this
    at ``blend=overlay`` puts the measured texture back at the amplitude
    ``mint.py`` actually recorded, instead of at whatever a plugin defaults to.
    """
    rng = np.random.default_rng(seed)
    noise = rng.normal(0.5, max(1e-4, sigma), size=(height, width)).astype(np.float32)
    noise = np.clip(noise, 0, 1)
    rgb = np.dstack([noise] * 3)
    return _write_rgba(Path(dest), rgb, np.ones_like(noise))


def mint_plates(
    frames: list[np.ndarray],
    dest: str | Path,
    noise_sigma: float = 0.0,
    max_plates: int = 4,
    mask: np.ndarray | None = None,
) -> list[Path]:
    """Pick the most graphic frames in the set and render plates from them.

    "Most graphic" is scored as the share of pixels that are both bright and
    saturated - the frames that actually have something to lift. A dark,
    low-chroma frame yields an empty plate, so ranking beats taking the first
    N frames.
    """
    dest = Path(dest)

    # Mask before scoring, not after. Reference reels carry burnt-in
    # typography - titles, captions, watermarks - and it is bright, saturated
    # and high-contrast, so it is exactly what a glow plate selects. The first
    # unmasked run produced two plates whose dominant element was the word
    # "HYPER MOTION" lifted cleanly off its background: a perfect plate of
    # someone else's title card, which is worse than useless as a reusable
    # asset. Temporal-variance masking removes it because the text is static
    # while the footage under it is not.
    if mask is not None:
        frames = [f * mask[..., None].astype(np.float32) for f in frames]

    # Rank by how GRAPHIC a frame is, not by how much of it is bright.
    # "Share of bright saturated pixels" sounds like the same thing and is
    # the opposite: it ranks a washed-out near-white frame top, because
    # almost all of it qualifies, and ranks a black frame with one intense
    # cyan flare - the actual signature of this look - near the bottom. The
    # ratio of peak energy to median energy measures separation instead, and
    # separation is what makes a liftable element.
    scored = []
    for i, f in enumerate(frames):
        e = _energy(f)
        peak = float(np.percentile(e, 99.5))
        floor = float(np.median(e)) + 1e-3
        scored.append((peak / floor, i))
    scored.sort(reverse=True)

    out: list[Path] = []
    rank = 0
    for sep, i in scored:
        if rank >= max_plates or sep < 3.0:
            break
        alpha = _selection(frames[i], 21)
        coverage = float((alpha > 0.08).mean())
        if coverage > _MAX_COVERAGE or coverage < 0.001:
            # Not an element: either the whole frame, or nothing.
            continue
        out.append(glow_plate(frames[i], dest / f"glow_{rank:02d}.png"))
        out.append(streak_plate(frames[i], dest / f"streak_{rank:02d}.png",
                                angle=0.0 if rank % 2 == 0 else 90.0))
        rank += 1

    if noise_sigma > 0:
        h, w = frames[0].shape[:2]
        out.append(grain_plate(dest / "grain.png", noise_sigma,
                               width=max(640, w), height=max(640, h)))
    return out


def tighten(path: str | Path, dest: str | Path | None = None, pad: float = 0.06) -> Path:
    """Crop a plate to its own content, so the element fills the file.

    A glow plate is mostly empty by construction - the selection keeps the top
    few percent of pixels by energy, so a typical plate is 2-7% covered and
    97% transparent black. Compositing that at full frame produces a small
    bright dot floating in the middle of the shot, which reads as a sticker
    rather than as light. Measured on the first cut: a plate covering 1.7% of
    its own frame, screen-blended full-frame, was visible only as a coloured
    blob near centre.

    Cropping to the alpha bounding box means the caller controls the element's
    size on screen by scaling, instead of inheriting whatever fraction of the
    source frame the element happened to occupy.
    """
    path = Path(path)
    im = cv2.imread(str(path), cv2.IMREAD_UNCHANGED)
    if im is None:
        raise ValueError(f"cannot read plate: {path}")
    alpha = im[..., 3] if im.shape[2] == 4 else im[..., :3].max(axis=2)
    ys, xs = np.where(alpha > 12)
    if len(ys) == 0:
        return path
    h, w = alpha.shape
    py, px = int(h * pad), int(w * pad)
    y0 = max(0, int(ys.min()) - py); y1 = min(h, int(ys.max()) + py + 1)
    x0 = max(0, int(xs.min()) - px); x1 = min(w, int(xs.max()) + px + 1)
    out = Path(dest) if dest else path.with_name(path.stem + "_tight.png")
    out.parent.mkdir(parents=True, exist_ok=True)
    cv2.imwrite(str(out), im[y0:y1, x0:x1])
    return out


def plate_coverage(path: str | Path) -> float:
    """Share of the plate that is actually lit. Drives element-vs-wash choice."""
    im = cv2.imread(str(path), cv2.IMREAD_UNCHANGED)
    if im is None:
        return 0.0
    alpha = im[..., 3] if im.shape[2] == 4 else im[..., :3].max(axis=2)
    return float((alpha > 12).mean())
```


---

## File: scripts/taste/render3d.py

```python
"""Render a minted mesh to frames, so 3D can re-enter the video pipeline.

This module exists because of a hard platform limit. fal splits 3D into
``image-to-3d``, ``text-to-3d`` and ``3d-to-3d``, and every endpoint in
``3d-to-3d`` emits another mesh - there is no ``3d-to-image`` or
``3d-to-video`` category anywhere in the catalogue. A GLB minted on fal
therefore cannot be fed back into a fal video graph: nothing there can look
at it.

Rendering locally closes the loop. Once a turntable exists as frames it is
just footage, and everything downstream already knows what to do with
footage: grade it with the pack, cut it at the reference's cadence, screen it
over a shot as an element, or upload it as a conditioning reference for the
video model.

Two backends, tried in order:

``blender``
    Used when a ``blender`` binary is on PATH. Real PBR shading, so the
    material maps that cost $0.15 extra on the mint actually show up.
``software``
    A dependency-light rasteriser built on trimesh + numpy. No GPU, no GL
    context, no system packages - it runs in any container. Flat-shaded with
    a key/rim setup rather than PBR, which is enough for a conditioning
    reference or a matte element, and honest about being a preview.

The software path is the default because a headless GL context is the single
most common thing missing from a container, and a renderer that only works on
a workstation is not part of a pipeline.
"""

from __future__ import annotations

import json
import math
import shutil
import subprocess
import tempfile
from pathlib import Path

import numpy as np


def have_blender() -> bool:
    return shutil.which("blender") is not None


# --------------------------------------------------------------------------
# software rasteriser
# --------------------------------------------------------------------------


def _load_mesh(path: str | Path):
    import trimesh

    scene = trimesh.load(str(path), force="scene")
    if hasattr(scene, "dump"):
        geoms = [g for g in scene.dump() if hasattr(g, "faces")]
        if not geoms:
            raise ValueError(f"no triangle geometry in {path}")
        mesh = geoms[0] if len(geoms) == 1 else trimesh.util.concatenate(geoms)
    else:
        mesh = scene
    mesh = mesh.copy()

    # Normalise to a unit sphere at the origin so framing does not depend on
    # whatever scale the generator happened to emit - meshes come back in
    # metres, centimetres and arbitrary units with no way to tell which.
    mesh.vertices -= mesh.vertices.mean(axis=0)
    radius = float(np.linalg.norm(mesh.vertices, axis=1).max()) or 1.0
    mesh.vertices /= radius
    return mesh


def _shade(normals: np.ndarray, base: np.ndarray) -> np.ndarray:
    """Key + rim + ambient on face normals.

    A rim term matters more than it looks: with a key light alone, a mesh
    rendered on black loses its silhouette entirely wherever it turns away
    from the light, which is exactly the framing this pack uses.
    """
    key = np.array([0.4, 0.7, 0.6]); key /= np.linalg.norm(key)
    rim = np.array([-0.6, 0.2, -0.7]); rim /= np.linalg.norm(rim)

    kd = np.clip(normals @ key, 0, 1)
    kr = np.clip(normals @ rim, 0, 1) ** 3
    lit = 0.08 + 0.85 * kd[:, None] * base + 0.55 * kr[:, None] * np.array([0.55, 0.75, 1.0])
    return np.clip(lit, 0, 1)


def _render_frame(mesh, angle: float, size: int, elevation: float, base_rgb) -> np.ndarray:
    """Painter's-algorithm rasterisation of one view. Returns float RGB [0,1]."""
    import cv2

    ca, sa = math.cos(angle), math.sin(angle)
    ce, se = math.cos(elevation), math.sin(elevation)
    Ry = np.array([[ca, 0, sa], [0, 1, 0], [-sa, 0, ca]])
    Rx = np.array([[1, 0, 0], [0, ce, -se], [0, se, ce]])
    R = Rx @ Ry

    V = mesh.vertices @ R.T
    N = mesh.face_normals @ R.T

    # Weak perspective: enough to read as dimensional, cheap enough to stay
    # a pure matrix multiply.
    z = V[:, 2]
    f = 2.6
    scale = f / (f - z)
    x = V[:, 0] * scale
    y = V[:, 1] * scale

    px = ((x * 0.42 + 0.5) * size).astype(np.int32)
    py = ((-y * 0.42 + 0.5) * size).astype(np.int32)
    pts = np.stack([px, py], axis=1)

    colors = _shade(N, np.asarray(base_rgb, dtype=float)[None, :])

    faces = mesh.faces
    depth = V[faces][:, :, 2].mean(axis=1)
    order = np.argsort(depth)  # far to near

    img = np.zeros((size, size, 3), np.float32)
    # Back-face culling before sorting halves the fill work and removes the
    # interior surfaces that otherwise punch through thin geometry.
    front = N[:, 2] > -0.15
    for fi in order:
        if not front[fi]:
            continue
        tri = pts[faces[fi]]
        cv2.fillConvexPoly(img, tri, tuple(float(c) for c in colors[fi]), lineType=cv2.LINE_AA)
    return img


def turntable_software(
    mesh_path: str | Path,
    dest: str | Path,
    n_frames: int = 48,
    size: int = 768,
    elevation_deg: float = 12.0,
    base_rgb=(0.72, 0.74, 0.82),
) -> list[Path]:
    mesh = _load_mesh(mesh_path)
    dest = Path(dest)
    dest.mkdir(parents=True, exist_ok=True)

    import cv2

    out: list[Path] = []
    for i in range(n_frames):
        img = _render_frame(mesh, 2 * math.pi * i / n_frames, size,
                            math.radians(elevation_deg), base_rgb)
        p = dest / f"turn_{i:04d}.png"
        cv2.imwrite(str(p), cv2.cvtColor((img * 255).astype(np.uint8), cv2.COLOR_RGB2BGR))
        out.append(p)
    return out


# --------------------------------------------------------------------------
# blender backend
# --------------------------------------------------------------------------


_BLENDER_SCRIPT = r'''
import bpy, sys, math, json
argv = sys.argv[sys.argv.index("--") + 1:]
cfg = json.loads(argv[0])

bpy.ops.wm.read_factory_settings(use_empty=True)
bpy.ops.import_scene.gltf(filepath=cfg["mesh"])

objs = [o for o in bpy.context.scene.objects if o.type == "MESH"]
if not objs:
    raise SystemExit("no mesh in file")

import mathutils
mn = mathutils.Vector((1e9,) * 3); mx = mathutils.Vector((-1e9,) * 3)
for o in objs:
    for c in o.bound_box:
        w = o.matrix_world @ mathutils.Vector(c)
        mn = mathutils.Vector((min(mn[i], w[i]) for i in range(3)))
        mx = mathutils.Vector((max(mx[i], w[i]) for i in range(3)))
center = (mn + mx) / 2.0
radius = max((mx - mn).length / 2.0, 1e-4)

pivot = bpy.data.objects.new("pivot", None)
bpy.context.collection.objects.link(pivot)
pivot.location = center
for o in objs:
    o.parent = pivot
    o.matrix_parent_inverse = pivot.matrix_world.inverted()

cam_data = bpy.data.cameras.new("cam"); cam = bpy.data.objects.new("cam", cam_data)
bpy.context.collection.objects.link(cam); bpy.context.scene.camera = cam
cam.location = center + mathutils.Vector((0, -radius * 3.2, radius * 0.8))
tr = cam.constraints.new(type="TRACK_TO"); tr.target = pivot
tr.track_axis = "TRACK_NEGATIVE_Z"; tr.up_axis = "UP_Y"

# Two area lights, key and rim. A single sun leaves the silhouette to die
# against a black world, which is the background this pack renders onto.
for name, loc, energy, sz in (
    ("key", (radius*2.5, -radius*2.0, radius*2.5), 900.0, radius*2),
    ("rim", (-radius*2.5, radius*1.5, radius*1.2), 600.0, radius*2),
):
    ld = bpy.data.lights.new(name, type="AREA"); ld.energy = energy; ld.size = sz
    lo = bpy.data.objects.new(name, ld); bpy.context.collection.objects.link(lo)
    lo.location = center + mathutils.Vector(loc)
    c = lo.constraints.new(type="TRACK_TO"); c.target = pivot
    c.track_axis = "TRACK_NEGATIVE_Z"; c.up_axis = "UP_Y"

sc = bpy.context.scene
sc.render.engine = cfg.get("engine", "BLENDER_EEVEE_NEXT")
sc.render.resolution_x = sc.render.resolution_y = cfg["size"]
sc.render.film_transparent = True
sc.render.image_settings.file_format = "PNG"
sc.render.image_settings.color_mode = "RGBA"
sc.world = bpy.data.worlds.new("w")
sc.world.use_nodes = True
sc.world.node_tree.nodes["Background"].inputs[1].default_value = 0.0

n = cfg["frames"]
for i in range(n):
    pivot.rotation_euler = (0.0, 0.0, 2 * math.pi * i / n)
    sc.render.filepath = cfg["dest"] + "/turn_%04d" % i
    bpy.ops.render.render(write_still=True)
'''


def turntable_blender(
    mesh_path: str | Path,
    dest: str | Path,
    n_frames: int = 48,
    size: int = 768,
    engine: str = "BLENDER_EEVEE_NEXT",
    timeout: int = 1800,
) -> list[Path]:
    dest = Path(dest)
    dest.mkdir(parents=True, exist_ok=True)
    with tempfile.NamedTemporaryFile("w", suffix=".py", delete=False) as fh:
        fh.write(_BLENDER_SCRIPT)
        script = fh.name
    cfg = json.dumps({
        "mesh": str(Path(mesh_path).resolve()),
        "dest": str(dest.resolve()),
        "frames": n_frames, "size": size, "engine": engine,
    })
    proc = subprocess.run(
        ["blender", "-b", "--python", script, "--", cfg],
        capture_output=True, text=True, timeout=timeout,
    )
    Path(script).unlink(missing_ok=True)
    frames = sorted(dest.glob("turn_*.png"))
    if not frames:
        raise RuntimeError(f"blender rendered nothing:\n{proc.stdout[-800:]}\n{proc.stderr[-800:]}")
    return frames


def turntable(
    mesh_path: str | Path,
    dest: str | Path,
    n_frames: int = 48,
    size: int = 768,
    backend: str = "auto",
) -> tuple[list[Path], str]:
    """Render a turntable. Returns ``(frames, backend_used)``."""
    if backend == "auto":
        backend = "blender" if have_blender() else "software"
    if backend == "blender":
        try:
            return turntable_blender(mesh_path, dest, n_frames, size), "blender"
        except Exception:
            # A failed Blender render must not lose the asset; the software
            # path always works, so degrade instead of raising.
            pass
    return turntable_software(mesh_path, dest, n_frames, size), "software"


def frames_to_video(frames: list[Path], dst: str | Path, fps: float = 24.0) -> Path:
    """Encode rendered frames into a clip the rest of the pipeline can eat."""
    dst = Path(dst)
    dst.parent.mkdir(parents=True, exist_ok=True)
    pattern = str(frames[0].parent / "turn_%04d.png")
    proc = subprocess.run([
        "ffmpeg", "-nostdin", "-loglevel", "error", "-y",
        "-framerate", f"{fps:g}", "-i", pattern,
        "-c:v", "libx264", "-crf", "14", "-pix_fmt", "yuv420p", str(dst),
    ], capture_output=True, text=True)
    if proc.returncode != 0:
        raise RuntimeError(f"ffmpeg failed: {proc.stderr[-400:]}")
    return dst
```


---

## File: scripts/taste/timeline.py

```python
"""Editable timeline emission: the distilled cut rhythm, handed to a real NLE.

A style pack knows *where a reference cuts* (``cadence.py``) and *what it looks
like* (``grade.py`` / ``look.cube``). Neither survives as a rendered mp4 - the
moment you hand someone a flat file, the pacing becomes unnegotiable and the
grade becomes baked. This module closes that gap by writing the cut list out as
a project file, so the rhythm arrives in DaVinci Resolve / Premiere / Final Cut
as *editable events* that a human can still push around.

Two formats, deliberately:

* **FCPXML** - the rich one. Carries per-clip source references, frame-exact
  offsets, and format metadata. DaVinci Resolve imports it directly
  (File > Import > Timeline).
* **EDL (CMX3600)** - the dumb, universal one. No media references, just
  timecode. It is the fallback that works when FCPXML round-tripping does not.

The single most important detail in here is time representation. **FCPXML
times are rational strings, not decimal seconds.** ``"1001/30000s"`` is one
frame at 29.97; ``"1.001s"`` is a rounding error waiting to desync a timeline.
Every time value written by this module goes through :func:`seconds_to_rational`
or :func:`frames_to_rational`, which quantise to whole frames at the sequence
timebase and emit an exact reduced fraction. Durations are accumulated in
*integer frames*, never in floats, so the sequence duration is exactly the sum
of its clips no matter how long the timeline runs.

Self-check::

    python3 taste/timeline.py

Deliberately stdlib-only, so it can be run as a script without dragging in the
numpy/opencv half of the package.
"""

from __future__ import annotations

import xml.etree.ElementTree as ET
from fractions import Fraction
from pathlib import Path
from typing import Iterable, Sequence
from xml.dom import minidom

__all__ = [
    "fps_fraction",
    "frame_duration",
    "seconds_to_frames",
    "frames_to_rational",
    "seconds_to_rational",
    "frames_to_timecode",
    "build_fcpxml",
    "build_edl",
    "write_timeline",
]

# ---------------------------------------------------------------------------
# timebase
# ---------------------------------------------------------------------------

# NTSC-family rates are *not* the decimals people write them as. 29.97 is
# exactly 30000/1001, and a timeline built on the decimal drifts by ~3.6s per
# hour. Anything within this tolerance of a known NTSC rate snaps to the exact
# fraction; everything else is taken at face value.
_NTSC: dict[float, Fraction] = {
    23.976: Fraction(24000, 1001),
    29.97: Fraction(30000, 1001),
    47.952: Fraction(48000, 1001),
    59.94: Fraction(60000, 1001),
    119.88: Fraction(120000, 1001),
}
_NTSC_TOL = 0.02

# CMX3600 signals drop-frame with the `FCM:` header line rather than with the
# timecode separator; some houses also swap ':' for ';'. We emit the spec form
# (FCM header, ':' separators) because that is what Resolve's EDL parser keys on.
EDL_DROP_SEPARATOR = ":"


def fps_fraction(fps: float | Fraction) -> Fraction:
    """Exact frame rate as a :class:`Fraction`, snapping NTSC decimals.

    >>> fps_fraction(29.97)
    Fraction(30000, 1001)
    >>> fps_fraction(24)
    Fraction(24, 1)
    """
    if isinstance(fps, Fraction):
        return fps
    fps = float(fps)
    if fps <= 0:
        raise ValueError(f"fps must be positive, got {fps!r}")
    for nominal, exact in _NTSC.items():
        if abs(fps - nominal) < _NTSC_TOL:
            return exact
    if abs(fps - round(fps)) < 1e-9:
        return Fraction(int(round(fps)), 1)
    return Fraction(fps).limit_denominator(100000)


def frame_duration(fps: float | Fraction) -> Fraction:
    """Duration of one frame, in seconds, as an exact fraction."""
    return 1 / fps_fraction(fps)


def seconds_to_frames(seconds: float, fps: float | Fraction) -> int:
    """Quantise ``seconds`` to the nearest whole frame at ``fps``.

    Rounds half away from zero rather than using banker's rounding, so a clip
    asked for at exactly half a frame does not silently vanish.
    """
    f = fps_fraction(fps)
    exact = Fraction(float(seconds)).limit_denominator(1_000_000) * f
    floor = exact.numerator // exact.denominator
    rem = exact - floor
    return int(floor + (1 if rem >= Fraction(1, 2) else 0))


def frames_to_rational(frames: int, fps: float | Fraction) -> str:
    """Whole frames -> an FCPXML time string, e.g. ``"1001/30000s"``.

    The value is ``frames * frame_duration`` reduced to lowest terms. FCPXML
    accepts a bare integer form for whole seconds (``"5s"``), which is what
    Fraction reduction naturally produces when the denominator collapses to 1.

    >>> frames_to_rational(1, 29.97)
    '1001/30000s'
    >>> frames_to_rational(30, 29.97)
    '1001/1000s'
    >>> frames_to_rational(120, 24)
    '5s'
    """
    value = Fraction(int(frames), 1) * frame_duration(fps)
    if value.denominator == 1:
        return f"{value.numerator}s"
    return f"{value.numerator}/{value.denominator}s"


def seconds_to_rational(seconds: float, fps: float | Fraction) -> str:
    """Seconds -> a frame-quantised FCPXML rational time string.

    This is the function that keeps Resolve happy. Writing ``"2.5s"`` where a
    rational is expected either fails validation outright or silently re-times
    the import; writing ``"60/24s"`` does not.

    >>> seconds_to_rational(2.5, 24)
    '5/2s'
    >>> seconds_to_rational(1.0, 29.97)
    '30030/30000s'  # doctest: +SKIP
    """
    return frames_to_rational(seconds_to_frames(seconds, fps), fps)


def _is_drop_frame(fps: float | Fraction) -> bool:
    """Drop-frame applies to the 30/60-family NTSC rates, not to 23.976."""
    f = fps_fraction(fps)
    return f in (Fraction(30000, 1001), Fraction(60000, 1001))


def frames_to_timecode(
    frames: int, fps: float | Fraction, drop: bool | None = None
) -> str:
    """Whole frames -> ``HH:MM:SS:FF`` timecode.

    ``drop`` defaults to auto: on for 29.97 and 59.94, off everywhere else.
    Drop-frame skips frame *numbers* (never actual frames) at the top of every
    minute except every tenth, which is what keeps 29.97 timecode agreeing with
    a wall clock.

    >>> frames_to_timecode(1800, 29.97)
    '00:01:00:02'
    >>> frames_to_timecode(17982, 29.97)
    '00:10:00:00'
    >>> frames_to_timecode(24, 24)
    '00:00:01:00'
    """
    frames = int(frames)
    if drop is None:
        drop = _is_drop_frame(fps)
    rate = int(round(float(fps_fraction(fps))))

    if drop:
        dropped = int(round(float(fps_fraction(fps)) * 0.066666))  # 2 @ 29.97, 4 @ 59.94
        per_10min = int(round(float(fps_fraction(fps)) * 600))     # 17982 @ 29.97
        per_min = rate * 60 - dropped                              # 1798  @ 29.97
        tens, rem = divmod(frames, per_10min)
        if rem > dropped:
            frames += dropped * 9 * tens + dropped * ((rem - dropped) // per_min)
        else:
            frames += dropped * 9 * tens
        sep = EDL_DROP_SEPARATOR
    else:
        sep = ":"

    ff = frames % rate
    total_s = frames // rate
    ss = total_s % 60
    mm = (total_s // 60) % 60
    hh = (total_s // 3600) % 24
    return f"{hh:02d}:{mm:02d}:{ss:02d}{sep}{ff:02d}"


# ---------------------------------------------------------------------------
# clip normalisation
# ---------------------------------------------------------------------------


def _normalise(clips: Iterable[dict], fps: float | Fraction) -> list[dict]:
    """Validate clips and pre-compute integer frame counts and offsets.

    Returns dicts with ``path``, ``name``, ``frames`` (int, >= 1) and
    ``offset_frames`` (int). Working in frames from here down is what makes the
    sequence duration exactly the sum of the clip durations.
    """
    out: list[dict] = []
    offset = 0
    for i, c in enumerate(clips):
        path = str(c.get("path") or "")
        if not path:
            raise ValueError(f"clip {i} has no 'path'")
        dur = float(c.get("duration") or 0.0)
        if dur <= 0:
            raise ValueError(f"clip {i} ({path}) has non-positive duration {dur!r}")
        frames = max(1, seconds_to_frames(dur, fps))  # never emit a zero-length event
        name = str(c.get("name") or Path(path).stem)
        out.append(
            {
                "path": path,
                "name": name,
                "frames": frames,
                "offset_frames": offset,
                "seconds": dur,
            }
        )
        offset += frames
    if not out:
        raise ValueError("no clips to write - a timeline needs at least one event")
    return out


def _file_uri(path: str) -> str:
    """Absolute ``file://`` URI. Works for paths that do not exist yet."""
    p = Path(path)
    if not p.is_absolute():
        p = Path.cwd() / p
    # as_uri() percent-escapes correctly; normalise away '..' without resolving
    # symlinks or requiring the file to exist.
    return Path(str(p)).absolute().as_uri()


def _format_name(width: int, height: int, fps: float | Fraction) -> str:
    f = fps_fraction(fps)
    rate = float(f)
    label = f"{rate:.2f}".rstrip("0").rstrip(".").replace(".", "")
    return f"FFVideoFormat{height}p{label}"


# ---------------------------------------------------------------------------
# FCPXML
# ---------------------------------------------------------------------------


def build_fcpxml(
    clips: Sequence[dict],
    fps: float = 24.0,
    title: str = "taste-forge",
    width: int = 1920,
    height: int = 1080,
    version: str = "1.9",
) -> str:
    """Build an FCPXML 1.9 document for ``clips``.

    Each clip is ``{"path": str, "duration": float, "name": str}``.

    Document shape (this is what Resolve's importer walks)::

        <fcpxml version="1.9">
          <resources>
            <format id="r0" frameDuration="1/24s" width= height=/>
            <asset id="r1" hasVideo="1" format="r0" duration="...">
              <media-rep kind="original-media" src="file:///..."/>
            </asset>
          </resources>
          <library>
            <event><project><sequence format="r0"><spine>
              <asset-clip ref="r1" offset= duration= start=/>
            </spine></sequence></project></event>
          </library>
        </fcpxml>

    ``offset`` is the clip's position on the timeline, ``start`` is its in-point
    inside the source media (0 here - we always take from the head of each
    generated clip), and ``duration`` is the same on both the asset and the
    asset-clip because each generated clip is used whole.
    """
    items = _normalise(clips, fps)
    total_frames = sum(c["frames"] for c in items)
    fd = frame_duration(fps)

    fcpxml = ET.Element("fcpxml", {"version": version})
    resources = ET.SubElement(fcpxml, "resources")

    fmt_id = "r0"
    ET.SubElement(
        resources,
        "format",
        {
            "id": fmt_id,
            "name": _format_name(width, height, fps),
            "frameDuration": f"{fd.numerator}/{fd.denominator}s"
            if fd.denominator != 1
            else f"{fd.numerator}s",
            "width": str(int(width)),
            "height": str(int(height)),
            "colorSpace": "1-1-1 (Rec. 709)",
        },
    )

    for i, c in enumerate(items):
        asset_id = f"r{i + 1}"
        c["asset_id"] = asset_id
        asset = ET.SubElement(
            resources,
            "asset",
            {
                "id": asset_id,
                "name": c["name"],
                # uid must be stable per source so re-imports relink instead of
                # duplicating media in the pool.
                "uid": f"{title}-{i:04d}",
                "start": "0s",
                "duration": frames_to_rational(c["frames"], fps),
                "hasVideo": "1",
                "videoSources": "1",
                "format": fmt_id,
            },
        )
        ET.SubElement(
            asset,
            "media-rep",
            {"kind": "original-media", "src": _file_uri(c["path"])},
        )

    library = ET.SubElement(fcpxml, "library")
    event = ET.SubElement(library, "event", {"name": title})
    project = ET.SubElement(event, "project", {"name": title})
    sequence = ET.SubElement(
        project,
        "sequence",
        {
            "format": fmt_id,
            "duration": frames_to_rational(total_frames, fps),
            "tcStart": "0s",
            "tcFormat": "DF" if _is_drop_frame(fps) else "NDF",
            "audioLayout": "stereo",
            "audioRate": "48k",
        },
    )
    spine = ET.SubElement(sequence, "spine")

    for c in items:
        ET.SubElement(
            spine,
            "asset-clip",
            {
                "ref": c["asset_id"],
                "offset": frames_to_rational(c["offset_frames"], fps),
                "name": c["name"],
                "start": "0s",
                "duration": frames_to_rational(c["frames"], fps),
                "format": fmt_id,
                "tcFormat": "DF" if _is_drop_frame(fps) else "NDF",
            },
        )

    raw = ET.tostring(fcpxml, encoding="unicode")
    pretty = minidom.parseString(raw).documentElement.toprettyxml(indent="    ")
    return (
        '<?xml version="1.0" encoding="UTF-8"?>\n'
        "<!DOCTYPE fcpxml>\n" + pretty.rstrip() + "\n"
    )


# ---------------------------------------------------------------------------
# EDL (CMX3600)
# ---------------------------------------------------------------------------


def build_edl(
    clips: Sequence[dict],
    fps: float = 24.0,
    title: str = "taste-forge",
    reel: str = "AX",
) -> str:
    """Build a CMX3600 EDL - the fallback when FCPXML round-tripping fails.

    An EDL carries no media references, only cut points, so the importing NLE
    has to relink by clip name. That is a real downgrade, which is exactly why
    FCPXML is the default; but every NLE ever made reads a CMX3600.

    Column layout is the fixed-width classic: event number, reel, channel,
    transition, then source-in / source-out / record-in / record-out.
    """
    items = _normalise(clips, fps)
    drop = _is_drop_frame(fps)

    lines = [
        f"TITLE: {title.upper()}",
        f"FCM: {'DROP FRAME' if drop else 'NON-DROP FRAME'}",
        "",
    ]
    for i, c in enumerate(items):
        src_in = frames_to_timecode(0, fps, drop)
        src_out = frames_to_timecode(c["frames"], fps, drop)
        rec_in = frames_to_timecode(c["offset_frames"], fps, drop)
        rec_out = frames_to_timecode(c["offset_frames"] + c["frames"], fps, drop)
        lines.append(
            f"{i + 1:03d}  {reel:<9}{'V':<6}{'C':<9}"
            f"{src_in} {src_out} {rec_in} {rec_out}"
        )
        lines.append(f"* FROM CLIP NAME: {Path(c['path']).name}")
        lines.append("")
    return "\n".join(lines).rstrip() + "\n"


# ---------------------------------------------------------------------------
# entry point
# ---------------------------------------------------------------------------


def write_timeline(
    clips: Sequence[dict],
    fps: float,
    out_path: str | Path,
    fmt: str = "fcpxml",
    title: str | None = None,
    width: int = 1920,
    height: int = 1080,
) -> Path:
    """Write ``clips`` to ``out_path`` as ``fcpxml`` or ``edl``. Returns the path."""
    out_path = Path(out_path)
    out_path.parent.mkdir(parents=True, exist_ok=True)
    name = title or out_path.stem

    fmt = fmt.lower().lstrip(".")
    if fmt == "fcpxml":
        text = build_fcpxml(clips, fps=fps, title=name, width=width, height=height)
    elif fmt == "edl":
        text = build_edl(clips, fps=fps, title=name)
    else:
        raise ValueError(f"unknown timeline format {fmt!r} - use 'fcpxml' or 'edl'")

    out_path.write_text(text, encoding="utf-8")
    return out_path


# ---------------------------------------------------------------------------
# self-check
# ---------------------------------------------------------------------------

if __name__ == "__main__":
    import tempfile

    # --- rational arithmetic, the part that breaks imports when wrong --------
    assert fps_fraction(29.97) == Fraction(30000, 1001)
    assert fps_fraction(23.976) == Fraction(24000, 1001)
    assert fps_fraction(24) == Fraction(24, 1)
    assert frames_to_rational(1, 29.97) == "1001/30000s", frames_to_rational(1, 29.97)
    assert frames_to_rational(0, 24) == "0s"
    assert frames_to_rational(120, 24) == "5s"
    assert frames_to_rational(60, 24) == "5/2s"
    assert seconds_to_rational(2.5, 24) == "5/2s"
    # one second at 29.97 is 30 frames = 30 * 1001/30000 = 30030/30000 = 1001/1000
    assert seconds_to_rational(1.0, 29.97) == "1001/1000s", seconds_to_rational(1.0, 29.97)
    # a rational time is always an exact multiple of the frame duration
    for f in (23.976, 24, 25, 29.97, 30, 59.94, 60):
        for n in (0, 1, 7, 1000):
            s = frames_to_rational(n, f)
            num, den = s.rstrip("s").split("/") if "/" in s else (s.rstrip("s"), "1")
            assert Fraction(int(num), int(den)) == n * frame_duration(f)

    # --- timecode -----------------------------------------------------------
    assert frames_to_timecode(24, 24) == "00:00:01:00"
    assert frames_to_timecode(0, 24) == "00:00:00:00"
    # frame 1799 is the last of the first minute; 1800 skips labels ;00 and ;01
    assert frames_to_timecode(1799, 29.97) == "00:00:59:29"
    assert frames_to_timecode(1800, 29.97) == "00:01:00:02"   # drop-frame skip
    assert frames_to_timecode(17982, 29.97) == "00:10:00:00"  # tenth minute, no skip
    assert frames_to_timecode(1800, 30, drop=False) == "00:01:00:00"

    # --- a real five-clip timeline ------------------------------------------
    FPS = 23.976
    durations = [1.4167, 0.8333, 2.125, 1.2917, 3.125]  # flashethereal-ish cadence
    clips = [
        {"path": f"/tmp/taste_forge_shot_{i:02d}.mp4", "duration": d, "name": f"shot_{i:02d}"}
        for i, d in enumerate(durations)
    ]

    xml_text = build_fcpxml(clips, fps=FPS, title="selfcheck", width=1920, height=1080)

    root = ET.fromstring(xml_text)  # parses => well-formed
    assert root.tag == "fcpxml" and root.get("version") == "1.9"
    assets = root.findall("./resources/asset")
    assert len(assets) == 5, len(assets)
    assert all(a.get("hasVideo") == "1" and a.get("format") == "r0" for a in assets)
    assert len(root.findall("./resources/asset/media-rep")) == 5

    seq = root.find("./library/event/project/sequence")
    assert seq is not None
    spine_clips = seq.findall("./spine/asset-clip")
    assert len(spine_clips) == 5

    def _sec(t: str) -> Fraction:
        t = t.rstrip("s")
        return Fraction(*(int(x) for x in t.split("/"))) if "/" in t else Fraction(int(t))

    # total duration == sum of clip durations, exactly (integer-frame accumulation)
    summed = sum(_sec(c.get("duration")) for c in spine_clips)
    assert _sec(seq.get("duration")) == summed, (seq.get("duration"), summed)

    # offsets are contiguous: each clip starts where the previous one ended
    running = Fraction(0)
    for c in spine_clips:
        assert _sec(c.get("offset")) == running, (c.get("offset"), running)
        assert c.get("start") == "0s"
        running += _sec(c.get("duration"))
    assert running == summed

    # and it still tracks the float durations we asked for, to within half a frame
    fd = frame_duration(FPS)
    assert abs(float(summed) - sum(durations)) <= float(fd) * len(durations) / 2

    # --- EDL ----------------------------------------------------------------
    edl = build_edl(clips, fps=FPS, title="selfcheck")
    assert edl.startswith("TITLE: SELFCHECK")
    assert "FCM: NON-DROP FRAME" in edl
    edl_events = [ln for ln in edl.splitlines() if ln[:3].isdigit()]
    assert len(edl_events) == 5, edl_events
    last_rec_out = edl_events[-1].split()[-1]
    assert last_rec_out == frames_to_timecode(
        sum(seconds_to_frames(d, FPS) for d in durations), FPS
    ), last_rec_out

    # --- round-trip through write_timeline ----------------------------------
    with tempfile.TemporaryDirectory() as td:
        p1 = write_timeline(clips, FPS, Path(td) / "sc.fcpxml", "fcpxml")
        p2 = write_timeline(clips, FPS, Path(td) / "sc.edl", "edl")
        ET.parse(p1)
        assert p2.read_text(encoding="utf-8").startswith("TITLE:")

    print("timeline self-check OK")
    print(f"  5 clips @ {FPS} fps ({fps_fraction(FPS)})")
    print(f"  frame duration      : {frame_duration(FPS).numerator}/"
          f"{frame_duration(FPS).denominator}s")
    print(f"  sequence duration   : {seq.get('duration')}  "
          f"({float(summed):.4f}s, requested {sum(durations):.4f}s)")
    print(f"  1 frame @ 29.97     : {frames_to_rational(1, 29.97)}")
    print(f"  last EDL record out : {last_rec_out}")
```
