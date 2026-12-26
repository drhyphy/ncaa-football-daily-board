# NCAA football moneyline timing report

Generated: 2026-12-26T12:04:41Z

Each bucket represents a separate hypothetical entry strategy. Duplicate same-game snapshots inside a bucket are reduced to the latest snapshot. Price CLV is the primary timing metric; ROI and hit rate are secondary.

Status: **provisional** — Highest mean price CLV among sufficiently sampled buckets; ROI is a secondary tiebreaker.

| Horizon | Window | Games captured | Signals | Graded signals | Brier | ROI | Price CLV | Prob. CLV |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| D8+ | 192+ hours | 134 | 6 | 3 | 0.2014 | -100.0% | -8.3% | -2.0% |
| D7 | 168–192 hours | 84 | 5 | 2 | 0.1428 | -100.0% | -11.9% | -2.6% |
| D6 | 144–168 hours | 458 | 17 | 15 | 0.1695 | -18.4% | 5.3% | 0.5% |
| D5 | 120–144 hours | 739 | 73 | 71 | 0.1721 | -32.5% | 2.8% | 0.7% |
| D4 | 96–120 hours | 787 | 80 | 78 | 0.1708 | -28.7% | 1.0% | 0.2% |
| D3 | 72–96 hours | 747 | 76 | 75 | 0.1727 | -34.4% | -0.2% | -0.1% |
| D2 | 48–72 hours | 786 | 81 | 80 | 0.1719 | -38.6% | -0.4% | -0.2% |
| D1 | 24–48 hours | 764 | 90 | 89 | 0.1719 | -34.6% | 0.1% | -0.0% |
| D0 | 0–24 hours | 786 | 86 | 84 | 0.1699 | -25.7% | 0.0% | 0.0% |

## Persistent-signal price drift

This matched comparison uses only games where the same side remained qualified in both adjacent horizons.

| Earlier | Later | Persistent signals | Earlier price advantage | Earlier price better | Later EV change |
|---|---:|---:|---:|---:|---:|
| D8+ | D7 | 5 | -0.8% | 0.0% | 0.6% |
| D7 | D6 | 4 | -1.6% | 0.0% | 1.3% |
| D6 | D5 | 9 | -0.1% | 33.3% | -2.0% |
| D5 | D4 | 57 | 0.1% | 40.4% | -0.1% |
| D4 | D3 | 62 | 0.7% | 43.5% | -0.5% |
| D3 | D2 | 62 | -0.7% | 30.6% | 0.6% |
| D2 | D1 | 72 | -0.2% | 30.6% | -0.0% |
| D1 | D0 | 76 | -0.5% | 34.2% | 0.3% |

Interpretation rules:

- Do not declare an optimal window until a bucket reaches the configured minimum graded-signal count.
- Prefer positive price CLV that persists across conferences, favorite/underdog bands, and weeks.
- Compare timing buckets on the same model version and deduplicate to one hypothetical bet per game per bucket.
- A later recommendation is not automatically better: it may have more accurate information but a worse price.

