# Scoreboard v2 (shadow) — 2026-12-15 11:40Z

Grader grader_v2.0. Visible weeks only. Holdout weeks are sealed; only their counts are shown.
Net of costs for NSE equities. Excess vs ^NSEI for .NS; raw return otherwise. Entry = decision-day close if before 15:00 IST, else next close. **Small samples: read the confidence intervals, not the means.**

## Coverage

- Flags (opportunities): 6491 total; visible 3218 (graded at 5d 2525, pending 689, ungradeable 4, no instrument 0); holdout 3273 (sealed)
- Decisions: 4 total; visible 1; excluded 1; reaffirm 0
- Macro views: 19 total; visible graded 1

## Champion vs mechanical baseline (B0)

| role | playbook | opportunities | calls | call rate | net / opportunity (95% week-block CI) | net / call | hit rate [Wilson] | Brier | champion − B0 (paired) | NO_CALL reasons |
|---|---|---|---|---|---|---|---|---|---|---|
| (no graded visible decisions yet) | | | | | | | | | | |

## Every flag, by kind: B0 = each flag in its kind's default direction

| kind | horizon | graded | B0 rule | B0 n | B0 net (95% week-block CI) | B0 hit [Wilson] | mean cost | mean abs excess (no B0) |
|---|---|---|---|---|---|---|---|---|
| announcement | 1d | 546 | typed_announcement | 179 | -1.03% [-1.81%, -0.24%] n=179, 6 wk | 43.0% [36.0%, 50.3%] | 0.7% | - |
| announcement | 5d | 485 | typed_announcement | 155 | -2.24% [-5.76%, +0.37%] n=155, 6 wk | 36.1% [29.0%, 43.9%] | 0.7% | - |
| announcement | 20d | 346 | typed_announcement | 114 | -8.86% [-13.67%, -5.44%] n=114, 4 wk | 18.4% [12.4%, 26.5%] | 0.7% | - |
| block_deal_buy | 1d | 223 | UP | 223 | -1.38% [-2.08%, -0.48%] n=223, 6 wk | 29.6% [24.0%, 35.9%] | 0.5% | - |
| block_deal_buy | 5d | 148 | UP | 148 | -0.78% [-2.24%, -0.30%] n=148, 5 wk | 26.4% [19.9%, 34.0%] | 0.5% | - |
| block_deal_buy | 20d | 41 | UP | 41 | -0.76% [-6.38%, +1.57%] n=41, 4 wk | 63.4% [48.1%, 76.4%] | 0.4% | - |
| bulk_deal_buy | 1d | 1068 | UP | 1068 | -1.09% [-2.15%, -0.05%] n=1068, 6 wk | 41.2% [38.3%, 44.2%] | 0.7% | - |
| bulk_deal_buy | 5d | 783 | UP | 783 | -4.13% [-7.25%, +0.59%] n=783, 6 wk | 29.2% [26.2%, 32.5%] | 0.7% | - |
| bulk_deal_buy | 20d | 559 | UP | 559 | -12.06% [-17.16%, -3.98%] n=559, 4 wk | 18.4% [15.4%, 21.9%] | 0.7% | - |
| macro_move | 1d | 50 | hint | 48 | +0.04% [-0.18%, +0.31%] n=48, 6 wk | 54.2% [40.3%, 67.4%] | 0.0% | - |
| macro_move | 5d | 47 | hint | 45 | +0.07% [-0.57%, +0.45%] n=45, 5 wk | 60.0% [45.5%, 73.0%] | 0.0% | - |
| macro_move | 20d | 32 | hint | 30 | +2.29% [+1.40%, +3.07%] n=30, 4 wk | 66.7% [48.8%, 80.8%] | 0.0% | - |
| news_multi_source | 1d | 162 | not in B0 | 0 | - | - | - | 2.4% |
| news_multi_source | 5d | 151 | not in B0 | 0 | - | - | - | 5.3% |
| news_multi_source | 20d | 122 | not in B0 | 0 | - | - | - | 9.7% |
| sast_acquisition | 1d | 27 | UP | 27 | -0.70% [-1.38%, +0.57%] n=27, 6 wk | 48.1% [30.7%, 66.0%] | 0.6% | - |
| sast_acquisition | 5d | 24 | UP | 24 | -1.94% [-7.17%, +2.38%] n=24, 6 wk | 45.8% [27.9%, 64.9%] | 0.6% | - |
| sast_acquisition | 20d | 15 | UP | 15 | -9.40% [-20.37%, +0.28%] n=15, 4 wk | 26.7% [10.9%, 52.0%] | 0.7% | - |
| volume_breakout | 1d | 912 | hint | 912 | -1.16% [-1.24%, -1.08%] n=912, 6 wk | 41.6% [38.4%, 44.8%] | 0.7% | - |
| volume_breakout | 5d | 772 | hint | 772 | -2.86% [-3.81%, -1.44%] n=772, 6 wk | 33.9% [30.7%, 37.4%] | 0.7% | - |
| volume_breakout | 20d | 593 | hint | 593 | -6.61% [-10.58%, -3.79%] n=593, 4 wk | 33.1% [29.4%, 36.9%] | 0.7% | - |
| volume_spurt_notice | 1d | 150 | not in B0 | 0 | - | - | - | 2.2% |
| volume_spurt_notice | 5d | 115 | not in B0 | 0 | - | - | - | 5.0% |
| volume_spurt_notice | 20d | 87 | not in B0 | 0 | - | - | - | 14.6% |

## B0 by liquidity bucket (5d, NSE equities)

| bucket | n | B0 net (95% week-block CI) |
|---|---|---|
| large | 224 | -4.59% [-7.39%, -0.49%] n=224, 6 wk |
| mid | 711 | -1.98% [-4.50%, +0.30%] n=711, 6 wk |
| small | 904 | -3.87% [-5.85%, -0.85%] n=904, 6 wk |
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
