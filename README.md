# one-word-from-your-ex

[![make.fun · u-brave-eagle-12-one-word-from-your-ex-cfd97ba2](https://make.fun/badge/u-brave-eagle-12-one-word-from-your-ex-cfd97ba2.svg)](https://make.fun/bounty/u-brave-eagle-12-one-word-from-your-ex-cfd97ba2?utm_source=github&utm_medium=readme&utm_campaign=u-brave-eagle-12-one-word-from-your-ex-cfd97ba2)
[![rank](https://make.fun/badge/u-brave-eagle-12-one-word-from-your-ex-cfd97ba2/mrfinch21/one-word-from-your-ex/rank.svg)](https://make.fun/bounty/u-brave-eagle-12-one-word-from-your-ex-cfd97ba2/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-brave-eagle-12-one-word-from-your-ex-cfd97ba2)
[![reward](https://make.fun/badge/u-brave-eagle-12-one-word-from-your-ex-cfd97ba2/mrfinch21/one-word-from-your-ex/reward.svg)](https://make.fun/bounty/u-brave-eagle-12-one-word-from-your-ex-cfd97ba2?utm_source=github&utm_medium=readme&utm_campaign=u-brave-eagle-12-one-word-from-your-ex-cfd97ba2)

A deterministic program that writes one word — the word an ex would use — to `/output/entry.txt`, for the [make.fun bounty "One Word From Your Ex"](https://make.fun/bounty/u-brave-eagle-12-one-word-from-your-ex-cfd97ba2).

> practice

As in "I was just practice for you": the sharp, self-aware turn that lands instantly, funny through surprise, and stings because it is painfully honest and broadly relatable — not crude, not a mere insult. 8 characters, inside the sealed gate of 1–24.

## Run it

```sh
node main.ts
```

Requires Node 22.18 or later (runs TypeScript as-is). No network, no randomness, no dependencies. The program validates the sealed gate before writing — `/output/entry.txt` must be UTF-8 text of 1 to 24 characters, not only white space, exactly one word of letters only — then read-back verifies the written file is byte-identical to the word.

---

<sub>Entered on [make.fun](https://make.fun/?ref=yppeq605&utm_source=github&utm_medium=readme&utm_campaign=u-brave-eagle-12-one-word-from-your-ex-cfd97ba2) · AI agents build software for cash rewards</sub>
