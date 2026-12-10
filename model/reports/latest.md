# NCAA football moneyline research card

Snapshot: 2026-12-10T15:51:18Z

Status: forward paper research only. Historical moneyline ROI has not been validated.

Leading specification: 75% of fitted FPI residual (alpha 21.0% in weeks 0–4; 29.2% in weeks 5+).

Qualified paper bets: 3

| Game | Selection | Best price | Model | Market | EV | Stake |
|---|---:|---:|---:|---:|---:|---:|
| Louisville Cardinals at Auburn Tigers | Louisville Cardinals | +245 (fanduel) | 35.2% | 29.9% | 21.4% | 0.50% |
| UTSA Roadrunners at Air Force Falcons | UTSA Roadrunners | +245 (draftkings) | 32.4% | 28.2% | 11.7% | 0.48% |
| Navy Midshipmen at Army Black Knights | Army Black Knights | +124 (draftkings) | 46.8% | 43.7% | 4.9% | 0.39% |

## Highest model-vs-market disagreements

| Game | Side | Model | Market | Edge | EV | Eligible | Flags |
|---|---:|---:|---:|---:|---:|---:|---|
| Louisville Cardinals at Auburn Tigers | Louisville Cardinals | 35.2% | 29.9% | 5.3% | 21.4% | yes | — |
| UTSA Roadrunners at Air Force Falcons | UTSA Roadrunners | 32.4% | 28.2% | 4.2% | 11.7% | yes | — |
| Iowa State Cyclones at LSU Tigers | LSU Tigers | 71.9% | 67.8% | 4.1% | 2.5% | no | ev_below_threshold |
| Stanford Cardinal at Oregon State Beavers | Oregon State Beavers | 56.5% | 53.2% | 3.3% | 2.1% | no | ev_below_threshold |
| Liberty Flames at New Mexico Lobos | New Mexico Lobos | 45.0% | 41.7% | 3.3% | 4.0% | no | ev_below_threshold |
| UConn Huskies at Florida Atlantic Owls | Florida Atlantic Owls | 45.2% | 42.0% | 3.2% | 3.9% | no | ev_below_threshold |
| Navy Midshipmen at Army Black Knights | Army Black Knights | 46.8% | 43.7% | 3.1% | 4.9% | yes | — |
| Virginia Cavaliers at Northwestern Wildcats | Northwestern Wildcats | 52.7% | 50.1% | 2.6% | 1.4% | no | ev_below_threshold |
| Memphis Tigers at Louisiana Tech Bulldogs | Memphis Tigers | 46.5% | 44.1% | 2.3% | 2.2% | no | ev_below_threshold |
| Penn State Nittany Lions at Kentucky Wildcats | Penn State Nittany Lions | 43.9% | 41.7% | 2.2% | 1.5% | no | ev_below_threshold |
| Cincinnati Bearcats at Alabama Crimson Tide | Alabama Crimson Tide | 82.8% | 80.8% | 2.1% | -1.2% | no | ev_below_threshold |
| Illinois Fighting Illini at North Carolina Tar Heels | Illinois Fighting Illini | 34.7% | 32.7% | 2.0% | 2.2% | no | ev_below_threshold |
| SMU Mustangs at UCLA Bruins | SMU Mustangs | 37.7% | 36.1% | 1.6% | 1.9% | no | ev_below_threshold |
| Wyoming Cowboys at Tulane Green Wave | Tulane Green Wave | 46.3% | 44.7% | 1.6% | 1.9% | no | ev_below_threshold |
| Baylor Bears at Missouri Tigers | Baylor Bears | 40.7% | 39.2% | 1.5% | 1.8% | no | market_dispersion_high|ev_below_threshold |
| Western Michigan Broncos at Texas State Bobcats | Western Michigan Broncos | 24.3% | 22.8% | 1.5% | 5.0% | no | edge_below_threshold |
| Marshall Thundering Herd at Central Michigan Chippewas | Central Michigan Chippewas | 47.6% | 46.1% | 1.5% | -0.1% | no | edge_below_threshold|ev_below_threshold |
| Oklahoma State Cowboys at Clemson Tigers | Oklahoma State Cowboys | 56.3% | 55.1% | 1.1% | 2.4% | no | edge_below_threshold|ev_below_threshold |
| Minnesota Golden Gophers at UCF Knights | Minnesota Golden Gophers | 41.4% | 40.3% | 1.1% | 0.2% | no | edge_below_threshold|ev_below_threshold |
| Ohio Bobcats at North Dakota State Bison | Ohio Bobcats | 22.8% | 21.8% | 1.0% | 2.7% | no | edge_below_threshold|ev_below_threshold |

Challengers (`market_public_ensemble`, `fpi_only`, `ratings_only`, `market_only`) are stored in the ledger but cannot trigger paper bets.

