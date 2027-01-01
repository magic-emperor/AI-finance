# Scoreboard v2 (shadow) — 2027-01-01 21:27Z

Grader grader_v2.0. Visible weeks only. Holdout weeks are sealed; only their counts are shown.
Net of costs for NSE equities. Excess vs ^NSEI for .NS; raw return otherwise. Entry = decision-day close if before 15:00 IST, else next close. **Small samples: read the confidence intervals, not the means.**

## Coverage

- Flags (opportunities): 8494 total; visible 3842 (graded at 5d 2801, pending 287, ungradeable 754, no instrument 0); holdout 4652 (sealed)
- Decisions: 4 total; visible 1; excluded 1; reaffirm 0
- Macro views: 19 total; visible graded 1

## Champion vs mechanical baseline (B0)

| role | playbook | opportunities | calls | call rate | net / opportunity (95% week-block CI) | net / call | hit rate [Wilson] | Brier | champion − B0 (paired) | NO_CALL reasons |
|---|---|---|---|---|---|---|---|---|---|---|
| (no graded visible decisions yet) | | | | | | | | | | |

## Every flag, by kind: B0 = each flag in its kind's default direction

| kind | horizon | graded | B0 rule | B0 n | B0 net (95% week-block CI) | B0 hit [Wilson] | mean cost | mean abs excess (no B0) |
|---|---|---|---|---|---|---|---|---|
| announcement | 1d | 549 | typed_announcement | 179 | -1.28% [-1.87%, -0.58%] n=179, 7 wk | 39.7% [32.8%, 47.0%] | 0.7% | - |
| announcement | 5d | 476 | typed_announcement | 161 | -3.17% [-5.56%, -1.18%] n=161, 7 wk | 29.8% [23.3%, 37.3%] | 0.7% | - |
| announcement | 20d | 363 | typed_announcement | 122 | -9.09% [-14.55%, -4.53%] n=122, 5 wk | 19.7% [13.6%, 27.6%] | 0.7% | - |
| block_deal_buy | 1d | 224 | UP | 224 | -1.41% [-2.14%, -0.44%] n=224, 7 wk | 29.5% [23.9%, 35.7%] | 0.5% | - |
| block_deal_buy | 5d | 218 | UP | 218 | -0.38% [-1.28%, +0.42%] n=218, 7 wk | 42.2% [35.8%, 48.8%] | 0.5% | - |
| block_deal_buy | 20d | 143 | UP | 143 | +1.22% [-5.98%, +1.94%] n=143, 5 wk | 88.8% [82.6%, 93.0%] | 0.5% | - |
| bulk_deal_buy | 1d | 1048 | UP | 1048 | -1.11% [-2.29%, +0.06%] n=1048, 7 wk | 41.5% [38.6%, 44.5%] | 0.7% | - |
| bulk_deal_buy | 5d | 983 | UP | 983 | -1.15% [-8.24%, +5.49%] n=983, 7 wk | 38.6% [35.6%, 41.6%] | 0.7% | - |
| bulk_deal_buy | 20d | 599 | UP | 599 | -12.09% [-17.15%, -4.98%] n=599, 5 wk | 20.4% [17.3%, 23.8%] | 0.7% | - |
| macro_move | 1d | 54 | hint | 52 | +0.10% [-0.13%, +0.37%] n=52, 6 wk | 57.7% [44.2%, 70.1%] | 0.0% | - |
| macro_move | 5d | 54 | hint | 52 | -0.10% [-0.80%, +0.35%] n=52, 6 wk | 59.6% [46.1%, 71.8%] | 0.0% | - |
| macro_move | 20d | 47 | hint | 45 | +1.45% [+0.10%, +2.85%] n=45, 5 wk | 62.2% [47.6%, 74.9%] | 0.0% | - |
| news_multi_source | 1d | 138 | not in B0 | 0 | - | - | - | 2.1% |
| news_multi_source | 5d | 131 | not in B0 | 0 | - | - | - | 4.8% |
| news_multi_source | 20d | 115 | not in B0 | 0 | - | - | - | 7.8% |
| sast_acquisition | 1d | 24 | UP | 24 | -1.05% [-1.56%, -0.38%] n=24, 6 wk | 45.8% [27.9%, 64.9%] | 0.6% | - |
| sast_acquisition | 5d | 24 | UP | 24 | -2.56% [-8.03%, +1.44%] n=24, 6 wk | 41.7% [24.5%, 61.2%] | 0.6% | - |
| sast_acquisition | 20d | 16 | UP | 16 | -10.46% [-18.90%, -1.59%] n=16, 5 wk | 18.8% [6.6%, 43.0%] | 0.6% | - |
| volume_breakout | 1d | 866 | hint | 866 | -1.03% [-1.16%, -0.86%] n=866, 7 wk | 43.4% [40.2%, 46.7%] | 0.7% | - |
| volume_breakout | 5d | 787 | hint | 787 | -2.46% [-3.41%, -1.38%] n=787, 7 wk | 34.9% [31.7%, 38.3%] | 0.7% | - |
| volume_breakout | 20d | 575 | hint | 575 | -6.05% [-9.77%, -3.56%] n=575, 5 wk | 33.6% [29.8%, 37.5%] | 0.7% | - |
| volume_spurt_notice | 1d | 137 | not in B0 | 0 | - | - | - | 2.2% |
| volume_spurt_notice | 5d | 128 | not in B0 | 0 | - | - | - | 4.8% |
| volume_spurt_notice | 20d | 83 | not in B0 | 0 | - | - | - | 14.0% |

## B0 by liquidity bucket (5d, NSE equities)

| bucket | n | B0 net (95% week-block CI) |
|---|---|---|
| large | 313 | -3.49% [-8.08%, +0.15%] n=313, 7 wk |
| mid | 751 | -1.51% [-4.63%, +0.88%] n=751, 7 wk |
| small | 1056 | -1.03% [-5.78%, +3.64%] n=1056, 7 wk |
| unknown | 53 | -7.40% [-14.83%, -3.15%] n=53, 4 wk |

## Macro views (calibration only, never playbook evidence)

| market | n | Brier | climatology Brier | skill vs climatology |
|---|---|---|---|---|
| USDINR=X | 1 | 0.194 | 0.130 | -0.486 |
| ALL | 1 | 0.194 | 0.130 | -0.486 |

## Excluded (shown, never counted)

- `agent-20261002T034124Z-001` USDINR=X UP p=0.56: forced by the old step 3b (any market view with p >= 0.55 had to be recorded as a call); not the agent's judgment

## Not in this version

B1 random-matched baseline, calibration map (needs >= 100 graded calls), harm monitor, process flags, F&O list (DOWN calls show tradable = unknown), sector benchmarks and bhavcopy prices (Phase 3).
