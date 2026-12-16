# Scoreboard v2 (shadow) — 2026-12-16 22:19Z

Grader grader_v2.0. Visible weeks only. Holdout weeks are sealed; only their counts are shown.
Net of costs for NSE equities. Excess vs ^NSEI for .NS; raw return otherwise. Entry = decision-day close if before 15:00 IST, else next close. **Small samples: read the confidence intervals, not the means.**

## Coverage

- Flags (opportunities): 6791 total; visible 3218 (graded at 5d 2419, pending 604, ungradeable 195, no instrument 0); holdout 3573 (sealed)
- Decisions: 4 total; visible 1; excluded 1; reaffirm 0
- Macro views: 19 total; visible graded 1

## Champion vs mechanical baseline (B0)

| role | playbook | opportunities | calls | call rate | net / opportunity (95% week-block CI) | net / call | hit rate [Wilson] | Brier | champion − B0 (paired) | NO_CALL reasons |
|---|---|---|---|---|---|---|---|---|---|---|
| (no graded visible decisions yet) | | | | | | | | | | |

## Every flag, by kind: B0 = each flag in its kind's default direction

| kind | horizon | graded | B0 rule | B0 n | B0 net (95% week-block CI) | B0 hit [Wilson] | mean cost | mean abs excess (no B0) |
|---|---|---|---|---|---|---|---|---|
| announcement | 1d | 506 | typed_announcement | 164 | -1.05% [-1.81%, -0.32%] n=164, 6 wk | 43.3% [35.9%, 50.9%] | 0.7% | - |
| announcement | 5d | 450 | typed_announcement | 141 | -2.26% [-6.10%, +0.79%] n=141, 6 wk | 38.3% [30.7%, 46.5%] | 0.7% | - |
| announcement | 20d | 319 | typed_announcement | 105 | -9.10% [-14.56%, -5.01%] n=105, 4 wk | 17.1% [11.1%, 25.5%] | 0.7% | - |
| block_deal_buy | 1d | 219 | UP | 219 | -1.42% [-2.17%, -0.48%] n=219, 6 wk | 28.3% [22.8%, 34.6%] | 0.5% | - |
| block_deal_buy | 5d | 144 | UP | 144 | -0.77% [-2.24%, -0.30%] n=144, 5 wk | 27.1% [20.5%, 34.9%] | 0.5% | - |
| block_deal_buy | 20d | 41 | UP | 41 | -0.76% [-6.38%, +1.57%] n=41, 4 wk | 63.4% [48.1%, 76.4%] | 0.4% | - |
| bulk_deal_buy | 1d | 1063 | UP | 1063 | -1.19% [-2.36%, -0.05%] n=1063, 6 wk | 40.8% [37.9%, 43.8%] | 0.7% | - |
| bulk_deal_buy | 5d | 781 | UP | 781 | -4.44% [-7.70%, +0.65%] n=781, 6 wk | 27.4% [24.4%, 30.6%] | 0.7% | - |
| bulk_deal_buy | 20d | 582 | UP | 582 | -12.13% [-17.49%, -4.05%] n=582, 4 wk | 18.2% [15.3%, 21.6%] | 0.7% | - |
| macro_move | 1d | 51 | hint | 49 | +0.11% [-0.14%, +0.39%] n=49, 6 wk | 57.1% [43.3%, 70.0%] | 0.0% | - |
| macro_move | 5d | 45 | hint | 43 | +0.06% [-0.79%, +0.44%] n=43, 6 wk | 60.5% [45.6%, 73.6%] | 0.0% | - |
| macro_move | 20d | 29 | hint | 27 | +2.53% [+1.46%, +3.19%] n=27, 4 wk | 66.7% [47.8%, 81.4%] | 0.0% | - |
| news_multi_source | 1d | 155 | not in B0 | 0 | - | - | - | 2.4% |
| news_multi_source | 5d | 144 | not in B0 | 0 | - | - | - | 5.5% |
| news_multi_source | 20d | 116 | not in B0 | 0 | - | - | - | 9.8% |
| sast_acquisition | 1d | 27 | UP | 27 | -0.69% [-1.35%, +0.62%] n=27, 6 wk | 48.1% [30.7%, 66.0%] | 0.6% | - |
| sast_acquisition | 5d | 24 | UP | 24 | -1.59% [-7.08%, +2.36%] n=24, 6 wk | 50.0% [31.4%, 68.6%] | 0.6% | - |
| sast_acquisition | 20d | 15 | UP | 15 | -8.72% [-20.72%, -0.72%] n=15, 4 wk | 26.7% [10.9%, 52.0%] | 0.6% | - |
| volume_breakout | 1d | 849 | hint | 849 | -1.12% [-1.24%, -1.01%] n=849, 6 wk | 42.3% [39.0%, 45.6%] | 0.7% | - |
| volume_breakout | 5d | 719 | hint | 719 | -2.89% [-3.78%, -1.51%] n=719, 6 wk | 33.1% [29.8%, 36.6%] | 0.7% | - |
| volume_breakout | 20d | 550 | hint | 550 | -6.73% [-10.78%, -3.81%] n=550, 4 wk | 32.9% [29.1%, 36.9%] | 0.7% | - |
| volume_spurt_notice | 1d | 146 | not in B0 | 0 | - | - | - | 2.2% |
| volume_spurt_notice | 5d | 112 | not in B0 | 0 | - | - | - | 4.8% |
| volume_spurt_notice | 20d | 85 | not in B0 | 0 | - | - | - | 14.3% |

## B0 by liquidity bucket (5d, NSE equities)

| bucket | n | B0 net (95% week-block CI) |
|---|---|---|
| large | 231 | -4.86% [-7.80%, -0.60%] n=231, 6 wk |
| mid | 662 | -1.98% [-4.57%, +0.31%] n=662, 6 wk |
| small | 842 | -3.95% [-5.83%, -0.80%] n=842, 6 wk |
| unknown | 74 | -3.37% [-12.50%, +3.47%] n=74, 4 wk |

## Macro views (calibration only, never playbook evidence)

| market | n | Brier | climatology Brier | skill vs climatology |
|---|---|---|---|---|
| USDINR=X | 1 | 0.194 | 0.130 | -0.486 |
| ALL | 1 | 0.194 | 0.130 | -0.486 |

## Excluded (shown, never counted)

- `agent-20261002T034124Z-001` USDINR=X UP p=0.56: forced by the old step 3b (any market view with p >= 0.55 had to be recorded as a call); not the agent's judgment

## Not in this version

B1 random-matched baseline, calibration map (needs >= 100 graded calls), harm monitor, process flags, F&O list (DOWN calls show tradable = unknown), sector benchmarks and bhavcopy prices (Phase 3).
