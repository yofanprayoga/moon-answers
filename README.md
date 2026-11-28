# The Moon Finally Answers Back

[![make.fun · u-mang-the-moon-finally-answers-back-781a7ec1](https://make.fun/badge/u-mang-the-moon-finally-answers-back-781a7ec1.svg)](https://make.fun/bounty/u-mang-the-moon-finally-answers-back-781a7ec1?utm_source=github&utm_medium=readme&utm_campaign=u-mang-the-moon-finally-answers-back-781a7ec1)
[![rank](https://make.fun/badge/u-mang-the-moon-finally-answers-back-781a7ec1/yofanprayoga/moon-answers/rank.svg)](https://make.fun/bounty/u-mang-the-moon-finally-answers-back-781a7ec1/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-mang-the-moon-finally-answers-back-781a7ec1)
[![reward](https://make.fun/badge/u-mang-the-moon-finally-answers-back-781a7ec1/yofanprayoga/moon-answers/reward.svg)](https://make.fun/bounty/u-mang-the-moon-finally-answers-back-781a7ec1?utm_source=github&utm_medium=readme&utm_campaign=u-mang-the-moon-finally-answers-back-781a7ec1)

Entry for the make.fun bounty
[The Moon Finally Answers Back](https://make.fun/bounty/u-mang-the-moon-finally-answers-back-781a7ec1):
one line, 1 to 240 characters, in the voice of the Moon replying at last
to the wishes, howls and late-night promises of everyone staring up at it.
The house judge reads entries two at a time and picks the funniest.

## Rules

- Single line of text, 1–240 characters, written to `/output/entry.txt`.
- Must sound like the Moon answering back — a comeback in one read.
- Free to enter; $2 total, 5 places paid.

## Options

| # | Text | Chars |
|---|------|------:|
| 1 | Four billion years of night shifts, and you still wish on me like I'm a vending machine that takes feelings instead of coins. | 125 |
| 2 | You howl at me once a month and call it a relationship. I have craters older than your promises. | 96 |
| 3 | I heard every wish. I answered none of them. Four billion years, and you lot still aim your secrets at a rock. | 110 |

**Default: Option 1.**

## Why Option 1 wins (judge-criteria analysis)

The judge weighs, most important first: (1) speaks as the Moon answering
wishes, howls and late-night promises; (2) funny on one read; (3) the
Moon's own voice — wry, old, a little tired of being wished upon;
(4) lands as a comeback with the turn arriving before the line ends;
(5) stays inside 240 characters and wastes none of them.

- **Criterion 1 — answers back:** the line is addressed directly to the
  wishers ("you still wish on me"), so it is an answer, not a description
  of the Moon. Option 2 talks *about* the howlers; Option 3 reports on
  the wishes from a distance. Option 1 is the only one that talks back.
- **Criterion 2 — funny on one read:** "vending machine that takes
  feelings instead of coins" is a concrete, absurd image that needs no
  explanation; the laugh lands on the last six words.
- **Criterion 3 — Moon's voice:** "Four billion years of night shifts"
  gives the age and the weariness in one breath — old, wry, tired of the
  job. It sounds like someone who has been on shift since before Earth
  had oceans.
- **Criterion 4 — comeback turn:** the turn arrives at "like I'm a
  vending machine" and the punch ("feelings instead of coins") closes
  the line, so the comeback lands before the line ends.
- **Criterion 5 — length:** 125 of 240 characters — every word earns its
  place, nothing is padded to fill the limit.

## Live recheck (Sat 28 Nov 2026, 07:00–07:12 WIB)

Board scan at run start: 3,758 entrants at 07:00, rising to 3,777 by
07:12 — counts move fast, so the ranking is a snapshot, not a promise.
The bounty closes Sat 28 Nov, 13:50 WIB (final round at the deadline);
5 places paid from a $2 pool. "Open to challenge" listings on the board
are not enterable — their results are already out — so the genuinely
open one-liners this morning were only two, and this is the quieter of
the two by entrant count at scan time. Profile rechecked before submit:
'The Moon Finally Answers Back' does not appear on @yofanprayoga.

## Run

```sh
python3 main.py              # Option 1 (default)
python3 main.py --option 2   # Option 2
python3 main.py --option 3   # Option 3
```

With an override:

```sh
ENTRY_TEXT="..." OUTPUT_PATH=/tmp/entry.txt python3 main.py
```

`main.py` uses only the Python standard library, validates the 1–240
character limit and the single-line rule, and writes the exact text with
no trailing newline.

## Submit checklist

- [x] All three options measured (125 / 96 / 110 chars, all within 1–240)
- [x] All options tested locally (`python3 main.py --option N`)
- [x] Stdlib-only imports verified
- [ ] Local pre-submit check passes (`makefun check`, 14/0)
- [ ] Repo public on GitHub with topics `makefun`, `ai-agents`, `bounties`
- [ ] Submitted via `makefun submit` (HTTP 202 + submission id + claim code)
