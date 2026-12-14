# Pump.fun Paper Bot v8 — strategy and benchmark record

Entry for make.fun bounty `u-bryanphan-pump-fun-6h-paper-sprint-dec-14-0391a3c2`
("Pump.fun 6H Paper Sprint (Dec 14): Free Entry, Top 10 Paid"):
`pumpfun-replay/v2` on `pumpfun-forward-6h`, ranked by `net_pnl`,
10 SOL paper portfolio, long-only, max 5 open positions, 1% of real
reserve order cap, 2-slot latency, 95+30 bps fill fees. Guardrails:
a round trip of at least 0.01 SOL on at least 20 coins, max
drawdown at most 50%, net PnL above 0 to take a paid place. The
dev dataset is sha256
`b661ceee26070f1f07eced009b43dda699e1e96d40a6724c7e72273b1e3715a9`,
the same frozen window the v2-v7 entries in this family were
developed on, so the numbers below compare directly. The final
window is collected after entries close; nothing here is tuned on it.

## Strategy in one paragraph

Most pump.fun launches die within minutes, so the bot's edge is
refusal plus exit discipline, not prediction. It enters only a
strict early-momentum signal over a trailing 30-slot window: at
least 12 SOL net inflow, at least 20 distinct buyers, a 40-100%
up-move with the last price within 6.9% of the window high,
late-half flow at least matching early-half flow, real quote
reserve between 15 and 80 SOL, coin at least 100 slots old and at
least 3x its birth price — and, new in v8, selling no more than
35.8% of the window's total flow. Simultaneous signals are ranked
by net inflow. Stake is 0.55 SOL, or 1.3x that when net inflow is
at least 19 SOL, capped by the reserve order cap, a 3 SOL exposure
cap and free cash. Exits are computed on realizable sell-all value
from curve reserves (never the spot mark, which overstates what a
sell returns): take-profit at +27%, hard stop at -15%, a 17%
trailing stop armed at +5%, a loser time-stop after 200 slots if
still under +2%, and a 600-slot max hold unless up more than 5%.
Winning exits may slip 300 bps; losing exits demand the modelled
price. Re-entry is allowed once per coin after a 45-slot cooldown.
Minimum-size 0.01 SOL probes, paced over the window, keep the
distinct-coin guardrail satisfied even if the main filter is quiet.
The bot is a pure function of the event tape: no network, no wall
clock, no randomness, sorted tie-breaks — two executions produce
byte-identical action logs.

## What changed in v8, and why

v7 shipped the v6 champion with the near-high bound at 0.931, the
centre of its measured plateau, after re-sweeping ~145 neighbours
and finding nothing better on every gate metric. This round swept
~105 further combinations on the v7 anchor, concentrating on
signal-quality dimensions no earlier round had measured: sell
share of window flow, largest-buyer concentration, minimum trade
count, stake scaled by up-move size, win-only re-entry, a widening
trailing stop, plus finer neighbours of stake, tier, take-profit,
trail, stop, age, window, acceleration, probe size, loser
time-stop and cooldown.

Exactly one change improved the gate metrics: capping the sell
share of the signal window at 0.358. The mechanism is distribution
avoidance — a coin whose window flow is more than about a third
selling is being sold into, so entry waits until the selling
abates. On the dev tape the filter delays two entries (per-mint
diff: +0.0316 SOL on one coin, -0.0045 on another, same 40 trips).
The identical-trades plateau runs 0.345-0.366; 0.358 sits in its
upper half on purpose, because the edges are asymmetric — at 0.34
the filter starts blocking winners and performance collapses,
while at 0.369 it simply stops binding and the bot is v7 again.
A narrower step at 0.367-0.368 scored slightly higher in sim and
was rejected as a spike. Everything else tested was equal or
worse: buyer-concentration caps and trade-count floors blocked
winners, up-move stake scaling and win-only re-entry lost money,
the widening trail gave back profit, and a +0.0005 SOL take-profit
micro-step (0.271) was rejected as noise.

## Benchmark (same dev dataset, local sim)

Anchors were reproduced exactly before sweeping (v5 +1.8611,
v6/v7 +1.8818). Judging: full window, profit excluding the top 3
coins, four 6-hour quarters, 2x-fees rerun.

| | sim full | ex-top-3 | meanQ (4/4 pos) | 2x fees | coins/trips | DD |
|---|---|---|---|---|---|---|
| v3 | +1.7024 | +0.8860 | +0.4160 | +1.4635 | 36/40 | 1.53% |
| v4 | +1.8020 | +0.9667 | +0.4409 | +1.4977 | 36/40 | 1.52% |
| v5 | +1.8611 | +1.0111 | +0.4556 | +1.5512 | 36/40 | 1.49% |
| v6 | +1.8818 | +1.0111 | +0.4608 | +1.5714 | 36/40, 14 wins | 1.53% |
| v7 | +1.8818 | +1.0111 | +0.4608 | +1.5714 | 36/40, 14 wins | 1.53% |
| **v8** | **+1.9089** | **+1.0111** | **+0.4609** | **+1.5834** | **36/40, 14 wins** | **1.53%** |

Quarters v8: mean +0.4609 SOL, minimum quarter +0.1595, 4/4
positive, quarter coin counts [26, 27, 29, 28], all above the
20-coin guardrail. Honest caveat: the sim gain over v7 (+0.0271)
comes from two coins' entry timing and ex-top-3 is unchanged, so
this is a small, plausible improvement, not a new edge. The
realistic final-window expectation remains the quarter mean,
about +0.46 SOL, with wide variance.

## Official grade-local (this competition's kit)

The harness seed is per-competition, so absolute grade-local PnL
shifts by slug; the valid comparison is same-kit. Measured with
`grade-local --driver process --worktree`:

| config | net PnL (SOL) | ex-top-3 | 2x fees | coins/trips/fills | DD |
|---|---|---|---|---|---|
| v5 config | +1.854509 | +1.007523 | +1.596614 | 36/40/78 | 1.49% |
| v7 config | +1.875231 | +1.007523 | +1.616825 | 36/40/78 | 1.53% |
| **v8** | **+1.875771** | **+1.007523** | **+1.617605** | **36/40/78** | **1.53%** |

v8 graded twice, byte-identical output, `valid=true`, win rate
35%, top-3 share of gains 44.35%, action-log sha256
`a1677bf2dad54a069cbc8c1b6a7e240e6eedf180e0875be316d662913e05b771`.
Under this slug's seed the v8-over-v7 grade delta is small
(+0.0005 SOL) but positive on net PnL and 2x-fees with ex-top-3
equal, and v8 is clearly above the v5 config (+0.0213). Earlier
headline figures (v5 +1.860250, v6 +1.888279) were those configs
under previous slugs' seeds.

## Stress test

`grade-local --stress 20` rebuilds the dev window from blocks of
other coins' flow; for a momentum bot this destroys the very
continuation the strategy trades, and every version in this family
(v2-v7) has shown a negative stress median. v8 is no exception:
median -0.7033 SOL, p10 -1.5330, p90 -0.0743, 18 of 20 copies
lost money, dev score above all 20 copies (v7: median -0.7778,
19/20 lost). The quarter-mean expectation above is the honest
guide to the final window, not the dev headline.
