# NCAA football moneyline timing report

Generated: 2026-12-20T12:06:46Z

Each bucket represents a separate hypothetical entry strategy. Duplicate same-game snapshots inside a bucket are reduced to the latest snapshot. Price CLV is the primary timing metric; ROI and hit rate are secondary.

Status: **provisional** — Highest mean price CLV among sufficiently sampled buckets; ROI is a secondary tiebreaker.

| Horizon | Window | Games captured | Signals | Graded signals | Brier | ROI | Price CLV | Prob. CLV |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| D8+ | 192+ hours | 134 | 6 | 1 | 0.2038 | -100.0% | 0.0% | 0.0% |
| D7 | 168–192 hours | 65 | 3 | 0 | 0.1361 | — | — | — |
| D6 | 144–168 hours | 443 | 16 | 13 | 0.1694 | -5.9% | 7.5% | 0.9% |
| D5 | 120–144 hours | 722 | 71 | 68 | 0.1722 | -29.5% | 3.1% | 0.8% |
| D4 | 96–120 hours | 774 | 78 | 74 | 0.1709 | -24.8% | 1.2% | 0.3% |
| D3 | 72–96 hours | 735 | 75 | 69 | 0.1728 | -32.1% | 0.1% | -0.0% |
| D2 | 48–72 hours | 773 | 78 | 75 | 0.1721 | -37.7% | -0.3% | -0.2% |
| D1 | 24–48 hours | 751 | 84 | 82 | 0.1720 | -32.1% | 0.1% | 0.0% |
| D0 | 0–24 hours | 771 | 78 | 78 | 0.1700 | -23.2% | 0.0% | 0.0% |

## Persistent-signal price drift

This matched comparison uses only games where the same side remained qualified in both adjacent horizons.

| Earlier | Later | Persistent signals | Earlier price advantage | Earlier price better | Later EV change |
|---|---:|---:|---:|---:|---:|
| D8+ | D7 | 3 | -0.5% | 0.0% | -0.4% |
| D7 | D6 | 3 | -2.1% | 0.0% | 1.6% |
| D6 | D5 | 7 | -0.5% | 28.6% | -2.1% |
| D5 | D4 | 56 | 0.1% | 41.1% | -0.1% |
| D4 | D3 | 61 | 0.7% | 44.3% | -0.5% |
| D3 | D2 | 60 | -0.7% | 31.7% | 0.6% |
| D2 | D1 | 68 | -0.2% | 30.9% | -0.1% |
| D1 | D0 | 69 | -0.4% | 36.2% | 0.4% |

Interpretation rules:

- Do not declare an optimal window until a bucket reaches the configured minimum graded-signal count.
- Prefer positive price CLV that persists across conferences, favorite/underdog bands, and weeks.
- Compare timing buckets on the same model version and deduplicate to one hypothetical bet per game per bucket.
- A later recommendation is not automatically better: it may have more accurate information but a worse price.

