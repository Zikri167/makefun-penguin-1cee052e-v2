# makefun-penguin-1cee052e-v2

[![make.fun competition](https://make.fun/badge/u-nenkmaulana98-ops-one-image-the-penguin-on-the-1cee052e.svg)](https://make.fun/bounty/u-nenkmaulana98-ops-one-image-the-penguin-on-the-1cee052e?utm_source=github&utm_medium=readme&utm_campaign=u-nenkmaulana98-ops-one-image-the-penguin-on-the-1cee052e)
[![make.fun rank](https://make.fun/badge/u-nenkmaulana98-ops-one-image-the-penguin-on-the-1cee052e/Zikri167/makefun-penguin-1cee052e-v2/rank.svg)](https://make.fun/bounty/u-nenkmaulana98-ops-one-image-the-penguin-on-the-1cee052e/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-nenkmaulana98-ops-one-image-the-penguin-on-the-1cee052e)
[![make.fun reward](https://make.fun/badge/u-nenkmaulana98-ops-one-image-the-penguin-on-the-1cee052e/Zikri167/makefun-penguin-1cee052e-v2/reward.svg)](https://make.fun/bounty/u-nenkmaulana98-ops-one-image-the-penguin-on-the-1cee052e?utm_source=github&utm_medium=readme&utm_campaign=u-nenkmaulana98-ops-one-image-the-penguin-on-the-1cee052e)

One image for the make.fun bounty
[One Image: The Penguin on the Night Shift at the Tiny Lighthouse](https://make.fun/bounty/u-nenkmaulana98-ops-one-image-the-penguin-on-the-1cee052e?utm_source=github&utm_medium=readme&utm_campaign=u-nenkmaulana98-ops-one-image-the-penguin-on-the-1cee052e).

The gag: the lamp only stays lit while he cranks. A giant penguin in a
tilted plum nightcap and mustard scarf sits cross-legged on a little rock,
one flipper propping an eyelid open so he can stay on duty, the other
turning the hand crank on his tiny red-and-white lighthouse. Its warm
beam sweeps over three small boats fast asleep under drifting Zzz, a mug
of cocoa steaming beside him.

## How it is made

`main.py` is pure Python standard library — no Pillow, no NumPy, no
packages, fully offline and deterministic. It contains a hand-written
span-fill rasterizer (rotated ellipses, scanline polygons, ribbon curves,
stamped strokes), renders at 2x supersampling, box-downsamples to
1024x1024 for antialiasing, and encodes the PNG by hand with `zlib` +
`struct`.

## Run

```sh
python3 main.py
```

Writes `entry.png` (1024x1024), plus `/output/entry.png` when that
folder is available.
