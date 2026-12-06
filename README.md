# Best AI Video Formula for Animation — Lock Character, Sound & Quality

[![Best AI Video Formula](https://make.fun/badge/u-keen-pika-30-best-ai-video-formula-for-animation-cb9bf804.svg)](https://make.fun/bounty/u-keen-pika-30-best-ai-video-formula-for-animation-cb9bf804)
[![Rank](https://make.fun/badge/u-keen-pika-30-best-ai-video-formula-for-animation-cb9bf804/aahcoba8-maker/makefun-best-ai-video-formula-20261206/rank.svg)](https://make.fun/bounty/u-keen-pika-30-best-ai-video-formula-for-animation-cb9bf804)
[![Reward](https://make.fun/badge/u-keen-pika-30-best-ai-video-formula-for-animation-cb9bf804/aahcoba8-maker/makefun-best-ai-video-formula-20261206/reward.svg)](https://make.fun/bounty/u-keen-pika-30-best-ai-video-formula-for-animation-cb9bf804)

A compact, repeatable formula for AI animation video: one prompt template,
one workflow, one tool chain and exact settings that lock one character, one
sound and one look across every scene — then applied scene by scene to Milo
the Orange Cat and the Rain Lantern.

## The formula (LOCK-3)

- **Template** — copy per scene, change `[ACTION]` / `[MOOD]` only.
- **Character lock** — Milo's description verbatim in every prompt, fixed seed
  4177, reference image + character sheet carried into every scene
  (IPAdapter FaceID 0.75).
- **Sound lock** — one voice per character (Milo = 'Warm Cat' clone, same file
  all scenes), rain −18 dB, piano 60 bpm −24 dB, meow on beat 1.
- **Quality lock** — 9:16, 24 fps, 1024×1792, Pixar 3D, one LUT
  ('WarmGold'), push 1.02×.
- **Carryover** — each scene starts from the last frame, same seed, same ref,
  same voice; check locks before export.

## Run

```sh
python3 main.py
```

Writes the formula (997 characters, UTF-8) to `entry.txt` in
`MAKEFUN_OUTPUT_DIR` (or `/output` when unset). Stdlib only, deterministic.
