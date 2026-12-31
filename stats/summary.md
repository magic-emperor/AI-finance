# Scoreboard v2 (shadow) — 2026-12-31 21:01Z

Grader grader_v2.0. Visible weeks only. Holdout weeks are sealed; only their counts are shown.
Net of costs for NSE equities. Excess vs ^NSEI for .NS; raw return otherwise. Entry = decision-day close if before 15:00 IST, else next close. **Small samples: read the confidence intervals, not the means.**

## Coverage

- Flags (opportunities): 8335 total; visible 3842 (graded at 5d 2603, pending 384, ungradeable 855, no instrument 0); holdout 4493 (sealed)
- Decisions: 4 total; visible 1; excluded 1; reaffirm 0
- Macro views: 19 total; visible graded 1

## Champion vs mechanical baseline (B0)

| role | playbook | opportunities | calls | call rate | net / opportunity (95% week-block CI) | net / call | hit rate [Wilson] | Brier | champion − B0 (paired) | NO_CALL reasons |
|---|---|---|---|---|---|---|---|---|---|---|
| (no graded visible decisions yet) | | | | | | | | | | |

## Every flag, by kind: B0 = each flag in its kind's default direction

| kind | horizon | graded | B0 rule | B0 n | B0 net (95% week-block CI) | B0 hit [Wilson] | mean cost | mean abs excess (no B0) |
|---|---|---|---|---|---|---|---|---|
| announcement | 1d | 546 | typed_announcement | 162 | -0.71% [-1.45%, +0.06%] n=162, 7 wk | 45.1% [37.6%, 52.7%] | 0.7% | - |
| announcement | 5d | 440 | typed_announcement | 141 | -1.92% [-5.27%, +0.45%] n=141, 7 wk | 37.6% [30.0%, 45.8%] | 0.7% | - |
| announcement | 20d | 360 | typed_announcement | 115 | -6.67% [-12.05%, -2.99%] n=115, 5 wk | 27.0% [19.7%, 35.7%] | 0.7% | - |
| block_deal_buy | 1d | 225 | UP | 225 | -1.36% [-2.02%, -0.51%] n=225, 7 wk | 29.3% [23.8%, 35.6%] | 0.5% | - |
| block_deal_buy | 5d | 214 | UP | 214 | -0.14% [-0.60%, +0.50%] n=214, 6 wk | 44.4% [37.9%, 51.1%] | 0.5% | - |
| block_deal_buy | 20d | 141 | UP | 141 | +1.74% [-2.02%, +2.05%] n=141, 5 wk | 91.5% [85.7%, 95.1%] | 0.5% | - |
| bulk_deal_buy | 1d | 973 | UP | 973 | -1.16% [-2.17%, +0.06%] n=973, 7 wk | 38.4% [35.4%, 41.5%] | 0.7% | - |
| bulk_deal_buy | 5d | 876 | UP | 876 | -1.41% [-8.23%, +5.30%] n=876, 7 wk | 34.7% [31.6%, 37.9%] | 0.7% | - |
| bulk_deal_buy | 20d | 604 | UP | 604 | -11.46% [-16.54%, -4.78%] n=604, 5 wk | 19.5% [16.6%, 22.9%] | 0.7% | - |
| macro_move | 1d | 54 | hint | 52 | +0.10% [-0.13%, +0.37%] n=52, 6 wk | 57.7% [44.2%, 70.1%] | 0.0% | - |
| macro_move | 5d | 54 | hint | 52 | -0.10% [-0.80%, +0.35%] n=52, 6 wk | 59.6% [46.1%, 71.8%] | 0.0% | - |
| macro_move | 20d | 47 | hint | 45 | +1.45% [+0.10%, +2.85%] n=45, 5 wk | 62.2% [47.6%, 74.9%] | 0.0% | - |
| news_multi_source | 1d | 134 | not in B0 | 0 | - | - | - | 2.3% |
| news_multi_source | 5d | 123 | not in B0 | 0 | - | - | - | 5.5% |
| news_multi_source | 20d | 110 | not in B0 | 0 | - | - | - | 8.7% |
| sast_acquisition | 1d | 25 | UP | 25 | -0.61% [-1.33%, +0.73%] n=25, 6 wk | 48.0% [30.0%, 66.5%] | 0.6% | - |
| sast_acquisition | 5d | 25 | UP | 25 | -2.18% [-7.31%, +0.74%] n=25, 6 wk | 40.0% [23.4%, 59.3%] | 0.6% | - |
| sast_acquisition | 20d | 15 | UP | 15 | -9.37% [-18.16%, -1.46%] n=15, 5 wk | 20.0% [7.0%, 45.2%] | 0.7% | - |
| volume_breakout | 1d | 849 | hint | 849 | -1.08% [-1.24%, -0.93%] n=849, 7 wk | 41.9% [38.7%, 45.3%] | 0.7% | - |
| volume_breakout | 5d | 749 | hint | 749 | -2.57% [-3.54%, -1.39%] n=749, 7 wk | 34.7% [31.4%, 38.2%] | 0.7% | - |
| volume_breakout | 20d | 568 | hint | 568 | -6.19% [-9.72%, -3.59%] n=568, 5 wk | 32.4% [28.7%, 36.4%] | 0.7% | - |
| volume_spurt_notice | 1d | 135 | not in B0 | 0 | - | - | - | 2.1% |
| volume_spurt_notice | 5d | 122 | not in B0 | 0 | - | - | - | 4.4% |
| volume_spurt_notice | 20d | 86 | not in B0 | 0 | - | - | - | 13.2% |

## B0 by liquidity bucket (5d, NSE equities)

| bucket | n | B0 net (95% week-block CI) |
|---|---|---|
| large | 280 | -3.22% [-7.69%, +0.12%] n=280, 7 wk |
| mid | 685 | -1.93% [-4.63%, +0.10%] n=685, 7 wk |
| small | 984 | -1.09% [-5.80%, +3.87%] n=984, 7 wk |
| unknown | 56 | -4.01% [-15.98%, +8.95%] n=56, 3 wk |

## Macro views (calibration only, never playbook evidence)

| market | n | Brier | climatology Brier | skill vs climatology |
|---|---|---|---|---|
| USDINR=X | 1 | 0.194 | 0.130 | -0.486 |
| ALL | 1 | 0.194 | 0.130 | -0.486 |

## Excluded (shown, never counted)

- `agent-20261002T034124Z-001` USDINR=X UP p=0.56: forced by the old step 3b (any market view with p >= 0.55 had to be recorded as a call); not the agent's judgment

## Not in this version

B1 random-matched baseline, calibration map (needs >= 100 graded calls), harm monitor, process flags, F&O list (DOWN calls show tradable = unknown), sector benchmarks and bhavcopy prices (Phase 3).
