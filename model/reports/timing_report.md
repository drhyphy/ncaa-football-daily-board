# NCAA football moneyline timing report

Generated: 2027-01-01T12:02:28Z

Each bucket represents a separate hypothetical entry strategy. Duplicate same-game snapshots inside a bucket are reduced to the latest snapshot. Price CLV is the primary timing metric; ROI and hit rate are secondary.

Status: **provisional** — Highest mean price CLV among sufficiently sampled buckets; ROI is a secondary tiebreaker.

| Horizon | Window | Games captured | Signals | Graded signals | Brier | ROI | Price CLV | Prob. CLV |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| D8+ | 192+ hours | 134 | 6 | 5 | 0.2030 | -39.0% | -12.2% | -3.3% |
| D7 | 168–192 hours | 84 | 5 | 4 | 0.1583 | -23.8% | -15.0% | -4.0% |
| D6 | 144–168 hours | 462 | 18 | 17 | 0.1711 | -10.1% | 2.5% | -0.2% |
| D5 | 120–144 hours | 746 | 74 | 73 | 0.1731 | -30.1% | 2.2% | 0.5% |
| D4 | 96–120 hours | 798 | 82 | 81 | 0.1717 | -28.6% | 0.3% | -0.0% |
| D3 | 72–96 hours | 760 | 79 | 78 | 0.1736 | -34.1% | -0.9% | -0.3% |
| D2 | 48–72 hours | 802 | 85 | 84 | 0.1727 | -35.3% | -1.0% | -0.4% |
| D1 | 24–48 hours | 782 | 96 | 95 | 0.1723 | -30.3% | -0.1% | -0.1% |
| D0 | 0–24 hours | 800 | 91 | 91 | 0.1702 | -25.2% | 0.0% | 0.0% |

## Persistent-signal price drift

This matched comparison uses only games where the same side remained qualified in both adjacent horizons.

| Earlier | Later | Persistent signals | Earlier price advantage | Earlier price better | Later EV change |
|---|---:|---:|---:|---:|---:|
| D8+ | D7 | 5 | -0.8% | 0.0% | 0.6% |
| D7 | D6 | 5 | -1.3% | 0.0% | 1.0% |
| D6 | D5 | 10 | -0.4% | 30.0% | -1.6% |
| D5 | D4 | 58 | 0.0% | 39.7% | -0.2% |
| D4 | D3 | 65 | 0.5% | 43.1% | -0.5% |
| D3 | D2 | 66 | -0.8% | 28.8% | 0.6% |
| D2 | D1 | 76 | -0.7% | 28.9% | 0.3% |
| D1 | D0 | 79 | -0.9% | 32.9% | 0.4% |

Interpretation rules:

- Do not declare an optimal window until a bucket reaches the configured minimum graded-signal count.
- Prefer positive price CLV that persists across conferences, favorite/underdog bands, and weeks.
- Compare timing buckets on the same model version and deduplicate to one hypothetical bet per game per bucket.
- A later recommendation is not automatically better: it may have more accurate information but a worse price.

