# NCAA football moneyline research card

Snapshot: 2026-12-13T12:06:06Z

Status: forward paper research only. Historical moneyline ROI has not been validated.

Leading specification: 75% of fitted FPI residual (alpha 21.0% in weeks 0–4; 29.2% in weeks 5+).

Qualified paper bets: 4

| Game | Selection | Best price | Model | Market | EV | Stake |
|---|---:|---:|---:|---:|---:|---:|
| Louisville Cardinals at Auburn Tigers | Louisville Cardinals | +245 (fanduel) | 35.2% | 29.9% | 21.4% | 0.50% |
| UTSA Roadrunners at Air Force Falcons | UTSA Roadrunners | +245 (caesars) | 32.4% | 28.2% | 11.7% | 0.48% |
| Illinois Fighting Illini at North Carolina Tar Heels | Illinois Fighting Illini | +205 (draftkings) | 34.9% | 33.0% | 6.4% | 0.31% |
| Western Michigan Broncos at Texas State Bobcats | Western Michigan Broncos | +340 (betmgm) | 23.9% | 22.3% | 5.1% | 0.15% |

## Highest model-vs-market disagreements

| Game | Side | Model | Market | Edge | EV | Eligible | Flags |
|---|---:|---:|---:|---:|---:|---:|---|
| Louisville Cardinals at Auburn Tigers | Louisville Cardinals | 35.2% | 29.9% | 5.3% | 21.4% | yes | — |
| UTSA Roadrunners at Air Force Falcons | UTSA Roadrunners | 32.4% | 28.2% | 4.2% | 11.7% | yes | — |
| Iowa State Cyclones at LSU Tigers | LSU Tigers | 71.9% | 67.8% | 4.1% | 2.5% | no | ev_below_threshold |
| Liberty Flames at New Mexico Lobos | New Mexico Lobos | 45.0% | 41.7% | 3.3% | 4.0% | no | ev_below_threshold |
| Stanford Cardinal at Oregon State Beavers | Oregon State Beavers | 57.4% | 54.3% | 3.1% | 3.3% | no | ev_below_threshold |
| UConn Huskies at Florida Atlantic Owls | Florida Atlantic Owls | 45.8% | 42.8% | 3.0% | 3.6% | no | ev_below_threshold |
| Oklahoma State Cowboys at Clemson Tigers | Oklahoma State Cowboys | 49.5% | 46.5% | 3.0% | 3.9% | no | market_dispersion_high|ev_below_threshold |
| Virginia Cavaliers at Northwestern Wildcats | Northwestern Wildcats | 53.9% | 51.6% | 2.2% | 1.5% | no | ev_below_threshold |
| Marshall Thundering Herd at Central Michigan Chippewas | Central Michigan Chippewas | 44.9% | 42.7% | 2.2% | 3.2% | no | market_dispersion_high|ev_below_threshold |
| Penn State Nittany Lions at Kentucky Wildcats | Penn State Nittany Lions | 44.5% | 42.4% | 2.1% | 2.4% | no | ev_below_threshold |
| Cincinnati Bearcats at Alabama Crimson Tide | Alabama Crimson Tide | 82.9% | 80.8% | 2.1% | -1.4% | no | ev_below_threshold |
| Illinois Fighting Illini at North Carolina Tar Heels | Illinois Fighting Illini | 34.9% | 33.0% | 1.9% | 6.4% | yes | — |
| SMU Mustangs at UCLA Bruins | SMU Mustangs | 37.2% | 35.5% | 1.7% | 1.3% | no | ev_below_threshold |
| Western Michigan Broncos at Texas State Bobcats | Western Michigan Broncos | 23.9% | 22.3% | 1.6% | 5.1% | yes | — |
| Wyoming Cowboys at Tulane Green Wave | Tulane Green Wave | 46.5% | 44.9% | 1.5% | -0.5% | no | ev_below_threshold |
| Minnesota Golden Gophers at UCF Knights | Minnesota Golden Gophers | 41.2% | 40.1% | 1.2% | -0.2% | no | edge_below_threshold|ev_below_threshold |
| Appalachian State Mountaineers at Middle Tennessee Blue Raiders | Middle Tennessee Blue Raiders | 38.1% | 37.0% | 1.1% | -0.1% | no | market_dispersion_high|edge_below_threshold|ev_below_threshold |
| Baylor Bears at Missouri Tigers | Baylor Bears | 42.7% | 41.7% | 1.0% | 3.8% | no | market_dispersion_high|edge_below_threshold|ev_below_threshold |
| James Madison Dukes at Pittsburgh Panthers | Pittsburgh Panthers | 40.0% | 39.1% | 1.0% | 0.1% | no | edge_below_threshold|ev_below_threshold |
| Memphis Tigers at Louisiana Tech Bulldogs | Louisiana Tech Bulldogs | 41.3% | 40.3% | 0.9% | -1.0% | no | market_dispersion_high|edge_below_threshold|ev_below_threshold |

Challengers (`market_public_ensemble`, `fpi_only`, `ratings_only`, `market_only`) are stored in the ledger but cannot trigger paper bets.

