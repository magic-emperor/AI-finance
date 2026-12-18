# Scoreboard v2 (shadow) — 2026-12-18 19:14Z

Grader grader_v2.0. Visible weeks only. Holdout weeks are sealed; only their counts are shown.
Net of costs for NSE equities. Excess vs ^NSEI for .NS; raw return otherwise. Entry = decision-day close if before 15:00 IST, else next close. **Small samples: read the confidence intervals, not the means.**

## Coverage

- Flags (opportunities): 7096 total; visible 3218 (graded at 5d 2500, pending 287, ungradeable 431, no instrument 0); holdout 3878 (sealed)
- Decisions: 4 total; visible 1; excluded 1; reaffirm 0
- Macro views: 19 total; visible graded 1

## Champion vs mechanical baseline (B0)

| role | playbook | opportunities | calls | call rate | net / opportunity (95% week-block CI) | net / call | hit rate [Wilson] | Brier | champion − B0 (paired) | NO_CALL reasons |
|---|---|---|---|---|---|---|---|---|---|---|
| (no graded visible decisions yet) | | | | | | | | | | |

## Every flag, by kind: B0 = each flag in its kind's default direction

| kind | horizon | graded | B0 rule | B0 n | B0 net (95% week-block CI) | B0 hit [Wilson] | mean cost | mean abs excess (no B0) |
|---|---|---|---|---|---|---|---|---|
| announcement | 1d | 468 | typed_announcement | 161 | -0.93% [-1.77%, -0.12%] n=161, 6 wk | 44.1% [36.7%, 51.8%] | 0.7% | - |
| announcement | 5d | 443 | typed_announcement | 149 | -2.59% [-5.92%, +0.12%] n=149, 6 wk | 36.2% [29.0%, 44.2%] | 0.7% | - |
| announcement | 20d | 287 | typed_announcement | 105 | -9.39% [-14.69%, -5.74%] n=105, 4 wk | 18.1% [11.9%, 26.5%] | 0.7% | - |
| block_deal_buy | 1d | 216 | UP | 216 | -1.42% [-2.12%, -0.53%] n=216, 6 wk | 29.2% [23.5%, 35.6%] | 0.5% | - |
| block_deal_buy | 5d | 162 | UP | 162 | -0.99% [-2.51%, -0.55%] n=162, 6 wk | 23.5% [17.6%, 30.5%] | 0.5% | - |
| block_deal_buy | 20d | 38 | UP | 38 | -1.88% [-6.38%, +0.19%] n=38, 4 wk | 60.5% [44.7%, 74.4%] | 0.4% | - |
| bulk_deal_buy | 1d | 987 | UP | 987 | -1.08% [-2.32%, +0.16%] n=987, 6 wk | 41.0% [38.0%, 44.1%] | 0.7% | - |
| bulk_deal_buy | 5d | 859 | UP | 859 | -1.88% [-7.75%, +5.12%] n=859, 6 wk | 34.7% [31.6%, 37.9%] | 0.7% | - |
| bulk_deal_buy | 20d | 527 | UP | 527 | -11.51% [-17.07%, -2.97%] n=527, 4 wk | 19.0% [15.9%, 22.5%] | 0.7% | - |
| macro_move | 1d | 46 | hint | 44 | +0.09% [-0.16%, +0.38%] n=44, 6 wk | 56.8% [42.2%, 70.3%] | 0.0% | - |
| macro_move | 5d | 42 | hint | 40 | -0.03% [-0.83%, +0.40%] n=40, 6 wk | 57.5% [42.2%, 71.5%] | 0.0% | - |
| macro_move | 20d | 27 | hint | 25 | +2.54% [+0.96%, +3.45%] n=25, 4 wk | 68.0% [48.4%, 82.8%] | 0.0% | - |
| news_multi_source | 1d | 134 | not in B0 | 0 | - | - | - | 2.4% |
| news_multi_source | 5d | 126 | not in B0 | 0 | - | - | - | 5.5% |
| news_multi_source | 20d | 103 | not in B0 | 0 | - | - | - | 9.8% |
| sast_acquisition | 1d | 27 | UP | 27 | -0.86% [-1.43%, +0.38%] n=27, 6 wk | 48.1% [30.7%, 66.0%] | 0.6% | - |
| sast_acquisition | 5d | 27 | UP | 27 | -1.70% [-6.34%, +0.75%] n=27, 6 wk | 44.4% [27.6%, 62.7%] | 0.6% | - |
| sast_acquisition | 20d | 15 | UP | 15 | -6.82% [-15.96%, -0.72%] n=15, 4 wk | 26.7% [10.9%, 52.0%] | 0.7% | - |
| volume_breakout | 1d | 780 | hint | 780 | -1.10% [-1.15%, -1.02%] n=780, 6 wk | 42.1% [38.6%, 45.5%] | 0.7% | - |
| volume_breakout | 5d | 727 | hint | 727 | -2.65% [-3.57%, -1.31%] n=727, 6 wk | 34.7% [31.3%, 38.2%] | 0.7% | - |
| volume_breakout | 20d | 502 | hint | 502 | -6.40% [-9.75%, -3.60%] n=502, 4 wk | 32.9% [28.9%, 37.1%] | 0.7% | - |
| volume_spurt_notice | 1d | 123 | not in B0 | 0 | - | - | - | 2.3% |
| volume_spurt_notice | 5d | 114 | not in B0 | 0 | - | - | - | 4.8% |
| volume_spurt_notice | 20d | 70 | not in B0 | 0 | - | - | - | 14.3% |

## B0 by liquidity bucket (5d, NSE equities)

| bucket | n | B0 net (95% week-block CI) |
|---|---|---|
| large | 250 | -4.43% [-7.60%, -0.21%] n=250, 6 wk |
| mid | 679 | -1.36% [-3.97%, +0.70%] n=679, 6 wk |
| small | 930 | -1.87% [-5.95%, +3.21%] n=930, 6 wk |
| unknown | 65 | -5.46% [-12.46%, -0.92%] n=65, 4 wk |

## Macro views (calibration only, never playbook evidence)

| market | n | Brier | climatology Brier | skill vs climatology |
|---|---|---|---|---|
| USDINR=X | 1 | 0.194 | 0.130 | -0.486 |
| ALL | 1 | 0.194 | 0.130 | -0.486 |

## Excluded (shown, never counted)

- `agent-20261002T034124Z-001` USDINR=X UP p=0.56: forced by the old step 3b (any market view with p >= 0.55 had to be recorded as a call); not the agent's judgment

## Not in this version

B1 random-matched baseline, calibration map (needs >= 100 graded calls), harm monitor, process flags, F&O list (DOWN calls show tradable = unknown), sector benchmarks and bhavcopy prices (Phase 3).
