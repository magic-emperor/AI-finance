# Scoreboard v2 (shadow) — 2026-12-03 16:50Z

Grader grader_v2.0. Visible weeks only. Holdout weeks are sealed; only their counts are shown.
Net of costs for NSE equities. Excess vs ^NSEI for .NS; raw return otherwise. Entry = decision-day close if before 15:00 IST, else next close. **Small samples: read the confidence intervals, not the means.**

## Coverage

- Flags (opportunities): 5405 total; visible 2438 (graded at 5d 1969, pending 289, ungradeable 180, no instrument 0); holdout 2967 (sealed)
- Decisions: 4 total; visible 1; excluded 1; reaffirm 0
- Macro views: 19 total; visible graded 1

## Champion vs mechanical baseline (B0)

| role | playbook | opportunities | calls | call rate | net / opportunity (95% week-block CI) | net / call | hit rate [Wilson] | Brier | champion − B0 (paired) | NO_CALL reasons |
|---|---|---|---|---|---|---|---|---|---|---|
| (no graded visible decisions yet) | | | | | | | | | | |

## Every flag, by kind: B0 = each flag in its kind's default direction

| kind | horizon | graded | B0 rule | B0 n | B0 net (95% week-block CI) | B0 hit [Wilson] | mean cost | mean abs excess (no B0) |
|---|---|---|---|---|---|---|---|---|
| announcement | 1d | 435 | typed_announcement | 142 | -1.07% [-2.01%, -0.09%] n=142, 5 wk | 39.4% [31.8%, 47.7%] | 0.7% | - |
| announcement | 5d | 396 | typed_announcement | 132 | -2.06% [-5.80%, +1.29%] n=132, 5 wk | 40.2% [32.2%, 48.7%] | 0.7% | - |
| announcement | 20d | 261 | typed_announcement | 88 | -10.36% [-16.29%, -6.58%] n=88, 3 wk | 14.8% [8.8%, 23.7%] | 0.7% | - |
| block_deal_buy | 1d | 148 | UP | 148 | -1.72% [-2.19%, -0.26%] n=148, 5 wk | 27.0% [20.5%, 34.7%] | 0.5% | - |
| block_deal_buy | 5d | 60 | UP | 60 | -1.07% [-2.24%, -0.30%] n=60, 5 wk | 51.7% [39.3%, 63.8%] | 0.4% | - |
| block_deal_buy | 20d | 14 | UP | 14 | -5.63% [-7.45%, -1.17%] n=14, 3 wk | 7.1% [1.3%, 31.5%] | 0.4% | - |
| bulk_deal_buy | 1d | 708 | UP | 708 | -2.02% [-2.47%, -1.44%] n=708, 5 wk | 30.4% [27.1%, 33.9%] | 0.7% | - |
| bulk_deal_buy | 5d | 625 | UP | 625 | -5.81% [-8.30%, -0.46%] n=625, 5 wk | 21.1% [18.1%, 24.5%] | 0.7% | - |
| bulk_deal_buy | 20d | 417 | UP | 417 | -15.44% [-17.76%, -5.32%] n=417, 3 wk | 11.3% [8.6%, 14.7%] | 0.6% | - |
| macro_move | 1d | 47 | hint | 45 | +0.05% [-0.18%, +0.36%] n=45, 5 wk | 57.8% [43.3%, 71.0%] | 0.0% | - |
| macro_move | 5d | 40 | hint | 38 | -0.06% [-0.71%, +0.37%] n=38, 5 wk | 63.2% [47.3%, 76.6%] | 0.0% | - |
| macro_move | 20d | 22 | hint | 20 | +2.71% [+0.87%, +3.25%] n=20, 3 wk | 60.0% [38.7%, 78.1%] | 0.0% | - |
| news_multi_source | 1d | 132 | not in B0 | 0 | - | - | - | 2.2% |
| news_multi_source | 5d | 121 | not in B0 | 0 | - | - | - | 5.1% |
| news_multi_source | 20d | 90 | not in B0 | 0 | - | - | - | 9.3% |
| sast_acquisition | 1d | 18 | UP | 18 | -0.15% [-0.77%, +0.99%] n=18, 5 wk | 55.6% [33.7%, 75.4%] | 0.6% | - |
| sast_acquisition | 5d | 18 | UP | 18 | -4.19% [-8.39%, -0.83%] n=18, 5 wk | 33.3% [16.3%, 56.3%] | 0.6% | - |
| sast_acquisition | 20d | 10 | UP | 10 | -14.96% [-21.63%, -2.35%] n=10, 3 wk | 20.0% [5.7%, 51.0%] | 0.7% | - |
| volume_breakout | 1d | 667 | hint | 667 | -1.18% [-1.28%, -1.04%] n=667, 5 wk | 41.2% [37.6%, 45.0%] | 0.7% | - |
| volume_breakout | 5d | 617 | hint | 617 | -2.89% [-3.75%, -1.33%] n=617, 5 wk | 34.4% [30.7%, 38.2%] | 0.7% | - |
| volume_breakout | 20d | 403 | hint | 403 | -7.22% [-11.93%, -1.88%] n=403, 3 wk | 32.8% [28.4%, 37.5%] | 0.7% | - |
| volume_spurt_notice | 1d | 102 | not in B0 | 0 | - | - | - | 2.2% |
| volume_spurt_notice | 5d | 92 | not in B0 | 0 | - | - | - | 4.9% |
| volume_spurt_notice | 20d | 66 | not in B0 | 0 | - | - | - | 15.4% |

## B0 by liquidity bucket (5d, NSE equities)

| bucket | n | B0 net (95% week-block CI) |
|---|---|---|
| large | 227 | -5.09% [-7.79%, -0.53%] n=227, 5 wk |
| mid | 483 | -3.16% [-5.01%, -0.48%] n=483, 5 wk |
| small | 670 | -4.35% [-5.97%, -0.71%] n=670, 5 wk |
| unknown | 72 | -3.15% [-12.53%, +3.47%] n=72, 4 wk |

## Macro views (calibration only, never playbook evidence)

| market | n | Brier | climatology Brier | skill vs climatology |
|---|---|---|---|---|
| USDINR=X | 1 | 0.194 | 0.130 | -0.486 |
| ALL | 1 | 0.194 | 0.130 | -0.486 |

## Excluded (shown, never counted)

- `agent-20261002T034124Z-001` USDINR=X UP p=0.56: forced by the old step 3b (any market view with p >= 0.55 had to be recorded as a call); not the agent's judgment

## Not in this version

B1 random-matched baseline, calibration map (needs >= 100 graded calls), harm monitor, process flags, F&O list (DOWN calls show tradable = unknown), sector benchmarks and bhavcopy prices (Phase 3).
