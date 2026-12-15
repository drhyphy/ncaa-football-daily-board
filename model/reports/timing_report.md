# NCAA football moneyline timing report

Generated: 2026-12-15T08:50:19Z

Each bucket represents a separate hypothetical entry strategy. Duplicate same-game snapshots inside a bucket are reduced to the latest snapshot. Price CLV is the primary timing metric; ROI and hit rate are secondary.

Status: **provisional** — Highest mean price CLV among sufficiently sampled buckets; ROI is a secondary tiebreaker.

| Horizon | Window | Games captured | Signals | Graded signals | Brier | ROI | Price CLV | Prob. CLV |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| D8+ | 192+ hours | 130 | 5 | 1 | 0.2041 | -100.0% | 0.0% | 0.0% |
| D7 | 168–192 hours | 54 | 1 | 0 | 0.1340 | — | — | — |
| D6 | 144–168 hours | 430 | 14 | 12 | 0.1698 | 2.0% | 7.1% | 0.6% |
| D5 | 120–144 hours | 712 | 68 | 68 | 0.1724 | -29.5% | 3.1% | 0.8% |
| D4 | 96–120 hours | 764 | 74 | 74 | 0.1711 | -24.8% | 1.2% | 0.3% |
| D3 | 72–96 hours | 724 | 69 | 69 | 0.1730 | -32.1% | 0.1% | -0.0% |
| D2 | 48–72 hours | 763 | 75 | 75 | 0.1722 | -37.7% | -0.3% | -0.2% |
| D1 | 24–48 hours | 743 | 82 | 82 | 0.1721 | -32.1% | 0.1% | 0.0% |
| D0 | 0–24 hours | 765 | 78 | 78 | 0.1701 | -23.2% | 0.0% | 0.0% |

## Persistent-signal price drift

This matched comparison uses only games where the same side remained qualified in both adjacent horizons.

| Earlier | Later | Persistent signals | Earlier price advantage | Earlier price better | Later EV change |
|---|---:|---:|---:|---:|---:|
| D8+ | D7 | 1 | 0.0% | 0.0% | -0.1% |
| D7 | D6 | 1 | -6.4% | 0.0% | 5.1% |
| D6 | D5 | 5 | -0.2% | 40.0% | -3.1% |
| D5 | D4 | 53 | 0.2% | 43.4% | -0.1% |
| D4 | D3 | 57 | 0.8% | 45.6% | -0.6% |
| D3 | D2 | 57 | -0.6% | 33.3% | 0.5% |
| D2 | D1 | 66 | -0.2% | 30.3% | -0.1% |
| D1 | D0 | 69 | -0.4% | 36.2% | 0.4% |

Interpretation rules:

- Do not declare an optimal window until a bucket reaches the configured minimum graded-signal count.
- Prefer positive price CLV that persists across conferences, favorite/underdog bands, and weeks.
- Compare timing buckets on the same model version and deduplicate to one hypothetical bet per game per bucket.
- A later recommendation is not automatically better: it may have more accurate information but a worse price.

