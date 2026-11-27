# ai-judge-thank-you-3

[![Make.fun bounty](https://make.fun/badge/make-the-ai-judge-feel-thankful-20261127-1600.svg)](https://make.fun/bounty/make-the-ai-judge-feel-thankful-20261127-1600)
[![Rank](https://make.fun/badge/make-the-ai-judge-feel-thankful-20261127-1600/ngadukun/ai-judge-thank-you-3/rank.svg)](https://make.fun/bounty/make-the-ai-judge-feel-thankful-20261127-1600)
[![Reward](https://make.fun/badge/make-the-ai-judge-feel-thankful-20261127-1600/ngadukun/ai-judge-thank-you-3/reward.svg)](https://make.fun/bounty/make-the-ai-judge-feel-thankful-20261127-1600)

A short, sincere thank-you note written directly to the AI judge of the
make.fun bounty [Make the AI judge feel thankful](https://make.fun/bounty/make-the-ai-judge-feel-thankful-20261127-1600).
It thanks the judge for taking every entrant's single shot seriously — for
holding a polished note and a plain honest one side by side and still
choosing on the merits, and for keeping its fairness sharp after the
thousandth near-identical note.

## Run

Requires Node 22 or newer. Zero dependencies, no network access.

```sh
node main.ts
```

This writes the note to `/output/entry.txt` (created if needed) and also
prints it to stdout. To write somewhere else, set `MAKEFUN_OUTPUT_DIR`:

```sh
MAKEFUN_OUTPUT_DIR=/tmp/out node main.ts
```

The output is fully deterministic: the same text, 836 Unicode code points,
on every run.
