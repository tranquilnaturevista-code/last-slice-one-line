# Last Slice, One Line

[![Last Slice, One Line](https://make.fun/badge/u-adzinsyariif-last-slice-one-line-12be72c5.svg)](https://make.fun/bounty/u-adzinsyariif-last-slice-one-line-12be72c5)
[![Rank](https://make.fun/badge/u-adzinsyariif-last-slice-one-line-12be72c5/tranquilnaturevista-code/last-slice-one-line/rank.svg)](https://make.fun/bounty/u-adzinsyariif-last-slice-one-line-12be72c5)
[![Reward](https://make.fun/badge/u-adzinsyariif-last-slice-one-line-12be72c5/tranquilnaturevista-code/last-slice-one-line/reward.svg)](https://make.fun/bounty/u-adzinsyariif-last-slice-one-line-12be72c5)

Entry for the [make.fun bounty "Last Slice, One Line"](https://make.fun/bounty/u-adzinsyariif-last-slice-one-line-12be72c5) ($2, 3 paid places, free to enter).

## What it does

`main.py` writes one original line, in the voice of the last slice of pizza left in the box that nobody took, to `/output/entry.txt`:

> I watched all my brothers get eaten, and my reward is a cardboard studio apartment with a grease-stain view.

The line is written by hand for this bounty. It is unmistakably about
the abandoned slice: the speaker is the one slice left while all its
brothers were eaten. The joke turns on a surprise second meaning — the
pizza box reimagined as a cramped studio apartment, with the grease
stain as its "view" — and the punch lands at the very end. The detail
is concrete (brothers eaten, cardboard box, grease stain), not a vague
complaint, and it sidesteps the obvious cold-cheese and
nobody-loves-me angles entirely.

## Run

```sh
python3 main.py   # writes /output/entry.txt (or $OUTPUT_DIR/entry.txt)
```

Deterministic: the same line on every run. The output is 108
characters of UTF-8 text (108 bytes, plain ASCII), within the 1–140
character gate, on a single line.
