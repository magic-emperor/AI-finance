# Scoreboard v2 (shadow) — 2026-12-30 20:52Z

Grader grader_v2.0. Visible weeks only. Holdout weeks are sealed; only their counts are shown.
Net of costs for NSE equities. Excess vs ^NSEI for .NS; raw return otherwise. Entry = decision-day close if before 15:00 IST, else next close. **Small samples: read the confidence intervals, not the means.**

## Coverage

- Flags (opportunities): 8171 total; visible 3842 (graded at 5d 2455, pending 476, ungradeable 911, no instrument 0); holdout 4329 (sealed)
- Decisions: 4 total; visible 1; excluded 1; reaffirm 0
- Macro views: 19 total; visible graded 1

## Champion vs mechanical baseline (B0)

| role | playbook | opportunities | calls | call rate | net / opportunity (95% week-block CI) | net / call | hit rate [Wilson] | Brier | champion − B0 (paired) | NO_CALL reasons |
|---|---|---|---|---|---|---|---|---|---|---|
| (no graded visible decisions yet) | | | | | | | | | | |

## Every flag, by kind: B0 = each flag in its kind's default direction

| kind | horizon | graded | B0 rule | B0 n | B0 net (95% week-block CI) | B0 hit [Wilson] | mean cost | mean abs excess (no B0) |
|---|---|---|---|---|---|---|---|---|
| announcement | 1d | 585 | typed_announcement | 189 | -1.10% [-1.79%, -0.31%] n=189, 7 wk | 40.7% [34.0%, 47.9%] | 0.7% | - |
| announcement | 5d | 466 | typed_announcement | 160 | -2.04% [-4.40%, +0.12%] n=160, 7 wk | 38.1% [31.0%, 45.8%] | 0.7% | - |
| announcement | 20d | 384 | typed_announcement | 131 | -7.56% [-10.98%, -5.04%] n=131, 5 wk | 21.4% [15.2%, 29.2%] | 0.7% | - |
| block_deal_buy | 1d | 159 | UP | 159 | -1.56% [-2.26%, -0.38%] n=159, 7 wk | 25.2% [19.1%, 32.4%] | 0.5% | - |
| block_deal_buy | 5d | 147 | UP | 147 | -0.87% [-3.38%, -0.44%] n=147, 6 wk | 23.8% [17.6%, 31.3%] | 0.5% | - |
| block_deal_buy | 20d | 101 | UP | 101 | +1.16% [-6.15%, +4.66%] n=101, 5 wk | 84.2% [75.8%, 90.0%] | 0.5% | - |
| bulk_deal_buy | 1d | 923 | UP | 923 | -1.31% [-2.14%, -0.39%] n=923, 7 wk | 38.6% [35.5%, 41.8%] | 0.7% | - |
| bulk_deal_buy | 5d | 798 | UP | 798 | -0.73% [-7.32%, +5.98%] n=798, 6 wk | 36.3% [33.1%, 39.7%] | 0.7% | - |
| bulk_deal_buy | 20d | 565 | UP | 565 | -11.19% [-15.98%, -3.54%] n=565, 5 wk | 21.2% [18.1%, 24.8%] | 0.7% | - |
| macro_move | 1d | 54 | hint | 52 | +0.10% [-0.13%, +0.37%] n=52, 6 wk | 57.7% [44.2%, 70.1%] | 0.0% | - |
| macro_move | 5d | 54 | hint | 52 | -0.10% [-0.80%, +0.35%] n=52, 6 wk | 59.6% [46.1%, 71.8%] | 0.0% | - |
| macro_move | 20d | 47 | hint | 45 | +1.45% [+0.10%, +2.85%] n=45, 5 wk | 62.2% [47.6%, 74.9%] | 0.0% | - |
| news_multi_source | 1d | 144 | not in B0 | 0 | - | - | - | 2.6% |
| news_multi_source | 5d | 129 | not in B0 | 0 | - | - | - | 5.4% |
| news_multi_source | 20d | 120 | not in B0 | 0 | - | - | - | 8.7% |
| sast_acquisition | 1d | 19 | UP | 19 | -0.47% [-1.27%, +0.71%] n=19, 5 wk | 52.6% [31.7%, 72.7%] | 0.6% | - |
| sast_acquisition | 5d | 19 | UP | 19 | -3.55% [-7.05%, -1.31%] n=19, 5 wk | 31.6% [15.4%, 54.0%] | 0.6% | - |
| sast_acquisition | 20d | 14 | UP | 14 | -8.50% [-22.49%, +0.74%] n=14, 4 wk | 21.4% [7.6%, 47.6%] | 0.6% | - |
| volume_breakout | 1d | 865 | hint | 865 | -1.02% [-1.13%, -0.93%] n=865, 7 wk | 42.7% [39.4%, 46.0%] | 0.7% | - |
| volume_breakout | 5d | 727 | hint | 727 | -2.70% [-3.68%, -1.51%] n=727, 6 wk | 34.0% [30.6%, 37.5%] | 0.7% | - |
| volume_breakout | 20d | 570 | hint | 570 | -6.10% [-9.77%, -3.31%] n=570, 5 wk | 33.2% [29.4%, 37.1%] | 0.7% | - |
| volume_spurt_notice | 1d | 131 | not in B0 | 0 | - | - | - | 2.1% |
| volume_spurt_notice | 5d | 115 | not in B0 | 0 | - | - | - | 4.8% |
| volume_spurt_notice | 20d | 82 | not in B0 | 0 | - | - | - | 13.5% |

## B0 by liquidity bucket (5d, NSE equities)

| bucket | n | B0 net (95% week-block CI) |
|---|---|---|
| large | 238 | -4.23% [-8.37%, +0.03%] n=238, 7 wk |
| mid | 624 | -1.62% [-3.95%, +0.56%] n=624, 7 wk |
| small | 939 | -1.01% [-5.95%, +4.29%] n=939, 7 wk |
| unknown | 50 | -2.01% [-3.38%, -0.44%] n=50, 4 wk |

## Macro views (calibration only, never playbook evidence)

| market | n | Brier | climatology Brier | skill vs climatology |
|---|---|---|---|---|
| USDINR=X | 1 | 0.194 | 0.130 | -0.486 |
| ALL | 1 | 0.194 | 0.130 | -0.486 |

## Excluded (shown, never counted)

- `agent-20261002T034124Z-001` USDINR=X UP p=0.56: forced by the old step 3b (any market view with p >= 0.55 had to be recorded as a call); not the agent's judgment

## Not in this version

B1 random-matched baseline, calibration map (needs >= 100 graded calls), harm monitor, process flags, F&O list (DOWN calls show tradable = unknown), sector benchmarks and bhavcopy prices (Phase 3).
