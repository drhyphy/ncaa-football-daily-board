# NCAA football moneyline timing report

Generated: 2026-12-09T12:06:21Z

Each bucket represents a separate hypothetical entry strategy. Duplicate same-game snapshots inside a bucket are reduced to the latest snapshot. Price CLV is the primary timing metric; ROI and hit rate are secondary.

Status: **provisional** — Highest mean price CLV among sufficiently sampled buckets; ROI is a secondary tiebreaker.

| Horizon | Window | Games captured | Signals | Graded signals | Brier | ROI | Price CLV | Prob. CLV |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| D8+ | 192+ hours | 130 | 5 | 1 | 0.2037 | -100.0% | 0.0% | 0.0% |
| D7 | 168–192 hours | 44 | 0 | 0 | 0.1340 | — | — | — |
| D6 | 144–168 hours | 422 | 12 | 11 | 0.1697 | 11.3% | 7.9% | 0.7% |
| D5 | 120–144 hours | 705 | 68 | 66 | 0.1717 | -27.3% | 2.7% | 0.7% |
| D4 | 96–120 hours | 757 | 74 | 73 | 0.1710 | -23.8% | 1.1% | 0.3% |
| D3 | 72–96 hours | 720 | 69 | 67 | 0.1731 | -30.1% | 0.1% | -0.0% |
| D2 | 48–72 hours | 761 | 74 | 72 | 0.1723 | -38.2% | -0.5% | -0.3% |
| D1 | 24–48 hours | 741 | 81 | 79 | 0.1722 | -32.4% | 0.1% | 0.0% |
| D0 | 0–24 hours | 763 | 77 | 75 | 0.1701 | -23.2% | 0.0% | 0.0% |

## Persistent-signal price drift

This matched comparison uses only games where the same side remained qualified in both adjacent horizons.

| Earlier | Later | Persistent signals | Earlier price advantage | Earlier price better | Later EV change |
|---|---:|---:|---:|---:|---:|
| D8+ | D7 | 0 | — | — | — |
| D7 | D6 | 0 | — | — | — |
| D6 | D5 | 5 | -0.2% | 40.0% | -3.1% |
| D5 | D4 | 53 | 0.2% | 43.4% | -0.1% |
| D4 | D3 | 57 | 0.8% | 45.6% | -0.6% |
| D3 | D2 | 57 | -0.6% | 33.3% | 0.5% |
| D2 | D1 | 65 | -0.1% | 30.8% | -0.1% |
| D1 | D0 | 68 | -0.4% | 36.8% | 0.4% |

Interpretation rules:

- Do not declare an optimal window until a bucket reaches the configured minimum graded-signal count.
- Prefer positive price CLV that persists across conferences, favorite/underdog bands, and weeks.
- Compare timing buckets on the same model version and deduplicate to one hypothetical bet per game per bucket.
- A later recommendation is not automatically better: it may have more accurate information but a worse price.

