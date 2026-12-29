# Scoreboard v2 (shadow) — 2026-12-29 21:31Z

Grader grader_v2.0. Visible weeks only. Holdout weeks are sealed; only their counts are shown.
Net of costs for NSE equities. Excess vs ^NSEI for .NS; raw return otherwise. Entry = decision-day close if before 15:00 IST, else next close. **Small samples: read the confidence intervals, not the means.**

## Coverage

- Flags (opportunities): 7989 total; visible 3842 (graded at 5d 3142, pending 692, ungradeable 8, no instrument 0); holdout 4147 (sealed)
- Decisions: 4 total; visible 1; excluded 1; reaffirm 0
- Macro views: 19 total; visible graded 1

## Champion vs mechanical baseline (B0)

| role | playbook | opportunities | calls | call rate | net / opportunity (95% week-block CI) | net / call | hit rate [Wilson] | Brier | champion − B0 (paired) | NO_CALL reasons |
|---|---|---|---|---|---|---|---|---|---|---|
| (no graded visible decisions yet) | | | | | | | | | | |

## Every flag, by kind: B0 = each flag in its kind's default direction

| kind | horizon | graded | B0 rule | B0 n | B0 net (95% week-block CI) | B0 hit [Wilson] | mean cost | mean abs excess (no B0) |
|---|---|---|---|---|---|---|---|---|
| announcement | 1d | 638 | typed_announcement | 206 | -1.02% [-1.68%, -0.31%] n=206, 7 wk | 42.7% [36.2%, 49.5%] | 0.7% | - |
| announcement | 5d | 546 | typed_announcement | 179 | -2.00% [-4.92%, +0.26%] n=179, 6 wk | 38.0% [31.2%, 45.3%] | 0.7% | - |
| announcement | 20d | 447 | typed_announcement | 148 | -7.56% [-11.58%, -4.33%] n=148, 5 wk | 22.3% [16.3%, 29.7%] | 0.7% | - |
| block_deal_buy | 1d | 232 | UP | 232 | -1.40% [-2.08%, -0.59%] n=232, 7 wk | 28.9% [23.4%, 35.0%] | 0.5% | - |
| block_deal_buy | 5d | 223 | UP | 223 | -0.33% [-1.31%, +0.41%] n=223, 6 wk | 43.0% [36.7%, 49.6%] | 0.5% | - |
| block_deal_buy | 20d | 140 | UP | 140 | +1.21% [-5.98%, +1.94%] n=140, 5 wk | 86.4% [79.8%, 91.1%] | 0.5% | - |
| bulk_deal_buy | 1d | 1210 | UP | 1210 | -1.21% [-2.15%, -0.20%] n=1210, 7 wk | 40.2% [37.5%, 43.0%] | 0.7% | - |
| bulk_deal_buy | 5d | 1068 | UP | 1068 | -0.71% [-7.24%, +4.98%] n=1068, 6 wk | 39.7% [36.8%, 42.7%] | 0.7% | - |
| bulk_deal_buy | 20d | 680 | UP | 680 | -11.71% [-16.36%, -5.06%] n=680, 5 wk | 19.7% [16.9%, 22.9%] | 0.7% | - |
| macro_move | 1d | 54 | hint | 52 | +0.10% [-0.13%, +0.37%] n=52, 6 wk | 57.7% [44.2%, 70.1%] | 0.0% | - |
| macro_move | 5d | 54 | hint | 52 | -0.10% [-0.80%, +0.35%] n=52, 6 wk | 59.6% [46.1%, 71.8%] | 0.0% | - |
| macro_move | 20d | 43 | hint | 41 | +1.70% [+0.43%, +2.85%] n=41, 5 wk | 63.4% [48.1%, 76.4%] | 0.0% | - |
| news_multi_source | 1d | 183 | not in B0 | 0 | - | - | - | 2.4% |
| news_multi_source | 5d | 162 | not in B0 | 0 | - | - | - | 5.3% |
| news_multi_source | 20d | 145 | not in B0 | 0 | - | - | - | 8.9% |
| sast_acquisition | 1d | 27 | UP | 27 | -0.70% [-1.38%, +0.57%] n=27, 6 wk | 48.1% [30.7%, 66.0%] | 0.6% | - |
| sast_acquisition | 5d | 27 | UP | 27 | -2.26% [-7.17%, +0.73%] n=27, 6 wk | 40.7% [24.5%, 59.3%] | 0.6% | - |
| sast_acquisition | 20d | 17 | UP | 17 | -8.82% [-18.18%, -0.25%] n=17, 5 wk | 23.5% [9.6%, 47.3%] | 0.7% | - |
| volume_breakout | 1d | 1009 | hint | 1009 | -1.09% [-1.22%, -0.89%] n=1009, 7 wk | 41.8% [38.8%, 44.9%] | 0.7% | - |
| volume_breakout | 5d | 912 | hint | 912 | -2.63% [-3.62%, -1.42%] n=912, 6 wk | 34.0% [31.0%, 37.1%] | 0.7% | - |
| volume_breakout | 20d | 692 | hint | 692 | -6.33% [-9.98%, -3.87%] n=692, 5 wk | 33.2% [29.8%, 36.8%] | 0.7% | - |
| volume_spurt_notice | 1d | 165 | not in B0 | 0 | - | - | - | 2.2% |
| volume_spurt_notice | 5d | 150 | not in B0 | 0 | - | - | - | 4.8% |
| volume_spurt_notice | 20d | 102 | not in B0 | 0 | - | - | - | 14.1% |

## B0 by liquidity bucket (5d, NSE equities)

| bucket | n | B0 net (95% week-block CI) |
|---|---|---|
| large | 335 | -2.57% [-6.54%, +0.71%] n=335, 6 wk |
| mid | 831 | -1.40% [-4.23%, +0.75%] n=831, 6 wk |
| small | 1200 | -1.35% [-5.74%, +2.91%] n=1200, 6 wk |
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
