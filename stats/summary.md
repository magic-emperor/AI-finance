# Scoreboard v2 (shadow) — 2026-12-17 19:17Z

Grader grader_v2.0. Visible weeks only. Holdout weeks are sealed; only their counts are shown.
Net of costs for NSE equities. Excess vs ^NSEI for .NS; raw return otherwise. Entry = decision-day close if before 15:00 IST, else next close. **Small samples: read the confidence intervals, not the means.**

## Coverage

- Flags (opportunities): 6946 total; visible 3218 (graded at 5d 2456, pending 458, ungradeable 304, no instrument 0); holdout 3728 (sealed)
- Decisions: 4 total; visible 1; excluded 1; reaffirm 0
- Macro views: 19 total; visible graded 1

## Champion vs mechanical baseline (B0)

| role | playbook | opportunities | calls | call rate | net / opportunity (95% week-block CI) | net / call | hit rate [Wilson] | Brier | champion − B0 (paired) | NO_CALL reasons |
|---|---|---|---|---|---|---|---|---|---|---|
| (no graded visible decisions yet) | | | | | | | | | | |

## Every flag, by kind: B0 = each flag in its kind's default direction

| kind | horizon | graded | B0 rule | B0 n | B0 net (95% week-block CI) | B0 hit [Wilson] | mean cost | mean abs excess (no B0) |
|---|---|---|---|---|---|---|---|---|
| announcement | 1d | 501 | typed_announcement | 174 | -1.09% [-1.91%, -0.25%] n=174, 6 wk | 42.5% [35.4%, 50.0%] | 0.7% | - |
| announcement | 5d | 457 | typed_announcement | 156 | -2.34% [-5.86%, +0.31%] n=156, 6 wk | 35.9% [28.8%, 43.7%] | 0.7% | - |
| announcement | 20d | 319 | typed_announcement | 113 | -8.91% [-14.32%, -5.26%] n=113, 4 wk | 19.5% [13.2%, 27.7%] | 0.7% | - |
| block_deal_buy | 1d | 217 | UP | 217 | -1.36% [-2.08%, -0.44%] n=217, 6 wk | 30.4% [24.7%, 36.8%] | 0.5% | - |
| block_deal_buy | 5d | 146 | UP | 146 | -0.45% [-0.72%, +2.74%] n=146, 6 wk | 26.7% [20.2%, 34.4%] | 0.5% | - |
| block_deal_buy | 20d | 39 | UP | 39 | +0.64% [-2.46%, +1.65%] n=39, 4 wk | 66.7% [51.0%, 79.4%] | 0.4% | - |
| bulk_deal_buy | 1d | 985 | UP | 985 | -1.34% [-2.45%, -0.19%] n=985, 6 wk | 36.3% [33.4%, 39.4%] | 0.7% | - |
| bulk_deal_buy | 5d | 782 | UP | 782 | -4.20% [-7.69%, +1.04%] n=782, 6 wk | 29.4% [26.3%, 32.7%] | 0.7% | - |
| bulk_deal_buy | 20d | 557 | UP | 557 | -12.95% [-17.25%, -5.48%] n=557, 4 wk | 14.7% [12.0%, 17.9%] | 0.7% | - |
| macro_move | 1d | 54 | hint | 52 | +0.10% [-0.13%, +0.37%] n=52, 6 wk | 57.7% [44.2%, 70.1%] | 0.0% | - |
| macro_move | 5d | 48 | hint | 46 | +0.04% [-0.68%, +0.42%] n=46, 6 wk | 58.7% [44.3%, 71.7%] | 0.0% | - |
| macro_move | 20d | 32 | hint | 30 | +2.29% [+1.40%, +3.07%] n=30, 4 wk | 66.7% [48.8%, 80.8%] | 0.0% | - |
| news_multi_source | 1d | 148 | not in B0 | 0 | - | - | - | 2.4% |
| news_multi_source | 5d | 140 | not in B0 | 0 | - | - | - | 5.7% |
| news_multi_source | 20d | 113 | not in B0 | 0 | - | - | - | 10.1% |
| sast_acquisition | 1d | 27 | UP | 27 | -0.59% [-1.34%, +0.69%] n=27, 6 wk | 51.9% [34.0%, 69.3%] | 0.6% | - |
| sast_acquisition | 5d | 27 | UP | 27 | -1.75% [-6.51%, +0.75%] n=27, 6 wk | 44.4% [27.6%, 62.7%] | 0.6% | - |
| sast_acquisition | 20d | 15 | UP | 15 | -8.20% [-19.42%, -0.72%] n=15, 4 wk | 26.7% [10.9%, 52.0%] | 0.6% | - |
| volume_breakout | 1d | 838 | hint | 838 | -1.15% [-1.31%, -1.04%] n=838, 6 wk | 41.8% [38.5%, 45.1%] | 0.7% | - |
| volume_breakout | 5d | 747 | hint | 747 | -2.77% [-3.61%, -1.52%] n=747, 6 wk | 34.5% [31.2%, 38.0%] | 0.7% | - |
| volume_breakout | 20d | 553 | hint | 553 | -6.56% [-10.66%, -3.38%] n=553, 4 wk | 33.1% [29.3%, 37.1%] | 0.7% | - |
| volume_spurt_notice | 1d | 136 | not in B0 | 0 | - | - | - | 2.3% |
| volume_spurt_notice | 5d | 109 | not in B0 | 0 | - | - | - | 4.8% |
| volume_spurt_notice | 20d | 81 | not in B0 | 0 | - | - | - | 14.1% |

## B0 by liquidity bucket (5d, NSE equities)

| bucket | n | B0 net (95% week-block CI) |
|---|---|---|
| large | 220 | -4.89% [-8.13%, -0.28%] n=220, 6 wk |
| mid | 688 | -2.24% [-4.57%, -0.15%] n=688, 6 wk |
| small | 894 | -3.37% [-5.60%, -0.23%] n=894, 6 wk |
| unknown | 56 | -3.71% [-15.54%, +4.02%] n=56, 4 wk |

## Macro views (calibration only, never playbook evidence)

| market | n | Brier | climatology Brier | skill vs climatology |
|---|---|---|---|---|
| USDINR=X | 1 | 0.194 | 0.130 | -0.486 |
| ALL | 1 | 0.194 | 0.130 | -0.486 |

## Excluded (shown, never counted)

- `agent-20261002T034124Z-001` USDINR=X UP p=0.56: forced by the old step 3b (any market view with p >= 0.55 had to be recorded as a call); not the agent's judgment

## Not in this version

B1 random-matched baseline, calibration map (needs >= 100 graded calls), harm monitor, process flags, F&O list (DOWN calls show tradable = unknown), sector benchmarks and bhavcopy prices (Phase 3).
