# Scoreboard v2 (shadow) — 2026-12-01 05:00Z

Grader grader_v2.0. Visible weeks only. Holdout weeks are sealed; only their counts are shown.
Net of costs for NSE equities. Excess vs ^NSEI for .NS; raw return otherwise. Entry = decision-day close if before 15:00 IST, else next close. **Small samples: read the confidence intervals, not the means.**

## Coverage

- Flags (opportunities): 5057 total; visible 2438 (graded at 5d 1856, pending 578, ungradeable 4, no instrument 0); holdout 2619 (sealed)
- Decisions: 4 total; visible 1; excluded 1; reaffirm 0
- Macro views: 19 total; visible graded 1

## Champion vs mechanical baseline (B0)

| role | playbook | opportunities | calls | call rate | net / opportunity (95% week-block CI) | net / call | hit rate [Wilson] | Brier | champion − B0 (paired) | NO_CALL reasons |
|---|---|---|---|---|---|---|---|---|---|---|
| (no graded visible decisions yet) | | | | | | | | | | |

## Every flag, by kind: B0 = each flag in its kind's default direction

| kind | horizon | graded | B0 rule | B0 n | B0 net (95% week-block CI) | B0 hit [Wilson] | mean cost | mean abs excess (no B0) |
|---|---|---|---|---|---|---|---|---|
| announcement | 1d | 435 | typed_announcement | 145 | -1.05% [-2.03%, -0.05%] n=145, 5 wk | 40.0% [32.4%, 48.1%] | 0.7% | - |
| announcement | 5d | 348 | typed_announcement | 116 | -2.97% [-7.14%, +0.85%] n=116, 4 wk | 32.8% [24.9%, 41.7%] | 0.7% | - |
| announcement | 20d | 234 | typed_announcement | 85 | -9.94% [-16.36%, -3.85%] n=85, 3 wk | 16.5% [10.1%, 25.8%] | 0.7% | - |
| block_deal_buy | 1d | 60 | UP | 60 | -0.99% [-2.19%, -0.26%] n=60, 5 wk | 46.7% [34.6%, 59.1%] | 0.4% | - |
| block_deal_buy | 5d | 41 | UP | 41 | -0.99% [-2.75%, +0.29%] n=41, 4 wk | 63.4% [48.1%, 76.4%] | 0.4% | - |
| block_deal_buy | 20d | 6 | UP | 6 | -10.82% [-40.27%, -1.17%] n=6, 3 wk | 16.7% [3.0%, 56.4%] | 0.5% | - |
| bulk_deal_buy | 1d | 724 | UP | 724 | -2.15% [-2.52%, -1.55%] n=724, 5 wk | 32.0% [28.7%, 35.5%] | 0.7% | - |
| bulk_deal_buy | 5d | 612 | UP | 612 | -6.80% [-8.98%, -2.51%] n=612, 4 wk | 15.2% [12.6%, 18.3%] | 0.7% | - |
| bulk_deal_buy | 20d | 389 | UP | 389 | -16.39% [-18.12%, -8.98%] n=389, 3 wk | 9.5% [7.0%, 12.8%] | 0.7% | - |
| macro_move | 1d | 43 | hint | 41 | +0.09% [-0.16%, +0.36%] n=41, 5 wk | 61.0% [45.7%, 74.3%] | 0.0% | - |
| macro_move | 5d | 32 | hint | 30 | -0.12% [-0.95%, +0.45%] n=30, 4 wk | 63.3% [45.5%, 78.1%] | 0.0% | - |
| macro_move | 20d | 20 | hint | 18 | +2.05% [-0.59%, +3.25%] n=18, 3 wk | 55.6% [33.7%, 75.4%] | 0.0% | - |
| news_multi_source | 1d | 146 | not in B0 | 0 | - | - | - | 2.4% |
| news_multi_source | 5d | 123 | not in B0 | 0 | - | - | - | 5.5% |
| news_multi_source | 20d | 94 | not in B0 | 0 | - | - | - | 9.9% |
| sast_acquisition | 1d | 18 | UP | 18 | -0.15% [-0.77%, +0.99%] n=18, 5 wk | 55.6% [33.7%, 75.4%] | 0.6% | - |
| sast_acquisition | 5d | 16 | UP | 16 | -4.54% [-9.40%, -0.77%] n=16, 4 wk | 31.2% [14.2%, 55.6%] | 0.7% | - |
| sast_acquisition | 20d | 8 | UP | 8 | -14.51% [-21.85%, -2.35%] n=8, 3 wk | 25.0% [7.1%, 59.1%] | 0.7% | - |
| volume_breakout | 1d | 682 | hint | 682 | -1.23% [-1.45%, -1.08%] n=682, 5 wk | 41.6% [38.0%, 45.4%] | 0.7% | - |
| volume_breakout | 5d | 595 | hint | 595 | -3.31% [-4.10%, -2.05%] n=595, 4 wk | 32.3% [28.6%, 36.1%] | 0.7% | - |
| volume_breakout | 20d | 341 | hint | 341 | -9.14% [-12.15%, -3.94%] n=341, 3 wk | 27.6% [23.1%, 32.5%] | 0.7% | - |
| volume_spurt_notice | 1d | 100 | not in B0 | 0 | - | - | - | 2.1% |
| volume_spurt_notice | 5d | 89 | not in B0 | 0 | - | - | - | 5.4% |
| volume_spurt_notice | 20d | 68 | not in B0 | 0 | - | - | - | 15.4% |

## B0 by liquidity bucket (5d, NSE equities)

| bucket | n | B0 net (95% week-block CI) |
|---|---|---|
| large | 209 | -5.65% [-8.30%, -1.55%] n=209, 4 wk |
| mid | 440 | -3.87% [-5.29%, -1.95%] n=440, 4 wk |
| small | 656 | -5.26% [-6.67%, -2.53%] n=656, 4 wk |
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
