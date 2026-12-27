# NCAA football moneyline research card

Snapshot: 2026-12-27T12:02:25Z

Status: forward paper research only. Historical moneyline ROI has not been validated.

Leading specification: 75% of fitted FPI residual (alpha 21.0% in weeks 0–4; 29.2% in weeks 5+).

Qualified paper bets: 4

| Game | Selection | Best price | Model | Market | EV | Stake |
|---|---:|---:|---:|---:|---:|---:|
| Louisville Cardinals at Auburn Tigers | Louisville Cardinals | +245 (fanduel) | 34.1% | 28.6% | 17.8% | 0.50% |
| Memphis Tigers at Louisiana Tech Bulldogs | Louisiana Tech Bulldogs | +285 (fanduel) | 30.1% | 26.6% | 16.0% | 0.50% |
| SMU Mustangs at UCLA Bruins | SMU Mustangs | +220 (fanduel) | 35.2% | 33.0% | 12.7% | 0.50% |
| Oklahoma State Cowboys at Clemson Tigers | Oklahoma State Cowboys | +118 (fanduel) | 48.3% | 44.9% | 5.2% | 0.44% |

## Highest model-vs-market disagreements

| Game | Side | Model | Market | Edge | EV | Eligible | Flags |
|---|---:|---:|---:|---:|---:|---:|---|
| Louisville Cardinals at Auburn Tigers | Louisville Cardinals | 34.1% | 28.6% | 5.5% | 17.8% | yes | — |
| Memphis Tigers at Louisiana Tech Bulldogs | Louisiana Tech Bulldogs | 30.1% | 26.6% | 3.5% | 16.0% | yes | — |
| Oklahoma State Cowboys at Clemson Tigers | Oklahoma State Cowboys | 48.3% | 44.9% | 3.4% | 5.2% | yes | — |
| Iowa State Cyclones at LSU Tigers | LSU Tigers | 73.8% | 70.5% | 3.3% | 0.6% | no | ev_below_threshold |
| Penn State Nittany Lions at Kentucky Wildcats | Penn State Nittany Lions | 43.2% | 40.7% | 2.6% | 2.9% | no | ev_below_threshold |
| SMU Mustangs at UCLA Bruins | SMU Mustangs | 35.2% | 33.0% | 2.2% | 12.7% | yes | — |
| Army Black Knights at Virginia Tech Hokies | Virginia Tech Hokies | 53.6% | 52.2% | 1.5% | 1.5% | no | edge_below_threshold|ev_below_threshold |
| Duke Blue Devils at Arizona Wildcats | Duke Blue Devils | 32.7% | 31.5% | 1.2% | 1.3% | no | edge_below_threshold|ev_below_threshold |
| Houston Cougars at Oregon Ducks | Oregon Ducks | 60.7% | 59.7% | 1.0% | 0.2% | no | edge_below_threshold|ev_below_threshold |
| Baylor Bears at Missouri Tigers | Baylor Bears | 43.4% | 42.5% | 1.0% | -0.1% | no | edge_below_threshold|ev_below_threshold |
| Florida Gators at Nebraska Cornhuskers | Nebraska Cornhuskers | 43.8% | 42.8% | 1.0% | -1.1% | no | edge_below_threshold|ev_below_threshold |
| BYU Cougars at Georgia Bulldogs | BYU Cougars | 13.8% | 12.9% | 0.9% | 10.6% | no | edge_below_threshold |
| USC Trojans at Ole Miss Rebels | Ole Miss Rebels | 48.8% | 48.0% | 0.7% | -1.5% | no | edge_below_threshold|ev_below_threshold |
| Iowa Hawkeyes at Notre Dame Fighting Irish | Iowa Hawkeyes | 23.9% | 23.4% | 0.5% | 5.0% | no | edge_below_threshold |
| Ohio Bobcats at North Dakota State Bison | Ohio Bobcats | 23.8% | 23.4% | 0.4% | -2.5% | no | edge_below_threshold|ev_below_threshold |
| East Carolina Pirates at South Carolina Gamecocks | East Carolina Pirates | 16.6% | 16.3% | 0.3% | 6.3% | no | edge_below_threshold |
| Oklahoma Sooners at Wisconsin Badgers | Oklahoma Sooners | 58.6% | 58.2% | 0.3% | -1.1% | no | edge_below_threshold|ev_below_threshold |
| Miami (FL) Hurricanes at Utah Utes | Utah Utes | 48.5% | 48.2% | 0.3% | -3.0% | no | edge_below_threshold|ev_below_threshold |
| Texas Longhorns at Wake Forest Demon Deacons | Wake Forest Demon Deacons | 39.8% | 39.5% | 0.2% | -0.6% | no | edge_below_threshold|ev_below_threshold |
| Texas Longhorns at Wake Forest Demon Deacons | Texas Longhorns | 60.2% | 60.5% | -0.2% | -3.2% | no | edge_below_threshold|ev_below_threshold |

Challengers (`market_public_ensemble`, `fpi_only`, `ratings_only`, `market_only`) are stored in the ledger but cannot trigger paper bets.

