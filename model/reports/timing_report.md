# NCAA football moneyline timing report

Generated: 2026-12-18T12:10:13Z

Each bucket represents a separate hypothetical entry strategy. Duplicate same-game snapshots inside a bucket are reduced to the latest snapshot. Price CLV is the primary timing metric; ROI and hit rate are secondary.

Status: **provisional** — Highest mean price CLV among sufficiently sampled buckets; ROI is a secondary tiebreaker.

| Horizon | Window | Games captured | Signals | Graded signals | Brier | ROI | Price CLV | Prob. CLV |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| D8+ | 192+ hours | 130 | 6 | 1 | 0.2066 | -100.0% | 0.0% | 0.0% |
| D7 | 168–192 hours | 60 | 2 | 0 | 0.1330 | — | — | — |
| D6 | 144–168 hours | 438 | 15 | 12 | 0.1696 | 2.0% | 7.1% | 0.6% |
| D5 | 120–144 hours | 720 | 71 | 68 | 0.1723 | -29.5% | 3.1% | 0.8% |
| D4 | 96–120 hours | 768 | 76 | 74 | 0.1710 | -24.8% | 1.2% | 0.3% |
| D3 | 72–96 hours | 729 | 71 | 69 | 0.1729 | -32.1% | 0.1% | -0.0% |
| D2 | 48–72 hours | 769 | 75 | 75 | 0.1721 | -37.7% | -0.3% | -0.2% |
| D1 | 24–48 hours | 749 | 82 | 82 | 0.1720 | -32.1% | 0.1% | 0.0% |
| D0 | 0–24 hours | 768 | 78 | 78 | 0.1700 | -23.2% | 0.0% | 0.0% |

## Persistent-signal price drift

This matched comparison uses only games where the same side remained qualified in both adjacent horizons.

| Earlier | Later | Persistent signals | Earlier price advantage | Earlier price better | Later EV change |
|---|---:|---:|---:|---:|---:|
| D8+ | D7 | 2 | -0.7% | 0.0% | -0.5% |
| D7 | D6 | 2 | -3.2% | 0.0% | 2.5% |
| D6 | D5 | 7 | -0.5% | 28.6% | -2.1% |
| D5 | D4 | 55 | 0.1% | 41.8% | -0.2% |
| D4 | D3 | 58 | 0.7% | 44.8% | -0.6% |
| D3 | D2 | 57 | -0.6% | 33.3% | 0.5% |
| D2 | D1 | 66 | -0.2% | 30.3% | -0.1% |
| D1 | D0 | 69 | -0.4% | 36.2% | 0.4% |

Interpretation rules:

- Do not declare an optimal window until a bucket reaches the configured minimum graded-signal count.
- Prefer positive price CLV that persists across conferences, favorite/underdog bands, and weeks.
- Compare timing buckets on the same model version and deduplicate to one hypothetical bet per game per bucket.
- A later recommendation is not automatically better: it may have more accurate information but a worse price.

