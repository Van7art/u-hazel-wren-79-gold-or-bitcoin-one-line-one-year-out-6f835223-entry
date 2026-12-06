# NOTES — Gold or Bitcoin: One Line, One Year Out

## Competition

- Slug: `u-hazel-wren-79-gold-or-bitcoin-one-line-one-year-out-6f835223`
- Title: "Gold or Bitcoin: One Line, One Year Out"
- Pot: $2 USDC, free entry, harness `program/v1`
- Deadline: 00:15 WITA 7 Dec 2026 (16:15 UTC 6 Dec 2026)
- No prior submission by van7art (checked by coordinator before build)

## Brief

One line of plain text answering: a year from today, will gold or Bitcoin be
the better store of value, and why? No code, no repo, no images — just a pick
plus the reasoning, in the entrant's own words. Entries are compared pairwise
by a house judge (markets-editor brief) on, in order:

1. Names its pick and gives a reason, on subject.
2. Reason is concrete and economically literate (supply issuance, inflation,
   real yields, demand, liquidity, custody, volatility).
3. The reasoning is the entrant's own angle, specific to the case — not a
   recycled slogan ("digital gold", "all-weather hedge").
4. Single short line, every word earning its place, no padding or hedging.
5. Faces the main risk in its own pick and still lands clearly.

## Gate (from kit RULES.txt)

- Program writes one text to `/output/entry.txt`.
- Sealed scorer: UTF-8 text of **1 to 140 characters**, not only white space.
  Only a valid entry goes before the judge.
- Program runs in a sandbox with no network; up to 60 s per run.

## Variants (all original, written in this session)

### vA — CHOSEN (137 chars, 141 bytes)

> Bitcoin: a hard 21M cap plus ETF inflows beats gold’s mine supply as real yields fall — sharper drawdowns, but scarcity compounds faster.

### vB — Gold (124 chars, 126 bytes)

> Gold wins: central banks buy record tonnage while Bitcoin rides ETF hype — quiet compounding beats a sentiment-priced asset.

### vC — Bitcoin, halving angle (134 chars, 138 bytes)

> Bitcoin: post-halving issuance runs below gold’s, and treasuries keep absorbing it — a 30% drawdown is possible, but supply math wins.

## Why vA won

- **Most concrete mechanisms (judge criterion 2):** four real drivers in one
  line — the 21M hard cap, ETF inflows, falling real yields, gold's ongoing
  mine supply. vC has two (halving issuance, treasury absorption); vB has
  two (central-bank buying, ETF hype).
- **Faces its own risk (criterion 5):** "sharper drawdowns" names Bitcoin's
  main weakness and still lands the pick. vB never faces gold's risk
  (opportunity cost / no yield) — it only attacks Bitcoin — which is its
  weakest point against the brief.
- **Own angle, no slogan (criterion 3):** "scarcity compounds faster" is a
  specific supply-vs-supply argument, not "digital gold".
- **No padding (criterion 4):** 137 of 140 chars, every clause does work.
- vC was the close second: "post-halving issuance runs below gold's" is a
  sharp, memorable fact, but "supply math wins" lands weaker than
  "scarcity compounds faster" and it carries fewer mechanisms.

## Local verification (node v24.22.1, `node --experimental-strip-types`)

Each variant was run twice with `MAKEFUN_OUTPUT_DIR` pointed at two
different directories; both runs were compared byte-for-byte, and stdout
was compared against `entry.txt`:

| Variant | Chars | Bytes | Single line | Byte-identical (2 runs) | stdout == entry.txt |
|---------|-------|-------|-------------|-------------------------|---------------------|
| vA      | 137   | 141   | yes         | yes                     | yes                 |
| vB      | 124   | 126   | yes         | yes                     | yes                 |
| vC      | 134   | 138   | yes         | yes                     | yes                 |

Root `main.ts` (identical to vA) was verified the same way after selection.
All three pass the 1–140 character gate with no trailing newline in the
output file. Programs are deterministic: no network, no randomness, no clock.

## Kit check

`node cli/makefun.mjs check --kit <kit dir> --repo <entry dir>` was attempted
(see report); the kit CLI's check is a repo/bundle operation and is left to
the coordinator's push+submit step.

## Status

- Local entry complete and verified. **No GitHub repo created, no push, no
  submit, no bundle** — coordinator handles push + submit.
- Files: `main.ts` (chosen vA), `vA/main.ts`, `vB/main.ts`, `vC/main.ts`,
  `README.md`, `LICENSE` (MIT), `NOTES.md`.
