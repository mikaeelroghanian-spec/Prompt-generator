# /reel-sound

> The user's sound taste for Digiato presenter reels, done last after the picture is approved - original music with a form (one section per story part, never one repeating loop) about 20 dB under the voice, at most about 12 soft sound effects in one family per action, no booms or risers, a measured mix at -14 LUFS / -1 dBTP, separate stems for Premiere, and 5 moments for the user to check by ear. Use when adding music or sound effects to a reel, or when the user says the sound is annoying, too loud or repetitive.

Complete text of this skill: its SKILL.md, 0 more guide(s) and 0 code file(s). To install it with images and libraries: [reel-sound.zip](https://mikaeelroghanian-spec.github.io/Prompt-generator/skills/reel-sound.zip), unzip into the skills folder.

## SKILL.md

# Reel sound

Do the sound **after** the picture is approved. Use `music-studio` to compose and `sound-design` to place effects; this skill is the taste and the numbers.

## Music
- Original, with a **form**: one section per story part, taken from the spec's table, e.g.
  hook → problem (sparser) → solution (lifts) → feature run (light, lively) → caveat (quieter) → payoff (warm) → ending that loops smoothly to the start.
- A short motif that varies and returns **at most ~5 times**. A single repeating idea was rejected («یه چیز بود و هی تکرار می‌شد»).
- Modern and clean: soft pads, a light pluck, 90–105 BPM. No hard drums.
- Level: about **20 dB under the voice** (≈ −34 LUFS short-term), never above −30 under speech.

## Effects
- **At most ~12**, soft, the same family for the same action (one swish for every panel move, one glass tick for chips).
- Peaks −26 to −22 dBFS, low-passed at ~9 kHz. No booms, risers, impacts or harsh highs. «آزاردهنده نباشه».
- Sync to the visible action's frame.

## Mix
- Voice: the presenter's own audio, untouched, ≈ −14 LUFS integrated.
- Final: −14 LUFS integrated, true peak −1 dBTP, stereo, 48 kHz, two-pass loudness. Never a single-pass `loudnorm` to mono at 44.1 kHz (it added hiss).
- Music and effects at least 18 dB under the voice wherever there is speech.
- Measure: `ffmpeg -i final.mp4 -af ebur128=peak=true -f null -`. Report the numbers.
- Save stems for `premiere`: `audio/music.wav`, `audio/sfx.wav`.

## Hand-off
List 5 exact moments (time + what to listen for) for the user to check by ear. You can't hear; say which parts are only measured.
