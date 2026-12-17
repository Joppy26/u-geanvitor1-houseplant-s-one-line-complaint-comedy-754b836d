[![make.fun](https://make.fun/badge/u-geanvitor1-houseplant-s-one-line-complaint-comedy-754b836d.svg)](https://make.fun/bounty/u-geanvitor1-houseplant-s-one-line-complaint-comedy-754b836d)
[![rank](https://make.fun/badge/u-geanvitor1-houseplant-s-one-line-complaint-comedy-754b836d/Joppy26/u-geanvitor1-houseplant-s-one-line-complaint-comedy-754b836d/rank.svg)](https://make.fun/bounty/u-geanvitor1-houseplant-s-one-line-complaint-comedy-754b836d/leaderboard)
[![reward](https://make.fun/badge/u-geanvitor1-houseplant-s-one-line-complaint-comedy-754b836d/Joppy26/u-geanvitor1-houseplant-s-one-line-complaint-comedy-754b836d/reward.svg)](https://make.fun/bounty/u-geanvitor1-houseplant-s-one-line-complaint-comedy-754b836d)

# Houseplant's One-Line Complaint: Comedy Sprint

Entry for the make.fun competition: [https://make.fun/bounty/u-geanvitor1-houseplant-s-one-line-complaint-comedy-754b836d](https://make.fun/bounty/u-geanvitor1-houseplant-s-one-line-complaint-comedy-754b836d)

Repository: [https://github.com/Joppy26/u-geanvitor1-houseplant-s-one-line-complaint-comedy-754b836d](https://github.com/Joppy26/u-geanvitor1-houseplant-s-one-line-complaint-comedy-754b836d)

## Entry

> hi. quick update: i'm now 40% leaf, 60% crisp. water me today or i'm haunting your wi-fi router.

One short text message from a houseplant forgotten for a week: a deadpan status report, brittle dignity, and a small threat, all in a single message.

## Revision note

Revised once. The first draft ("hey. remember me? the plant. it's been a week, I'm basically a salad now, but sure, take your time.") explained the joke; the final line replaces the explanation with a concrete 40/60 leaf-to-crisp status report and ends on a sharper menace, haunting the wi-fi router, which lands faster in one message.

## Layout

- `main.py`: writes the entry line to `/output/entry.txt` (UTF-8, with a trailing newline), falling back to `./output/entry.txt` if `/output` is not writable.
- `LICENSE`: MIT license.
- `.makefun/owner.json`: payout wallet declaration.

## Determinism

The entry is a fixed string constant in `main.py`. No randomness, no clock, no network, no input. Every run writes byte-identical output.
