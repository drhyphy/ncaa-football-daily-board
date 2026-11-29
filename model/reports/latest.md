# NCAA football moneyline research card

Snapshot: 2026-11-29T12:10:02Z

Status: forward paper research only. Historical moneyline ROI has not been validated.

Leading specification: 75% of fitted FPI residual (alpha 21.0% in weeks 0–4; 29.2% in weeks 5+).

Qualified paper bets: 1

| Game | Selection | Best price | Model | Market | EV | Stake |
|---|---:|---:|---:|---:|---:|---:|
| Texas Longhorns at Georgia Bulldogs | Texas Longhorns | +270 (fanduel) | 28.5% | 26.6% | 5.6% | 0.21% |

## Highest model-vs-market disagreements

| Game | Side | Model | Market | Edge | EV | Eligible | Flags |
|---|---:|---:|---:|---:|---:|---:|---|
| Texas Longhorns at Georgia Bulldogs | Texas Longhorns | 28.5% | 26.6% | 1.9% | 5.6% | yes | — |
| San Diego State Aztecs at Boise State Broncos | Boise State Broncos | 87.3% | 85.4% | 1.8% | -1.1% | no | ev_below_threshold |
| Texas Tech Red Raiders at Utah Utes | Texas Tech Red Raiders | 44.4% | 43.7% | 0.7% | -2.3% | no | edge_below_threshold|ev_below_threshold |
| Toledo Rockets at Buffalo Bulls | Toledo Rockets | 70.6% | 70.1% | 0.5% | -2.7% | no | edge_below_threshold|ev_below_threshold |
| Wake Forest Demon Deacons at Miami (FL) Hurricanes | Miami (FL) Hurricanes | 57.3% | 56.9% | 0.5% | -1.5% | no | edge_below_threshold|ev_below_threshold |
| Jacksonville State Gamecocks at Liberty Flames | Jacksonville State Gamecocks | 17.9% | 17.5% | 0.3% | 0.2% | no | edge_below_threshold|ev_below_threshold |
| Jacksonville State Gamecocks at Liberty Flames | Liberty Flames | 82.1% | 82.5% | -0.3% | -3.2% | no | edge_below_threshold|ev_below_threshold |
| Wake Forest Demon Deacons at Miami (FL) Hurricanes | Wake Forest Demon Deacons | 42.7% | 43.1% | -0.5% | -2.7% | no | edge_below_threshold|ev_below_threshold |
| Toledo Rockets at Buffalo Bulls | Buffalo Bulls | 29.4% | 29.9% | -0.5% | -4.5% | no | edge_below_threshold|ev_below_threshold |
| Texas Tech Red Raiders at Utah Utes | Utah Utes | 55.6% | 56.3% | -0.7% | -3.5% | no | edge_below_threshold|ev_below_threshold |
| San Diego State Aztecs at Boise State Broncos | San Diego State Aztecs | 12.7% | 14.6% | -1.8% | -13.9% | no | edge_below_threshold|ev_below_threshold |
| Texas Longhorns at Georgia Bulldogs | Georgia Bulldogs | 71.5% | 73.4% | -1.9% | -5.1% | no | edge_below_threshold|ev_below_threshold |

Challengers (`market_public_ensemble`, `fpi_only`, `ratings_only`, `market_only`) are stored in the ledger but cannot trigger paper bets.

