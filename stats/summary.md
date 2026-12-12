# Scoreboard v2 (shadow) — 2026-12-12 07:12Z

Grader grader_v2.0. Visible weeks only. Holdout weeks are sealed; only their counts are shown.
Net of costs for NSE equities. Excess vs ^NSEI for .NS; raw return otherwise. Entry = decision-day close if before 15:00 IST, else next close. **Small samples: read the confidence intervals, not the means.**

## Coverage

- Flags (opportunities): 6333 total; visible 3218 (graded at 5d 2039, pending 697, ungradeable 482, no instrument 0); holdout 3115 (sealed)
- Decisions: 4 total; visible 1; excluded 1; reaffirm 0
- Macro views: 19 total; visible graded 1

## Champion vs mechanical baseline (B0)

| role | playbook | opportunities | calls | call rate | net / opportunity (95% week-block CI) | net / call | hit rate [Wilson] | Brier | champion − B0 (paired) | NO_CALL reasons |
|---|---|---|---|---|---|---|---|---|---|---|
| (no graded visible decisions yet) | | | | | | | | | | |

## Every flag, by kind: B0 = each flag in its kind's default direction

| kind | horizon | graded | B0 rule | B0 n | B0 net (95% week-block CI) | B0 hit [Wilson] | mean cost | mean abs excess (no B0) |
|---|---|---|---|---|---|---|---|---|
| announcement | 1d | 451 | typed_announcement | 147 | -1.15% [-2.02%, -0.18%] n=147, 6 wk | 37.4% [30.0%, 45.5%] | 0.7% | - |
| announcement | 5d | 421 | typed_announcement | 140 | -2.21% [-5.68%, +0.85%] n=140, 5 wk | 37.9% [30.2%, 46.1%] | 0.7% | - |
| announcement | 20d | 282 | typed_announcement | 95 | -9.32% [-14.16%, -5.46%] n=95, 4 wk | 17.9% [11.5%, 26.8%] | 0.7% | - |
| block_deal_buy | 1d | 62 | UP | 62 | -0.56% [-2.24%, -0.05%] n=62, 6 wk | 62.9% [50.5%, 73.8%] | 0.4% | - |
| block_deal_buy | 5d | 59 | UP | 59 | -0.35% [-2.78%, +1.01%] n=59, 5 wk | 62.7% [50.0%, 73.9%] | 0.4% | - |
| block_deal_buy | 20d | 13 | UP | 13 | -4.61% [-8.77%, +8.57%] n=13, 4 wk | 7.7% [1.4%, 33.3%] | 0.4% | - |
| bulk_deal_buy | 1d | 764 | UP | 764 | -1.79% [-2.85%, -0.19%] n=764, 6 wk | 33.8% [30.5%, 37.2%] | 0.7% | - |
| bulk_deal_buy | 5d | 650 | UP | 650 | -5.46% [-9.14%, -0.40%] n=650, 5 wk | 25.7% [22.5%, 29.2%] | 0.7% | - |
| bulk_deal_buy | 20d | 411 | UP | 411 | -14.20% [-17.08%, -6.89%] n=411, 4 wk | 13.6% [10.6%, 17.3%] | 0.7% | - |
| macro_move | 1d | 42 | hint | 40 | +0.04% [-0.20%, +0.34%] n=40, 6 wk | 55.0% [39.8%, 69.3%] | 0.0% | - |
| macro_move | 5d | 41 | hint | 39 | -0.00% [-0.66%, +0.46%] n=39, 5 wk | 59.0% [43.4%, 72.9%] | 0.0% | - |
| macro_move | 20d | 27 | hint | 25 | +2.54% [+0.96%, +3.45%] n=25, 4 wk | 68.0% [48.4%, 82.8%] | 0.0% | - |
| news_multi_source | 1d | 122 | not in B0 | 0 | - | - | - | 2.2% |
| news_multi_source | 5d | 121 | not in B0 | 0 | - | - | - | 5.1% |
| news_multi_source | 20d | 93 | not in B0 | 0 | - | - | - | 9.4% |
| sast_acquisition | 1d | 19 | UP | 19 | -0.73% [-1.05%, -0.32%] n=19, 5 wk | 57.9% [36.3%, 76.9%] | 0.7% | - |
| sast_acquisition | 5d | 14 | UP | 14 | -4.24% [-7.50%, -0.98%] n=14, 4 wk | 28.6% [11.7%, 54.6%] | 0.7% | - |
| sast_acquisition | 20d | 7 | UP | 7 | -13.04% [-14.82%, -8.59%] n=7, 2 wk | 14.3% [2.6%, 51.3%] | 0.7% | - |
| volume_breakout | 1d | 710 | hint | 710 | -1.10% [-1.25%, -0.72%] n=710, 6 wk | 43.4% [39.8%, 47.1%] | 0.7% | - |
| volume_breakout | 5d | 633 | hint | 633 | -2.93% [-3.91%, -1.30%] n=633, 5 wk | 34.4% [30.8%, 38.2%] | 0.7% | - |
| volume_breakout | 20d | 420 | hint | 420 | -7.06% [-11.22%, -3.63%] n=420, 4 wk | 33.3% [29.0%, 38.0%] | 0.7% | - |
| volume_spurt_notice | 1d | 113 | not in B0 | 0 | - | - | - | 2.2% |
| volume_spurt_notice | 5d | 100 | not in B0 | 0 | - | - | - | 5.2% |
| volume_spurt_notice | 20d | 68 | not in B0 | 0 | - | - | - | 15.8% |

## B0 by liquidity bucket (5d, NSE equities)

| bucket | n | B0 net (95% week-block CI) |
|---|---|---|
| large | 216 | -5.51% [-8.33%, -1.38%] n=216, 5 wk |
| mid | 486 | -2.11% [-4.78%, +0.76%] n=486, 5 wk |
| small | 739 | -4.56% [-6.60%, -1.50%] n=739, 5 wk |
| unknown | 55 | -3.79% [-15.54%, +4.14%] n=55, 4 wk |

## Macro views (calibration only, never playbook evidence)

| market | n | Brier | climatology Brier | skill vs climatology |
|---|---|---|---|---|
| USDINR=X | 1 | 0.194 | 0.130 | -0.486 |
| ALL | 1 | 0.194 | 0.130 | -0.486 |

## Excluded (shown, never counted)

- `agent-20261002T034124Z-001` USDINR=X UP p=0.56: forced by the old step 3b (any market view with p >= 0.55 had to be recorded as a call); not the agent's judgment

## Not in this version

B1 random-matched baseline, calibration map (needs >= 100 graded calls), harm monitor, process flags, F&O list (DOWN calls show tradable = unknown), sector benchmarks and bhavcopy prices (Phase 3).
