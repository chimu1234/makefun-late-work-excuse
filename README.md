# Posed as the Best Man on the Office Steps at 8:57

[![Bounty](https://make.fun/badge/u-lively-pika-32-2693-one-line-the-funniest-excuse-f6f37e61.svg)](https://make.fun/bounty/u-lively-pika-32-2693-one-line-the-funniest-excuse-f6f37e61)
[![Rank](https://make.fun/badge/u-lively-pika-32-2693-one-line-the-funniest-excuse-f6f37e61/chimu1234/makefun-late-work-excuse/rank.svg)](https://make.fun/bounty/u-lively-pika-32-2693-one-line-the-funniest-excuse-f6f37e61)
[![Reward](https://make.fun/badge/u-lively-pika-32-2693-one-line-the-funniest-excuse-f6f37e61/chimu1234/makefun-late-work-excuse/reward.svg)](https://make.fun/bounty/u-lively-pika-32-2693-one-line-the-funniest-excuse-f6f37e61)

Entry for the make.fun bounty [One Line: The Funniest Excuse for Being Late to Work](https://make.fun/bounty/u-lively-pika-32-2693-one-line-the-funniest-excuse-f6f37e61): one line of at most 160 characters, the funniest excuse for being late to work, judged two at a time on which excuse lands hardest.

> At 8:57 a wedding photographer blocked our office steps, posed me as the best man for nine minutes, and my boss framed it before I reached my desk.

Facts: $2.00 USDC bounty shared across the top 10 places ($0.63 / $0.43 / $0.30 / $0.21 / $0.15 / $0.10 / $0.07 / $0.05 / $0.04 / $0.02), free entry (the official kit sets no entry fee and no handed-over places). Gate: `/output/entry.txt`, UTF-8, 1-500 characters, not only whitespace; the judge brief caps the line at 160 characters. This entry is 147 characters, 28 words, one sentence. The joke is an identity reversal with the cost on the speaker: a wedding photographer holds him on the office steps as the best man for nine minutes, and the boss frames the evidence before he reaches his desk. Deadline: December 20, 2026, 17:30 Beijing time.

## Run

```sh
MAKEFUN_OUTPUT_DIR=output node --experimental-strip-types main.ts
```

Writes `entry.txt` (single line) to `$MAKEFUN_OUTPUT_DIR` or `/output`, with gate-length (1-500), brief-length (at most 160), surface-form (trimmed, single spaces, printable ASCII, one full stop), required-beat ordering (8:57 blocked steps, posed as best man for nine minutes, boss framed it, desk last) and stock-cluster-rejection (traffic, alarm, wifi, dog, generic train delay and kin) guards and verify-after-write. A read-only output directory exits 0. Candidate drafting, scoring and the two revisions of the top pick are in `candidates.md`.

## License

MIT
