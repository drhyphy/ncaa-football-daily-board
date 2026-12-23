# NCAA football moneyline timing report

Generated: 2026-12-23T12:07:15Z

Each bucket represents a separate hypothetical entry strategy. Duplicate same-game snapshots inside a bucket are reduced to the latest snapshot. Price CLV is the primary timing metric; ROI and hit rate are secondary.

Status: **provisional** — Highest mean price CLV among sufficiently sampled buckets; ROI is a secondary tiebreaker.

| Horizon | Window | Games captured | Signals | Graded signals | Brier | ROI | Price CLV | Prob. CLV |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| D8+ | 192+ hours | 134 | 6 | 2 | 0.1998 | -100.0% | -6.9% | -1.6% |
| D7 | 168–192 hours | 73 | 4 | 1 | 0.1334 | -100.0% | -13.7% | -3.1% |
| D6 | 144–168 hours | 448 | 16 | 14 | 0.1687 | -12.6% | 6.4% | 0.6% |
| D5 | 120–144 hours | 729 | 72 | 70 | 0.1717 | -31.5% | 2.9% | 0.7% |
| D4 | 96–120 hours | 779 | 78 | 76 | 0.1704 | -26.8% | 1.1% | 0.2% |
| D3 | 72–96 hours | 742 | 75 | 72 | 0.1723 | -35.0% | -0.0% | -0.0% |
| D2 | 48–72 hours | 779 | 80 | 78 | 0.1716 | -40.1% | -0.2% | -0.2% |
| D1 | 24–48 hours | 759 | 89 | 86 | 0.1715 | -35.3% | 0.1% | -0.0% |
| D0 | 0–24 hours | 779 | 84 | 82 | 0.1695 | -27.0% | 0.0% | 0.0% |

## Persistent-signal price drift

This matched comparison uses only games where the same side remained qualified in both adjacent horizons.

| Earlier | Later | Persistent signals | Earlier price advantage | Earlier price better | Later EV change |
|---|---:|---:|---:|---:|---:|
| D8+ | D7 | 4 | -0.3% | 0.0% | -0.0% |
| D7 | D6 | 3 | -2.1% | 0.0% | 1.6% |
| D6 | D5 | 8 | -0.5% | 25.0% | -1.8% |
| D5 | D4 | 56 | 0.1% | 41.1% | -0.1% |
| D4 | D3 | 61 | 0.7% | 44.3% | -0.5% |
| D3 | D2 | 62 | -0.7% | 30.6% | 0.6% |
| D2 | D1 | 71 | -0.2% | 31.0% | -0.0% |
| D1 | D0 | 75 | -0.4% | 34.7% | 0.3% |

Interpretation rules:

- Do not declare an optimal window until a bucket reaches the configured minimum graded-signal count.
- Prefer positive price CLV that persists across conferences, favorite/underdog bands, and weeks.
- Compare timing buckets on the same model version and deduplicate to one hypothetical bet per game per bucket.
- A later recommendation is not automatically better: it may have more accurate information but a worse price.

