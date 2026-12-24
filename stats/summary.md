# Scoreboard v2 (shadow) — 2026-12-24 20:13Z

Grader grader_v2.0. Visible weeks only. Holdout weeks are sealed; only their counts are shown.
Net of costs for NSE equities. Excess vs ^NSEI for .NS; raw return otherwise. Entry = decision-day close if before 15:00 IST, else next close. **Small samples: read the confidence intervals, not the means.**

## Coverage

- Flags (opportunities): 7671 total; visible 3792 (graded at 5d 2623, pending 491, ungradeable 678, no instrument 0); holdout 3879 (sealed)
- Decisions: 4 total; visible 1; excluded 1; reaffirm 0
- Macro views: 19 total; visible graded 1

## Champion vs mechanical baseline (B0)

| role | playbook | opportunities | calls | call rate | net / opportunity (95% week-block CI) | net / call | hit rate [Wilson] | Brier | champion − B0 (paired) | NO_CALL reasons |
|---|---|---|---|---|---|---|---|---|---|---|
| (no graded visible decisions yet) | | | | | | | | | | |

## Every flag, by kind: B0 = each flag in its kind's default direction

| kind | horizon | graded | B0 rule | B0 n | B0 net (95% week-block CI) | B0 hit [Wilson] | mean cost | mean abs excess (no B0) |
|---|---|---|---|---|---|---|---|---|
| announcement | 1d | 480 | typed_announcement | 164 | -1.06% [-1.73%, -0.31%] n=164, 7 wk | 40.9% [33.6%, 48.5%] | 0.7% | - |
| announcement | 5d | 449 | typed_announcement | 153 | -1.97% [-5.23%, +0.51%] n=153, 6 wk | 38.6% [31.2%, 46.5%] | 0.7% | - |
| announcement | 20d | 329 | typed_announcement | 113 | -8.16% [-12.49%, -4.44%] n=113, 5 wk | 22.1% [15.5%, 30.6%] | 0.7% | - |
| block_deal_buy | 1d | 215 | UP | 215 | -1.39% [-2.14%, -0.42%] n=215, 6 wk | 30.7% [24.9%, 37.2%] | 0.5% | - |
| block_deal_buy | 5d | 215 | UP | 215 | -0.32% [-1.46%, +0.44%] n=215, 6 wk | 41.9% [35.5%, 48.5%] | 0.5% | - |
| block_deal_buy | 20d | 36 | UP | 36 | -0.75% [-8.91%, +1.65%] n=36, 4 wk | 69.4% [53.1%, 82.0%] | 0.4% | - |
| bulk_deal_buy | 1d | 898 | UP | 898 | -1.50% [-2.25%, -0.74%] n=898, 7 wk | 35.7% [32.7%, 38.9%] | 0.7% | - |
| bulk_deal_buy | 5d | 863 | UP | 863 | -3.03% [-7.79%, +1.05%] n=863, 6 wk | 38.4% [35.2%, 41.6%] | 0.7% | - |
| bulk_deal_buy | 20d | 502 | UP | 502 | -12.51% [-17.78%, -5.10%] n=502, 5 wk | 16.7% [13.7%, 20.2%] | 0.7% | - |
| macro_move | 1d | 54 | hint | 52 | +0.10% [-0.13%, +0.37%] n=52, 6 wk | 57.7% [44.2%, 70.1%] | 0.0% | - |
| macro_move | 5d | 54 | hint | 52 | -0.10% [-0.80%, +0.35%] n=52, 6 wk | 59.6% [46.1%, 71.8%] | 0.0% | - |
| macro_move | 20d | 38 | hint | 36 | +2.01% [+0.99%, +2.85%] n=36, 5 wk | 66.7% [50.3%, 79.8%] | 0.0% | - |
| news_multi_source | 1d | 148 | not in B0 | 0 | - | - | - | 2.3% |
| news_multi_source | 5d | 142 | not in B0 | 0 | - | - | - | 5.4% |
| news_multi_source | 20d | 112 | not in B0 | 0 | - | - | - | 9.4% |
| sast_acquisition | 1d | 19 | UP | 19 | -0.32% [-1.06%, +0.76%] n=19, 6 wk | 52.6% [31.7%, 72.7%] | 0.6% | - |
| sast_acquisition | 5d | 19 | UP | 19 | -3.26% [-6.53%, -0.38%] n=19, 6 wk | 31.6% [15.4%, 54.0%] | 0.6% | - |
| sast_acquisition | 20d | 15 | UP | 15 | -7.97% [-14.06%, -2.40%] n=15, 5 wk | 20.0% [7.0%, 45.2%] | 0.6% | - |
| volume_breakout | 1d | 778 | hint | 778 | -1.19% [-1.31%, -1.07%] n=778, 7 wk | 40.4% [37.0%, 43.8%] | 0.7% | - |
| volume_breakout | 5d | 751 | hint | 751 | -2.73% [-3.66%, -1.52%] n=751, 6 wk | 32.8% [29.5%, 36.2%] | 0.7% | - |
| volume_breakout | 20d | 522 | hint | 522 | -6.80% [-10.95%, -3.86%] n=522, 5 wk | 32.6% [28.7%, 36.7%] | 0.7% | - |
| volume_spurt_notice | 1d | 134 | not in B0 | 0 | - | - | - | 2.2% |
| volume_spurt_notice | 5d | 130 | not in B0 | 0 | - | - | - | 4.8% |
| volume_spurt_notice | 20d | 81 | not in B0 | 0 | - | - | - | 13.9% |

## B0 by liquidity bucket (5d, NSE equities)

| bucket | n | B0 net (95% week-block CI) |
|---|---|---|
| large | 305 | -3.33% [-7.63%, +0.59%] n=305, 6 wk |
| mid | 718 | -1.27% [-4.44%, +0.94%] n=718, 6 wk |
| small | 925 | -3.22% [-5.47%, -1.17%] n=925, 6 wk |
| unknown | 53 | -3.62% [-15.54%, +4.21%] n=53, 4 wk |

## Macro views (calibration only, never playbook evidence)

| market | n | Brier | climatology Brier | skill vs climatology |
|---|---|---|---|---|
| USDINR=X | 1 | 0.194 | 0.130 | -0.486 |
| ALL | 1 | 0.194 | 0.130 | -0.486 |

## Excluded (shown, never counted)

- `agent-20261002T034124Z-001` USDINR=X UP p=0.56: forced by the old step 3b (any market view with p >= 0.55 had to be recorded as a call); not the agent's judgment

## Not in this version

B1 random-matched baseline, calibration map (needs >= 100 graded calls), harm monitor, process flags, F&O list (DOWN calls show tradable = unknown), sector benchmarks and bhavcopy prices (Phase 3).
