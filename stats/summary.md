# Scoreboard v2 (shadow) — 2026-12-23 20:09Z

Grader grader_v2.0. Visible weeks only. Holdout weeks are sealed; only their counts are shown.
Net of costs for NSE equities. Excess vs ^NSEI for .NS; raw return otherwise. Entry = decision-day close if before 15:00 IST, else next close. **Small samples: read the confidence intervals, not the means.**

## Coverage

- Flags (opportunities): 7492 total; visible 3613 (graded at 5d 2567, pending 380, ungradeable 666, no instrument 0); holdout 3879 (sealed)
- Decisions: 4 total; visible 1; excluded 1; reaffirm 0
- Macro views: 19 total; visible graded 1

## Champion vs mechanical baseline (B0)

| role | playbook | opportunities | calls | call rate | net / opportunity (95% week-block CI) | net / call | hit rate [Wilson] | Brier | champion − B0 (paired) | NO_CALL reasons |
|---|---|---|---|---|---|---|---|---|---|---|
| (no graded visible decisions yet) | | | | | | | | | | |

## Every flag, by kind: B0 = each flag in its kind's default direction

| kind | horizon | graded | B0 rule | B0 n | B0 net (95% week-block CI) | B0 hit [Wilson] | mean cost | mean abs excess (no B0) |
|---|---|---|---|---|---|---|---|---|
| announcement | 1d | 461 | typed_announcement | 144 | -1.09% [-1.86%, -0.34%] n=144, 6 wk | 41.0% [33.3%, 49.1%] | 0.7% | - |
| announcement | 5d | 461 | typed_announcement | 144 | -2.36% [-5.12%, -0.20%] n=144, 6 wk | 36.8% [29.4%, 44.9%] | 0.7% | - |
| announcement | 20d | 286 | typed_announcement | 89 | -9.25% [-12.78%, -6.71%] n=89, 4 wk | 14.6% [8.7%, 23.4%] | 0.7% | - |
| block_deal_buy | 1d | 221 | UP | 221 | -1.41% [-2.14%, -0.48%] n=221, 6 wk | 29.0% [23.4%, 35.3%] | 0.5% | - |
| block_deal_buy | 5d | 221 | UP | 221 | -0.39% [-1.34%, +0.41%] n=221, 6 wk | 42.5% [36.2%, 49.1%] | 0.5% | - |
| block_deal_buy | 20d | 41 | UP | 41 | -0.76% [-6.38%, +1.57%] n=41, 4 wk | 63.4% [48.1%, 76.4%] | 0.4% | - |
| bulk_deal_buy | 1d | 789 | UP | 789 | -1.27% [-2.24%, -0.32%] n=789, 6 wk | 38.4% [35.1%, 41.8%] | 0.7% | - |
| bulk_deal_buy | 5d | 789 | UP | 789 | -0.59% [-7.04%, +5.53%] n=789, 6 wk | 36.5% [33.2%, 39.9%] | 0.7% | - |
| bulk_deal_buy | 20d | 425 | UP | 425 | -12.23% [-16.15%, -6.05%] n=425, 4 wk | 16.7% [13.5%, 20.5%] | 0.7% | - |
| macro_move | 1d | 46 | hint | 44 | +0.09% [-0.16%, +0.38%] n=44, 6 wk | 56.8% [42.2%, 70.3%] | 0.0% | - |
| macro_move | 5d | 46 | hint | 44 | -0.23% [-1.20%, +0.31%] n=44, 6 wk | 56.8% [42.2%, 70.3%] | 0.0% | - |
| macro_move | 20d | 28 | hint | 26 | +2.46% [+0.88%, +3.37%] n=26, 5 wk | 69.2% [50.0%, 83.5%] | 0.0% | - |
| news_multi_source | 1d | 139 | not in B0 | 0 | - | - | - | 2.5% |
| news_multi_source | 5d | 139 | not in B0 | 0 | - | - | - | 5.2% |
| news_multi_source | 20d | 103 | not in B0 | 0 | - | - | - | 9.2% |
| sast_acquisition | 1d | 20 | UP | 20 | -0.26% [-0.89%, +0.73%] n=20, 6 wk | 55.0% [34.2%, 74.2%] | 0.6% | - |
| sast_acquisition | 5d | 20 | UP | 20 | -3.46% [-6.65%, -0.65%] n=20, 6 wk | 30.0% [14.5%, 51.9%] | 0.6% | - |
| sast_acquisition | 20d | 13 | UP | 13 | -7.67% [-19.42%, +2.41%] n=13, 4 wk | 30.8% [12.7%, 57.6%] | 0.6% | - |
| volume_breakout | 1d | 768 | hint | 768 | -1.13% [-1.19%, -1.05%] n=768, 6 wk | 41.3% [37.8%, 44.8%] | 0.7% | - |
| volume_breakout | 5d | 768 | hint | 768 | -2.56% [-3.50%, -1.41%] n=768, 6 wk | 33.7% [30.5%, 37.1%] | 0.7% | - |
| volume_breakout | 20d | 508 | hint | 508 | -6.75% [-10.42%, -3.90%] n=508, 4 wk | 33.1% [29.1%, 37.3%] | 0.7% | - |
| volume_spurt_notice | 1d | 123 | not in B0 | 0 | - | - | - | 2.2% |
| volume_spurt_notice | 5d | 123 | not in B0 | 0 | - | - | - | 4.5% |
| volume_spurt_notice | 20d | 70 | not in B0 | 0 | - | - | - | 14.3% |

## B0 by liquidity bucket (5d, NSE equities)

| bucket | n | B0 net (95% week-block CI) |
|---|---|---|
| large | 275 | -1.18% [-2.92%, +0.05%] n=275, 6 wk |
| mid | 656 | -2.16% [-4.60%, -0.13%] n=656, 6 wk |
| small | 998 | -1.11% [-5.78%, +3.71%] n=998, 6 wk |
| unknown | 13 | -5.30% [-11.35%, -4.20%] n=13, 2 wk |

## Macro views (calibration only, never playbook evidence)

| market | n | Brier | climatology Brier | skill vs climatology |
|---|---|---|---|---|
| USDINR=X | 1 | 0.194 | 0.130 | -0.486 |
| ALL | 1 | 0.194 | 0.130 | -0.486 |

## Excluded (shown, never counted)

- `agent-20261002T034124Z-001` USDINR=X UP p=0.56: forced by the old step 3b (any market view with p >= 0.55 had to be recorded as a call); not the agent's judgment

## Not in this version

B1 random-matched baseline, calibration map (needs >= 100 graded calls), harm monitor, process flags, F&O list (DOWN calls show tradable = unknown), sector benchmarks and bhavcopy prices (Phase 3).
