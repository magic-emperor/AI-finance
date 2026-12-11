# Scoreboard v2 (shadow) — 2026-12-11 07:16Z

Grader grader_v2.0. Visible weeks only. Holdout weeks are sealed; only their counts are shown.
Net of costs for NSE equities. Excess vs ^NSEI for .NS; raw return otherwise. Entry = decision-day close if before 15:00 IST, else next close. **Small samples: read the confidence intervals, not the means.**

## Coverage

- Flags (opportunities): 6215 total; visible 3100 (graded at 5d 2175, pending 664, ungradeable 261, no instrument 0); holdout 3115 (sealed)
- Decisions: 4 total; visible 1; excluded 1; reaffirm 0
- Macro views: 19 total; visible graded 1

## Champion vs mechanical baseline (B0)

| role | playbook | opportunities | calls | call rate | net / opportunity (95% week-block CI) | net / call | hit rate [Wilson] | Brier | champion − B0 (paired) | NO_CALL reasons |
|---|---|---|---|---|---|---|---|---|---|---|
| (no graded visible decisions yet) | | | | | | | | | | |

## Every flag, by kind: B0 = each flag in its kind's default direction

| kind | horizon | graded | B0 rule | B0 n | B0 net (95% week-block CI) | B0 hit [Wilson] | mean cost | mean abs excess (no B0) |
|---|---|---|---|---|---|---|---|---|
| announcement | 1d | 444 | typed_announcement | 141 | -1.16% [-2.09%, -0.04%] n=141, 6 wk | 39.0% [31.3%, 47.2%] | 0.7% | - |
| announcement | 5d | 417 | typed_announcement | 136 | -2.24% [-5.43%, +0.79%] n=136, 5 wk | 36.8% [29.1%, 45.1%] | 0.7% | - |
| announcement | 20d | 268 | typed_announcement | 90 | -7.87% [-13.42%, -3.54%] n=90, 4 wk | 20.0% [13.0%, 29.4%] | 0.6% | - |
| block_deal_buy | 1d | 136 | UP | 136 | -1.65% [-2.07%, -0.32%] n=136, 6 wk | 29.4% [22.4%, 37.6%] | 0.5% | - |
| block_deal_buy | 5d | 133 | UP | 133 | -0.46% [-0.70%, -0.30%] n=133, 5 wk | 29.3% [22.3%, 37.6%] | 0.5% | - |
| block_deal_buy | 20d | 14 | UP | 14 | -1.29% [-4.93%, +6.54%] n=14, 4 wk | 14.3% [4.0%, 39.9%] | 0.4% | - |
| bulk_deal_buy | 1d | 747 | UP | 747 | -1.62% [-2.45%, -0.20%] n=747, 6 wk | 35.7% [32.4%, 39.2%] | 0.7% | - |
| bulk_deal_buy | 5d | 670 | UP | 670 | -4.72% [-8.13%, +0.02%] n=670, 5 wk | 27.3% [24.1%, 30.8%] | 0.7% | - |
| bulk_deal_buy | 20d | 384 | UP | 384 | -14.88% [-17.23%, -7.11%] n=384, 4 wk | 13.3% [10.2%, 17.0%] | 0.6% | - |
| macro_move | 1d | 48 | hint | 46 | +0.05% [-0.18%, +0.34%] n=46, 6 wk | 56.5% [42.2%, 69.8%] | 0.0% | - |
| macro_move | 5d | 47 | hint | 45 | +0.07% [-0.57%, +0.45%] n=45, 5 wk | 60.0% [45.5%, 73.0%] | 0.0% | - |
| macro_move | 20d | 29 | hint | 27 | +2.41% [+1.47%, +3.07%] n=27, 4 wk | 66.7% [47.8%, 81.4%] | 0.0% | - |
| news_multi_source | 1d | 138 | not in B0 | 0 | - | - | - | 2.5% |
| news_multi_source | 5d | 138 | not in B0 | 0 | - | - | - | 5.3% |
| news_multi_source | 20d | 98 | not in B0 | 0 | - | - | - | 9.8% |
| sast_acquisition | 1d | 26 | UP | 26 | -0.72% [-1.46%, +0.57%] n=26, 6 wk | 46.2% [28.8%, 64.5%] | 0.6% | - |
| sast_acquisition | 5d | 17 | UP | 17 | -4.54% [-8.39%, -1.12%] n=17, 5 wk | 29.4% [13.3%, 53.1%] | 0.7% | - |
| sast_acquisition | 20d | 10 | UP | 10 | -14.96% [-21.63%, -2.35%] n=10, 3 wk | 20.0% [5.7%, 51.0%] | 0.7% | - |
| volume_breakout | 1d | 715 | hint | 715 | -1.08% [-1.21%, -0.78%] n=715, 6 wk | 42.5% [38.9%, 46.2%] | 0.7% | - |
| volume_breakout | 5d | 656 | hint | 656 | -2.82% [-3.73%, -1.33%] n=656, 5 wk | 34.9% [31.4%, 38.6%] | 0.7% | - |
| volume_breakout | 20d | 423 | hint | 423 | -7.46% [-11.54%, -3.81%] n=423, 4 wk | 31.9% [27.7%, 36.5%] | 0.7% | - |
| volume_spurt_notice | 1d | 110 | not in B0 | 0 | - | - | - | 2.2% |
| volume_spurt_notice | 5d | 97 | not in B0 | 0 | - | - | - | 4.9% |
| volume_spurt_notice | 20d | 71 | not in B0 | 0 | - | - | - | 15.6% |

## B0 by liquidity bucket (5d, NSE equities)

| bucket | n | B0 net (95% week-block CI) |
|---|---|---|
| large | 209 | -4.39% [-7.39%, -0.28%] n=209, 5 wk |
| mid | 620 | -2.14% [-5.03%, +0.44%] n=620, 5 wk |
| small | 740 | -4.32% [-6.25%, -1.32%] n=740, 5 wk |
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
