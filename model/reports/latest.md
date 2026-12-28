# NCAA football moneyline research card

Snapshot: 2026-12-28T12:06:41Z

Status: forward paper research only. Historical moneyline ROI has not been validated.

Leading specification: 75% of fitted FPI residual (alpha 21.0% in weeks 0–4; 29.2% in weeks 5+).

Qualified paper bets: 6

| Game | Selection | Best price | Model | Market | EV | Stake |
|---|---:|---:|---:|---:|---:|---:|
| Memphis Tigers at Louisiana Tech Bulldogs | Louisiana Tech Bulldogs | +300 (fanduel) | 29.5% | 25.9% | 18.0% | 0.50% |
| Louisville Cardinals at Auburn Tigers | Louisville Cardinals | +250 (fanduel) | 33.3% | 27.7% | 16.7% | 0.50% |
| Army Black Knights at Virginia Tech Hokies | Virginia Tech Hokies | +155 (betrivers) | 42.3% | 38.0% | 7.9% | 0.50% |
| SMU Mustangs at UCLA Bruins | SMU Mustangs | +210 (fanduel) | 34.4% | 31.9% | 6.5% | 0.31% |
| Duke Blue Devils at Arizona Wildcats | Duke Blue Devils | +290 (betmgm) | 27.3% | 24.9% | 6.4% | 0.22% |
| Oklahoma State Cowboys at Clemson Tigers | Oklahoma State Cowboys | +118 (fanduel) | 48.2% | 44.7% | 5.0% | 0.42% |

## Highest model-vs-market disagreements

| Game | Side | Model | Market | Edge | EV | Eligible | Flags |
|---|---:|---:|---:|---:|---:|---:|---|
| Louisville Cardinals at Auburn Tigers | Louisville Cardinals | 33.3% | 27.7% | 5.6% | 16.7% | yes | — |
| Army Black Knights at Virginia Tech Hokies | Virginia Tech Hokies | 42.3% | 38.0% | 4.3% | 7.9% | yes | — |
| Memphis Tigers at Louisiana Tech Bulldogs | Louisiana Tech Bulldogs | 29.5% | 25.9% | 3.6% | 18.0% | yes | — |
| Oklahoma State Cowboys at Clemson Tigers | Oklahoma State Cowboys | 48.2% | 44.7% | 3.4% | 5.0% | yes | — |
| Iowa State Cyclones at LSU Tigers | LSU Tigers | 73.5% | 70.1% | 3.4% | 1.2% | no | ev_below_threshold |
| Penn State Nittany Lions at Kentucky Wildcats | Penn State Nittany Lions | 41.4% | 38.4% | 3.0% | 3.4% | no | ev_below_threshold |
| SMU Mustangs at UCLA Bruins | SMU Mustangs | 34.4% | 31.9% | 2.4% | 6.5% | yes | — |
| Duke Blue Devils at Arizona Wildcats | Duke Blue Devils | 27.3% | 24.9% | 2.4% | 6.4% | yes | — |
| Baylor Bears at Missouri Tigers | Baylor Bears | 43.4% | 42.5% | 1.0% | -0.1% | no | edge_below_threshold|ev_below_threshold |
| BYU Cougars at Georgia Bulldogs | BYU Cougars | 13.8% | 12.9% | 0.9% | 3.7% | no | edge_below_threshold|ev_below_threshold |
| Florida Gators at Nebraska Cornhuskers | Nebraska Cornhuskers | 44.1% | 43.1% | 0.9% | -1.8% | no | edge_below_threshold|ev_below_threshold |
| USC Trojans at Ole Miss Rebels | Ole Miss Rebels | 48.6% | 47.8% | 0.8% | -1.8% | no | edge_below_threshold|ev_below_threshold |
| Houston Cougars at Oregon Ducks | Oregon Ducks | 62.4% | 61.9% | 0.6% | -2.7% | no | edge_below_threshold|ev_below_threshold |
| Iowa Hawkeyes at Notre Dame Fighting Irish | Iowa Hawkeyes | 23.9% | 23.4% | 0.5% | 3.8% | no | edge_below_threshold|ev_below_threshold |
| Ohio Bobcats at North Dakota State Bison | Ohio Bobcats | 23.8% | 23.4% | 0.4% | -2.5% | no | edge_below_threshold|ev_below_threshold |
| Oklahoma Sooners at Wisconsin Badgers | Oklahoma Sooners | 58.6% | 58.2% | 0.3% | -1.1% | no | edge_below_threshold|ev_below_threshold |
| Texas Longhorns at Wake Forest Demon Deacons | Wake Forest Demon Deacons | 39.8% | 39.5% | 0.2% | -0.6% | no | edge_below_threshold|ev_below_threshold |
| East Carolina Pirates at South Carolina Gamecocks | East Carolina Pirates | 17.2% | 17.1% | 0.2% | -0.0% | no | edge_below_threshold|ev_below_threshold |
| Miami (FL) Hurricanes at Utah Utes | Utah Utes | 49.1% | 49.0% | 0.1% | -1.7% | no | edge_below_threshold|ev_below_threshold |
| Miami (FL) Hurricanes at Utah Utes | Miami (FL) Hurricanes | 50.9% | 51.0% | -0.1% | -3.7% | no | edge_below_threshold|ev_below_threshold |

Challengers (`market_public_ensemble`, `fpi_only`, `ratings_only`, `market_only`) are stored in the ledger but cannot trigger paper bets.

