# Scoreboard v2 (shadow) — 2026-12-02 12:38Z

Grader grader_v2.0. Visible weeks only. Holdout weeks are sealed; only their counts are shown.
Net of costs for NSE equities. Excess vs ^NSEI for .NS; raw return otherwise. Entry = decision-day close if before 15:00 IST, else next close. **Small samples: read the confidence intervals, not the means.**

## Coverage

- Flags (opportunities): 5196 total; visible 2438 (graded at 5d 2004, pending 430, ungradeable 4, no instrument 0); holdout 2758 (sealed)
- Decisions: 4 total; visible 1; excluded 1; reaffirm 0
- Macro views: 19 total; visible graded 1

## Champion vs mechanical baseline (B0)

| role | playbook | opportunities | calls | call rate | net / opportunity (95% week-block CI) | net / call | hit rate [Wilson] | Brier | champion − B0 (paired) | NO_CALL reasons |
|---|---|---|---|---|---|---|---|---|---|---|
| (no graded visible decisions yet) | | | | | | | | | | |

## Every flag, by kind: B0 = each flag in its kind's default direction

| kind | horizon | graded | B0 rule | B0 n | B0 net (95% week-block CI) | B0 hit [Wilson] | mean cost | mean abs excess (no B0) |
|---|---|---|---|---|---|---|---|---|
| announcement | 1d | 467 | typed_announcement | 153 | -1.12% [-2.04%, -0.18%] n=153, 5 wk | 39.9% [32.5%, 47.8%] | 0.7% | - |
| announcement | 5d | 401 | typed_announcement | 132 | -2.32% [-6.00%, +1.27%] n=132, 5 wk | 36.4% [28.7%, 44.8%] | 0.7% | - |
| announcement | 20d | 281 | typed_announcement | 95 | -9.43% [-16.36%, -4.22%] n=95, 3 wk | 17.9% [11.5%, 26.8%] | 0.7% | - |
| block_deal_buy | 1d | 148 | UP | 148 | -1.72% [-2.19%, -0.26%] n=148, 5 wk | 27.0% [20.5%, 34.7%] | 0.5% | - |
| block_deal_buy | 5d | 44 | UP | 44 | -0.91% [-2.48%, +0.35%] n=44, 5 wk | 65.9% [51.1%, 78.1%] | 0.4% | - |
| block_deal_buy | 20d | 14 | UP | 14 | -5.63% [-7.45%, -1.17%] n=14, 3 wk | 7.1% [1.3%, 31.5%] | 0.4% | - |
| bulk_deal_buy | 1d | 772 | UP | 772 | -1.98% [-2.45%, -1.34%] n=772, 5 wk | 32.6% [29.4%, 36.0%] | 0.7% | - |
| bulk_deal_buy | 5d | 644 | UP | 644 | -6.29% [-8.59%, -1.39%] n=644, 5 wk | 18.0% [15.2%, 21.2%] | 0.7% | - |
| bulk_deal_buy | 20d | 457 | UP | 457 | -15.55% [-18.12%, -8.98%] n=457, 3 wk | 11.2% [8.6%, 14.4%] | 0.6% | - |
| macro_move | 1d | 47 | hint | 45 | +0.05% [-0.18%, +0.36%] n=45, 5 wk | 57.8% [43.3%, 71.0%] | 0.0% | - |
| macro_move | 5d | 37 | hint | 35 | -0.20% [-0.91%, +0.28%] n=35, 5 wk | 60.0% [43.6%, 74.4%] | 0.0% | - |
| macro_move | 20d | 22 | hint | 20 | +2.71% [+0.87%, +3.25%] n=20, 3 wk | 60.0% [38.7%, 78.1%] | 0.0% | - |
| news_multi_source | 1d | 152 | not in B0 | 0 | - | - | - | 2.4% |
| news_multi_source | 5d | 131 | not in B0 | 0 | - | - | - | 5.3% |
| news_multi_source | 20d | 104 | not in B0 | 0 | - | - | - | 10.0% |
| sast_acquisition | 1d | 18 | UP | 18 | -0.15% [-0.77%, +0.99%] n=18, 5 wk | 55.6% [33.7%, 75.4%] | 0.6% | - |
| sast_acquisition | 5d | 18 | UP | 18 | -4.19% [-8.39%, -0.83%] n=18, 5 wk | 33.3% [16.3%, 56.3%] | 0.6% | - |
| sast_acquisition | 20d | 10 | UP | 10 | -14.96% [-21.63%, -2.35%] n=10, 3 wk | 20.0% [5.7%, 51.0%] | 0.7% | - |
| volume_breakout | 1d | 721 | hint | 721 | -1.18% [-1.26%, -1.08%] n=721, 5 wk | 42.3% [38.7%, 45.9%] | 0.7% | - |
| volume_breakout | 5d | 635 | hint | 635 | -3.17% [-3.93%, -1.64%] n=635, 5 wk | 32.6% [29.1%, 36.3%] | 0.7% | - |
| volume_breakout | 20d | 435 | hint | 435 | -7.64% [-12.15%, -3.94%] n=435, 3 wk | 32.2% [28.0%, 36.7%] | 0.7% | - |
| volume_spurt_notice | 1d | 108 | not in B0 | 0 | - | - | - | 2.2% |
| volume_spurt_notice | 5d | 94 | not in B0 | 0 | - | - | - | 5.2% |
| volume_spurt_notice | 20d | 68 | not in B0 | 0 | - | - | - | 15.4% |

## B0 by liquidity bucket (5d, NSE equities)

| bucket | n | B0 net (95% week-block CI) |
|---|---|---|
| large | 222 | -5.30% [-8.06%, -1.03%] n=222, 5 wk |
| mid | 467 | -3.37% [-4.90%, -0.39%] n=467, 5 wk |
| small | 709 | -4.91% [-6.47%, -1.57%] n=709, 5 wk |
| unknown | 75 | -3.32% [-12.50%, +3.38%] n=75, 4 wk |

## Macro views (calibration only, never playbook evidence)

| market | n | Brier | climatology Brier | skill vs climatology |
|---|---|---|---|---|
| USDINR=X | 1 | 0.194 | 0.130 | -0.486 |
| ALL | 1 | 0.194 | 0.130 | -0.486 |

## Excluded (shown, never counted)

- `agent-20261002T034124Z-001` USDINR=X UP p=0.56: forced by the old step 3b (any market view with p >= 0.55 had to be recorded as a call); not the agent's judgment

## Not in this version

B1 random-matched baseline, calibration map (needs >= 100 graded calls), harm monitor, process flags, F&O list (DOWN calls show tradable = unknown), sector benchmarks and bhavcopy prices (Phase 3).
