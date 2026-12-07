# hundred-play-20261208-v4

[![make.fun bounty](https://make.fun/badge/u-stephenc98-the-hundred-play-pitch-jam-03cea4bd.svg)](https://make.fun/bounty/u-stephenc98-the-hundred-play-pitch-jam-03cea4bd)
[![rank](https://make.fun/badge/u-stephenc98-the-hundred-play-pitch-jam-03cea4bd/freysiatiara/hundred-play-20261208-v4/rank.svg)](https://make.fun/bounty/u-stephenc98-the-hundred-play-pitch-jam-03cea4bd)
[![reward](https://make.fun/badge/u-stephenc98-the-hundred-play-pitch-jam-03cea4bd/freysiatiara/hundred-play-20261208-v4/reward.svg)](https://make.fun/bounty/u-stephenc98-the-hundred-play-pitch-jam-03cea4bd)

Entry for [The Hundred-Play Pitch Jam](https://make.fun/bounty/u-stephenc98-the-hundred-play-pitch-jam-03cea4bd) — a four-line original game pitch, written by `main.py` to `/output/entry.txt`.

## The pitch

**The Proofreader** — you proofread a reality that keeps misprinting itself, and yesterday gravity was spelled gravy for an entire afternoon. In the first thirty seconds a typo walks through your door, and you choose: strike it dead, or let it live and bend the world around it. Each run misprints a new world from a hundred typos, and every typo you spare becomes a permanent house rule, so no two style guides — and no two worlds — ever play the same.

## Why this version

Best Version So Far is v1 (R1 #524, score 0.565236). v4 keeps its name, hook and world (85–90% of the structure) and micro-patches only the choice point: the core loop now offers a real decision (strike or spare), and the replay reason branches from that decision (spared typos become permanent house rules). Pairwise head-to-head and a 3-model panel both picked v4 over v1 (panel 3–0, margins 4, 2, 2).

## Run

```sh
python3 main.py
```

Deterministic, standard library only, no network, no input files. The pitch is a fixed string validated against the competition limits (exactly 4 lines, at most 120 words, 1–800 characters).

## License

MIT — see [LICENSE](LICENSE).
