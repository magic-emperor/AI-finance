# Scoreboard v2 (shadow) — 2026-12-22 20:31Z

Grader grader_v2.0. Visible weeks only. Holdout weeks are sealed; only their counts are shown.
Net of costs for NSE equities. Excess vs ^NSEI for .NS; raw return otherwise. Entry = decision-day close if before 15:00 IST, else next close. **Small samples: read the confidence intervals, not the means.**

## Coverage

- Flags (opportunities): 7348 total; visible 3469 (graded at 5d 2631, pending 251, ungradeable 587, no instrument 0); holdout 3879 (sealed)
- Decisions: 4 total; visible 1; excluded 1; reaffirm 0
- Macro views: 19 total; visible graded 1

## Champion vs mechanical baseline (B0)

| role | playbook | opportunities | calls | call rate | net / opportunity (95% week-block CI) | net / call | hit rate [Wilson] | Brier | champion − B0 (paired) | NO_CALL reasons |
|---|---|---|---|---|---|---|---|---|---|---|
| (no graded visible decisions yet) | | | | | | | | | | |

## Every flag, by kind: B0 = each flag in its kind's default direction

| kind | horizon | graded | B0 rule | B0 n | B0 net (95% week-block CI) | B0 hit [Wilson] | mean cost | mean abs excess (no B0) |
|---|---|---|---|---|---|---|---|---|
| announcement | 1d | 467 | typed_announcement | 160 | -1.05% [-1.83%, -0.23%] n=160, 6 wk | 42.5% [35.1%, 50.2%] | 0.7% | - |
| announcement | 5d | 467 | typed_announcement | 160 | -2.03% [-5.09%, +0.46%] n=160, 6 wk | 38.8% [31.5%, 46.5%] | 0.7% | - |
| announcement | 20d | 286 | typed_announcement | 96 | -9.43% [-13.33%, -7.04%] n=96, 4 wk | 15.6% [9.7%, 24.2%] | 0.7% | - |
| block_deal_buy | 1d | 213 | UP | 213 | -1.33% [-2.03%, -0.26%] n=213, 6 wk | 30.5% [24.7%, 37.0%] | 0.5% | - |
| block_deal_buy | 5d | 213 | UP | 213 | -0.22% [-0.68%, +0.54%] n=213, 6 wk | 44.1% [37.6%, 50.8%] | 0.5% | - |
| block_deal_buy | 20d | 32 | UP | 32 | +0.40% [-7.48%, +1.66%] n=32, 4 wk | 78.1% [61.2%, 89.0%] | 0.4% | - |
| bulk_deal_buy | 1d | 879 | UP | 879 | -0.96% [-2.11%, +0.07%] n=879, 6 wk | 43.5% [40.2%, 46.8%] | 0.7% | - |
| bulk_deal_buy | 5d | 879 | UP | 879 | +0.05% [-7.04%, +5.71%] n=879, 6 wk | 40.0% [36.9%, 43.3%] | 0.7% | - |
| bulk_deal_buy | 20d | 430 | UP | 430 | -12.02% [-16.81%, -4.31%] n=430, 4 wk | 19.1% [15.6%, 23.1%] | 0.7% | - |
| macro_move | 1d | 54 | hint | 52 | +0.10% [-0.13%, +0.37%] n=52, 6 wk | 57.7% [44.2%, 70.1%] | 0.0% | - |
| macro_move | 5d | 54 | hint | 52 | -0.10% [-0.80%, +0.35%] n=52, 6 wk | 59.6% [46.1%, 71.8%] | 0.0% | - |
| macro_move | 20d | 32 | hint | 30 | +2.29% [+1.40%, +3.07%] n=30, 4 wk | 66.7% [48.8%, 80.8%] | 0.0% | - |
| news_multi_source | 1d | 137 | not in B0 | 0 | - | - | - | 2.2% |
| news_multi_source | 5d | 137 | not in B0 | 0 | - | - | - | 5.4% |
| news_multi_source | 20d | 107 | not in B0 | 0 | - | - | - | 9.8% |
| sast_acquisition | 1d | 19 | UP | 19 | -0.37% [-1.16%, +0.69%] n=19, 6 wk | 52.6% [31.7%, 72.7%] | 0.6% | - |
| sast_acquisition | 5d | 19 | UP | 19 | -4.34% [-7.60%, -1.60%] n=19, 6 wk | 26.3% [11.8%, 48.8%] | 0.6% | - |
| sast_acquisition | 20d | 12 | UP | 12 | -9.40% [-20.72%, +3.39%] n=12, 4 wk | 33.3% [13.8%, 60.9%] | 0.7% | - |
| volume_breakout | 1d | 742 | hint | 742 | -1.22% [-1.36%, -1.05%] n=742, 6 wk | 41.2% [37.8%, 44.8%] | 0.7% | - |
| volume_breakout | 5d | 742 | hint | 742 | -2.71% [-3.70%, -1.51%] n=742, 6 wk | 33.2% [29.9%, 36.6%] | 0.7% | - |
| volume_breakout | 20d | 484 | hint | 484 | -6.41% [-10.84%, -3.26%] n=484, 4 wk | 33.9% [29.8%, 38.2%] | 0.7% | - |
| volume_spurt_notice | 1d | 120 | not in B0 | 0 | - | - | - | 2.1% |
| volume_spurt_notice | 5d | 120 | not in B0 | 0 | - | - | - | 4.7% |
| volume_spurt_notice | 20d | 78 | not in B0 | 0 | - | - | - | 14.5% |

## B0 by liquidity bucket (5d, NSE equities)

| bucket | n | B0 net (95% week-block CI) |
|---|---|---|
| large | 255 | -1.17% [-3.92%, +0.64%] n=255, 6 wk |
| mid | 694 | -1.50% [-4.66%, +0.72%] n=694, 6 wk |
| small | 1021 | -1.04% [-5.84%, +3.48%] n=1021, 6 wk |
| unknown | 43 | -0.35% [-12.26%, +5.44%] n=43, 3 wk |

## Macro views (calibration only, never playbook evidence)

| market | n | Brier | climatology Brier | skill vs climatology |
|---|---|---|---|---|
| USDINR=X | 1 | 0.194 | 0.130 | -0.486 |
| ALL | 1 | 0.194 | 0.130 | -0.486 |

## Excluded (shown, never counted)

- `agent-20261002T034124Z-001` USDINR=X UP p=0.56: forced by the old step 3b (any market view with p >= 0.55 had to be recorded as a call); not the agent's judgment

## Not in this version

B1 random-matched baseline, calibration map (needs >= 100 graded calls), harm monitor, process flags, F&O list (DOWN calls show tradable = unknown), sector benchmarks and bhavcopy prices (Phase 3).
